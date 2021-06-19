I see this comment in the store: "Kernel support for Netfilter TTL packet mangling for your kernel (xt_HL.ko)".  Can ANYONE shed some light on this?  It seems the kernel needs to support this.  I'm looking at an example LineageOS 18.1 ROM, with the reference to this: https://github.com/LineageOS/android_kernel_google_msm-4.9/search?q=xt_HL So it appears this ROM has this support but the app still isnt working.  While trouleshooting, this command:

su
iptables -t mangle -A POSTROUTING -j TTL --ttl-set 64

Error:
iptables v1.8.4 (legacy) unknown option "--ttl-set"

Doesnt do anything either:
echo "65" > /proc/sys/net/ipv4/ip_default_ttl 