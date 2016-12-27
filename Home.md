<div class="admonition-exercise admonition">
<p class="first admonition-title">Exercise</p>
<p>First, load the environment (make sure that you have <a class="reference external" href="openrave_install.html">installed
OpenRAVE</a>, cloned the repository <code>intro-osr</code> and cd to that
folder, see the <a class="reference external" href="platform.html#git">Git installation guide</a>).</p>
<pre class="code python literal-block"><span class="kn">import</span> <span class="nn">numpy</span> <span class="kn">as</span> <span class="nn">np</span>
<span class="kn">import</span> <span class="nn">openravepy</span> <span class="kn">as</span> <span class="nn">orpy</span>
<span class="n">env</span> <span class="o">=</span> <span class="n">orpy</span><span class="o">.</span><span class="n">Environment</span><span class="p">()</span>
<span class="n">env</span><span class="o">.</span><span class="n">SetViewer</span><span class="p">(</span><span class="s1">'qtcoin'</span><span class="p">)</span>
<span class="n">env</span><span class="o">.</span><span class="n">Load</span><span class="p">(</span><span class="s1">'envs/pick_and_place.xml'</span><span class="p">)</span>

<span class="k">def</span> <span class="nf">create_box</span><span class="p">(</span><span class="n">T</span><span class="p">,</span> <span class="n">color</span> <span class="o">=</span> <span class="p">[</span><span class="mi">0</span><span class="p">,</span> <span class="mf">0.6</span><span class="p">,</span> <span class="mi">0</span><span class="p">]):</span>
    <span class="n">box</span> <span class="o">=</span> <span class="n">orpy</span><span class="o">.</span><span class="n">RaveCreateKinBody</span><span class="p">(</span><span class="n">env</span><span class="p">,</span> <span class="s1">''</span><span class="p">)</span>
    <span class="n">box</span><span class="o">.</span><span class="n">SetName</span><span class="p">(</span><span class="s1">'box'</span><span class="p">)</span>
    <span class="n">box</span><span class="o">.</span><span class="n">InitFromBoxes</span><span class="p">(</span><span class="n">np</span><span class="o">.</span><span class="n">array</span><span class="p">([[</span><span class="mi">0</span><span class="p">,</span><span class="mi">0</span><span class="p">,</span><span class="mi">0</span><span class="p">,</span><span class="mf">0.035</span><span class="p">,</span><span class="mf">0.03</span><span class="p">,</span><span class="mf">0.005</span><span class="p">]]),</span> <span class="bp">True</span><span class="p">)</span>
    <span class="n">g</span> <span class="o">=</span> <span class="n">box</span><span class="o">.</span><span class="n">GetLinks</span><span class="p">()[</span><span class="mi">0</span><span class="p">]</span><span class="o">.</span><span class="n">GetGeometries</span><span class="p">()[</span><span class="mi">0</span><span class="p">]</span>
    <span class="n">g</span><span class="o">.</span><span class="n">SetAmbientColor</span><span class="p">(</span><span class="n">color</span><span class="p">)</span>
    <span class="n">g</span><span class="o">.</span><span class="n">SetDiffuseColor</span><span class="p">(</span><span class="n">color</span><span class="p">)</span>
    <span class="n">box</span><span class="o">.</span><span class="n">SetTransform</span><span class="p">(</span><span class="n">T</span><span class="p">)</span>
    <span class="n">env</span><span class="o">.</span><span class="n">Add</span><span class="p">(</span><span class="n">box</span><span class="p">,</span><span class="bp">True</span><span class="p">)</span>
    <span class="k">return</span> <span class="n">box</span>

<span class="n">T</span> <span class="o">=</span> <span class="n">np</span><span class="o">.</span><span class="n">eye</span><span class="p">(</span><span class="mi">4</span><span class="p">)</span>
<span class="n">container_center</span> <span class="o">=</span> <span class="n">np</span><span class="o">.</span><span class="n">array</span><span class="p">([</span><span class="mf">0.4</span><span class="p">,</span> <span class="mf">0.2</span><span class="p">,</span> <span class="mf">0.195</span><span class="p">])</span>

<span class="c1"># Destination</span>
<span class="n">T</span><span class="p">[:</span><span class="mi">3</span><span class="p">,</span> <span class="mi">3</span><span class="p">]</span> <span class="o">=</span> <span class="n">container_center</span> <span class="o">+</span> <span class="n">np</span><span class="o">.</span><span class="n">array</span><span class="p">([</span><span class="mi">0</span><span class="p">,</span> <span class="o">-</span><span class="mf">0.5</span><span class="p">,</span> <span class="mi">0</span><span class="p">])</span>
<span class="n">destination0</span> <span class="o">=</span> <span class="n">create_box</span><span class="p">(</span><span class="n">T</span><span class="p">,</span> <span class="n">color</span> <span class="o">=</span> <span class="p">[</span><span class="mi">0</span><span class="p">,</span> <span class="mi">0</span><span class="p">,</span> <span class="mf">0.6</span><span class="p">])</span>
<span class="n">T</span><span class="p">[:</span><span class="mi">3</span><span class="p">,</span> <span class="mi">3</span><span class="p">]</span> <span class="o">=</span> <span class="n">container_center</span> <span class="o">+</span> <span class="n">np</span><span class="o">.</span><span class="n">array</span><span class="p">([</span><span class="mi">0</span><span class="p">,</span> <span class="o">-</span><span class="mf">0.6</span><span class="p">,</span> <span class="mi">0</span><span class="p">])</span>
<span class="n">destination1</span> <span class="o">=</span> <span class="n">create_box</span><span class="p">(</span><span class="n">T</span><span class="p">,</span> <span class="n">color</span> <span class="o">=</span> <span class="p">[</span><span class="mi">0</span><span class="p">,</span> <span class="mi">0</span><span class="p">,</span> <span class="mf">0.6</span><span class="p">])</span>

<span class="c1"># Generate random box positions</span>
<span class="n">boxes</span> <span class="o">=</span> <span class="p">[]</span>
<span class="n">nbox_per_layer</span> <span class="o">=</span> <span class="mi">2</span>
<span class="n">n_layer</span> <span class="o">=</span> <span class="mi">20</span>
<span class="n">h</span> <span class="o">=</span> <span class="n">container_center</span><span class="p">[</span><span class="mi">2</span><span class="p">]</span>

<span class="k">for</span> <span class="n">i</span> <span class="ow">in</span> <span class="nb">range</span><span class="p">(</span><span class="n">n_layer</span><span class="p">):</span>
    <span class="n">nbox_current_layer</span> <span class="o">=</span> <span class="mi">0</span>
    <span class="k">while</span> <span class="n">nbox_current_layer</span> <span class="o">&lt;</span> <span class="n">nbox_per_layer</span><span class="p">:</span>
        <span class="n">theta</span> <span class="o">=</span> <span class="n">np</span><span class="o">.</span><span class="n">random</span><span class="o">.</span><span class="n">rand</span><span class="p">()</span><span class="o">*</span><span class="n">np</span><span class="o">.</span><span class="n">pi</span>
        <span class="n">T</span><span class="p">[</span><span class="mi">0</span><span class="p">,</span> <span class="mi">0</span><span class="p">]</span> <span class="o">=</span> <span class="n">np</span><span class="o">.</span><span class="n">cos</span><span class="p">(</span><span class="n">theta</span><span class="p">)</span>
        <span class="n">T</span><span class="p">[</span><span class="mi">0</span><span class="p">,</span> <span class="mi">1</span><span class="p">]</span> <span class="o">=</span> <span class="o">-</span><span class="n">np</span><span class="o">.</span><span class="n">sin</span><span class="p">(</span><span class="n">theta</span><span class="p">)</span>
        <span class="n">T</span><span class="p">[</span><span class="mi">1</span><span class="p">,</span> <span class="mi">0</span><span class="p">]</span> <span class="o">=</span> <span class="n">np</span><span class="o">.</span><span class="n">sin</span><span class="p">(</span><span class="n">theta</span><span class="p">)</span>
        <span class="n">T</span><span class="p">[</span><span class="mi">1</span><span class="p">,</span> <span class="mi">1</span><span class="p">]</span> <span class="o">=</span> <span class="n">np</span><span class="o">.</span><span class="n">cos</span><span class="p">(</span><span class="n">theta</span><span class="p">)</span>
        <span class="n">T</span><span class="p">[</span><span class="mi">0</span><span class="p">,</span> <span class="mi">3</span><span class="p">]</span> <span class="o">=</span> <span class="n">container_center</span><span class="p">[</span><span class="mi">0</span><span class="p">]</span> <span class="o">+</span> <span class="p">(</span><span class="n">np</span><span class="o">.</span><span class="n">random</span><span class="o">.</span><span class="n">rand</span><span class="p">()</span><span class="o">-</span><span class="mf">0.5</span><span class="p">)</span><span class="o">*</span><span class="mf">0.2</span>
        <span class="n">T</span><span class="p">[</span><span class="mi">1</span><span class="p">,</span> <span class="mi">3</span><span class="p">]</span> <span class="o">=</span> <span class="n">container_center</span><span class="p">[</span><span class="mi">1</span><span class="p">]</span> <span class="o">+</span> <span class="p">(</span><span class="n">np</span><span class="o">.</span><span class="n">random</span><span class="o">.</span><span class="n">rand</span><span class="p">()</span><span class="o">-</span><span class="mf">0.5</span><span class="p">)</span><span class="o">*</span><span class="mf">0.1</span>
        <span class="n">T</span><span class="p">[</span><span class="mi">2</span><span class="p">,</span> <span class="mi">3</span><span class="p">]</span> <span class="o">=</span> <span class="n">h</span>
        <span class="n">box</span> <span class="o">=</span> <span class="n">create_box</span><span class="p">(</span><span class="n">T</span><span class="p">)</span>
        <span class="k">if</span> <span class="n">env</span><span class="o">.</span><span class="n">CheckCollision</span><span class="p">(</span><span class="n">box</span><span class="p">):</span>
            <span class="n">env</span><span class="o">.</span><span class="n">Remove</span><span class="p">(</span><span class="n">box</span><span class="p">)</span>
        <span class="k">else</span><span class="p">:</span>
            <span class="n">boxes</span><span class="o">.</span><span class="n">append</span><span class="p">(</span><span class="n">box</span><span class="p">)</span>
            <span class="n">nbox_current_layer</span> <span class="o">+=</span> <span class="mi">1</span>
    <span class="n">h</span> <span class="o">+=</span> <span class="mf">0.011</span>
</pre>
<p>Note that we have generated 40 green boxes, on 20 layers, at random
positions and orientations within the container, as shown in
Fig. 1.</p>
<div class="figure align-center">
<img alt="Pick and place" src="http://osrobotics.org/figures/assignments/pick_and_place.png" style="height: 400px;">
<div class="legend">
Fig. 1: Environment of the assignment.</div>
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