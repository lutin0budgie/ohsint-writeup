# ohsint-writeup

**Room:** [OHsint on TryHackMe](https://tryhackme.com/room/ohsint)
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Overview
This CTF was all about practicing OSINT skills that I hope to use at work in real life settings. My journey included: image metadata, username searches, social media, and source code digging. Here’s my step-by-step and thought process.
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Step 1: Downloading the Image & EXIF Metadata

- Started with a Windows wallpaper image that was given
- Ran `exiftool` to pull metadata:
    ```bash exiftool whatever_the_file_was.jpg```
- Found a copyright tag `@olwoodflint`, thought it looked like a username.
- ended up using that as my main pivot for user recon.
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
## Step 2: User Enumeration

- Searched `olwoodflint` on google and found multiple profiles (most important ones being GitHub and X).
- Profile pic on X was a **cat** — the answer to the avatar question.
- Noticed the Twitter bio (or tweets) mentioned a **BSSID** (Wi-Fi MAC address), which pretty clearly meant the OSINT challenge was ahead.



