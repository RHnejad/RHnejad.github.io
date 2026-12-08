# Reyhaneh Hosseininejad: Curriculum Vitae

> Markdown version of https://rhnejad.github.io/cv.html. Last updated December 2026.

PhD candidate at EPFL in Robotics, Control, and Intelligent Systems, with a thesis on 3D human motion for robotics. Expected graduation in 2027 (month flexible). Open to research internships (from early 2027) and full-time roles.

- Email: reyhaneh.hosseininejad@epfl.ch · hosseininezhad.r@gmail.com
- Links: [Website](https://rhnejad.github.io/) · [EPFL profile](https://people.epfl.ch/reyhaneh.hosseininejad) · [Google Scholar](https://scholar.google.com/citations?user=06Jxtj8AAAAJ) · [GitHub](https://github.com/RHnejad) · [LinkedIn](https://www.linkedin.com/in/reyhaneh-hosseininejad-a2b54b138/) · [CV (PDF)](https://rhnejad.github.io/assets/CV.pdf)

## Experience

### Doctoral Assistant, VITA Lab, EPFL, Switzerland (2022–present)

**3D Human Pose and Motion**

- Achieved state-of-the-art results in human motion forecasting with *MotionMap* (CVPR 2025), a heatmap representation that captures several plausible futures and their uncertainty.
- Developed *HHI-Assist* (RA-L 2025, presented at ICRA), a motion-capture dataset and benchmark of close-contact physical assistance between people, with a Transformer-based diffusion baseline.
- Applied cross-task consistency between direct 3D estimation and 2D→3D lifting to improve 3D human pose estimation.
- Developing a physics-based evaluation of generated two-person motion (paper in preparation).
- Used TrajNet++ to forecast the movement of professional hockey players from positional data.

**Reinforcement Learning and Physics Simulation**

- Trained reinforcement learning motion-tracking policies in simulation (PPO; ProtoMotions on Newton (NVIDIA Warp), PHC on Isaac Gym).
- Collaborating with the NeuroRestore lab on a virtual-patient model of spinal cord injury that maps spinal cord stimulation to muscle (EMG) responses, using MyoSuite on MuJoCo.

**World Models and Other Projects**

- Building an action-conditioned driving world model for closed-loop testing of driving policies, which turns multi-car Newton simulations into realistic video with LTX-2 (depth and motion-track conditioning).
- Explored physics-informed text-to-motion generation.
- Built a large Persian speech dataset with a custom data pipeline and fine-tuned an LLM-based text-to-speech model on it (full fine-tuning and LoRA, multi-GPU training).

### Research Assistant, CAST, University of Tehran (2017–2022)

- Trained a reinforcement learning walking policy for the Surena IV humanoid in PyBullet, with a motion-imitation term in the reward, and built its custom Gym environments, trajectory generation, and inverse kinematics ([Master's thesis](https://rhnejad.github.io/thesis.html)).
- Designed and built a 6-DoF robotic prosthetic hand (3D-printed and machined parts, hand-built electronics, Arduino) controlled by an EMG-based classifier (BS final project).
- Simulated walking patterns for Surena IV in the Choreonoid simulator (BS research).

### Research Assistant, Applied AI Lab, University of Tehran (2020–2022)

- Keratoconus detection from corneal topography images.

### Research Intern, RCBTR, IK Hospital Complex, Tehran (2016)

- Calibration phantoms for micro-CT scans.
- Designed 3D-printed molds and made silicone breast-tumor models for biopsy training.
- Developed training tools for the Sina surgical robot.

## Selected Publications

\* Equal contribution

- **MotionMap: Representing Multimodality in Human Pose Forecasting.** Reyhaneh Hosseininejad\*, M. Shukla\*, S. Saadatnejad, M. Salzmann, A. Alahi. CVPR 2025. [Paper](https://openaccess.thecvf.com/content/CVPR2025/html/Hosseininejad_MotionMap_Representing_Multimodality_in_Human_Pose_Forecasting_CVPR_2025_paper.html) · [arXiv](https://arxiv.org/abs/2412.18883) · [Code](https://github.com/vita-epfl/MotionMap)
- **HHI-Assist: A Dataset and Benchmark of Human–Human Interaction in Physical Assistance.** S. Saadatnejad\*, Reyhaneh Hosseininejad\*, J. Barreiros, K. Tsui, A. Alahi. RA-L 2025, presented at ICRA. [Paper](https://ieeexplore.ieee.org/document/11071897/) · [arXiv](https://arxiv.org/abs/2509.10096) · [Project](https://sites.google.com/view/hhi-assist/home)
- **PoseDriver: A Unified Approach to Multi-Category Skeleton Detection for Autonomous Driving Assistance.** Y. Borhani, T. Mordan, Y. Wang, Reyhaneh Hosseininejad, J. Khoramdel, A. Alahi. Under review, 2026. [arXiv](https://arxiv.org/abs/2603.23215)
- **Physics-Derived Plausibility Metrics for 3D Human–Human Motion Generation.** Reyhaneh Hosseininejad, T. Van Der Meer, M. Shukla, A. Alahi. In preparation, 2026.

## Education

- **PhD, EPFL (EDRS), Robotics, Control, and Intelligent Systems** (2022–present). Thesis: *3D Human Motion: From Multimodal Forecasting to Physics-Informed Generation.* Advisor: Prof. Alexandre Alahi.
- **MSc, University of Tehran, Mechanical Engineering** (2019–2022). Thesis: *Controlling a Biped Robot with Reinforcement Learning.* Advisors: Prof. Aghil Yousefi-Koma and Prof. Massoud Shariat-Panahi.
- **BSc, University of Tehran, Mechanical Engineering** (2014–2019). Minor in Computer Engineering.

## Teaching & Supervision

- **Teaching Assistant, EPFL** (2022–2026): Deep Learning for Autonomous Vehicles · Introduction to Machine Learning for Engineers.
- **Teaching Assistant, University of Tehran** (2017–2021): Artificial Intelligence · Measurement Systems and Instrumentation · System Identification · Introduction to Mechanical Engineering.
- **Student supervision (Master's projects):**
  - Adapting the HHI-Assist dataset for SMPL-compatible 3D human modeling.
  - Implementing 3D car pose estimation from monocular images.
  - Applying the OpenPifPaf framework for 2D/3D lane detection and pose estimation.

## Technical Skills

- **Robot Learning & Simulation:** Reinforcement Learning · PPO · Motion Imitation · ProtoMotions · PHC · Isaac Gym · Newton · NVIDIA Warp · MuJoCo · MyoSuite · PyBullet · Gym · Choreonoid
- **Computer Vision:** 3D Human Pose Estimation · Motion Forecasting · Motion Generation · SMPL / SMPL-X
- **Machine Learning:** PyTorch · TensorFlow · Scikit-learn · Hugging Face · Diffusion Models · Video Generation · World Models · Transformers · LLM Fine-Tuning (full-parameter, LoRA) · Multi-GPU Training
- **Robotics & Hardware:** Humanoid Robots · Robotic Hand Design · Embedded Electronics · Arduino · EMG
- **Programming:** Python · C++ · C
- **DevOps & Tools:** Linux · Git · Docker · HPC Clusters (CSCS, EPFL) · MATLAB · SolidWorks

## Professional Service

- Reviewer: IEEE/CVF International Conference on Computer Vision (ICCV), 2025

## Languages

- Persian: Native · English: Fluent · French: Elementary (A2)
