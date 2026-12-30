---
layout: default
title: ExoHands Privacy Policy
description: "What ExoHands reads, what it sends and to whom, what it keeps on your computer, and how to delete it."
icon: /exohands/images/icon.svg
prefer_ja: true
lang_key: craftware-lang
---

# ExoHands Privacy Policy

Last updated: December 30, 2026

This policy covers the ExoHands desktop app for Windows and macOS, made by craftware.

**In short:** ExoHands has no account and no telemetry, and craftware receives none of your data from it. To do its work, ExoHands reads what is in your windows and files and sends it to the AI service you chose. That can include personal information. Its own records stay on your computer.

## What is sent to the AI service

ExoHands works through the AI service you choose in its settings: Claude, through Claude Code or the Claude API, OpenAI Codex, GitHub Copilot or Google Antigravity. It is sent:

- **What you ask**, and what your tasks read to do it: the text and controls of windows, pictures of windows, and the contents of files and web pages. If these hold names, messages, addresses or other personal information, that is sent as well.
- **What ExoHands remembers** that bears on your request: notes about how you work, skills, earlier tasks, and the windows you used in the last three hours.
- **What watching recorded**, while watching is on. See below.
- **Records of the last two weeks**, only when you use *Help › Report a problem*. The report is shown to you and is sent to nobody unless you pass it on.

You use the AI service with your own account or key. How it uses and keeps what it receives, including whether it trains models with it, is set by its own terms and privacy policy and by the settings of your account.

## Watching

Watching lets ExoHands learn from what you do by hand. It is selected when you first set ExoHands up, and nothing is recorded until you finish that screen. You can turn it off there, or at any time in *Memory › Watching*, and you can pause it.

- **Recorded:** the applications, windows and pages you use, what you pressed and chose, short text you copy from one window to another, and what fields ended up holding. Not single keystrokes, and not pictures.
- **Masked before it is written:** long numbers, keys and tokens. Of a long value, only the length is kept.
- **Left out:** password fields, windows recognized as private, password managers, sites recognized as banking, health or dating, and the applications, sites and words you add. You can turn the categories of sites off.

These rules go by names and patterns, so they cannot recognize every case. They apply to watching. A task you start reads what it needs for the task.

## Voice

Speech is turned into text on your computer, and ExoHands does not send the audio anywhere. The text is then treated as a request you typed. The microphone is open while you speak a request, and while tasks run if you turned on listening for "stop", which is off by default.

## Your phone

Following tasks from a phone is optional, and off until you enter the address of a relay and pair a phone.

- Messages between your computer and phone, including the pictures of the screen you ask for, are encrypted end to end. The relay sees when and how much is sent, and network addresses, but not the contents.
- Notifications pass through the push service of your phone's browser, such as Apple's or Google's, with their contents encrypted.

## Other websites and services

A task can open web pages, download files, and send data to a site or service when your request calls for it. Those sites receive what is sent to them and your network address, and their own policies apply.

## What is kept on your computer

ExoHands keeps its files in the `.exohands` folder in your home folder.

| What | How long |
|---|---|
| What watching recorded | Until ExoHands has learned from it, at most 7 days |
| Observations made from it | Until learned from or set aside, at most 90 days |
| Records of tasks | 30 days |
| Notes about you, and skills with the records they were learned from | Until you delete them; ExoHands may also drop notes that are out of date |
| Log files | Until newer entries replace them; they are limited in size |

Records past their time are deleted when ExoHands starts, so they can stay longer until it is next started. API keys and the keys for your phone are kept in the credential store of Windows or macOS, not in that folder.

## Deleting your data

- **The last 10 minutes or today:** in the *Watching* menu, or by asking ExoHands to forget it.
- **A subject:** ask, for example, "forget about Amazon". You see what would be deleted first.
- **Everything learned about you:** *Memory › Forgetting*. Skills and tasks are deleted on their own pages.
- **Everything:** quit ExoHands and delete the `.exohands` folder, and delete the entries named `ExoHands` in Windows Credential Manager or the macOS Keychain. Removing the app does not delete these by itself.

What was already sent to an AI service or a website has to be deleted there.

## What craftware receives

Nothing from the app. Where you download ExoHands, GitHub or the Microsoft Store handles your data under its own privacy policy, and may show craftware statistics such as the number of downloads.

## Changes

Changes to this policy are published on this page, with a new date at the top.

## Contact

Ask questions about privacy in the [Issues of crftwr/crftwr.github.io](https://github.com/crftwr/crftwr.github.io/issues). Issues are public: please do not write personal information in them.
