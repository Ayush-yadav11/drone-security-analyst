# Drone security analyst for a docked drone

A working prototype for the FlytBase Agentic AI assignment: an agent that reads a day of docked-drone captions and telemetry, keeps every vehicle and person as one identity across the whole day, raises rule based alerts with their evidence, and answers questions about what it saw.

Live: https://ayush-yadav11.github.io/drone-security-analyst/

What it does, in one line: 4,320 frames in, five alerts with their evidence frames out, plus an index of every frame that can be queried by time or by object.

The video captions and telemetry are simulated so the demo runs anywhere with no key and no bill. Everything above the caption is real: the parser, the tracker, identity resolution, the seven rules, the inverted index, the question answering, and the 16 checks that run inside the page.

Plain static files, no build step, no backend. Open index.html or the live link.
