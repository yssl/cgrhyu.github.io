---
layout: landing
title: Publications
image: assets/home/publications.jpg
nav-menu: true
banner_style: style2
---


<style>
  .pub-item {
    padding: 1.0em 0;
    border-top: 1px solid #eeeeee;
  }
  .pub-year {
    padding: 2.0em 0 0.3em;
  }
  .pub-year h3 {
    margin: 0;
  }
</style>


<section id="one">
<div class="inner">

<!-- <div class="row">
<!-- <b><a href="7-talks.html">Talks</a></b> -->
<!--<b><a href="6-showcase-pblprojs.html">Showcase - PBL Projects</a></b>-->
<!-- </div> -->

<!-- <div class="row">
<p/>
</div> -->


<div class="row">

<div class="3u 12u$(small)">
Field:
<select id="field_select" onChange="onSelect()">
  <option value='all'>ALL</option>
  <option value='CG'>Computer Graphics</option>
  <option value='Robotics'>Robotics</option>
  <option value='CV'>Computer Vision</option>
  <option value='XR'>XR &amp; HCI</option>
</select>
</div>

<div class="3u 12u$(small)">
Type:
<select id="type_select" onChange="onSelect()">
  <option value='all'>ALL</option>
  <option value='paper'>Full Paper</option>
  <option value='short_paper'>Short Paper</option>
  <option value='poster'>Poster</option>
  <option value='extended_abstract'>Extended Abstract</option>
  <!--<option value='talk'>Talk</option>-->
</select>
</div>

<div class="4u 12u$(small)" style="height:1px">
</div>

<div class="2u 12u$(small)">
Scope:
<select id="lang_select" onChange="onSelect()">
  <option value='eng'>International</option>
  <option value='kor'>Domestic (Korea)</option>
</select>
</div>

</div>

<p/>

<div id="pub-list-contents" class="row">

<script>
// https://stackoverflow.com/questions/610406/javascript-equivalent-to-printf-string-format
// First, checks if it isn't implemented yet.
if (!String.prototype.format) {
  String.prototype.format = function() {
    var args = arguments;
    return this.replace(/{(\d+)}/g, function(match, number) { 
      return typeof args[number] != 'undefined'
        ? args[number]
        : match
      ;
    });
  };
}

function dynamicallyLoadScript(url) {
    var script = document.createElement("script");  // create a script DOM node
    script.src = url;  // set its src to the provided URL

    document.head.appendChild(script);  // add it to the end of the head section of the page (could change 'head' to 'body' to add it to the end of the body section instead)
}

dynamicallyLoadScript('publications-eng.js');
dynamicallyLoadScript('publications-kor.js');

function onSelect() {
	var field_select = document.getElementById("field_select");
	var field = field_select.options[field_select.selectedIndex].value;

	var type_select = document.getElementById("type_select");
	var type = type_select.options[type_select.selectedIndex].value;

	var lang_select = document.getElementById("lang_select");
	var lang = lang_select.options[lang_select.selectedIndex].value;

	if(lang=='eng')
		var publications = publications_eng;
	else
		var publications = publications_kor;

	var contents_code = '';
	var last_year = null;
	for(var i = 0; i < publications.length; i++) 
	{
		var pub = publications[i];
		var show = false;

		if(field=='all')
			show = true;
		else
			show = ('fields' in pub) && pub.fields.includes(field);

		if(show)
		{
			if(type=='paper' && (pub.type=='paper'))
				show = true;
			else if(type=='short_paper' && (pub.type=='short_paper'))
				show = true;
			else if(type=='poster' && (pub.type=='poster'))
				show = true;
			else if(type=='extended_abstract' && (pub.type=='extended_abstract'))
				show = true;
			else if(type=='talk' && (pub.type=='talk'))
				show = true;
			else if(type=='all')
				show = true;
			else
				show = false;
		}

		if(show)
		{
			// year heading
			if(pub.year != last_year)
			{
				contents_code += '<div class="12u 12u$(small) pub-year"><h3>{0}</h3></div>'.format(pub.year);
				last_year = pub.year;
			}

			contents_code += '<div class="12u 12u$(small) pub-item">';

			// right (horizontal) & top (vertical) alignment
			contents_code += '<span class="image left"><img src={0} style="width: 220px; height: 124px; object-fit:contain; object-position: 100% 0%" alt="" /></span>'.format(pub.representative_img);

			if('project_page' in pub)
				contents_code += '<b><a href={0} rel="noopener noreferrer" target="_blank">{1}</a></b><br/>'.format(pub.project_page, pub.title);
			else
				contents_code += '<b>{0}</b><br/>'.format(pub.title);

			contents_code += '{0}<br/>'.format(pub.authors);
			contents_code += '{0}<br/>'.format(pub.conference_journal_full);

  			// 🔹 links 리스트를 버튼으로 렌더링
  			if ('links' in pub && pub.links.length > 0)
  			{
  				contents_code += '<div class="link-buttons">';
  				for (let i = 0; i < pub.links.length; i++) {
  					const item = pub.links[i];
  					const key = Object.keys(item)[0];
  					const url = item[key];
  
  					// 버튼 아이콘 결정
  					let icon_class = '';
  					if (key === 'Publisher') icon_class = 'ai ai-doi';
  					else if (key === 'arXiv') icon_class = 'ai ai-arxiv';
  					else if (key === 'Video') icon_class = 'fa fa-youtube-play';
  					else if (key === 'Slides (PDF)') icon_class = 'fa fa-file-pdf-o';
  					else if (key === 'Slides (PPTX)') icon_class = 'fa fa-file-powerpoint-o';
  					else if (key === 'Code') icon_class = 'fa fa-github';
  					else if (key === 'Preprint') icon_class = 'fa fa-file-text-o';
  					else icon_class = 'fa fa-link'; // 기본 아이콘
  
					// 🔸 url이 비어있으면 클릭 불가 (disabled 스타일 적용)
					if (url && url.trim() !== '') {
						contents_code += `
						  <a href="${url}" rel="noopener noreferrer" target="_blank" class="button icon">
							<span class="${icon_class}"></span>
							<span>${key}</span>
						  </a>
						`;
					} else {
						contents_code += `
						  <a class="button icon disabled" title="Unavailable">
							<span class="${icon_class}"></span>
							<span>${key}</span>
						  </a>
						`;
					}
  				}
  				contents_code += '</div>';
  			}
  
			// legacy code for legacy additional info data
			if('additional' in pub)
				contents_code += '{0}<br/>'.format(pub.additional);
			contents_code += '</div>';
		}
	}

	var contents = document.getElementById("pub-list-contents");
	contents.innerHTML = contents_code;
}

// set default value and trigger onchange event when window is loaded
window.onload = function () {
	var field_select = document.getElementById("field_select");
	field_select.value = 'all';
	field_select.onchange();

	var type_select = document.getElementById("type_select");
	type_select.value = 'all';
	type_select.onchange();

	var lang_select = document.getElementById("lang_select");
	lang_select.value = 'eng';
	lang_select.onchange();

}

</script>

</div>
</div>
</section>


<!--<section id="one">-->
<!--<div class="inner">-->
<!--<div class="row">-->

<!--<div class="12u 12u$(small)">-->
<!--<span class="image left"><img src="assets/publications/2018-iguana-ctrl.jpg" style="max-width: 220px; height: auto; " alt="" /></span>-->
<!--<b><a href="publications/2018-iguana-ctrl.html">Control of an Iguana Character Using Soft-Body Simulation</a></b><br/>-->
<!--Taesoo Kwon, Hoimin Kim, Yoonsang Lee<br/>-->
<!--IEEE Access, Volume 6 Issue 1, Dec 2018<br/>-->
<!--</div>-->

<!--</div>-->
<!--</div>-->
<!--</section>-->