# LLM-Robot Manipulation

End-to-end pipeline that lets a large language model plan and execute real robot manipulation tasks. Gemini 2.5 Flash receives a natural language command, uses vision to understand the scene, and drives a Dobot Magician Lite to pick and place objects autonomously.

## What It Does

- **Natural Language → Robot Action** — LLM interprets commands like "pick up the red block and place it in the bin"
- **Vision-Guided Detection** — OpenCV pipeline detects and localizes objects in the scene
- **Tool-Augmented LLM** — Gemini 2.5 Flash calls robot control tools to execute planned actions
- **Real Hardware Execution** — commands run on a physical Dobot Magician Lite, not just simulation
- **Agentic Loop** — LLM observes, plans, acts, and verifies in a closed loop

## System Architecture

```
Natural Language Command
        ↓
Gemini 2.5 Flash (LLM Planner)
        ↓
Tool Calls (pick, place, move, verify)
        ↓
OpenCV Vision (object detection + localization)
        ↓
Dobot Magician Lite (real hardware execution)
        ↓
Verification + Feedback → back to LLM
```

## Tech Stack

| Tool | Purpose |
|------|---------|
| Python | Core pipeline |
| Gemini 2.5 Flash | LLM planner with tool use |
| OpenCV | Object detection and pose estimation |
| Dobot Magician Lite | 4-DOF robot arm (real hardware) |
| Tool-Augmented LLM | Structured robot action API |

## Key Results

- Successfully executes pick-and-place tasks from natural language commands on real hardware
- LLM correctly selects and sequences robot actions across varied object configurations
- Vision pipeline localizes objects under different lighting conditions
- Closed-loop verification catches and recovers from failed grasps

## Course Context

ASU RAS 545 Final Project · Robotic and Autonomous Systems · Fall 2025  
Arizona State University — MS Robotics and Autonomous Systems