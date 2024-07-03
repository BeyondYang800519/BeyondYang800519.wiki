{% extends "layout.html" %}

{% block title %}Home{% endblock %}
{% block lead %}<b>Welcome to iGEM 2023!</b> Your team has been approved and you are ready to start the iGEM season!{% endblock %}

{% block cover %}
<div class = "container">
	<div class = "cover-content">
		<div class = "cover-header-wrap"><h1 class = "text-grad-logo">CyanoScent<div class = "underline"></div></h1></div>
		<img src = "https://static.igem.wiki/teams/4880/wiki/project-stock/flask.png">
	</div>
</div>
{% endblock %}

{% block page_content %}
</div>
<style>
	header{
		display: none;
	}
	.cover-content{
		pointer-events: auto;
	}
	.navbar hr{
		display: none;
	}
	#container-all{
		position: relative;
	}
	#container-all .container{
		margin: 0;
		padding: 0;
	}
</style>
<div class = "home-wrap" style = "height: 500px">
	<div class = "p1 full-black"></div>
	<img class = "full-bkg" src = "https://static.igem.wiki/teams/4880/wiki/home/stress.png">

	<div class = "home-text">
		In our modern, highly competitive society, <span class = "s-g1"><span class = "highlight"></span>stress</span> has become a serious psychological issue, wearing down our physical and mental health (especially among adolescents). 
	</div>
</div>
<!-- <hr class = "divide">-->
<div class = "home-wrap" style = "height: 600px">
	<div class = "p2 full-black"></div>
	<img class = "full-bkg" src = "https://static.igem.wiki/teams/4880/wiki/home/aromatherapy.jpeg">

	<div class = "home-text">
		<span class = "s-g3"><span class = "highlight"></span>Aromatherapy</span>, treatment through the use of fragrances, has the upper hand compared with traditional stress-relief methods - it being not only effective, but also accessibile and non-intrusive. 
	</div>
</div>
<!-- <hr class = "divide">-->
<div class = "home-wrap" style = "height: 500px">
	<div class = "p3 full-black"></div>
	<img class = "full-bkg" src = "https://static.igem.wiki/teams/4880/wiki/home/environment.jpg">

	<div class = "home-text">
		However, the current production methods of fragrances, chemical synthesis and natural extraction, can be harmful to both the environment and humanity.
	</div>
</div>
<!-- <hr class = "divide">-->
<div class = "home-wrap" style = "height: 400px">
	<div class = "p4 full-black"></div>
	<img class = "full-bkg" src = "https://static.igem.wiki/teams/4880/wiki/home/group.png" style = "margin-top: -300px;">

	<div class = "home-text">
		Perhaps a solution can be found with <span class = "s-b"><span class = "highlight"></span>synthetic biology</span>...?
	</div>
</div>
<!-- <hr class = "divide">-->
<div class = "home-wrap" style = "height: 600px">
	<div class = "p5 full-black"></div>
	<img class = "full-bkg" src = "https://static.igem.wiki/teams/4880/wiki/home/petri.png" style = "margin-top: -200px">

	<div class = "home-text">
		<span class = "s- text-grad-logo" style = "text-shadow: none;">CyanoScent</span> strives to use synthetic biology to alleviate stress among students and a broader audience, while providing an alternate, more eco-friendly path to fragrance production.
	</div>
</div>
<!-- <hr class = "divide">-->
<div class = "home-wrap" style = "height: 700px">
	<div class = "p6 full-black"></div>
	<img class = "full-bkg" src = "https://static.igem.wiki/teams/4880/wiki/home/green.jpg" style = "margin-top: -200px">

	<div class = "home-text">
		We accomplish this by transferring genes found in natural scent-producing species into cyanobacteria, creating a <span class = "s-g2"><span class = "highlight"></span>cellular factory</span> that uses essentially only carbon dioxide to produce those same fragrances.
	</div>
</div>
<div class = "home-wrap" style = "height: 750px">
	<div class = "p7 full-black"></div>
	<img class = "full-bkg" src = "https://static.igem.wiki/teams/4880/wiki/home/sz.jpg">
	<div class = "home-text wow-special">
		See how our project changes the world:
		<div class = "clearfix"><br>
			<div class = "four-buttons">
				<a href = "https://2023.igem.wiki/basis-china/description"><div class = "button">
					<h2 style = "color: var(--logo-blue)">Description<div class = "underline"></div></h2>
					<p>An overview of how we picked our project, what we achieved, and why it matters.</p>
				</div></a>
			</div>
			<div class = "four-buttons">
				<a href = "https://2023.igem.wiki/basis-china/parts"><div class = "button">
					<h2 style = "color: var(--logo-green1)">Parts<div class = "underline"></div></h2>
					<p>How we contributed to the world of professional synthetic biology.</p>
				</div></a>
			</div>
			<div class = "four-buttons">
				<a href = "https://2023.igem.wiki/basis-china/safety"><div class = "button">
					<h2 style = "color: var(--logo-green1)">Safety<div class = "underline"></div></h2>
					<p>What we did to ensure our project achieves the intended benefit.</p>
				</div></a>
			</div>
			<div class = "four-buttons">
				<a href = "https://2023.igem.wiki/basis-china/human-practices"><div class = "button button-a">
					<h2 style = "color: var(--logo-green3)">Human Practices<div class = "underline"></div></h2>
					<p>Why our project matters in the world, how we brought our science to our community.</p>
				</div></a>
			</div>
		</div>
	</div>
	<style>
		.wow-special{
			width: 90%;
			padding: 10px 100px !important;
		}
		.wow-special a{
			text-decoration: none;
		}
		.four-buttons{
			width: 25%;
			float: left;
			padding: 5px;
			height: 100%;

		}
		.button{
			background: linear-gradient(135deg, rgba(242,242,242,.3),rgba(234,234,234,.2));
			padding: 20px;
			border-radius: 10px;
			border: 2px solid #F2F2F2;
			text-decoration: none;
			transition: .5s ease;
		}
		.button:hover{
			color: #FFF;
			box-shadow: 0px 0px 5px 3px rgba(255,255,255,.7);
		}
		.four-buttons .button h2{
			font-size: 1.75rem;
			margin:0;
		}
		.four-buttons .button p{
			font-weight: normal;
			font-size: 1.5rem;
			color: #FFF;
		}

		h2 .underline{
			height: 2px;
			width: 0;
			background: #FFF;
			transition: .5s ease;
		}
		h2:hover .underline{
			background: #FFF;
			width: 100%;
		}
		@media only screen and (max-width: 880px){
			.clearfix{
				/* display: none; */
			}
			.home-wrap{
				height: auto !important;
			}
			.home-text{
				width: 100%;
				text-align: left;
				padding: 0px 10px !important;
			}
			.four-buttons{
				width: 100%;
				height: 25%;
			}
		}
	</style>
	<div class = "home-text">
	</div>
</div>
<iframe style = "margin-bottom: -10px;" title="BASIS-China: Waving goodbye (2023) [English]" width="100%" height="600px" src="https://video.igem.org/videos/embed/10f854d4-9926-4517-8b2f-8748317b3e2e" frameborder="0" allowfullscreen="" sandbox="allow-same-origin allow-scripts allow-popups"></iframe>
<!-- <div class="row">
	<div class="col">
		<h2>Before you start, </h2>
		<hr>
		<p>Please read the following pages:</p>
		<ul>
			<li><a href="https://competition.igem.org/deliverables/team-wiki" target="_blank">Wiki Requirements page</a></li>
			<li><a href="https://competition.igem.org/judging/pages-for-awards" target="_blank">Standard URL Pages for Awards</a></li>
		</ul>
	</div>
</div>
<div class="row mt-4">
	<div class="col">
		<h2>Styling your wiki</h2>
		<hr>
		<p>Feel free to customize the page styling according to your preferences, or you can simply leave the style as it is. It's wise to focus on a clear content first, and on a clean design later.</p>
		<p>Be cautious with the size of the assets like images, videos, and more into your wiki. Large file sizes can hinder the presentation of wikis due to slow internet connections. Remember to compress large files before uploading them to iGEM servers.</p>
		<p>This default wiki meets the requirements, enhances navigability, and provides a user-friendly experience for visitors. You should not feel obliged to go beyond the provided styling.</p>
	</div>
</div>
<div class="row mt-4">
	<div class="col-lg-8">
		<h2>Tips</h2>
		<hr>
		<p>This wiki will be your team's first interaction with the rest of the world, so here are a few tips to help you get started:</p>
		<ul>
			<li>State your accomplishments! Tell people what you have achieved from the start.</li>
			<li>Be clear about what you are doing and how you plan to do this.</li>
			<li>You have a global audience! Consider the different backgrounds that your users come from.</li>
			<li>Make sure information is easy to find; nothing should be more than 3 clicks away.</li>
			<li>Avoid using very small fonts and low contrast colors; information should be easy to read.</li>
			<li>Start documenting your project as early as possible; don't leave anything to the last minute before the Wiki Freeze. For a complete list of deadlines visit the <a href="https://competition.igem.org/calendar" target="_blank">iGEM Competition calendar</a></li>
			<li>Have lots of fun!</li>
		</ul>
	</div>
	<div class="col-lg-4">
		<h2>Inspiration</h2>
		<hr>
		<p>You can also view other team wikis for inspiration! Here are some examples:</p>
		<ul>
			<li><a href="https://2022.igem.wiki/dtu-denmark">2022 DTU-Denmark</a></li>
			<li><a href="https://2022.igem.wiki/virginia">2022 Virginia</a></li>
			<li><a href="https://2022.igem.wiki/crete">2022 Crete</a></li>
			<li><a href="https://2022.igem.wiki/estonia-tuit">2022 Estonia_TUIT</a></li>
			<li><a href="https://2022.igem.wiki/ashesighana">2022 AshesiGhana</a></li>
			<li><a href="https://2021.igem.org/Team:SDU-Denmark">2021 SDU-Denmark</a></li>
			<li><a href="https://2020.igem.org/Team:XMU-China">2020 XMU China </a></li>
			<li><a href="https://2020.igem.org/Team:TAS_Taipei">2020 TAS Taipei </a></li>
		</ul>
	</div>
</div> -->

{% endblock %}
