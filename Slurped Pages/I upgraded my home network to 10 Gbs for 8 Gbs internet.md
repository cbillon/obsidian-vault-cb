---
link: https://louwrentius.com/i-upgraded-my-home-network-to-10-gbs-for-8-gbs-internet.html
excerpt: To share my experience with upgrading my 1 Gb/s home network to 10
  Gb/s3  to prepare for 8 Gb/s fiber internet.
slurped: 2026-12-12T08:14
title: I upgraded my home network to 10 Gb/s for 8 Gb/s internet
---

### Purpose of this blogpost

To share my experience with upgrading my 1 Gb/s home network to 10 Gb/s[3](https://louwrentius.com/i-upgraded-my-home-network-to-10-gbs-for-8-gbs-internet.html#fn:unit) to prepare for 8 Gb/s fiber internet.

![sfp+ ports on switch](https://louwrentius.com/static/images/10g/vlot.png)

Good enough for 64 euro a month.

**Tip**: Skip to "The hardware basics of 10 Gb/s networking" if you want to focus on the tech details of 10Gb/s networking at home.

`If megabytes and gigabytes speak more to you than megabits and gigabits:  10 Gb/s is equivalent to 1250 Megabytes/s or 1.25 Gigabytes/s  8 Gb/s is equivalent to 1000 Megabytes/s or 1.00 Gigabyte/s`

### Why is 10 Gb/s networking relevant at home?

**TL;DR**: If you don't need to move a lot[2](https://louwrentius.com/i-upgraded-my-home-network-to-10-gbs-for-8-gbs-internet.html#fn:anything) of data between computers in your home network, this blog post won't matter much to you, unless you are innately curious. If you do need to move 'a lot' of data between computers, upgrading to 10Gb/s can speed up file transfers 'a ton'.

---

Don't underestimate how _crazy fast_ modern computers are. Especially their SSD/NVMe storage can transfer data at rates that are incredible. Just a few examples from my own computers:

||Read (MB/s)|Write (MB/s)|
|---|---|---|
|Mac Mini M2 (1T)|2754|2454|
|Intel PC NVMe (2T)|4510|3606|

Observe the multiple _gigabytes per second_ read/write speeds[1](https://louwrentius.com/i-upgraded-my-home-network-to-10-gbs-for-8-gbs-internet.html#fn:old). A 10 Gb/s network can 'only' move data at a theoretical 1.25 GB/s so a 10Gb/s network is already a bottleneck for modern computers, so imagine how much of a bottleneck a regular home 1 Gb/s network must be.

To add some context: a single hard drive can almost saturate a 2.5 Gb/s network link, your 1Gb/s home network is already a bottleneck for the most basic file transfers. Although a single hard drive tops out at 250MB/s, if you put a bunch of them in a RAID volume, you can also 'push' multiple gigabytes per second.

My own [71 TB NAS](https://louwrentius.com/71-tib-diy-nas-based-on-zfs-on-linux.html) can do 2.7 GB/s reads and 1.6 GB/s writes, using 24 4TB hard drives in ZFS RAIDZ2. That said, just put _four_ hard drives in a RAID5 or RAIDZ and that storage volume will seriously benefit from 10Gb/s networking if throughput ([as opposed to IOPS](https://louwrentius.com/understanding-storage-performance-iops-and-latency.html)) is a bottleneck.

### Why I upgraded to 10 Gb/s networking

I found out that my current internet provider offers 2 Gb/s and 8 Gb/s internet subscriptions in addition to my current 1 Gb/s subscription[4](https://louwrentius.com/i-upgraded-my-home-network-to-10-gbs-for-8-gbs-internet.html#fn:context).

My former 1 Gb/s subscription was 45 Euro a month and the 8 Gb/s subscription is currently (late 2026) 64 Euro a month. Less than 20 euro a month for 8x the speed, I'm happy to try that for a while.

The 8 Gb/s internet link was also an excuse to finally do something I always wanted to do: upgrade my home network to 10 Gb/s.

It won't surprise you that 8 Gb/s internet at home is overkill for many reasons, but one important reason is that 'upstream' is often the bottleneck. A Steam download capped out at 3 Gb/s (I tried many). Most websites cap individual downloads to less than 1 Gb/s. Only Usenet got me to 5 Gb/s.

![sfp+ ports on switch](https://louwrentius.com/static/images/10g/usenet.png)

Usenet can be fast

Internet speeds beyond 1 Gb/s are often more relevant for companies where a lot of people transfer a lot of data in _parallel_. That is where the extra bandwidth can make a difference.

If you think 8 Gbit is not fast enough, consider [moving to Switzerland](https://boredengineer.medium.com/25-gbit-s-at-home-part-1-98ff1013e32d), you can get 25 Gb/s over there 😳.

---

## The hardware basics of 10 Gb/s networking

### 1 SFP+ modules

Regular 1 Gb/s switches for home use have fixed RJ45 ports for UTP cable. Affordable 10 Gb/s switches often have SFP+ ports, which are by themselves not directly usable but can be more flexible.

![sfp+ ports on switch](https://louwrentius.com/static/images/10g/sfp.webp)

Empty SFP+ module slots

SFP stands for 'Small Form-factor Pluggable' and it's just an industry standard for a 'slot interface' that accepts _transceiver_ modules[5](https://louwrentius.com/i-upgraded-my-home-network-to-10-gbs-for-8-gbs-internet.html#fn:beyond). The type of transceiver determines the physical transport layer: fiber, direct-attached-copper (DAC) or RJ45/UTP. Each of these options have benefits and drawbacks.

![sfp+ ports on switch](https://louwrentius.com/static/images/10g/transceiver.webp)

A 10 Gb/s optical transceiver (Euro for scale)

||Transceiver|Description|Tradeoff|
|---|---|---|---|
|![sfp+ fiber port](https://louwrentius.com/static/images/10g/fiber01.webp)|Fiber-optic|A low-power option to use with glass fiber to cover longer distances. Image shows transceiver with LC connectors. Separate fibers for TX and RX|Cost|
|![sfp+ BiDi fiber port](https://louwrentius.com/static/images/10g/bidi.webp)|Fiber-optic BiDi|Bi-directional: can use a _single fiber_ for both RX/TX. Example uses a single LC connector.|Cost, distance, energy usage|
|![sfp+ dac port](https://louwrentius.com/static/images/10g/dac01.webp)|DAC|(Direct Attached Copper) A copper cable with SFP+ modules at each end to cover short distances <7M|Distance|
|![sfp+ utp port](https://louwrentius.com/static/images/10g/utp01.webp)|RJ45/UTP|A 10 Gb/s SFP+ module with an RJ45 connector to use existing CAT 6 or better UTP wiring[6](https://louwrentius.com/i-upgraded-my-home-network-to-10-gbs-for-8-gbs-internet.html#fn:10utp).|Energy use, distance|

I've used _all_ of these options in my new network setup.

![sfp+ ports on switch](https://louwrentius.com/static/images/10g/switch.webp)

Different types of network interfaces

#### 1.1 Fiber

To establish a physical link between two 10G SFP+ slots, you need a transceiver in each slot. As a 10G fiber SFP+ transceiver is around 30 Euro new, it's 60 Euro just for the transceivers, and the fiber cable 20M is another 25 Euro. 85 Euro just to connect two switches together! We will talk about fiber more later on.

#### 1.2 UTP

10G RJ45 UTP transceivers that work over regular CAT 6+ UTP cables are around 30 euros, so that's still 60 euro excluding the 20M UTP cable. Still a good option if you have CAT 6+ UTP cable in your walls and don't want to replace it wit fiber.

**Please note**: a common complaint about 10G RJ45 transceivers is that they get very hot and it's normal that they can get up to 70C. Some people even [experience packet loss if they get hot](https://www.youtube.com/watch?v=Lx7QcNUtZv8). There seem to be more modern transceivers that run a bit cooler. The 10GTEK transceiver I bought is 2.5 Watt and the Go-Fibereasy is <2 Watt. Both still get quite warm to the touch, but they work fine for me.

#### 1.3 DAC

The cheapest option is a DAC cable which 'feels' most like just inserting a UTP network cable in a UTP port. That said: even a DAC cable starts at 15 Euro depending on it's length, and thus is much more expensive than UTP. DAC cables are mostly used for connecting servers to the 10G switch over short distances and this is how I use DAC cables too. All my computers are connected with DAC cables. Only my Intel PC is connected using fiber as I was left with some superfluous fiber and fiber transceivers due to mistakes. So why not use it?

#### 1.4 | 1 Gbit SFP+ modules

I wanted to reduce the number of 1Gb/s switches in my home and therefore I bought a handful of 1Gb/s transceivers so I can:

- Connect 1 Gb/s UTP gear like wireless access-points and printers directly on unused 10Gbit SFP+ ports
- Replace a 24-port switch with an 8-port switch

These 1 Gb/s SFP+ modules are around 12-20 euro a piece, the cheap ones work fine.

#### 1.5 | A note on RJ45/UTP-based 10Gb/s switches

There are 10 Gb/s switches with built-in / fixed 10 Gb/s RJ45 ports. These switches resemble regular 1 Gb/s switches you are likely familiar with. This can also be an option to explore.

Fixed-port RJ45/UTP 10Gb/s switches:

- Are more expensive on initial purchase, but can be cheaper if you need a lot of UTP transceivers (calculate!)
- less flexible when it comes to physical transport layer, no fiber or DAC
- Higher (idle) power usage

### 2.0 Fiber cable

#### 2.1 single-mode vs multi-mode

Single-mode fiber is newer, more modern technology. But Multi-mode fiber is still used and supports network speeds above 10Gb/s.

![sfp+ ports on switch](https://louwrentius.com/static/images/10g/fiber03.webp)

A multi-mode fiber cable (OM4) with LC connector(s)

I believe that for home usage, single-mode fiber vs multi-mode fiber really doesn't matter much. Multi-mode transceivers might be slightly cheaper than single-mode transceivers, but I think the difference won't be worth worrying about. I would explore the cost of a single-mode cable setup with appropriate transceivers first.

If you have to use multi-mode fiber for 10Gbit networking, please use OM3 or OM4 fiber (aqua colored), as OM1 and OM2 (orange colored) are **not suitable for 10Gbit**.

Observe, that both single-mode and multi-mode fiber consist of two separate strands, one for RX and one for TX and you probably should use LC connectors.

🌷 When connecting fiber cables, you have to 'cross' them. If cable A goes into the left port of a transceiver, it must go into the right port of the opposite transceiver (and vice versa).

#### 2.2 Single-mode BiDi transceivers

Both multi-mode and single-mode use separate fiber strands for sending and receiving (rx/tx). With single-mode cable, you can buy BiDi transceivers that only need one single fiber strand. With BiDi you can turn a single tx/rx fiber cable into two separate 10G links!

![sfp+ ports on switch](https://louwrentius.com/static/images/10g/bidi.webp)

A single-mode BiDi transceiver

ℹ️ In my situation, I can only pull a single tx/rx fiber pair through my 0.8mm cable conduit. This limits me to a single 10Gb/s link between two locations.

My router can't be placed in the same location as where my internet enters my home and therefore I can't create a regular router setup, where 'internet' goes into one physical port, and the home network in the second physical port.

I'm therefore 'forced' to use my router in a [router-on-a-stick](https://louwrentius.com/category/networking.html) configuration. With BiDi I can still use separate physical network paths for internal networking and internet, allowing both connections to use their full bandwidth in full-duplex mode.

🚨 This is what you must know about BiDi transceivers: you have to buy a matching pair of BiDi modules, and there are always two BiDi different module types in a pair. In my case I bought TP-link modules:

The part numbers are:

- SM5110LS**A**-10
- SM5110LS**B**-10

You need the A and B variant for each BiDi link.

In the end, I decided _not_ to explore BiDi further and stay with my router-on-a-stick network setup as it is fast enough for me. I know that if there are reasons to do so, I can switch to a BiDi setup.

---

ℹ️ Although BiDi is meant to be used with single-mode cable, I've tested two BiDi transceivers on multi-mode cable and it _worked just fine_. I got the full 10 GB/s bi-directional over a 20 meter multi-mode OM3 cable. A distance of just 20 meters is quite short for any optical connection and that's why I think BiDi over multi-mode works. That said, running BiDi over multi-mode cable will always be a gamble.

---

I found [this source](https://www.thomas-krenn.com/en/wiki/BiDi_Transceiver) explains BiDi in more detail.

### My 10 Gb/s home network setup

Fiber internet enters my home through my utility closet. That closet is connected to my living room, where my computer desk is. It's also connected to my second bedroom, that also doubles as my 'server room'.

As there is not enough space in my utility closet to put my 10 Gb/s router/firewall, it has to live in my second bedroom. This requires a router-on-a-stick setup, a concept I discussed in [this blog post](https://louwrentius.com/tag/networking.html).

So this is the network diagram I came up with for my home:

![sfp+ ports on switch](https://louwrentius.com/static/images/10g/network.png)

My home network setup

⚠️ The Pi4 hosting this blog is on a separate VLAN that can't access any device within my home network, it's like a DMZ, secured by my 10 Gb/s router.

Internet is provided through VLAN 300 and you need a VLAN capable device in order to receive internet from my particular internet provider if you don't use their router. The actual fiber cable is converted to 10G RJ45 UTP.

#### 10 Gb/s DIY router/firewall

I like to run my own router based on vanilla Debian Linux with [nftables](https://en.wikipedia.org/wiki/Nftables). I have no experience with 10G router/firewalls from the well-known prosumer network brands. I manage the configuration of this router with Ansible.

I built my own home router around an HP Prodesk G6 SFF destkop PC. It's quite small but it has room for a half-height 10G PCIe network card. It's also quite power-efficient <10W idle without a 10G network card. My version came with an i5-9500 6-core CPU and 16 GB of RAM which is overkill for a 10 Gb/s router. During iperf3 network performance tests (over different VLANs) I saw 17% usage of one single core.

![HP Prodesk](https://louwrentius.com/static/images/10g/hpsff.webp)

Prodesk with half-height x710-DA2 installed

My DIY router is equipped with a dual-port 10G Intel x710-DA2 card. Installing this card caused only 8GB of memory to be found (SMBus issue) and I had to use [the scotch tape trick](https://www.reddit.com/r/homelab/comments/1lo9ft4/10gbe_and_32gbs_of_ram_thanks_to_scotch_tape/) to mask off PCIe pin 5 and 6. That was embarrassing but it works 'fine' if you call the second 10 Gb/s network interface not working acceptable... The older X520-DA2 card didn't have any issues but uses a few watts more in idle.

My router only has one network interface as it's setup as a [router-on-a-stick](https://en.wikipedia.org/wiki/Router_on_a_stick), a concept that I've [documented extensively](https://louwrentius.com/tag/networking.html). Using VLANs I can route all traffic over a single wire.

ℹ️ The router also runs virtual machines (Linux KVM) for Grafana/InfluxDB and Jellyfin. Grafana has it's own SATA SSD as not to wear out the Router boot drive. The Jellyfin has it's own SSD for media storage. All hardware passthrough.

#### TP-LINK 8-port 10G switches

I've bought three TP-link[7](https://louwrentius.com/i-upgraded-my-home-network-to-10-gbs-for-8-gbs-internet.html#fn:microtik) SX3008F switches. This is a managed switch (required for VLAN support) and it has 8 SFP+ slots. I paid €230 for the first, but then there was a price hike and I bought the other two for €245.

The web-based interface is quite intuitive and works well. Don't forget to manually save changes or the'll be gone after a reboot. The CLI over the serial port or network is quite straightforward to learn.

Out of the box, the switches required a firmware upgrade but that wasn't an issue. The appropriate firmware was easy to find on the website and install. If my network is now compromised by the Chinese government, I say 欢迎. Please note that by default, the switches have no default gateway configured and it can also be prevented from ever accessing the internet by blocking the switch IPs on the firewall itself (as I've done).

#### What about legacy 1G equipment?

I've bought 1G RJ45 SFP+ transceivers which are around €12-20 a piece for equipment like wireless access-points, a network printer and such.

Although my 10G switch in the server room has not enough free ports for all 1G equipment to be connected, I could downgrade the 24-port switch to an 8-port model and connect the remaining 1G equipment to this smaller and less power hungry switch.

#### Network card for game pc

I also bought an Intel X520-DA2 for my 'gaming pc'. This card is an older generation that uses a bit more power at idle, but it works fine and it didn't require any 'scotch tape' tricks to work properly (The x720-DA2 for the router, did require it).

Initially I got only 3 Gb/s from the X520-DA2. In a brief moment of clarity, I tried the PCIe slot further away from my graphics card. That got me to the 10 Gb/s I expected.

Because of incorrect choices, I had a surplus of fiber cable and 10G transceivers, so I connected my game PC using fiber, so I didn't have to order an additional DAC cable.

#### Mac mini M2

I work on a Mac mini M2 with a regular 1G network interface. I needed to attach an external 10G network dongle and I cheaped out on the "Lekuo USB 10G Ethernet Dongle USB 3.2 Gen2x2 to 10GbE RJ45" for 74 Euro.

![sfp+ ports on switch](https://louwrentius.com/static/images/10g/lekuo.webp)

6 Gb/s ought to be enough for everyone

I get around 6 Gb/s out of this card, which is not even close to 10G. I would only recommend this adapter, if you're happy with 6 Gb/s.

### Pulling fiber cables though 8 mm PVC pipe

Both my living room and my second bedroom are connected to the utility closet with 8mm PVC pipe. It turns out that the fiber cable LC TX/RX connectors can't fit through that side-by-side.

So I spend a lot of time separating the two TX/RX strands from each other, being extremely careful not to cause any twists or bends. Then, I put each strand in a separate plastic box to contain them and prevent them from coiling into a mess.

Next, I took one strand and then placed the connector of the second strand about 20 centimeters _behind_ the connector of the first strand, and taped it to the first strand.

I tied the first strand to the cable puller and very slowly pulled the cables through the wall. I made sure that the connectors were taped over (using scotch tape) to prevent them from getting caught behind something.

I used this method twice to pull all cables and to my knowledge everything seems fine. I'm open to better options but getting a cable with connector through an 8mm pipe is difficult.

To be clear: I could have puled modern Cat 6 UTP cable instead of fiber, but with fiber, I have the option to use BiDi in the future, thus using the two fiber strands as separate 10 Gb/s links if I want to.

### Cost

|Item|price (Euro)|Amount|total|
|---|---|---|---|
|TP-Link SX3008F switch|235|3|705|
|TP-Link SM331T 1 Gb/s RJ45 transceiver|24|3|72|
|TP-Link SM5110-SR 10 Gb/s fiber transceiver|23|4|92|
|OM4 fiber 15M|28|1|28|
|10Gtek 10Gb SFP+ RJ45 Copper Module 30 Meter|40|1|40|
|Go-Fibereasy 10 Gb/s SFP RJ45 Module 10G/5G/2.5G|32|1|32|
|Fibre cable OM3 - LC/LC - 20 meter|24|2|48|
|Cable puller 20 meter|30|1|30|
|X710-DA2 PCIe network card (for game pc)|95|1|95|
|X520-DA2 PCIe network card (for router)|70|1|70|
|Lekuo USB 10G Ethernet Dongle (for mac)|74|1|74|
|HP Prodesk G6 i5-9500 16G (DIY router)|180|1|180|
|1Gb UTP SFP+ modules|12|4|48|
|DAC cable 2M|15|2|30|
||||----|
|||Total|1544|

The full price of the DIY router was €180 euro + €95 for the X710-DA2 NIC thus €275 for the router.

Please note that I have three storage servers that each already have a Melanox ConnectX-3 10 Gb/s network card and I could re-use some existing DAC cables.

### Storage is now the bottleneck

The incredible network speed of 10G has uncovered that my 1G network is no longer a bottleneck. Storage throughput is now a bottleneck. When downloading large files (tens of GB) cheap SSDs can't sustain the throughput and download speeds suddenly crater.

Hard drives must be configured in a RAID volume to come even close to the 1GB/s a 10G link can deliver.

### Closing words

It was a lot of work, learning about 10 Gb/s networking, pulling the cables, configuring the switches, setting up the custom router. Yet it's amazing that any file you want to work with is basically as if it's stored locally on the computer.

If you want to explore 10 Gb/s networking, maybe this article has helped a little bit.

## Useful websites:

Michael Stapelberg has made a few posts on how he did his 10Gbit and 25Gbit upgrades.

- This [video](https://www.youtube.com/watch?v=Lx7QcNUtZv8) is quite informative about fiber for 10Gb/s networking (YT Channel "This Does Not Compute")
    
- Michael Stapelberg [upgrade to 10 Gb/sin 2021](https://michael.stapelberg.ch/posts/2021-05-16-home-network-fiber-10-gbits-upgrade/) (2021)
    
- Michael Stabelberg on [cutting your own fiber with special tools](https://michael.stapelberg.ch/posts/2020-08-09-fiber-link-home-network/#hardware-selection) (2020)
    

A very elaborate article on 25 Gb/s internet.

- [25 Gb/s network setup](https://boredengineer.medium.com/25-gbit-s-at-home-part-1-98ff1013e32d) and related [HN discussion](https://news.ycombinator.com/item?id=37421993) (2023)

Some other 10 Gb/s home LAN articles:

- [Building a secure 10G Home Network - based on custom router and OPNsense](https://xoofx.github.io/blog/2024/03/22/building-secure-10g-home-network/) (2025)

I found this blog post only after I wrote this one. This person is using some of the same TP-Link switches I'm using.

- [Home 10G Network Lessons](https://ben3d.ca/blog/home-network-lessons) (2025)

---

Disclaimer: no AI was used in the process of writing this blogpost

---

1. I had a 286 with a 100MB hard drive that did around 250 KB/s and my fastest network solution was copying data over a parallel port using [Interlink](https://en.wikipedia.org/wiki/Interlnk). [↩](https://louwrentius.com/i-upgraded-my-home-network-to-10-gbs-for-8-gbs-internet.html#fnref:old "Jump back to footnote 1 in the text")
    
2. Maybe it's arbitrary, but anything above 20G-30G. [↩](https://louwrentius.com/i-upgraded-my-home-network-to-10-gbs-for-8-gbs-internet.html#fnref:anything "Jump back to footnote 2 in the text")
    
3. Note, all network and storage speeds are in powers of 2 units, thus a megabyte is 1048576 bytes, not 1000000 bytes. I don't like writing mebibyte or gigabit because it's not common. [↩](https://louwrentius.com/i-upgraded-my-home-network-to-10-gbs-for-8-gbs-internet.html#fnref:unit "Jump back to footnote 3 in the text")
    
4. In The Netherlands, there has been a huge effort to roll out fiber internet to the home. This is in part to replace the old analog copper phone network. Other providers didn't want to depend on the infrastructure of others and put their own fiber endpoint in our homes. I now have two fiber endpoints and a COAX / cable endpoint in my home. I only use one fiber endpoint. [↩](https://louwrentius.com/i-upgraded-my-home-network-to-10-gbs-for-8-gbs-internet.html#fnref:context "Jump back to footnote 4 in the text")
    
5. The (Q)SFP standard goes far beyond 100 Gb/s but that's out-side the scope of this article [↩](https://louwrentius.com/i-upgraded-my-home-network-to-10-gbs-for-8-gbs-internet.html#fnref:beyond "Jump back to footnote 5 in the text")
    
6. Some support only 10G, others 10/1G or even 10/5/2.5/1G (based on price) [↩](https://louwrentius.com/i-upgraded-my-home-network-to-10-gbs-for-8-gbs-internet.html#fnref:10utp "Jump back to footnote 6 in the text")
    
7. I know that Microtik is very popular option for cheap network gear but I _despise_ the awful web-based console and I refuse to learn the CLI which is incompatible with my mind. I actually had a Microtik router for many years, until I had to make some changes and I could not figure out how I had set it up initially. I got rid of it shortly thereafter. If your mind works differently, Microtik can be an interesting hardware option. [↩](https://louwrentius.com/i-upgraded-my-home-network-to-10-gbs-for-8-gbs-internet.html#fnref:microtik "Jump back to footnote 7 in the text")