# Clickety Clack

**Let your AI click, type and fill forms on your own Windows PC.**

Ever told your AI "just click that" and it said "I can't"? Clickety Clack gives your AI assistant hands. It clicks buttons by name, types, fills forms, handles your browser tabs and drives desktop apps on your own PC - and you hear a click and see a glow on the window it is working in, so you always know when it is driving.

- **Tested with Claude and OpenAI Codex.** They can even share the mouse and take turns.
- **Works in Chrome, Edge, Firefox, Brave, Opera and Vivaldi**, with your own sign-ins.
- **Asks first** before anything that sends, buys, pays, posts, deletes, cancels or accepts.
- **Never types passwords or card numbers.** Won't solve CAPTCHAs. Your screen stays on your PC.
- **Install and it works.** One signed installer. No Python, no terminal, no config file.

## Get it

**Free during the beta, and if you join now it stays free.** After the beta: Version 1 $0.99/mo (web pages), Version 2 $4.99/mo (forms and files), Version 3 $9.99/mo or $49.99/yr (the whole PC).

**Download:** https://crappstore.com/clickety-clack/

Windows 10/11 only. The installer and app are code-signed.

## Tools it exposes (MCP)

`cc_look`, `cc_click`, `cc_type`, `cc_fill_form`, `cc_press`, `cc_tabs`, `cc_open_tab`, `cc_switch_tab`, `cc_close_tab`, `cc_close_stale_tabs`, `cc_read_page`, `cc_open_app`, `cc_screens`, `cc_move_window`, `cc_need_you`, `cc_done`, `cc_stats`

Example - Claude using it:

```
cc_tabs()                                   -> lists your open Chrome tabs
cc_click(target="Sign in", tab_id="t3")     -> clicks the button by its name
cc_type(text="hello", tab_id="t3")          -> types, with a key tap you can hear
cc_fill_form(tab_id="t3")                   -> fills name/email/phone from your saved details
cc_done("Form sent")                        -> ta-da
```

## Setup

1. Download and run the installer from https://crappstore.com/clickety-clack/
2. The setup wizard turns on browser remote control and connects Clickety Clack to Claude Desktop (or Codex).
3. Ask your AI to open a tab. Listen for the clack.

Full setup guide, privacy policy and support: https://crappstore.com/clickety-clack/

## This repo

This is the public listing for Clickety Clack. The app itself is a signed Windows installer from the crAppstore; the source is not published here.

Made by Alex at crAppstore - https://crappstore.com