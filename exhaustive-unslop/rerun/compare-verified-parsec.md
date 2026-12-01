# Parsec column, verified 2026-11-30

Each row was researched from Parsec's own pages (parsec.app, support.parsec.app, the pricing page) by one agent and re-checked independently by a second that tried to refute it. All 11 verdicts were confirmed. support.parsec.app returns 403 to plain fetches; it was read through its Zendesk help-center API or a real browser.

## Any device with a browser (can a device join/view with only a web browser, no app install?)

**Verdict:** Yes (Chrome browser only)

Parsec support article "Use the Web App (browser)" (updated 2026-07-07): "The Parsec Web Client is a way to access your computer with a Google Chrome or Chromium browser, without having to download the Parsec application. Either login from Parsec's homepage or access web.parsec.app directly." Caveats: "The performance and stability on the web client is not as good as the downloadable version"; "Joining macOS computers is not possible with the web app at this time"; "The web client is only available on Chrome... We haven't taken the time to implement Firefox." web.parsec.app returned HTTP 200 on 2026-11-30. Only the viewing (client) device can be browser-only. The host PC still needs the Parsec app, which also provides the virtual display. Nothing changed recently: Chrome-only support dates back to the 2018 launch, and the July 2026 article update keeps the same limits. Parsec does not say whether mobile Chrome (Android or iOS) is supported. An alternative note is "Chrome only, Windows host".

Sources: https://support.parsec.app/hc/en-us/articles/32381650129300-Use-the-Web-App-browser, https://web.parsec.app, https://parsec.app/blog/game-streaming-tech-in-the-browser-with-parsec-5b70d0f359bc

## Open source

**Verdict:** No (Proprietary (Unity-owned))

Wikipedia's Parsec (software) page has "License: Proprietary" in its infobox and calls it "a proprietary remote desktop application primarily used for playing games through video streaming." The official github.com/parsec-cloud org has five public repos: libmatoya (a C library fork), go-stun, snes-classic-script, and two archived cloud PowerShell scripts. None of them is the Parsec client or host source. parsec.app/terms now 308-redirects to unity.com/legal/parsec-additional-terms (last updated June 30, 2026). That page says nothing about source code or open source. No Parsec page I found offers the app under an open-source license. Nothing has changed recently, and Parsec is still a closed-source Unity product.

Sources: https://en.wikipedia.org/wiki/Parsec_(software), https://github.com/parsec-cloud, https://parsec.app/terms, https://unity.com/legal/parsec-additional-terms, https://alternativeto.net/software/parsec/

## No extra hardware (does extending/adding a virtual screen require a dummy HDMI plug or similar?)

**Verdict:** Yes (Warp/Teams plan only)

Parsec support, "Multiple Monitors and Virtual Displays" (updated July 7, 2026): "'Virtual Displays' is a feature available for Teams and Warp customers, which lets you add up to 3 additional virtual displays to the host... The virtual displays show up along with your current physical displays. If the host system has no physical displays attached, Parsec's virtual displays will allow you to connect to the host without requiring an HDMI or Displayport dongle. If your host is running Windows, you'll need to install the Virtual Display Driver... This is not necessary on macOS." The same page says "Fallback To Virtual Display" is "available for all Parsec users" but only "adds a single virtual display on Windows hosts if no other displays are present." That covers a headless host. It does not add an extra screen. "VDD: Overview" (updated Apr 22, 2025): "Mac hosts will give you the option of adding up to 3 virtual displays without needing to install a prerequisite driver." "Running Parsec On A Headless Gaming PC" (updated Sep 28, 2026) offers two choices: "Attach an HDMI display emulator ('dummy plug')" or "Use Parsec's Virtual Display Driver, available to Parsec Warp and Parsec for Teams customers." Summary: a dummy plug is not needed to add or extend a screen. The only extra is a software driver on Windows, and the feature needs a paid Warp or Teams plan. On the free plan you cannot add virtual screens, so a free user would need real or dummy displays. Recent changes: the headless article updated Sep 2026 calls the VDD Warp/Teams-only. The July 2026 article still says the free Fallback option uses the VDD, so the two pages disagree slightly. This does not change the cell.

Sources: https://support.parsec.app/hc/en-us/articles/360054478211-Parsec-Virtual-Displays, https://support.parsec.app/hc/en-us/articles/32381178803604, https://support.parsec.app/hc/en-us/articles/32381854731156-Running-Parsec-On-A-Headless-Gaming-PC-Or-A-Server

## Several screens at once (several virtual/extended displays simultaneously; which plan)

**Verdict:** Yes (Up to 3, paid plans)

Parsec support search snippets (Virtual Displays / Multiple Monitors and Virtual Displays articles): "'Virtual Displays' is a feature available for Teams and Warp customers" and lets you add up to 3 virtual displays to a host you own. "Mac hosts will give you the option of adding up to 3 virtual displays without needing to install a prerequisite driver". Windows hosts need the Parsec Virtual Display Driver. "If you are a Warp customer, you will need to connect to your host using the same account to leverage virtual displays." Virtual displays exist only during a Parsec session and are removed on disconnect. They may start in clone mode, so you may need to set them to "extended" in Windows Display Settings. Free users get only "Fallback To Virtual Display", which adds a single display on Windows hosts that have no other displays. The Windows and macOS app docs list the Virtual Displays setting as beta. parsec.app/pricing, fetched 2026-11-30: Personal Use (Free) has no multi-monitor streaming. Individuals (Warp, $8.33/user/mo annual) has multi-monitor streaming "up to 3" and virtual monitors. Teams ($30) and Enterprise ($45) also have multi-monitor "up to 3". "Add Screen" opens extra client windows to view several host monitors at once. Caveats: support.parsec.app returned HTTP 403 to direct fetch, so the support-article quotes come from search-result extracts. Those articles are undated, and I found no announcement of a recent change.

Sources: https://parsec.app/pricing, https://support.parsec.app/hc/en-us/articles/360054478211-Parsec-Virtual-Displays, https://support.parsec.app/hc/en-us/articles/32381733729044-Multiple-Monitors-and-Virtual-Displays, https://support.parsec.app/hc/en-us/articles/32381199341716-Parsec-App-for-Windows, https://support.parsec.app/hc/en-us/articles/32381394408596-Parsec-App-for-macOS

## Cross-platform support (host OSes and client OSes Parsec runs on)

**Verdict:** Yes (Win/Mac host, no iOS)

Parsec's Hardware and Software Compatibility article (support.parsec.app, updated 2026-09-28) says: "Currently we support joining a Parsec session from Windows, Linux, macOS, Android devices, and we provide a web client for Chromium based browsers. Parsec is not currently supported on iOS or iPad, including web access through Safari. Hosting is currently only available on Windows and macOS computers." The same article lists deprecations: 32-bit Windows was dropped on May 8 2024, so Parsec now needs 64-bit Windows 10/11. macOS 10.14 was dropped in April 2023. Raspberry Pi, Windows 7/8/8.1, Android 8 and macOS 10.11-10.13 were dropped in October 2022. The parsec.app/downloads page says: "Hosting available for Windows 10+" and "Hosting available for macOS 10.15+". It lists clients for Windows 10+, macOS 10.15+ (Metal only), Linux "Ubuntu 22.04 LTS Desktop", Android (Google Play) and Web (Google Chrome). The Feature Matrix (updated 2026-11-27) covers the second-screen use. The host table marks "Virtual monitors" as available on both Windows and macOS. On the client side, "Extra Screens" (more than one monitor) works on Windows, macOS and Ubuntu but not on Android or Web, and it needs the Warp or Teams plan. Nothing in the last few months changes this cell. The most recent platform change was the May 2024 drop of 32-bit Windows.

Sources: https://parsec.app/downloads, https://support.parsec.app/hc/en-us/articles/32381568346644-Hardware-and-Software-Compatibility, https://support.parsec.app/hc/en-us/articles/32381463419924-Feature-Matrix

## Remote control (keyboard/mouse/touch from the client controls the host)

**Verdict:** Yes (Host grants guest control)

Parsec support article "Mouse and Keyboard Isn't Working Correctly When Connected", updated 2026-03-30. It covers "situations where you cannot control the host computer using your mouse and keyboard". Under "Guests weren't given control permissions": "The host needs to give permission by clicking the profile picture of the people connected at the bottom of Parsec." On touch: "On Android, the cursor is intentionally not shown when you use touch inputs." This confirms that touch input on the Android client controls the host. The same article says "Exclusive Input Mode ... makes it such that the host's mouse has higher priority over guests". It also says Parsec "cannot control task manager, and other programs running as administrator, in case it lacks system permissions." The Feature Matrix (updated 2025-11-26) lists "Pen support" (Windows and macOS hosts), "Enhanced Pen" (Windows and macOS clients), "Gamepad support" and "Gaming-capable mouse support" (Windows host only). The parsec.app features page says "Parsec supports keyboard mapping, gamepad support". Remote input is Parsec's core function and works on the free tier. The host grants guests control per person, and its own owned computers do not need this. Nothing about this has changed recently. The only recent edit is the March 2026 update to the troubleshooting article. Parsec has no official iOS client, so touch control comes from the Android client only.

Sources: https://support.parsec.app/hc/en-us/articles/32381827815188-Mouse-and-Keyboard-Isn-t-Working-Correctly-When-Connected, https://support.parsec.app/hc/en-us/articles/4407194154253-Feature-Matrix, https://parsec.app/features

## Free

**Verdict:** No (Warp plan required)

parsec.app/pricing (read 2026-11-30): Personal Use is free with core features only (60 FPS capture, input, encrypted P2P). Multi-monitor streaming (up to 3), 4:4:4 color, privacy mode and Wacom pressure/tilt are NOT in Free; they start at Individuals (Warp) at $8.33/user/mo annual or $9.99 monthly. Virtual monitors are listed under Warp's features. Free and Warp are "personal, non-commercial use only"; "Commercial use requires a Teams or Enterprise plan" (Teams $30/user/mo annual, Enterprise $45). parsec.app/warp: Warp's "Extra Display Options" let you "launch virtual displays" and stream up to three monitors. support.parsec.app articles 'Parsec Virtual Displays' / 'Multiple Monitors and Virtual Displays' (search snippets; the pages themselves returned 403): "Virtual Displays is a feature available for Teams and Warp customers, which lets you add up to 3 additional virtual displays to the host while connecting to a machine you own"; "Free consumers can only get access to the 'Fallback to Virtual Display' setting, which adds a single display when no other displays are detected" (needs the VDD on a Windows host). So the free tier gives no extra or extended display. It only gives a headless fallback. Using Parsec as a second or extended screen needs Warp for personal use, or Teams for commercial use. Pricing looks the same as before; I found no sign of a recent change.

Sources: https://parsec.app/pricing, https://parsec.app/warp, https://support.parsec.app/hc/en-us/articles/360054478211-Parsec-Virtual-Displays, https://support.parsec.app/hc/en-us/articles/32381733729044-Multiple-Monitors-and-Virtual-Displays

## Offline support (works with no internet at all, e.g. LAN only with no internet connection, including login)

**Verdict:** No (Internet required for login)

Parsec's security page (parsec.app/security), read 2026-11-30, answers a question about running without internet with: "No, Parsec requires internet access for authentication and API communication." The same page says the stream itself, once connected, goes "directly peer-to-peer, or optionally through a self-hosted relay server." So the video can stay on the LAN, but login and setting up the connection need the internet. Search results show Parsec's own error page linking "Failed request to an endpoint" errors to a lack of internet access, and its Connectivity Requirements page saying DNS must be able to resolve parsec.app and its subdomains (plus STUN/API endpoints and AWS S3/CloudFront). Both support.parsec.app pages returned 403 when fetched directly, so that wording comes from search snippets, not the pages. One Unraid forum user reported LAN clients reaching a host VM that had no internet, but that is a user report and Parsec does not document it. Searches found no recent change: no offline, air-gapped or on-premise mode is announced.

Sources: https://parsec.app/security, https://support.parsec.app/hc/en-us/articles/32381460716180-Parsec-Connectivity-Requirements, https://support.parsec.app/hc/en-us/articles/32381082464916-Error-Codes-800-Failed-request-to-an-endpoint, https://support.parsec.app/hc/en-us/articles/32361410290324-Components-and-Connection-Sequence, https://forums.unraid.net/topic/122184-use-wireguard-network-on-a-vm-wg0/

## Customizable devices (per-device/per-connection resolution, refresh/FPS, quality, bitrate settings)

**Verdict:** Yes (Host-side settings)

Parsec documents all four settings, but most of them are set on the host machine, not per device. The quotes below come from search-result excerpts of support.parsec.app. WebFetch returned 403 on every support.parsec.app page, so I could not read the pages themselves.

Resolution:
- Host settings offer Keep Host Resolution, Use Client Resolution (the default), or a fixed resolution such as 1920x1080.
- "As the owner, you can change resolution from the Parsec overlay during a session, or preset it in the Parsec host settings." Joining friends "won't be able to adjust the resolution from the overlay."
- The advanced config notes say a resolution setting is Windows only and must be "4K or lower."

FPS: "The stream's frames per second... Setting this above 60 may cause instability in some devices. By default this is 60."

Bitrate: "Bandwidth Limit... maximum bandwidth used by Parsec, split between all connected guests." The default is 10 (config key encoder_bitrate). If it changes while people are connected, "they must all leave, then rejoin."

Quality (client side): H.265, Constant FPS and "Prefer 4:4:4 color" ("an attempt to use full color (no chroma subsampling)"). These can be toggled from the in-stream overlay and "should persist through sessions."

Virtual displays: the Windows Parsec Virtual Display Driver offers modes up to 4K, and the excerpt says "all resolutions are compatible with 60 Hz."

None of the excerpts showed a recent change. The support articles now sit under new 32xxxx article IDs, which suggests the help center was migrated.

Sources: https://support.parsec.app/hc/en-us/articles/32361400566804-Changing-the-Resolution-of-the-Video-Stream, https://support.parsec.app/hc/en-us/articles/32381443626516-All-Advanced-Configuration-Options, https://support.parsec.app/hc/en-us/articles/32381199341716-Parsec-App-for-Windows, https://support.parsec.app/hc/en-us/articles/32381785123860-Improve-Stream-Quality-and-Color-Accuracy, https://support.parsec.app/hc/en-us/articles/360054478211-Parsec-Virtual-Displays, https://support.parsec.app/hc/en-us/articles/32361359271444-VDD-Advanced-Configuration

## HDR (HDR / 10-bit streaming support)

**Verdict:** No (No HDR; 10-bit experimental)

Parsec does not document HDR streaming. Its own troubleshooting article (support.parsec.app, updated 2025-06-02) says: "HDR will not stop Parsec from working entirely, but it will cause the stream colors to look brighter than usual or washed out. We recommend disabling HDR in your system settings while using Parsec." The changelog (150-81, Jan 2022) only says "Parsec now allows color inaccurate connections to Windows HDR NVIDIA Hosts instead of returning an error."

What Parsec does offer is 10-bit SDR color, and it is labelled experimental. "Improve Stream Quality and Color Accuracy" (updated 2026-07-07) says: "Improve Color Accuracy (Experimental) ... you can try enabling 10-bit color. Please note, this is an experimental feature that has only been tested to improve color accuracy [Delta-E 0.5] when connecting between modern Intel and Nvidia hardware ... Client Intel 11th gen or later / Nvidia 2000 series or later; Host Nvidia 2000 series or later." The changelog also says "[Windows/macOS client] 10-bit color is now available for each screen in the overlay."

This is still being worked on. Changelog 150-105b (2026-10-05) says: "Fix client decode failure with macOS hosts on 150-105a when 10-bit color is enabled." The changelog feed was last built 2026-11-30 and has no entry adding HDR.

On the X: the row's main feature is HDR, which Parsec does not support and tells users to switch off. If the table should give credit for 10-bit alone, a check with the note "10-bit only, no HDR" would also be defensible.

Sources: https://support.parsec.app/hc/en-us/articles/32381130731924-Issues-with-the-video-stream-having-wrong-colors-glitching-flickering-or-blinking, https://support.parsec.app/hc/en-us/articles/32381785123860-Improve-Stream-Quality-and-Color-Accuracy, https://parsec.app/changelog.xml, https://support.parsec.app/hc/en-us/articles/4407194154253-Feature-Matrix

## Audio (host system audio heard on the client)

**Verdict:** Yes

Parsec Feature Matrix (support.parsec.app, updated 2025-11-26), host feature table: "Audio streaming" = check for Windows host and check for macOS host. Parsec App for macOS (updated 2025-04-22): "Audio - Select which audio device Parsec should capture" and "Audio Codec - Stream audio using Opus for high quality compressed audio (default) or, select uncompressed audio (on host and client)... Both codecs use 48.000KHz/2-channel audio." Unable To Hear The Game (updated 2026-07-07): "Parsec by default captures all audio from whichever is the default speaker on the host's machine"; when the owner connects, "Parsec automatically mutes the speaker on the host computer to prevent audio from coming out on both the host machine and the client machine". It also says macOS 13+ hosts should use the "Default Capture Kit" (the older Parsec Audio Capture Driver is needed only on macOS 12 or older). Multi-Channel Audio (updated 2026-08-04): "Starting with version 150-102, Parsec now supports multi-channel audio... Multi-channel audio support was added for Mac hosts with version 150-104a" (5.1/7.1 when host and client match, otherwise stereo). Recent change: Parsec added multi-channel (surround) audio in 2026, including Mac hosts. Basic stereo host audio has been standard for a long time and is not a paid feature. Note: the Feature Matrix and macOS page returned HTTP 403 to WebFetch, so I read them with curl.

Sources: https://support.parsec.app/hc/en-us/articles/4407194154253-Feature-Matrix, https://support.parsec.app/hc/en-us/articles/32381394408596-Parsec-App-for-macOS, https://support.parsec.app/hc/en-us/articles/32381824873748-Unable-To-Hear-The-Game-You-re-Playing, https://support.parsec.app/hc/en-us/articles/46395533300372-Multi-Channel-Audio

## Follow-up 2026-11-30: open-source VDD and Linux

- **Parsec VDD outside the app:** [nomi-san/parsec-vdd](https://github.com/nomi-san/parsec-vdd) (MIT) is an open-source, standalone manager for Parsec's virtual display driver (ParsecVDisplay, plus a C/C++ header). It adds virtual displays without the Parsec app or a Warp plan; [timminator/ParsecVDA-Always-Connected](https://github.com/timminator/ParsecVDA-Always-Connected) is a fork. The driver binary itself is Parsec's own signed IddCx driver, not open source, so the Parsec "Open source" cell stays X. The site dropped the "paid plans" notes on this basis. The Free cell stays X: without Warp, extra screens need the third-party tool, which most people will not install.
- **Linux hosting:** Parsec's support docs still say hosting is Windows and macOS only and Linux is client-only ([Parsec App for Linux](https://support.parsec.app/hc/en-us/articles/32381494397332-Parsec-App-for-Linux)). No official announcement of Linux hosting was found; one third-party 2026 article claims it without a source.
- **Linux note:** the Parsec cross-platform cell carries "Linux coming soon" at the owner's request (2026-11-30). It refers to Linux hosting, which Parsec has not announced in its own docs; re-check it before the next date change.
