---
description: The Honor Robot Phone driving a XIAO Robot Kit. At the Honor launch in Guangzhou the co-branded rover waved, danced, drove and parked on stage, with the phone as the AI brain and the kit as the body.
title: Honor Robot Phone Case Study
keywords:
  - xiao robot kit
  - honor robot phone
  - yoyo agent
  - ble skill
  - robot phone
  - embodied ai
  - esp32s3
image: https://files.seeedstudio.com/wiki/seeed_logo/logo_2023.png
slug: /xiao_robot_kit_honor_robot_phone_case
sku: 100058302
sidebar_position: 5
last_update:
  date: 11/19/2026
  author: Atul
createdAt: '2026-11-19'
updatedAt: '2026-11-19'
url: https://wiki.seeedstudio.com/xiao_robot_kit_honor_robot_phone_case/
---

# Honor Robot Phone Case Study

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
    <td><div class="get_one_now_container" style={{textAlign:'center'}}><a class="get_one_now_item" href="https://wiki.seeedstudio.com/xiao_robot_kit_honor_robot_phone_case/" target="_blank"><strong><span><font color={'FFFFFF'} size={'4'}> Get One Now 🖱️</font></span></strong></a></div></td>
    <td><div class="get_one_now_container" style={{textAlign:'center'}}><a class="get_one_now_item" href="https://wiki.seeedstudio.com/xiao_robot_kit_honor_robot_phone_case/" target="_blank"><strong><span><font color={'FFFFFF'} size={'4'}> Get One Now 🖱️</font></span></strong></a></div></td>
  </tr>
</table>
</div>

## Overview

The **Honor Robot Phone** is the AI brain. The **XIAO Robot Kit** is the body. Together they make a co-branded rover: the phone decides, the kit moves.

At the Honor Robot Phone launch in Guangzhou on August 12, the rover waved, danced, drove and parked on the stage. The design is open, so you can reproduce it, remix it and take it further.

What connects the two is the Bluetooth command set. The phone turns a spoken sentence into firmware commands and sends them over one characteristic — the same commands the `robot>` shell accepts, so nothing has to be re-flashed for a new behaviour.

<div style={{textAlign:'center'}}><img src="https://files.seeedstudio.com/wiki/xiao_gadgets_xiao_robot_kit/AI_Assisted_Development/Image/overview_show.jpg" style={{width:700, height:'auto'}}/></div>

For the full story and the motion on stage, read Seeed Studio's post: **[Seeed Studio put the Honor Robot Phone in motion](https://x.com/seeedstudio/status/2089915461253402929)**.

## What You Need

The base skill already works as shipped. It sits on the YOYO agent store — search the Chinese keyword **机甲小车**, install it, and the car answers.

On the board side, flash `examples/xiao_robot_kit_ble_skill/` as it is. It is one folder in the [example repository](https://github.com/Seeed-Projects/XIAO-Robot-Kit), written for ESP-IDF.

Nothing has to be edited before you try it.

## What Comes Back

Load the skill and deploy it. That is the whole step.

Then talk to YOYO the way you would talk to a person: **开心一下**, "cheer up", "happy dance". It works out the intent by itself and the car starts moving. The clip below is from the launch stage.

<div style={{textAlign:'center'}}><img src="https://files.seeedstudio.com/wiki/xiao_gadgets_xiao_robot_kit/AI_Assisted_Development/Image/ai_agent_honor_robot_phone_demo.gif" style={{width:320, height:'auto'}}/></div>

## How to Deploy a Custom Skill in YOYO

Everything below needs your Honor account.

1. Sign in to the [Honor developer platform](https://developer.honor.com/) and open **Management Center → Ecosystem Services → Agent Services**. Accept the agreements on the first visit; on a company account, check that it carries the YOYO agent permission.
2. Open **My Skills → Import Skill** and upload the ZIP.
3. **Review, then publish.** Click the security review, publish, and choose **Private Release**.

{/* IMAGE SLOT — screenshot: skill import page, with the allowed-tools field called out
<div style={{textAlign:'center'}}><img src="https://files.seeedstudio.com/wiki/xiao_gadgets_xiao_robot_kit/AI_Assisted_Development/Image/ai_agent_skill_platform.jpg" style={{width:700, height:'auto'}}/></div>
*/}

:::note
Menu names and the Bluetooth capability follow Honor's own guide — check [the skill integration guide](https://developer.honor.com/cn/doc/guides/101776) when a label has moved.
:::

:::tip
The UUIDs and the `M|left|right|$` frame format are in the example's own README, under `examples/xiao_robot_kit_ble_skill/`.
:::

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