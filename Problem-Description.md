<article>

<!-- This content is under a Creative Commons Attribution 4.0 license. -->
<!-- See https://creativecommons.org/licenses/by/4.0/ -->

<header>
    <h1>Platform and basic tools</h1>
</header>

<div class="section" id="ubuntu">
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



                    <footer>
                        <a href="../index.html">Open-Source Robotics
                        Cavern</a> ©
                        2016 <a href="http://www.normalesup.org/~pham/">Quang-Cuong
                        Pham</a>
                    </footer>
                </article>