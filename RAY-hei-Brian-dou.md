{% extends "layout.html" %}

{% block title %}Team{% endblock %}

{% block cover %}
<div data-depth="0.3" class = "img-bkg para-img"><img src = "https://static.igem.wiki/teams/4880/wiki/bkgs/team-2.png"></div>
<div data-depth="0.35" class = "img-bkg para-img" id = "subj"><img src = "https://static.igem.wiki/teams/4880/wiki/bkgs/team-1c.png"></div>
<div data-depth="0.5" class = "cover-content para-txt" id = "con">
	<div class = "cover-header-wrap"><h1 class = "text-grad-team">Team</h1></div>
</div>
{% endblock %}

{% block page_content %}
<script>
	var scene = document.getElementById('cover');
	var parallaxInstance = new Parallax(scene);
	$("con").style.top = "";
	$("subj").style.top = "12%";
	$("subj").style.left = "12%";
	$("subj").style.width = "75%";
</script>
<div class = "contents-wrap section-wrap clearfix">
	<a id = "lk1" href = "#lk1"><img src = "https://static.igem.wiki/teams/4880/wiki/project-stock/linker.svg" class = "linker"></a>
	<div class = "contents-aside">
		<div class = "contents-table">
			<ul>
				<li><a id = "l0" href = "#team-leaders"><div class = "contents-table-highlight"></div><div class = "square contents-table-bullet"></div><h5>Team Leaders</h5></a></li>
				<li><a id = "l1" href = "#section-leaders"><div class = "contents-table-highlight"></div><div class = "square contents-table-bullet"></div><h5>Section Leaders</h5></a></li>
				<li><a id = "l2" href = "#members"><div class = "contents-table-highlight"></div><div class = "square contents-table-bullet"></div><h5>Members</h5></a></li>
				<li><a id = "l3" href = "#instructors"><div class = "contents-table-highlight"></div><div class = "square contents-table-bullet"></div><h5>Instructors</h5></a></li>
			</ul>
		</div>
	</div>
	<div class = "contents-main">
		<div class = "timeline-wrap">
			<div class = "timeline-content">
				<h1 class = "text-grad-logo">Team BASIS-China 2023</h1>
				<p>We are a team comprised of 18 high school students from five different BASIS China schools and 8 dedicated instructors, each specializing in diverse areas of expertise. This is the first time that we have come together to collectively pursue a shared, thrilling goal. Our participation in the iGEM competition is an embarkment on an extraordinary journey, destined to create cherished memories that will last a lifetime.</p>
			</div>
			<div class = "timeline-content">
				<h2 id = "team-leaders"><b>Team Leaders ///</b></h2>
			</div>
			<div class = "timeline-content clearfix">
				<div class = "container-resp">
					<div class = "box-resp">
						<h3>Vivi Xia <span class = "tag tag-school">Lab B (Lead)</span></h3>
						<div class = "img"><img src = "https://static.igem.wiki/teams/4880/wiki/team/vivi-xia.jpg">
							<p>
								Hi! I'm Vivi Xia, currently a 10th grader at BASIS International School Park Lane Harbor. In the 2023 BASIS-CHINA iGEM team, I take on the role of student leader. I am mainly in charge of overall planning and coordination. This is my first time participating in iGEM. I am fascinated by the world of biology and would like to take this opportunity to explore the field of synthetic biology in more depth. Besides biology, I also have special interests in art, music, sports, and the study of languages. In my spare time, I love to spend time alone painting or playing cello, and out of the many sports I enjoy, my favorites are yoga and basketball. Lastly, I also enjoy studying different languages. I can speak Chinese, Spanish, and English fluently, a little German, and I'm also currently learning French. I look forward in working together with my teammates and hope that we can all enjoy and learn a lot from this special experience!
							</p>
						</div>
					</div>
				</div>
				<div class = "container-resp">
					<div class = "box-resp">
						<h3>Coco Li <span class = "tag tag-school">Lab A</span><span class = "tag">Wet Lab</span></h3>
						<div class = "img"><img src = "https://static.igem.wiki/teams/4880/wiki/team/coco-li.jpg">
							<p>
								I'm Coco Li from BBSZ. I love biology because it always fascinates me how complicated and beautiful life is. Synthetic biology is just another realm of applying that knowledge and using life as a tool. I also have a lot of other interests, like music, sports, art, traveling, watching tv, and playing video games. One of my favorites is probably music. I play a few musical instruments, including bass and guitar. I think going onto a stage with an instrument and performing is like going to a different world in which everyone can understand each other in the language of music. It's cool! I hope that through this iGEM journey, I can learn so much more about biology and teamwork and that kind of stuff. Let's go!
							</p>
						</div>
					</div>
				</div>
				<div class = "container-resp">
					<div class = "box-resp">
						<h3>Lucy Sheng <span class = "tag tag-school">Lab B</span><span class = "tag">Dry Lab</span></h3>
						<div class = "img"><img src = "https://static.igem.wiki/teams/4880/wiki/team/lucy-sheng.jpg">
							<p>
								Hello everybody! I am Lucy from BIPH. I am one of the vice leaders of our iGEM team, responsible for any dry-experiment-related stuff. Other than academics, I love to sleep in comfortable cushions, listen to all sorts of music, play bamboo flute and watch tv shows. The main reason of me participating in iGEM this year would be that I wish to gain some insight in the field of synthetic biology, with a broader goal of expanding my vision in biology.
							</p>
						</div>
					</div>
				</div>
			</div>
			<div class = "timeline-content">
				<h2 id = "section-leaders"><b>Section Leaders ///</b></h2>
			</div>
			<div class = "timeline-content clearfix">
				<div class = "container-resp">
					<div class = "box-resp">
						<h3>Aaron Wang <span class = "tag tag-school">Lab A</span><span class = "tag">Wiki</span></h3>
						<div class = "img"><img src = "https://static.igem.wiki/teams/4880/wiki/team/aaron-wang.jpg">
							<p>
								My name is Aaron Wang from BASIS International School Shenzhen. I believe in a chaotic universe, and what better way to bring order from chaos than to single-handedly manage the wiki, software, and modeling aspects of our project. (Yes, I can be blamed for essentially all the code on this site.) I hope to study the physical universe in the future; and in this team I gained valuable practical experience in working scientifically and as a team member. Among my many interests is science fiction. 
							</p>
						</div>
					</div>
				</div>
				<div class = "container-resp">
					<div class = "box-resp">
						<h3>Cindy Tian <span class = "tag tag-school">Lab C</span><span class = "tag">Art & Design</span></h3>
						<div class = "img"><img src = "https://static.igem.wiki/teams/4880/wiki/team/cindy-tian.jpg">
							<p>
								Hi, I'm Cindy, 14, 10th grade. I engage in almost every expirment that take place in the history of this team before we started our promotion video even though I am the leader of the Design group. But also, I am the co-director of our Promotion Video, the leading and only standing photographer, and pro bably a co-director of the up coming Presentation Video. My interest is wide, too wide, proven by the footprints I left everywhere on the record of this team.
							</p>
						</div>
					</div>
				</div>
				<div class = "container-resp">
					<div class = "box-resp">
						<h3>Ella Meng <span class = "tag tag-school">Lab B</span><span class = "tag">Human Practice</span></h3>
						<div class = "img"><img src = "https://static.igem.wiki/teams/4880/wiki/team/ella-meng.jpg">
							<p>
								Hello, my name is Ella, a student at BASIS International School Park Lane Harbor. In our IGEM team, I'm the team leader of the group HP. IGEM encourages our creativity and sense of responsibility. In this teamwork process, all students, including me, can learn a lot from others so that everyone can improve.
							</p>
						</div>
					</div>
				</div>
				<div class = "container-resp">
					<div class = "box-resp">
						<h3>Max Xu <span class = "tag tag-school">Lab C</span><span class = "tag">Marketing</span></h3>
						<div class = "img"><img src = "https://static.igem.wiki/teams/4880/wiki/team/max-xu.jpg">
							<p>
								Hello everyone, I am Max from BASIS Parklane Harbour, and I am also the leader of the publicizing team in the BASIS iGEM team. I usually like to sing and play badminton, and of course, I also like to talk. It is a great pleasure to participate in this competition, and I hope our team can achieve good results in this competition.
							</p>
						</div>
					</div>
				</div>
				<div class = "container-resp">
					<div class = "box-resp">
						<h3>Phoebe Liang <span class = "tag tag-school">Lab B</span><span class = "tag">Presentation</span></h3>
						<div class = "img"><img src = "https://static.igem.wiki/teams/4880/wiki/team/phoebe-liang.jpg">
							<p>
								Hi! I'm Phoebe Liang, a 10th grader from BASIS Bilingual School. In the 2023 BASIS-CHINA iGEM team, I take on the role of leader of the presentation team. This is my first year participating in iGEM and I am mainly engaging in HP and Lab. I am looking forward to learning more about synthetic biology, as well as my communication and cooperation skills through this project. I hope to bring something to iGEM and learn something from it.
							</p>
						</div>
					</div>
				</div>
			</div>			
			<div class = "timeline-content">
				<h2 id = "members"><b>Members ///</b></h2>
			</div>
			<div class = "timeline-content clearfix">
				<div class = "container-resp">
					<div class = "box-resp">
						<h3>Albert Jiang <span class = "tag tag-school">Lab C (Lead)</span><span class = "tag">Wet Lab</span></h3>
						<div class = "img"><img src = "https://static.igem.wiki/teams/4880/wiki/team/albert-jiang.jpg">
							<p>
								My name is Albert, I  am currently enrolled BASIS Shenzhen as a 10th grade student. I have been interested in IGEM and Biology since 7th grade and look forward to doing my best for this team and community in my position as leader for Lab group C!
							</p>
						</div>
					</div>
				</div>
				<div class = "container-resp">
					<div class = "box-resp">
						<h3>Duke Song <span class = "tag tag-school">Lab C</span><span class = "tag">Marketing</span></h3>
						<div class = "img"><img src = "https://static.igem.wiki/teams/4880/wiki/team/duke-song.jpg">
							<p>
								My name is Duke, and I am a member of both the third experiment group and the publicity team. My school is the BASIS Park Lane Harbour International School, and I like biology-related courses, such as the dissection course I signed up for before, which I think is very interesting. My hobbies outside of school include playing the piano and basketball.
							</p>
						</div>
					</div>
				</div>
				<div class = "container-resp">
					<div class = "box-resp">
						<h3>Felix Cheng <span class = "tag tag-school">Lab A</span><span class = "tag">Human Practice</span></h3>
						<div class = "img"><img src = "https://static.igem.wiki/teams/4880/wiki/team/felix-cheng.jpg">
							<p>
								Hi there, I am Felix Cheng from BASIS-China iGEM Teams 2023, a current 11th grader at BIPH. Biology is always my favorite subject for my four years in this school, it is my honor to have the chance to participate in this universal grand celebration of biology. iGEM provides me the chance to embrace my biology knowledge and apply it to the improvement of our human society, most importantly, to first experience the life of a scientist, to accomplish my dream. And again, I sincerely thank my teams and leading teachers for leading me to iGEM, where I find my future and true self.
							</p>
						</div>
					</div>
				</div>
				<div class = "container-resp">
					<div class = "box-resp">
						<h3>Felix Wu <span class = "tag tag-school">Lab A</span><span class = "tag">Human Practices</span></h3>
						<div class = "img"><img src = "https://static.igem.wiki/teams/4880/wiki/team/felix-wu.jpg">
							<p>
								My name is Felix Wu and this is my first year in iGEM. Being a Grade 11 high school student, I have studied at BASIS International School for more than four years and my favorite subtopic in our school is molecular biology. I am responsible for propaganda, some experiments, and speeches in our iGEM team. I hope to learn more knowledge from this iGEM competition.
							</p>
						</div>
					</div>
				</div>
				<div class = "container-resp">
					<div class = "box-resp">
						<h3>Helen Yu <span class = "tag tag-school">Home Lab</span><span class = "tag">Art & Design</span></h3>
						<div class = "img"><img src = "https://static.igem.wiki/teams/4880/wiki/team/helen-yu.jpg">
							<p>
								Hello, I am Helen Yu, a 10th grader at BASIS International school Hangzhou. I like music, so I often spend my extra time listening to songs. I attended iGEM because I like biology and chemistry, and this program involved both subjects. Another obvious reason is that this program can bring me many experiences and act as a lead to my research dream
							</p>
						</div>
					</div>
				</div>
				<div class = "container-resp">
					<div class = "box-resp">
						<h3>Jarita Wen <span class = "tag tag-school">Lab C</span><span class = "tag">Art & Desgn</span></h3>
						<div class = "img"><img src = "https://static.igem.wiki/teams/4880/wiki/team/jarita-wen.jpg">
							<p>
								I am Jarita Wen from BIPH. I am a member of IGEM and I involve in the wet experiments and art team. The reason I joined IGEM is I was interested in biology for a long time and I Inadvertently discovered the discipline of synthetic biology and want to learn more about it.
							</p>
						</div>
					</div>
				</div>
				<div class = "container-resp">
					<div class = "box-resp">
						<h3>Jeff Chen <span class = "tag tag-school">Home Lab</span><span class = "tag">Art & Design</span></h3>
						<div class = "img"><img src = "https://static.igem.wiki/teams/4880/wiki/team/jeff-chen.jpg">
							<p>
								My name is Jeff, and I studied at Hangzhou Basis for four years. I've achieved level 9 in Chinese painting and am now part of the design group for our Igem team, which is a very challenging and rewarding experience.
							</p>
						</div>
					</div>
				</div>
				<div class = "container-resp">
					<div class = "box-resp">
						<h3>Jerry Yan <span class = "tag tag-school">Lab A (Lead)</span><span class = "tag">Wet Lab</span></h3>
						<div class = "img"><img src = "https://static.igem.wiki/teams/4880/wiki/team/jerry-yan.jpg">
							<p>
								I am Jerry Yan, a 10th grade student at BASIS international school Shenzhen. To be honest, I am much of a stable person, I don't like changes to my life, which allows me to stick to things I like, such as biology! My main aspect of interest is botany and synthetic biology, which brings me to iGEM. Over the entire course of the project, I contributed to wet lab experiments and human practices. I seek to expand my insight of biology and expand knowledge in an aspect that was completely new to me before.
							</p>
						</div>
					</div>
				</div>
				<div class = "container-resp">
					<div class = "box-resp">
						<h3>Johnny Yi <span class = "tag tag-school">Lab B</span><span class = "tag">Wet Lab</span></h3>
						<div class = "img"><img src = "https://static.igem.wiki/teams/4880/wiki/team/johnny-yi.jpg">
							<p>
								Hi, I'm Johnny. I'm a 10th grader from BASIS International School Park Lane Harbour. I love playing soccer and listening to music. I've always loved studying Biology and this is my first year participating in the iGEM competition. My main roles in the team are modeling and wiki building. I'm having a great experience in iGEM this year and I look forward to making something truly fascinating!
							</p>
						</div>
					</div>
				</div>
				<div class = "container-resp">
					<div class = "box-resp">
						<h3>Memo Su <span class = "tag tag-school">Home Lab</span><span class = "tag">Marketing</span></h3>
						<div class = "img"><img src = "https://static.igem.wiki/teams/4880/wiki/team/memo-su.jpg">
							<p>
								I'm Memo, I'm from Guangzhou BASIS International School. I am 16 years old and my favorite subject is Biology (this is why I want to come to iGEM I have many hobbies, mostly sports). like kayak ball, basketball, and football are some of my favorite sports. Besides sports, in my spare time, I also play games (mobile games).
							</p>
						</div>
					</div>
				</div>
			</div>
			<div class = "timeline-content">
				<h2 id = "instructors"><b>Instructors ///</b></h2>
			</div>
			<div class = "timeline-content clearfix">
				<div class = "container-resp">
					<div class = "box-resp">
						<h3>Jie Pan <span class = "tag">PI</span></h3>
						<div class = "img"><img src = "https://static.igem.wiki/teams/4880/wiki/team/jie-pan.jpg">
							<p>
								Ms. Pan is the Primary PI of our team. She is in charge of the overall management of the team, including team coordination, activities management, fundraising, and communication with different school sectors.
							</p>
						</div>
					</div>
				</div>
				<div class = "container-resp">
					<div class = "box-resp">
						<h3>Boxuan Tu <span class = "tag">Secondary PI</span></h3>
						<div class = "img"><img src = "https://static.igem.wiki/teams/4880/wiki/team/boxuan-tu.jpg">
							<p>
								Mr. Tu is the secondary PI of our team who is responsible for the overall organization of the project. He held weekly meetings with the team to discuss their progress and offered help with relevant activities carried out along with the project.
							</p>
						</div>
					</div>
				</div>
				<div class = "container-resp">
					<div class = "box-resp">
						<h3>Peiyao Cheng <span class = "tag">Secondary PI</span></h3>
						<div class = "img"><img src = "https://static.igem.wiki/teams/4880/wiki/team/peiyao-cheng.jpg">
							<p>
								Ms. Peiyao is also the secondary PI of the team. She is the school Lab teacher. Her main research area was the Influences of spectrum on cell growth and oxygen evolution of algae. She is helping us with lab training, lab management, bioreactor design, and activity support
							</p>
						</div>
					</div>
				</div>
				<div class = "container-resp">
					<div class = "box-resp">
						<h3>Zixi Chen <span class = "tag">Instructor</span></h3>
						<div class = "img"><img src = "https://static.igem.wiki/teams/4880/wiki/team/zixi-chen.jpg">
							<p>
								Dr. Zixi is responsible for directing experiments throughout the team’s project. He introduced the team to the fundamental concepts of synthetic biology and enabled the project to proceed. He provided support on literature reviewing, experiment design, and content review.
							</p>
						</div>
					</div>
				</div>
				<div class = "container-resp">
					<div class = "box-resp">
						<h3>Jiangxin Wang  <span class = "tag">Advisor</span></h3>
						<div class = "img"><img src = "https://static.igem.wiki/teams/4880/wiki/team/jiangxin-wang.jpg">
							<p>
								Dr. Wang is the advisor of our team. He is a professor specializing in microalgae. He provided key support with the project design, bioreactor construction, and content review.
							</p>
						</div>
					</div>
				</div>
				<div class = "container-resp">
					<div class = "box-resp">
						<h3>Weizhao Chen <span class = "tag">Advisor</span></h3>
						<div class = "img"><img src = "https://static.igem.wiki/teams/4880/wiki/team/weizhao-chen.jpg">
							<p>
								Dr. Chen is also the advisor of our team. He had a rich knowledge of leading iGEM teams, he helped with planning the project. He offered help with possible directions for the project design and guided the activity execution, as well as the final content review.
							</p>
						</div>
					</div>
				</div>
				<div class = "container-resp">
					<div class = "box-resp">
						<h3>Jingwen Huang  <span class = "tag">Advisor</span></h3>
						<div class = "img"><img src = "https://static.igem.wiki/teams/4880/wiki/team/jingwen-huang2.jpg">
							<p>
								Ms. Huang was in charge of overall planning of the project. She organized student tasks and assigned necessary work to prepare students for upcoming activities.
							</p>
						</div>
					</div>
				</div>
				<div class = "container-resp">
					<div class = "box-resp">
						<h3>He Yang <span class = "tag">Advisor</span></h3>
						<div class = "img"><img src = "https://static.igem.wiki/teams/4880/wiki/team/he-yang.jpg">
							<p>
								Mr. Yang was mainly in charge of the experiment support of the project. He also appeared as a great help to the team when they were stuck in certain places, offering detailed advice to each group when needed.
							</p>
						</div>
					</div>
				</div>	
			</div>
		</div>
	</div>
</div>

<script>
	let toc = new Array("team-leaders", "section-leaders", "members", "instructors");

	function selectActive(id){
		for(let i=0; i<toc.length; i++){
			$("l" + i).classList.remove("active");
		}
		$("l" + id).classList.add("active");
	}
	
	document.addEventListener("scroll", (event) => {
		for(let i=0; i<toc.length; i++){
			if($(toc[0]).getBoundingClientRect().top > 150){
				selectActive(-1);
			}
			if($(toc[i]).getBoundingClientRect().top < 150){
				selectActive(i);
			}
			if(window.scrollY >= document.documentElement.scrollHeight - window.innerHeight - 150){
				selectActive(toc.length-1);
			}
		}
	});

</script>
	<!-- <div class = "container-resp">
		<div class = "square circle-wrap">
			<div class = "img img-fit">
				<img src = "https://static.igem.wiki/teams/4880/wiki/test-image.jpg">
				<div class = "label"><h3>Max Xu</h3></div>
			</div>
			<div class = "overlay">
				<div class = "img-half img-fit"><img src = "https://static.igem.wiki/teams/4880/wiki/test-image.jpg"></div>
				<div class = "desc-half">
					<h3>Max Xu</h3>
					<div class = "tags">
						<span class = "tag tag-school">BIPH</span><span class = "tag">Marketing</span>
					</div>
					<p>Hello, I am Max, I am a guy who is in charge of doing stuff for our lab group.</p>
				</div>
			</div>
		</div>
	</div> -->

<!-- <div class="row">
	<div class="col-8">
		<h2>What should this page contain?</h2>
		<hr>
		<ul>
			<li>Include pictures of your teammates, don't forget instructors and advisors!</li>
			<li>You can add a small biography or a few words from each team member, to tell us what you like, and what motivated you to participate in iGEM.</li>
			<li>Take team pictures! Show us your school, your lab and little bit of your city.</li>
			<li>Remember that image galleries can help you showcase many pictures while saving space.</li>
		</ul>
		<div class="bd-callout bd-callout-info"><strong>Important:</strong> Your wiki pages will be archived at the end of the iGEM season and this content will remain online. Please keep this in mind as you post photos and personal information on this page.</div>
	</div>
	<div class="col-4">
		<h2>Inspirations</h2>
		<hr>
		<ul>
			<li><a href="https://2019.igem.org/Team:CU/Team">2019 CU</a></li>
			<li><a href="https://2019.igem.org/Team:UANL/Team">2019 UANL</a></li>
			<li><a href="https://2019.igem.org/Team:William_and_Mary/Team">2019 William and Mary</a></li>
			<li><a href="https://2020.igem.org/Team:BOKU-Vienna/Team">2020 BOKU Vienna </a></li>
			<li><a href="https://2020.igem.org/Team:CAU_China/Team_Member">2020 CAU China</a></li>
			<li><a href="https://2020.igem.org/Team:Lethbridge/Members">2020 Lethbridge</a></li>
		</ul>
	</div>
</div> -->

{% endblock %}
