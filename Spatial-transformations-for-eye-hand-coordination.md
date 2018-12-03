Instead of the spatial location of an object that is provided by the retina, the human arm is attached to the shoulder, therefore muscle contraction must be specified to a fixed point, that means, the object location must be transformed from gaze-centered representation (reference frame) into a representation that is centered on the insertion points of the arm muscles (shoulder or arm). 

## Visual Representations of Reach Space

**Gaze-centered encoding of Reach targets:**

The spatial information reached by the visual cortex depends on gaze direction because of the projection of a visual object changes with the direction of the eyes. This gaze-centered representation of
reach targets is not only present in the early visual pathway (i.e., retina, lateral geniculate nucleus, striate
cortex) but also later on in the visual pathway (e.g., extrastriate and parietal cortex). Thus, the spatial
location of an object that we want to reach to or point at is initially encoded relative to the fovea.

The sensorimotor system also encodes auditory and proprioceptive targets in gaze-centered coordinates, although they are not fixed to eyes. 

In order to reach an object the brain requires knowledge about the object's direction relative to the fovea, that means, horizontal and vertical eccentricity and also how far is the object from eyes what is ego-centric distance. 

The eccentricity in this topographical map defines the direction of a potential reach target, the distance of
this target is specified both by monocular (accommodation, relative object size, shading, perspective, etc.)
and binocular (retinal disparity and convergence) information.

**(In the next section is a pretty good description of the computation of a target location in the brain):** How the brain computes required information to determine an object location in its various parts.

**Updating of Spatial Memory:**

In order to keep a stable representation of the environment is necessary to constantly update the representation as we move. The must is the drawback of gaze-centered representation.

It has recently been shown that remapping can be accomplished internally using only eye-movements signals from the oculomotor system. Also, it has been shown that remapping and vision together give better performance as only vision.

The areas, in and around the medial bank of the intraparietal sulcus of the
parietal cortex, are significant in representing and remapping reach targets in gaze-centered coordinates. The receptive field corresponding to the visual locations that active neurons have been shown to shift during an eye movement to correspond to the remapped location of the target. Remapping of target location across saccades has also been shown in the posterior parietal cortex and also in visual areas such as V3A, V3, and V2. 

In summary, the complete 3-D locations of reach goals are represented in gaze-centered coordinates and these representations are updated during various movements of the body

## Motor coding in reach movements

**Shoulder-Centered Encoding of Reach Plans:**

The brain needs to specify a movement vector in shoulder-centered reference frame as a difference between the target position and the current position.
It has been shown that individual neurons respond to a certain movement direction, which is known as the neuron's preferred direction. The activity of such neurons decreases as the angular distance between the movement vector and the preferred direction increases, this pattern is known as a cosine tuning of neural activity.

To specify a reach plan is necessary to know the amplitude of the desired movement. There is a contradiction about whether both of the direction and the amplitude are encoded together or separately. One unifying solution for the contradiction might be that, at the neural level, direction and amplitude are encoded together, but are read out by different mechanisms to generate muscle activations.

**Planned Movement Vectors and Kinematics:**

In addition to muscle activations to move the arm is needed also to specify the amplitude, that means,  determine correct force for each of set muscles. 
The brain represents motor plans in shoulder-centered coordinates in the premotor and motor cortices and then them those representations of the desired reach into muscle activations.

## The Visuomotor Transformation

**Comparison between Hand and Target Positions:**

To compute the reach movement vector the areas in the brain that carry out this computation must receive signals providing the spacial information of both the target location and hand. The representations of hand and target location must be in the same reference frame. Currently, it is not clear which areas of the brain perform the comparison between hand and target position, but in the article are described some possibilities.

**Transformation of reference frames:**
If the head rotates, the eyes shift their position in space. Not taking translations into account could
result in a mislocalization of target position during the reach.

Brain areas involved in this transformation would necessarily require extraretinal signals about the rotation
of the eyes and head in addition to representing the three-dimensional hand and/or target locations.

Probably the most important finding is the discovery of neurons (both real and simulated) which alter their response magnitude based on extraretinal eye and/or head position signals, without changing the gaze-centered location of their visual receptive fields. This modulation of response magnitude is known as a gain field.

The individual multimodal neurons inside this population act like basis functions in that they provide a
unique representational set and can be combined (by linear summation) in different ways to produce the
desired reference frame output.

The shortcoming of the concept of basis function neurons is that every possible combination of signals
must be represented, which could lead to a large number of units in the population, a dilemma called the curse of dimensionality.


the brain compromises between basis function neurons – implying the presence of gain
fields – and explicit representations (e.g., shoulder-centered encoding of the desired movement vector) in various reference frames. *(that is not sure)*

Gain fields are thought to be the implicit code that implements the visuomotor transformation between an explicit gaze-centered code and an explicit shoulder-centered reach plan.