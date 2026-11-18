---
description: Type a sentence and let a coding agent edit, flash and test the firmware. Two prompts — set your own Wi-Fi network and add a hello-world button, then hand over a brief and get a path-drawing remote that drives the car segment by segment.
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

An *agent* here is a tool that acts on its own: Claude Code, Codex, Cursor or any other AI coding agent. It reads the project folder, runs the compiler and the uploader, and keeps the serial port open. You decide what should change; it types it, flashes it and tells you what came back.

The **first** example below does two jobs in one prompt: it puts your own Wi-Fi network into the example and flashes the board until the car answers on your network, then it adds a button that prints hello world. The first job is two strings in one header file — a change you could make by hand in a minute — so it rides along with the second one instead of taking a section of its own, and the agent reports the network address and the button test in the same conversation.

The **second** example is a project rather than an edit: a page where you draw a path, and the car drives it. That brief asks for a page, a protocol, a closed loop and a test pass, so it is written the way you would hand work to an engineer.

## What You Need

- A **XIAO Robot Kit** with a charged battery on the **battery connector** — the motors pull more than a USB port can give
- The **esp32 core 3.x** in the Arduino IDE — [Getting Started](https://wiki.seeedstudio.com/xiao_robot_kit_getting_started/) walks through it. If it is missing, just say so: the agent sets it up for you, and asks before installing anything
- The example code: [XIAO-Robot-Kit](https://github.com/Seeed-Projects/XIAO-Robot-Kit) — you do not have to clone it yourself; both prompts below ask the agent to check for the repository and clone it when it is missing
- One AI coding tool, installed and signed in with your own account — **Claude Code** or **Codex**, terminal agents, or **Cursor**, an editor with a chat panel next to the files

Install whichever one you pick from the vendor's own page — everything below starts once it is running. Start it in any folder you can write to, not necessarily the repository. Say `test` first: an answer means the tool is running.

:::tip
Both examples below let the agent flash the board and read its serial port. To upload by hand instead, follow the Arduino IDE steps in [Getting Started](https://wiki.seeedstudio.com/xiao_robot_kit_getting_started/).
:::

## 1. Your Network, Then a Button {#example-1}

### The Prompt

Plug the battery in, connect the USB cable, and paste this — after swapping the network name and the password for your own:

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

For step 1, three things in the order you asked for them: the file and the lines it touched, a sentence on what changed, and the address the board printed once it joined.

The two values sit at the top of `examples/xiao_robot_kit_web_remote/src/app/car_config.h`, in `WIFI_SSID` and `WIFI_PASS` — check that those are the lines it edited and nothing else. That is all step 1 is: two strings, no new code, which is why it rides along with step 2 instead of holding a section of its own.

Whatever address comes back belongs to one board on one network. Your router hands out its own, so yours will be different, and it changes again when the car joins a different network.

The log also carries a name, `xiaorobot.local`. That is mDNS: it survives a new IP and is shorter to type, so try it first, and fall back to the IP when your network does not pass the name through.

Open the address the agent reported and hold a direction key to drive. The car answers before the button exists, so the network is already checked by the time step 2 starts.

:::tip
The board joins **2.4 GHz** networks only. If the name and the password are right and it still will not connect, your router is probably publishing one name for both bands — give the 2.4 GHz band its own SSID.
:::

### What the Agent Tests

It flashes, then knocks on the new control the way a browser would: it opens the page and sends the button press as an HTTP request. The serial port stays open throughout. The report you get is short — files touched, request sent, log line seen — and it arrives only after all three line up.

<div style={{textAlign:'center'}}><img src="https://files.seeedstudio.com/wiki/xiao_gadgets_xiao_robot_kit/AI_Assisted_Development/Image/ai_agent_hello_button_report.jpg" style={{width:700, height:'auto'}}/></div>

### What You Should See

Press the new button yourself and `hello world` shows up in the serial monitor. If it compiles and nothing appears, paste the serial output back into the chat.

<div style={{textAlign:'center'}}><img src="https://files.seeedstudio.com/wiki/xiao_gadgets_xiao_robot_kit/AI_Assisted_Development/Image/ai_agent_hello_button.jpg" style={{width:320, height:'auto'}}/></div>

:::note
What you get may look different — the button lands wherever your agent decided to put it, so treat this as one possible result. What has to be true is the message: press the button, `hello world` shows up in the serial monitor.
:::

## 2. A Path-Drawing Remote {#example-2}

You have seen the shape of it: you describe the change, the agent types it, flashes it and reads the log back. That is a taste. The next one is worth calling a project — a page where you draw the path with a mouse or a finger, and the car drives it segment by segment.

Two things to change before you paste. The **serial port**: the brief below carries a port number, and a wrong one fails silently, so also tell the agent the port you actually see in the Arduino IDE. And the **network name and password**: they go into the agent's own config header, and they must not be committed — ask it to keep them out of git.

### The Prompt

```text
First locate the repo: run git remote -v and check for github.com/Seeed-Projects/XIAO-Robot-Kit.
If that remote is not there, clone https://github.com/Seeed-Projects/XIAO-Robot-Kit.git
and do everything below inside it. Inside the repo use relative paths only — no absolute paths.

You are a senior embedded firmware + web engineer and an autonomous lead. Own the whole
feature end to end — do not ask for step-by-step details.

Task. Build a "path-drawing remote" web page for the XIAO Robot Kit (ESP32-S3, Arduino):
- Draw a path on a canvas (mouse + touch); scale in cm with a grid ruler, so changing the
  scale changes the real distance.
- The page turns the path into motion commands and drives the car segment by segment over
  WebSocket.
- Controls: zero/calibrate, start/run, e-stop, clear, plus live progress (done and remaining
  cm, current segment).
- A built-in log window that mirrors the firmware serial output and the protocol events, so
  I can send you "log + symptom" for a round-two iteration.

Reference and hardware reuse. examples/xiao_robot_kit_web_remote — reuse its hardware layer
(pins, motors, encoders, IMU) and its drive / encoder-odometry / heading-hold code directly.
Build in a new standalone folder; do not modify the example's original files. The page must
also keep the example's original remote control working — direction keys or joystick,
e-stop, calibrate.

Environment. Board is suspended for debug — no real motion — so verify through logs and
protocol acknowledgements, not movement. Serial port COM59, which may well be wrong: print
`arduino-cli board list` and use the port that is really there. The car joins the same Wi-Fi
as this PC: SSID MyHome-2.4G, password 12345678, kept in your own config header and never
committed.

Hard requirements. UI in cm, firmware in mm and degrees. Waypoint execution = turn angle,
then a straight segment. Implement a closed-loop "drive N mm" on encoder odometry. Confirm
each segment before sending the next one. Stop automatically on link loss or timeout.

Deliverable. Flash the final firmware to the board yourself. Then give me (1) the URL or IP
address the page is served at, taken from the serial log after the device joins Wi-Fi, and
(2) a short usage guide — open the page, draw a path, set the scale, calibrate, run, e-stop —
so I can use it straight away. Mark clearly anything that is not hardware-verified.

How to work. Read the requirements, write a full spec (architecture, protocol, units, task
split), dispatch sub-agents per sub-task (firmware closed-loop drive, canvas, scale,
send-down state machine, integration), and have each sub-task leave evidence: the real
commands and their output. Create your own test agent and run black-box tests — drawing,
scaling, send-down, e-stop, link loss — and release only after they pass. Then flash the
firmware yourself and report the URL, the device IP and the usage guide.
```

Swap the port, the network name and the password for your own before you paste. The `COM59` in the brief is a placeholder, and the agent is told not to trust it: it prints the ports that are really attached and takes the one the board sits on.

### What the Agent Builds

Four pieces, each one a sub-task it can verify on its own:

- **The page** — a canvas with a grid ruler running in centimetres, touch and mouse both drawing. The scale is the contract here: two grid squares mean two centimetres of carpet, not two pixels.
- **The conversion** — the drawn path becomes waypoints, and each waypoint becomes a turn plus a straight run. The page speaks centimetres; the firmware speaks millimetres and degrees, and the handover happens once.
- **The drive** — a closed-loop `drive N mm` on encoder odometry with heading hold, reused from the example rather than written from scratch, in a new folder so the original example still builds.
- **The handshake** — one segment at a time, confirmed before the next, with an e-stop and a link-loss timeout that stops the motors on their own.

All of it is built in a new folder beside the example, and the example's own remote control — direction keys, calibrate, e-stop — keeps working, so the manual page from [Hardware Usage](https://wiki.seeedstudio.com/xiao_robot_kit_hardware_usage/) is still the fallback.

### What It Looks Like

Open the address the agent reports, draw a path with your finger or the mouse, set the ruler so a square matches a real centimetre, calibrate, then run. The car turns, runs the straight, and the progress row counts the centimetres as it goes.

<div style={{textAlign:'center'}}><img src="https://files.seeedstudio.com/wiki/xiao_gadgets_xiao_robot_kit/AI_Assisted_Development/Image/ai_agent_path_drawing.gif" style={{width:320, height:'auto'}}/></div>

:::note
This recording is one run of one generation of the brief above — your agent may lay the page out differently, name the buttons differently or pick another path. Treat it as a reference for what the feature looks like, not as a specification, and expect the details to differ.
:::

### When Something Is Off

It will not be perfect on the first pass. Resist the urge to debug it by hand: the log window is there for exactly this. Copy its contents into the chat, describe the symptom in plain words, and let the agent read both.

```text
Run finished but the car stops about 3 cm short of every corner, and the progress bar
jumps at each waypoint. Log below.
<paste of the log window>
```

That is the loop the brief is built around: the agent wrote the tests, so it can read its own log, find the cause and patch itself. Symptoms worth phrasing plainly: it turns too far on each corner, it keeps driving after e-stop, it stops after the first segment, the ruler scale does not change the distance.

## FAQs

### Q1: It reports the edit, but nothing changed

A: Arduino caches builds. Ask for `compile --clean`, then upload again.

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
