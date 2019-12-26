<li class="toclevel-1 tocsection-1"><a href="#tl.3Bdr"><span class="tocnumber">1</span> <span class="toctext">tl;dr</span></a></li>
<li class="toclevel-1 tocsection-2"><a href="#More_detailed_intro"><span class="tocnumber">2</span> <span class="toctext">More detailed intro</span></a></li>
<li class="toclevel-1 tocsection-3"><a href="#tmux"><span class="tocnumber">3</span> <span class="toctext">tmux</span></a>
<ul>
<li class="toclevel-2 tocsection-4"><a href="#Tmux_when_compared_to_screen"><span class="tocnumber">3.1</span> <span class="toctext">Tmux when compared to screen</span></a></li>
<li class="toclevel-2 tocsection-5"><a href="#Terminology"><span class="tocnumber">3.2</span> <span class="toctext">Terminology</span></a></li>
<li class="toclevel-2 tocsection-6"><a href="#Interaction_I_use_most"><span class="tocnumber">3.3</span> <span class="toctext">Interaction I use most</span></a></li>
<li class="toclevel-2 tocsection-7"><a href="#on_tmux.27s_copy_mode"><span class="tocnumber">3.4</span> <span class="toctext">on tmux's copy mode</span></a></li>
<li class="toclevel-2 tocsection-8"><a href="#More_on_panes_and_windows"><span class="tocnumber">3.5</span> <span class="toctext">More on panes and windows</span></a></li>
<li class="toclevel-2 tocsection-9"><a href="#Example_config_.28.7E.2F.tmux.conf.29"><span class="tocnumber">3.6</span> <span class="toctext">Example config (~/.tmux.conf)</span></a>
<ul>
<li class="toclevel-3 tocsection-10"><a href="#Color_based_on_host"><span class="tocnumber">3.6.1</span> <span class="toctext">Color based on host</span></a></li>
<li class="toclevel-3 tocsection-11"><a href="#On_status_lines_and_titles"><span class="tocnumber">3.6.2</span> <span class="toctext">On status lines and titles</span></a>
<ul>
<li class="toclevel-4 tocsection-12"><a href="#For_tmux"><span class="tocnumber">3.6.2.1</span> <span class="toctext">For tmux</span></a>
<ul>
<li class="toclevel-5 tocsection-13"><a href="#If_your_tmux_windows_won.27t_stop_renaming"><span class="tocnumber">3.6.2.1.1</span> <span class="toctext">If your tmux windows won't stop renaming</span></a></li>
</ul>
</li>
<li class="toclevel-4 tocsection-14"><a href="#For_screen"><span class="tocnumber">3.6.2.2</span> <span class="toctext">For screen</span></a></li>
</ul>
</li>
</ul>
</li>
<li class="toclevel-2 tocsection-15"><a href="#Semi-sorted"><span class="tocnumber">3.7</span> <span class="toctext">Semi-sorted</span></a>
<ul>
<li class="toclevel-3 tocsection-16"><a href="#Starting_up_multiple_panes.2Fwindows"><span class="tocnumber">3.7.1</span> <span class="toctext">Starting up multiple panes/windows</span></a></li>
<li class="toclevel-3 tocsection-17"><a href="#Environment"><span class="tocnumber">3.7.2</span> <span class="toctext">Environment</span></a></li>
</ul>
</li>
</ul>
</li>
<li class="toclevel-1 tocsection-18"><a href="#Screen"><span class="tocnumber">4</span> <span class="toctext">Screen</span></a>
<ul>
<li class="toclevel-2 tocsection-19"><a href="#Usage_basics"><span class="tocnumber">4.1</span> <span class="toctext">Usage basics</span></a>
<ul>
<li class="toclevel-3 tocsection-20"><a href="#Windows"><span class="tocnumber">4.1.1</span> <span class="toctext">Windows</span></a></li>
<li class="toclevel-3 tocsection-21"><a href="#Instantiations_of_screen"><span class="tocnumber">4.1.2</span> <span class="toctext">Instantiations of screen</span></a></li>
</ul>
</li>
<li class="toclevel-2 tocsection-22"><a href="#Some_more_key_commands"><span class="tocnumber">4.2</span> <span class="toctext">Some more key commands</span></a></li>
<li class="toclevel-2 tocsection-23"><a href="#Scrollback"><span class="tocnumber">4.3</span> <span class="toctext">Scrollback</span></a></li>
<li class="toclevel-2 tocsection-24"><a href="#Configuration"><span class="tocnumber">4.4</span> <span class="toctext">Configuration</span></a>
<ul>
<li class="toclevel-3 tocsection-25"><a href="#Line_drawing_and.2For_Unicode"><span class="tocnumber">4.4.1</span> <span class="toctext">Line drawing and/or Unicode</span></a></li>
<li class="toclevel-3 tocsection-26"><a href="#A_bunch_of_configuration_possibles"><span class="tocnumber">4.4.2</span> <span class="toctext">A bunch of configuration possibles</span></a>
<ul>
<li class="toclevel-4 tocsection-27"><a href="#Caption_and_hardstatus"><span class="tocnumber">4.4.2.1</span> <span class="toctext">Caption and hardstatus</span></a></li>
<li class="toclevel-4 tocsection-28"><a href="#Titles_for_screen.27s_own_windows"><span class="tocnumber">4.4.2.2</span> <span class="toctext">Titles for screen's own windows</span></a></li>
</ul>
</li>
</ul>
</li>
<li class="toclevel-2 tocsection-29"><a href="#Warnings"><span class="tocnumber">4.5</span> <span class="toctext">Warnings</span></a>
<ul>
<li class="toclevel-3 tocsection-30"><a href="#.22Attaching_from_inside_of_screen.3F.22"><span class="tocnumber">4.5.1</span> <span class="toctext">"Attaching from inside of screen?"</span></a></li>
</ul>
</li>
<li class="toclevel-2 tocsection-31"><a href="#Semi-sorted_2"><span class="tocnumber">4.6</span> <span class="toctext">Semi-sorted</span></a>
<ul>
<li class="toclevel-3 tocsection-32"><a href="#Flow_control"><span class="tocnumber">4.6.1</span> <span class="toctext">Flow control</span></a></li>
<li class="toclevel-3 tocsection-33"><a href="#screen_and_X_tunneling"><span class="tocnumber">4.6.2</span> <span class="toctext">screen and X tunneling</span></a></li>
<li class="toclevel-3 tocsection-34"><a href="#.22Cannot_open_your_terminal_.E2.80.98.2Fdev.2Fpts.2Fx.E2.80.99_.E2.80.93_please_check..22"><span class="tocnumber">4.6.3</span> <span class="toctext">"Cannot open your terminal ‘/dev/pts/x’ – please check."</span></a></li>
</ul>
</li>
<li class="toclevel-2 tocsection-35"><a href="#See_also"><span class="tocnumber">4.7</span> <span class="toctext">See also</span></a></li>
</ul>
</li>
<li class="toclevel-1 tocsection-36"><a href="#On_byobu"><span class="tocnumber">5</span> <span class="toctext">On byobu</span></a></li>
<li class="toclevel-1 tocsection-37"><a href="#To_check"><span class="tocnumber">6</span> <span class="toctext">To check</span></a></li>
</ul>
</div>

<h1><span class="mw-headline" id="tl.3Bdr">tl;dr</span></h1>
<p>Learn by doing:
</p>
<ul>
<li> Log into a remote host (ssh, putty)
</li>
</ul>
<ul>
<li> Run <div title="" style="display:inline; background-color: #eee; border-top:1px solid #ccc; border-bottom:1px solid #ccc"><tt>tmux</tt></div>, or <div title="" style="display:inline; background-color: #eee; border-top:1px solid #ccc; border-bottom:1px solid #ccc"><tt>screen</tt></div>
</li>
</ul>
<ul>
<li> You are now again at a terminal.
</li>
</ul>
<dl>
<dd><dl>
<dd> Do stuff with it. 
</dd>
</dl>
</dd>
</dl>
<ul>
<li> Close the terminal window with the X in the toolbar (to simulate something like a broken network connection)
</li>
</ul>
<ul>
<li> Connect to the remote host again and run <div title="" style="display:inline; background-color: #eee; border-top:1px solid #ccc; border-bottom:1px solid #ccc"><tt>tmux att</tt></div> or <div title="" style="display:inline; background-color: #eee; border-top:1px solid #ccc; border-bottom:1px solid #ccc"><tt>screen -rd</tt></div> (whichever you were using) 
</li>
</ul>
<dl>
<dd><dl>
<dd> Notice you are now looking at the same interactive terminal you had before the disconnect
</dd>
</dl>
</dd>
</dl>
<p><br />
</p><p>Of these two programs,
</p>
<dl>
<dd> <b>screen</b> is the better known and more likely to be installed. It's a fairly stagnated project now, though.
</dd>
<dd> <b>tmux</b> is more actively developed, so has a few more features.
</dd>
</dl>
<h1><span class="mw-headline" id="More_detailed_intro">More detailed intro</span></h1>
<p>Screen and tmux distinguish themselves from a regular shell in a few significant ways.
</p><p><br />
</p>
<div class="thumb tright"><div class="thumbinner" style="width:302px;"><a href="/index.php/File:Screentmux-diagram.png" class="image"><img alt="" src="/images/4/49/Screentmux-diagram.png" width="300" height="373" class="thumbimage" /></a>  <div class="thumbcaption"><div class="magnify"><a href="/index.php/File:Screentmux-diagram.png" class="internal" title="Enlarge"><img src="/skins/common/images/magnify-clip.png" width="15" height="11" alt="" /></a></div>One of the most complex cases in too much detail.<br />Point is that the process's IO is tied to the background process, so anything related to SSH or the connection breaking has no effect on the process</div></div></div>
<p><br />
</p><p><b>Terminal multiplexing</b> means they can host/view many process at a time.
</p><p>It means one hosted session can contain <i>many</i> interactive shells side by side,
analogous to a tabbed web browser.
</p><p>Switching between them mainly just connects the keyboard/output to specific ones.
</p><p><br />
</p><p><b>They run processes separately from the shell you logged in with</b>
</p><p>You can think of screen/tmux as a background service that hosts interactive processes.
Starting screen/tmux creates that host process, plus an interactive viewer into it. 
</p><p>Each window you start within that service defaults to start its own shell. 
The viewer just between these windows
</p><p><br />
The service connects the input/output streams to that client when you need it.
When said viewer stops, it doesn't affect the processes -- they were only ever inputting/outputting to the service.
</p><p><br />
This is useful for anyone who who runs long-term jobs, wants to leave work around, has an iffy internet/WiFi connection, wants to leave (text-mode) editors open to continue with tomorrow, or whatnot.
</p><p><br />
<span class="comment" style="color: #557744"><i>For contrast, the usual case is</i>:</span>
</p><p><span class="comment" style="color: #557744">A program is a child of a shell, that shell is the child of either the graphical terminal, or sshd or such. 
When the last stops, all proceses under it gets cleaned up.</span>
</p><p><span class="comment" style="color: #557744">You can get <i>some</i> relief from nohup. Instead of said cleanup, the process is moved to be a child of init instead.
Manually tying those to an interactive terminal again is probably possible, but a pain at best, so you don't really want this for interactive stuff.</span>
</p><p><br />
<span class="comment" style="color: #557744">Additionally, because the other issue is that your process's stdin, stdout, and stderr (keyboard input, terminal output)
are typically tied to the shell you started it in. When one of those streams gets disconnected, the program tends to not deal with that and crashes.</span>
</p><p><span class="comment" style="color: #557744">Again, nohup gives some relief, disconnecting input and streaming output to a file, But again, nothing interactive.</span>
</p>
<h1><span class="mw-headline" id="tmux">tmux</span></h1>
<table align="center" style="background: #f5f9e0; border: 1px solid #aaa; padding: .2em; margin-bottom: 3px; font-size: 95%; width: auto; page-break-before:avoid; border-radius: 0.25em .65em">
<tr>
<td style="padding-right: 4px; padding-left: 4px;"> <b>This article/section is a <a href="/index.php/Help:Editing#Templates" title="Help:Editing">stub</a></b> &#x2014; probably a pile of half-sorted notes, is <b>not well-checked</b> so may have incorrect bits. <span class="comment" style="color: #557744">(Feel free to ignore, fix, or tell me)</span>
</td></tr></table>
<p>For newcomers, you are probably most interested in:
</p>
<ul>
<li> starting a new session <div title="" style="display:inline; background-color: #eee; border-top:1px solid #ccc; border-bottom:1px solid #ccc"><tt>tmux</tt></div>  (or <tt>tmux new</tt>)
</li>
<li> creating new windows: <i>Prefix</i>-<span style="border:1px outset #999; background:#eaeaea; padding:0em .25em .1em .25em; border-radius: .35em; box-shadow: 1px 2px 2px #ddd; box-shadow: .1em .2em .1em #ddd; margin-right:.15em" title="press this keyboard key">c</span>
</li>
<li> disconnecting from a session: <i>Prefix</i>-<span style="border:1px outset #999; background:#eaeaea; padding:0em .25em .1em .25em; border-radius: .35em; box-shadow: 1px 2px 2px #ddd; box-shadow: .1em .2em .1em #ddd; margin-right:.15em" title="press this keyboard key">d</span>
</li>
<li> reconnecting    to a session: <div title="" style="display:inline; background-color: #eee; border-top:1px solid #ccc; border-bottom:1px solid #ccc"><tt>tmux att</tt></div>
</li>
</ul>
<p>Closing/removing a window is often done by exiting the shell. <span class="comment" style="color: #557744">(If something is hung in it, you <i>can</i> kill the window explicitly)</span>
</p><p><br />
<i><b>Prefix</b></i> is <span style="border:1px outset #999; background:#efe0ef; padding:0em .25em .1em .25em; border-radius: .35em; box-shadow: 1px 2px 2px #ddd; box-shadow: .1em .2em .1em #ddd; margin-right:.15em" title="hold this keyboard down while searching for the final not-holding one">Ctrl</span><span style="border:1px outset #999; background:#eaeaea; padding:0em .25em .1em .25em; border-radius: .35em; box-shadow: 1px 2px 2px #ddd; box-shadow: .1em .2em .1em #ddd; margin-right:.15em" title="press this keyboard key">b</span> by default, but <b>you may want to change it</b> to <span style="border:1px outset #999; background:#efe0ef; padding:0em .25em .1em .25em; border-radius: .35em; box-shadow: 1px 2px 2px #ddd; box-shadow: .1em .2em .1em #ddd; margin-right:.15em" title="hold this keyboard down while searching for the final not-holding one">Ctrl</span><span style="border:1px outset #999; background:#eaeaea; padding:0em .25em .1em .25em; border-radius: .35em; box-shadow: 1px 2px 2px #ddd; box-shadow: .1em .2em .1em #ddd; margin-right:.15em" title="press this keyboard key">a</span> to avoid confusion when you're on a host that only has screen.
Because that will happen. <span class="comment" style="color: #557744">(For the same reason, I like to rebind keys so that overlapping features have the same keys. See the example config below.)</span>
</p><p><br />
</p>
<h2><span class="mw-headline" id="Tmux_when_compared_to_screen">Tmux when compared to screen</span></h2>
<p>From those who know <a href="#Screen">screen</a>, the difference is mainly:
</p>
<ul>
<li> has different key shortcuts 
</li>
</ul>
<dl>
<dd> My switch from screen to tmux went surprisingly smoothly once I rebound keys to imitate screen&#160;:) (see below)
</dd>
</dl>
<ul>
<li> is a more active project than screen, so more likely to have/get features you want
</li>
</ul>
<ul>
<li> is less bother when you use X forwarding 
</li>
</ul>
<dl>
<dd> in that new windows will fetch DISPLAY according to the outside environment (of the most recent attach <em style="color:#aaa">(<a href="/index.php/Verify" title="Verify">verify</a>)</em>)
</dd>
</dl>
<ul>
<li> models split windows a bit better. 
</li>
</ul>
<dl>
<dd> more flexible layout-wise, and the split+layout is remembered
</dd>
</dl>
<ul>
<li> can be made to automatically rename windows according to what they are running
</li>
</ul>
<ul>
<li> is a bit more modular
</li>
</ul>
<ul>
<li> is a bit more scriptable
</li>
</ul>
<p><br />
</p>
<h2><span class="mw-headline" id="Terminology">Terminology</span></h2>
<p>You, as a <b>client</b>, connect to a session (more than one client can connect to a session).
</p><p>Multiple <b>sessions</b> can be useful, say, to split work and home use.
</p><p>Within a client/session you look at one <b>window</b> at a time (named, fixed numbering, often switched to by index).
</p><p>Windows <i>can</i> be split into <b>panes</b> if you think that useful (numbered by current position, can be cycled through).
</p><p>Maybe you'll prefer putting distinct tasks into distinct windows (e.g. IRC, different coding projects), and put related bits of the one task in panes (e.g. editing code, running it, viewing the log).
</p><p><br />
</p>
<h2><span class="mw-headline" id="Interaction_I_use_most">Interaction I use most</span></h2>
<p>There are plenty of cheat sheets out therem.<br />
The way I use it most of the time:
</p><p><br />
The <b>Prefix</b> is <b>Ctrl-b</b> by default, but most people <span class="comment" style="color: #557744">(apparently including the tmux devs)</span> seem to remap it to <b>Ctrl-a</b>. <span class="comment" style="color: #557744">(For the remapping mentioned here, see the config file example somewhere below)</span>
</p><p><br />
</p><p><b>starting, attaching, detaching</b>
</p>
<ul>
<li> <div title="" style="display:inline; background-color: #eee; border-top:1px solid #ccc; border-bottom:1px solid #ccc"><tt>tmux</tt></div>, or <div title="" style="display:inline; background-color: #eee; border-top:1px solid #ccc; border-bottom:1px solid #ccc"><tt>tmux new</tt></div>  starts a new session
</li>
<li> <div title="" style="display:inline; background-color: #eee; border-top:1px solid #ccc; border-bottom:1px solid #ccc"><tt>tmux attach</tt></div> attach - if you have just one, you don't have to worry about the details
</li>
</ul>
<dl>
<dd> By default it will leave other connected clients attached <span class="comment" style="color: #557744">(and use the smallest window size of the set, padding the rest)</span>. If you want it to detach other clients after attaching, the easiest way is probably <div title="" style="display:inline; background-color: #eee; border-top:1px solid #ccc; border-bottom:1px solid #ccc"><tt>tmux att -d</tt></div>
</dd>
</dl>
<ul>
<li> <div title="" style="display:inline; background-color: #eee; border-top:1px solid #ccc; border-bottom:1px solid #ccc"><tt>tmux ls</tt></div> - list sessions
</li>
<li> Prefix-<span style="border:1px outset #999; background:#eaeaea; padding:0em .25em .1em .25em; border-radius: .35em; box-shadow: 1px 2px 2px #ddd; box-shadow: .1em .2em .1em #ddd; margin-right:.15em" title="press this keyboard key">d</span>       Detach the current client               <span class="comment" style="color: #557744">(same as in screen)</span>
</li>
</ul>
<p><br />
</p><p><b>scrollback</b>
</p>
<ul>
<li> Prefix-<span style="border:1px outset #999; background:#eaeaea; padding:0em .25em .1em .25em; border-radius: .35em; box-shadow: 1px 2px 2px #ddd; box-shadow: .1em .2em .1em #ddd; margin-right:.15em" title="press this keyboard key">[</span> - start navigating in tmux scrollback for the pane
</li>
</ul>
<dl>
<dd> There's also searching and copying, but I haven't use it
</dd>
</dl>
<p><br />
<b>window</b>
</p>
<ul>
<li> Prefix-<span style="border:1px outset #999; background:#eaeaea; padding:0em .25em .1em .25em; border-radius: .35em; box-shadow: 1px 2px 2px #ddd; box-shadow: .1em .2em .1em #ddd; margin-right:.15em" title="press this keyboard key">c</span>       Create a new window                     <span class="comment" style="color: #557744">(same as in screen)</span>
</li>
</ul>
<ul>
<li> Prefix-<span style="border:1px outset #999; background:#eaeaea; padding:0em .25em .1em .25em; border-radius: .35em; box-shadow: 1px 2px 2px #ddd; box-shadow: .1em .2em .1em #ddd; margin-right:.15em" title="press this keyboard key">0</span> through Prefix-<span style="border:1px outset #999; background:#eaeaea; padding:0em .25em .1em .25em; border-radius: .35em; box-shadow: 1px 2px 2px #ddd; box-shadow: .1em .2em .1em #ddd; margin-right:.15em" title="press this keyboard key">9</span> Move to window by number      <span class="comment" style="color: #557744">(same as in screen. I like to configure tmux so that 1 is the first window, not 0)</span>
</li>
</ul>
<ul>
<li> Prefix-<span style="border:1px outset #999; background:#eaeaea; padding:0em .25em .1em .25em; border-radius: .35em; box-shadow: 1px 2px 2px #ddd; box-shadow: .1em .2em .1em #ddd; margin-right:.15em" title="press this keyboard key">w</span>       List windows <span class="comment" style="color: #557744">(I like to remap this to Prefix-<span style="border:1px outset #999; background:#eaeaea; padding:0em .25em .1em .25em; border-radius: .35em; box-shadow: 1px 2px 2px #ddd; box-shadow: .1em .2em .1em #ddd; margin-right:.15em" title="press this keyboard key">"</span>)</span>
</li>
</ul>
<ul>
<li> Prefix-<span style="border:1px outset #999; background:#eaeaea; padding:0em .25em .1em .25em; border-radius: .35em; box-shadow: 1px 2px 2px #ddd; box-shadow: .1em .2em .1em #ddd; margin-right:.15em" title="press this keyboard key">l</span>       Move to the previously selected window  <span class="comment" style="color: #557744">(same as in screen. I like to add Prefix-Prefix to do the same)</span>
</li>
</ul>
<ul>
<li> Prefix-<span style="border:1px outset #999; background:#eaeaea; padding:0em .25em .1em .25em; border-radius: .35em; box-shadow: 1px 2px 2px #ddd; box-shadow: .1em .2em .1em #ddd; margin-right:.15em" title="press this keyboard key">&amp;</span>       Kill the current window                 <span class="comment" style="color: #557744">(I like to remap this to Prefix-<span style="border:1px outset #999; background:#eaeaea; padding:0em .25em .1em .25em; border-radius: .35em; box-shadow: 1px 2px 2px #ddd; box-shadow: .1em .2em .1em #ddd; margin-right:.15em" title="press this keyboard key">K</span>)</span>
</li>
</ul>
<ul>
<li> Prefix-<span style="border:1px outset #999; background:#eaeaea; padding:0em .25em .1em .25em; border-radius: .35em; box-shadow: 1px 2px 2px #ddd; box-shadow: .1em .2em .1em #ddd; margin-right:.15em" title="press this keyboard key">,</span>       Rename the current window               <span class="comment" style="color: #557744">(I like to remap this to Prefix-<span style="border:1px outset #999; background:#eaeaea; padding:0em .25em .1em .25em; border-radius: .35em; box-shadow: 1px 2px 2px #ddd; box-shadow: .1em .2em .1em #ddd; margin-right:.15em" title="press this keyboard key">A</span>)</span>
</li>
</ul>
<p><br />
<b>Pane</b>
</p>
<ul>
<li> Prefix-<span style="border:1px outset #999; background:#eaeaea; padding:0em .25em .1em .25em; border-radius: .35em; box-shadow: 1px 2px 2px #ddd; box-shadow: .1em .2em .1em #ddd; margin-right:.15em" title="press this keyboard key">%</span>      Split into two panes, vertically. <span class="comment" style="color: #557744">(I like to remap this to Prefix-<span style="border:1px outset #999; background:#eaeaea; padding:0em .25em .1em .25em; border-radius: .35em; box-shadow: 1px 2px 2px #ddd; box-shadow: .1em .2em .1em #ddd; margin-right:.15em" title="press this keyboard key">&#x7c;</span> </span>)
</li>
<li> Prefix-<span style="border:1px outset #999; background:#eaeaea; padding:0em .25em .1em .25em; border-radius: .35em; box-shadow: 1px 2px 2px #ddd; box-shadow: .1em .2em .1em #ddd; margin-right:.15em" title="press this keyboard key">"</span>       Split into two panes, horizontally <span class="comment" style="color: #557744">(I like to remap this to Prefix-<span style="border:1px outset #999; background:#eaeaea; padding:0em .25em .1em .25em; border-radius: .35em; box-shadow: 1px 2px 2px #ddd; box-shadow: .1em .2em .1em #ddd; margin-right:.15em" title="press this keyboard key">-</span> )</span>
</li>
</ul>
<ul>
<li> Prefix-<span style="border:1px outset #999; background:#eaeaea; padding:0em .25em .1em .25em; border-radius: .35em; box-shadow: 1px 2px 2px #ddd; box-shadow: .1em .2em .1em #ddd; margin-right:.15em" title="press this keyboard key">x</span>       Kill current pane <span class="comment" style="color: #557744">(...but I typically just log out of its shell)</span>
</li>
</ul>
<ul>
<li> Navigate
<ul>
<li> I don't like the standard way (that I've seen)
</li>
<li> I like to map Prefix-arrowkeys to do this (and only ever use that)
</li>
</ul>
</li>
</ul>
<ul>
<li> Relayout:
<ul>
<li> Prefix-<span style="border:1px outset #999; background:#eaeaea; padding:0em .25em .1em .25em; border-radius: .35em; box-shadow: 1px 2px 2px #ddd; box-shadow: .1em .2em .1em #ddd; margin-right:.15em" title="press this keyboard key"><i>space</i></span> use next layout (easier), OR 
</li>
<li> Prefix-<span style="border:2px outset #555; background:#fadafa; padding:0em .25em .1em .25em; border-radius: 0.35em 0.35em 0.35em 0.35em;" title="modifier key - hold this while pressing the next">Alt</span>-<span style="border:1px outset #999; background:#eaeaea; padding:0em .25em .1em .25em; border-radius: .35em; box-shadow: 1px 2px 2px #ddd; box-shadow: .1em .2em .1em #ddd; margin-right:.15em" title="press this keyboard key">1</span> through Prefix-<span style="border:2px outset #555; background:#fadafa; padding:0em .25em .1em .25em; border-radius: 0.35em 0.35em 0.35em 0.35em;" title="modifier key - hold this while pressing the next">Alt</span>-<span style="border:1px outset #999; background:#eaeaea; padding:0em .25em .1em .25em; border-radius: .35em; box-shadow: 1px 2px 2px #ddd; box-shadow: .1em .2em .1em #ddd; margin-right:.15em" title="press this keyboard key">5</span> to use specific layouts. When I actually care to relayout, I seem to use 5 most.
</li>
</ul>
</li>
</ul>
<ul>
<li> Resize
<ul>
<li> I like to map Prefix-<span style="border:2px outset #555; background:#fadafa; padding:0em .25em .1em .25em; border-radius: 0.35em 0.35em 0.35em 0.35em;" title="modifier key - hold this while pressing the next">Alt</span>-arrowkeys to do this
</li>
</ul>
</li>
</ul>
<p><br />
</p><p><b>Session</b>
</p>
<ul>
<li> Prefix-<span style="border:1px outset #999; background:#eaeaea; padding:0em .25em .1em .25em; border-radius: .35em; box-shadow: 1px 2px 2px #ddd; box-shadow: .1em .2em .1em #ddd; margin-right:.15em" title="press this keyboard key">s</span> - list sessions
</li>
<li> Prefix-<span style="border:1px outset #999; background:#eaeaea; padding:0em .25em .1em .25em; border-radius: .35em; box-shadow: 1px 2px 2px #ddd; box-shadow: .1em .2em .1em #ddd; margin-right:.15em" title="press this keyboard key">(</span> - switch to user's previous session 
</li>
<li> Prefix-<span style="border:1px outset #999; background:#eaeaea; padding:0em .25em .1em .25em; border-radius: .35em; box-shadow: 1px 2px 2px #ddd; box-shadow: .1em .2em .1em #ddd; margin-right:.15em" title="press this keyboard key">)</span> - switch to user's next session 
</li>
</ul>
<p><br />
<b>Misc</b>
</p>
<ul>
<li> Prefix-<span style="border:1px outset #999; background:#eaeaea; padding:0em .25em .1em .25em; border-radius: .35em; box-shadow: 1px 2px 2px #ddd; box-shadow: .1em .2em .1em #ddd; margin-right:.15em" title="press this keyboard key">?</span>       List all key bindings                   (same as in screen)
</li>
</ul>
<p><br />
</p>
<h2><span class="mw-headline" id="on_tmux.27s_copy_mode">on tmux's copy mode</span></h2>
<h2><span class="mw-headline" id="More_on_panes_and_windows">More on panes and windows</span></h2>
<h2><span class="mw-headline" id="Example_config_.28.7E.2F.tmux.conf.29">Example config (<tt>~/.tmux.conf</tt>)</span></h2>
<p>Note: Tmux 1.7 added a bunch of interesting settings, but using this config in earlier versions will cause complaints. <span class="comment" style="color: #557744">(only later versions report their version (-V&#160;?), so you may have to look at your package management to see which version you have installed)</span>
</p><p><br />
</p>
<div class="csh"><pre class="python"><span style="color: #a05050; font-style: italic;"># Note on binding:</span>
<span style="color: #a05050; font-style: italic;">#   bind is the same as bind-key</span>
<span style="color: #a05050; font-style: italic;">#   -r means 'repeatable without repeating the prefix'</span>
<span style="color: #a05050; font-style: italic;">#   -n means 'does not need prefix'</span>
<span style="color: #a05050; font-style: italic;">#</span>
<span style="color: #a05050; font-style: italic;"># setw (and set -w) is short for set-window-option, and is window-specific</span>
<span style="color: #a05050; font-style: italic;"># set -g  means 'set globally',</span>
<span style="color: #a05050; font-style: italic;"># set -u  un-sets,</span>
<span style="color: #a05050; font-style: italic;"># set -a  appends to a current value (for strings)</span>
&#160;
&#160;
<span style="color: #a05050; font-style: italic;"># quick reload of this config into the current tmux (useful while fiddling with it)</span>
bind r source-<span style="color: #008000;">file</span> ~/.<span style="color: #806670;">tmux</span>.<span style="color: #806670;">conf</span>
&#160;
<span style="color: #a05050; font-style: italic;"># start numbering at 1, which eases window switch by number (C-a 1, C-a 2)</span>
<span style="color: #008000;">set</span> -g base-index <span style="color: #884500;">1</span>      
<span style="color: #008000;">set</span> -g status-utf8 on
<span style="color: #a05050; font-style: italic;"># screen scrollback in amount of lines.</span>
<span style="color: #008000;">set</span> -g history-limit <span style="color: #884500;">10000</span>
&#160;
<span style="color: #a05050; font-style: italic;"># mouse support has a few different mouse-somethings you can enable separately.</span>
<span style="color: #a05050; font-style: italic;">#   note that since 2.1, you can enable all via set -g mouse on</span>
<span style="color: #a05050; font-style: italic;">#set -g mouse-select-pane on  # switch to pane via mouse. Usually can't hurt</span>
<span style="color: #a05050; font-style: italic;">#set -g mode-mouse on         # adds scrollwheel scrolling (and a few other things)</span>
<span style="color: #a05050; font-style: italic;">#                             # ...but messes with middle-button pastes?</span>
&#160;
<span style="color: #008000;">set</span> -g set-titles on
<span style="color: #a05050; font-style: italic;"># I like to identify my mess of graphical terminals by the current command</span>
<span style="color: #a05050; font-style: italic;">#  (and don't care about window numbers and such)    so I use:</span>
<span style="color: #008000;">set</span> -g set-titles-<span style="color:#444">string</span>   <span style="color: #483d9b;">'#W#F             #T'</span>
&#160;
&#160;
<span style="color: #a05050; font-style: italic;"># add or remap horizontal and vertical pane split to  -  and  |  </span>
<span style="color: #a05050; font-style: italic;"># (easier to remember) </span>
<span style="color: #a05050; font-style: italic;"># You can leave the old ones, but I like &quot; as window choosing (like screen)</span>
unbind&#160;%
bind-key | splitw -h
unbind <span style="color: #483d9b;">'&quot;'</span>
bind-key _ splitw -v
bind-key - splitw -v
&#160;
&#160;
<span style="color: #a05050; font-style: italic;"># Pane navigation (I haven't settled on one yet)</span>
&#160;
<span style="color: #a05050; font-style: italic;"># Both navigating and resizing panes is useful. </span>
<span style="color: #a05050; font-style: italic;"># using arrow-key combinations for both is easy for me to remember</span>
<span style="color: #a05050; font-style: italic;"># I'll navigate more than resize, so I put the latter under is under Shift-arrows</span>
bind-key -r Left select-pane -L
bind-key -r Right select-pane -R
bind-key -r Down select-pane -D
bind-key -r Up select-pane -U
bind-key -r S-Left resize-pane -L <span style="color: #884500;">2</span>
bind-key -r S-Right resize-pane -R <span style="color: #884500;">2</span>
bind-key -r S-Down resize-pane -D <span style="color: #884500;">2</span>
bind-key -r S-Up resize-pane -U <span style="color: #884500;">2</span>
<span style="color: #a05050; font-style: italic;"># see also repeat-time (we stay in )</span>
&#160;
<span style="color: #a05050; font-style: italic;"># how long to show pane numbers (C-a q). </span>
<span style="color: #a05050; font-style: italic;"># Default is too fast to scan the screen.</span>
<span style="color: #a05050; font-style: italic;"># I don't use this much.</span>
<span style="color: #008000;">set</span> display-panes-<span style="color:#444">time</span> <span style="color: #884500;">2000</span>  <span style="color: #a05050; font-style: italic;"># (which is 2sec) </span>
&#160;
<span style="color: #a05050; font-style: italic;"># Cycle through windows, or panes.   I prefer using it for panes</span>
<span style="color: #a05050; font-style: italic;">#  (The way I use it, C-a C-a is good for most of my window switching needs)</span>
bind -n f12 select-pane -t&#160;:.+
<span style="color: #a05050; font-style: italic;">#bind -n f12 next-window</span>
&#160;
&#160;
&#160;
<span style="color: #a05050; font-style: italic;"># Set screen-like shortcuts  (also to avoid Ctrl-b for vi users)</span>
unbind C-b
<span style="color: #008000;">set</span> -g prefix C-a
unbind ^a
bind-key ^a  last-window            <span style="color: #a05050; font-style: italic;"># C-a C-a: quick switch to last-viewed window</span>
                    <span style="color: #a05050; font-style: italic;"># note: you may instead like this to do send-prefix</span>
                    <span style="color: #a05050; font-style: italic;">#   so that you can easily send commands to an inner/remote tmux.</span>
bind-key ^i  select-pane -t&#160;:.+     <span style="color: #a05050; font-style: italic;"># C-a C-i: cycle between panes in window</span>
bind-key A   command-prompt <span style="color: #483d9b;">&quot;rename-window '%%'&quot;</span>         
bind-key <span style="color: #483d9b;">'&quot;'</span> choose-window     
bind-key k   confirm-before -p <span style="color: #483d9b;">&quot;kill-pane #W? (y/n)&quot;</span> kill-pane
bind-key K   confirm-before -p <span style="color: #483d9b;">&quot;kill-window #W? (y/n)&quot;</span> kill-window  
&#160;
&#160;
<span style="color: #a05050; font-style: italic;"># Joining windows into panes. (will relayout if the thing being moved is already paned)</span>
<span style="color: #a05050; font-style: italic;"># taken from http://unix.stackexchange.com/questions/14300/tmux-move-window-to-pane</span>
bind-key j command-prompt -p <span style="color: #483d9b;">&quot;join pane from:&quot;</span>  <span style="color: #483d9b;">&quot;join-pane -s '%%'&quot;</span>
bind-key s command-prompt -p <span style="color: #483d9b;">&quot;send pane to:&quot;</span>  <span style="color: #483d9b;">&quot;join-pane -t '%%'&quot;</span>
<span style="color: #a05050; font-style: italic;"># You may also want to know about break-pane, </span>
<span style="color: #a05050; font-style: italic;">#         and remember relayouting via Prefix Meta-[0-5]</span>
&#160;
&#160;
<span style="color: #a05050; font-style: italic;">### Style</span>
<span style="color: #a05050; font-style: italic;"># puts user@hostname on the left of the window list (in a subtler color)</span>
<span style="color: #a05050; font-style: italic;"># clearer (color-based) marker of the active window in that list</span>
<span style="color: #a05050; font-style: italic;"># clearer current-pane contrast/coloring</span>
<span style="color: #008000;">set</span> -g status-bg green
<span style="color: #008000;">set</span> -g status-fg black
<span style="color: #008000;">set</span> -g status-left-bg green
<span style="color: #008000;">set</span> -g status-left-fg white
<span style="color: #008000;">set</span> -g status-left-length <span style="color: #884500;">30</span> <span style="color: #a05050; font-style: italic;"># allow more length, for longer hostnames</span>
<span style="color: #008000;">set</span> -g status-left <span style="color: #483d9b;">'#T  '</span>
<span style="color: #008000;">set</span> -g window-status-current-bg black
<span style="color: #008000;">set</span> -g window-status-current-fg white
<span style="color: #008000;">set</span> -g status-right-fg black
<span style="color: #008000;">set</span> -g status-right-bg green
<span style="color: #008000;">set</span> -g status-right <span style="color: #483d9b;">'%H:%M,&#160;%a&#160;%h&#160;%e '</span></pre></div>
<p><br />
Special values in titles include:
</p>
<pre><i>Character pair    Replaced with</i>
#(shell-command)  First line of the command's output
#[attributes]     Colour or attribute change
#H                local hostname
#F                Current window flag                     
#I                Current window index                    
#P                Current pane index                      
#S                Session name
#T                Current window title (a shell thing? typically user@host:path&#160;?)    
#W                Current window name  (tmux's own, the one shown in the bottom bar)
##                A literal ‘#’
</pre>
<p>You can also use <a rel="nofollow" class="external text" href="http://linux.die.net/man/3/strftime">strftime</a> variables. Keep in mind those start with a percent sign instead.
</p><p>The color/attribute changes look like:
</p>
<pre>#[nobright fg=green]
</pre>
<p>When doing complex things, it may help to know that #[] is interpreted after all other # sequences.
</p><p><br />
</p><p><br />
See also:
</p>
<ul>
<li> <a rel="nofollow" class="external free" href="http://robots.thoughtbot.com/post/2641409235/a-tmux-crash-course">http://robots.thoughtbot.com/post/2641409235/a-tmux-crash-course</a>
</li>
<li> <a rel="nofollow" class="external free" href="http://blog.hawkhost.com/2010/07/02/tmux-%E2%80%93-the-terminal-multiplexer-part-2/">http://blog.hawkhost.com/2010/07/02/tmux-%E2%80%93-the-terminal-multiplexer-part-2/</a>
</li>
<li> <a rel="nofollow" class="external free" href="http://mutelight.org/articles/practical-tmux">http://mutelight.org/articles/practical-tmux</a>
</li>
<li> <a rel="nofollow" class="external free" href="http://www.techrepublic.com/blog/opensource/is-tmux-the-gnu-screen-killer/1901">http://www.techrepublic.com/blog/opensource/is-tmux-the-gnu-screen-killer/1901</a>
</li>
</ul>
<ul>
<li> <a rel="nofollow" class="external free" href="http://www.dayid.org/os/notes/tm.html">http://www.dayid.org/os/notes/tm.html</a>  (tmux/screen cheat sheet)
</li>
</ul>
<ul>
<li> <a rel="nofollow" class="external free" href="https://mutelight.org/practical-tmux">https://mutelight.org/practical-tmux</a>
</li>
</ul>
<p><br />
</p>
<h3><span class="mw-headline" id="Color_based_on_host">Color based on host</span></h3>
<p>That is, have the bottom bar colored according to a hash of the hostname.
</p><p>This can help lessen confusion of which host you're on, when your job is administering many.
</p><p>See e.g. the solutions at  <a rel="nofollow" class="external free" href="http://unix.stackexchange.com/questions/122508/set-tmux-status-line-color-based-on-hostname">http://unix.stackexchange.com/questions/122508/set-tmux-status-line-color-based-on-hostname</a>
</p>
<h3><span class="mw-headline" id="On_status_lines_and_titles">On status lines and titles</span></h3>
<table align="center" style="background: #f5f9e0; border: 1px solid #aaa; padding: .2em; margin-bottom: 3px; font-size: 95%; width: auto; page-break-before:avoid; border-radius: 0.25em .65em">
<tr>
<td style="padding-right: 4px; padding-left: 4px;"> <b>This article/section is a <a href="/index.php/Help:Editing#Templates" title="Help:Editing">stub</a></b> &#x2014; probably a pile of half-sorted notes, is <b>not well-checked</b> so may have incorrect bits. <span class="comment" style="color: #557744">(Feel free to ignore, fix, or tell me)</span>
</td></tr></table>
<p><br />
</p>
<h4><span class="mw-headline" id="For_tmux">For tmux</span></h4>
<table align="center" style="background: #f5f9e0; border: 1px solid #aaa; padding: .2em; margin-bottom: 3px; font-size: 95%; width: auto; page-break-before:avoid; border-radius: 0.25em .65em">
<tr>
<td style="padding-right: 4px; padding-left: 4px;"> <b>This article/section is a <a href="/index.php/Help:Editing#Templates" title="Help:Editing">stub</a></b> &#x2014; probably a pile of half-sorted notes, is <b>not well-checked</b> so may have incorrect bits. <span class="comment" style="color: #557744">(Feel free to ignore, fix, or tell me)</span>
</td></tr></table>
<p>What is shown on-screen is configurable <span class="comment" style="color: #557744">(and not exposed anywhere - it's not a hardstatus at all)</span>
</p>
<dl>
<dd> comes from multiple places, including window titles and configured things
</dd>
</dl>
<ul>
<li> <div title="" style="display:inline; background-color: #eee; border-top:1px solid #ccc; border-bottom:1px solid #ccc"><tt>status-interval</tt></div> - how often to update
</li>
<li> <div title="" style="display:inline; background-color: #eee; border-top:1px solid #ccc; border-bottom:1px solid #ccc"><tt>status-left</tt></div>  (default [#S])
</li>
<li> <div title="" style="display:inline; background-color: #eee; border-top:1px solid #ccc; border-bottom:1px solid #ccc"><tt>status-right</tt></div> (default is current window title, date, time) 
</li>
<li> ...and a whole bunch more, mainly controlling what to put in there, and its formatting
</li>
</ul>
<p><br />
What it exposed in its own status line is controlled via: <em style="color:#aaa">(<a href="/index.php/Verify" title="Verify">verify</a>)</em>
</p>
<ul>
<li> <div title="" style="display:inline; background-color: #eee; border-top:1px solid #ccc; border-bottom:1px solid #ccc"><tt>set-titles on</tt></div> (off by default) 
</li>
</ul>
<dl>
<dd> (checks via termcap; uses tsl, fsl)
</dd>
<dd> (does this set tmux window title, or its terminal hard)
</dd>
</dl>
<ul>
<li> <div title="" style="display:inline; background-color: #eee; border-top:1px solid #ccc; border-bottom:1px solid #ccc"><tt>set-titles-string</tt></div>
</li>
</ul>
<p>The interesting part is the difference between contained-term status and window names (and pane titles).
</p><p><br />
Primarily that each window (though you'ld usually control this globally) has settings:
</p>
<ul>
<li> <div title="" style="display:inline; background-color: #eee; border-top:1px solid #ccc; border-bottom:1px solid #ccc"><tt>automatic-rename</tt></div> (added in 1.6, default seems to be on<em style="color:#aaa">(<a href="/index.php/Verify" title="Verify">verify</a>)</em>)
</li>
</ul>
<dl>
<dd> whether to rename a window automatically (using automatic-rename-format)
</dd>
<dd> disabled after an explicit name is set <span class="comment" style="color: #557744">(...at start via new-window or new-session, or later with rename-window)</span>
</dd>
</dl>
<ul>
<li> <div title="" style="display:inline; background-color: #eee; border-top:1px solid #ccc; border-bottom:1px solid #ccc"><tt>automatic-rename-format</tt></div> (added in 1.9, default <div title="" style="display:inline; background-color: #eee; border-top:1px solid #ccc; border-bottom:1px solid #ccc"><tt>#{pane_current_cmd}</tt></div>) 
</li>
</ul>
<dl>
<dd> (in 1.6..1.8, current pane command was the only automatic-rename behaviour there was) 
</dd>
</dl>
<ul>
<li> <div title="" style="display:inline; background-color: #eee; border-top:1px solid #ccc; border-bottom:1px solid #ccc"><tt>allow-rename</tt></div> (default was on in 1.6..2.6<em style="color:#aaa">(<a href="/index.php/Verify" title="Verify">verify</a>)</em>, off in 2.7)
</li>
</ul>
<dl>
<dd> don't listen to escape sequence in contained terminal<em style="color:#aaa">(<a href="/index.php/Verify" title="Verify">verify</a>)</em>
</dd>
<dd> (does it also disable automatic-rename? or imply it?)
</dd>
</dl>
<p><span class="comment" style="color: #557744">(versions matter because most things are on older versions still, e.g. AOTW RHEL seems to be on 1.8, Ubuntu on 2.1)</span>
</p><p><br />
</p><p><br />
</p>
<h5><span class="mw-headline" id="If_your_tmux_windows_won.27t_stop_renaming">If your tmux windows won't stop renaming</span></h5>
<p>...even after you've manually set a name, it's not automatic-rename but your contained shell doing so.
</p><p>In my case it was <a rel="nofollow" class="external text" href="https://bugzilla.redhat.com/show_bug.cgi?id=969429#c5">RHEL's /etc/bashrc</a> trying to help screen <span class="comment" style="color: #557744">(and the issue is arguably tmux pretending too to be a screen-type TERM)</span> by setting:
</p>
<pre>PROMPT_COMMAND='printf "\033k%s@%s:%s\033\\" "${USER}" "${HOSTNAME%%.*}" "${PWD/#$HOME/~}"'
</pre>
<p>The fix would be removing that.
</p><p><br />
oh-my-zsh can be doing this (can be disabled in it)
</p>
<h4><span class="mw-headline" id="For_screen">For screen</span></h4>
<h2><span class="mw-headline" id="Semi-sorted">Semi-sorted</span></h2>
<h3><span class="mw-headline" id="Starting_up_multiple_panes.2Fwindows">Starting up multiple panes/windows</span></h3>
<table align="center" style="background: #f5f9e0; border: 1px solid #aaa; padding: .2em; margin-bottom: 3px; font-size: 95%; width: auto; page-break-before:avoid; border-radius: 0.25em .65em">
<tr>
<td style="padding-right: 4px; padding-left: 4px;"> <b>This article/section is a <a href="/index.php/Help:Editing#Templates" title="Help:Editing">stub</a></b> &#x2014; probably a pile of half-sorted notes, is <b>not well-checked</b> so may have incorrect bits. <span class="comment" style="color: #557744">(Feel free to ignore, fix, or tell me)</span>
</td></tr></table>
<p><br />
This means scripting tmux a bit, by handing in multiple commands somehow.
</p><p>One way is the command line. Says the man page: 
</p>
<pre>Multiple commands may be specified together as part of a command sequence. 
Each command should be separated by spaces and a semicolon;
commands are executed sequentially from left to right and lines ending 
with a backslash continue on to the next line, 
except when escaped by another backslash.
A literal semicolon may be included by escaping it with a backslash
(for example, when specifying a command sequence to bind-key).
</pre>
<p><br />
So, for example, to create four new fresh shells:
</p>
<pre>tmux new-session  \; split-window \; split-window \; split-window \; select-layout even-vertical
</pre>
<p>Shells, because when no argument is given (to new-session or split-window), it runs default-command, which defaults to default-shell, which default's to the user's shell, which is probably bash.
</p><p><br />
</p><p>A pane is closed once the command finishes, so you won't ever see any that fail. 
</p>
While there is the <div title="" style="display:inline; background-color: #eee; border-top:1px solid #ccc; border-bottom:1px solid #ccc"><tt>remain-on-exit</tt></div> setting, you may want your commands to run under a shell anyway. As such, it can make more sense to let tmux start its default shell, then send in a command, like:
<pre>tmux \
  new-session  \; send-keys 'ls' Enter \; \
  split-window \; send-keys 'ls' Enter \; \
  split-window \; send-keys 'ls' Enter \; \
  split-window \; send-keys 'ls' Enter \; \
  select-layout even-vertical
</pre>
<p><br />
You can also have tmux source a file, which can be a little cleaner to write
</p>
<pre>tmux new-session \; source-file ~/newdevsession
</pre>
<p>Where that file contains something like:
</p>
<pre>send-keys 'vi' Enter
select-layout even-vertical

split-window
send-keys 'emacs' Enter 
select-layout even-vertical

split-window
send-keys 'nano' Enter 
select-layout even-vertical

split-window
send-keys 'ed' Enter
select-layout even-vertical
</pre>
<p>The relayouting is done to avoid the "create pane failed: pane too small" error <span class="comment" style="color: #557744">(caused by it splitting the active window, which is the last, which is the smallest, which easily goes down to just one line)</span>. You don't have to do it every time, but eh.
</p><p><br />
</p><p>Notes:
</p>
<ul>
<li> Enter is a tmux-specific shorthand. See also:
</li>
</ul>
<dl>
<dd> <a rel="nofollow" class="external free" href="https://stackoverflow.com/questions/19313807/tmux-send-keys-syntax">https://stackoverflow.com/questions/19313807/tmux-send-keys-syntax</a>
</dd>
<dd> <a rel="nofollow" class="external free" href="http://man.openbsd.org/OpenBSD-current/man1/tmux.1#KEY_BINDINGS">http://man.openbsd.org/OpenBSD-current/man1/tmux.1#KEY_BINDINGS</a>
</dd>
</dl>
<p><br />
</p><p><br />
If you don't mind installing stuff, look at:
</p>
<ul>
<li> <a href="#byobu">byobu</a> has something similar to the sourcing files
</li>
</ul>
<ul>
<li> <a rel="nofollow" class="external text" href="https://github.com/tmuxinator/tmuxinator">tmuxinator</a>
</li>
</ul>
<ul>
<li> <a rel="nofollow" class="external text" href="https://github.com/remiprev/teamocil">teamocil</a>
</li>
</ul>
<h3><span class="mw-headline" id="Environment">Environment</span></h3>
<h1><span class="mw-headline" id="Screen">Screen</span></h1>
<p>The manual calls <tt>screen</tt> "<i>a full-screen window manager that multiplexes a physical terminal between several processes (typically interactive shells)."</i>
</p><p><br />
</p>
<h2><span class="mw-headline" id="Usage_basics">Usage basics</span></h2>
<h3><span class="mw-headline" id="Windows">Windows</span></h3>
<p>The distinct things within an instantiation of screen are called windows. 
</p><p>By default, each window starts with your default shell, so each window is useful for a distinct task, say, running and editor, running a program, viewing logs.
</p><p>Window-related commands you may well use:
</p>
<ul>
<li> Creating a new one: <b>Ctrl-a <i>c</i></b>
</li>
<li> You can switch to a window by its number <b>Ctrl-a <i>number</i></b>
</li>
<li> You can toggle to/from the last used window with <b>Ctrl-a Ctrl-a</b>
</li>
<li> You can get a list of windows with <b>Ctrl-a "</b>
</li>
</ul>
<p><br />
You may like to have an on-screen list of windows. See configuration notes below (or look to byobu).
</p><p><br />
</p>
<h3><span class="mw-headline" id="Instantiations_of_screen">Instantiations of screen</span></h3>
<dl>
<dd> <b>starting, stopping</b>
</dd>
</dl>
To start a screen, type <div title="" style="display:inline; background-color: #eee; border-top:1px solid #ccc; border-bottom:1px solid #ccc"><tt>screen</tt></div>. This starts a new screen process and creates a single window inside it, with a shell according to your user settings.
<p>Most commands are <i>Ctrl-a</i> followed by something. For example, help is <i>Ctrl-a, h</i>
</p><p>The usual way to stop a screen by stopping the processes from its last window <span class="comment" style="color: #557744">(or, if you can't easily stop the contained process, kill that window - <b>Ctrl-a, k</b>)</span>.
</p><p><br />
</p>
<dl>
<dd> <b>Detach, reattach</b>
</dd>
</dl>
<p>You <b>detach</b> (disconnect) from a running screen instantiation with <b>Ctrl-a, d</b>.
</p><p><br />
<b>Reattaching</b> comes in quite a few flavours, though out of habit you'll probably remember just one or two convenient ones.
</p>
<ul>
<li> <div title="" style="display:inline; background-color: #eee; border-top:1px solid #ccc; border-bottom:1px solid #ccc"><tt>screen -list</tt></div> shows all the running screens for the current user. Makes sense when you run more than one.
</li>
</ul>
<ul>
<li> reconnect commands can often be used with or without argument. 
<ul>
<li> without tends to mean:
<ul>
<li> <i>"If there is exactly one screen process, reconnect to it"</i>
</li>
<li> <i>"If there are more, show a list"</i>
</li>
</ul>
</li>
<li> with tends to mean <i>"reconnect when there is one unique string-starting match"</i> 
<ul>
<li> For example, if you have <tt>18720.pts-0.hostnm</tt> and <tt>23972.pts-0.hostnm</tt>, then <div title="" style="display:inline; background-color: #eee; border-top:1px solid #ccc; border-bottom:1px solid #ccc"><tt>screen -r 23972</tt></div> but also <div title="" style="display:inline; background-color: #eee; border-top:1px solid #ccc; border-bottom:1px solid #ccc"><tt>screen -r 23</tt></div> will connect to the second.
</li>
</ul>
</li>
</ul>
</li>
</ul>
<p>If you don't want names like <tt>5730.pts-0.hostnm</tt>, you can specify your own with <tt>-S</tt>
</p><p><br />
</p><p>As to the different reconnect commands: <em style="color:#aaa">(<a href="/index.php/Verify" title="Verify">verify</a>)</em> (this needs clarification / double-checking)
</p>
<ul>
<li> <div title="" style="display:inline; background-color: #eee; border-top:1px solid #ccc; border-bottom:1px solid #ccc"><tt>-r</tt></div> for 'resume'. Won't connect to an already-attached screen (and won't create a screen)
</li>
</ul>
<ul>
<li> <div title="" style="display:inline; background-color: #eee; border-top:1px solid #ccc; border-bottom:1px solid #ccc"><tt>-R</tt></div> - largely like like <tt>-r</tt>, but if no screen exists (or it is attached and there is no request to detach it), it will create one
</li>
</ul>
<ul>
<li> <div title="" style="display:inline; background-color: #eee; border-top:1px solid #ccc; border-bottom:1px solid #ccc"><tt>-RR</tt></div> - basically <i>"connect to the first (detached) screen you can find; if one isn't running, start a new screen."</i>
</li>
</ul>
<ul>
<li> <div title="" style="display:inline; background-color: #eee; border-top:1px solid #ccc; border-bottom:1px solid #ccc"><tt>-d</tt></div> - when connecting to a currently attached screen, this will disconnect the others first
</li>
</ul>
<ul>
<li> <div title="" style="display:inline; background-color: #eee; border-top:1px solid #ccc; border-bottom:1px solid #ccc"><tt>-D</tt></div> - like <tt>-d</tt>, plus it causes logout from the shell the other connection came from.
<ul>
<li> Usually means your other remote login (terminal/emulator) will be closed or logged out, which is nice for peace of mind.
</li>
</ul>
</li>
</ul>
<ul>
<li> <div title="" style="display:inline; background-color: #eee; border-top:1px solid #ccc; border-bottom:1px solid #ccc"><tt>-x</tt></div>, which means 'join an attached screen without detaching others'
<ul>
<li> This means sharing both input and output, without any choice. You may want multiuser mode instead
</li>
<li> (the smallest window size between the logins will be used)
</li>
</ul>
</li>
</ul>
<p><br />
These can be combined. There's more than a dozen combinations
</p>
<ul>
<li> -rd roughly means "connect to the last one and detach others"
</li>
<li> -RD roughly means "-rd, detach+logout if it was attached, create it if necessary" - possibly the easiest do-what-I-want
</li>
</ul>
<h2><span class="mw-headline" id="Some_more_key_commands">Some more key commands</span></h2>
<p>The key shortcuts I consider useful are:
</p>
<ul>
<li> Window stuff:
<ul>
<li> <tt><b>Ctrl-a 1</b></tt>   switches to window by number, 1 though 9.
</li>
<li> <tt><b>Ctrl-a Ctrl-a</b></tt>   switches between last activated windows
</li>
<li> <tt><b>Ctrl-a "</b></tt>   gives list of windows, also allows switching with arrows and enter
</li>
<li> <tt><b>Ctrl-a c</b></tt>   creates new window <span class="comment" style="color: #557744">(removing one can be done with a logout, or:)</span>
</li>
<li> <tt><b>Ctrl-a K</b></tt>   removes (kills) current window <span class="comment" style="color: #557744">(useful for things you can't Ctrl-C)</span>
</li>
</ul>
</li>
</ul>
<ul>
<li> Split screen:
<ul>
<li> <tt><b>Ctrl-a S</b></tt>   (capital S) splits screen top-bottom
</li>
<li> <tt><b>Ctrl-a |</b></tt>   (pipe) splits screen left-right
</li>
<li> <tt><b>Ctrl-a Ctrl-i</b></tt>   switches to next part of split screen
</li>
<li> <tt><b>Ctrl-a -</b></tt>   makes current part of split screen smaller
</li>
<li> <tt><b>Ctrl-a +</b></tt> (on US keyboards meaning <tt><b>Ctrl-a Shift-=</b></tt>)  makes current part of split screen larger
</li>
</ul>
</li>
</ul>
<ul>
<li> Other:
<ul>
<li> <tt><b>Ctrl-a&#160;?</b></tt>   displays various keyboard commands
</li>
<li> <tt><b>Ctrl-a d</b></tt>   disconnects
</li>
</ul>
</li>
</ul>
<p><br />
</p>
<h2><span class="mw-headline" id="Scrollback">Scrollback</span></h2>
<p>Copy mode (which doubles as a scrollback viewer):
</p>
<ul>
<li> Use <tt><b>Ctrl-a [</b></tt> to enter copy mode, <i>Esc</i> to exit.
</li>
</ul>
<p>In scrollback/copy mode, you can:
</p>
<ul>
<li> <b>Navigate</b>
<ul>
<li> vi-style line/column movement: h, j, k, l
</li>
<li> page-based movement:
<ul>
<li> PgUp and PgDn often work
</li>
<li> C-u, C-d: half page up, down
</li>
<li> C-b, C-f: full page up, down
</li>
</ul>
</li>
<li> For more, see e.g. <a rel="nofollow" class="external autonumber" href="http://www.delorie.com/gnu/docs/screen/screen_77.html">[1]</a>
</li>
</ul>
</li>
</ul>
<ul>
<li> <b>Search</b>
<ul>
<li> using <tt>/</tt> (forward) and <tt>?</tt> (backward)
</li>
</ul>
</li>
</ul>
<h2><span class="mw-headline" id="Configuration">Configuration</span></h2>
<h3><span class="mw-headline" id="Line_drawing_and.2For_Unicode">Line drawing and/or Unicode</span></h3>
<p>Screen picks up on locale settings and should just work. If it doesn't, it usually means the locale settings do not handle what you want, or your terminal program is using some different interpretation.
</p><p><br />
Assuming you want to use UTF8 <span class="comment" style="color: #557744">(and unless you specifically <i>must</i> have something else, you want UTF8)</span>, you should generally check two things:
</p>
<ul>
<li> that (your account at) the server has an UTF-8 based locale (check whether <tt>LANG</tt> and/or <tt>LC_ALL</tt><em style="color:#aaa">(<a href="/index.php/Verify" title="Verify">verify</a>)</em>) are set this way. 
</li>
<li> that the terminal program interprets the server correctly. For example, PuTTY defaults to 8859-1 and not UTF8.
</li>
</ul>
<p><br />
If LANG nor LC_ALL does not mention utf8, you probably have to set up your system first; see <a href="/index.php/Localization,_internationalization#Linux_locale_setting" title="Localization, internationalization">Localization,_internationalization#Linux_locale_setting</a>
</p><p>Alternatively, you can also force UTF8 treatment throughout screen by starting screen with the <tt>-U</tt> option, but this isn't always ideal (it ignores the context of the system it runs in).
</p><p><br />
</p>
<h3><span class="mw-headline" id="A_bunch_of_configuration_possibles">A bunch of configuration possibles</span></h3>
<p>You can create <tt>~/.screenrc</tt> to have some settings, for example: 
</p>
<pre># hide the 'this is screen' message that appears when you start 
startup_message off

# allow more scrollback than 100
defscrolback 2000

</pre>
<p><br />
</p>
<pre># If you are primarily using remote text logins, you probably don't want 
# X programs assuming they can use DISPLAY, so clear it:
unsetenv DISPLAY
</pre>
<p><br />
</p>
<pre># remove some Ctrl-A &lt;key&gt; bindings that you only really use by mistake, 
#  e.g. lock screen, hardcopy, write termcap, perhaps others
bind ^x
bind h
bind .
</pre>
<p><br />
</p>
<h4><span class="mw-headline" id="Caption_and_hardstatus">Caption and hardstatus</span></h4>
<table align="center" style="background: #f5f9e0; border: 1px solid #aaa; padding: .2em; margin-bottom: 3px; font-size: 95%; width: auto; page-break-before:avoid; border-radius: 0.25em .65em">
<tr>
<td style="padding-right: 4px; padding-left: 4px;"> <b>This article/section is a <a href="/index.php/Help:Editing#Templates" title="Help:Editing">stub</a></b> &#x2014; probably a pile of half-sorted notes, is <b>not well-checked</b> so may have incorrect bits. <span class="comment" style="color: #557744">(Feel free to ignore, fix, or tell me)</span>
</td></tr></table>
<pre># always show caption, not only when using split screen 
# (I like seeing that I'm using screen, and what host I'm on)
caption always
caption always "%H |&#160;%&gt;%{kw}%?%-Lw%?%{wb}%n*%f&#160;%t%?(%u)%?%{kw}%?%+Lw%?%&lt;"
</pre>
<p>The funky caption line is to show the list of all windows, with the current one highlighted -- because by default it will show only the current window number and name. Example result:<br style="clear:both" />
<a href="/index.php/File:Simple-screen-window-bar.png" class="image"><img alt="Simple-screen-window-bar.png" src="/images/0/00/Simple-screen-window-bar.png" width="462" height="36" /></a>
</p><p>You can do much funkier things here - see for example <a rel="nofollow" class="external text" href="https://launchpad.net/byobu/">byobu</a> (formerly screen-profiles).
</p><p><br />
</p><p><br />
</p>
<table align="center" style="background: #f5f9e0; border: 1px solid #aaa; padding: .2em; margin-bottom: 3px; font-size: 95%; width: auto; page-break-before:avoid; border-radius: 0.25em .65em">
<tr>
<td style="padding-right: 4px; padding-left: 4px;"> <b>This article/section is a <a href="/index.php/Help:Editing#Templates" title="Help:Editing">stub</a></b> &#x2014; probably a pile of half-sorted notes, is <b>not well-checked</b> so may have incorrect bits. <span class="comment" style="color: #557744">(Feel free to ignore, fix, or tell me)</span>
</td></tr></table>
<p>Copied examples that show the window list:
</p>
<pre># white bar, current window blue
caption always "%H |&#160;%&gt;%{kw}%?%-Lw%?%{wb}%n*%f&#160;%t%?(%u)%?%{kw}%?%+Lw%?%&lt;"

# transparent bar, current window inverse (subtler)
caption always "%&gt;%{wk}%?%-Lw%?%{bw}%n*%f&#160;%t%?(%u)%?%{wk}%?%+Lw%?%&lt;"
</pre>
<p><br />
</p><p><br />
</p>
<dl>
<dd> <b>hardstatus</b>
</dd>
</dl>
<p>The hardstatus is a slightly more complex subject. It's roughly a separate string that can be updated via terminal control codes. Your terminal/emulator has to support it, as well as allow setting it.
</p><p><br />
</p><p>You can tell various terminals and emulators (particularly graphical ones, e.g. PuTTY, the regular ones in *nices,) to show it.
For example, you can alter your <a href="/index.php/Termcap" title="Termcap" class="mw-redirect">termcap</a> with something like:
</p>
<pre># advertize hardstatus support to terminal 
#   and use escapes to put it in the window title
termcapinfo xterm 'hs:ts=\E]2;:fs=\007:ds=\E]2;\007'
termcapinfo rxvt  'hs:ts=\E]2;:fs=\007:ds=\E]2;\007'
</pre>
<p>This can be handy when screen opts to set the title to just 'screen'
</p><p><br />
You can tell what screen should do when hardstatus support is <i>not</i> advertised (via termcap), one of:
</p>
<pre>hardstatus ignore       # if not supported by terminal, don't show
hardstatus lastline     # reserve last line in terminal
hardstatus message      # use whatever screen's message mechanism currently is
</pre>
Prepending <div title="" style="display:inline; background-color: #eee; border-top:1px solid #ccc; border-bottom:1px solid #ccc"><tt>always</tt></div> to any of these (alwaysignore, alwayslastline, alwaysmessage) will force the option even if the terminal supports hardstatus. Just <tt>always</tt> seems to be shorthand for the always variant of the default (lastline?).
<p><br />
You can tell screen to set particular things in the hardstatus. For example:
</p>
<pre># basic message to the hardstatus
hardstatus on            # if off, hardstatus messages are printed on screen <em style="color:#aaa">(<a href="/index.php/Verify" title="Verify">verify</a>)</em>
hardstatus string "%H [%n%?:&#160;%t%?]&#160;%h"  
</pre>
<p><br />
The <tt>hardstatus string</tt> line tells screen how to use the hardsatus.
</p>
%h  refers to the stored hardstatus (settable via <div title="" style="display:inline; background-color: #eee; border-top:1px solid #ccc; border-bottom:1px solid #ccc"><tt>&quot;ESC]0;&lt;string&gt;^G&quot;</tt></div> or <div title="" style="display:inline; background-color: #eee; border-top:1px solid #ccc; border-bottom:1px solid #ccc"><tt>&quot;ESC_&lt;string&gt;ESC\&quot;</tt></div>)
<h4><span class="mw-headline" id="Titles_for_screen.27s_own_windows">Titles for screen's own windows</span></h4>
<p>While you can set these manually (Ctrl-A Shift-A).
</p><p>You can also set them via escapes, but the most convenient way for that to work is automatically.
</p><p>If you want to also show things like the current directory, the place you probably want to send those escapes from is the prompt string. 
</p><p>See e.g.
</p>
<ul>
<li> <a href="/index.php/Bash_and_profiles#Funky_things:_setting_the_screen_window.27s_title" title="Bash and profiles" class="mw-redirect">Bash_and_profiles#Funky_things:_setting_the_screen_window.27s_title</a>
</li>
<li> <a rel="nofollow" class="external free" href="http://aperiodic.net/screen/title_examples">http://aperiodic.net/screen/title_examples</a>
</li>
</ul>
<p><br />
</p>
<h2><span class="mw-headline" id="Warnings">Warnings</span></h2>
<h3><span class="mw-headline" id=".22Attaching_from_inside_of_screen.3F.22">"Attaching from inside of screen?"</span></h3>
<p>Note that if you see "Attaching from inside of screen?", you probably did a <tt>screen -rd</tt> (or so) from within screen.
</p><p>It says this in the screen you tried to do it from - so if you did a -rd or such, you'll only see it once you return to the screen. (which may be hard to see unless you use a caption-like thing to help you see when you're in a screen session)
</p><p><br />
In the case where you (implicitly or explicitly) referred to the screen you were in, in which case the net effect is that you will be disconnected (you'll see <tt>[remote detached]</tt>), and you will see the "Attaching from inside of screen?" message once you (re)connect to that screen.
</p><p><br />
</p><p><br />
</p>
<h2><span class="mw-headline" id="Semi-sorted_2">Semi-sorted</span></h2>
<h3><span class="mw-headline" id="Flow_control">Flow control</span></h3>
<p>Particularly emacs users might accidentally trigger flow control, since Ctrl-S is stop (Ctrl-Q is continue).
</p>
Can be enabled/disabled with <i>Ctrl-a f</i>. If that solves your problem, you can disable it for all new sessions via screen config: <div title="" style="display:inline; background-color: #eee; border-top:1px solid #ccc; border-bottom:1px solid #ccc"><tt>flow off</tt></div> and/or <div title="" style="display:inline; background-color: #eee; border-top:1px solid #ccc; border-bottom:1px solid #ccc"><tt>defflow off</tt></div>
<p><br />
</p>
<h3><span class="mw-headline" id="screen_and_X_tunneling">screen and X tunneling</span></h3>
<p>Screen will mess with SSH tunneling of X. 
</p><p>Once you reconnect to screen it will contain the DISPLAY inherited from the shell you started screen from, which will likely result in a:
</p>
<pre>cannot open display
</pre>
<p><br />
The SSH client <i>did</i> set the new X tunnel in the connecting shell's DISPLAY, of course, 
so you'll have to update it manually. 
Basically:
</p>
<pre># after connecting to the host, before reconnecting to screen, find the new SSH connection's DISPLAY value:
user@host:~ $ echo $DISPLAY
localhost:12.0

# connect to the screen and in the relevant shell(s) do something like:
export DISPLAY="localhost:12.0"
</pre>
<p><br />
TODO: 
</p>
<ul>
<li> figure out whether there is any more automated way to do this.
</li>
<li> tmux will try to do this automatically 
</li>
</ul>
<h3><span class="mw-headline" id=".22Cannot_open_your_terminal_.E2.80.98.2Fdev.2Fpts.2Fx.E2.80.99_.E2.80.93_please_check..22">"Cannot open your terminal ‘/dev/pts/x’ – please check."</span></h3>
Probably means you used <div title="" style="display:inline; background-color: #eee; border-top:1px solid #ccc; border-bottom:1px solid #ccc"><tt>su</tt></div> to change users.
<p><br />
The problem is that the permissions on that pseudoterminal do not include you (even if you're root<em style="color:#aaa">(<a href="/index.php/Verify" title="Verify">verify</a>)</em>).
</p>
An <div title="" style="display:inline; background-color: #eee; border-top:1px solid #ccc; border-bottom:1px solid #ccc"><tt>ls -l /dev/pts</tt></div> will probably show something like:
<pre>crw--w---- 1 myusername tty 136, 6 Apr 12 13:16 /dev/pts/6
</pre>
<p><br />
To work around this, you can do:
</p>
<pre>chmod a+rw /dev/pts/6
</pre>
<p>It's insecure, but useful enough for, say, an admin checking up on screens before rebooting.
</p><p><br />
</p><p><br />
</p><p>If you su'd to a user you want to actively use for a while, you may like workarounds:
</p>
<ul>
<li> use tmux instead of screen&#160;:)
</li>
<li> avoid su, by logging in or <tt>ssh</tt>ing to the user directly (only if you know the password)
</li>
<li> use <div title="" style="display:inline; background-color: #eee; border-top:1px solid #ccc; border-bottom:1px solid #ccc"><tt>script /dev/null</tt></div> - it's a weird fix, but it works. See <a rel="nofollow" class="external free" href="http://serverfault.com/questions/116775/sudo-as-different-user-and-running-screen/116830#116830">http://serverfault.com/questions/116775/sudo-as-different-user-and-running-screen/116830#116830</a>
</li>
</ul>
<h2><span class="mw-headline" id="See_also">See also</span></h2>
<ul>
<li> the man page (an online version <a rel="nofollow" class="external text" href="http://www.mediacollege.com/cgi-bin/man/page.cgi?topic=screen">here</a>) 
</li>
<li> the user manual (like <a rel="nofollow" class="external text" href="http://www.delorie.com/gnu/docs/screen/screen_toc.html">here</a>).
</li>
</ul>
<ul>
<li> <a rel="nofollow" class="external free" href="http://hyperpolyglot.org/multiplexers">http://hyperpolyglot.org/multiplexers</a>
</li>
</ul>
<p><br />
</p><p><br />
</p>