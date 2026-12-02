# ACT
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

