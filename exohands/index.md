---
layout: default
title: ExoHands
description: "ExoHands: an AI agent that works in any desktop app on Windows and macOS, alongside you rather than in your place."
icon: /exohands/images/icon.svg
prefer_ja: true
lang_key: craftware-lang
---

<h1 class="logo"><picture>
<source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
<img src="images/logo-light.svg" alt="ExoHands" width="245" height="48">
</picture></h1>

<p class="lead">Every app, usable through the keyboard and AI as if it were your own hands.</p>

ExoHands is a desktop app for Windows and macOS that lets an AI agent work in any
application on your own machine, alongside you rather than in your place.

## Download

{% assign d = site.data.exohands %}
Version {{ d.version }}:
{% if d.store %}
- [Windows, from the Microsoft Store]({{ d.store }}){% endif %}{% if d.windows_x64 %}
- [Windows, x64 (zip)]({{ d.windows_x64.url }}) ({{ d.windows_x64.mb }} MB){% endif %}{% if d.windows_arm64 %}
- [Windows, ARM64 (zip)]({{ d.windows_arm64.url }}) ({{ d.windows_arm64.mb }} MB){% endif %}{% if d.macos %}
- [macOS 14 or later, Apple silicon (DMG)]({{ d.macos.url }}) ({{ d.macos.mb }} MB){% endif %}

On Windows, extract the zip and start `ExoHands.exe`. The zip is not signed, so Windows may warn you: before you extract it, open its Properties and select Unblock.

## Screenshots

<div class="shots">
<figure><a href="images/plan-en.png"><img src="images/plan-en.png" alt="It shows its plan and waits for Start" width="320" height="213" loading="lazy"></a><figcaption>It shows its plan and waits for Start</figcaption></figure>
<figure><a href="images/running-en.png"><img src="images/running-en.png" alt="Follow each step, and pause or stop it" width="320" height="213" loading="lazy"></a><figcaption>Follow each step, and pause or stop it</figcaption></figure>
<figure><a href="images/files-en.png"><img src="images/files-en.png" alt="What goes beyond the plan needs your approval" width="320" height="213" loading="lazy"></a><figcaption>What goes beyond the plan needs your approval</figcaption></figure>
<figure><a href="images/answer-en.png"><img src="images/answer-en.png" alt="Ask about your own files" width="320" height="213" loading="lazy"></a><figcaption>Ask about your own files</figcaption></figure>
</div>

The tasks shown are examples.

## What it does

- Say what should be done, asked or shown, and it works in the applications you already use: it reads their windows, presses, types and chooses, as you would.
- It looks into folders and works on files: it reads them, works on them with a script, and creates, replaces, moves or renames them.
- On macOS it reads and changes what is in applications that can be scripted, such as Notes, Reminders, Calendar and Mail, without opening their windows, and it writes into text fields without taking the keyboard away from you.
- It learns. While watching is on, it learns from what you do by hand, and it keeps what worked as skills for the next time.

## You stay in charge

- A task first shows its plan and waits for you to start it. What cannot be undone is still asked about when it comes to it.
- In a terminal, every step is approved: you see the whole command before it runs.
- You are asked once for each folder you did not name, and once, with the whole list, before files are replaced, moved or put in the Trash. Nothing is deleted for good.
- When a task has finished, one button puts back the text and the files it changed.
- One key stops all tasks.

| Key | |
|---|---|
| <kbd>Ctrl</kbd> <kbd>Alt</kbd> <kbd>Space</kbd> | Say what should be done, asked or shown |
| <kbd>Ctrl</kbd> <kbd>Alt</kbd> <kbd>J</kbd> | Go to the task that needs you |
| <kbd>Ctrl</kbd> <kbd>Alt</kbd> <kbd>Return</kbd> (hold) / <kbd>Backspace</kbd> | Approve / reject |
| <kbd>Ctrl</kbd> <kbd>Alt</kbd> <kbd>Escape</kbd> | Stop all tasks |

On a Mac, Alt is the Option key and Backspace is the Delete key.

## What is sent, and what is kept

- What a task reads from windows and files is sent to the AI service you chose. Recordings of what tasks did stay on your computer for 30 days; those a skill was learned from stay as long as the skill keeps them.
- Watching is yours to turn off. While it is on, the applications, windows and pages you use, what you pressed and what fields ended up holding are sent to that service to learn from. Numbers, keys and tokens are masked, and a long value is sent only as its length.
- What watching must not see (password fields, private windows, password managers, banking and health sites, and what you add) is never recorded, so it is never sent. A recording stays only until ExoHands has learned from it, and one older than 7 days is deleted when ExoHands starts.

The [privacy policy](privacy/) has the details.

## What it needs

- Windows or macOS. On macOS it asks for the Accessibility permission, and for Screen Recording when a picture of a window is first needed.
- An AI service of your own: Claude Code, OpenAI Codex, GitHub Copilot or Google Antigravity, with the sign-in and plan you have, or the Claude API.
