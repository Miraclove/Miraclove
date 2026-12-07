# Jimmy Peng

At Human Computer Lab in Toronto, I train and fine-tune perception–action models on multimodal robot data and evaluate their behavior on physical robots. I also design the onboard software architecture that connects sensing, robot behavior, and motion control.

### Robot learning and evaluation

- **Data and models.** I build versioned training datasets from multimodal sensor recordings, handling synchronization, calibration, and data cleaning. My model work spans vision-language-action (VLA), diffusion, and world models.
- **Simulation and on-robot evaluation.** I use MuJoCo and Isaac Lab for robot simulation and reinforcement learning experiments. I compare offline metrics with observed behavior on hardware and assess inference latency, memory use, and throughput.

### Robot software architecture and control

- **System design.** I define module boundaries and interface contracts, and design message transport to bound latency and isolate faults. I build the release and observability workflows for on-robot software, including versioned deployments, health checks, and structured logging.
- **Motion and motor control.** I work on closed-loop motor control, including feedback-loop timing and jitter, forward models, and gravity modeling and compensation. I optimize animation curves for robot motion.

### Selected ML engineering work

At Shengqu Games, I used DeepSpeed ZeRO and Accelerate to reduce distributed LLM training wall-clock time by roughly **60% on four A100 GPUs**. I also built inference and VS Code integrations for API-aware code completion. [DevAssistant](https://github.com/Miraclove/DevAssistant) · [Portfolio](https://www.pengwz.info/)
