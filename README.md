# ControVirtual

Robot learning and XR teleoperation for an SO-101 robot arm, built at StarkHacks 2026.

**Honorable Mention, Best Use of AMD Tech** ([Devpost](https://devpost.com/software/team-too))

> **The project code is in the team repository: [sdewhitt/ControVirtual](https://github.com/sdewhitt/ControVirtual).**
> This repository only records the LeRobot and SmolVLA base versions that we started from.

## What it does

A person wears a Meta Quest headset and gives the robot a spoken command. The headset sends the command to a local server. A browser-based digital twin shows the camera feed and the arm's joint state.

We also fine-tuned [SmolVLA](https://huggingface.co/lerobot/smolvla_base), a small vision-language-action model, on one task: pick up a screwdriver and place it on a piece of paper.

```mermaid
flowchart LR
  Q[Meta Quest app<br/>Unity] -- voice command --> B[Voice bridge<br/>WebSocket server]
  R[SO-101 arm] -- joint state --> B
  B -- robot state --> T[Digital twin<br/>Flask + A-Frame]
  C[Cameras] -- video --> T
  D[Teleoperated episodes] --> F[SmolVLA fine-tuning<br/>LeRobot + PyTorch]
```

## Fine-tuning

| Item | Value |
| --- | --- |
| Base model | `lerobot/smolvla_base` |
| Robot | SO-101 follower arm |
| Data | About 50 teleoperated episodes (15,380 frames at 30 fps) |
| Cameras | Overhead and wrist |
| Training | Up to 20,000 steps, batch size 32 |
| Task success | 0% with the base model, about 75% after fine-tuning |

The success rates come from our tests at the hackathon. The repository does not include a trial log.

## Limits

- The policy learned one task in one setup. Expect it to fail with new objects, lighting, or camera angles.
- The voice-to-policy loop is not complete. In the team repository, `run_smolvla_voice.py` still needs code that builds observations from the live cameras and joints.

## My part

Jack White ([@jackthetoga](https://github.com/jackthetoga)): the voice bridge between the Quest app and the robot server, real-time joint position polling, recording through the bridge, and the SmolVLA fine-tuning.

## Team

Built with [Seth DeWhitt](https://github.com/sdewhitt), [Elliott Miller](https://github.com/elliottbmiller), and Aditya Gandhi.

## Run it

Follow the [quick start in the team repository](https://github.com/sdewhitt/ControVirtual#readme). It includes a simulated telemetry feed, so you can try the digital twin without a robot.
