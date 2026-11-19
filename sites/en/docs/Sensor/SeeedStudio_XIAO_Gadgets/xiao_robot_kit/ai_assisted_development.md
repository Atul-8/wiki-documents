---
description: Type a sentence and let a coding agent edit, flash and test the firmware. Three examples, easiest first — your Wi-Fi and a hello-world button, a page where you draw a path and the car drives it, then the same trick on a phone, where a Bluetooth skill hands the car to the AI in your pocket.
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

Three examples, easiest first. The first two are the same three moves: you describe the change, the agent types it and flashes the board, and you read the log it reports back. The third turns it around: the project is already written, and the AI only has to drive it.

- **[Example 1: Your Network, Then a Button](#example-1)** — two lines of config and one button. About ten minutes.
- **[Example 2: A Path-Drawing Remote](#example-2)** — a page where you draw a path in centimetres and the car drives it segment by segment. Longer, and the agent does most of the work.
- **[Example 3: Driving What the AI Built](#example-3)** — no new project: the firmware stays as it is, and a phone assistant sends the sentences. The prompt only flashes it, widens the skill and packages it for import.

All three work in the [example repository](https://github.com/Seeed-Projects/XIAO-Robot-Kit). Pins, wiring and power are in [Getting Started](https://wiki.seeedstudio.com/xiao_robot_kit_getting_started/) and [Hardware Usage](https://wiki.seeedstudio.com/xiao_robot_kit_hardware_usage/).

An *agent* here is a tool that acts on its own: Claude Code, Codex, Cursor or any other AI coding agent. It reads the project folder, runs the compiler and the uploader, and keeps the serial port open. You decide what should change; it types it, flashes it and tells you what came back.

## What You Need

- A **XIAO Robot Kit** with a charged battery on the **battery connector** — the motors pull more than a USB port can give
- The **esp32 core 3.x** in the Arduino IDE — [Getting Started](https://wiki.seeedstudio.com/xiao_robot_kit_getting_started/) walks through it. If it is missing, just say so: the agent sets it up for you, and asks before installing anything
- The example code: [XIAO-Robot-Kit](https://github.com/Seeed-Projects/XIAO-Robot-Kit) — you do not have to clone it yourself; both prompts below ask the agent to check for the repository and clone it when it is missing
- One AI coding tool, installed and signed in with your own account — **Claude Code** or **Codex**, terminal agents, or **Cursor**, an editor with a chat panel next to the files

Install whichever one you pick from the vendor's own page — everything below starts once it is running. Start it in any folder you can write to, not necessarily the repository. Say `test` first: an answer means the tool is running.

:::tip
Examples 1 and 2 let the agent flash the board and read its serial port. To upload by hand instead, follow the Arduino IDE steps in [Getting Started](https://wiki.seeedstudio.com/xiao_robot_kit_getting_started/).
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

- **The files and lines** it touched, and the address the board printed after joining.
- **Where to check**: those two values sit at the top of `examples/xiao_robot_kit_web_remote/src/app/car_config.h`, in `WIFI_SSID` and `WIFI_PASS` — and nothing else should change.
- **The address** is one board on one network, so yours will differ and changes with the network.
- **`xiaorobot.local`** is the mDNS name: try it first, fall back to the IP when your network drops it.

:::tip
The board joins **2.4 GHz** networks only. If the name and the password are right and it still will not connect, your router is probably publishing one name for both bands — give the 2.4 GHz band its own SSID.
:::

<div style={{textAlign:'center'}}><img src="https://files.seeedstudio.com/wiki/xiao_gadgets_xiao_robot_kit/AI_Assisted_Development/Image/ai_agent_hello_button_report.jpg" style={{width:700, height:'auto'}}/></div>

Press the new button yourself and `hello world` shows up in the serial monitor. If it compiles and nothing appears, paste the serial output back into the chat.

<div style={{textAlign:'center'}}><img src="https://files.seeedstudio.com/wiki/xiao_gadgets_xiao_robot_kit/AI_Assisted_Development/Image/ai_agent_hello_button.jpg" style={{width:320, height:'auto'}}/></div>

:::note
What you get may look different — the button lands wherever your agent decided to put it, so treat this as one possible result. What has to be true is the message: press the button, `hello world` shows up in the serial monitor.
:::

## 2. A Path-Drawing Remote {#example-2}

Example 1 changed two lines and added a button. Now for something bigger: a car that drives a path you draw.

You describe it, the agent builds it and flashes it, then tests its own work before handing it over — which is why the prompt below is a little longer. You can also skip writing it: talk the idea through with the agent and let it write its own prompt and run it.

### What the Project Should Have

1. **A canvas** — draw with a mouse or a finger, measure in centimetres, and the scale has to mean something.
2. **A debug view** — a log window carrying the firmware serial output and the protocol events.
3. **The buttons** — calibrate, run, e-stop, clear, and progress. The old remote keeps working too.
4. **Acceptance criteria** — what counts as done, fixed before any code is written.

The picture below is for illustration — what you actually get will differ with your prompt and with the AI you use.

<div style={{textAlign:'center'}}><img src="https://files.seeedstudio.com/wiki/xiao_gadgets_xiao_robot_kit/AI_Assisted_Development/Image/ai_agent_path_drawing_page.jpg" style={{width:620, height:'auto'}}/></div>

### The Prompt

The prompt carries `COM59` and `HelloWorld` — the port and the network of the machine it was written on. Change both before you paste, and keep the password out of git.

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

### What Comes Back

Take the usage guide it hands back, open the page and start playing.

<div style={{textAlign:'center'}}><img src="https://files.seeedstudio.com/wiki/xiao_gadgets_xiao_robot_kit/AI_Assisted_Development/Image/ai_agent_path_drawing.gif" style={{width:320, height:'auto'}}/></div>

### If It Misbehaves

Expect bugs on the first pass. LLMs rarely get a complex project right in one go. Keep talking to it: say what went wrong, and for the harder ones paste in the recent log.

```text
<the symptom, in one sentence — for example: the path turns left but the car turns right>
<the recent log output, pasted>
```

The agent wrote the tests and the log lines, so it can read its own output and patch it. The five black-box tests in the prompt are also the first things to suspect: drawing, scaling, send-down, e-stop, link loss.

## 3. Driving What the AI Built {#example-3}

Examples 1 and 2 showed how to build a project with AI. This one shows how to link that project to a third-party AI device — how to make the AI write the connection.

The **Honor Robot Phone** is what we demonstrate with, but you can DIY it into your own AI device. What this really is: one skill for the AI device you already carry, so it understands plain words, breaks the request down and schedules its own tools. The core is the command set — the Bluetooth commands are the bridge. The skill only sends them for you, the way a debugger would, and combines them with the device's own peripherals — a gimbal, a camera, a microphone, whatever it carries.

{/* IMAGE SLOT — product shot: the kit and the Robot Phone in one frame, car mid-move
<div style={{textAlign:'center'}}><img src="https://files.seeedstudio.com/wiki/xiao_gadgets_xiao_robot_kit/AI_Assisted_Development/Image/ai_agent_skill_kit.jpg" style={{width:620, height:'auto'}}/></div>
*/}

:::tip
Publishing a skill to Honor devices needs your own Honor developer account. Sign in at **[developer.honor.com](https://developer.honor.com/)**, then **Management Center → Ecosystem Services → Agent Services → My Skills → Import Skill**, and load the Honor Robot Phone skill package you already built with Claude Code or Codex.
:::

### The Prompt

The prompt carries `COM59`. Change it before you paste. It does everything on this side of the account wall — build, flash, read the code, write the skill, package it, draft the form text.

```text
First locate the repo: run `git remote -v` and check for `github.com/Seeed-Projects/XIAO-Robot-Kit`. If that remote
is not there, `git clone https://github.com/Seeed-Projects/XIAO-Robot-Kit.git` and do everything below inside it.
Inside the repo use relative paths only — no absolute paths.

**Task.** Bring up `examples/xiao_robot_kit_ble_skill`, add one command of my own, and hand me a phone skill I
can import. It is an ESP-IDF project, not Arduino.

1. **Flash it.** Start with the ESP-IDF already installed on this machine — v6.0.2 or newer is what the example
   expects. Adapt the project to it if needed (`CMakeLists.txt`, `sdkconfig.defaults`, APIs that changed) rather
   than switching toolchains. Only if that build is genuinely unusable after a real attempt — a missing component,
   an API the version never had — install the recommended ESP-IDF v6.0.2, and tell me which build errors made you
   do it. Flash the board on `COM59`, keep the serial monitor open until it prints the BLE device name, and give me
   that name plus the firmware line above it. If the build fails, fix it and say what you changed.
2. **Read the firmware from `main()`.** Start at `main/main.c` and walk the call chain down: the console command
   table, `main/ble_motor.c` (anything written over Bluetooth lands in the same dispatcher), then `main/dance.c`,
   `main/chassis_action.c`, `main/arm_action.c` and `main/servo.c` behind it. Build a table of every command the
   firmware really accepts — the name, the arguments, what it does, the line you took it from — and turn that table
   into the skill's intents: one row per command, the Chinese sentence, the English sentence, the exact command
   string. Nothing the firmware accepts may be missing, and nothing it does not accept may appear.
3. **Add `happy_dance`.** Take the existing greeting/wave dance in `main/dance.c` and the clockwise spin in
   `main/chassis_action.c` (`CHASSIS_ACTION_SPIN_CLOCKWISE`, one turn per run), and make one new command do both at
   the same time: the arms wave while the chassis turns clockwise five times in place. Name it `happy_dance` and
   register it in the console table beside the other dance commands. Compile it, flash it on `COM59`, and run it
   over Bluetooth yourself — it has to wave and spin at once, not one after the other. Then put `happy_dance` in the
   skill's intent table with its Chinese and English sentence.
4. **Teach it to chain.** One sentence often needs several commands in order, not one. Write few-shot examples for
   that: "dance for me and play some music" is the dance command first and the music tool after it, with the dance
   left running; "drive forward while the gimbal follows" is the drive command plus the gimbal tool. The timing
   between them belongs in the skill as well.
5. **Stay compatible with the base skill.** `skill/honor-robotphone-base/SKILL.md` is the base skill that ships with
   the example. Keep its layout, its device-name question, its UUIDs, its command strings, its durations and its
   tool names exactly as they are — add beside them, never in place of them, so the stock file still works.
6. **Three ways to talk.** Chinese, English, and the two mixed inside one sentence (`先跳舞 then play music`). Every
   Chinese line keeps its English twin, the intent table matches on either language, and mixed input must not fall
   through to an unknown intent.
7. **Package it.** From `skill/honor-robotphone-base` run `zip -j ../honor-robotphone-base-skill.zip SKILL.md`, then
   give me a paste-ready block for the platform form: skill name, one-paragraph description, and the line
   `basicGimbal,operateGimbal,generateGimbal,playMusic,operateMusic,ble_send_command,skill_exit`.

Leave the other examples alone. When you are done, report the BLE name from the log, the command table you pulled
out of `main/`, the `happy_dance` diff and how it behaved on the board, the files you edited inside `skill/`, the
path of the ZIP, and that paste-ready block.
```

### What Comes Back

- **The name** the board gave itself, and its last four characters — the phone asks for those once.
- **The command table** it pulled out of `main/`, next to the rows it added to the skill.
- **`happy_dance`**, the diff it needed, and the log line from the run.
- **The chained examples**, so you can see how two commands follow one another.
- **The ZIP path.**
- **The form text**, ready to paste into the platform.

{/* IMAGE SLOT — screenshot: SKILL.md with the Chinese and the English line side by side
<div style={{textAlign:'center'}}><img src="https://files.seeedstudio.com/wiki/xiao_gadgets_xiao_robot_kit/AI_Assisted_Development/Image/ai_agent_skill_bilingual.jpg" style={{width:700, height:'auto'}}/></div>
*/}

### What Only You Can Do

Everything below needs your Honor account, so the agent stops here.

1. Sign in to the [Honor developer platform](https://developer.honor.com/) and open **Management Center → Ecosystem Services → Agent Services**. Accept the agreements on the first visit; on a company account, check that it carries the YOYO agent permission.
2. **Create an agent** — name, avatar, short description, category. The agent is the container the skill lives in.
3. Open **My Skills → Import Skill**, upload the ZIP, and paste the block the agent drafted. The allowed-tools line has to be saved in this form even though it also sits inside `SKILL.md` — without it the skill fails to load on the phone.
4. **Debug in the chat panel on the right.** One sentence in, one action out. If it hedges, tighten the `description` and the intent table — not the firmware.

{/* IMAGE SLOT — screenshot: skill import page and the chat debug panel, with the allowed-tools field called out
<div style={{textAlign:'center'}}><img src="https://files.seeedstudio.com/wiki/xiao_gadgets_xiao_robot_kit/AI_Assisted_Development/Image/ai_agent_skill_platform.jpg" style={{width:700, height:'auto'}}/></div>
*/}

5. **Publish → Private Release**, then install it on the phone from **Skill Store → My Skills → Private Skills**. Private release is the path this kit is meant for: fast iteration, no public listing.

:::note
Menu names and the Bluetooth capability follow Honor's own guide — check [the skill integration guide](https://developer.honor.com/cn/doc/guides/101776) when a label has moved.
:::

### Talk to It

The first request asks for those last four characters and keeps them. After that, plain sentences in either language:

```text
Go forward for two seconds
Left wheel 20, right wheel 80, for two seconds
Say hello
Dance
Stop
```

Wheels off the ground for the first one.

{/* IMAGE SLOT — screenshot: one request and the reply on the phone, portrait
<div style={{textAlign:'center'}}><img src="https://files.seeedstudio.com/wiki/xiao_gadgets_xiao_robot_kit/AI_Assisted_Development/Image/ai_agent_skill_chat.jpg" style={{width:320, height:'auto'}}/></div>
*/}

### Where It Breaks

- **The assistant lives about ten seconds per turn.** A long move has to go out in one turn and end by itself; a "stop it later" step never runs.
- **The gimbal takes no duration and no count.** Short moves get one gesture; long ones are described in beats.
- **Nothing times out.** An untimed speed keeps running until you say stop or the Bluetooth link drops.
- **Bilingual is words, not a switch.** The matching happens in `description` and the intent table, so a sentence the model ignores is a sentence that is not in there yet.

The skill maps a sentence straight onto the firmware's own commands — `speed 50 50 2000`, `greeting`, `dance_new_believer` — so adding one never means re-flashing. Nothing has to be pre-baked as a `FORWARD` or a `WAVE` keyword.

If you would rather send the frames yourself, the UUIDs and the `M|left|right|$` format are in the example's own README.

## FAQs

### Q1: It reports the edit, but nothing changed

A: Arduino caches builds. Ask for `compile --clean`, then upload again.

### Q2: The agent says it flashed, but the page does not open

A: Read the serial log from the flashing step and use the address printed there, not a remembered one. If no address appears, the board never joined the network — check the name and the password, then the 2.4 GHz note above.

### Q3: The board never shows up as a COM port

A: Put it back into the bootloader: hold **BOOT** on the XIAO, plug the USB-C cable in, release, then flash again.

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