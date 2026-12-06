# 1 dec
## ACT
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


## 3D modelling
what is 3d modelling?
- process of creating a 3d digital representation of an object, character, or scene in specialized software, usually to turn ideas into tangible products
- used across many industries and sectors like healthcare (prosthetics), entertainment (visual effects), architecture (interior design), manufacturing (product design) etc.

3d printing (also known as additive manufacturing)
- process of creating physical objects from digital 3d models by building them layer by layer
  - 3d printing relies heavily on 3d modelling
- general process involves
  - designing (creation of 3d model using modelling software)
  - exporting (saving the model in a suitable file format)
  - slicing (division of the model into thin layers and generation of instructions for the printer)
  - printing (construction of the object layer by layer using the selected material)
  - post-processing (removal of supports, cleaning, or sanding the printed object where necessary)

types of 3d printing (examples)
- FDM (fused deposition modelling)
  - most common one we see
  - melts plastic filament and deposits it layer by layer
  - commonly used for prototypes, household objects and functional parts
- SLA (stereolithography)
  - uses light to harden liquid resin into solid layers
  - produces highly detailed and smooth objects
  - commonly used for jewellery, miniatures and dental models
- SLS (selective laser sintering)
  - uses a laser to fuse powdered material together
  - can produce strong and complex components
  - often used in industrial manufacturing and engineering

benefits of 3d printing
 | action | explanation |
| --- | --- |
| customisation | products can be tailored to individual needs and preferences |
| reduced material wastage | quick creation of physical prototypes to test designs |
| design flexibility | only the material needed to construct the object is generally used |
| cost-effective for small batches | allows the creation of complex structures that may be difficult to manufacture traditionally |
| accessibility | avoids the need for expensive moulds and specialised production equipment |
| easy modification | individuals, schools and small businesses can produce their own designs |
| innovation | digital models can be edited without having to recreate an entire physical design |

limitations of 3d printing
| limitation  | explanation |
| --- | --- |
| slow production | printing layer by layer makes production extremely slow, taking from hours up to several days |
| size restrictions | build volume of product is limited to the printer’s build area |
| design complexity and surface imperfections | some designs require support structures which have to be removed after printing, causing rough surfaces on the product |
| limited mass production efficiency | other traditional manufacturing methods are faster and cheaper when manufacturing in larger quantities |
| environmental concerns | plastic waste from failed prototypes contribute to pollution |
| safety concerns | fumes, chemical exposure, and heat exposure can pose as safety hazards |

comparisons
| aspect | 3d printing | traditional manufacturing |
| --- | --- | --- |
| production method | builds objects layer by layer | cuts, moulds or shapes materials |
| customisation | highly flexible | requires additional tooling |
| production speed | slower for individual objects | usually faster for mass production |
| initial set-up | relatively low for simple designs | can require expensive machinery and moulds |
| complexity | can create intricate geometries | some complex shapes are difficult or costly to produce |
| mass production | less efficient for many applications | more efficient for large quantities |


pictures
![3D modelling](../assets/images/IMG-1067.jpeg)
![3D printing](../assets/images/IMG-1126.jpeg)

## consistent environment in Python
- a consistent environment is created by building a virtual environment

what is a virtual environment?
- an isolated Python workspace where you can install & manage dependencies for a specific project without affecting the global Python environment
- creates a “bubble” to ensure that any changes made do not interfere with other projects

why is a virtual environment needed?
1. dependency isolation
- dependencies: pre-written code that YOUR project relies on in order to function
  - eg. a MATH library is imported for code that requires a sine wave
  - makes life easier for the programmer
  - can be libraries, frameworks or modules
- each Python project has its own set of dependencies
- virtual environment ensures these dependencies remain isolated & do not conflict
  - eg. 2 different versions of dependency, but installing a new version globally might override the previous version

2. avoiding package conflicts
- → refer to dependency isolation

3. reproducibility
- virtual environments make it easier to reproduce your project setup on diff systems
  - other developers or servers can recreate the exact environment, ensuring consistency
  - eg. [pip freeze] can generate a [requirements.txt] file that lists all installed dependencies with their versions
    - can be recreated by running [pip install -r requirements.txt]

4. keeping the global environment clean
- installing packages globally (without virtual environment) can clutter the global Python environment & lead to unintended side effects
  - eg. upgrading a globally installed package might break an unrelated project

5. easier collaboration
- when sharing your project with others, a virtual environment can set up their environments quickly & accurately

6. best practice for development

# 3 dec
## improvements to AI data pipeline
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

# 4 dec
## YOLO (You Only Look Once)
- YOLO (You Only Look Once) is a computer programme that carries out the task of object detection in images 
  - “a single neural network that predicts boxes & what’s inside them straight from the whole image in one go”
  - imagine that you are looking at a messy room: in one glance, you can tell that there is a table, a toy, a book etc. etc.

### how it works
1. resize the picture
- resizes the image to 448x448 pixels
- makes every photo the same size so it fits the same frame

2. draws a grid
- lays a net of squares over the picture (overlays it with a grid)

3. each square searches for an object
- if the centre of an object falls in a square, the square is responsible for finding the object
  - pretend the square is like a helper, and all the squares are a team

4. each square draws guesses
- bounding boxes are drawn, which are rectangles around each object the box has found
  - confidence
    - how sure it is that there is something there
    - how sure it is that the box fits the object well
  - what the thing probably is

5. clean up the extras
- when 2 squares both draw a box around the same thing, a step called non-max suppression keeps the best box & erases the copies

6. pick the best one
- boxes with high enough confidence to stay

### neural network
- YOLO’s brain is a neural network
  - 24 convolutional layers followed by 2 fully connected layers
    - convolutional layers: “magnifying glass” that slides over the picture hunting for patterns, like edges or fur
    - fully connected layers: “decision maker” part that looks at the clues & makes the final guess
- early layers spot simple things like edges, lines & colours
- middle layers put these things together
  - eg. “round shape + 2 triangles on top” = maybe cat ears
- last layers decide “it is a cat”

### convolutional layers
- imagine you have small magnifying glass with a special pattern on it
  - slide it across a picture, one stop at a time
  - whenever it finds an up-and-down line, it marks that spot on a new sheet of paper
  - it is called a filter (or kernel) & sliding it over the picture is called convolution
  - convolutional layer is a group of these magnifying glasses, hunting for different patterns
it is useful because...
- it finds a pattern anywhere
- it’s efficient
- builds up understanding in steps

how YOLO got smart
1. pretraining
- first practiced on ImageNet, a huge collection of labelled pictures with 1000 categories, for about a week

2. detection training
- practiced on pictures where humans had already drawn the correct boxes
correct answers are called the ground truth, which it is graded against

3. mistake-based learning
- every time YOLO guessed wrong, a score called the loss function said how wrong it was, & the network adjusted itself to do better

## waypoints
- a waypoint is a specific location/pose that the robot moves to, passes through, or stops at as a part of a programmed route/action
  - characterised by its coordinates, consisting of positional data (x,y,z) and orientation (pitch, roll, yaw)
    - pitch: tilting up and down like going up and down a slope
    - roll: clockwise/anticlockwise turning
    - yaw: moving left and right like a snake without turning
- serves as an intermediate step to guide the arm from a starting position to the final destination
- they can represent
  - physical locations a robot must visit
  - positions where a robot has to perform a specific task
  - intermediate points that guide a robot around obstacles
changes in direction or movement along a route

### workflow of waypoints
1. set up the workspace
- the environment using cameras etc so the robot knows where the obstacles are
- preferably use a consistent environment

2. define waypoints 
- enter coordinates either by manually keying them in or clicking on a digital map
- move the robot to that position selected and save that point as a waypoint

3. sequence the path
- link the waypoints into a route either by stopping at every point or by blending all smoothly into one continuous motion
- attach tasks to each waypoint, such as pausing, picking up/putting down an object

4. plan trajectory
- calculate a safe route or joint trajectory between waypoints, generating a path
- some sensors can detect unexpected obstacles in unfamiliar environments and reroute/pause as needed

5. execute and refine
- start the sequence and watch the progress and waypoint completion status
  - waypoint completion status indicates whether the specific checkpoint along the planned route has been reached, finished, skipped, or is still pending
- shift coordinates, add intermediate points or tweak relevant data if the motion is not what is expected






