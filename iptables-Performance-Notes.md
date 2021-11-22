# iptables Performance Notes

iptables stores rules as an array in memory ([netfilter docs](https://www.netfilter.org/documentation/HOWTO/netfilter-hacking-HOWTO-4.html#ss4.1)). As a result "the cost of filtering a packet can increase linearly with the number of rules added" ([Graf](https://cilium.io/blog/2018/04/17/why-is-the-kernel-community-replacing-iptables)). This implementation follows from the design of iptables where a packet is sequentially compared to rules until one allowing the packet through is reached.

Helpfully, for our use case where we want to allow packets based on their source address being a member of a large set the [IP Set framework](https://ipset.netfilter.org/) exists. IP Set is explicitly designed for this use case and supports atomic addition and deletion at runtime. For our use cases we likely want to use either the `hash:net` or `hash:ip` set types.

For example, to create an ipset, add some elements to it, and then allow source addresses in that set one could run the following as root:

```bash
ipset create allow-set hash:ips
ipset add allow-set 10.0.1.1
ipset add allow-set 10.0.1.2
iptables -A INPUT -m set --match-set allow-set src -j ACCEPT
```

## Next Steps

1. Verify and get some numbers on iptables slowdown as number of rules increases.
2. Verify that using an ipset resolves this.