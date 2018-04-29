## This contains some information about USB on the switch linux

Tegra manual contains all info on how usb works on TegraX1:
http://developer.download.nvidia.com/assets/embedded/secure/jetson/TX1/docs/Tegra_X1_TRM_DP07225001_v1.2p.pdf (behind nvidia developer program wall)

![image](https://user-images.githubusercontent.com/109859/39405143-c8ccbdf0-4b9f-11e8-8b6d-52cb40a28410.png)


There are two mutually exclusive controllers in the tegra. 

One is usb2 only (ehci), supports otg on the main port. This is what is used by boot rom, coreboot and uboot to do the usb stuff.

The main one codenamed xusb supports the xhci protocol, but requires much more complicated sw stack. This is probably why they kept the ehci IP.

There are two options to supports usb device mode on switch:

- Enable otg mode on xhci.
- ENable ehci driver on linux (and disable xhci)

### xhci aka xusb
Linux supports only the xusb driver via xhci-tegra.c pinctrl-tegra-xusb.c pinctrl-tegra210.c xusb-tegra210.c and xusb.c

device tree for xusb is: usb@70090000

### ehci

device tree for ehci is: usb@7d000000
```
	usb@7d000000 {
		status = "okay";
	};
	phy1: usb-phy@7d000000 {
		status = "okay";
		vbus-supply = <&usb2_vbus>;
	};
```
and add the usb regulator (as per uboot own device tree)
```

		usb2_vbus: regulator@6 {
			compatible = "regulator-fixed";
			reg = <6>;
			regulator-name = "USB2_VBUS";
			regulator-min-microvolt = <5000000>;
			regulator-max-microvolt = <5000000>;
			gpio = <&gpio TEGRA_GPIO(CC, 4) GPIO_ACTIVE_HIGH>;
			enable-active-high;
		};
```
tegra210.dsi says:
```
	usb@7d000000 {
		compatible = "nvidia,tegra210-ehci", "nvidia,tegra30-ehci", "usb-ehci";
        }
```
which taken by:

```
usb/host/ehci-tegra.c:  { .compatible = "nvidia,tegra30-ehci", .data = &tegra30_soc_config },
```
No driver upstream claims support of tegra210-usb variants.

The phy is claimed by
```
usb/phy/phy-tegra-usb.c:        { .compatible = "nvidia,tegra30-usb-phy", .data = &tegra30_soc_config },
```
But this driver harcodes registers that are different from what is in the spec, and the tegra_freq_table do not contain the mapping for 38400000 main cristal (aka OSC or pll_ref).

uboot contains those mapping, which are coherent with what is described in the spec.

```
	{
		.freq = 38400000,
		.enable_delay = 0x05,
		.stable_count = 0x96,
		.active_delay = 0x18,
		.xtal_freq_count = 0x177,
		.debounce = 0x17700,
	},
```
