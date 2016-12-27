<div class="admonition-exercise admonition">
<h2>Problem Description</h2>
<p>Consider the environment which is shown in Fig. 1. Note that there are 40 green boxes, on 20 layers, at random
positions and orientations within a container on the table as well as one 6 DOF manipulator placed on a rectangular base.</p>
<div class="figure align-center">
<img alt="Pick and place" src="http://osrobotics.org/figures/assignments/pick_and_place.png" style="height: 400px;">
<div class="legend">
<p align="center">Fig. 1: Environment of the assignment.</p></div>
</div>
<p>You are required to move the green boxes from the container towards
the blue destination bays. The sequence of motions is as follows:</p>
<ol class="arabic simple">
<li>Move the robot to a correct grasping position, i.e. gripper
perpendicular to the surface of the box, finger pads parallel to
the edges of the box (you may grasp along either the short or the
long edges of the box);</li>
<li>Grab the box, using the OpenRAVE function <code>Grab</code>, see
Section <a class="reference external" href="inverse_kinematics.html#velocity-space-ik">Inverse kinematics</a>. You are not required to close the
gripper;</li>
<li>Move the box towards one of the blue destination bays and
release the grasp. Note that the green boxes must be piled up on
top of the blue bays, with a vertical separation of 1mm between
two layers. There is no restriction on the number of boxes each
bay can support;</li>
<li>Start again from step 1.</li>
</ol>
<p>The robot motions must satisfy the following constraints:</p>
<ol class="arabic simple">
<li>All motions must be collision-free;</li>
<li>The velocity and acceleration limits of the robot must be
respected;</li>
<li>At every moment in time, the angle between the large surface of
the green boxes and the horizontal must be within 2 degrees
(this is to simulate the transfer of fragile components).</li>
</ol>
<p>The challenge is to move as many boxes as possible, in 15 min,
<em>computation time and robot motion time all included</em>.</p>
<p class="last">If you manage to move all 40 boxes in 15 min (this number is
subject to adjustment), consider sending your code, together with a
written explanation, to <a class="reference external" href="mailto:cuong.pham@normalesup.org">cuong.pham@normalesup.org</a>. We shall test
your code on our computer, and if it satisfies the requirements,
we'll come back to you for a job interview.</p>
</div>