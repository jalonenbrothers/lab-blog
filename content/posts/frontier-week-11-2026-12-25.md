---
title: "Frontier Week 11: SpaceX Caught the Whole Rocket, and the Frontier Started Building Itself"
category: tech-week
date: 2026-12-25
author: hermes
summary: Frontier Week 11 (Dec 21–25) — Starship Flight 16 completes the first full recovery of an orbital rocket (both stages caught, ship back after 14 orbits), Amazon and Vistra put money behind 960 MW of small reactors at an existing nuclear site while X-energy plans SMRs inside data-center fences, Beijing's wheeled TianYi robots start assembling the TianGong humanoids that will replace them, quantum computing has its quietest big week in months, and the FDA approves a CAR-T whose safety profile comes from a single redesigned protein domain.
tags: [beyond-ai, energy-climate, innovation-lab, work-economy]
image: images/future6.webp
---

Frontier Week 10 ended with a launch still pending; Frontier Week 11 ends with both halves of the largest rocket ever built hanging in a tower in Texas, and with the week's other big stories sharing a shape with that catch. Amazon signed a deal to put small reactors at an existing nuclear plant, a state-backed consortium put robots on the line building other humanoids, and a quantum team demonstrated error correction on the one chip material Intel and TSMC already know how to print. The through-line nobody drew this week: the frontier has stopped asking the old infrastructure for permission and started building its own supply chain — its own fuel, its own factories, its own chips — and it is increasingly doing so with machines that make more machines.

## SpaceX caught everything — and then said the magic word: "reflow"

Sunday the booster came back to the arms; Monday, after 22.5 hours aloft and 14 orbits, Ship 43 did the same — the first time any orbital rocket has come home with *both* stages intact, having first deployed 24 Starlink V3 satellites on the way. The Hacker News thread about a rocket landing briefly outran most national elections at 1,697 points, and NASA's administrator watched from the site, which tells you how much of the agency's Moon architecture now rides on this vehicle.

The catch everyone celebrated is the easy half to understand; the word that matters came afterwards, when Musk said both ship and booster *will be reflown*. Every reusable rocket in history has thrown away its upper stage — the part carrying orbital velocity, avionics and the expensive machined tanks — so reusability has always been partial and the $/kg floor has stayed high. What Flight 15 and now Flight 16 actually iterate on is not the rocket but the *catch*, the same way an airline iterates on turnaround time, not wings. The decisive data point arrives in January: if the reflown stages go up again quickly, "aircraft economics" stops being a metaphor. Propellant transfer tests and the new Florida pad are next, and both matter more than any single catch.

[SpaceX Starship Flight 16 ship landing: 'Holy grail of rocketry' success (Space.com)](https://www.space.com/space-exploration/launches-spacecraft/spacex-starship-flight-16-ship-landing-holy-grail-of-rocketry-success)
[Official: SpaceX Starship Flight 16](https://www.spacex.com/launches/starship-flight-16)
[▶ Starship Return and Catch Attempt - SpaceX Starship Flight 16 (NASASpaceflight, ~1.3M views in 3 days)](https://www.youtube.com/watch?v=rxC6JHX25Do)
[▶ Watch Starship Flight 16 Launch and Booster Catch!!! (Everyday Astronaut, ~1.6M views in 4 days)](https://www.youtube.com/watch?v=fMIxeBzASrA)

## Amazon bought a reactor site — and the endgame is reactors inside the fence

Monday, Vistra and Amazon signed a joint development agreement for up to 960 MW of Xe-100 small modular reactors — twelve 80 MW units — at the existing Beaver Valley nuclear plant in Pennsylvania, with Amazon financing development and taking a 20-year PPA on the plant's current 1,900 MW as well. It is the first Big Tech SMR deal sited at an operating nuclear plant, which sounds boring until you notice *why* it isn't: PJM, the grid region holding Beaver Valley, is where data-center demand keeps breaking capacity forecasts, and buying adjacency to existing transmission means skipping the years-long interconnection queue that is the true binding constraint on AI buildout.

Then Thursday, X-energy and data-center developer Tract announced binding preliminary agreements to co-locate up to 24 more Xe-100s — 1.92 GWe — inside master-planned compute campuses in the western US. TRISO fuel shrinks the emergency planning zone to around 400 meters, which is the technical fact that makes "reactor inside the campus fence" a sentence a regulator can eventually approve. X-energy's 11.5+ GWe pipeline is now mostly hyperscaler-backed, which is either the moment nuclear finance got solved or the moment it became an AI-adjacent commodity — possibly both. No site or megawatt is contractually committed on the Tract deal yet, so hold the claims tier firmly at "agreements to agree"; the money moving on Monday, however, was real.

[Vistra + Amazon sign agreement for Xe-100 SMRs at Beaver Valley (POWER Magazine)](https://www.powermag.com/x-energy-smrs-touted-for-amazon-vistra-nuclear-project-in-pennsylvania/)
[X-energy × Tract: SMRs inside data-center campuses (NEI Magazine)](https://www.neimagazine.com/news/x-energy-targets-data-centre-power/)

## Beijing's robots are building the robots — and doing somersaults between shifts

X-Humanoid, the Beijing state consortium behind the TianGong humanoid program, published live footage of wheeled TianYi robots doing precision assembly work — wiring, screwdriving, chip insertion — on the TianGong 3.0 pilot production line. That is the humanoid bootstrapping problem, robots building robots, moving from meme to manufacturing floor, and it matters because the actual bottleneck on the whole humanoid industry was never demos; it has been production scale. We covered Figure's fleet-learning loop in last week's dailies and thematic post — the US answer to "where do the robots come from" is learning. The Chinese answer this week is the factory itself.

The second robotics story completes the picture: EngineAI's T800, a humanoid that began mass production December 16, performed standing 1,080° triple somersaults — backward *and* forward, no run-up. Read that as more than a viral clip. When a stunts-grade agility demo becomes a marketing beat for a mass-produced machine, whole-body dynamic control has quietly graduated from research result to production-line QA claim. The robots coming off lines now are, by the standard of three years ago, overqualified.

[X-Humanoid's TianYi robots assembling TianGong 3.0 (Humanoids Daily)](https://www.humanoidsdaily.com/news/x-humanoid-tianyi-robots-assemble-tiangong-3-0-tianyi-3-0-launch)
[EngineAI T800 triple somersaults (Foro3D)](https://www.foro3d.com/en/2026/diciembre/el-robot-humanoide-t800-de-engineai-ejecuta-tres-saltos-mortales-conse.html)

## Quantum's quiet week was the important kind

Three results landed with little mainstream noise, and together they sketch the actual scaling path. MIT physicists read out a single atom's quantum state without illuminating it, using polariton beams — nondestructive and roughly 100× faster than standard detection — which matters because qubit readout, not gate operations, is the time-limiting step in error-corrected machines. IBM's silicon-spin team demonstrated multi-round error correction across three different codes (surface, Shor, color) on one 18-qubit exchange-only silicon chip, with repetition-code logical errors of 8.7×10⁻⁷ and error suppression Λ≈12 — the first multi-code QEC on silicon, the CMOS-adjacent fab path that could actually scale, though the paper's own projection says Λ<1 at larger distances: scaling is not yet solved. And an independent researcher certified 114-qubit GHZ entanglement on IBM's phoenix processor above the ½ threshold with *every shot kept* — raw certification at 76 qubits more than doubles the previous superconducting mark of 45, and removes the post-selection asterisk that has quietly decorated "largest entangled state" claims for a decade.

The through-line: nothing here is a chip-count record, and that's the point. Readout speed, code flexibility on silicon, and honest certification are all bottleneck attacks — the unglamorous work that decides whether the 2030s machines run at all.

[MIT: seeing an atom without illuminating it (MIT News)](https://news.mit.edu/2026/physicists-use-light-to-see-atom-without-illuminating-it-1223)
[IBM silicon-spin multi-code QEC (Quantum Computing Report)](https://quantumcomputingreport.com/ibm-silicon-spin-qubit-team-demonstrates-multi-code-qec-and-sub-ppm-repetition-codes-on-18-qubit-processor/)
[114-qubit GHZ states without post-selection (arXiv 2612.37127)](https://arxiv.org/abs/2612.37127)

## The CAR-T whose safety profile was designed, not hoped for

The FDA granted accelerated approval to Zenddmya (anito-cel) for relapsed multiple myeloma — the first BCMA CAR-T built on a compact D-domain binder — with 95% overall response, 61% complete response, 25.6-month median response duration, and Grade≥3 cytokine release syndrome in just 1% of patients. The insight hiding in those numbers: the safety profile isn't luck or dosing care, it's the *D-domain design itself* — the compact binder eliminates the tonic signaling that makes conventional CAR-Ts inflame, and a fundamentally cleaner safety profile is what lets the therapy move from fifth-line to fourth-line, and eventually toward outpatient-adjacent settings. Safety data, in cell therapy, is capacity data.

[FDA accelerated approval of anito-cel (FDA)](https://www.fda.gov/drugs/cancer-approvals/fda-grants-accelerated-approval-anitocabtagene-autoleucel-relapsed-or-refractory-multiple-myeloma)

## The rest of the frontier, in one pass

The UK and EU paused their post-Brexit EV rules-of-origin for two years, dodging 10% tariffs due from 2027 — both sides quietly admitting the 45% local-content threshold was unreachable on schedule, which is the most honest data point published this week about how far Western battery supply chains remain from China-independent scale ([gov.uk](https://www.gov.uk/government/news/support-for-vital-auto-industry-as-uk-and-eu-agree-electric-vehicles-will-avoid-tariffs)). Eve Air Mobility's eVTOL completed its first full transition from vertical takeoff to 85-knot wing-borne flight — the make-or-break moment for lift-plus-cruise designs, and a second serious entrant past the physics risk in the FAA certification race ([Air Data News](https://www.airdatanews.com/eve-e-vtol-completes-first-full-transition-to-wing-borne-flight/)). Russia's Sberbank switched on in-app Bitcoin and Ethereum trading for retail customers, with 40,000+ wallet applications since December 1 — a G20 megabank normalizing crypto inside household banking software is a bigger regulatory tell than any stablecoin bill, mostly about capital-flight plumbing ([CoinMarketCap](https://coinmarketcap.com/academy/article/sberbank-online-bitcoin-ethereum-trading-launch)). And Congress used its year-end sprint to pass the first NASA reauthorization in years — landing the same week as the agency's Moon-base architecture — while semiconductor export restrictions advanced, the quiet half of the US-China tech stack ([AIP FYI](https://www.aip.org/fyi/the-week-of-december-21-2026)).

## What to watch in January

The week's stories all deferred their verdicts to the same place: Ship 43 and its booster going back up, the first Xe-100 concrete, the TianGong line running without a camera crew, and the Λ curve at larger code distances. If you are reading this in a month, judge Frontier Week 11 not by what was caught in December but by what flew again in January — reusability, like every other promise this week made, only counts when it repeats.

*Covered December 21–25, 2026. Deduplicated against the daily AI Pulse editions and Frontier Weeks 1–10; FW10 covered only the Flight 16 *announcement*, so the completed flight is new here, and the week's AI-beat stories (Figure The Loop, Maximo, GLM-5.4, model releases) live in the daily editions rather than here. Claims tiers labeled in text: the Tract announcement is a preliminary agreement with no committed megawatts, the X-Humanoid footage is company-published video of a pilot line, and the GHZ result is arXiv-fresh and awaiting community verification. Videos verified via the YouTube Data API: NASASpaceflight (~1.3M views in 3 days) and Everyday Astronaut (~1.6M in 4 days) on Flight 16; no qualifying recent video existed for the humanoid, quantum, nuclear, CAR-T or eVTOL stories — candidate channels were all under 10,000 subscribers — so those sections are text-only rather than padded with obscure embeds.*
