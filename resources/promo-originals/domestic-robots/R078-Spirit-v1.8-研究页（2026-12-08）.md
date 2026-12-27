---
id: R078
title: Spirit v1.8 研究页（2026-12-08）
org: 千寻智能 Spirit AI
category: 国内整机
type: 研究页
date: 2026-12
source: https://www.spirit-ai.com/en/research/spirit-v1-8
fetched: 2026-12-27
fetch_status: ok
---

# Spirit v1.8 研究页（2026-12-08）

> 来源：<https://www.spirit-ai.com/en/research/spirit-v1-8>　|　公司/机构：千寻智能 Spirit AI　|　类型：研究页　|　日期：2026-12
> 用途：开源具身基座模型迭代；可讲「中国开源模型的追赶速度」。

---
Spirit AI · December 8, 2026

## Spirit v1.8: Improve the Curve Before Scaling the Data

### Abstract

The continued development of robot foundation models depends on both the amount of pretraining data and the gains achieved with each increase in data scale. Expanding a dataset along an inefficient scaling curve can incur substantial costs while yielding limited improvements. Spirit v1.8 therefore aims to improve the scaling curve itself. By constructing high-quality UMI and cross-domain robot datasets and combining them in an effective training mixture, Spirit v1.8 makes better use of additional data to improve general-purpose robotic capabilities. As the amount of pretraining data increases, Spirit v1.8’s action prediction error decreases faster than Spirit v1.5’s, with an approximately 25% increase in the magnitude of the scaling exponent. For a tenfold increase in data size for Spirit v1.8, Spirit v1.5 requires an eighteenfold increase to achieve the same relative reduction in error. Even a modest improvement in the scaling slope can substantially improve data efficiency, enabling us to train more capable foundation models at the same data cost.

To assess whether improvements in the scaling curve translate into better real-world manipulation, we conducted zero-shot tests on Moz1, our in-house robot. Spirit v1.8 achieved a zero-shot success rate of 40.4%, a 153% relative improvement over other open-source models, demonstrating strong generalization in real-world manipulation. In a separate series of tests on a Franka robotic arm, Spirit v1.8 achieved a success rate of 66.2%, substantially outperforming the open-source baselines and demonstrating strong cross-embodiment capabilities. We further evaluated few-shot generalization across six categories of common household tasks requiring long-horizon loco-manipulation. After fine-tuning with only 100 demonstrations per task, one Spirit v1.8 model was able to complete these tasks in real homes, handling complex object interactions, precise manipulation, and execution across multiple steps.

As our datasets grow, we aim to make the capabilities learned from them more reusable so that each increase in data scale yields greater gains. The development of Spirit v1.8 benefited greatly from the open-source community. To contribute back, we will release the Spirit v1.8 model weights and supporting tools as open source. We invite users to try Spirit v1.8, share their experiences, and provide feedback.

### 1. Spirit v1.8: Making Every Hour of Data Count

In Spirit v1.5, we highlighted the importance of diverse data for robot learning. Spirit v1.8 builds on this work by expanding our data sources to include UMI and a range of robot embodiments. This allows us to collect real-world interaction data more efficiently and grow our datasets more rapidly. As large-scale data collection becomes feasible, we turn to a more fundamental question: How much can the model improve with each additional hour of data?

Dataset size is increasingly used as an indicator of robot foundation model capabilities. We consider the marginal gain from each additional hour of data to be the key measure of learning efficiency. The value of robot data lies both in how well the model learns the demonstrated actions and in how effectively it reuses the resulting skills on new tasks, objects, and environments. If additional data largely repeats what the model has already learned, or if the resulting skills apply only to specific tasks or robot embodiments, expanding the dataset can incur substantial costs while yielding limited gains.

Scaling robot learning therefore requires both larger datasets and greater reuse of the skills learned from them. The scaling curve characterizes how model performance changes with data scale, providing a way to assess how effectively additional data translates into improved performance. Before committing to a larger training run, we aim to improve this curve and make every hour of data count.

Today, we introduce Spirit v1.8, our latest robot foundation model. With the scaling curve as an explicit optimization target, we compare how the action prediction errors of Spirit v1.5 and Spirit v1.8 change as the amount of pretraining data increases. The figure above summarizes three main findings.

- Greater error reduction for the same proportional increase in data. The magnitude of the scaling exponent increases from 0.0278 for Spirit v1.5 to 0.0347 for Spirit v1.8, an increase of approximately 25%. Under the fitted power laws, a tenfold increase in data for Spirit v1.8 yields the same relative error reduction as an approximately eighteenfold increase for Spirit v1.5.

- Lower prediction error with less data. At comparable model sizes, Spirit v1.8 pretrained on 500 hours of data achieves lower action prediction error than Spirit v1.5 pretrained on 5,000 hours. This suggests that improving the scaling curve can substantially reduce the amount of pretraining data needed to reach a given level of performance.

- Continued improvement as data scale increases. Spirit v1.8’s action prediction error continues to decline as the amount of pretraining data increases to 100,000 hours, with no clear sign of saturation within the range tested. This gives us greater confidence in scaling further.

To quantify the potential benefits of improving the scaling curve, we extrapolate Spirit v1.5’s fitted scaling law. If the fitted relationship holds at larger data scales, Spirit v1.5 would require approximately 2.2 million hours of pretraining data to match the action prediction error achieved by Spirit v1.8 with 5,000 hours. This estimate illustrates how differences in scaling curves can translate into substantial differences in the amount of data needed to reach a given error level.

### 2. What a Better Scaling Curve Enables

A better scaling curve should help robots apply their learned capabilities to a wider range of real-world tasks. To evaluate the capabilities of Spirit v1.8, we conduct experiments in three areas:

- We take Moz1 outside standard laboratory environments to evaluate whether the model can quickly learn complex long-horizon loco-manipulation tasks in real homes.

- We conduct systematic real-world tests on Moz1 to assess the zero-shot and few-shot capabilities of Spirit v1.8 and compare its performance with existing open-source models.

- We transfer Spirit v1.8 to Franka, a single-arm robot with a very different embodiment from Moz1, to evaluate its cross-embodiment capabilities and provide experimental evidence for learning across different robot embodiments.

#### 2.1 Complex Manipulation in Real Home Environments

Many robotic models are still evaluated under standardized laboratory conditions. A typical setup consists of a white tabletop, a small number of objects, and relatively stable lighting. Human–robot interaction is limited, and the robot can generally complete the task using its two arms. These conditions facilitate experimental control and reproducibility. In real homes, object arrangements, lighting, and human–robot interactions vary more widely, creating additional challenges. When cleaning up a spilled cup of coffee, for example, the robot may encounter a different arrangement of objects on each trial. The spill may also affect nearby objects, changing what needs to be cleaned and in what order. Changes in lighting throughout the day and occlusions can further affect how the robot perceives its surroundings. Many tasks also require manipulation while moving, so the robot must coordinate its arms, waist, and legs to approach objects, maintain a suitable posture, and execute the required actions.

We evaluate Spirit v1.8 in these environments to assess the capabilities required for real-world manipulation. The robot must identify target objects against cluttered backgrounds, adapt to different object geometries and changing spatial constraints, manage dependencies between successive task steps, and recover from execution errors. Requiring extensive demonstrations for every new task or operating condition would limit the practical use of robots. The value of embodied foundation models lies in their ability to transfer and combine previously learned skills to perform unseen, complex tasks with less task-specific data.

To evaluate how readily Spirit v1.8 adapts to a new environment and performs complex manipulation tasks from limited demonstrations, we deploy it on Moz1 in a real home. We collect 100 demonstrations per task and jointly fine-tune a single Spirit v1.8 model across all tasks. The resulting model generalizes across a range of long-horizon loco-manipulation tasks in real homes. During task execution, we focus on the following capabilities:

- Generalization in long-horizon manipulation. Long-horizon tasks require robots to combine multiple manipulation skills and adapt their actions as the task and environment evolve. These tasks pose three main challenges. Sequential manipulation of multiple objects. To prepare a salad, for example, the robot must use a knife to cut cucumbers and red peppers, then transfer the cut ingredients to a bowl. Each step requires the robot to coordinate interactions with different objects. Adaptation to state changes between steps. The outcome of each step determines the starting conditions for the next. For instance, cut ingredients may be scattered in different locations, requiring the robot to adjust its grasp targets and motions based on its current observations. Adaptation to environmental changes during execution. Lighting, occlusion, and the positions of nearby objects may change over the course of a task. The robot must continually update its understanding of the scene and adjust its actions accordingly.

The following two videos, Making a Salad and Cleaning the Table , demonstrate Spirit v1.8’s ability to generalize across long-horizon manipulation tasks in real-world environments.

- Precision manipulation. Precision manipulation is a basic capability for robots in real-world environments and often determines whether a task can be completed successfully. Tasks requiring millimeter-level precision demand both accurate positioning and fine motion adjustments based on visual feedback. We demonstrate the precision manipulation capabilities of Spirit v1.8 through two tasks: charging a laptop and picking up a coffee cup with bimanual coordination .

- Manipulation under complex spatial constraints. Object occlusion and complex spatial layouts are common in real-world environments. Grasping specific objects under such conditions requires a good understanding of the spatial reasoning and action planning. To demonstrate this capability, we show how the robot finds a target drink in a crowded refrigerator. When asked to get a bottle of Coke , the robot moves other objects out of the way and retrieves the bottle from the cramped space.

- Loco-manipulation. Loco-manipulation requires the robot to coordinate locomotion and manipulation. It presents two main challenges: The robot needs real-time localization with millimeter-level accuracy during locomotion. The model needs to perform precise whole-body control in combination with accurate localization to complete manipulation tasks while moving. As shown in the following video, Spirit v1.8 combines accurate localization with precise whole-body control to perform tasks such as grasping and flattening towels and removing cat hair while moving.

Section 4 presents the full videos of Spirit v1.8 performing these tasks.

#### 2.2 Stronger Zero-shot Generalization

The previous section illustrates how Spirit v1.8 performs complex manipulation tasks in real homes with limited task-specific data. To characterize the model’s capabilities and limitations more systematically, we constructed a benchmark spanning six common household environments: kitchens and dining areas, living rooms, bedrooms, balconies, home offices, and bathrooms. As shown in the figure below, the benchmark includes nearly 300 combinations of atomic skills and objects.

Zero-shot evaluation. We evaluated π0.5, Xiaomi-Robotics-1, and Spirit v1.8 on Moz1. Because the models differ in their native robot embodiments and pretraining data, we adapted each model to Moz1 using the same amount of teleoperation data and the best training configuration identified for that model. We then deployed the resulting checkpoints on Moz1 and evaluated them on 66 unseen task scenarios comprising 194 task instructions. Each test case was repeated five times, yielding 970 trials per model. Spirit v1.8 achieved a success rate of 40.4% , compared with 16.0% for Xiaomi-Robotics-1 and 12.0% for π0.5, corresponding to relative improvements of 153% and 237% , respectively. These results show that Spirit v1.8 follows instructions and executes manipulation tasks more reliably across unseen combinations of tasks, objects, and scenes.

Few-shot evaluation. We also assessed how effectively the models adapt to new tasks from a small number of demonstrations. Each model was fine-tuned using the same 20 demonstrations per task category and its best training configuration. On the few-shot evaluation set, which covered 31 task scenarios and 94 test cases, Spirit v1.8 achieved a success rate of 62.2% , compared with 39.2% for Xiaomi-Robotics-1 and 27.5% for π0.5. Spirit v1.8 achieved the highest success rate, demonstrating its ability to adapt to new tasks with limited supervision.

Together, these results show that Spirit v1.8 can apply skills learned from large-scale, high-quality data to unseen task settings and adapt to new tasks with few demonstrations. This ability to reuse learned skills across a wider range of tasks is the practical objective of improving the scaling curve.

#### 2.3 Beyond a Single Robot Embodiment

The preceding experiments show that Spirit v1.8 can learn complex tasks on Moz1 and reuse the resulting skills in unseen tasks and scenes. Because Moz1 data constitute a substantial portion of its pretraining data, we ask whether these capabilities transfer to a different robot embodiment.

Open-source Franka data account for less than 1% of Spirit v1.8’s pretraining data. To assess cross-embodiment transfer, we evaluated Spirit v1.8 on Franka across 17 in-distribution tasks and seven out-of-distribution tasks. Across all 24 tasks, Spirit v1.8 achieved a success rate of 66.2% , outperforming all baselines and exceeding the next-best model by 15.2 percentage points . It also achieved a 52.9% success rate on out-of-distribution tasks, demonstrating generalization on a different robot embodiment.

These results suggest that Spirit v1.8 learns aspects of physical interaction that transfer across robot embodiments, reducing the need to relearn individual skills for each platform. This ability to reuse learned skills increases the value of the original training data by extending their benefits to other robot platforms.

### 3. Improving the Curve

The preceding experiments show that improving the scaling curve can yield better model performance at a given data scale. From a data and training perspective, three factors shape how effectively a model learns from additional data:

- Whether each demonstration provides reliable learning signals;

- Whether newly collected data extends the coverage of existing manipulation experience;

- How heterogeneous data from different sources can be effectively integrated to complement one another during training.

In Spirit v1.8, we address these factors by improving data quality , expanding data diversity , and optimizing the training data mixture .

#### 3.1 Data Quality: Reliable Supervision Across Data Sources

As data collection expands across devices and environments, quality control must ensure that individual demonstrations accurately capture the actions performed and that demonstrations from different platforms provide consistent supervision. We address these requirements through high-precision data collection, cross-embodiment alignment, and automated quality control.

- High-precision data collection and replay with uDAS. Developed by Spirit AI, uDAS (ultra Data Acquisition System) is a portable, handheld data collection system. Because the uDAS device differs from Moz1, accurate trajectory replay on Moz1 is essential for using uDAS demonstrations as reliable supervision for fine-grained manipulation. Through continued improvements in hardware, mechatronics, and algorithms, uDAS achieves a mean localization error of 1 mm across a range of environments, motions, and tasks. The trajectory replay error on Moz1 remains below 2 mm . This level of precision supports the collection of high-quality robot data at scale.

- Cross-embodiment data alignment. Two robots executing the same end-effector motion can record different action values because their coordinate axes and orientation references differ. We align data across platforms along four dimensions: coordinate frames, arm configurations, proprioceptive states, and visual observations. For example, aligning action coordinate axes and orientation references allows equivalent end-effector motions to be represented consistently across platforms. This helps the model learn shared manipulation skills and reuse them on new embodiments, reducing the need to collect new demonstrations for each task. The results in Section 2.3 demonstrate that Spirit v1.8 can transfer to a different robot embodiment and achieve high task success rates.

- Automated data quality control. We developed an automated pipeline to check data integrity, assess the validity of demonstrated actions, and verify consistency between instructions and actions. The pipeline detects dropped sensor frames, position drift, and actions that exceed valid limits. It also uses kinematic information to identify trajectory interruptions and tracking anomalies. Vision-language models analyze the recorded demonstrations to identify task-irrelevant actions, unproductive repetition, and actions that do not match the instructions. These checks target specific recording and semantic issues while preserving the diversity of open-ended data collection. In a subsequent manual review, 95% of the data retained by the automated pipeline met our quality standards.

Together, these measures improve the reliability of individual demonstrations and the consistency of supervision across heterogeneous sources, allowing each additional hour of data collection to yield more usable training data.

#### 3.2 Data Diversity: Expanding Manipulation Coverage with Data Scale

Repeatedly collecting demonstrations in familiar settings can rapidly increase dataset size while adding little to the range of manipulation experiences represented. Exposure to a wider variety of object interactions, spatial layouts, tasks, environments, and collection devices helps the model learn transferable principles of physical manipulation. As we scale the training data for Spirit v1.8, we therefore assess which previously unseen or underrepresented manipulation experiences the new data capture. We improve data diversity by expanding our data sources, characterizing their distributions, and establishing a feedback loop between evaluation and data collection.

- Expanding data sources. Spirit v1.8 combines embodiment-free manipulation data collected with uDAS, teleoperation data from Moz1, and data from other robotic platforms. Different collection methods and robot embodiments capture complementary manipulation experiences, broadening coverage across scenes, objects, tasks, and actions.

- Characterizing multidimensional data distributions. We use multimodal features extracted from text, video, and action trajectories to characterize the distribution of manipulation experiences across actions, objects, environmental backgrounds, spatial layouts, and collection devices. By examining these dimensions individually and in combination, we identify redundant samples and underrepresented combinations. The figure below illustrates this analysis with a fine-grained breakdown of the data distribution by scene.

- Building a model evaluation–driven data collection flywheel. We use model and data lineage to link evaluation results to the corresponding training data distributions and identify potential coverage gaps associated with model weaknesses. We then compare the current and target distributions to prioritize combinations for further collection and dynamically generate multimodal collection instructions. Newly collected data undergo open-loop quality checks to verify that they meet the intended quality and coverage requirements. We then train and reevaluate the model to determine whether the targeted capabilities have improved and use the results to update the next collection plan. We have implemented this process as an automated agentic system that continuously operates the data collection flywheel to refine data distributions and improve diversity.

#### 3.3 Training Data Mixture: Maximizing the Benefits of Complementary Data

As the training dataset grows, sampling ratios determine how often the model trains on examples from each source. Spirit v1.8 combines joint training on heterogeneous data with mixture optimization guided by model feedback . We first define the role of each data type, use data coverage to establish initial sampling ratios, and refine those ratios through small-scale training experiments.

- Joint training on heterogeneous data. We train on three complementary types of data. Multimodal understanding and embodied reasoning data strengthen the model’s ability to perceive and reason about scenes, objects, and tasks. Large-scale embodiment-free manipulation data collected with uDAS provide diverse action trajectories for learning to generate actions. Teleoperation data from Moz1 and other robotic platforms provide demonstrations of physical task execution, helping the model align action representations across embodiments and learn skills that transfer between them.

- Initializing sampling ratios from fine-grained data distributions. We use label distributions and action trajectory similarity to characterize coverage, overlap, and complementarity across data sources. A unified labeling scheme allows us to quantify each source’s coverage across tasks, scenes, objects, and skills, and to identify gaps in manipulation experience. Comparing action trajectories reveals demonstrations with different labels that follow similar action patterns, as well as variations within the same skill that provide complementary examples. We use both signals to set the initial sampling ratios, giving greater weight to underrepresented data that fill coverage gaps.

- Automated mixture optimization using training feedback. Starting from these initial ratios, we train lightweight proxy models on candidate mixtures and use their validation losses to estimate how sampling ratios affect model performance. This approach allows us to search a larger space of candidate mixtures at lower computational cost. We also compare gradient directions across data sources to assess where their parameter updates agree or conflict, using this information to further refine the sampling ratios. The resulting weights reflect both the manipulation experience each source adds and its contribution to target capabilities. As the data pool grows, this strategy gives complementary experiences more opportunities to contribute to learning.

Together, broader coverage of manipulation experience, more reliable supervision, and more effective sampling serve a common goal: to achieve lower prediction error at a given data scale and greater learning gains as the dataset grows.

### 4. Full Video Demonstrations in Real Homes

In each video, the overall instruction for the long-horizon loco-manipulation task appears in the upper-right corner. The instruction for each planned subtask is displayed at the bottom of the screen.

Making coffee. Disposable paper cups are often tightly nested, making it difficult to extract a single cup. Spirit v1.8 adapts to cup holders at different heights and coordinates both hands precisely to separate one cup from the stack. It then positions the cup beneath the coffee machine’s spout, presses the buttons to start brewing, and retries unsuccessful actions as needed. Once the coffee is ready, the robot carefully removes the filled cup. The full sequence combines bimanual cup separation, appliance operation, and careful handling of a liquid-filled cup.

Charging a laptop. The robot first identifies the correct charging cable among several on the table. As the flexible cable bends and shifts, the positions and orientations of its connectors change. The robot must visually locate both the power outlet and the laptop’s small charging port, then precisely align and insert each connector. These requirements make the task more demanding than basic pick-and-place. Spirit v1.8 completes the full sequence, from identifying the cable to connecting the laptop to power.

Retrieving a bottle of Coke from the refrigerator. A refrigerator stocked with food and drinks leaves little room for the robot to reach in and grasp the target bottle. With Spirit v1.8, Moz1 opens the refrigerator door, moves items obstructing access to the Coke, and retrieves the bottle. It then holds the bottle in one hand while closing the door with the other, before handing the bottle to the user. This sequence requires the robot to assess the available space, plan motions around obstacles, and coordinate both arms while moving.

Cleaning the dining table. The robot coordinates both arms to discard trash, arrange cups, and wipe spilled coffee from the tabletop. While repositioning a cup, it also uses the cloth to wipe the underside of the cup in response to the spill. This small, human-like adjustment surprised everyone observing the demonstration.

Making a salad. The robot handles a variety of ingredients and kitchen tools, adapting its movements to the physical properties of each ingredient. It follows the preparation steps in order, cutting cucumbers, preparing the remaining vegetables, and then combining and mixing the ingredients. Throughout this extended sequence, the robot manipulates multiple objects and applies previously learned skills across successive steps.

Cleaning the sofa. Moz1 uses a lint roller to remove cat hair and smooths out a blanket on the sofa. As the blanket changes shape during handling, the robot coordinates both hands to spread it out and keep it flat. The task requires Moz1 to integrate bimanual fabric handling, tool use, and movement around the sofa.

### Conclusion

From Spirit v1.5 to Spirit v1.8, our work has been guided by the conviction that learning from real-world demonstrations at scale is an important step toward general robotic intelligence. As our datasets grow, we increasingly focus on what robots learn from each demonstration and how far those lessons can generalize through the composition of learned skills. When robots can apply those skills to new objects, environments, and operations, and recombine them to complete unseen tasks, the value of each demonstration extends beyond the setting in which it was collected. This is the motivation behind our effort to improve the scaling curve in Spirit v1.8.

Spirit v1.8 provides a starting point for further work. Spirit V1.8 is a model family that includes Large (>15B), Flash (<10B), and Lite (<5B) variants. To support that work, we are releasing the Spirit v1.8 Lite model weights and supporting resources as open source and making the Spirit model development platform available to developers. We invite those who share this vision to join us in advancing embodied intelligence.

The treasures of creation are inexhaustible and ours to share.

### Open-Source Model

GitHub: https://github.com/Spirit-AI-Tech/spirit-v1.8

Moz1 base model: https://huggingface.co/Spirit-AI-robotics/Spirit-v1.8-Moz1

Franka fine-tuned model: https://huggingface.co/Spirit-AI-robotics/Spirit-v1.8-Franka
