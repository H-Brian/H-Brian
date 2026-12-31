# H. Brian

I run [Rumi Robotics](https://rumirobotics.com/), an independent applied robotics research lab. We combine robotics research, computer science, and mathematics to expand what robots can learn, where they can work, and what they can do for people.

I build software for robots people already own. Explore [the research](https://github.com/H-Brian/rumi-research), try [Nightbench](https://github.com/H-Brian/nightbench), or start with [the robotics primer](https://rumirobotics.com/primer/).

**[Can a robot act on an old picture?](https://rumirobotics.com/clock-check/)** In my moving-target simulation, a 200 ms delay cut successful placements from 34 to 11 of 50. Predicting ahead recovered 22 but asked for more acceleration. I’m testing how to verify what happens after a generated routine runs. [Reproduce the result](https://github.com/H-Brian/rumi-research/tree/main/studies/observation-age) · [Research agenda](https://github.com/H-Brian/rumi-research/blob/main/AGENDA.md#verifying-generated-routines).

[![A simulated arm releases a cube that catches on the rim](https://raw.githubusercontent.com/H-Brian/rumi-research/main/studies/scara-insertion/lower.gif)](https://rumirobotics.com/research/briefs/scara-insertion/)

*MuJoCo simulation. A 3 mm aiming error is enough to miss. [Compare three replays](https://rumirobotics.com/research/briefs/scara-insertion/).*

**[Do five simulators agree?](https://rumirobotics.com/research/cross-simulator/)** I tried the same 128 placements in MuJoCo, Bullet, Jolt, PhysX, and Drake. The five split on 67 outcomes. [Evidence matrix](https://rumirobotics.com/research/cross-simulator/#matrix) · [Code and results](https://github.com/H-Brian/rumi-research/tree/main/studies/arm-transfer)

**[When does a second gripper marker help?](https://github.com/H-Brian/rumi-research/tree/953d44dac7c69fb1207bc27b8c66e2be2acc7f26/studies/two-gripper-markers)** With the first marker briefly covered beside a small distractor, a backup raised simulated fall detections from 0/32 to 32/32 in each physics engine. In a clear view both methods already caught every fall. Two similar objects left every guarded decision at the episode level unknown. [Explore the comparison](https://rumirobotics.com/research/briefs/two-gripper-markers/).

**[Can AI identify robot events?](https://github.com/H-Brian/rumi-research/tree/main/studies/gam-robot-timing)** In 12 engineered simulated clips, GAM triggered on all 22 absent-event queries under four configurations. RGB triggered on two. A limited negative result, not physical validation or a general model claim.

## Try the work

- [**Nightbench**](https://github.com/H-Brian/nightbench) checks LeRobot datasets. [Run the browser diagnostic](https://rumirobotics.com/diagnose/) or [try four examples locally](https://github.com/H-Brian/nightbench/blob/main/CHECK.md).
- [**Did the robot really succeed?**](https://rumirobotics.com/workshop/) is a free 60-minute workshop. Run it with a browser, a partner, and a little skepticism. [Instructor guide](https://rumirobotics.com/workshop/instructor.html)
- [**Rumi Research**](https://github.com/H-Brian/rumi-research) publishes test code, data, and limitations. [Reproduce a result](https://github.com/H-Brian/rumi-research/blob/main/REPLICATE.md).

## Three findings

- [A recording error](https://rumirobotics.com/video-boundary/) paired 9 of 40 commands with the wrong image after a forced frame drop. [LeRobot PR discussion](https://github.com/huggingface/lerobot/pull/4989#issuecomment-7886715152)
- [Video duration alone](https://rumirobotics.com/judge-audit/) matched 463 of 495 human decisions on two public SO-101 tasks.
- [A gripper reopening](https://rumirobotics.com/research/briefs/completion-audit/) falsely approved 83 of 103 failed placements in a shelf simulation.

I also shared [a check for misleading spread on constant sensors](https://github.com/huggingface/lerobot/issues/5289#issuecomment-7886723844) with LeRobot maintainers. Independent reruns and counterexamples are welcome.

[Lab Journal](https://rumirobotics.com/library/) · [Hugging Face](https://huggingface.co/spaces/H-Brian/nightbench) · [Contact me](mailto:hbrian@rumirobotics.com)
