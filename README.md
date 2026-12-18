# Streamlink, MPV and streamlink-ttvlol installation guide to watch Twitch streams with no ads.
# Guide is for Windows users, but Linux and Mac are also supported.

## Introduction
Why use this?
- No ads.
- To skip using web browser. Twitch native website is laggy, cluttered and resource-hungry.
- Streamlink pulls the streams directly to player, through streamlink-ttvlol proxy from a country that Twitch don't serve ads.

## ⚠️ Note: Using this will make your Twitch wrap stats inaccurate, if you care about it.

## 1. Requirements:
- Streamlink
 
  https://streamlink.github.io/install.html
- MPV (Optional, Streamlink will use VLC as default, you can also use MPC-HC, must be at least version 1.7)
 
  https://mpv.io/installation/

- streamlink-ttvlol
 
  https://github.com/2bc4/streamlink-ttvlol


## 2. Configuration
### Streamlink:
  - Press Win + R, type `%appdata%\streamlink\`, open the `config` file with Notepad or any text editing program.
  - Find `# MPV` section, remove the # before player= then add your mpv.exe location.
    * For example: `player=D:\Downloads\mpv-x86_64\mpv.exe`
  - Make sure `player=` for VLC, MPC-HC has # before them (same thing if you want to use other player)
  - Add these options at bottom of config file:
```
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
(Info about these options: https://streamlink.github.io/cli.html)

### streamlink-ttvlol:
  - Add these at bottom of config file:
  
```
# Public proxy servers list
# https://github.com/2bc4/streamlink-ttvlol#known-compatible-public-proxy-servers
# Use v1 proxy servers (they're faster than v2, at least for me).
# You should test each proxy, 1 by 1, to find the best, stable one.
twitch-proxy-playlist=https://as.luminous.dev,https://eu2.luminous.dev,https://eu.luminous.dev,

# Exclude these channels from using proxies
# For example, channels you are subbed to, because you're already have no ads there and for better connection.
twitch-proxy-playlist-exclude=forsen,streamer2,streamer3,

# Fallback to Twitch if proxies failed
twitch-proxy-playlist-fallback
```


===> Save the config file.

===> Make sure its name is `config`, NOT config.txt



## 3. Streaming:
- Open cmd, type `streamlink twitch.tv/forsen`


* For Chatterino users, `Settings -> External tools -> Streamlink`
  
  Choose a channel tab -> ⋮ button -> Open with streamlink



## ALL INFO - HOTKEYS - CUSTOMIZATION:
https://streamlink.github.io/cli.html
https://mpv.io/manual/stable/
https://github.com/2bc4/streamlink-ttvlol


Written with Streamlink 8.6.3 | mpv v0.40.0-402-gaa2dad035 | streamlink-ttvlol 8.3.0-20260701
Last updated: 18/12/2026


## TO DO
Add pictures

Guide to get Twitch token for `twitch-proxy-playlist-exclude`
