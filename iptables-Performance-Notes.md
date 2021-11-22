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

## Rule application times

Another are we might want to explore is how long application of iptables rulesets takes. Something like this:

```bash
for address in $(echo 135.1.{0..20}.{0..255})
do
    iptables -A INPUT -p tcp -s $address -j ACCEPT
done
```

Takes a minute and 30 seconds to run on a small AWS box:

```
real    1m36.090s
user    0m39.432s
sys     0m47.358s
```

I would imagine that the time here is dominated by that forking some five thousand processes :) We might explore if the `iptables-restore` command will do what we want.

## Next Steps

1. Verify and get some numbers on iptables slowdown as number of rules increases.
2. Verify that using an ipset resolves this.