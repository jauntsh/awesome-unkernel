# Awesome Unkernel [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Projects, tools and demos built on unkernel, a real Linux kernel compiled to WebAssembly.

unkernel boots Linux to a shell in under a second, in a browser tab or from Node. People use it for playgrounds, agent sandboxes, labs, whole desktops, and Linux inside Go, Rust and Cloudflare Durable Objects. This list collects the best of it.

## Contents

- [Official](#official)
- [Agents and sandboxes](#agents-and-sandboxes)
- [Containers and Kubernetes](#containers-and-kubernetes)
- [Operating systems and desktops](#operating-systems-and-desktops)
- [Apps in the browser](#apps-in-the-browser)
- [Playgrounds and interactive docs](#playgrounds-and-interactive-docs)
- [Learning](#learning)
- [Networks and labs](#networks-and-labs)
- [Servers and the edge](#servers-and-the-edge)
- [Mobile](#mobile)
- [Libraries and runtimes](#libraries-and-runtimes)
- [Kernels, images and GPU](#kernels-images-and-gpu)
- [Forks](#forks)
- [Personal sites](#personal-sites)
- [Articles](#articles)
- [Related](#related)
- [Finding new projects](#finding-new-projects)

## Official

- [unkernel](https://github.com/pithings/unkernel) - A real Linux kernel compiled to WebAssembly that boots to a shell in under a second ([try it](https://unkernel.dev/)).
- [unkernel on npm](https://www.npmjs.com/package/unkernel) - The JavaScript SDK, with `unkernel/web` and `unkernel/node` entry points.
- [wland](https://github.com/pithings/wland) - Wayland apps composited in the browser by a compositor in WebAssembly, from the same authors ([demo](https://wland.vercel.app)).

## Agents and sandboxes

- [Airlock](https://github.com/onequbitaway/airlock) - Checks each package before npm, pip, cargo or another package manager installs it, inside a throwaway unkernel machine.
- [Antigravity Play Code](https://github.com/playcodelatam/agy-playcode) - Debian with the Antigravity CLI and a Three.js preview ([demo](https://agy-playcode.vercel.app/)).
- [armory](https://github.com/meillaya/armory) - Snapshot one kernel and restore many ready Linux machines in milliseconds, in Node or the browser.
- [bocal](https://github.com/benoitpetit/bocal) - Disposable Alpine workspaces on unkernel, driven from a CLI or any MCP client.
- [compute-backend-unkernel](https://github.com/egao1980/compute-backend-unkernel) - A fallback sandbox backend for compute-protocol that runs SBCL in unkernel under Node.
- [do-linux-agent](https://github.com/ChakshuGautam/do-linux-agent) - A Claude coding agent and its own Linux VM, together in one Cloudflare Durable Object.
- [DSH Anywhere](https://github.com/hrz6976/dsh-anywhere) - DeepSeek Harness's web profile as a browser app, with ripgrep, shell tools and Git run in Alpine on unkernel ([demo](https://dsh-anywhere.1919114.xyz/)).
- [DSH in Browser](https://github.com/xiaosuawa/dsh-in-browser) - The official DeepSeek Harness in a browser tab, unchanged, with its JavaScript in Web Workers and its system calls in unkernel ([demo](https://dsh-in-browser.xiaosu.icu/)).
- [durable-linux-code-mode](https://github.com/DaveDushi/durable-linux-code-mode) - Pi Durable's code mode with a whole unkernel Alpine VM as its sandbox.
- [hermes-unkernel-plugin](https://github.com/khayyamsaleem/hermes-unkernel-plugin) - An unkernel terminal backend for Hermes Agent.
- [HermitUI](https://github.com/moooff/HermitUI) - A private, single-file LLM chat in the browser whose agent runs commands in a Linux guest.
- [Larpable](https://github.com/jymchng/larpable) - Describe a website and an agent builds it in a Linux machine in your browser, then renders the production build.
- [LEONES](https://github.com/robertosantosx2/LEONES) - An open agent stack whose research notes cover an unkernel inference bridge.
- [Loaner](https://github.com/escalay/loaner) - Disposable Linux machines for AI agents on your own server, with REST, MCP, a TypeScript SDK and an unkernel driver.
- [peerd](https://github.com/NotASithLord/peerd) - A browser-native agent harness that drives your tabs and runs its WebAssembly Linux VMs on unkernel ([site](https://peerd.ai/)).
- [Pi Sandboxed VM Harness](https://github.com/PaulKinlan/pi-sandboxed-vm-harness) - A minimal pi-style coding agent whose read, write, edit and bash tools run in an offline unkernel VM in a browser worker ([demo](https://pi-sandboxed-vm-harness.kinlan-test.workers.dev/)).
- [rs-agent-sandbox](https://github.com/edgflow/rs-agent-sandbox) - An agent sandbox in Rust with a DNS allowlist, limits and an audit log, built one lesson per Git tag.
- [seed](https://github.com/vivekhaldar/seed) - The smallest starting point an agent can grow from, runnable in a browser tab with nothing installed.
- [ShadowClaw](https://github.com/xt-ml/shadow-claw) - A multi-runtime AI assistant whose in-browser shell runs Alpine on unkernel by default, with v86 as a fallback ([site](https://xt-ml.github.io/shadow-claw/)).
- [SUSI Builder](https://github.com/susiai/susi_builder_web) - A browser workstation for agentic coding with local models, with a console on an unkernel Debian guest.
- [tablins](https://github.com/baronunread/tablins) - A team of bots living in a browser tab, each with its own files and shell.
- [uncontainer](https://github.com/iddar/uncontainer) - Ephemeral Linux environments for CI, or one per Git worktree for coding agents ([site](https://uncontainer.dev/)).
- [unkernel-headless-webmcp-ui](https://github.com/PaulKinlan/unkernel-headless-webmcp-ui) - A custom web UI and five WebMCP tools backed by an offline Linux VM in a browser worker, with no terminal ([demo](https://unkernel-headless-webmcp-ui.kinlan-test.workers.dev/)).
- [wasmcode](https://github.com/northcutted/wasmcode) - Claude Code and Codex in a Linux VM in a browser tab ([demo](https://northcutted.github.io/wasmcode/)).

## Containers and Kubernetes

- [gr8s](https://github.com/atgreen/gr8s) - Kubernetes in Common Lisp, with browser tabs as nodes.
- [kubewasm](https://github.com/k5njm/kubewasm) - Multi-VM Kubernetes and a KWOK simulator, with a TUI.
- [tabc](https://github.com/fzakaria/tabc) - An OCI runtime that runs each container in its own browser tab.
- [tabernetes](https://github.com/fzakaria/tabernetes) - A Kubernetes cluster whose nodes are browser tabs.
- [timmy](https://github.com/adrianliechti/timmy) - Build and run Linux containers on macOS, Windows and Linux from one executable, with BuildKit and the guest embedded.
- [uncode](https://github.com/k8stooling/uncode) - Self-hosts unkernel's Debian on Kubernetes for browser-based dev environments, with no traffic to unkernel.dev.
- [undocker](https://github.com/taeold/undocker) - Runs unmodified `linux/arm64` Docker and OCI images in a browser tab ([demo](https://undocker.web.app/)).
- [unkernel-compose](https://github.com/pirate/unkernel-compose) - Docker and Docker Compose in one unkernel VM shared across browser tabs.
- [unkernel-docker](https://github.com/luisdavim/unkernel-docker) - A Lima-style VM manager for Docker in unkernel, inside Termux on Android, with no root or KVM.

## Operating systems and desktops

- [AIRT-OS](https://github.com/erdemozkan/airt-os) - A small bootable OS around a local AI runtime with its own CPU inference engine for GGUF models, which also boots on unkernel in a tab or Node.
- [Android on WebAssembly](https://github.com/codefather-labs/android-wasm) - AOSP running in the browser on the unkernel kernel, with agent control.
- [Arch Linux in the browser](https://github.com/JeremySu0818/arch.jeremysu0818.github.io) - Runs x86-64 Arch Linux with pacman, networking, SMP and storage that persists between visits ([demo](https://arch.jeremytw.qzz.io/)).
- [devOS](https://github.com/dev1lsconf/devos) - A browser-first Linux desktop.
- [EVE-OS in a tab](https://github.com/zededa/eve-browser) - An EVE-OS edge node in a browser tab, managed by ZEDEDA's orchestration service.
- [Nekoland](https://github.com/KoukeNeko/Nekoland) - A Mac-style Wayland compositor and desktop in Rust that also runs on unkernel's Debian with a GPU.
- [Nerves in the browser](https://github.com/SteffenDE/nerves_system_unkernel) - An Elixir Nerves system for unkernel ([demo](https://steffende.github.io/nerves_system_unkernel/)).
- [Neurodesktop Web](https://github.com/neurodesk/neurodesktop.wasm) - An experimental static Neurodesktop: arm64 Debian with LXDE on unkernel's virtio-gpu display.
- [nixontab](https://github.com/Westixy/nixontab) - NixOS 26.05 booted as a container on unkernel, declared in Nix down to the disk image and the page; an unmaintained experiment ([demo](https://nixontab.wagu.lu/)).
- [omajs](https://github.com/le-vlad/omajs) - Omarchy's unmodified packages, Hyprland included, on Arch Linux ARM in a browser tab ([demo](https://omajs.levlad.cc)).
- [Omarchy in a tab](https://github.com/bjarneo/omarchy-web) - Omarchy (Arch Linux ARM with Hyprland) on virtio-gpu over WebGL2.
- [online-linux](https://github.com/Ember2819/online-linux) - A Debian i3 desktop with Omarchy keybindings that boots instantly in the browser.
- [Raspberry Pi OS for unkernel](https://github.com/gbraad-raspi/rpos-unkernel) - Raspberry Pi OS built to run on unkernel.
- [RegrooveOS in a tab](https://github.com/rgrvmusic/rgos-unkernel) - RegrooveOS userspace and developer images booting their own systemd in a browser tab ([demo](http://os.rgrv.nl)).
- [StrataOS](https://github.com/Maor-404/StrataOS) - A web OS with persistent ext4 storage and a WebAssembly package manager.
- [tabdroid](https://github.com/zxyty/tabdroid) - Android 12 booting in a browser tab, with an AI agent that operates it.
- [trynix](https://github.com/fzakaria/trynix) - Boot anything nixpkgs has ever shipped in your browser, GUI apps included ([site](https://trynix.dev/)).
- [undroid](https://github.com/amersh-io/undroid) - Android 13 in a browser tab through Waydroid on unkernel (README in Korean).
- [Undroid](https://github.com/PycKamil/undroid) - Android 13 (LineageOS 20) in a browser tab that installs arm64 APKs dropped onto it, with WebGL 2 rendering, separate from the undroid above ([demo](https://undroid.dev/)).
- [Undroid 16](https://github.com/Albermonte/undroid) - Android 16 in a browser tab with microG in place of Google Play services, built from the Undroid above ([demo](https://undroid.run/)).
- [unkernelos](https://github.com/TheSamLePirate/unkernelos) - A graphical Linux desktop and AI coding studio.
- [vibeOS](https://github.com/caffeinum/vibeOS) - An AI-native desktop where every window is written on demand, with an experimental unkernel engine.
- [wasmdroid](https://github.com/Aditya1404Sal/wasmdroid) - Android 17 (LineageOS 24) in a browser tab, restored from a snapshot of a booted phone, with WebGL 2 rendering and internet access ([demo](https://wasmdroid.dev/)).
- [WibWob-DOS](https://github.com/j-greig/wibandwob-dos-tvision) - A Turbo Vision "symbient" OS that boots as unkernel's user space.

## Apps in the browser

- [cc-compiler](https://github.com/TheDyXer/cc-compiler) - Real GCC and GDB in a browser tab, with breakpoints, watches and a console.
- [drivobot](https://github.com/RomeoV/drivobot) - A Julia paint app compiled with juliac, drawing to the framebuffer of a Linux guest in a static page that works on phones ([demo](https://romeov.github.io/drivobot/)).
- [drupal-unkernel](https://github.com/woldtwerk/drupal-unkernel) - Drupal CMS 2 on a static PHP 8.5 build, in a browser tab or Node.
- [embed-ide](https://github.com/bernoussama/embed-ide) - An embedded development IDE that reaches boards over Web Serial and WebUSB.
- [Emacs in the browser](https://github.com/gudzpoz/emacs.v86.js) - Emacs 31 on a custom Alpine image built with unkernel's guest tooling ([demo](https://play.emacsen.de/)).
- [Flatfish](https://flatfish-ocr.vercel.app/) - A document intelligence workspace that runs OCR inference in a Debian ARM64 guest.
- [FlopaLab](https://github.com/aifadetri/FlopaLab) - Flipper One in the browser, with FlipCTL, KDE Plasma and an isolated virtual network lab.
- [Hyprland Inspector](https://github.com/itpropro/hyprland-inspector) - Inspect a Hyprland config with Hyprland itself running in the browser.
- [keepalive](https://github.com/Cyberwael/keepalive) - A colony of digital organisms, each a real Linux process, evolving in a browser tab ([demo](https://cyberwael.github.io/keepalive/web/)).
- [lamassu-dashboard](https://github.com/lamassuiot/lamassu-dashboard) - An IoT PKI dashboard with an experimental browser terminal for EST enrollment.
- [Locksmith](https://github.com/orf/locksmith) - A PostgreSQL migration lock inspector whose web version runs PostgreSQL 13–18 client-side in a Web Worker.
- [lp in the browser](https://github.com/johnmilley/lp-in-the-browser) - An unmodified PyQt5 desktop music player, on unkernel and wland.
- [magento2-unkernel](https://github.com/nemke82/magento2-unkernel) - A Magento Open Source 2.4.8 store with nginx, PHP-FPM, MariaDB, Valkey and OpenSearch, in Node or one browser tab ([demo](https://magento2-unkernel.pages.dev)).
- [minecode](https://github.com/chendesheng/minecode) - A native aarch64 TUI editor on a pty, with Ghostty as the terminal ([demo](https://chendesheng.github.io/minecode/)).
- [mudsh_ai](https://github.com/gipapa/mudsh_ai) - A dungeon whose rooms are solved with Bash in an offline Linux VM ([demo](https://gipapa.github.io/mudsh_ai/)).
- [RIDE for Dyalog APL](https://github.com/abrudz/ride-dyalog) - Dyalog's IDE, with the APL interpreter running in your browser.
- [sh](https://github.com/banou26/sh) - A lightweight browser shell with Ghostty and WebVPN.
- [Shiraz](https://github.com/spectre-oss/shiraz) - Runs Android apps without an Android image, with an in-browser APK runner ([demo](https://shiraz.foo/)).
- [sidebyside](https://github.com/michidk/sidebyside) - Opens one URL in Firefox, Chromium, Epiphany and more at once, each a real browser in its own VM ([demo](https://michidk.github.io/sidebyside/)).
- [Static Unkernel IDE](https://github.com/iamwrm/static_unkernel_ide) - A static, offline browser IDE that runs GCC, G++, GDB and Lean 4 in a Linux worker ([demo](https://iamwrm.github.io/static_unkernel_ide/)).
- [tab-lab](https://github.com/vitaliiznak/tab-lab) - Linux in a tab with CUDA over WebGPU and an offline Rust toolchain ([demo](https://vitaliiznak.github.io/tab-lab/)).
- [unaws](https://github.com/englishcompiler/unaws) - An AWS emulator in a browser tab, with working RDS and ElastiCache.
- [unkernel-fun](https://github.com/davidgeller/unkernel-fun) - `ux`, a terminal catalog that installs and runs Linux programs, with network diagnostics that work over unkernel's network.
- [unkernel-inception](https://github.com/pirate/unkernel-inception) - Runs unkernel inside Chromium inside unkernel, recursively, just for fun.
- [Unkernel Linux](https://github.com/EziosWJ/ext-unkernel) - A GoDesk extension that runs a Linux guest with tabbed terminals, file and port panels and a persistent disk.
- [unkernel-local-llm](https://github.com/tamoco-mocomoco/unkernel-local-llm) - A local LLM chat that runs llama.cpp in Debian on unkernel, with the model on WebGPU, in Japanese ([demo](https://tamoco-mocomoco.github.io/unkernel-local-llm/)).
- [unkernel-nvim](https://github.com/VOD-Studio/unkernel-nvim) - Fullscreen Neovim in the browser.
- [unkernel-ros2](https://github.com/ForteFibre/unkernel-ros2) - ROS 2 Lyrical Luth (arm64) on unkernel, in Node or a browser page ([demo](https://unkernel-lyrical.pages.dev/)).
- [unkernel-tailcat](https://github.com/oaleynik/unkernel-tailcat) - Debian 13 with Ghostty and WireGuard networking, on Cloudflare Workers and R2.
- [unlinux](https://github.com/clarencechien/unkernelpoc) - An Alpine workspace on GitHub Pages where an editor, AI CLIs, Git and Node.js share one guest's files (README in Chinese) ([demo](https://clarencechien.github.io/unkernelpoc/)).
- [unplayground](https://github.com/anatolipr/unplayground) - A browser IDE prototype that runs `npm install` and builds in Alpine on unkernel ([demo](https://playground.scaffoldify.com/)).
- [unslidev](https://github.com/yuvalkarif/unslidev) - An online Slidev editor running the real Slidev dev server.
- [unsteam](https://github.com/gipapa/unsteam) - Glimmer Meadow and 2048, played in Alpine Linux in your browser.
- [vivliostyle-unkernel-demo](https://github.com/u1f992/vivliostyle-unkernel-demo) - Typesets PDFs with vivliostyle-cli's arm64 container image, in Node or the browser (README in Japanese).
- [webrobot](https://github.com/ailab-kr/webrobot) - Drive LeRobot SO-101 arms from a browser tab with Linux, Python and LeRobot over Web Serial.
- [XPilot](https://github.com/xpilot-org/xpilot-play) - Classic XPilot 4.5.5 in the browser.

## Playgrounds and interactive docs

- [A Tour of Nix](https://github.com/nixcloud/tour_of_nix) - The interactive Nix tutorial, now evaluating every exercise with a real `nix-instantiate` ([site](https://nixcloud.io/tour/)).
- [bash.colombus.fun](https://github.com/TheDyXer/bash-terminal) - Write Bash scripts and run them with real Bash on Debian 13 in the tab ([demo](https://bash.colombus.fun/)).
- [Coolify demo](https://github.com/ShadowArcanist/coolify-demo) - Coolify with PHP-FPM, nginx, PostgreSQL and Redis on Alpine in the visitor's browser, with no Docker in the guest.
- [FinalCommander](https://github.com/matteobaccan/FinalCommander) - A Norton Commander-style file manager whose try-it page runs the real binary ([demo](https://matteobaccan.github.io/FinalCommander/)).
- [gbraad-dotfiles](https://github.com/gbraad-dotfiles/unkernel) - Run the gbraad-dotfiles Debian and Fedora dev containers in a browser tab ([demo](http://dotfiles.gbraad.nl/unkernel)).
- [heph](https://github.com/hephbuild/hephbuild.github.io) - The heph build tool's site, with a playground VM on unkernel ([site](https://hephbuild.github.io/)).
- [Jovial](https://github.com/zthxxx/jovial) - A zsh theme whose playground is a real zsh on Alpine in your browser ([playground](https://jovial.zthxxx.me/)).
- [MADS web demo](https://github.com/pbosetti/mads-demo-kernel) - A MADS v3 network of a broker, plugins and an X11 dashboard on Debian in the browser ([demo](https://pbosetti.github.io/mads-demo-kernel/)).
- [Node-RED web preview](https://github.com/Steve-Mcl/node-red-web-preview) - Demo Node-RED feature branches in the browser.
- [ordo](https://github.com/vrwarp/ordo) - A GitHub Pages demo that runs the real hub unmodified, resumed from a build-time snapshot.
- [Traefik docs playground](https://github.com/traefik-workshops/traefik-docs-playground) - Try Traefik's File, Docker and Kubernetes providers in the browser.
- [try-pixi](https://github.com/benmoss/try-pixi) - Try conda-forge packages through pixi in a browser VM.
- [Unboxed](https://github.com/lbeckman314/unboxed) - Try popular command-line tools and any GitHub repository in a Linux machine in your browser ([demo](https://liambeckman.com/unboxed/)).
- [unkernel-node-red](https://github.com/utaani/unkernel-node-red) - Node-RED in your browser, with backup and restore for flows and installed nodes ([demo](https://utaani.github.io/unkernel-node-red/)).
- [VTium demo](https://github.com/vtium/vtium-demo) - Try the vtium virtual-console terminal in a Debian image that boots straight into it ([demo](https://vtium.github.io/vtium-demo/)).
- [x18n.nvim playground](https://github.com/kvoon3/x18n-nvim-playground) - A playground for a Neovim plugin.

## Learning

- [Archive Zero](https://github.com/favzqn/archive-zero) - An interactive computing museum of five working Linux exhibits, with COBOL, SQL and X11.
- [Browser-Linux-Lab](https://github.com/weepwood/Browser-Linux-Lab) - A Linux development environment and computer science lab, in Chinese ([site](https://weepwood.github.io/Browser-Linux-Lab/)).
- [CPRG 217 web labs](https://github.com/sait-its/cprg-217-web-labs) - Five Python and Bash activities for a scripting course, on Debian in the student's browser.
- [Edorax](https://github.com/devweekends/Edorax) - Project-based learning with shell labs in the browser ([site](https://www.edorax.com/)).
- [ForgeLab](https://github.com/bruceblink/forgelab) - A local-first systems lab for editing, compiling and running Go experiments in a Linux guest, in Chinese ([site](https://lab.likanug.top)).
- [Grasp Stack](https://github.com/ErikAouizerate/grasp-stack) - Cheatsheets, quizzes and drills for developers in French or English, with a real Python 3 in the page ([site](https://grasp-stack.vercel.app/)).
- [Keating](https://github.com/Diogenesoftoronto/keating) - An autoteaching platform whose systems lessons, like file descriptors and page tables, run in a guest ([site](https://keating.help/)).
- [learn-linux](https://github.com/GRCEngClub/learn-linux) - Learn Linux by collecting audit evidence, with hands-on drills ([site](https://grcengclub.github.io/learn-linux/)).
- [Learn Linux](https://github.com/xenycx/learn-linux) - AI-written daily Linux workbooks practised in Rocky Linux 9 in the browser, separate from the learn-linux above ([site](https://linux.xenyc.ge/)).
- [lec-bash-lab](https://github.com/lec-org/lec-bash-lab) - 30 Bash exercises in a real in-browser shell, in Chinese ([site](https://lec-org.github.io/lec-bash-lab/)).
- [Linux in the browser (Hebrew)](https://github.com/iftach-instinct/linux-in-browser) - A Linux terminal demo in Hebrew.
- [LinuxLab](https://github.com/liron06/linuxlab) - An account-free Linux course in Dutch, with exercises and a playground on Debian in a Web Worker.
- [LLM API exercises](https://github.com/workszop/linux-in-browser) - Beginner exercises on calling a language model API with curl and jq.
- [ops-drill](https://github.com/fishandsheep/ops-drill) - Daily drills on real Linux production incidents, in Chinese.
- [Python Workbench](https://github.com/johnmilley/python-workbench) - Real Python 3 on Linux in the browser, for a first programming course.
- [unkernel-lab](https://github.com/johnmilley/unkernel-lab) - A browser Linux lab for the terminal, programming, operating systems, networking and graphics.

## Networks and labs

- [MessagePort Container Mesh](https://github.com/PaulKinlan/vm-messageport-container-mesh) - Two offline Linux VMs in separate browser workers that talk only through a policy broker over a MessageChannel ([demo](https://vm-messageport-container-mesh.kinlan-test.workers.dev/)).
- [tabboard](https://github.com/zxyty/tabboard) - A bench of wired-together development boards: unkernel nodes, QEMU machines and microcontrollers.
- [unbox](https://github.com/billywhizz/unbox) - Tiny Linux machines in browser tabs, connected peer to peer over WebRTC with WireGuard inside ([demo](https://billywhizz.io/unbox/)).
- [unkernel-demo](https://github.com/Mike5153/unkernel-demo) - A multi-node Raft cluster with a visual chaos-engineering lab.
- [unLAB](https://github.com/gregbell/unlab) - A network lab of several wired-together Linux machines in one tab ([site](http://unlab.run/)).

## Servers and the edge

- [a computer made of pages](https://github.com/nyacg/computer-made-of-pages) - A Linux machine in one Cloudflare Durable Object whose 100 GB disk is 64 KiB pages in R2, forkable while it runs ([demo](https://pagedb-vm-disk.do-pool-lab.workers.dev)).
- [backspin](https://github.com/vakharwalad23/backspin) - Linux machines in Cloudflare Durable Objects that you can rewind, branch, diff and share, with REST, MCP, a web UI and a CLI.
- [computerplease.dev](https://github.com/southpolesteve/computerplease) - SSH into a persistent Alpine VM keyed to your SSH key, running in a Cloudflare Durable Object.
- [dbsandbox](https://github.com/tsirysndr/dbsandbox) - Isolated PostgreSQL and MariaDB sandboxes with instant ZFS branches.
- [DOOM on Durable Objects](https://github.com/ahmadaccino/doom-on-do) - DOOM on Cloudflare Durable Objects without a container.
- [Durable tmux](https://github.com/TerseAI/Browser-tmux) - A tmux session whose panes are Linux boxes running in Durable Actors.
- [hostthis](https://github.com/Zamua/hostthis) - Pipe a file over SSH and get a URL; a private copy runs in a browser tab on unkernel and joins your Tailscale network ([demo](https://unkernel.hostthis.dev/)).
- [kernbox](https://github.com/patattzel/kernbox) - Multi-user personal Linux playgrounds for Cloudron.
- [Laravel Bash](https://github.com/leostera/laravel-sh) - Laravel ported to Bash as a joke that runs, served by a Cloudflare Worker from Alpine on unkernel ([demo](https://laravel-sh.leostera.dev/)).
- [linux-please](https://github.com/allthingssecurity/linux-please) - A Linux machine in a Durable Object, with Alpine, a SQLite disk and outbound networking.
- [spore](https://github.com/acoyfellow/spore) - Linux booting in about 21 ms inside a Cloudflare Durable Object.
- [unkernel-for-multiuser](https://github.com/kimws/unkernel-for-multiuser) - Browser-hosted desktops with user accounts and persistent Linux disks.
- [unkernel-rabbitmq](https://github.com/Nsttt/unkernel-rabbitmq) - RabbitMQ 4.3 in a Cloudflare Worker, one broker per Durable Object.
- [unkernel-rust-workers](https://github.com/oscartbeaumont/unkernel-rust-workers) - A Rust and Axum service in Linux on Cloudflare Workers ([demo](https://unkernel-rust-workers.oscartbeaumont.workers.dev/)).
- [unkernel-worker](https://github.com/ivarvong/unkernel-worker) - Linux in Durable Objects with save-and-resume jobs and a small CI service.

## Mobile

- [DeskFleet Plus](https://github.com/LemonNekoGH/deskfleet-plus) - A mobile fork of DeskFleet that runs its daemon on the device, on iOS in unkernel's Debian under an embedded V8.
- [InkShell](https://github.com/InkDOSHub/InkShell) - An offline Alpine terminal built for Safari on iPad and iPhone.
- [Moshi sandbox](https://github.com/rjyo/moshi-sandbox) - The page, kernel and distro image behind the Moshi iOS app's on-device Linux sandbox.
- [PocketLinux](https://github.com/ksc98/pocketlinux) - A 4-core ARM64 Linux VM app for iPhone and iPad.
- [unk](https://github.com/scientific-cooperative-endfield/unk) - A lightweight Termux-first CLI sandbox manager.
- [UnkernelDebian](https://github.com/SbinFZ/app-os-vm) - A native Debian 13 desktop VM for iOS and iPadOS, compiled with wasm2c, with no WebView or JIT.
- [Unkernel for Tizen TVs](https://github.com/OpenstreamCo/UnkernelTizen) - A proof of concept that runs Linux with an unmodified Alpine user space as an app on a stock Samsung TV.

## Libraries and runtimes

- [cryosleep](https://github.com/lukeed/cryosleep) - Freezes a running machine into an encrypted link and resumes it elsewhere, with device moves, shared sessions over WebRTC and a GitHub Action that gives each pull request a running machine ([demo](https://cryosleep.dev/)).
- [Eclipse Docks](https://github.com/eclipse-docks/core) - A browser platform for modular desktop-style web apps, with an extension that boots Alpine or Debian on unkernel and attaches a terminal ([site](https://docks.eclipse.dev/)).
- [ffl-js](https://github.com/nuwainfo/ffl-js) - A FastFileLink SDK for sharing files as peer-to-peer links, whose browser build runs the engine in an unkernel guest ([demo](https://ffl-js.fastfilelink.com/)).
- [Jaunt](https://github.com/jauntsh/jaunt) - Checkpoint a running machine and resume it from a link in another tab, on another device or in the cloud ([demo](https://www.jaunt.sh/)).
- [linux2wasm](https://github.com/flisk-sh/linux2wasm) - One API for a small Linux in the visitor's tab, on unkernel where the browser has JSPI and on v86 elsewhere.
- [omarchy-canvas](https://github.com/CJavierSaldana/omarchy-canvas) - A reusable unkernel display component, shown running the Omarchy desktop.
- [Roomette](https://github.com/adrianliechti/roomette) - Runs a Linux guest inside a Go process with no cgo, hypervisor or helper process (formerly go-unkernel).
- [run-in-linux](https://github.com/tonylampada/run-in-linux) - Runs a command over a set of files in Linux, in Node or a browser tab, and returns stdout, stderr and the exit code.
- [slicc-linux](https://github.com/ai-ecoverse/slicc-linux) - Runs aarch64 and x86-64 Linux programs from SLICC's shell in unkernel, with pipes, exit codes and Ctrl-C working as on Linux.
- [ul](https://github.com/iammatthias/ul) - Serves a directory from Alpine on unkernel inside Node and opens it in a kiosk-mode browser ([site](https://ulstack.com)).
- [unkernel_beam](https://github.com/benoitc/unkernel_beam) - Boots unkernel on erlang_wasm, the BEAM's WebAssembly runtime, with a terminal.
- [unkernel-linux-react](https://github.com/sunwu51/unkernel-linux-react) - Linux as a React component, with OPFS persistence and Wisp networking.
- [unkernel_native](https://github.com/arizkami/unkernel_native) - Runs the kernel natively on Windows with an SDL3 display.
- [unkernel-rs](https://github.com/NJannasch/unkernel-rs) - A native Rust and Wasmtime host library, CLI, Python SDK and MCP server with CoW branching, port forwarding and VMI TLS inspection, with no Node, JSPI or KVM ([PyPI](https://pypi.org/project/unkernel-rs/), [crates.io](https://crates.io/crates/unkernel-rs)).
- [Unkernel Shell SDK](https://github.com/r33drichards/unkernel-shell-sdk) - A Rust and UniFFI SDK for snapshotable Bash sessions.
- [WebMachine](https://github.com/wirtualize/webmachine) - A pre-alpha browser virtualization platform whose first backend is unkernel, with process control, a persistent disk and audio.

## Kernels, images and GPU

- [Akuma](https://github.com/netoneko/akuma) - A separate kernel in WebAssembly that runs unmodified aarch64 Alpine on kwemu, unkernel's AArch64 emulator.
- [eve-unkernel](https://github.com/zededa/eve-unkernel) - The unkernel kernel with EVE-K's config, for EVE-OS in the browser.
- [freebsd-unkernel](https://github.com/stass/freebsd-unkernel) - The FreeBSD kernel in WebAssembly, running FreeBSD/arm64 user space on kwemu.
- [linux-wasm-unk8s](https://github.com/gregbell/linux-wasm-unk8s) - A kernel with container cgroup controllers, for unk8s.
- [NextraOS](https://github.com/TeamFlaxia/nextraos) - A Debian 13 aarch64 image with gcc and make for Flaxia Studio, built against a fork of unkernel, with a Chromium variant.
- [pisco](https://github.com/Yhozen/pisco) - Runs amd64 containers in the browser through a binary lifter, on unkernel's user-mode network stack ([site](https://yhozen.github.io/pisco/)).
- [psboot](https://github.com/eseiker/psboot) - A kexec boot menu for BLS entries and unified kernel images that also runs in unkernel, handing the picked entry to the host over vsock.
- [unkernel-assets](https://github.com/tsirysndr/unkernel-assets) - Nightly wasm64 kernel builds (Linux with ZFS, NetBSD, FreeBSD, OpenBSD), each boot-tested.
- [unkernel-kernels](https://github.com/johnhenry/unkernel-kernels) - Kernels rebuilt with bridge networking, BPF, cgroup controllers and netfilter, with the build recipe.
- [unxnu](https://github.com/Yhozen/unxnu) - A Mac-style desktop on Apple's XNU kernel compiled to WebAssembly and run on kwemu, unkernel's CPU emulator.
- [venus-webgpu](https://github.com/Octember/venus-webgpu) - Vulkan (Venus) on WebGPU, with an unkernel GPU transport.
- [wisp-wt](https://github.com/Octember/wisp-wt) - Wisp over WebTransport, with a Rust relay, an unkernel adapter and a head-of-line blocking benchmark.
- [xnu-unkernel](https://github.com/LakoMoor/xnu-unkernel) - Apple's XNU kernel compiled to WebAssembly, running Darwin/arm64 programs on kwemu in Node or the browser ([demo](https://lakomoor.github.io/xnu-unkernel/)).

## Forks

- [ArnoChenFx/unkernel](https://github.com/ArnoChenFx/unkernel) - Runs the kernel in a local Bun backend, with prebuilt Windows releases and a daily upstream sync.
- [bin01/unkernel](https://github.com/bin01/unkernel) - Bigger kwemu code caches and line-precise `IC IVAU` for HotSpot.
- [JeremySu0818/unkernel](https://github.com/JeremySu0818/unkernel/tree/x64-main) - A native x86-64 and i386 frontend for kwemu with direct x86-to-Wasm JIT.
- [MatiasHiltunen/unkernel](https://github.com/MatiasHiltunen/unkernel) - An Android-focused fork.
- [semistrict/unkernel](https://github.com/semistrict/unkernel) - JIT and paravirtualization optimization branches.
- [zyx-tw/cabin](https://github.com/zyx-tw/cabin) - Adds the kernel parts unkernel leaves out, for Docker, k3s and systemd in Node or the browser.

## Personal sites

- [akash.is](https://github.com/skywalker212/bash-portfolio) - A portfolio that runs as a real Linux terminal.
- [dronovas.lt](https://github.com/DronovasP/portfolio) - A portfolio that boots Alpine Linux in an xterm.js terminal ([site](https://dronovas.lt/)).
- [tsiry-sandratraina.com](https://github.com/tsirysndr/me) - A personal site with a terminal in the browser.

## Articles

- [Browser tabs as a container runtime](https://fzakaria.com/2026/11/25/browser-tabs-as-a-container-runtime) - How tabc and tabernetes turn browser tabs into container hosts.

## Related

- [9tab](https://github.com/burk3/9tab) - The 9front kernel in WebAssembly, where each browser tab is a Plan 9 node.
- [awesome-sandbox](https://github.com/tonguesking/awesome-sandbox) - A wider list of sandboxing tools.
- [waarm64](https://github.com/gbl08ma/waarm64) - A whole 64-bit ARM computer in a browser tab, with a comparison against unkernel ([site](https://waarm64.com/)).

## Finding new projects

New projects show up every day. These [GitHub CLI](https://cli.github.com/) searches find most of them:

```sh
# Repositories that mention unkernel in their README or description, by stars
gh api -X GET search/repositories -f q='unkernel in:readme,description' -f per_page=100 \
  --jq '.items[] | "\(.stargazers_count)\t\(.full_name)\t\(.description // "")"' | sort -rn

# Code that links to the unkernel repository
gh api -X GET search/code -f q='"pithings/unkernel" -repo:pithings/unkernel' -f per_page=100 \
  --jq '.items[].repository.full_name' | sort -u

# Packages that depend on unkernel
gh api -X GET search/code -f q='unkernel filename:package.json' -f per_page=100 \
  --jq '.items[].repository.full_name' | sort -u

# Issues and pull requests about unkernel in other repositories
gh api -X GET search/issues -f q='unkernel -repo:pithings/unkernel' -f per_page=100 \
  --jq '.items[] | "\(.repository_url | sub(".*/repos/"; ""))\t\(.title)"'
```

Found one that isn't here? See [Contributing](#contributing).

## Contributing

Contributions are welcome. Read the [contribution guidelines](CONTRIBUTING.md) first.

This list started from the survey [pi0x](https://github.com/pi0x) compiled in [pithings/unkernel#63](https://github.com/pithings/unkernel/issues/63).
