# Hi. I'm Arbion, I'm an engineer.

I have no business being in software. I began studying Philosophy at the University of Oxford, then immediately (and prematurely) defected to specialise in the artisanal craft of software. My joy was spoilt in November 2025 by Anthropic's release of Opus 4.5.

I was born in 2004. As of December 2026, I've worked four fixed-term software contract gigs, tried two jobs and raised pre-seed capital once. I've worked in three US states, two countries in Europe and China. I've dabbled in a great many disciplines and would describe myself as a hacker. I enjoy hackathons.

> **hacking** *(noun)* — the playful solving of technical problems that require a deep understanding of a system, especially a computer system.

An example of me hacking: a former client offered me a PCR machine during a hackathon. Within forty-eight hours, Clement Heyd and I were [on Hackaday](https://hackaday.com/2025/03/01/making-a-pcr-machine-crypto-sign-its-results/) for turning it into a truth-telling machine. We used glitter-laden nail polish to make physical tampering obvious and an appliance called “Zymbit” to cryptographically sign each reading, so you could tell if somebody had fiddled with the results.

## Some Open Source Stuff (Curated)

- [SuperVM](https://github.com/ToxicPine/SuperVM) — I was renting VMs to friends and wanted to see how many I could pack onto the same server at once. Along the way I discovered [one weird trick for deduplicating memory pages that AWS doesn't want you to know about](https://toxicpine.github.io/posts/MultiplyingVMDensity/).
- [nix-container](https://github.com/ToxicPine/nix-container) — I wanted to host persistent, multi-user Linux environments on the likes of Fly.io. You can install `htop` without me rebuilding the image.
- [nix-supervise](https://github.com/ToxicPine/nix-supervise) — I needed something to keep services running in the aforementioned containers. You can now use the same Nix service definitions on Linux, macOS and in Docker.
- [Nixie](https://github.com/ToxicPine/nixie) — For those of you who love Nix and would like to inflict it on people who don't have it installed, I maintain a fork of Nixie with a few fixes and tweaks.
- [/offload](https://github.com/ToxicPine/offloads) — Type `/offload` in Claude Code or Codex to send a task, your working directory and your development environment to another computer. You may now shut your laptop.
- [hometool](https://github.com/ToxicPine/hometool) — I wanted to tell an agent “find me a room in London within half an hour of here and forty minutes of there, somewhere with lots of pubs, preferably on a quiet street”. This gives it the tools to work out where on earth that is and search Rightmove and SpareRoom within the resulting oddly shaped polygon.
- [Veracity Labs](https://github.com/VeracityLabs) — I founded a company to prove a photograph came from a real camera without telling you *which* camera. We ended up with [a general-purpose anonymous credential system](https://github.com/VeracityLabs/nameless-py) and, somewhat less predictably, [a bioreactor](https://github.com/VeracityLabs/truth-machines).

## Stuff I've Worked On Privately

- At EXO Labs, I led the research behind [evML](https://github.com/exo-explore/evML/blob/main/A_Preliminary_Report_On_evML.pdf). Suppose I pay you to run a neural network on your computer and catch you making up the answers. I could ban your account, but you could make another one. What if I banned your computer? We modelled how often I'd have to spot-check your work for honesty to be your most profitable strategy.
- In 2022, young and naïve, I attempted to reinvent the banknote. Mine contained a cryptographic smart card and was redeemable for Bitcoin.
- I built the operating system for Market Machines’ “Cash to Kalshi” ATM-like thing. I published the [NixOS appliance template](https://github.com/ToxicPine/nixos-appliance-template) as open source. I also designed and physically built the metal enclosures, and made [this video](https://lnkd.in/p/e4bHr54i), which I personally find very funny.
- In Shenzhen, I helped some friends build a wearable cortisol sensor featuring custom-made microscopic needles. I designed the PCBs, wrote the firmware in Rust and built the mobile app.
- I made [Friends From The Files](https://chromewebstore.google.com/detail/friends-from-the-files/ppdpangpgogfepjbladiibkgjlcopgfa), a Chrome extension that cross-references the names of your LinkedIn connections with those in the Epstein court documents. The Chrome Web Store lists it under “Just for Fun”.

I occasionally [write things here](https://toxicpine.github.io/).
