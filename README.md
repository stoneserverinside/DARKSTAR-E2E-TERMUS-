<p align="center">
  <img src="https://readme-typing-svg.herokuapp.com?size=26&duration=2800&color=00C2FF&center=true&vCenter=true&width=700&lines=DARKSTAR+E2E+TOOL;Messenger+Automation+System;Fast+%7C+Stable+%7C+Efficient" />
</p><p align="center">
  <img src="https://img.shields.io/github/stars/Darkstar-xd/E2E-TOOL?style=flat-square">
  <img src="https://img.shields.io/github/forks/Darkstar-xd/E2E-TOOL?style=flat-square">
  <img src="https://img.shields.io/badge/python-3.10+-blue?style=flat-square">
  <img src="https://img.shields.io/badge/selenium-automation-green?style=flat-square">
</p>---

DARKSTAR E2E TOOL

A lightweight and powerful Facebook Messenger automation tool built with Python and Selenium.

---

<p align="center">
  <img src="https://media.giphy.com/media/LmNwrBhejkK9EFP504/giphy.gif" width="500">
</p>---

Features

- Single cookie login
- Multiple cookies support
- Automatic message sending
- Message file support
- Target UID / group messaging
- Adjustable delay (speed control)
- Smart retry system
- Prefix (custom name) support
- Live message status output
- Continuous messaging loop
- E2E chat support
- Inbox chat support (group & personal)

---

Installation

Clone Repository

git clone https://github.com/Darkstar-xd/E2E-TOOL.git
cd E2E-TOOL

Install Requirements

pip install -r requirements.txt

---

Termux Full Setup

pkg update && pkg upgrade -y && \
pkg install x11-repo tur-repo -y && \
pkg install python -y && \
pkg install firefox -y && \
pkg install geckodriver -y && \
pip install requests colorama rich pyfiglet selenium

---

Run Tool

python Run.py

---

Install Packages (Alternative)

pip install requests colorama rich pyfiglet selenium

---

File Format

Cookies File

c_user=xxxx; xs=xxxx;
c_user=yyyy; xs=yyyy;

Messages File

Hello
How are you?
This is automated message

---

Usage

1. Select cookie mode (single or multiple)
2. Login using cookies
3. Choose chat type (E2E or inbox)
4. Enter target UID or group ID
5. Load message file
6. Set delay and prefix (optional)
7. Start sending messages

---

Requirements

- Python 3.10+
- Firefox browser
- Geckodriver

---

Notes

- Use valid and fresh cookies
- Keep delay to avoid rate limits
- Stable internet connection required

---

Preview

<p align="center">
  <img src="https://media.giphy.com/media/QBd2kLB5qDmysEXre9/giphy.gif" width="500">
</p>---

Developer

Darkstar
https://github.com/Darkstar-xd

---

Disclaimer

This project is for educational purposes only. Use responsibly.
