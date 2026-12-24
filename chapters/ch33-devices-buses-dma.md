# Chapter 33. Devices, buses, and DMA

A processor that talks only to its memory is of no use to anybody. Pictures, sound, files, and web pages come and go through *devices*: a disk, a network card, a USB port. A device has its own clock and its own logic, and often its own processor. It lives in its own time, and compared to a load instruction, it is far away. This chapter is about the contract between the two sides. Most of what makes a modern disk or network card fast is not faster wires. It is a better way of asking.

By the end of this chapter, you can:

- say what is different about loads and stores that go to a device;
- decide between polling and interrupts with a calculation;
- explain a descriptor ring, and place the three fences that it needs;
- name the two ways to keep caches and devices consistent, and the errors when it is forgotten;
- calculate the bandwidth of a link, and the number of requests that must be under way to use it;
- read a curve of throughput and latency, and find the point where a device is full;
- write a driver for a standard disk, with polling and with interrupts.

You need Chapters 12, 15, 27, and 31.

## 33.1 Device registers

### Loads and stores with consequences

A device offers a few **registers**: orders are written there, and answers are read. In Section 15.4, we used those of a serial port. They have addresses like memory, and the processor reaches them with ordinary loads and stores. This is **memory-mapped I/O**, MMIO for short. Somewhere between the processor and the memory, a piece of hardware looks at the physical address and decides who gets the access.

The older alternative is a second address space with instructions of its own. x86 has the instructions `in` and `out` for this, from a time when 64 KiB of addresses were precious. New devices do not use them. Memory-mapped registers need no new instructions, a pointer in C can reach them, and the page tables protect them like memory: the kernel simply does not map them for ordinary programs. Or it maps the registers of *one* device for *one* program, which can then work without system calls.

But the similarity is a trap. A device register is not memory:

| | memory | device register |
|---|---|---|
| read twice | same value | may differ: the first read can take a byte out of a queue |
| read without need | harmless | may lose data |
| write twice | same as once | may start two actions |
| write, then read | what was written | often something else |
| order of two accesses to different addresses | usually no matter | often decisive |

An access that can be repeated without harm is called **idempotent**. Processors use this property of memory all the time. They load early, on a guess. They fetch neighbors. They keep a copy in the cache, and they join two stores into one. All of this is forbidden for a device register.

How does the processor know? The table is not visible in the instruction. In RISC-V, each region of physical addresses has fixed attributes, the PMAs (*physical memory attributes*): cacheable or not, idempotent or not, which widths are allowed. The designer of the chip wires them in. An extension (Svpbmt) lets the kernel override them for a page, with two bits in the PTE. On x86 and Arm, the page tables have such bits as a matter of course.

### Three who may change the order

A driver writes two registers, first the address, then "go". Who may exchange the two?

1. **The compiler.** `volatile` forbids it for the accesses to registers (Section 15.4).
2. **The processor.** RISC-V promises little about the order of accesses to different addresses. For device registers, most systems keep the order within one device: the region is then called *strongly ordered*. Between a register and ordinary memory, there is no promise at all. An instruction `fence` is needed.
3. **The way.** A store to a device is usually **posted**: the processor sends it off and does not wait. It may arrive a microsecond later. If a driver must know that the store has arrived, it reads a register of the same device. The answer cannot overtake the store.

`fence` has two sets of letters, before and after: `r` and `w` for memory, `i` and `o` for input from and output to devices. `fence w,o` means: all stores to memory before it become visible before any store to a device after it. This is the fence before the bell in Section 15.4. A driver that reads data after a status register needs `fence i,r`.

Bugs of the third kind are ugly. A typical one: at the end of its interrupt handler, a driver tells the device to take back its request, and returns. The store is still under way. The interrupt line is still active, and the handler starts again, for nothing. The remedy is one load. Figure 33.1 shows both cases.

<figure>
<img src="../figures/fig33-1.svg" width="680" alt="Two timelines of an interrupt handler. Above, the handler stores the order to take back the request and returns at once. The store is still under way, the line is still active, and the handler starts again for nothing. Below, the handler also reads a register of the device. The answer comes only after the store has arrived and the line is low. Then it returns, and nothing starts again.">
<figcaption><b>Figure 33.1</b> Above, the handler returns while its store is still under way. Below, the load comes back only after the store has arrived.</figcaption>
</figure>

### Check yourself

1. A debugger shows the memory around an address, again and again. Why can this disturb a program that uses a serial port?
2. A driver stores 1 into a control register, then calls `wait_us(10)`, and then uses the device, which needs 10 µs after the store. Sometimes it fails. What is missing?
3. Why must a device register not be cached, even if only one processor uses it?

<details><summary>Answers</summary>

1. If the debugger reads the data register, it takes bytes out of the queue. The program never sees them.
2. The store is posted. The 10 µs may begin before it has arrived. Read a register of the device after the store, then a fence (`fence i,ir`), and then wait. Without the fence, the processor may look at the clock before the answer has come back.
3. The device changes the register without the cache knowing. The processor would see the old status forever. And a store would stay in the cache and never reach the device.

</details>

## 33.2 Polling and interrupts

### The price of asking

How does a program learn that the device is done? It can ask again and again: **polling**. Or the device calls: an **interrupt**. Chapter 12 showed the mechanism. Now we calculate.

A mouse sends 125 reports per second. A program asks for them 1,000 times per second, and each question is a load from a device register, say 0.5 µs. That is 0.05% of the processor. Nobody will notice.

A disk needs about 69 µs for a read. If the program waits for it in a loop, it loses 69 µs of computing. An interrupt costs perhaps 2 µs in all: the trap, saving registers, finding the driver, and the empty caches afterward. So the interrupt wins, if there is other work to do.

A network card at 100 Gbit/s receives a packet of 1,500 bytes every 0.12 µs. Interrupts for all of them would keep almost 17 processors busy. Polling finds a packet at almost every question. So polling wins.

In general, let an interrupt cost $C_i$ per event, and a question $C_p$, asked every $T$ seconds. Then the polling costs the share $C_p / T$ of the processor, no matter what happens, and interrupts cost $C_i \times r$ for *r* events per second. They are equal at

```math
r = \frac{C_p}{C_i \, T}
```

For $C_i$ = 2 µs, $C_p$ = 20 ns, and one question per microsecond, that is 10,000 events per second. (A question can cost as little as 20 ns if the answer lies in ordinary memory, as in the next section. These costs of 2 µs per interrupt and 20 to 100 ns per question are assumptions of realistic size, not measurements.) Below this rate, use interrupts, above it, polling. Figure 33.2 shows both costs.

<figure>
<img src="../figures/fig33-2.svg" width="680" alt="The share of a processor against the events per second, both on logarithmic scales. Polling costs 2 percent at every rate. Interrupts cost 2 microseconds per event and are equal to polling at 10,000 events per second. A mouse with 125 reports per second lies far to the left, a busy flash disk with 181,000 reads costs 36 percent with interrupts, and at 500,000 events per second a whole processor is full.">
<figcaption><b>Figure 33.2</b> Polling costs the same at every rate, and interrupts cost more with each event. Each step on both axes is a factor of 10.</figcaption>
</figure>

But the formula hides the second goal: **latency**. With polling, an event waits half a period on average. With an interrupt, it waits for the trap and perhaps for another handler.

### The mixtures

Real systems change between the two. Linux takes one interrupt, switches it off, and polls until the queue is empty (Section 12.8). Devices help with **coalescing**: the card interrupts after 32 packets, or after 50 µs, whichever comes first. That saves interrupts and costs latency. A cloud operator chooses these two numbers with care, since they appear in the latency of every customer.

And what if the device becomes so fast that an interrupt costs more than the wait? In 2012, Jisoo Yang, Dave Minturn, and Frank Hady at Intel asked this, with a prototype that stood in for a disk of the future. Their answer is in the title: "When Poll Is Better than Interrupt". For very fast devices, waiting in a loop finished each request sooner *and* used fewer processor cycles than going to sleep and being woken. The rule behind it is simple: do not leave for less time than it takes to go and come back. Flash disks have not reached this point: 69 µs is much more than 2 µs.

So keep two questions apart. *One request:* is it worth going away while I wait? *Many requests:* is something finished almost every time when I look? At 181,000 reads per second, interrupts would cost 0.36 of a processor, and one question per microsecond 0.02. So a busy flash disk is polled, or its interrupts are combined, although a single read is better awaited with an interrupt.

### Check yourself

1. An interrupt costs 3 µs. A device has 50,000 events per second. How much of a processor do the interrupts take? And with coalescing of 10 events?
2. The same device is polled every 5 µs at 50 ns per question. How much does this cost, and how long does an event wait on average?

<details><summary>Answers</summary>

1. 15%. With one interrupt for ten events, about 1.5%, plus the work for each event itself.
2. 1% of the processor. The wait is 2.5 µs on average.

</details>

## 33.3 DMA and rings

### Who carries the bytes?

Up to now, the processor carries each byte itself: load from the device, store to memory. A load from a device on PCIe takes around a microsecond, and only 4 or 8 bytes come with it. That is 8 MB per second. A disk with 7 GB per second cannot work like this.

So the device gets access to the memory itself. This is **direct memory access**, DMA. The processor says *what* and *where*, and the device reads and writes the main memory on its own. The processor is free in the meantime. Old computers had one central DMA controller for all devices. Today, each fast device brings its own, and small chips still have a shared one.

### The descriptor ring

How are the orders handed over? If they stand in registers, only one order can be given at a time, and each costs several slow stores. The solution, used by almost every fast device today, is a queue in ordinary memory.

An order is described by a **descriptor**: an address, a length, and some flags. The descriptors lie in an array that is used in a circle, the **ring**. The driver writes at one end, and the device reads at the other. Each side has a counter that only it may change. A second ring goes in the opposite direction and says what is finished.

<figure>
<img src="../figures/fig33-3.svg" width="680" alt="Driver on the left, memory in the middle, device on the right. The driver writes the descriptors, then an entry in the available ring, then its counter, and then rings the bell. The device reads the ring and the descriptors, writes the data and the status, then an entry in the used ring and its counter, and interrupts.">
<figcaption><b>Figure 33.3</b> One request. The bell is the only access to a device register. Everything else happens in memory.</figcaption>
</figure>

The steps for a read from the disk:

1. The driver writes the descriptors: where the order is, where the data shall go, where the status shall go.
2. It writes the number of the first descriptor into the next free place of the first ring.
3. **Fence.** Then it increases its counter. Now the request counts.
4. **Fence.** Then it rings the **bell**: one store to a register of the device.
5. The device reads the counter, the ring, the descriptors, and the order, all by DMA. It does the work and writes the data.
6. It writes the status, puts the number into the second ring, increases *its* counter, and interrupts.
7. The driver sees the new counter. **Fence.** Then it reads the number, the status, and the data, and frees the descriptors.

Without the first fence, the device could see the new counter before the new entry, and carry out an old order again. It would overwrite memory which belongs to somebody else by now. Without the second, the device could look before the counter has changed, find nothing, and go to sleep. The third stands between loads. Without it, the processor may have read the number or the data early, before the device wrote them.

Such errors appear perhaps once in a million requests. On x86, the processor keeps the order of stores, and that of loads. So there, only the compiler can cause them. This is why drivers written on a PC sometimes fail on Arm and RISC-V.

Look at what this design achieves. In the normal case, there is *one* store to the device per request, and it is posted, so nobody waits for it. If the driver has ten requests, it writes them all and rings once. And the driver learns the result by reading ordinary memory, which is even in its cache until the device writes. With polling, nobody ever *reads* a device register, the slowest operation of all. With an interrupt, the handler of our lab reads one and writes one, but once per interrupt, not once per request.

If the device is still busy with the ring, it needs no bell at all. It can say so with a flag in memory. But this trick is dangerous, even on x86. The driver increases its counter and then *reads* the flag. A load after a store to another address may be done first, on every common processor. Then the driver sees "still busy", while the device sees the old counter and goes to sleep. Nobody wakes it. A full fence is needed in between (`fence w,r`, or `mfence` on x86).

### A standard for all

The lab uses such a device. **Virtio** is a standard for devices of virtual machines, and disks and network cards in clouds often follow it or resemble it. It has the two rings, called *available* and *used*. The counters have 16 bits and simply overflow from 65,535 to 0. So one must compare them with `!=`, never with `<`.

**NVMe**, the standard for flash disks, has the same shape: a submission queue, a completion queue, and a doorbell for each. Up to 65,535 queues are allowed, with up to 65,536 entries each. So every core can have its own pair, and no locks are needed between them. Its predecessor for hard disks, AHCI, had one queue with 32 entries. That was enough for a device with an arm that moves for 10 ms.

### Whose copy is right?

The device reads and writes main memory. But the newest data may be in the cache (Section 27.3). Two things can go wrong:

- **The device reads old data.** The driver has written an order, but the block is dirty in the cache, and the memory does not have it yet.
- **The processor reads old data.** The device has written to memory, but the cache still has a copy from before.

Figure 33.4 shows both, and the instructions that help. The table below explains them.

<figure>
<img src="../figures/fig33-4.svg" width="680" alt="Two errors without coherent DMA. Left: the driver has written a new order, but it is only in the cache. The memory still holds the old one, and the device reads this. The remedy is cbo.clean before the device reads. Right: the device has written new data into the memory, but the cache still holds the old copy, and the processor loads this. The remedy is cbo.inval after the device has written.">
<figcaption><b>Figure 33.4</b> The two errors without coherent DMA. In both, one side reads the old copy (marked) while the new one lies one step away.</figcaption>
</figure>

On PCs and servers, hardware solves this. DMA accesses go past the caches, and the caches answer if they have the block. This is called **snooping**, and Chapter 42 explains it. Then DMA is **coherent**, and the driver needs only fences. Intel goes one step further: the network card writes directly *into* the last cache (*Data Direct I/O*), because somebody will read the packet at once.

On many small chips, and for some devices in phones, there is no such hardware. Then the driver must do it, with the instructions of the RISC-V extension Zicbom:

| before or after | instruction | effect |
|---|---|---|
| before the device *reads* | `cbo.clean` | write dirty blocks to memory, keep the copy |
| before the device *writes* | `cbo.inval` or `cbo.flush` | no dirty block may be left that would be written back later, over the new data |
| after the device has *written* | `cbo.inval` | throw the copy away, so that the next load goes to memory |

Why twice for a buffer that the device writes? Because the processor may have loaded a block in between, on a guess, although no instruction asked for it.

There is a nasty detail. The instructions work on whole blocks. If a buffer begins in the middle of a block, some other variable lies in the same block. `cbo.inval` then throws away a new value of this variable. So buffers for DMA must be aligned to blocks, and fill them.

### Devices and virtual addresses

A device with DMA uses physical addresses. Two problems follow. First, a buffer that looks like one piece to the program may be scattered over many frames (Section 31.1). So one request can have several descriptors, one per piece: *scatter-gather*. And the pages must be **pinned**: the kernel may not give their frames away while the device is still writing.

The second problem is trust. A device can write *anywhere*. A driver with an error in one address destroys the kernel. A device that is plugged in from outside could read all secrets.

The answer is a page table for devices, in a unit called **IOMMU**. The device uses virtual addresses of its own, and only what the kernel has mapped is reachable. This also lets a virtual machine use a real device directly. But it has a price, and it is the one of Chapter 31: the IOMMU has a TLB, and it can miss. In 2018, Rolf Neugebauer and colleagues measured this on Intel servers. They had switched large pages off for this test. As soon as a device used more than 256 KiB of buffers in turns, the throughput of small reads of 64 bytes fell by almost 70%. From this they concluded that the TLB had only 64 entries of 4 KiB. Transfers of 512 bytes and more lost nothing. One miss took about 330 ns. Their advice is familiar: large pages for the buffers.

### Check yourself

1. In which step does the memory of the buffer belong to the device, and when does it belong to the driver again?
2. A driver on a chip without snooping sends a packet. It writes the packet, executes a fence, and rings the bell. The other side receives nonsense. Why?
3. A program wants to compare the ring's 16-bit counters to find out how many requests are finished. `seen` is 65,530 and the counter of the device 4. How many?

<details><summary>Answers</summary>

1. From the moment when the counter is increased (step 3) until the number appears in the second ring (step 6). In between, the driver must not touch the buffer.
2. The fence orders the stores, but the data are still in the cache. The device reads main memory. `cbo.clean` for all blocks of the packet is missing, before the fence.
3. (4 − 65,530) mod 65,536 = 10. In C: `(uint16_t)(counter - seen)`.

</details>

## 33.4 The interrupt controller

### From many lines to one

A core has one external interrupt, but there are dozens of devices. In between sits the **interrupt controller**. The simple one of RISC-V is the **PLIC** (*platform-level interrupt controller*). For each source, it has a priority. For each core, it has a bit per source ("may this source interrupt me?") and a threshold: only priorities above it come through.

The handler does four things:

1. **Claim.** It reads a register of the PLIC and gets the number of the source with the highest priority. This read also takes the request, so if two cores are interrupted, only one gets it. The other reads 0 and goes home.
2. **Tell the device** that it was heard. The device then lowers its line.
3. **Do the work.** Take *everything* out of the ring, not just one entry.
4. **Complete.** It writes the number back. Only now can this source interrupt again.

The order of steps 2 and 3 matters. Suppose the handler first empties the ring and then confirms. When a request finishes just in between, the line is still active, so nothing changes. Then the confirmation takes the line down, for both requests. The last entry stays in the ring, and nobody calls. The program waits forever, or until the next request. Such a **lost interrupt** happens rarely, and only under load. If you confirm first, the worst case is one call too many. Figure 33.5 compares the two orders.

<figure>
<img src="../figures/fig33-5.svg" width="680" alt="Two timelines. Above, the handler first empties the ring and then confirms. Request 2 finishes in between, while the line is still active, and the confirmation takes the line down. Entry 2 stays in the ring, and nobody calls. Below, the handler confirms first. When request 2 finishes, the line becomes active again. The handler takes 1 and 2 out of the ring and is called once more for nothing.">
<figcaption><b>Figure 33.5</b> Request 2 finishes at the same moment in both cases. Above, the line is still active then, so nothing changes. Only the order of the two steps decides whether anybody notices it.</figcaption>
</figure>

### Messages in place of wires

A line per device has limits. The wires cost space, several devices must share a line, and the interrupt can arrive before the data. The last one is subtle: the DMA data travel through buffers on their way to memory, and the wire is a shortcut.

Modern devices therefore interrupt with a **store**: they write a number to a special address, like any other DMA write. This is a *message-signaled interrupt*, MSI. It travels the same way as the data, *behind* them, so it cannot arrive first. And a device can have many of them. A disk with one queue per core uses one for each, and sends it to the core that asked. RISC-V has this in its newer *Advanced Interrupt Architecture*.

The timer and the calls from one core to another do not go through the PLIC. A small unit beside each core is responsible for them, the *ACLINT* (older name: CLINT). We used it in Section 12.6.

### Check yourself

1. Two devices call at the same time, with the priorities 3 and 5. The threshold is 3. What happens?
2. Why does a handler read "claim" again at its end, in many systems?

<details><summary>Answers</summary>

1. The one with 5 is claimed first. The one with 3 does not interrupt the core, because its priority must be *above* the threshold. It stays pending. Careful: by the specification, the threshold does not filter the claim itself. A handler that claims again at its end gets this device, too.
2. If another device has called in the meantime, the handler can serve it at once and save the exit and a new entry.

</details>

## 33.5 Wires and protocols

### The shared bus

The simplest way to connect several parts is a **bus**: one set of wires for all. Everybody hears everything, and one speaks at a time. So somebody must decide who is next. This is **arbitration**. With fixed priorities, the last in the order can starve. With turns (*round robin*), each waits for at most one round.

And two sides with different speeds must agree when a value is valid. The usual answer is a **handshake** with two wires. The sender raises `valid`: "my data are here". The receiver raises `ready`: "I can take them". In a clock cycle in which both are 1, the data are transferred. There is one important rule: a sender must not wait for `ready` before it raises `valid`. If the receiver waits for `valid` at the same time, both wait forever. Figure 33.6 shows eight cycles.

<figure>
<img src="../figures/fig33-6.svg" width="680" alt="A handshake over eight cycles. Cycle 1: valid 0, ready 0. Cycle 2: valid 1, ready 0, A waits. Cycle 3: valid 1, ready 0, A waits. Cycle 4: valid 1, ready 1, A is transferred. Cycle 5: valid 1, ready 1, B is transferred. Cycle 6: valid 0, ready 1. Cycle 7: valid 1, ready 1, C is transferred. Cycle 8: valid 1, ready 0, D waits.">
<figcaption><b>Figure 33.6</b> A value moves only in the marked cycles, in which both wires are 1. A waits for two cycles. In cycle 6, the receiver is ready, but there is nothing to send.</figcaption>
</figure>

On a chip, the family **AXI** from Arm is built on this handshake. It has five channels, each with its own `valid` and `ready`: the address for reads, the data for reads, the address for writes, the data for writes, and the answer to writes. Address and data are separate, so many requests can be under way. Each has a number, an ID, and answers with different IDs may come in any order. **TileLink**, from Berkeley, is an open alternative that some RISC-V chips use. It can also carry the messages for coherent caches. For slow devices, there are simple buses with few signals, such as APB.

### Slow and simple: UART, SPI, I²C

Between chips on a board, wires cost more than time. Three old standards are found in almost every device with a processor:

| | wires | clock | typical speed | how a chip is selected |
|---|---|---|---|---|
| UART | 2 | none, both sides must agree | 115 kbit/s | only two partners |
| SPI | 3, and 1 per device | from the master | 10 to 100 Mbit/s | a wire of its own |
| I²C | 2 for all | from the master | 100 to 400 kbit/s, some faster | an address of 7 bits |

SPI is used for flash memory and displays, I²C for sensors and power supplies. I²C manages with two wires, because nobody ever drives a 1. A resistor pulls the wire up, and each partner can only pull it down. So two partners can never fight.

### Fast: serial links

For high speed, one might add more wires. The first PCs had buses with 32 and 64 parallel wires. But the wires are never equally long. The bits of one word arrive at different times, which is called **skew**. At 100 MHz, there is time to wait for the last one. At 10 billion bits per second, a bit lasts 0.1 ns, and in this time a signal travels about 1.5 cm on a board. No clock wire could fit to all data wires.

So fast links are **serial**. One bit after another goes over a pair of wires, and the receiver looks at the *difference* of the two, which cancels noise. There is no clock wire. The receiver finds the clock in the changes of the signal itself. This needs changes: after a thousand zeros in a row, it would be lost. So the sender recodes the data. The older code sends 10 bits for 8, chosen so that there are always enough changes. It costs 20%. In PCIe 3.0 to 5.0, the data are mixed with a pseudo-random pattern, and each group of 128 bits gets a header of 2 bits that always contains a change: 128b/130b, 1.5%.

**PCIe** is the network inside of computers. A pair of wires in each direction is a **lane**, and a link has 1, 2, 4, 8, or 16 of them. Each generation has doubled the speed or nearly so:

| generation | bits per second and lane | GB/s per lane | GB/s with 16 lanes |
|---|---|---|---|
| 3.0 (2010) | 8 billion | 0.98 | 15.8 |
| 4.0 (2017) | 16 billion | 1.97 | 31.5 |
| 5.0 (2019) | 32 billion | 3.94 | 63.0 |

PCIe 6.0 (2022) doubled the speed again, with four voltage levels, so two bits at a time. This causes more errors, so it sends fixed blocks of 256 bytes with error correction.

A link with 16 lanes has skew, too, between the lanes. But each lane recovers its own clock, so no bit is read at the wrong moment. The receiver holds the early lanes in small buffers until the late ones have come, and special patterns in the data show how to line them up.

The word "bus" in its history is wrong today. PCIe is a tree of point-to-point links with switches, and everything travels in **packets**. A store becomes a packet with address and data. A load becomes a request, and the answer is a packet of its own.

Each packet has a header, a number, and a checksum. For a write, they take 24 bytes. A transfer of 4 KiB is cut into packets of typically 256 bytes, so it loses about 9%, and up to 10% more goes to messages for flow control and confirmation. But with 64 bytes per packet, 27% is lost, and then there are the descriptors, the counters, and the bells, which are small packets, too. This is why vendors measure their disks with large blocks and their network cards with large packets. Figure 33.7 shows the first two losses to scale.

<figure>
<img src="../figures/fig33-7.svg" width="680" alt="256 bytes of data in packets, drawn to scale. In one packet, 24 bytes of header, number, and checksum are added: 9 percent of the link is lost. In four packets with 64 bytes each, four times 24 bytes are added: 27 percent is lost.">
<figcaption><b>Figure 33.7</b> The same 256 bytes of data in one packet and in four.</figcaption>
</figure>

Who gives a device its addresses? At the start, the firmware or the kernel asks at every possible place in the tree, through a separate *configuration space*. A device answers with the numbers of its maker and its type, and with the size of its registers. The kernel chooses a free range of physical addresses and writes its start into the device, into a *base address register*, BAR. From then on, the switches send accesses in this range to this device. On small chips, the addresses are fixed, and a table called *device tree* tells the kernel.

### The distance

The same paper of 2018 also measured the time. A read of 64 bytes by a device took 547 ns in the median on a server with a Xeon E5, and nearly always about the same. On a smaller Xeon E3 of the same generation, the median was 1,213 ns, and 1 of 1,000 took longer than 12 µs. The maximum was 5.8 ms. The authors could not find the reason with certainty. A program that sent a packet of 128 bytes through a network card and got it straight back waited about 1 µs, and PCIe was responsible for 900 ns of it.

So a device is five times further away than main memory. At 40 Gbit/s, a packet of 128 bytes arrives every 30 ns. A card that waits for its answer each time could not even handle one in ten. The next section shows the way out, which you know already from Chapter 28.

### Check yourself

1. A disk needs 7 GB/s. How many lanes of PCIe 4.0 does it need, and how many of 3.0?
2. A sender of a handshake waits until `ready` is 1, before it raises `valid`. With some receivers this works. With which does it not?
3. Why can a serial link with one pair of wires be faster than 32 parallel wires?

<details><summary>Answers</summary>

1. 7 / 1.97 = 3.6, so 4 lanes. With 3.0: 7.1, so 8 lanes. This is why the first disks of this speed came with PCIe 4.0.
2. With one that waits for `valid` before it raises `ready`. This is allowed for the receiver.
3. The parallel wires must wait for the slowest bit of each word, so the clock is limited by the differences between the wires. The serial link has no such differences, and its clock travels within the data.

</details>

## 33.6 Requests under way

### Little's law

A shop has 20 customers in it on average, and each stays 10 minutes. Then 2 customers per minute must come in. This is **Little's law**, proved by John Little in 1961:

$$N = X \times L$$

*N* is the number of requests under way, *X* the throughput, and *L* the time that each one takes. It holds for every system in which what goes in also comes out, no matter how it works inside.

A disk answers after 69 µs. A program that asks, waits, and asks again has *N* = 1, so it gets 1 / 69 µs = 14,500 reads per second. It cannot get more, even if the disk is almost idle.

We measured this on the SSD of our Mac, with random reads of 4 KiB and more and more threads. Each read was timed:

<figure>
<img src="../figures/fig33-8.svg" width="680" alt="Two curves against the number of requests under way. The throughput rises in proportion from 14 thousand reads per second to 181 thousand at 16 requests, reaches 256 thousand at 32, and then falls a little. The time per request stays near 69 microseconds until 8 requests and rises to 610 at 128.">
<figcaption><b>Figure 33.8</b> Random reads from the SSD of a MacBook Pro (M3 Max), from a file of 2 GB with the cache of the system switched off, with 1 to 128 requests under way. The times contain the file system. Left: the throughput. Right: the time for one request.</figcaption>
</figure>

| under way | 1 | 4 | 8 | 16 | 32 | 64 | 128 |
|---|---|---|---|---|---|---|---|
| thousand reads per second | 14 | 62 | 115 | 181 | 256 | 233 | 209 |
| µs per read | 69 | 65 | 70 | 88 | 125 | 275 | 610 |

Multiply rate and time in any column, and you get the number under way: 256,000 × 125 µs = 32. This curve has the same shape for every device, every server, and every road:

- **Left of the knee**, the device has reserves. More requests give more throughput, and each takes the same time. A flash disk consists of many chips that work side by side. One request uses one of them.
- **At the knee**, here between 16 and 32, something is busy all the time.
- **Right of the knee**, more requests only wait in line. The throughput stays the same or falls, and the latency grows in proportion.

But *what* is full? With 128 threads, each read cost 72 µs of processor time. For 209,000 reads per second, that is 15 of the 16 cores of this Mac. So here, the software may have been full before the disk. A curve shows *that* something is full, but not *what*. For this, one must look at each part.

So a statement like "this disk does 256,000 reads per second" is worthless without the number of requests under way and the latency. A manufacturer names the best throughput, at a high *N*, and the best latency, at *N* = 1. You cannot have both.

### Random arrivals

In our test, a new request started only when an old one had finished. The users of a service do not wait for each other. They come at random, sometimes several at once. Then a line forms even if the server is free most of the time. For the simplest model, with random arrivals, random times of service, and one server, the average time is

$$L = \frac{S}{1 - u}$$

*S* is the time without waiting, and *u* the share of time in which the server is busy. With *S* = 0.4 ms, a request takes 0.8 ms at 50%, 2 ms at 80%, 4 ms at 90%, and 8 ms at 95%. The last few percent of a server are the most expensive ones. This is why services are not run at 95%, and why companies watch the load of a service as closely as its speed. Figure 33.9 shows the curve.

<figure>
<img src="../figures/fig33-9.svg" width="680" alt="The average time of a request against the share of time in which the server is busy, for 0.4 milliseconds of work. At 0 percent: 0.4 ms. At 50 percent: 0.8 ms. At 80 percent: 2 ms. At 90 percent: 4 ms. At 95 percent: 8 ms. Close to 100 percent, the curve rises without a limit.">
<figcaption><b>Figure 33.9</b> The average time of a request with random arrivals, for <em>S</em> = 0.4 ms. From 90% to 95%, it doubles.</figcaption>
</figure>

### The price of software

Each of our reads took 6 to 10 µs of a processor, for the system call, the file system, and the driver, as long as there were at most 16 threads. At 181,000 reads per second, this is almost two whole cores. With hard disks, nobody cared: 10 µs are nothing against 10 ms. With flash, software becomes a noticeable part of the time, and for the network it is the largest part.

There are three answers, all in use. `io_uring` in Linux takes the idea of the ring one level up: two rings between program and *kernel*, so that one system call, or none, can start many requests (Section 12.8). *Kernel bypass* maps the registers and rings of a device directly into a program, which polls. The libraries DPDK and SPDK do this, and many companies use them for storage and for packets. And one can move work into the device: network cards calculate checksums and cut large pieces into packets.

### Check yourself

1. A network card must deliver 12.5 GB/s to a program in a different city, with a round trip of 20 ms. How much data must be under way?
2. A disk reaches 1,000,000 reads per second at 80 µs. How many must be under way? How many cores does the software need at 5 µs per read?
3. In the table, at which *N* would you run a database that must answer within 100 µs?

<details><summary>Answers</summary>

1. 12.5 GB/s × 0.02 s = 250 MB. If the buffers on both sides are smaller, the line stays partly empty.
2. 80, and 5 cores.
3. At 16. It gives 181,000 of at most 256,000 reads per second, and each takes 88 µs. At 32, the limit is broken. And 88 µs is the average: if 100 µs must hold for nearly all requests, choose less.

</details>

## Summary

- Device registers look like memory but are not. Reads can have effects, and order matters. `volatile`, `fence`, and sometimes a read back are needed.
- Polling costs the same whether something happens or not. Interrupts cost per event. Fast systems use an interrupt to begin and polling to continue.
- Fast devices fetch their orders from a ring in memory by DMA. One fence stands before the driver's counter, one before the bell, and one after reading the device's counter.
- Either the hardware keeps DMA and caches coherent, or the driver cleans and invalidates whole blocks.
- An IOMMU protects memory from devices. Its TLB can miss.
- A handler confirms first, and then empties the whole ring.
- Fast links are serial, carry their clock in the data, and transport packets. Small transfers lose much to headers.
- Little's law: requests under way = throughput × latency. Behind the knee, only the latency grows. With random arrivals, it grows already before: $S / (1 - u)$.

This chapter leaves out hard disks, flash memory from the inside, and RAID, which are in Chapter 34; USB and Thunderbolt; and the design of networks on a chip (Chapter 42 has a part of it).

## Lab 33. A driver for a real protocol

The files are in [lab-33.zip](https://leorium.com/arch/downloads/lab-33.zip). The simulated machine has a disk that follows the virtio standard, and it really reads your rings by DMA. The same driver would work in a virtual machine. `disk.h` describes everything that you need. `sh run.sh` runs 21 tests.

1. **Predictions.** Answer the five questions first.
2. **Start.** Write `disk_init`. Two sides that do not trust each other must agree on what both can do. Pay attention to the order.
3. **Requests.** Write `disk_start` and `disk_done`, for up to eight requests at once. The tests record all your accesses. They check that your ring was complete at a barrier, before your counter grew, and that `disk_done` has a barrier. (They cannot see whether it stands in the right place there.) The simulator itself would not notice such errors, because it executes loads and stores in order.
4. **Interrupts.** Write `irq_init` for the PLIC, and `on_interrupt`.
5. **Numbers.** Write `queue_depth` and `break_even`.
6. **To think about.** How would you change the driver so that eight requests need only one bell? What does this do to the latency of the first request? Then measure the disk of your own computer with `extra/ssd.c` (it is written for a Mac), and find its knee.

<details><summary>Hints</summary>

- Part 2: write each new value of `STATUS` with all bits that were set before.
- Part 3: the flags of the data descriptor differ between reading and writing. "The device writes" means: into memory.
- Part 3: a finished request must free its place, also if it ended with an error.
- Part 3: the test with 70,000 requests fails after 65,535? Look at how you compare the counters.
- Part 4: several requests can finish before the handler runs. There is still only one interrupt.

</details>

## Quiz 33

Allow 45 minutes, on paper, without a computer. Questions 9 to 12 are of the kind that a graduate course asks.

1. Name two things that a processor may do with loads from memory, but not with loads from a device register.
2. What does "posted" mean for a store to a device, and what follows for a driver?
3. An interrupt costs 2 µs, a question 100 ns. A program asks every 10 µs. From which rate of events on is polling cheaper?
4. Why does a driver for a ring rarely read registers of the device?
5. What does each of the three fences in Section 33.3 prevent?
6. A PCIe 5.0 link has 8 lanes. How many GB/s does it carry in one direction?
7. Why does a serial link need a code like 128b/130b?
8. A device can do 500,000 operations per second at 40 µs each. How many must be under way?
9. A chip has no coherent DMA and cache blocks of 64 bytes. A driver receives data into a buffer of 100 bytes in the middle of a struct. List what can go wrong, and give the rules for a correct driver.
10. Compare two designs for the way back, from the device to the driver: (a) the device sets a flag in the descriptor itself; (b) a second ring with the numbers of finished requests. Think about cache misses, requests that finish out of order, and who writes to which block.
11. A storage server has 8 disks. Each does 800,000 reads per second of 4 KiB at 100 µs, with 4 lanes of PCIe 4.0. The network has 100 Gbit/s. The server has 16 cores, and the software takes 6 µs of a core per read. Where is the bottleneck? Calculate the maximum of reads per second for each part. What would you change first?
12. A team sees the following with their service: at 60% load, a request takes 1 ms, at 90% load 4 ms, at 97% load 15 ms. They want to add more threads. Explain with Little's law and the curve of this chapter what will happen. What are better proposals?

<details><summary>Answers</summary>

1. For example: load early on a guess, fetch neighbors in advance, answer from the cache, repeat a load.
2. The processor sends it off and does not wait for its arrival. If the driver must know that it has arrived, it reads a register of the same device.
3. $C_p / (C_i T)$ = 0.1 / (2 × 10) per µs = 5,000 events per second.
4. A read must wait for the answer, around a microsecond. The state is in ordinary memory instead, where the device writes it by DMA.
5. The first prevents the device from seeing the new counter before the new entry, so that it would carry out an old order. The second prevents it from seeing the bell before the counter, so that it would find nothing to do and sleep. The third prevents the driver from reading an entry or data that were loaded before the device wrote them.
6. 8 × 3.94 = 31.5.
7. The receiver recovers the clock from the changes of the signal. The code guarantees that there are enough of them.
8. 20.
9. The buffer shares its first and last block with other fields of the struct. (a) If such a block is dirty and written back after the DMA, it overwrites received data. (b) If the driver invalidates the block, it destroys new values of the other fields. (c) If it does not, it may read old data. (d) A guess of the processor can load a block during the transfer. Rules: buffers aligned to 64 bytes, with a length rounded up to a multiple of 64, and nothing else in them; flush or invalidate before the start; do not touch during the transfer; invalidate afterward, before the first load.
10. (a) The driver must look at the descriptors in the order in which it gave them. If a later one finishes first, it must search. The device writes into blocks that the driver also writes, so the block travels back and forth between them. But there is only one memory area, and if everything finishes in order, one block read shows both the flag and the length. This suits network cards that receive. (b) The driver reads one place, no matter in which order things finish, and each side writes only its own blocks. The price is one more area, and one more miss. This suits disks. (Virtio 1.1 has added a form of (a), the "packed" ring, for devices that suffer from the number of PCIe accesses.)
11. Disks: 8 × 800,000 = 6.4 million. PCIe per disk: 800,000 × 4 KiB = 3.3 GB/s of 7.9, enough. Network: 12.5 GB/s / 4,096 = 3.05 million, less in practice because of headers. Software: 16 cores / 6 µs = 2.67 million. This is the smallest number, so the software is the bottleneck. First change: cheaper software (rings with batches, polling, or kernel bypass). But it helps only up to the 3.05 million of the network, 14% more. Then a faster network is needed, and with it much cheaper software: all disks together would take 38 cores at 6 µs. More disks are useless.
12. The numbers are close to $S / (1 - u)$ with *S* = 0.4 ms: 1, 4, and 13 ms. Near full load, a small increase makes the latency grow quickly. More threads put more requests under way. If the processors or a lock are busy, the throughput *X* stays the same, and by *N* = *X* × *L*, only *L* grows. It would help only if the threads wait for something with reserves, such as a disk left of its knee. Better: find what is busy; make the work per request smaller; add machines; limit the number of requests that are let in, and refuse others early; keep the load below, say, 70%.

</details>

If you missed question 1 or 2, read Section 33.1 again. For 3, read 33.2, for 4, 5, 9, and 10, read 33.3, for 6 and 7, read 33.5, and for 8, 11, and 12, read 33.6.

## Key terms

| term | 中文 | meaning |
|---|---|---|
| memory-mapped I/O (MMIO) | 記憶體映射輸入輸出 | device registers with addresses like memory |
| idempotent | 冪等 | can be repeated without a further effect |
| posted write | 先行寫入 | a store that is sent off without waiting for its arrival |
| polling | 輪詢 | asking again and again |
| interrupt coalescing | 中斷合併 | one interrupt for several events |
| direct memory access (DMA) | 直接記憶體存取 | the device reads and writes memory itself |
| descriptor, ring | 描述子、環形佇列 | description of a piece of memory; circular queue of them |
| doorbell | 門鈴暫存器 | register that tells the device to look into the ring |
| coherent DMA | 一致性 DMA | the hardware keeps caches and device accesses consistent |
| IOMMU | 輸入輸出記憶體管理單元 | page tables for devices |
| interrupt controller | 中斷控制器 | collects the interrupts of devices and sorts them by priority |
| arbitration, handshake | 仲裁、交握 | deciding who may use a bus; agreeing on the moment of transfer |
| skew | 時序偏移 | different arrival times of bits that were sent together |
| lane | 通道 | one pair of wires in each direction |
| Little's law | 利特爾法則 | requests under way = throughput × latency |

## References

1. RISC-V International, *The RISC-V Instruction Set Manual, Volume II: Privileged Architecture*, version 20250508, 2025. Section 3.6, "Physical Memory Attributes", pp. 60–66.
2. RISC-V International, *The RISC-V Instruction Set Manual, Volume I: Unprivileged Architecture*, version 20260120, 2026. Section 2.7, "Memory Ordering Instructions" (the instruction `fence`), pp. 35–36.
3. *RISC-V Platform-Level Interrupt Controller Specification*, version 1.0.0, RISC-V International, 2023. Chapter ["Interrupt Claim Process"](https://docs.riscv.org/reference/plic/v1.0.0/plic-claims.html), where the rule about the threshold is.
4. Michael S. Tsirkin and Cornelia Huck, editors, [*Virtual I/O Device (VIRTIO) Version 1.2*](https://docs.oasis-open.org/virtio/virtio/v1.2/virtio-v1.2.html), OASIS Committee Specification 01, July 2022. Section 2.7, "Split Virtqueues". The disk of the lab follows version 1 of this standard. The section describes the two rings and is worth reading after the lab.
5. Rolf Neugebauer, Gianni Antichi, José Fernando Zazo, Yury Audzevich, Sergio López-Buedo, and Andrew W. Moore, "Understanding PCIe Performance for End Host Networking", *SIGCOMM 2018*, pp. 327–341. [doi:10.1145/3230543.3230560](https://doi.org/10.1145/3230543.3230560). Worth reading in full. A model of the protocol, a tool, and measurements that look into the servers from the side of the device. The servers are of 2012 to 2017, and their successors have faster links and larger TLBs in the IOMMU.
6. Jisoo Yang, Dave B. Minturn, and Frank Hady, ["When Poll Is Better than Interrupt"](https://www.usenix.org/conference/fast12/when-poll-better-interrupt), *FAST 2012*. The device is a prototype with DRAM, not a product. This book relies on its abstract and on descriptions of it.
7. John D. C. Little, "A Proof for the Queuing Formula: L = λW", *Operations Research* 9(3), 1961, pp. 383–387. [doi:10.1287/opre.9.3.383](https://doi.org/10.1287/opre.9.3.383).
