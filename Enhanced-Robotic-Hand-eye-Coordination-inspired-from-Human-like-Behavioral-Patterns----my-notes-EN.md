structive neural networks to implement robotic information
process systems [37]. During the training phase of such
networks, the network structure is increasing. Robotic reaching ability is implemented by two approaches: (1) forward and inverse kinematics based on mathematics and (2) learning approach that uses mainly some artificial neural network.

Current research is mostly focused on how to map visual stimuli to hand space. There are many approaches (researches) that try do this task, but usually, are missing several human reaching features such as human automatic response actions. Consider the situation when the robot is performing a reaching movement, and some unexpected obstacle is placed in the way of the movement. In this case, if there is no implementation for detecting an unexpected object the robot can get into trouble. 

**Related works:** Robotic and Human Hand-eye Coordination.

Human reaching process of an object instead of robot contains also "eye-to-hand" pattern to guide hand action. A human usually fixates on a reaching target, but humans also own another behavioral pattern and using the pattern are able to focus on their hands. Therefore, if there is an obstacle that does not allow to reach the target, the human will stop reaching movement and turn attention to what the hand is confronted.

Sann and Streri findings support that humans own a type of intermodal perception; this perception performs bi-directional transfer between human's sight and touch. So, eye-hand coordination is handled in a bi-directional reference frame ( "eye-hand" and "hand-eye"). Human hand-eye coordination is established within the first two years after birth [10 - a reference to the article that could be useful]. 

The human retina is not uniform, and only 10 degrees of the visual field has the greatest acuity and color sensitivity.

Scientists from developmental robotics suggest using constructive neural networks to implement robotic information process systems [37]. During the training phase of such networks, the network structure is increasing.
Therefore, constructive neural networks are more suitable for developmental robotics than other static topology networks, such as Back-Propagation or Radius-Based-Function networks. 
Recent research indicates that the LWPR network [39] is the most popular and powerful learning method for robots
to learn to control their mechanisms [38]. The LWPR performs both input projection and incremental regression of
local linear models simultaneously [38], [40]. Especially, the LWPR network is suitable for robotic incremental 
learning with redundant or sparse data in high dimensional spaces [41].

**Methods:**

Some picture shows the human-like reaching architecture of the robotic system. The architecture contains two channels built by two LWPR networks: One channel transfers eye-to-hand stimuli; the other transfers reversely. The entire architecture consists of six sub-systems as follows: (1) image capture
system; (2) retina-like visual system; (3) head motor system; (4) forward network; (5) reverse network; and (6) robotic arm.

![Model architecture](https://github.com/martinkellner/Diploma-thesis/blob/master/notes/images/Screenshot%20from%202018-12-02%2014-05-13.png)




