+++
title = 'Portage, trusted computing made easy'
date = '2026-12-17'
draft = false
+++

The SSD in my desktop died exactly one year after the last one. From the numbers I got from [`smartctl`](https://man.archlinux.org/man/smartctl.8.en), I worked out that I'd used about 0.41% of the writes the drive was rated for. So much for guessing how long an SSD will last. I should probably start making those weekly backups.

I'd used Arch Linux every day for seven years. I liked getting new kernels, drivers and Docker releases quickly, and the same machine served me well for development, my home lab and gaming. I updated it every week. The only time I remember an update breaking my desktop was when SDDM, my login screen, stopped working. The previous version was still in pacman's cache. I [installed that version again](https://wiki.archlinux.org/title/Downgrading_packages), and I was back in.

I could have run `archinstall` and restored my config files from Git with a tool like chezmoi. Keeping `/home` on an NFS share would also save me from copying all my personal files back. I'd been using macOS at work, though, and I missed being able to ask one package manager where all my software came from. With an empty drive in front of me, I had time to follow that thought. [Arch's guided installer](https://archinstall.archlinux.page/) · [Managing dotfiles with chezmoi](https://www.chezmoi.io/)

## Can I rebuild what I download?

When pacman checks a package signature, it checks that someone with a trusted key signed the package and that the file hasn't changed since. I had a second question. If someone built the same source code with the same tools, settings and instructions, would they get exactly the file I downloaded? That's what a reproducible build lets me check. [How pacman checks signatures](https://man.archlinux.org/man/pacman.conf.5.en#PACKAGE_AND_DATABASE_SIGNATURE_CHECKING) · [What makes a build reproducible](https://reproducible-builds.org/docs/definition/)

Arch publishes its rebuild results. On December 17, 2026, its dashboard showed that 284 of the 300 packages it tracked in the `core` repository had passed. One of the logs that caught my eye was for `linux 7.3.9.arch1-1`, the kernel itself. The build finished, but the rebuilt package and the published package had different hashes. Even a timestamp can change a hash. The log left me with a question about what differed, and I appreciated that Arch gave me a way to ask it. [Arch's live dashboard](https://reproducible.archlinux.org/) · [The kernel rebuild log](https://reproducible.archlinux.org/api/v0/builds/1178160/log) · [How timestamps affect builds](https://reproducible-builds.org/docs/timestamps/)

The kernel matters to me because everything else on my machine depends on it. I wanted to be able to read a package's build instructions, change an option and build it myself. Gentoo's package manager, Portage, makes that an ordinary part of installing software. That's what persuaded me to try Gentoo on the new drive.

## Getting Gentoo to boot

My first hurdle was the installation USB. I couldn't get it to start with my Secure Boot setup. Windows lives on a separate SSD, and I wanted to keep Secure Boot enabled for gaming. Some games check for it. For example, Valorant on Windows 11 requires both Secure Boot and TPM 2.0. Secure Boot also does something I want on the Linux side. It lets the firmware check that it trusts the boot software before running it. [Valorant's system requirements](https://playvalorant.com/en-us/specs/) · [Gentoo's Secure Boot guide](https://wiki.gentoo.org/wiki/Secure_Boot)

It took a few hours, some help from an LLM and a bit of practice with tools I hadn't used in years. By the end I could boot Gentoo with Secure Boot enabled and still boot Windows. To get there, I chose Gentoo's prebuilt kernel. I'm writing this on that very kernel. [Gentoo's prebuilt kernel package](https://packages.gentoo.org/packages/sys-kernel/gentoo-kernel-bin)

I still had to decide what to trust. A Gentoo install starts with a stage 3 archive, a small working system that already includes a compiler. I can check Gentoo's signature on that download. Rebuilding the archive and comparing every byte is a separate job. One Gentoo user documented an attempt and listed the files that still differed. I could go further and build my own stage with Catalyst. For this desktop, I was happy to start with Gentoo's archive. [Installing and verifying a stage 3](https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/Stage) · [One user's rebuild results](https://wiki.gentoo.org/wiki/User:OstCollector/Reproducible_Build) · [Building stages with Catalyst](https://wiki.gentoo.org/wiki/Catalyst)

## Choosing what goes into Firefox

Twenty years ago, a friend of mine left his computer running for two months while he built Gentoo. That's the story I think of when people ask about compile times. On my desktop today, the part I spend time on willingly is choosing what goes into a build. I was surprised to learn that the ChromiumOS team uses Portage to build system images for Chromebooks, too. [How ChromiumOS uses Portage](https://www.chromium.org/chromium-os/developer-library/guides/portage/ebuild-faq/)

Take Firefox. On Gentoo I can use a setting called a USE flag to choose whether Firefox builds support for JACK, an audio system. If I don't use JACK, I can put this line in `/etc/portage/package.use/firefox` on a system where `package.use` is a directory.

```text
www-client/firefox -jack
```

The next time Portage builds Firefox, it leaves out JACK support. That one line applies to Firefox, so I can still use JACK in another program. I like being able to make a decision that small. In a browser, each optional feature I leave out is one less piece of code I have to trust. [Firefox's available USE flags](https://packages.gentoo.org/packages/www-client/firefox) · [How to set flags for one package](https://wiki.gentoo.org/wiki/Handbook:AMD64/Working/USE)

## What it costs

I enjoy looking through build options on my own machine. I can see why I'd feel differently with a work deadline and a browser still compiling. Build times are manageable on my desktop, and when I need something right away, Portage can install a binary package if Gentoo has one that matches my settings. I can build Firefox the way I like it and take the prebuilt kernel on the same machine. [Gentoo's guide to binary packages](https://wiki.gentoo.org/wiki/Gentoo_Binary_Host_Quickstart)

## What I learned from building an editor

I went looking for an alternative to VS Code and found Zed. When I asked Portage to build it, one name in the list of dependencies made me stop. On my machine, Portage proposed `dev-lang/rust-bin`, the prebuilt Rust compiler. Why that one when Gentoo also had `dev-lang/rust`, which builds the compiler from source? [Building Zed on Linux](https://zed.dev/docs/development/linux)

The answer was right there in Gentoo's build rules. They list the prebuilt compiler first when asking Portage for Rust. If both versions of a suitable compiler are already installed, the build uses the one compiled from source. I'd set out to try a text editor, and by the time I had it running, I wanted to learn Rust. [Gentoo's Rust dependency list](https://github.com/gentoo/gentoo/blob/de7dd61514a192f9c27416e7f22cccff6b179c91/eclass/rust.eclass#L249-L266) · [How Gentoo selects an installed Rust compiler](https://devmanual.gentoo.org/eclass-reference/rust.eclass/index.html)

As a web developer, I've found that habit useful in DevOps work too. When I see an unexpected dependency in one of my own apps, I want to know what pulled it in and whether I actually use it. That's what I enjoy most about Portage. Even installing a text editor can teach me something about the system I use every day.

If you've got an old tower gathering dust, give Gentoo a try on it. Pick a program you use, look through its build options and see what you'd change.
