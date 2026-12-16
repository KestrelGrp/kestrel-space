# Project Kestrel Space — Prototype (Eras I–III)

A free fan-made playable first prototype of the *Project Kestrel* career space-company game.
It runs in the browser and is written in vanilla JavaScript, using three.js for 3D and Vite for building.

## Trailer
[![Watch the sneak peak trailer](https://img.youtube.com/vi/OgfqGI8-UCs/maxresdefault.jpg)](https://youtu.be/OgfqGI8-UCs)

# What's in this prototype

| Area | Status |
|---|---|
| **Career start & economy** | Money (daily salaries), Science and Prestige. You can take an emergency grant if you go broke. Time controls: pause, 1×, 2×, 5×. |
| **Research** | Full tech tree for **Era I – Experimental** (6 nodes), **Era II – Orbital** (9 nodes) and **Era III – Crewed & Lunar** (10 nodes: Mammoth-8, large tank, Finch-Vac, Kestrel-Cryo + cryo-rated tanks, composite tanks, large fairing, high-gain dish, large solar array, three-seat capsule, reusable-operations refund, docking): research takes science and days (Era III research runs at 64% of the standard duration). **An era unlocks only when every node of the previous era is researched.** Era III additionally needs R&D Level 2 (Era IV needs Level 3). Eras IV–VIII are placeholder nodes for now |
| **Vehicle Designer** | A stage-stack designer. Each stage has an engine, a tank size and count, a tank material and optional boosters. The command & payload section has the command unit, fairing, antenna, battery and solar panel. The catalog shows only unlocked parts. There are templates, save / save-as / delete, and live stats (Δv vac/SL, mass, TWR, payload to LEO, reliability, cost). Ready / Marginal / Incompatible checks run against the selected mission. |
| **Mission Control** | Active / planned / completed lists and available missions. The mission lifecycle is planning → vehicle assignment → payload integration → launch prep → launch → flight → completion. There are trajectory schematics, objectives, rewards, payload requirements and a briefing. |
| **Vehicle Launch** | A pre-launch checklist and weather (storms force a scrub), then the countdown. The flight is fully automated: a 2D physics simulation with drag, a gravity turn, automatic staging, booster separation, fairing jettison, circularization, parachute recovery and seeded failures, shown live in 3D. It has 4 camera modes (Pad, Close-up, Tracking, Flight Path), telemetry, time warp, skip-to-event, and a humorous mission report. |
| **Rivals** | 3 AI agencies (Celestia, Duna Exploration Co., Orbitalis) work through the milestones in the background, with success and failure news and a prestige ranking. |
| **Facilities** | Isometric 3D space center with six facilities: VAB (max stages, build speed), Launch Pad (max launch mass 25 / 60 / 200 t), Mission Control (simultaneous missions, payout bonus), R&D (tech-tree eras, research speed), Tracking Station (not built at start; required for satellite contracts; orbital science bonus) and Astronaut Center (crewed prestige bonus). Upgrades cost money + science, take days to build (one at a time) and add daily upkeep.|
| **Tracking Station** | Orbital map of the Kerbol system (Moho, Eve, Kerbin, Duna, Dres, Jool, Eeloo plus the Outer Planets Mod bodies Sarnus, Urlum, Neidon and Plock), the Kerbin system and the Mun/Minmus (zoom, pan, smooth transitions; Mun & Minmus need Tracking Station Level 2, other planets Era IV + Level 3). Successful orbital missions leave spacecraft in orbit (satellites, flyby probes, test articles, docking target, station) with telemetry, signal strength from the Tracking Station level, targets and automated manoeuvre planning (circularize, raise/lower orbit, Mun/Minmus flyby or orbit for science, return to Kerbin). Event log with filters. 

Code and build instructions coming soon!
