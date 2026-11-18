---
description: Type a sentence and let a coding agent edit, flash and test the firmware. Two examples, easiest first — your Wi-Fi and a hello-world button, then a page where you draw a path and the car drives it.
title: AI-Assisted Development
keywords:
  - xiao robot kit
  - coding agent
  - ai agent
  - vibe coding
  - claude code
  - codex
  - cursor
  - beginner
  - esp32s3
image: https://files.seeedstudio.com/wiki/seeed_logo/logo_2023.png
slug: /xiao_robot_kit_ai_assisted_development
sku: 100058302
sidebar_position: 4
last_update:
  date: 11/18/2026
  author: Atul
createdAt: '2026-11-13'
updatedAt: '2026-11-18'
url: https://wiki.seeedstudio.com/xiao_robot_kit_ai_assisted_development/
---

# AI-Assisted Development

<div class="table-center">
<table align="center">
  <tr>
    <th>XIAO Robot Kit</th>
    <th>XIAO Robot Board</th>
  </tr>
  <tr>
    <td><div style={{textAlign:'center'}}><img src="https://files.seeedstudio.com/wiki/xiao_gadgets_xiao_robot_kit/Getting_Started/Image/bazaar_xiao_robot_board1.jpg" style={{width:320, height:'auto'}}/></div></td>
    <td><div style={{textAlign:'center'}}><img src="https://files.seeedstudio.com/wiki/xiao_gadgets_xiao_robot_kit/Getting_Started/Image/bazaar_xiao_robot_board1.jpg" style={{width:320, height:'auto'}}/></div></td>
  </tr>
  <tr>
    <td><div class="get_one_now_container" style={{textAlign:'center'}}><a class="get_one_now_item" href="https://wiki.seeedstudio.com/xiao_robot_kit_ai_assisted_development/" target="_blank"><strong><span><font color={'FFFFFF'} size={'4'}> Get One Now 🖱️</font></span></strong></a></div></td>
    <td><div class="get_one_now_container" style={{textAlign:'center'}}><a class="get_one_now_item" href="https://wiki.seeedstudio.com/xiao_robot_kit_ai_assisted_development/" target="_blank"><strong><span><font color={'FFFFFF'} size={'4'}> Get One Now 🖱️</font></span></strong></a></div></td>
  </tr>
</table>
</div>

:::info How this page works

**You type a sentence. A coding agent edits the firmware, flashes the board and reads the serial log back to you.**

:::

## Overview

Two examples, easiest first — change the Wi-Fi and add a button, then draw a path and let the car drive it. Both are the same three moves: you describe the change, the agent types it and flashes the board, and you read the log it reports back.

- **[Example 1: Your Network, Then a Button](#example-1)** — two lines of config and one button. About ten minutes.
- **[Example 2: A Path-Drawing Remote](#example-2)** — a page where you draw a path in centimetres and the car drives it segment by segment. Longer, and the agent does most of the work.

Both work in the [example repository](https://github.com/Seeed-Projects/XIAO-Robot-Kit). Pins, wiring and power are in [Getting Started](https://wiki.seeedstudio.com/xiao_robot_kit_getting_started/) and [Hardware Usage](https://wiki.seeedstudio.com/xiao_robot_kit_hardware_usage/).

An *agent* here is a tool that acts on its own: Claude Code, Codex, Cursor or any other AI coding agent. It reads the project folder, runs the compiler and the uploader, and keeps the serial port open. You decide what should change; it types it, flashes it and tells you what came back.

## What You Need

- A **XIAO Robot Kit** with a charged battery on the **battery connector** — the motors pull more than a USB port can give
- The **esp32 core 3.x** in the Arduino IDE — [Getting Started](https://wiki.seeedstudio.com/xiao_robot_kit_getting_started/) walks through it. If it is missing, just say so: the agent sets it up for you, and asks before installing anything
- The example code: [XIAO-Robot-Kit](https://github.com/Seeed-Projects/XIAO-Robot-Kit) — you do not have to clone it yourself; both prompts below ask the agent to check for the repository and clone it when it is missing
- One AI coding tool, installed and signed in with your own account — **Claude Code** or **Codex**, terminal agents, or **Cursor**, an editor with a chat panel next to the files

Install whichever one you pick from the vendor's own page — everything below starts once it is running. Start it in any folder you can write to, not necessarily the repository. Say `test` first: an answer means the tool is running.

:::tip
Both examples let the agent flash the board and read its serial port. To upload by hand instead, follow the Arduino IDE steps in [Getting Started](https://wiki.seeedstudio.com/xiao_robot_kit_getting_started/).
:::

## 1. Your Network, Then a Button {#example-1}

Example 1 is one prompt with two jobs. First the agent puts your Wi-Fi into the example, flashes it and reads the address the board prints. Then it adds a button that prints hello world.

The first job is two strings in one header file, so it rides along with the second instead of taking a section of its own.

### The Prompt

Plug the battery in, connect the USB cable, and paste this:

```text
First check where you are: run git remote -v and look for github.com/Seeed-Projects/XIAO-Robot-Kit.
If that remote is not there, clone https://github.com/Seeed-Projects/XIAO-Robot-Kit.git and do
everything below inside it.

The repository holds two example projects: examples/xiao_robot_kit_web_remote (Arduino,
a Wi-Fi remote control) and examples/xiao_robot_kit_ble_control (ESP-IDF, BLE commands).
Work on the Wi-Fi remote one.

Step 1, the network: put my home network into it — name MyHome-2.4G, password 12345678.
Tell me which file and which lines you changed. Then flash the board, keep watching its
serial port until it joins the network, and tell me the address it printed — both the IP
and the name it answers to.

Step 2, the button: still in examples/xiao_robot_kit_web_remote, add a button to the web
page. Pressing it prints hello world in the serial log. Leave the motors and the driving
page alone. Then flash again, open the page, press the new button, and keep reading the
serial port until hello world appears. Tell me which files you touched and whether the
test passed.
```

Swap the two values for your own network before you paste. The board joins only when the name and the password both match your router.

### What Comes Back

Three things: the file and the lines it touched, a sentence on what changed, and the address the board printed once it joined.

The two values sit at the top of `examples/xiao_robot_kit_web_remote/src/app/car_config.h`, in `WIFI_SSID` and `WIFI_PASS` — check that those are the lines it edited and nothing else.

Whatever address comes back belongs to one board on one network. Your router hands out its own, so yours will be different, and it changes again when the car joins a different network.

The log also carries a name, `xiaorobot.local`. That is mDNS: it survives a new IP and is shorter to type, so try it first, and fall back to the IP when your network does not pass the name through.

Open the address the agent reported and hold a direction key to drive. The car answers before the button exists, so the network is already checked by the time step 2 starts.

:::tip
The board joins **2.4 GHz** networks only. If the name and the password are right and it still will not connect, your router is probably publishing one name for both bands — give the 2.4 GHz band its own SSID.
:::

### What You Should See

The agent flashes, then knocks on the new control the way a browser would: it opens the page and sends the button press as an HTTP request. The serial port stays open throughout. Its report is short — files touched, request sent, log line seen — and it arrives only after all three line up.

<div style={{textAlign:'center'}}><img src="https://files.seeedstudio.com/wiki/xiao_gadgets_xiao_robot_kit/AI_Assisted_Development/Image/ai_agent_hello_button_report.jpg" style={{width:700, height:'auto'}}/></div>

Press the new button yourself and `hello world` shows up in the serial monitor. If it compiles and nothing appears, paste the serial output back into the chat.

<div style={{textAlign:'center'}}><img src="https://files.seeedstudio.com/wiki/xiao_gadgets_xiao_robot_kit/AI_Assisted_Development/Image/ai_agent_hello_button.jpg" style={{width:320, height:'auto'}}/></div>

:::note
What you get may look different — the button lands wherever your agent decided to put it, so treat this as one possible result. What has to be true is the message: press the button, `hello world` shows up in the serial monitor.
:::

## 2. A Path-Drawing Remote {#example-2}

Example 1 kept you inside the change: two lines in a header file, one handler, and a serial line you could read yourself.

Example 2 does not fit in your head the same way. It is a page you draw on and a car that follows what you drew — a canvas, a WebSocket protocol, a closed loop for every segment, and tests. You cannot eyeball that from a diff. So the prompt below does not ask for a change; it hands over the whole feature, names the four things it has to contain, and asks for the work to be proven by black-box tests before you get a URL.

### What the Project Should Have

Read the prompt as a list of four things, and check them off when the work comes back.

1. **A canvas you draw a path on** — with a mouse or a finger, a grid ruler in centimetres, and a scale that means something: change it and the car covers a different real distance.
2. **A debug interface** — a log window that mirrors the firmware serial output and the protocol events, so a bad run leaves evidence you can copy out and send back.
3. **The control buttons** — zero/calibrate, start/run, e-stop, clear, plus live progress: centimetres done, centimetres left, current segment. The original remote control has to keep working as well: direction keys or joystick, e-stop, calibrate.
4. **Acceptance criteria, fixed before the code** — the page turns the path into motion commands and drives the car segment by segment over WebSocket; the UI speaks centimetres while the firmware speaks millimetres and degrees; a waypoint is a turn plus a straight segment; "drive N mm" closes the loop on encoder odometry; each segment is confirmed before the next one is sent; link loss or a timeout stops the car.

The last one is the point of the prompt. The agent has to prove those criteria with black-box tests of its own — drawing, scaling, send-down, e-stop, link loss — and release only after they pass.

Underneath, the firmware reuses the example's hardware layer — pins, motors, encoders, IMU — and its drive, encoder-odometry and heading-hold code, but sits in a new folder, so `examples/xiao_robot_kit_web_remote` still builds as it is.

<div style={{textAlign:'center'}}><img src="https://files.seeedstudio.com/wiki/xiao_gadgets_xiao_robot_kit/AI_Assisted_Development/Image/ai_agent_path_drawing_page.jpg" style={{width:620, height:'auto'}}/></div>

The same page in a desktop browser: the drawn path and its length in centimetres on the left, the controls and the live counters on the right, the log window along the bottom with every `[tx]` / `[rx]` pair.

<div style={{textAlign:'center'}}><img src="https://files.seeedstudio.com/wiki/xiao_gadgets_xiao_robot_kit/AI_Assisted_Development/Image/ai_agent_path_drawing.gif" style={{width:320, height:'auto'}}/></div>

:::note
Both are one run of one attempt at the prompt below — a still of the page in a desktop browser, and a recording of the run. Another agent, or the same agent on another day, will lay the page out and name the buttons differently. Read them as what the feature looks like, not as a specification.
:::

### Before You Paste

The prompt carries `COM59` and `HelloWorld`, the port and the network of the machine it was written on. Change both before you paste:

- The **serial port**. A wrong port fails quietly, so also tell the agent the port you see in the Arduino IDE.
- The **Wi-Fi name and password**. They go into the agent's own config header, and they must stay out of git.

### The Prompt

```text
First locate the repo: run `git remote -v` and check for `github.com/Seeed-Projects/XIAO-Robot-Kit`. If that remote
is not there, `git clone https://github.com/Seeed-Projects/XIAO-Robot-Kit.git` and do everything below inside it.
Inside the repo use relative paths only — no absolute paths.

You are a senior embedded firmware + web engineer and an autonomous lead. Own the whole feature end to end — do not
ask for step-by-step details.

**Task.** Build a "path-drawing remote" web page for the XIAO Robot Kit (ESP32-S3, Arduino):
- Draw a path on a canvas (mouse + touch); scale in **cm** with a grid ruler (changing scale changes real distance).
- The page converts the path to motion commands and drives the car segment-by-segment over WebSocket.
- Controls: **zero/calibrate**, **start/run**, **e-stop**, clear — plus live progress (done/remaining cm, current
segment).
- Built-in **log window** (mirrors firmware serial + protocol events), so I can send you "log + symptom" for a
round-2 iteration.

**Reference & hardware reuse.** `examples/xiao_robot_kit_web_remote` — reuse its hardware layer (pins, motors,
encoders, IMU) and its drive / encoder-odometry / heading-hold algorithm directly; implement in a **new standalone
folder**, don't modify the example's original files. The new feature **must also keep the example's original remote
control** working: directional keys / joystick, e-stop, calibrate, etc.

**Environment.** Board is **suspended for debug — no real motion**; verify via logs / protocol acks, not movement.
Serial `COM59`. The car joins the same Wi-Fi as this PC: SSID `HelloWorld`, password `HelloWorld` (in your own config
header; don't commit credentials).

**Deliverable.** Flash the final firmware to the board **yourself** (via COM59). Then provide me with: (1) the
**URL / IP address** where the web page is served (e.g., `http://<device-ip>/`) , obtained from the serial log after
the device joins Wi-Fi, and (2) a concise **usage guide** explaining how to open the page, draw a path, set the scale,
calibrate, run, and e-stop — so I can open the page and use it directly. Mark clearly anything not hardware-verified.

**How to work.** Interpret the requirements → write a full spec (architecture, protocol, units, task split) →
dispatch sub-agents per sub-task (firmware closed-loop drive, canvas, scale, send-down state machine, integration) →
each sub-task leaves evidence (real commands + output) → **create your own test agent to run black-box tests**
(drawing, scaling, send-down, e-stop, link-loss, etc.), **and only release after black-box tests pass** → **flash
the final firmware yourself** → then **report the URL and device IP** along with usage instructions.

**Hard requirements.** UI in cm, firmware in mm/deg; waypoint execution = turn angle + straight segment; implement
an encoder-odometry closed-loop "drive N mm"; confirm each segment before sending the next; auto-stop on link loss /
timeout.
```

### What You Get Back

The prompt declares the board suspended for debug, so the agent cannot show you motion. It verifies through logs and protocol acknowledgements instead, and has to mark whatever it could not test on hardware.

What it owes you, per the prompt: the URL or IP the page is served at, read from the serial log after the board joins Wi-Fi, and a short usage guide — open the page, draw a path, set the scale, calibrate, run, e-stop.

Before any of that, the prompt asks it to leave real commands and their output behind each sub-task, and to run its own black-box tests — drawing, scaling, send-down, e-stop, link loss — releasing only after those pass. If a URL arrives without that evidence, ask for it.

### If It Misbehaves

A project this size comes back with small bugs; the prompt assumes a second round, and the log window is what that round runs on.

Do not debug it by hand. Copy the log window into the chat and say what you saw in your own words:

```text
<the symptom, in one sentence — for example: it turns too far on each corner>
<the contents of the log window, pasted>
```

The agent wrote the tests and the log lines, so it can read its own output and patch it. The five black-box tests in the prompt are also the first things to suspect: drawing, scaling, send-down, e-stop, link loss.

## FAQs

### Q1: It reports the edit, but nothing changed

A: Arduino caches builds. Ask for `compile --clean`, then upload again.

### Q2: The agent says it flashed, but the page does not open

A: Read the serial log from the flashing step and use the address printed there, not a remembered one. If no address appears, the board never joined the network — check the name and the password, then the 2.4 GHz note above.

## Tech Support & Product Discussion

Thank you for choosing our products! We are here to provide you with different support to ensure that your experience with our products is as smooth as possible. We offer several communication channels to cater to different preferences and needs.

<div class="button_tech_support_container">
<a href="https://forum.seeedstudio.com/" class="button_forum"></a>
<a href="https://www.seeedstudio.com/contacts" class="button_email"></a>
</div>

<div class="button_tech_support_container">
<a href="https://discord.gg/eWkprNDMU7" class="button_discord"></a>
<a href="https://github.com/Seeed-Studio/wiki-documents/discussions/69" class="button_discussion"></a>
</div>