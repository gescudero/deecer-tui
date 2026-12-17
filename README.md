Moved to [codeberg](https://codeberg.org/guillata/deecer-tui)

---

# deecer-tui
A terminal-based client for Deezer, built in C with ncurses, libcurl, cjson, and libmpv.

<img width="800" alt="deecer-tui playing" src="https://codeberg.org/guillata/deecer-tui/raw/branch/main/resources/deecer-tui_playing.png" />

More screenshots [here](https://codeberg.org/guillata/deecer-tui/src/branch/main/resources)


## Intro
This project started as a full exercise for learning the C language, but after some months of develop it's became a _real_ project. In an age where AI can do everything for you, I, a mediocre high-level language programmer, have decided to go back to the basics and start this project to learn the programming language of the "old-timers" like myself.

## Install

### Gentoo
- Add guillata-overlay repository
```bash 
eselect repository add guillata-overlay git https://codeberg.org/guillata/guillata-overlay.git
```
- Update repos and install
```bash
emaint -r guillata-overlay sync
emerge deecer-tui
```

### Other GNU/Linux (not tested)
- Clone the repo
- Install dependencies:
   - gcc
   - ncurses
   - libcurl
   - cjson
   - libmpv

In Debian you need
```bash
sudo apt install build-essential libncurses-dev libcurl4-openssl-dev libcjson-dev libmpv-dev
```
- Run `make` on deecer-tui folder.

## Features
- List user playlists
- Search terms and return a list of tracks
- Play full tracks
- Play a continuous playlist
- Shuffle tracks in a playlist
- Play the search results tracks as a playlist
- Open Album page by pressing 'a' on a track

---
## AI Policy

AI code is not allowed in this repo. AI is a useful tool for learning or assisting humans, but it is a very bad idea to relay all work on LLMs.

---
<img width=80 alt="logo dc" src="https://codeberg.org/repo-avatars/3937a4e7a556271332bfc77db2341fd73ad6d3841594cb2716f1247d5077f407" />
