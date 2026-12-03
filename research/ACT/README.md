# ACT
- action chunking with transformers
  - works with ALOHA: low-cost open-source hardware system for bimanual teleoperation)
  - key design: predicting sequence of actions
  - cheaper tele-operation interface (under 20k)
  - can easily operate with 10 minutes of demonstration data
  - end-to-end imitation learning algorithm designed to solve compounding error and non-Markovian confounders (future states depend not just on current state, but also past history) in high-precision visual control

## structure
- Follower System: Consists of two robot arms fitted with custom 3D-printed "see-through" fingers lined with gripping tape for maximum visual clarity and non-slip contact.
- Leader System: Uses two smaller robot arms retrofitted with a 3D-printed "handle and scissor" mechanism: ease user backdriving and allow continuous gripper control. 
  - A rubber band load-balancing mechanism counteracts gravity to prevent operator fatigue.
- Visual & Sensing Setup: Four commodity webcams stream 480×640 RGB video (top, front, and two wrist-mounted cameras) connected to a Linux workstation via USB.

How it works
- it relies on direct joint-space mapping rather than task-space (end-effector) mapping (basically copy-paste VS telling the robot where it ends up-> no care for middle process)
- The user manually manipulates the leader WidowX arms, and joint targets are read and transmitted to the follower ViperX arms at 50Hz.
- Internal PID controllers inside the Dynamixel actuators track position targets at >1kHz in non-bilateral position control mode.
- Joint-space control guarantees high-bandwidth execution, avoids inverse kinematics (IK) failures near robot singularities, and dampens small user vibrations.

## process
1. Data Collection & Preprocessing Procedure
- Human demonstrations recorded at 50Hz using setup
- Actions are defined as target joint positions read directly from the leader arms (rather than follower positions), capturing force information implicitly via joint offsets under PID control.
- Observations combine follower joint positions (\(14\)-DoF total) and RGB images from all 4 cameras.
2. Action Chunking Procedure
- Instead of predicting a single action \(a_t\) per timestep, the policy predicts a sequence of target joint positions over a temporal chunk of size \(k\) (e.g., \(k=100\)), modeling \(\pi_\theta(a_{t:t+k} | s_t)\).
- This reduces the effective task horizon by a factor of \(k\), preventing compounding errors over time and mitigating non-Markovian confounders like intermediate pauses during teleoperation.
3. Temporal Ensembling Procedure
- To prevent jerky movements caused by discrete switches every \(k\) steps, ACT queries the policy at every single timestep.
- This yields overlapping action sequence predictions for identical timesteps.
- Predictions are combined via an exponential weighted average: \[w_i = \exp(-m \cdot i)\] where \(w_0\) represents the weight for the oldest prediction. This aggregates actions predicted for the same timestep to ensure smooth, continuous trajectory execution without introducing temporal lag bias.
4. CVAE Architecture & Model Training Procedure
- Generative CVAE Formulation: ACT is built as a Conditional Variational Autoencoder (CVAE) to model non-deterministic, multi-modal human demonstrations (produces diff outputs, multiple actions)
- CVAE Encoder (Training Only):
  - Receives current joint positions and the target ground-truth action sequence \(a_{t:t+k}\) prepended with a learned [CLS] token.
  - Processes the sequence through a BERT-like Transformer encoder to output the parameters (mean and variance) of a latent style variable \(z\) (a 32-dimensional Gaussian vector).
- CVAE Decoder (Policy):
  - Processes 4 RGB camera images using ResNet-18 feature extractors, flattens them, and appends 2D sinusoidal position embeddings.
  - Concatenates image feature sequences (\(1200 \times 512\)), joint position embeddings, and projected style variable \(z\) to form a Transformer encoder input.
  - A Transformer decoder uses cross-attention over encoder outputs with fixed position embedding queries to produce a \(k \times 14\) action tensor.
- Loss Objective: The network is trained end-to-end using an L1 reconstruction loss on target joint actions alongside a KL-divergence regularization term weighted by hyperparameter \(\beta\).
5. Real-Time Inference Procedure
- At test time, the CVAE encoder is discarded.
- The latent style variable \(z\) is deterministically set to zero (the mean of the prior distribution).
- The CVAE decoder processes incoming live camera frames and joint positions, generating action sequence predictions in ~0.01 seconds per query on an NVIDIA RTX 2080 Ti GPU.

## limitations
- Needs lots of good demonstrations. Typically around 50 or more per task, and they need to be clean. If the human demonstrator is jerky or inconsistent, the robot learns that too.
- One task, one policy. A standard ACT policy learns one specific job. It doesn't understand language ("now pick up the red block") and doesn't carry skills over to new tasks without retraining.
- Poor generalization. It can be thrown off by new objects, different lighting, or a camera that's moved a bit. It's mostly good at situations that look like its training data.
- Open-loop chunks. While it's executing a chunk, it isn't re-checking the world. Temporal ensembling (blending overlapping predictions) helps with smoothness, but it adds lag and can blur very precise motions. Chunk size is also a hyperparameter you have to tune per task.
- Struggles with contact-rich or force-sensitive tasks. It mainly uses vision and joint positions, with no built-in sense of force or touch, so tasks like insertion or tight-tolerance assembly are harder.
- No memory or long-horizon reasoning. It makes decisions from the current observation, not a long history, so multi-stage tasks with hidden state are tough without extra structure (like a high-level planner on top). 
- Averages out multiple valid ways to do something. It uses a CVAE to handle different demonstration styles, but at test time the latent variable is typically set to zero, so you get one "typical" behavior rather than a choice.
- Embodiment-specific. Data is tied to a particular robot, its joint space, and its camera setup. Demos from one arm don't easily transfer to another.

## data pipeline
![data pipeline process](../assets/images/data-pipeline.jpg)
1. data collection
- teleoperation
  - leader arm: controlled by humans
  - follower arm: robot arm that copies action by human
- synchronized data
  - RGBD images: what the robot sees
  - joint positions & gripper state: how the robot is moving (eg. angle of joint)
  - for VLA: language annotations (words describing what is happening)

2. data organization
- HDFS: format storing large amounts of structured data, like images
- RLDS: format for organizing robot-learning experiences into steps

3. data processing
- normalize: adjust to consistent scale
- resize: adjust image to consistent size
- *CHUNK*: allows robot to predict whole sequences

4. model training
- current: ACT policy (CVAE + transformer)
  - learns patterns
  - predicts action chunks
  - CVAE: predicts different ways to perform an action
- future: VLA training
  - follows language based instructions

5. deployment
- put trained AI model into robot
- robot processes information
- robot uses learnt information to carry out task

6. feedback & refinement

### improvements
| step | improvements | explanation | benefits |
| --- | --- | --- | --- |
| data collection | collect more diverse demonstrations | objects of different shapes & sizes vary positions & orientations vary environmental positions | less need to recollect data when environments change better recognition of different objects in different environments |
| data processing | adaptive action chunking | instead of using the same chunk size for every situation, the robot could use different chunk sizes depending on the task | more responsive greater precision during movements that require specificity |
| data processing | optimise action chunk size | experiment with different action chunk sizes & compare their performances too few actions may be inefficient too many actions may confuse the robot | balance between planning and efficiency |
| refinement | use failure-based data collection  | introduce a feedback loop when a robot fails repeatedly at a particular task deploy trained model identify unsuccessful tasks collect additional demonstrations of difficult situations add to training dataset retrain & evaluate ACT model | less time wasted collecting data more targeted training better performance |

