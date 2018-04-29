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

xhci-tegra is developed by chromos guys. It does not support device mode as per initial commit:

https://github.com/abrestic/linux/commit/a483045bec842de7a2e8fecf7c0474074447aa31

```
Add support for the on-chip xHCI host controller present on Tegra SoCs.
The controller requires external firmware which must be loaded before
using the controller.  This driver loads the firmware, starts the
controller, and is able to service host-specific messages sent by
the controller's firmware.

The controller also supports USB device mode as well as powergating
of the SuperSpeed and host-controller logic when not in use, but
support for these is not yet implemented.
```
There are some evidence the otg is supported in nvidia BSP aka L4T in https://devtalk.nvidia.com/default/topic/933330/jetson-tx1/jetson-tx1-usb3-0-otg

Enabling this will probably require porting the 'xotg' driver from L4T.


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
// <uboot>/drivers/usb/host/ehci-tegra.c

/* NOTE: 13/26MHz settings are N/A for T210, so dupe 12MHz settings for now */
static const unsigned T210_usb_pll[CLOCK_OSC_FREQ_COUNT][PARAM_COUNT] = {
        /* DivN, DivM, DivP, KCP,   KVCO,  Delays              Debounce, Bias */
        { 0x028, 0x01, 0x01, 0x0,   0,  0x02, 0x2F, 0x08, 0x76,  32500,  5 },
        { 0x019, 0x01, 0x01, 0x0,   0,  0x03, 0x4B, 0x0C, 0xBB,  48000,  8 },
        { 0x028, 0x01, 0x01, 0x0,   0,  0x02, 0x2F, 0x08, 0x76,  30000,  5 },
        { 0x028, 0x01, 0x01, 0x0,   0,  0x02, 0x2F, 0x08, 0x76,  65000,  5 },
        { 0x019, 0x02, 0x01, 0x0,   0,  0x05, 0x96, 0x18, 0x177, 96000, 15 },
        { 0x028, 0x04, 0x01, 0x0,   0,  0x04, 0x66, 0x09, 0xFE, 120000, 20 }
};
```
which maps in linux to:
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
the DivN, DivM, DivP table is in linux in clk-tegra210.c:
```
static struct tegra_clk_pll_freq_table pll_u_freq_table[] = {
	{ 38400000, 480000000, 25, 2, 0, 0 },
}
```
note that the p values are different in uboot and in linux.
