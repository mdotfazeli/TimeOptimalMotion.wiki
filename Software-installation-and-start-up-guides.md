<div class="section" id="ubuntu">
<h1>Platform and basic tools<h1>
<h2>Ubuntu</h2>
<ol class="arabic simple">
<li>Download <a class="reference external" href="https://www.ubuntu.com/download/desktop">Ubuntu 16.04 Desktop</a>.</li>
<li>Create a Bootable Thumbdrive. You can use this <a class="reference external" href="http://www.pendrivelinux.com/universal-usb-installer-easy-as-1-2-3/">Universal USB installer</a></li>
<li>Shutdown your computer and put the thumbdrive in a USB slot.</li>
<li>Change the Boot Sequence so that your thumbdrive is booted first.</li>
<li>The Ubuntu installer should start up after the computer restarts. Follow the <a class="reference external" href="http://www.ubuntu.com/download/desktop/install-ubuntu-desktop">installation instructions</a> to your specific needs.</li>
</ol>
</div>
<div class="section" id="python">
<h2>Python</h2>
<p>You can install python from the Ubuntu package repositories. Run the following commands in a terminal:</p>
<pre class="code bash literal-block">sudo apt-get update
sudo apt-get install ipython python-dev python-numpy python-pip python-scipy python-sympy
</pre>
<p>To test your installation, start <code>IPython</code></p>
<pre class="code bash literal-block">ipython
</pre>
<p>And try to import the installed modules by copying and pasting the following code into <code>IPython</code>:</p>
<pre class="code python literal-block"><span class="kn">import</span> <span class="nn">numpy</span>
<span class="kn">import</span> <span class="nn">scipy</span>
<span class="kn">import</span> <span class="nn">sympy</span>
<span class="k">print</span><span class="p">(</span><span class="s1">'python-numpy version: {0}'</span><span class="o">.</span><span class="n">format</span><span class="p">(</span><span class="n">numpy</span><span class="o">.</span><span class="n">__version__</span><span class="p">))</span>
<span class="k">print</span><span class="p">(</span><span class="s1">'python-scipy version: {0}'</span><span class="o">.</span><span class="n">format</span><span class="p">(</span><span class="n">scipy</span><span class="o">.</span><span class="n">__version__</span><span class="p">))</span>
<span class="k">print</span><span class="p">(</span><span class="s1">'python-sympy version: {0}'</span><span class="o">.</span><span class="n">format</span><span class="p">(</span><span class="n">sympy</span><span class="o">.</span><span class="n">__version__</span><span class="p">))</span>
</pre>
<pre class="code literal-block">python-numpy version: 1.11.0
python-scipy version: 0.17.0
python-sympy version: 0.7.6.1
</pre>
<div class="admonition-hint admonition">
<p class="first admonition-title">Hint</p>
<p class="last">You can paste formated text into <code>IPython</code> using the magic
keyword <code>%paste</code></p>
</div>
</div>
<div class="section" id="git">
<h2>Git</h2>
<p>Git is sophisticated version control software.
First, you should create an account in <a class="reference external" href="www.github.com">GitHub</a>.</p>
<p>You can install git from the Ubuntu package repositories</p>
<pre class="code bash literal-block">sudo apt-get update
sudo apt-get install git
</pre>
<p>Next, tell git your GitHub details</p>
<pre class="code bash literal-block">git config --global user.name <span class="s2">"your-github-username"</span>
git config --global user.email <span class="s2">"your-email@address.com"</span>
</pre>
<p>Now, you can clone the repository and download the robot model that
will be necessary to run the sample codes presented in this course</p>
<pre class="code bash literal-block">git clone https://github.com/quangounet/intro-osr.git
<span class="nb">cd</span> intro-osr/
wget https://raw.githubusercontent.com/start-jsk/denso/indigo-devel/vs060/model/denso-vs060.mujin.dae
mv denso-vs060.mujin.dae robots/denso_vs060.dae
</pre>
</div>

<h1>Motion planning: OpenRAVE</h1>
<h2>About OpenRAVE</h2>
<p>OpenRAVE is one of the most powerful existing simulation and motion
planning environments. It is widely used in academia and industry.</p>
</div>
<div class="section" id="installation">
<h2>Installation</h2>
<p>At this point OpenRAVE has a considerable number of dependencies that have to be installed manually.</p>
<div class="section" id="dependencies">
<h3>Dependencies</h3>
<p>You need to install the following programs:</p>
<pre class="code bash literal-block">sudo apt-get install sudo apt-get install build-essential cmake doxygen g++ git ipython octave python-h5py python-numpy python-pip python-scipy python-sympy qt5-default minizip
</pre>
<p>Next, you will need to install the following libraries, which are available from the Ubuntu package repositories:</p>
<pre class="code bash literal-block">sudo apt-get install ann-tools cmake libann-dev libassimp-dev libavcodec-dev libavformat-dev libboost-python-dev libboost-all-dev libccd-dev libcollada-dom2.4-dp-dev libeigen3-dev libflann-dev liblapack-dev liblog4cxx-dev libminizip-dev liboctave-dev libode-dev libpcre3-dev libqhull-dev libsoqt-dev-common libsoqt4-dev libswscale-dev libtinyxml-dev libxml2-dev
</pre>
</div>
<div class="section" id="fcl-the-flexible-collision-library">
<h3>FCL - The Flexible Collision Library</h3>
<p>Build and install <code>fcl</code> version 0.5.0:</p>
<pre class="code bash literal-block">mkdir -p ~/git<span class="p">;</span> <span class="nb">cd</span> ~/git
git clone https://github.com/flexible-collision-library/fcl
<span class="nb">cd</span> fcl<span class="p">;</span> git checkout 0.5.0
mkdir build<span class="p">;</span> <span class="nb">cd</span> build
cmake ..
make -j <span class="sb">`</span>nproc<span class="sb">`</span>
sudo make install
</pre>
</div>
<div class="section" id="sympy-version">
<h3><code>sympy</code> Version</h3>
<p>Downgrade sympy so that <code>IKFast</code> works properly:</p>
<pre class="code bash literal-block">pip install --upgrade --user <span class="nv">sympy</span><span class="o">==</span>0.7.1
</pre>
</div>
<div class="section" id="build-and-install">
<h3>Build and install</h3>
<p>Now you can build and install OpenRAVE</p>
<pre class="code bash literal-block"><span class="nb">cd</span> ~/git
git clone https://github.com/rdiankov/openrave.git --branch master
<span class="nb">cd</span> openrave
mkdir build<span class="p">;</span> <span class="nb">cd</span> build
cmake -DODE_USE_MULTITHREAD<span class="o">=</span>ON -DOPENRAVE_PLUGIN_MOBYRAVE<span class="o">=</span>OFF -DOPT_QTOSG_VIEWER<span class="o">=</span>OFF ..
make -j <span class="sb">`</span>nproc<span class="sb">`</span>
sudo make install
</pre>
<div class="admonition-hint admonition">
<p class="first admonition-title">Hint</p>
<p>These instructions were tested with OpenRAVE's commit 30baaa6. <strong>If
this step fails to compile</strong>, remove the build directory and try to
build the specified commit:</p>
<pre class="code bash last literal-block"><span class="nb">cd</span> ~/git/openrave
rm -r build
git checkout 30baaa6
mkdir build<span class="p">;</span> <span class="nb">cd</span> build
cmake -DODE_USE_MULTITHREAD<span class="o">=</span>ON -DOPENRAVE_PLUGIN_MOBYRAVE<span class="o">=</span>OFF -DOPT_QTOSG_VIEWER<span class="o">=</span>OFF ..
make -j <span class="sb">`</span>nproc<span class="sb">`</span>
sudo make install
</pre>
</div>
</div>
<div class="section" id="testing-the-installation">
<h3>Testing the installation</h3>
<p>Let's try to run OpenRAVE with an existing environment:</p>
<pre class="code bash literal-block">openrave data/lab1.env.xml
</pre>
<div class="figure align-center">
<img alt="OpenRAVE QtCoin Viewer" src="http://osrobotics.org/figures/installation/openrave_qtcoin.png" style="height: 400px;">
<div class="legend">
<p align="center">Fig. 1: OpenRAVE QtCoin Viewer.</p></div>
</div>
</div>
</div>
<div class="section" id="start-up-guide">
<h2>Start-up guide</h2>
<p>Try some of the examples here <a class="reference external" href="http://openrave.org/docs/latest_stable/examples/">http://openrave.org/docs/latest_stable/examples/</a>.</p>
</div>