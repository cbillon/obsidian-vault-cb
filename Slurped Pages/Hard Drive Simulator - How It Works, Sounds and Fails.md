---
link: https://bitrotlab.com/hdd-simulator/
site: bitrotlab
excerpt: "An interactive hard drive simulator: watch a 10-platter drive spin up,
  read, copy and fail, and hear what each sound means, from the normal clicks of
  a working drive to the click of death. It never touches your own files."
slurped: 2026-12-14T07:43
title: "Hard Drive Simulator: How It Works, Sounds and Fails"
---

Hard drive simulator

## Inside a hard drive.

An interactive cutaway of a simulated 10-platter hard drive. It never touches your own files.

Drive off

Cylinder

—

Head

—

Sector

—

Sound tuning

Master volume

Spindle

Spindle whine

Actuator

Keep playing in background

Power

0 RPM

Parked

Listening guide

## What you're hearing

Every sound on this page is made live in your browser from what the simulated drive is doing. Nothing is a recording. Real drives differ from model to model, so take these as a guide to what each sound means, not to exactly how yours should sound.

1. ### A rising hum, a steady whine, then a few soft clicks
    
    The spindle motor brings the platters up to 7,200 RPM, in about 12 seconds in this model. Then the heads move off their parking ramp onto the disks, and a short burst of clicks follows while the drive checks that it can find its tracks.
    
2. ### Ticking and chatter while it works
    
    Each tick is the actuator arm jumping to another track. Scattered small reads, like opening apps or browsing folders, chatter the most. Reading one large file in order is almost silent, because the arm barely moves.
    
3. ### One firm click after a quiet spell
    
    The heads parking: they slide back up onto the ramp, clear of the disks. In this model that happens after two minutes without work, and whenever the power goes off. It's normal, and you'll hear the heads load again when there's work to do.
    
4. ### The same small movement, again and again, then a pause
    
    A drive trying to read a damaged sector. It nudges the heads, rereads the same spot a few times, then gives up and reports the sector as unreadable. Whatever file that sector belonged to now has a hole in it.
    
    If a real drive starts doing this, copy what matters off it while it still reads.
    
5. ### Click, whir, click, over and over
    
    The click of death. The heads move out over the disks, fail to lock onto a track, and go back to the ramp with a click before trying again. While a drive is stuck like this, it can't read anything at all.
    
    If a real drive starts doing this, switch it off and leave it off, and don't run repair tools on it. If the files matter, a data recovery lab is the next step.
    

Why it matters

## What this means for your files

### A bad sector takes a piece of a file

One 4 KiB sector the drive can't read back is 4 KiB missing from whatever file was stored there. In a JPEG photo, that typically shows as garbled, shifted rows from that point down. A lost piece only comes back if something was kept to rebuild it.

[Watch a damaged picture get repaired →](https://bitrotlab.com/how-parity-works/)

### A dead drive takes all of them

A drive that can't find its tracks can't give back any file on it. What saves you then is a copy somewhere else, and how likely you are to need it depends on your drives and your backups.

[Work out your odds of losing files →](https://bitrotlab.com/backup-odds/)

A bad sector is the loud kind of failure: the drive notices, retries, and says so. The quiet kind, where a file changes and nothing reports it, is [what the rest of this lab is about](https://bitrotlab.com/blog/why-bitrotlab/).

Read next

- [**How parity gets lost pieces of a file back**A total, a missing number, and why a few extra strips can rebuild a damaged picture.](https://bitrotlab.com/blog/how-parity-repair-works/)
- [**The most reliable hard drive? There's no perfect one.**What Backblaze's failure data says, and why a second copy does more than a better drive.](https://bitrotlab.com/most-reliable-hard-drive/)
- [**Why one backup somewhere else beats three at home**Three copies at home trail two copies in two places, by about 30 times.](https://bitrotlab.com/blog/one-offsite-backup-beats-three-at-home/)

Questions

## Questions and answers

Is this a recording of a real drive?

No. Every hum, tick and click is made live in your browser from what the simulated drive is doing at that moment. That's why a long seek sounds longer than a short one, and why no two minutes sound quite the same. In short: nothing is pre-recorded; every sound is synthesized live.

Does it read or change anything on my computer?

No. The drive, its files and the person using it are all simulated. Nothing here reads, writes or sends anything from your own devices. (Like any web page, the page itself is loaded into your browser so it can be shown, but that's all.)

Which drive is it based on?

A modern 10-platter, 7,200 RPM data-center drive. Its size, speed and transfer rate come from the maker's published figures; internal measurements such as platter spacing and arm length aren't published, so those are estimates. _Dimensions, timing and sources_, below, lists which is which. You can try to make it sound like your favorite (or least favorite) drive by playing with the _Sound tuning_ settings.

How close is it to a real drive?

The timing is close: an average jump across the disk takes about 7.5 ms and the wait for the right spot to come round about 4 ms, within a few percent of the published figures for drives like it. The shape of the sounds is our best effort, and the failure scenarios show what a drive does in those situations; they aren't recordings of a particular failure. Real drives run sophisticated firmware; this is a simulation, made to give you the sound and feel of one.

Why does my own drive sound different?

Every model sounds a little different: platter count, speed, case and even where the drive is mounted all change the sound. Take the simulator as a guide to what each kind of sound means, not to exactly how yours should sound. Also, you've probably never heard your drive with the top of its case open, and you shouldn't: an opened drive doesn't keep working for long...

My drive is clicking. What should I do?

Soft ticking while it works, and a single click when it goes quiet, are normal. If it keeps retrying the same thing, copy what matters off it while it still reads. If it clicks over and over and won't read at all, switch it off and leave it off, and don't run repair tools on it; if the files matter, a data recovery lab is the next step.

Why can't I hear anything?

Sound only starts once you choose it: press _Sound_ (it turns green) or start with sound from the welcome box. Slow motion mutes it. On an iPhone or iPad, the page asks to play even in Silent Mode; if you still hear nothing, turn Silent Mode off (with the side switch or Action button, or in Control Center) and check the volume.

Can I share what I'm looking at?

Yes. _Share_, in the controls, copies a link to the scenario, camera angle and sound settings you have now; whoever opens it starts from the same place. You can use it to share with others, or bookmark it to keep your favorite settings.

Dimensions, timing and sources

Case envelope

The cutaway models a modern 10-platter drive. Its 146.7 × 101.85 × 26.1 mm case envelope (L × W × H) comes from a reference design [[1]](https://bitrotlab.com/hdd-simulator/#source-1).

Internal dimensions

The 94.8 mm platter diameter, 1.82 mm platter pitch and 64 mm pivot-to-head reach are estimates. Exploded view increases the layer spacing in the Angled and Side views so the stack and heads can be inspected.

Head parking and cabling

The ramp stays bolted to the casting. The suspension tabs glide onto it as the heads park. The moving flex circuit connects through the base to the logic board underneath [[2]](https://bitrotlab.com/hdd-simulator/#source-2) [[3]](https://bitrotlab.com/hdd-simulator/#source-3).

SATA connectors

The drive-side connector has a wide 15-contact power segment and a narrow 7-contact data segment. The placement and spacing follow the reference drawings. The casting recess, jumper block and factory diagnostic contacts are illustrative [[4]](https://bitrotlab.com/hdd-simulator/#source-4) [[5]](https://bitrotlab.com/hdd-simulator/#source-5).

Power cycle

The modeled spindle peaks near 7,250 RPM after about 12 s, then settles at 7,200 RPM. A brief burst of clicks illustrates calibration after the heads load. The exhibit caps the remaining startup wait at 3 s. The overshoot and 9 s spin-down are illustrative. Displayed RPM refers to the drive, even in slow motion [[6]](https://bitrotlab.com/hdd-simulator/#source-6) [[7]](https://bitrotlab.com/hdd-simulator/#source-7).

Transfer model

The drive services one transfer at a time. The seek curve, settling times and zone layout are estimates. The model uses the physical sector count and published peak sustained transfer rate of a 24 TB reference drive [[8]](https://bitrotlab.com/hdd-simulator/#source-8) [[9]](https://bitrotlab.com/hdd-simulator/#source-9).

Example workloads

Sequential read follows consecutive blocks within each sample file (1 GiB, 512 MiB and 256 MiB), then seeks to the next file elsewhere on the disk. Browse folder uses a synthetic mix of clustered metadata reads, scattered preview reads and pauses between batches [[10]](https://bitrotlab.com/hdd-simulator/#source-10).

Unloaded idle

The exhibit parks the heads after two simulated minutes in Idle. Brief pauses keep the heads over the disk. The timer and the 1.5 s wake-up from unloaded idle use published reference values [[11]](https://bitrotlab.com/hdd-simulator/#source-11) [[12]](https://bitrotlab.com/hdd-simulator/#source-12).

Simulated use presets

A synthetic user revisits folders and apps, opens files (now and then a large one of 0.5 to 2 GiB, like a video), and occasionally copies the last file opened. Default shifts between low, typical and high activity and mixes in longer folder scans, reads, and idle breaks. About one in 500 actions encounters a damaged sector during a file read. A same-disk copy alternates reads and writes through a simulated buffer of up to 16 MiB.

Bad-sector retries

The demo reads nearby sectors, rereads one damaged sector three times, then reports an uncorrectable data error (UNC). The next simulated host read starts past that sector. The retry timing and visible arm nudges are illustrative [[13]](https://bitrotlab.com/hdd-simulator/#source-13).

Click of death

The heads move slowly off the parking ramp and fail to lock onto an outer track. They return fully to the ramp with a click, then pause before trying again. The spindle stays at speed. The timing and whine are illustrative [[14]](https://bitrotlab.com/hdd-simulator/#source-14).

RPM readout

Brief excursions of a few RPM illustrate spindle-speed variation. The size and timing of these excursions are modeled [[15]](https://bitrotlab.com/hdd-simulator/#source-15).

### Sources

1. [HC580 SATA reference drawing](https://documents.westerndigital.com/content/dam/doc-library/en_us/assets/public/western-digital/product/data-center-drives/ultrastar-dc-hc500-series/product-manual-ultrastar-dc-hc580-sata-oem-spec.pdf#page=35)
2. [WD ramp-loading photos](https://documents.westerndigital.com/content/dam/doc-library/en_us/assets/public/western-digital/collateral/white-paper/loadunload-white-paper-final.pdf#page=5)
3. [Seagate head-stack drawing](https://www.seagate.com/www-content/support-content/samsung/internal-products/spinpoint-m-series/en-us/docs/100772113c.pdf#page=29)
4. [WD connector drawing](https://documents.westerndigital.com/content/dam/doc-library/en_us/assets/public/western-digital/product/data-center-drives/ultrastar-dc-hc500-series/product-manual-ultrastar-dc-hc580-sata-oem-spec.pdf#page=37)
5. [SATA-IO plug drawing](https://sata-io.org/system/files/specifications/SerialATA_Revision_3_5_Gold.pdf#page=104)
6. [WD reference timings](https://documents.westerndigital.com/content/dam/doc-library/en_us/assets/public/western-digital/product/data-center-drives/ultrastar-dc-hc500-series/product-manual-ultrastar-dc-hc580-sata-oem-spec.pdf#page=23)
7. [Spindle speed control](https://patents.google.com/patent/US9147428B1/en)
8. [Disk modeling research](https://www.pdl.cmu.edu/Publications/HTML-Papers/DiskModeling/i.shtml)
9. [WD recording specifications](https://documents.westerndigital.com/content/dam/doc-library/en_us/assets/public/western-digital/product/data-center-drives/ultrastar-dc-hc500-series/product-manual-ultrastar-dc-hc580-sata-oem-spec.pdf#page=21)
10. [How NTFS stores file metadata](https://learn.microsoft.com/en-us/windows/win32/fileio/master-file-table)
11. [WD SAS idle timer](https://documents.westerndigital.com/content/dam/doc-library/en_us/assets/public/western-digital/product/data-center-drives/ultrastar-dc-hc500-series/product-manual-ultrastar-dc-hc580-sas-oem-spec.pdf#page=173)
12. [WD SATA operating modes](https://documents.westerndigital.com/content/dam/doc-library/en_us/assets/public/western-digital/product/data-center-drives/ultrastar-dc-hc500-series/product-manual-ultrastar-dc-hc580-sata-oem-spec.pdf#page=24)
13. [WD drive error register](https://documents.westerndigital.com/content/dam/doc-library/en_us/assets/public/western-digital/product/data-center-drives/ultrastar-dc-hc500-series/product-manual-ultrastar-dc-hc580-sata-oem-spec.pdf#page=50)
14. [Seagate guide to drive sounds](https://www.seagate.com/support/kb/identifying-hard-drive-sounds-and-determining-what-they-mean/)
15. [HDD spindle variation measurements](https://patentimages.storage.googleapis.com/49/a9/4d/c580b5596627ec/US9257135.pdf#page=44)