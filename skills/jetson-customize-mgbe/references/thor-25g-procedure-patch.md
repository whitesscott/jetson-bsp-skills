# Proposed patch — `procedure.md` Step 6 for Thor T264 MGBE

**Status:** proposal. Reviewed against JP7.2 / L4T r39.2
(`/home/scott/.git/jp7.2/Linux_for_Tegra`). Not yet applied to
`procedure.md`. Companion to
[`example-thor-25g-overlay.dts`](example-thor-25g-overlay.dts).

## Motivation

The skill's current Step 6 fragment template emits an Orin-era MGBE
binding (`phy-mode = "25g-r"` + `nvidia,max-speed = <25000>` +
`mdio { phy@addr }`) that the Thor T264 `nvethernet` driver does not
key off for SerDes mode select. On a direct-attach QSFP carrier (the
realistic Thor 25G case), this template results in a controller that
probes cleanly but never brings the link up — `ip link show mgbe<N>`
reports `NO-CARRIER` indefinitely and dmesg shows no MGBE-specific
errors.

The in-tree NVIDIA overlay that *does* bring up 25G on Thor —
`source/hardware/nvidia/t264/nv-public/overlay/tegra264-p4071-0000+p3834-xxxx-dynamic.dts`
— uses a different binding shape. This patch aligns the skill's
template with that shape.

### Evidence

Decompiling the BPMP DTB and reading the NVIDIA dynamic overlay shows:

| Artifact | Property | Value |
|---|---|---|
| `bootloader/generic/tegra264-bpmp-3834-0008-4071-xxxx.dtb` | `/uphy/uphy1-config` | `<0x07>` default, ODMDATA `uphy1-config-8` overwrites to `<0x08>` |
| `bootloader/generic/tegra264-bpmp-3834-0008-4071-xxxx.dtb` | `/uphy/mgbe[0-3]-speed` | `<0x02>` default (10G), ODMDATA `mgbeN-speed-3` overwrites to `<0x03>` (25G) |
| `bootloader/generic/tegra264-bpmp-3834-0008-3971-xxxx.dtb` (devkit) | `/uphy/mgbe[0-3]-speed` | **property absent** — ODMDATA tokens are silently dropped |
| `tegra264-p4071-0000+p3834-xxxx-dynamic.dts` fragment body | `nvidia,uphy-gbe-mode` | `<2>` literal — gates SerDes mode 25G/10G |
| same | `fixed-link { speed; full-duplex; }` | `<25000>` literal — driver-side link rate |
| same | `delete_prop = "nvidia,phy-iface-mode"` | top-level — required for direct-attach |
| same | `board_config { odm-data }` | `"uphy1-config-8"` — the *only* ODMDATA trigger |

The four `mgbeN-speed-3` tokens advertised in the SD-page recipe
never reach the kernel device tree. They are BPMP-DTB-only and only
bind on modules whose BPMP-DTB has `/uphy/mgbeN-speed` properties
(p4071/T4000 yes; p3971 devkit no).

## Proposed diff

### Step 3 grammar table

Add a new column to the "Choice between sub-node vs top-level token
form" guidance, and a footnote about Thor BPMP-DTB variability:

```
diff --git a/.claude/skills/jetson-customize-mgbe/references/procedure.md b/.claude/skills/jetson-customize-mgbe/references/procedure.md
@@ Step 3 — Derive `nvidia,max-speed` from `phy_mode`
-| `phy_mode` | `nvidia,max-speed` | ODMDATA speed token |
-|---|---|---|
-| `25g-r` | `25000` | `mgbe<N>_speed=25G` (sub-node form) or `mgbe<N>-speed-25G` (`/uphy` top-level form) |
-| `10g-kr` | `10000` | `mgbe<N>_speed=10G` / `mgbe<N>-speed-10G` |
-| `1000base-x` | `1000` | `mgbe<N>_speed=1G` / `mgbe<N>-speed-1G` |
+| `phy_mode` | `nvidia,uphy-gbe-mode` | `fixed-link.speed` (Mb/s) | BPMP `mgbe<N>-speed` value | ODMDATA token |
+|---|---|---|---|---|
+| `25g-r`     | `<2>` | `<25000>` | `<3>` | `mgbe<N>-speed-3` |
+| `10g-kr`    | `<1>` | `<10000>` | `<2>` | `mgbe<N>-speed-2` |
+| `1000base-x`| `<0>` | `<1000>`  | `<1>` | `mgbe<N>-speed-1` |
+
+**Thor BPMP-DTB variability:** the `/uphy/mgbe<N>-speed` property
+only exists on the **p4071/T4000** BPMP-DTB
+(`tegra264-bpmp-3834-0008-4071-xxxx.dtb`). The p3971 devkit BPMP-DTB
+(`tegra264-bpmp-3834-0008-3971-xxxx.dtb`) omits it entirely; ODMDATA
+`mgbe<N>-speed-*` tokens are silently dropped on that module. The
+matching p3971 dynamic overlay also has no 25G code path — it gates
+a 10G-only block on `uphy1-config-10`. **On p3971 devkit hardware,
+25G is not reachable via ODMDATA alone — the carrier requires a
+custom overlay (Step 6 below) AND a hand-edited BPMP DTS.**
```

### Step 6 fragment template

Replace the current "Fragment body — one per enabled controller"
block with the Thor T264 shape:

```
diff --git a/.claude/skills/jetson-customize-mgbe/references/procedure.md b/.claude/skills/jetson-customize-mgbe/references/procedure.md
@@ Step 6 — Append fragments to the composite custom overlay
-**Fragment body — one per enabled controller:**
-
-```dts
-fragment@<N> { /* custom-bsp: mgbe:mgbe<id> */
-    target = <&mgbe<id>>;
-    __overlay__ {
-        status = "okay";
-        phy-mode = "<phy_mode>";
-        nvidia,max-speed = <<max_speed_mbps>>;
-
-        /* phy_attach_kind == "phy" only — omit block for "direct": */
-        phy-handle = <&mgbe<id>_phy>;
-        nvidia,phy-reset-gpios = <&gpio_main <pin> 0>;
-        mdio {
-            #address-cells = <1>;
-            #size-cells = <0>;
-            mgbe<id>_phy: phy@<addr> {
-                reg = <<addr>>;
-            };
-        };
-    };
-};
-```
-
-**`#address-cells = <1>; #size-cells = <0>;` on the `mdio` child is
-mandatory** when `phy_attach_kind=="phy"`. Without it the kernel
-rejects the `phy@<addr>` reg property at probe.
-
-For `phy_attach_kind=="direct"`, drop `phy-handle`,
-`nvidia,phy-reset-gpios`, and the entire `mdio { ... }` subnode; the
-SerDes auto-negotiates without an external PHY.
+**Fragment body — Thor T264 (`platform == "thor"`):**
+
+For `phy_attach_kind == "direct"` (canonical 25G/10G QSFP path):
+
+```dts
+fragment@<N> { /* custom-bsp: mgbe:mgbe<id> */
+    target = <&mgbe<id>>;
+    delete_prop = "nvidia,phy-iface-mode";       /* MANDATORY for direct */
+    __overlay__ {
+        status = "okay";
+        nvidia,mac-addr-idx = <<id+1>>;          /* 1..4, distinct per port */
+        nvidia,uphy-gbe-mode = <<gbe_mode>>;     /* 2=25G, 1=10G, 0=1G */
+        nvidia,max-platform-mtu = <9000>;
+
+        fixed-link {
+            full-duplex;
+            speed = <<speed_mbps>>;              /* 25000 / 10000 / 1000 */
+        };
+    };
+};
+```
+
+For `phy_attach_kind == "phy"` (external MDIO PHY in front of the cage —
+rare on 25G, typical on 1000BASE-X fiber):
+
+```dts
+fragment@<N> { /* custom-bsp: mgbe:mgbe<id> */
+    target = <&mgbe<id>>;
+    __overlay__ {
+        status = "okay";
+        nvidia,mac-addr-idx = <<id+1>>;
+        nvidia,uphy-gbe-mode = <<gbe_mode>>;
+        nvidia,max-platform-mtu = <9000>;
+
+        phy-handle = <&mgbe<id>_phy>;
+        nvidia,phy-reset-gpios = <&gpio_main <reset_offset> 0>;
+        mdio {
+            #address-cells = <1>;                /* both MANDATORY */
+            #size-cells = <0>;
+            mgbe<id>_phy: phy@<addr> {
+                reg = <<addr>>;
+            };
+        };
+    };
+};
+```
+
+Three Thor-specific traps that drop link-up silently:
+
+1. **`delete_prop = "nvidia,phy-iface-mode"` at the fragment root**
+   (not inside `__overlay__`) is mandatory for direct-SerDes. Without
+   it the driver inherits the base node's `nvidia,phy-iface-mode = <0>`
+   and waits forever for an MDIO PHY that isn't there. dmesg surfaces
+   no error — the controller probes, ndev appears, but
+   `NO-CARRIER` is permanent.
+2. **`nvidia,uphy-gbe-mode` — not `phy-mode` — drives SerDes mode
+   select on Thor.** A `phy-mode = "25g-r"` string is parsed by the
+   generic Linux PHY layer but the Thor `nvethernet` driver does not
+   consume it for SerDes link configuration. Always emit
+   `nvidia,uphy-gbe-mode`.
+3. **Distinct `nvidia,mac-addr-idx` per controller.** Reusing the
+   same idx across mgbe0..3 (e.g. all `<1>`) makes ifupdown assign
+   identical MACs to every port and traffic collapses on the host
+   bridge.
```

### Gotchas — add three Thor-specific entries

```
diff --git a/.claude/skills/jetson-customize-mgbe/SKILL.md b/.claude/skills/jetson-customize-mgbe/SKILL.md
@@ ## Gotchas
+- **`nvidia,uphy-gbe-mode = <2>` is the Thor 25G knob, not
+  `phy-mode = "25g-r"`.** The Linux generic PHY string is harmless
+  but does nothing for SerDes mode select on the T264
+  `nvethernet` driver. Always emit `nvidia,uphy-gbe-mode` (with
+  matching `fixed-link.speed`) on Thor MGBE overlays. The in-tree
+  exemplar is `tegra264-p4071-0000+p3834-xxxx-dynamic.dts`.
+- **Direct-attach SerDes requires
+  `delete_prop = "nvidia,phy-iface-mode"` at the fragment root.**
+  Without it the controller inherits the base node's iface-mode and
+  hangs in `NO-CARRIER` waiting for a nonexistent MDIO PHY. No
+  dmesg error.
+- **`mgbe<N>-speed-*` ODMDATA tokens only bind on p4071/T4000
+  BPMP-DTB.** The p3971 devkit BPMP-DTB has no
+  `/uphy/mgbe<N>-speed` property — the SD-page recipe is a no-op on
+  devkit. The matching devkit dynamic overlay also gates a 10G-only
+  block on `uphy1-config-10`; there is no 25G code path on p3971.
+  On a custom carrier built from a p3971-class module, 25G must
+  come from a hand-rolled overlay (this skill) *plus* a patched
+  BPMP DTS that adds the missing `mgbe<N>-speed` properties.
```

## Companion files this patch references

- [`example-thor-25g-overlay.dts`](example-thor-25g-overlay.dts) — the
  full reference template with both variants (direct + external PHY).

## Things this patch deliberately does NOT change

- **Step 5** — still says "no ODMDATA edits". `mgbe<N>-speed-3`
  tokens are ODMDATA and remain owned by `/jetson-customize-uphy`'s
  single atomic commit. This skill only emits the kernel-DT side.
- **`questions.json`** — the `phy_mode` enum (`25g-r` / `10g-kr` /
  `1000base-x`) is fine as a *user-facing* abstraction; the Step 3
  table is what maps those answers to the actual Thor binding values.
  A separate cleanup pass should fix the stale i2c bus addresses
  catalogued in Q-4 (they look Orin-derived; real Thor live-DT i2c
  unit addresses are e.g. `i2c@810c630000`, `i2c@c600000`).
- **Step 4 pin verifier** — still useful when `phy_attach_kind=="phy"`.
  No change.
