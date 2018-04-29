## This contains some information about USB on the switch linux

Tegra manual contains all info on how usb works on TegraX1:
http://developer.download.nvidia.com/assets/embedded/secure/jetson/TX1/docs/Tegra_X1_TRM_DP07225001_v1.2p.pdf (behind nvidia developer program wall)


There are two mutually exclusive controllers in the tegra. 

One is usb2 only (ehci), supports otg on the main port. This is what is used by boot rom, coreboot and uboot to do the usb stuff.

The main one codenamed xusb supports the xhci protocol, but requires much more complicated sw stack. This is probably why they kept the ehci IP.

Linux supports only the xusb driver via xhci-tegra.c pinctrl-tegra-xusb.c pinctrl-tegra210.c xusb-tegra210.c and xusb.c