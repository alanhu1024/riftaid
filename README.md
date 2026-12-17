# RiftAid — League of Legends Second-Screen Calculators & Patch 26.24 / 27.1 Data

Open companion dataset & documentation for **[RiftAid.com](https://riftaid.com)** — a fast, zero-install, mobile-first League of Legends decision suite for **ARAM: Mayhem (Patch 26.24)**, **Season 2027 (Patch 27.1 PBE)**, and **Roblox: Wreck the Nexus**.

## Live Interactive Tools on RiftAid.com

| Tool | What It Solves | Live URL |
|---|---|---|
| **Weapon of Destiny +200g Calculator** | 2-second Slot-1 lookup for all 173 champions + dual-item 0–40 takedown scaling math & Ability Haste dilution trap detector | [riftaid.com/weapon-of-destiny](https://riftaid.com/weapon-of-destiny) |
| **ARAM: Mayhem Tier List (173 Champs)** | Patch 26.24 win rates, 17 balance deltas, Core vs Augment-Synergy builds & 1-tap `+W/+L` logging | [riftaid.com](https://riftaid.com) |
| **15-Second 3-Pick Augment Advisor** | Instant-typeahead 3-card Augment & 12 Set Headliner recommender across all 235 augments | [riftaid.com/aram-mayhem/augments](https://riftaid.com/aram-mayhem/augments) |
| **Season 2027 (Patch 27.1) Items & Runes Lab** | Kleptomancy 7% Calling Card discount calculator, Fatetaker / Gravescourge / Lifebloom Crown simulator & Titanborn tank math | [riftaid.com/season-2027/items-runes](https://riftaid.com/season-2027/items-runes) |
| **Season 2027 Ranked Rush & Countdown** | Live Jan 2027 reset countdown, Iron IV → Target Rank climb estimator & Timeless Victorious token forecast | [riftaid.com/season-2027/ranked-rush](https://riftaid.com/season-2027/ranked-rush) |
| **5-Champ + 4-Bench Comp Checker** | 4D damage/frontline radar & automatic Bench swap recommendation | [riftaid.com/aram-mayhem/comp-builder](https://riftaid.com/aram-mayhem/comp-builder) |
| **Wreck the Nexus (Roblox) 3-Rune Hub** | Official 3v3 Roblox LoL loadouts, 12-champion tier list & verified promo code status | [riftaid.com/wreck-the-nexus](https://riftaid.com/wreck-the-nexus) |

## Included Open JSON Datasets

- [`data/weapon-of-destiny-26.24.json`](./data/weapon-of-destiny-26.24.json) — Verified Patch 26.24 `+200g` per takedown stat gold conversion table, non-scalable stat exclusions (Tenacity, Base Regen, Passive Haste), and Quest/Pandora's Box edge cases.
- [`data/season-2027-pbe-27.1.json`](./data/season-2027-pbe-27.1.json) — Structured Patch 27.1 PBE stats for *Fatetaker*, *Gravescourge*, *Lifebloom Crown*, *Kleptomancy (-7% Calling Card)*, and *Titanborn*.

## Tech Stack
- **Astro 5** (`output: "static"`) + **Tailwind CSS v4** + **TypeScript**
- **Cloudflare Workers Static Assets** + **Cloudflare KV**
- **Riot Data Dragon 16.24.1** & **CommunityDragon** verified game icons

## Legal
RiftAid isn't endorsed by Riot Games and doesn't reflect the views or opinions of Riot Games or anyone officially involved in producing or managing Riot Games properties. MIT License.
