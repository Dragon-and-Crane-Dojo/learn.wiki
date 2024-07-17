# New Computer Setup

## Form Factor
  - Raspberry Pi Zero
  - Raspberry Pi N (currently 5)
  - Mini PC
  - Chromebook
  - Laptop

## Assembly
  - CPU
  - cooling
  - RAM
  - power
  - peripherals
    - keyboard
    - mouse
    - monitor

### Optional
    - printer
    - webcam
    - monitor 2
    - bluetooth

## OS Bootstrap
- mouse
- keyboard
- WiFi
- install [Firefox](https://firefox.com) browser

## Desktop Apps Installs
- [Bitwarden](https://bitwarden.com/)) password manager
  - website
  - desktop app
  - browser extension
- [Firefox](https://firefox.com) browser account
- [Google Drive](https://drive.google.com) file sync
- [ProtonVPN](https://protonvpn.com) internet security
- [Adobe Suite](https://adobe.com) design tools (login with LACC email) incl fonts
  - Gold Bold
  - Raleway
- ~[Real VNC](https://realvnc.com) remote access solution~
- [Tight VNC](https://tightvnc.com) remote access solution (FOSS)
- [Github Desktop](https://desktop.github.com/)
- [Visual Studio Code IDE](https://code.visualstudio.com/)

## Ergonomics
- night mode
- desktop backgrounds
- delete Desktop shortcuts
- delete Taskbar shortcuts
- delete/unhide Taskbar overflow icons
- configure mouse speed/scroll direction

## Windows Language Keyboard Shortcuts
- toggle language: Win + Space
  - KR (A/ㄱ): 
  - JP (ひら): Ctrl + ~
  - JP (カタ): Alt + caps
  - JP (prev):　Alt + ~

***

# External Network Access

## Setup
1. Static ISP: [Frontier - not provided](https://frontier.com/)
    1. would allow skipping next 3 steps
1. Register Dynamic DNS: [Cisco OpenDNS](https://www.opendns.com)
   1. [VPNTracker Blog - overview](https://blog.vpntracker.com/what-is-dynamic-dns-and-why-do-i-need-it/)
   1. [TechRadar - best providers](https://www.techradar.com/news/best-dns-server)
1. Local Mesh Network &rarr; DDNS: [Eero](https://support.eero.com/hc/en-us)
   1. [How to configure Eero router to OpenDNS servers - OpenDNS](https://support.opendns.com/hc/en-us/community/posts/360060176752)
   1. support: 1-877-659-2347 [support@eero.com](mailto:support@eero.com)
   1. diagnostic cmds
```
nslookup -type=txt debug.opendns.com.
nslookup whoami.akamai.net.
```
1. Redirect Name Server &rarr; DDNS: [BlueHost due to lack of DDNS support](https://www.bluehost.com/help/article/custom-nameservers)
   1. navigation: Domains > Custom Nameservers
   1. defaults: ns1.Bluehost.com, ns2.Bluehost.com
1. DNS &rarr; DDNS cname (could skip to here and use static IP if ISP provided)
1. VNC Service: [TightVNC](https://www.tightvnc.com)



***

# Desktop 1: Dojo Operations

## Browser
- Google
  - [Mail](https://mail.google.com)
  - [Calendar](https://calendar.google.com)
  - [Chat](https://chat.google.com)
  - [Maps](https://maps.google.com)
  - [Keep](https://keep.google.com)
- [Github](https://github.com) this wiki
- [BlueHost](https://my.bluehost.com) domain host
- [MAonRails/Gymdesk](https://gymdesk.com) dojo mgmt software
- [Trello](https://trello.com) project mgmt board

# Desktop 2: Brochure Design

## Adobe Suite
- Illustrator
- InDesign

## Browser

# Desktop 3: Language Study

## Anki

## Browser


***


# Algorithmic Coding Problems

## Repositories
- [HackerRank](https://www.hackerrank.com/)
- [LeetCode](https://leetcode.com/problemset/)
- [CoderByte](https://www.coderbyte.com/)
- [Project Euler](https://projecteuler.net/)
- [Top Coder](https://www.topcoder.com/challenges/)


## Coding Problem Strategy:
1. read the specs (rtfm)
    1. first pass: skim
    1. deep pass: understand the general situation
    1. be ready to go back to specific areas whenever you get stuck
1. what is the OUTPUT being asked for?
    1. Write the return statement at the end (mystery author: start with the ending)
    1. Declare the variable at the beginning 
    1. Ensure it has a reasonable initial value
1. what are the INPUTs
    1. what are the data types of each?
    1. which inputs are structures, and what are their sizes?

1. what VARS are needed between IN and OUT
    1. now is good time for deep read of specs
    1. throw in lots of tmp vars
    1. throw in lots of prints
    1. watch out for confusingly named tmp variables
    1. never overwrite inputs
    1. if something comes out weird, work backwards from results

1. working iteratively
    1. 1st iteration: solve for easiest version of problem (list size 0 or 1)
    1. 2nd iteration: solve for known number of inputs
    1. final iteration: loop through dynamically
        1. be ready to reread the specs whenever you get stuck
        1. watch for confusion of structure vs. content
        1. watch for # of elements

1. syntax
    1. use google and stackoverflow copiously
    1. copy reference code and then plug in your own variable
    1. looping: what is your loop counter?
    1. looping: what is your terminating condition?

1. testing
    1. test for 0
    1. test for 1
    1. test for 10
    1. test for 1,000,000
    1. test for -1
    1. test for 0.1
