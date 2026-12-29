<!-- publish: 2026-12-29 -->
# The last byte of the keyboard, or how we spent autumn teaching an ASUS SL101 to watch television

Someone got Debian 11 running on an ASUS Eee Pad Slider with RootBind. Neither the touchscreen nor the sliding keyboard worked. Which TWRP and kernel, they wanted to know, had got us to Debian 13?

Here’s the [mail I sent to the kernel list in October](https://lists.openwall.net/linux-kernel/2026/10/20/658). The important part is quite short. On a real SL101, running **Debian 13 armhf with the 7.0.1 postmarketOS Grate kernel and the v12 ASUS Transformer EC series**, we got key events from the keyboard and contacts with coordinates from the maXTouch touchscreen.

The controller identified itself as ASUS-EP102-DOCK, firmware SL101-0202. That’s a useful string to look for in your boot log.

I can’t give you a magic TWRP version. By the time we could type, recovery had dropped out of the picture. I can, however, show you the four bytes that explain a good deal of what went wrong with our keyboard.

```text
03 09 fa aa
```

Keep an eye on the last one.

If you’re sitting in front of a Slider with an SSH connection and approximately one evening to spare, start with the hands-on section below. The rest is how we ended up with two tablets, two Linux distributions, a little desktop of our own and several mutually incompatible answers to the question “how many frames per second?”

## A tablet that comes with its own test equipment

The beautiful thing about the Slider is that you push the screen up and there’s a whole keyboard underneath. This also makes it particularly difficult to declare victory when Linux boots, displays a login prompt and sits there waiting for you to type something.

We started with RootBind. Reusing the Android-era boot machinery made sense while we were still figuring out how to get back into the machine. The Debian system we eventually debugged had U-Boot reading an extlinux entry, a native ARM zImage, a device tree for the **SL101**, and Debian Trixie on an ext4 microSD partition. Debian’s systemd was PID 1. The early working kernel was 6.18.45. The 7.0.1 Grate test came later.

There were two routes to a U-Boot prompt. One tablet had persistent U-Boot. On September 21 we also got a Slider out of a TWRP boot loop via Tegra APX, Fusée Gelée and a temporary U-Boot in RAM. We’d left ourselves three seconds of boot delay. Three seconds is a generous amount of time once you’ve experienced the alternative.

The useful property of the RAM route was that we could try a bootloader without first committing to replacing the ASUS one. Power off and that copy of U-Boot is gone. Of course anything the system subsequently writes to storage stays written. Permanent replacement is a separate, destructive operation. Assume you’ll lose the normal Android boot path if you take it.

And then we acquired a particularly convincing way of fooling ourselves. In one working Nura setup, the tablet loaded a **6.18.45 kernel in an Android boot image from internal storage** and mounted the root filesystem from SD. The card had an impeccably plausible extlinux configuration. You could edit it all afternoon.

The question to ask after every reboot is *which kernel just started?*

## A rough bench guide for the next Slider

This is a route through the bring-up, with a stopping point before any permanent installation. You’ll need a Linux host, a data cable, a spare microSD, a charged tablet and a way to get a shell without either built-in input device. Set up SSH on a trusted network before you need it. Keep the original card and recovery material intact. Our lab cards contained machine identities and keys, so there’s no clone of one here to download.

### 1. Get a baseline while the existing installation still boots

Run this on the tablet. Save the output on the host. Compare it again after changing the boot path.

```sh
cat /etc/os-release
uname -a
cat /proc/cmdline
findmnt -no SOURCE,FSTYPE /
lsblk -o NAME,SIZE,FSTYPE,LABEL,MOUNTPOINTS
if test -r /proc/device-tree/model; then
    tr -d '\000' </proc/device-tree/model
    echo
fi
ls -ld "/lib/modules/$(uname -r)"
grep -E '^(N:|H:)' /proc/bus/input/devices
sudo dmesg | grep -Ei 'asus|asusec|serio|atkbd|maxtouch|mxt|i2c'
```

If both input devices already have event nodes, skip ahead to testing them. That could save you a kernel build. If the device tree identifies a TF101, stop and sort that out first. There’s an impressive amount of shared hardware between the Transformer and the Slider. The interesting bits are where they disagree.

### 2. Assemble one coherent SD boot

On the host, start with the [board repository](https://github.com/fkr-0/sl101_linux) and its [early Debian build and keyboard notes](https://github.com/fkr-0/sl101_linux/blob/main/docs/sl101-native-debian-keyboard.md). Those describe the 6.18.45 work. For the later input result use the Grate tree and EC series identified in the October mail. Check which patches your tree already has before applying anything.

Prepare a Debian 13 **armhf** root filesystem on the spare ext4 card. A host-side bootstrap needs either native ARM execution or working ARM emulation for the second stage. Give the system a user, networking, firmware for your hardware and a way back in. Put the kernel’s own modules under the card’s /lib/modules, and its zImage and matching SL101 DTB under /boot. Keep a known-good menu entry.

For U-Boot reading the same partition as the root filesystem, a test stanza in /boot/extlinux/extlinux.conf looks like this. Adapt the filenames to your build and replace the placeholder with the partition’s PARTUUID from lsblk -o NAME,PARTUUID on the host. Keep any necessary console arguments from your working entry.

```text
LABEL slider-test
    MENU LABEL SL101 test kernel on SD
    LINUX /boot/zImage-ec-current
    FDT /boot/tegra20-asus-sl101-ec-current.dtb
    APPEND root=PARTUUID=REPLACE_ME rootfstype=ext4 rootwait rw
```

This assumes the kernel can reach the card and mount ext4 without an initramfs. If your build depends on one, install it and add its INITRD line. Don’t copy a lab machine’s mmcblk number on faith.

### 3. Try the temporary path first

On our powered-off unit, Power plus Volume Up entered APX. Check with lsusb on the host. The screen can remain black. Our chain used Fusée Gelée with an nvflash miniloader to load an SL101 U-Boot into RAM. Volume Down during U-Boot brought up the menu, where we could select microSD or the console. If you already have working U-Boot, go straight to the SD entry.

This is where you need the exact board payload and a recovery plan for your unit. I’m leaving the payload invocation out because I can’t offer a verified, self-contained bundle for a stock tablet. If you’re missing it, take the board identification and boot history to the [Tegra group on Matrix](https://matrix.to/#/#postmarketOS-on-tegra:matrix.org) or [Telegram](https://t.me/pmos_on_tf). There’s no need to write BCT or EBT to diagnose a missing keyboard.

Once Linux is up, repeat step 1. Check the running release, board model, root partition and modules together. During keyboard development we could use kexec from a working Linux session to shorten this loop. A successful kexec still leaves a cold boot to test.

### 4. Test the switches before the desktop

On Debian, install evtest if you need it. Run it twice, choosing one device each time.

```sh
sudo apt install evtest
sudo evtest
```

Press and release a letter on the AT keyboard. Look for EV_KEY with values 1 and 0. Then touch opposite corners of the maXTouch panel and look for changing absolute X and Y coordinates. Keep your passwords out of the recording.

- **No keyboard node** — check the EC probe, interrupt and serio registration. A working touchscreen tells you very little about this path.
- **No touch node** — check the maXTouch probe and the board description independently.
- **Both produce events** — move up to libinput, seat assignment and the compositor. Under Sway, compare swaymsg -t get_inputs with swaymsg -t get_outputs. If the wrong corner lights up, check output mapping and rotation before changing the kernel.

If you write back with just three things, make them the running kernel, the device-tree model and those two event tests. Redact identifiers and network details before posting logs.

## What happened to aa?

The keyboard is behind an ASUS/Nuvoton embedded controller. Linux talks to the EC over I²C. The EC presents enough of a PS/2 conversation for the usual Linux atkbd driver to take over. Before a single letter can emerge, the two sides have to agree that a keyboard exists.

On our Slider the EC and DockRAM addresses were 0x19 and 0x1b. Describing them and the interrupt and request lines in the device tree got us a probe. Then the protocol got interesting.

First, the event window at register 0x6a was eight bytes. The driver we were testing asked for 32. Second, some replies to keyboard commands arrived without the KEY/KBC status bits the receive path expected. Filtering on those bits could throw away the acknowledgement to a command we’d just sent.

Then came the tiny regression that made the whole thing memorable. Here’s the essence of the packet arithmetic from the v10 investigation, runnable on any machine.

```python
packet = bytes.fromhex("03 09 fa aa")
length, status = packet[:2]
assert length == len(packet) - 1
payload = packet[2:2 + length - 1]
print(payload.hex(" "))  # fa aa
```

The length counts the status byte and both data bytes. Subtract two and you forward only fa. That’s the ACK. The aa that says the keyboard passed its self-test is still sitting in your buffer. From the point of view of the driver waiting for it, the keyboard has gone quiet.

There’s something very satisfying about being able to explain a completely dead keyboard by pointing at a perfectly healthy byte. The later v12 test on hardware was our chance to send something useful back to the people doing the upstream work.

## Two Sliders and a little Wayland shell

Debian gave us a familiar glibc system to work on. The other track was Nura, the Alpine/musl side of the postmarketOS work. Having both turned out to be exceptionally useful. A video that plays on one machine gives you a sample, a reference image and a lot of questions about the other machine. It does very little to make a glibc browser runtime load on musl.

I wanted to be able to close the keyboard and carry on using the thing. Open an application, switch windows, find Wi-Fi, turn down the volume, read something, play something. If you have to slide the screen back up to dismiss a menu, the menu has won.

That’s where [NuraLoumi](https://github.com/fkr-0/nuraloumi) comes in. It’s a touch-first shell, browser and player suite that runs on a Wayland compositor. A layer-shell panel and menus can draw with Cairo into shared memory. Touch, pointer and keyboard feed the same actions. We could keep a usable desktop on pixman while doing fairly horrible things to the graphics stack in another session.

![Debian browser test after reboot with the panel, red and green blocks and a JavaScript marker](/assets/blog/sl101/debian-browser-reboot.png)

That’s our Debian desktop on December 17. I like this page because it has so few ways to flatter a browser. Did the page load? Are the colours in the right places? Did JavaScript run? You can answer all three before starting a video and introducing another dozen variables.

## “No GPU support” needs a footnote

The old NVIDIA Android graphics binaries aren’t the path we took. There’s also [Grate](https://github.com/grate-driver), an open driver effort for these Tegra chips. On October 3 we had labwc running its GLES2 renderer on the Slider with a private Mesa build. The live process had the intended library mapped. GL reported Grate and Tegra. We looked at the actual desktop and it looked clean. [Here’s the record of that session](https://github.com/fkr-0/sl101_linux/blob/main/docs/sl101-working-egl-20261003.md), including the awkward bit where a later inspection found labwc back on pixman.

A month later, this was what a Cog browser animation looked like on the KMS path.

![Orange bars, a green square and a red square sliced through by blue bands in the Cog animation test](/assets/blog/sl101/cog-banding.png)

The green and red shapes are supposed to be solid. A frame counter would have been quite happy with this picture.

One small example of the archaeology involved in debugging it. The vertex buffer interleaved data with a stride of 20 bytes. The texture coordinates were at offset 12. In the debug dump the second stream **already started twelve bytes in**. Apply the offset again while reading the dump and you can spend a wonderful evening explaining nonsense. Read it correctly and the first three UV pairs come out as (0,0), (0,256), (256,0). That cleared up our reading of the trace. We still didn’t have all four vertices, the draw indices and the exact running shader to pin the stripes on a particular stage.

This is why the boring software desktop survived. We needed somewhere to stand while finding out which parts of hardware acceleration worked.

## The 138 fps decoder that played at three and a half

Tegra 2 has a dedicated video decoder called VDE. GR3D is the graphics engine. A browser can use one, both or neither. You can also spend most of your time getting the output of one into a form the other can use.

In November we put a 414-frame, 854 × 480 H.264 sample through three paths. These are throughput figures from that test.

- VDE decoding alone managed about **138 frames/s**.
- VDE followed by CPU colour conversion with videoconvert managed **3.5 frames/s**.
- Software decoding followed by videoconvert managed **27.6 frames/s**.

We compared frame 120 to the software decode. It matched exactly. For once the picture was right and the speed was absurd.

The decoder produces planes of luma and chroma. If the CPU has to walk every row of a buffer that’s particularly expensive for it to read, the benefit of offloading the decode can disappear in the next operation. The numbers were consistent with that explanation. They didn’t measure the cache properties of the mapping directly.

So the next experiment was to pass buffers along with DMA-BUF, let GLES2 sample the Y, U and V planes and do the conversion on the GPU. Along the way you get to learn about plane offsets, padded row strides, who owns a buffer when the decoder wants it back, and whether the compositor accepts the format you just produced. A good test image has colour right up to the edges. A talking head against a dark background forgives a surprising amount of bad arithmetic.

## The CABAC cabal

The programme I wanted to watch was Tagesschau24. This was an unfortunate choice if the objective was to produce an impressive demo, and an excellent choice if the objective was to watch Tagesschau24.

The live HLS variants we examined were 50 fps H.264, Main at 360p and 540p, High at 720p and 1080p. They used CABAC, context-adaptive binary arithmetic coding. Our successful hardware sample didn’t settle whether the Tegra VDE path could decode these streams. **We have no verified VDE plus CABAC success.** A GPU converting the colours of a CPU-decoded frame is perfectly useful and leaves that question wide open.

Here’s a useful check on a saved, unencrypted H.264 test clip. Use a short excerpt with the parameter sets intact. The profile alone won’t tell you which entropy mode the encoder selected.

```sh
ffprobe -v error -select_streams v:0 \
  -show_entries stream=codec_name,profile,width,height,avg_frame_rate \
  -of default=nw=1 sample.mp4

ffmpeg -hide_banner -loglevel info -i sample.mp4 \
  -map 0:v:0 -c:v copy -bsf:v trace_headers -f null - 2>&1 |
  grep -m 5 entropy_coding_mode_flag
```

A flag of 1 in an H.264 picture parameter set means CABAC. Check which parameter sets are actually in use if they change. No output is inconclusive.

We tried selecting every other picture. For a retained sixteen seconds of broadcast, we could account for 800 original pictures and pick exactly 400 with the expected timestamps and hashes. Lovely. The experiment ran under emulation with playback synchronisation disabled and a checksum sink. It established *which* pictures to keep. It gave us all the time in the world to keep them.

## Five minutes is a very long time to lie with an average

By December we’d found at least five places to count a frame. The decoder can produce one. The browser can report one. A Wayland client can commit a buffer. The compositor can report a presentation. You can look at the output and recognise an actual new picture.

Here’s my reading of the December 22 review. Each of these numbers has a different noun attached to it.

1. **16.42 surface commits per second.** A private WPE browser playing the real live stream on Nura made 4,927 attributed commits in 300 seconds. The worst five seconds contained 26. A repeated picture or a UI change can count.
2. **24.35 presentation events per second.** On Debian we took a shortcut through native mpv, two CPU decoding threads, a 320 × 180 shared-memory picture, muted, under Sway with pixman. Real live 640 × 360 input. In a separate thirty-second observation of the output we saw about 20.56 changes per second and a gap of over 1.4 seconds. The observer itself was now a suspect.
3. **24.00 distinct numbers per second.** We replaced the broadcast with a local film of a counter. We recognised 7,201 numbers in five minutes. Sounds splendid. In the worst five seconds we saw **thirteen numbers total**. One gap lasted 4.49 seconds. Moving the observation work from disk to RAM brought the count to 7,483 and the worst five seconds to 122.
4. **25.00 distinct numbers per second.** With a modified Wayland client we could pair the pixels in a particular commit with its presentation feedback. All 7,500 expected IDs in five minutes. The worst five seconds held 123. A real result on the tablet, scoped to the local counter and native player. We didn’t independently read every one of those numbers off the LCD.
5. **265 browser frames in a nominal 65 seconds.** Back in Cog/WPE on Debian, feeding the actual 360p video variant through Media Source Extensions, we got seven video frame callbacks. The longest callback gap was over seven seconds. Dividing 265 by 65 gives the much quoted 4.08. I wouldn’t put “4.08 visible fps” on a graph either.

The most useful instrument we built was a film whose plot consisted entirely of the next number. It let us distinguish a picture shown twice from two pictures of a newsreader sitting very still. It also caught us interfering with playback by trying to measure it.

There was a less amusing incident on Nura. The display stuck at 00:00 and the machine stopped answering over the network. A power cycle got it back. A GPU hang was one hypothesis. The frozen clock alone couldn’t tell us what had stopped first. Recovery, persistent logs and the ability to get back to a known boot became part of the video work.

## What you can get today

As of December 29, 2026, the latest numbered [NuraLoumi tag is 0.1.0](https://github.com/fkr-0/nuraloumi/tree/0.1.0), dated December 6. The [December 23 integration snapshot](https://github.com/fkr-0/nuraloumi/tree/converged-20261223) is newer. The distinction matters if you’re comparing a checkout to the experiments above.

The numbered version fixed some nice, very physical bugs. A tap in the blank space inside a menu could be confused with a tap outside it. A reused touch ID could inherit an old target. These are exactly the sorts of details you start caring about when the keyboard is folded away.

To inspect and build that version on a development host with the [project prerequisites](https://github.com/fkr-0/nuraloumi/blob/0.1.0/README.md) installed:

```sh
git clone --branch 0.1.0 --depth 1 https://github.com/fkr-0/nuraloumi.git
cd nuraloumi
cargo build --workspace --release --locked
```

That builds for the host. The tag was tested on a host. It doesn’t install a kernel, a compositor or a matched ARM browser runtime. The Grate 0098 CI input archive in the platform project isn’t a tablet installer either. Our December 15 HLS candidate stayed inactive because playback pacing was still poor. The subsequent local counter result doesn’t change that decision for live WebKit playback.

If I were starting again with one Slider, I’d get a shell over the network, boot from removable media, prove both input devices with evtest and keep a software-rendered desktop handy. Then I’d try the graphics experiments one at a time. The two project homes are [sl101_linux](https://github.com/fkr-0/sl101_linux) for the board and [NuraLoumi](https://github.com/fkr-0/nuraloumi) for the shell, browser and player. Some of the December measurements above are from our working logs and go beyond the public board checkout.

And if you’re the person who wrote about TWRP, I’d be curious to hear what happens when you press a key. Particularly if the machine acknowledges the question and then apparently has nothing further to say.

We’ve seen that before. It had one byte left.
