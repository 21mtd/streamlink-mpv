# Streamlink, MPV and streamlink-ttvlol installation guide to watch Twitch/Kick streams with no ads.
# Guide is for Windows users, but Linux and Mac are also supported.

## Introduction
Why use this?
- No ads.
- Avoid web browser. Twitch/Kick native website is laggy, cluttered and resource-hungry.
- Much smoother experience.
- Streamlink pulls adfree streams through streamlink-ttvlol proxies to media player.

## ⚠️ Note: Using this will make your Twitch Recap stats inaccurate, if you care about it.

## 1. Requirements:
- Streamlink
 
  https://streamlink.github.io/install.html
- MPV (Optional, Streamlink will use VLC as default, you can also use MPC-HC, must be at least version 1.7)
 
  https://mpv.io/installation/

- streamlink-ttvlol
 
  https://github.com/2bc4/streamlink-ttvlol


## 2. Configuration

  - Press Win + R, type `%appdata%\streamlink\`

    <img width="390" height="200" alt="{4B0ABDF4-E494-4B39-A10C-5FB66A335617}" src="https://github.com/user-attachments/assets/1120e865-a189-4332-9df6-5c6d4821cb31" />

  - Open the `config` file with Notepad or any text editing program.
  - Set your `mpv.exe location`.
   
    <img width="603" height="210" alt="{8D00DDAF-BB7F-43AB-B9BC-647601F2CC2B}" src="https://github.com/user-attachments/assets/4a9e2e25-7c23-4129-81fe-454398bbb669" />
    
  - Add these options at bottom of config file (for Streamlink)
```
title={author} - {category} - {title}
default-stream=1080p60,best
twitch-low-latency
kick-low-latency
hls-live-edge=1
stream-segment-threads=5
hls-segment-stream-data
retry-max=2
hls-playlist-reload-attempts=2
stream-timeout=20
```
ℹ️Info about these options: https://streamlink.github.io/cli.html


⚠️ Proxy config - **IMPORTANT** ⚠️
- If you want to `use proxy for ALL streamers`, add these at the bottom of the `config` file
  
```
twitch-proxy-playlist=https://as.luminous.dev,https://eu2.luminous.dev,https://eu.luminous.dev,
twitch-proxy-playlist-fallback
```

- If you want to `exclude` streamers who you're subscribed to and not use proxies for them, you must set `twitch-api-header=Authorization=OAuth` to tell Streamlink who you are.

```
twitch-api-header=Authorization=OAuth <your token here>
twitch-proxy-playlist-exclude=forsen,streamer2,streamer3
twitch-proxy-playlist=https://as.luminous.dev,https://eu2.luminous.dev,https://eu.luminous.dev,
twitch-proxy-playlist-fallback
```

   👉 To get the token, head to https://www.twitch.tv/ -> make sure you're logged in -> `press F12` to open Developer Tools -> `Console tab` -> paste in


  ```
  document.cookie.split("; ").find(item=>item.startsWith("auth-token="))?.split("=")[1]
  ```
  <img width="601" height="89" alt="{D92C3D5D-1018-4846-AB74-CE44A557F715}" src="https://github.com/user-attachments/assets/763a5795-bf8b-49c2-adfb-bc7ddb4b5f65" />

  <img width="780" height="195" alt="{E1667685-2A0C-4613-9ECE-8495D2B91F47}" src="https://github.com/user-attachments/assets/a4d70e13-add8-460e-81d1-4096be3a5b35" />



  ⚠️ **Do not share your token to others.**



ℹ️Info about these arguments: https://github.com/2bc4/streamlink-ttvlol#arguments

ℹ️Public proxy servers list: https://github.com/2bc4/streamlink-ttvlol#known-compatible-public-proxy-servers


## 3. Streaming:
- Open cmd, type `streamlink twitch.tv/forsen`

<img width="1110" height="614" alt="{AADE684A-DC8E-439E-BBC2-259F0DA907F1}" src="https://github.com/user-attachments/assets/f390d27c-bed6-4875-97f0-8b3c247eb8bf" />


* For [Chatterino](https://github.com/chatterino/chatterino2) users, `Settings -> External tools -> Streamlink`
  
<img width="738" height="236" alt="{B01868A8-1C2B-4D41-BCCC-5B2CBA6910BE}" src="https://github.com/user-attachments/assets/59c02e84-ba3f-4c56-b06e-219b5f91de78" />

 * Choose a channel tab -> ⋮ button -> Open with streamlink

<img width="337" height="299" alt="{DE17AC68-5450-4DAD-BF17-33323FBD7F9C}" src="https://github.com/user-attachments/assets/d8e80b7d-b63a-473d-b7e5-dbd940d268d9" />




## ALL INFO - HOTKEYS - CUSTOMIZATION:
https://streamlink.github.io/cli.html

https://mpv.io/manual/stable/

https://github.com/2bc4/streamlink-ttvlol





_Guide written with Streamlink 8.6.3 | mpv v0.40.0-402-gaa2dad035 | streamlink-ttvlol 8.3.0-20260701_

_Last updated: 18/12/2026_
