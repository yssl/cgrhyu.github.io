---
layout: post
nav-menu: false
show_tile: false
---

<!-- One -->
<section id="one">
	<div class="inner">
		<span class="image left"><img src="../assets/people/yoonsang-lee/yoonsang-lee.jpg" alt="" /></span>

<p/>
<h2>Yoonsang Lee</h2>

<p/>
Associate Professor

<p/>
<a target="_blank" rel="noopener noreferrer" href="http://cs.hanyang.ac.kr/">Department Of Computer Science</a>
<br/>
<a target="_blank" rel="noopener noreferrer" href="https://www.hanyang.ac.kr/">Hanyang University</a>

<p/>
yoonsanglee@hanyang.ac.kr 

	</div>
</section>

I am an associate professor in the [Department Of Computer Science](http://cs.hanyang.ac.kr/) at [Hanyang University](https://www.hanyang.ac.kr/).

From 2016-2017. I was an assistant professor at School of Software of Kwangwoon University in Seoul, Korea. Before my academic career, I worked for Software Center (SWC) of Samsung Electronics in 2014-2015 as a senior engineer, and participated in the development of Tizen OS. I received my Ph.D. degree in computer science from Seoul National University in 2014 and B.S. degree in mechanical and aerospace engineering from Seoul National University in 2007.

[CV](https://gitcgr.hanyang.ac.kr/people/yoonsang-lee/CV_Yoonsang_Lee.pdf)

## Research Interests
I've been interested in a wide range of topics about various types of movements and their underlying mechanisms, in from virtual environment to real-world.
<!--In addition, computational design using 3d printers draws my interest these days.-->

**Learning control policies for virtual characters / physical robots**  
Although character control technology has made great strides in recent years using deep reinforcement learning, we've never seen a game with fully simulated characters.
Even state-of-art controllers cannot deal with every situation a character might meet and are not enoughly robust to be employed by such real-time interactive commercial products. I believe there is much room for improvement of those techniques.

From global IT companies to general public, robots are getting more attention these days. Among various robots, I have a major interest in humanoid robots, as they are human-friendly and can use human tools. Based on my experience on controllers in virtual world, I'm doing research on the learning of control policies for real-world robots with a focus on the naturalness of motion that can be related to efficiency and safety.

**Generative models for human motion synthesis**  
With the rapid development of deep learning technology, human motion synthesis is also advancing to an unprecedented level. 
Beyond the more natural, responsive, and easily controlled single-person character motion synthesis, which is the traditional goal of character animation studies, I'm trying to develop techniques that go beyond the existing results in various aspects such as the number of characters, the realism of the movements, and the intelligent aspects of the character movements.

**Simulating human body / movement mechanisms**  
Recent progress of simulation / control techniques allows us to further understand humans. For example, we can simulate human walking with musculoskeletal system and estimate importance of each muscle. This approach can be valuable for relevant areas such as biomechanics or medical field. More understanding of humans also allows us to enhance movements of virtual characters or humanoid robots.


## [Publications](../2-publications.html)
## [Courses](../3-courses.html)

## Talks
<style>
  .talk-item { padding: 0.8em 0; border-top: 1px solid #eeeeee; }
  .talk-item:first-child { padding-top: 0; border-top: none; }
  .talk-item:last-child { border-bottom: 1px solid #eeeeee; }
  #talk-list { margin-bottom: 3em; }
</style>
<div id="pub-list-contents"><div id="talk-list"></div></div>
<script src="../talks.js"></script>
<script>
(function () {
  var html = '';
  for (var i = 0; i < talks.length; i++) {
    var t = talks[i];
    html += '<div class="talk-item">';
    html += '<b>' + t.title + '</b><br/>';
    html += t.conference_journal_full + '<br/>';
    if (t.links && t.links.length > 0) {
      html += '<div class="link-buttons">';
      for (var j = 0; j < t.links.length; j++) {
        var key = Object.keys(t.links[j])[0];
        var url = t.links[j][key];
        var icon = key.indexOf('Slides') === 0 ? 'fa fa-file-pdf-o' : 'fa fa-file-text-o';
        html += '<a href="' + url + '" rel="noopener noreferrer" target="_blank" class="button icon">'
              + '<span class="' + icon + '"></span><span>' + key + '</span></a>';
      }
      html += '</div>';
    }
    html += '</div>';
  }
  document.getElementById('talk-list').innerHTML = html;
})();
</script>


<!--
## Engineering Interests
Additionally, I'm interested in dealing with practical engineering problems with which one can easily face in development process in IT industries. I'd like to call some of them as my "engineering interests".

**Development & management for libraries**  
Writing code for libraries for products is a totally different task from writing code for research. The code should be much more robust, handle all of the exceptional cases, and have enough test code. Public APIs should be carefully selected, since one should always consider backward compatibility on source and binary level once the API is opened.

**Super-easy application development**  
The competitiveness of a platform is directly related to how many apps are available on it, how many developers are writing apps for it. I'm interested in developing the easiest application development process / environment in which even a novice user can make a commercial-level apps.

**Effective co-working through network**  
The world is getting more and more connected, and it's also true for development processes. We're facing more and more chances to work with co-workers at different locations on the earth. I'm interested in how to maximize such co-working effectiveness using cooperative development tools such as git or gerrit.

**Scripting to remove unnecessary repetitive work**  
Focusing on their key competitiveness is always important for every person and company. But there usually are repetitive tasks that spend our time instead of focusing on key factors. With several years of intensive experiences of Python script language, I'm always trying to remove such tasks by writing scripts.
-->

## Open Source Projects

### Personal Projects

*Vim Plug-ins*  
- [QFEnter](https://github.com/yssl/QFEnter): Open a Quickfix item in a selected window.
- [VIntSearch](https://github.com/yssl/VIntSearch): Integrated interface across various types of searches for Vim.
- [AutoCWD.vim](https://github.com/yssl/AutoCWD.vim): Auto current working directory update system for Vim.
- [TWcmd.vim](https://github.com/yssl/TWcmd.vim): Vim's wincmd-style extended tab / window moving commands.

*Automation Scripts*
- [SequentialLauncher](https://github.com/yssl/SequentialLauncher): Automates launches of any command line interface processes and logs all their output to a file.
- [PACERs](https://github.com/yssl/PACERs): Programming Assignments Compiling, Executing, and Reporting system

### Projects Participated
- [DALi](https://developer.tizen.org/development/guides/native-application/user-interface/dali): Samsung’s home-grown, open-source & cross-platform 3D UI framework. Based on OpenGL ES and aims for rich and high-performance UI applications for embeded systems. A part of Tizen native API since Tizen 2.4. Currently hosted in the Tizen open-source repository server ([review.tizen.org](https://review.tizen.org))