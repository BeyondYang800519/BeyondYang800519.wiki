<html><head></head><body>{% extends "layout.html" %}

{% block title %}Human Practices{% endblock %}
{% block lead %}We ask every team to think deeply and creatively about whether their project is responsible and good for the world. Consider how the world affects your work and how your work affects the world.{% endblock %}

{% block page_content %}

<!--<div class="row mt-4">
  <div class="col">
    <div class="bd-callout bd-callout-info">
      <h4>Silver Medal Criterion #2</h4>
      <p>Explain how you have determined your work is responsible and good for the world.</p>
      <hr>
      <p>Please see the <a href="https://competition.igem.org/judging/medals">2024 Medals Page</a> for more information.</p>
    </div>
  
    <div class="bd-callout bd-callout-info">
      <h4>Best Integrated Human Practices</h4>
      <p>How does your project affect society and how does society influence the direction of your project? How might ethical considerations and stakeholder input guide your project purpose and design and the experiments you conduct in the lab? How does this feedback enter into the process of your work all through the iGEM competition? Document a thoughtful and creative approach to exploring these questions and how your project evolved in the process to compete for this award!</p>
      <p>To compete for the Best Integrated Human Practices prize, select the prize on the <a href="https://competition.igem.org/deliverables/judging-form">judging form</a> and describe your work on this page.</p>
      <hr>
      <p>Please see the <a href="https://competition.igem.org/judging/awards">2024 Awards Page</a> for more information.</p>
    </div>
  </div>
</div>-->


    <style type="text/css">
        .pagebody {
            width: 100%;
            display: flex;
            flex-direction: row;
            justify-content: center;
        }

        .pagenav {
            height: 700px;
            width: 15%;
            max-width: 720px;
            min-width: 350px;
            position: sticky;
            top: 18vh;
            margin-right: max(25px, 2vw);
            padding: 30px 20px 30px 10px;
            line-height: 1.25;
            display: flex;
            flex-direction: column;
            gap: 2px;
            transform: translateX(-10%);
        }

        .pagenav > div {
            height: min(3vw, 53px);
            overflow: hidden;
            text-align: center;
            cursor: pointer;
        }

        .pagenav > div::before {
            content: '';
            width: 0;
            height: 100%;
            display: inline-block;
            position: relative;
            vertical-align: middle;
        }

        .pagenav > div > span {
            font-family: Arlon;
            color: #F8F0E8;
            font-size: min(1.56vw, 24px);
            letter-spacing: 2px;
            vertical-align: middle;
            transition: all 0.2s ease-out;
        }

        .pagenav > div > span:hover {
            font-size: min(1.6vw, 26px);
            transition: all 0.1s linear;
        }

        .pagecontent {
            background: #F8F0E8;
            padding: 30px 5%;
            margin-right: 0;
            margin-bottom: 100px;
            position: relative;
            overflow: hidden;
            max-width: 1600px;
            transform: translateY(10vh);
            border-radius: 50px;
        }

        .pagecontent .h {
            width: 100%;
            text-align: center;
            margin-bottom: 60px;
        }

    </style>



<!-- 给整体内容添加 div -->
<div class="pagebody">

    <!-- 左边导航 -->
    <div class="pagenav">
        <div onclick="goTo(document.getElementById('one'))"><span id="subtitle1" style="color: rgb(248, 240, 232);">Overview</span></div>
        <div onclick="goTo(document.getElementById('two'))"><span id="subtitle2" style="color: rgb(248, 240, 232);">Outline</span></div>
        <div onclick="goTo(document.getElementById('three'))"><span id="subtitle3">Edu and Publicity</span></div>
        <div onclick="goTo(document.getElementById('four'))"><span id="subtitle4">Online Activities</span></div>
        <div onclick="goTo(document.getElementById('five'))"><span id="subtitle5">Communication</span></div>
    </div>

    <!-- 给右边内容整体添加一个 div -->

    <div class="pagecontent">

        <!-- 给导航对应的主体 div 添加属性id，与导航事件中的对应 -->
        <div class="row mt-4" id="one">
            <div class="col-lg-8">
                <h2>Overview</h2>
                <p>
                    This year, BASIS-China’s project, PlastiVorous, aims to protect the environment and human health. Our successful implementation of the project was achieved through interactions with the public, students, experts, and firms.

                    Surveys conducted with students and the general public were crucial in gauging public understanding of our project. Interviews with medical experts helped us narrow our focus to a specific topic, while discussions with biological experts provided solutions to the technological
                    challenges we faced. Conversations with firm leaders gave us insights on how to promote our project and ideas effectively.

                    Our Human Practices activities were divided into two main parts: understanding the problem and solving the problem. The first part involved discovering the problem and learning about related topics. The second part focused on developing our technology and transforming our project
                    into a product.

                    Each Human Practices activity followed our “Human Practices cycle”: Reach out, learn, think, change. We first reach out to experts or the public, learn from their feedback, think about how this information can improve our project, and make necessary changes. By using this cycle
                    in every activity, we ensured continuous improvement of PlastiVorous, making it better with each iteration.</p></div>
        </div>

        <div class="col-lg-8" id="two">
            <h2>Presentation and speech</h2>
            <p>
            </p><h3>Basis Internaltional Shenzhen </h3> <p></p>
            <li><b>Purpose: </b> The science fair hosted in BISZ was mainly about Biology, Physics, and Chemistry. We saw it as a good chance for blending the topic of the synthetic biology and other science topics. We have then realized that many don't know what synthetic biology is. So, through
                this booth we could also help and spread the definition of synthetic biology.
            </li>
            <li><b>Highlights: </b>Through choosing a booth near the biology center and using stickers we have made to attract students and teachers. Most of the audience came from looking at our poster. With a dark color and a contrast with the light environment it attracts people to look at our
                booth, once entering the gym. Even though no main stage for this science fair, we did show our PPT to students and teachers.
            </li>
            <li><b>Summary: </b> In all, we had a great time, sharing knowledge of synthetic biology, and also
                attracting students to attend the IGEM group next year. Many questions brought out were a little challenging, but slowly the more questions asked the easier it gets to answer. We have also learned in the science fair. With some free time, we went around the fair and found a lot of
                fun activities that other groups had made. We thought of also using their activities neat year and improve in our booth.
            </li>
            <li><b>Our project: </b> For this year, we did not have a main stage, so we did not have a chance to show our presentation to large groups. However, we did go through the PPT with multiple people. Last year, they used popcorn, and souvenirs, this year we used the stickers designed out.
                With different types and textures making more choices to make, and each question they answer, they could earn a sticker. But, the number of stickers were in lack, so the questions were harder. About 20 people came up to our booth, but most of them rejected to do the form. Everyone
                was attracted by the ice cream booth beside...
            </li>

        </div>

        <div class="img">
            <img src="https://static.igem.wiki/teams/5236/human-practices-pictures/0167afe47bb1c3722c18b44bd7678b55.jpeg">
            <img src="https://static.igem.wiki/teams/5236/human-practices-pictures0167afe47bb1c3722c18b44bd7678b55.jpeg">
            <img src="https://static.igem.wiki/teams/5236/human-practices-pictures/7d0b3182c029a19803ea8ca386a0feb9.jpeg">
        </div>


        <p>
        </p><h3>Basis Billingual ShenZhen </h3> <p></p>
        <li><b>Overview: </b> On May 21, BASIS-China held a campus presentation at Futian BASIS Bilingual School. This presentation was aimed at 8th grade students to conduct a popular science activity on synthetic biology and iGEM competition and was led by BASIS-China's team leader Chu Yangzihan
            and experimental group leader Guo Hening. According to statistics, nearly 100 students participated in the presentation and nearly 60 of them filled out the questionnaire. This has added a lot of results to my team's Human Practice.
            This event was supported by school teachers, supervisors and the principal of the middle school. As the project leader of BASIS-China, the principal of the middle school, Ms. Pan, naturally helped the team members to conduct the presentation. Without their help, the campus presentation
            could not have been completed so smoothly.
        </li>
        <li><b>Findings and Highlights: </b> After this presentation, the 8th grade students had the most basic understanding of synthetic biology. What is the purpose of synthetic biology? The purpose of synthetic biology is to build artificial biological systems and make them operate like circuits
            so that they can solve real-world problems, such as depression, environmental pollution and pest infestation. Most students have great expectations for the feasibility of synthetic biology and believe that it can be used to solve our topic, which is microplastic degradation.
            After this lecture, we found that most students do not know much about microplastic pollution. However, microplastics have become a major factor that harms the ecological environment and human health. We will continue to lecture to emphasize the harm of microplastics so that students can
            have a certain understanding of this and take precautions against it.
        </li>
        <div class="img">
            <img src="https://static.igem.wiki/teams/5236/human-practices-pictures/c96be8cfb3c2063f85c2eea5e1353d90.jpeg">
            <img src="https://static.igem.wiki/teams/5236/human-practices-pictures/img-2762.jpeg">
        </div>

        <p>
        </p><h3> Basis International-Billingual Chengdu </h3> <p></p>
        <li><b>Overview: </b> BASIS CHENG DU held two presentations at the end of May and the beginning of June. The presentation was held in the eighth grade bilingual department at the end of May. The presentation was held in the boys' dormitory at the beginning of June.
            In the two presentations, a total of nearly 50 students participated. Students from grades 6 to 8 participated. Many teachers also supported it.
        </li>
        <li><b>Conclusion and findings: </b></li>
        <li><b>Purpose: </b> This presentation was very successful. The students listened carefully and dared to ask questions. At the same time, we also found that before the presentation, almost no students knew about synthetic biology, but after the presentation, the understanding rate generally
            increased. Everyone also gradually realized the seriousness of the microplastic problem. We can understand that everyone has a sense of danger, but lacks understanding of microplastics and their hazards. We can clearly define the goal: to enhance the public's awareness of microplastics
            and their hazards.
        </li>
        <div class="img">
            <img src="https://static.igem.wiki/teams/5236/human-practices-pictures/343b870e83f50abcbb63871fef523dff.jpeg">
            <img src="https://static.igem.wiki/teams/5236/human-practices-pictures/8243520bd8f55485b2016edef54bc843.jpeg">
            <img src="https://static.igem.wiki/teams/5236/human-practices-pictures/87fa0de487188aca6cff5d2f15858c8c.jpeg">
        </div>

        <p>
        </p><h3>Basis International Hangzhou </h3> <p></p>
        <li><b>Overview: </b> BASIS-China 2024 iGEM team successfully held three wonderful presentations at BASIS International School Hangzhou from May 13th to 15th. During the event, team members introduced students to the fascinating world of synthetic biology, demonstrated the charm of the iGEM
            competition, and shared the team's project results and future plans with the public, while also collecting feedback from students and viewers. At the event, team members Fred Zhang and Ray Zhao, along with Honors Biology teacher Mr. Anil Khemani, addressed 6th, 7th, and 8th graders,
            about the fundamentals of synthetic biology, an overview of the iGEM competition, and the projects and plans of Team BASIS-China iGEM 2024. The activity included not only vivid speeches but also engaging interactive elements, which drew active participation from many students. After the
            event, the team collected 85 valid survey responses from&nbsp;students in various grades. Through this presentation, students gained a more comprehensive understanding of synthetic biology and iGEM competition, and many expressed their interest and expectations for future research of the
            team. At the same time, the audience also gave valuable suggestions and feedback on our project, providing useful guidance for the development of the team.
        </li>
        <li><b>Purpose: </b> The presentation not only expanded students' scientific horizons but also fostered a closer connection between the team and the public. We will continue to work diligently to promote the development of the field of synthetic biology, contributing our efforts toward
            creating a better tomorrow. With expectations and aspirations for the future, let's work together to make a positive impact!&nbsp;
        </li>
        <div class="img">
            <img src="https://static.igem.wiki/teams/5236/human-practices pictures/04dde848a129ad554407b413d518ab75.jpeg">
            <img src="https://static.igem.wiki/teams/5236/human-practices-pictures/2f1c5ff008b7f631f3099bd0c8d8ccd2.jpeg">
        </div>

        <p>
        </p><h3>Basis International Park Lane Harbour </h3> <p></p>
        <li><b>Overview: </b> This presentation covers students from grades 8 to 11, a total of about 60 students (including honor and AP bio students). The sessions include presentations, questionnaires and Q&amp;A sessions. Most of the questionnaires were completed, with more than 5 questions and
            answers.
        </li>
        <li><b>Purpose: </b> In the presentation, we introduced synthetic biology, examples of other IGEM teams and our team in previous years, what IGEM is, the solutions to our projects this year, the predicted results, and the current progress. (Ex. Intro to microplastic pollution, Plasmid
            extraction, PCR, possible mutation methods). After this presentation, many students raised their interest in synthetic biology, and even asked about how to participate in IGEM next year, and whether they must learn honor bio to participate in IGEM. It can be seen that the students are
            full of enthusiasm for IGEM.
        </li>
        <div class="img">
            <img src="https://static.igem.wiki/teams/5236/human-practices-pictures/2a8356e10f1519d05b144e48f84ea5df.jpeg">
            <img src="https://static.igem.wiki/teams/5236/human-practices-pictures/9f784f73b7ba49727b8f7a8d583a9acf.jpeg">
        </div>

        <p>
        </p><h3>Basis bilingual school ShenZhen </h3> <p></p>
        <li><b>Purpose: </b> With this survey, we hope to gain an understanding of how the public understands plastic and microplastic pollution and the ways to solve it. We also asked them on their understanding of bioengineering and its usage in solving pollution. Our team also gained the public’s
            opinions on our project, and their expectations, such as if they believe it will actually work. By analyzing the results, we could adjust the ways in which our HP group can present our project to the public and make it more appealing.
        </li>
        <li><b>overview: </b> Our team split into
            included identifying different types of plastic, asking the difference between microplastic and plastic, and how much the public expects from our team. After this, we combined the results into graphs, and analyzed how different groups’ opinions differed.
        </li>
        <li><b>Highlights: </b> Because our team handed out the survey in public places, we were able to gain results form all types of people, which adds diversity to our result. This better represents everyone in our community, and gives us a more through view.</li>


        <h2>survey </h2>
        <p><b>Social survey </b></p>
        <li><b>Purpose: </b> We wanted to measure the people's understanding of synthetic biology and iGEM competition. At the same time, we are also collect people's interest in different projects of iGEM.</li>
        <li><b>Key highlight: </b> In this questionnaire, we let 240 people join that survey. 96.25% of them are students.</li>
        <li><b>The questionnaire consisted of three important parts: </b> People's understanding of synthetic biology: We divide understanding into three categories: "a lot"; "a little bit"; "No".</li>
        <li><b>Interest Level: </b> Participants were asked to rate their interesting level on a scale from 1 to 10, with 1 indicating minimal interest and 10 representing extremely high interest.</li>
        <li><b>Subjective question: </b> we design a subjective question that “Given this technology, which problem do you think is most likely to be solved.” That gives participants more space to give us advice.
            For people's understanding of synthetic biology, we find that their are only 6.25% of people understand a lot about synthetic biology. Their are 34.58% that only know a little bit, and 142 people never known synthetic biology, which is more than half. Based on the data collected, we find
            that people don't know enough about synthetic biology. Based on these data, we can add some education on synthetic biology and iGEM in future HP.
        </li>
        <li><b>Summary: </b> We should have more human practices event in the future including the preach of synthetic biology in different campus, also survey for a wider age of people, not only student. Also further explanation of microplastic and how can synthetic biology solve the problem around
            us.
        </li>


        <h2>Team communication</h2>


        <p><b>Communication with Sus Tech </b></p>
        <li><b>Purpose: </b> It allows us to keep track of the progress of other teams and open up our thinking.</li>
        <li><b>Overview: </b> Students from Sus Tech came to our lab and discussed their projects with us. Sus Tech shared their project on biofilms with us, and we shared our initial ideas for our project with them. This discussion helped both teams clarify their experimental directions.</li>
        <li><b>Highlights: </b> We got a sense of what a project should look like in its early stages, and their project also broadened our horizons, allowing us to see beyond just one perspective.</li>


        <h3>8th iGEM Southern China Regional Meeting </h3>
        <li><b><strong>Overview: </strong></b> On May 19th, Team Basis-China iGEM 2024 team members Steven, Allen, John, Diarmuid, Summer and Miya, as well as student advisors Cindy, Coco and Vivi attended the South China Exchange Meeting in Shenzhen University. After participating in the
            opening ceremony, the members of the BASIS China iGEM 2024 team returned to their booth and began to set up the booth. Team members put up posters, displayed samples of microplastics, and distributed merchandise about the project. Every detail shows their commitment and passion for
            the project. In the afternoon, Steven and Diamurd from the BASIS China iGEM 2024 team shared the project with other iGEM teams. They began by introducing knowledge about microplastics, including their sources, hazards and current global challenges. They then shared the team's current
            experimental progress and future arrangements, detailing the team's innovative attempts at microplastic degradation.
        </li>
        <li><b>Purpose: </b> The team members not only focused on their own booth display, but also took the initiative to go to the booths of other teams and actively learn about their projects. This is not only to enhance communication, but also to promote and explain their own projects in the
            interaction. In this way, they not only expanded their horizons, but also gained more attention for the team's project.
        </li>
        <div class="img">
            <img src="https://static.igem.wiki/teams/5236/human-practices-pictures/8f6c6897ace911de627d8e56bb877f20.jpeg">
            <img src="https://static.igem.wiki/teams/5236/human-practices-pictures/d9e46295b5e107106a95e3175695b064.jpeg">

        </div>

        <h2>Interviews</h2>
        <h3>interview with Doctor.Wang</h3>
        <li><b><strong> Project Background and Goals:</strong></b>The main goal of our project is to utilize cyanobacteria to express PETase for the degradation of microplastics. With Dr. Wang's expert advice, we hope to enhance the feasibility and efficiency of the project, ensuring it aligns
            with environmental and societal needs.
        </li>

        <div class="img">
            <img scr="https://static.igem.wiki/teams/5236/human-practices-pictures/a006ea4bf1583bc2f520173d4ebd63eb.jpeg">
            <div>
                <li><b><strong>Project Background and Goals: </strong></b>Dr. Wang's research focuses on microalgae systems biology and synthetic biology, developing high-throughput microalgae genome editing technologies. His research areas include bioenergy and high-value bioproducts (such as
                    DHA and astaxanthin), artificial synthetic organelles, single-cell omics (focusing on the acquisition, qRT-PCR, and transcriptome analysis of single cells), and the study of extreme marine environment microorganisms, neural stem cells, major disease blood sample biomarkers,
                    and gut microbiome metagenomics and transcriptomics. Additionally, his research group is committed to the large-scale production, extraction, and commercialization of functional active substances from Euglena.
                </li>

                <li><b><strong>Key Points from the Interview with Dr. Wang:</strong></b>In the interview, Dr. Wang pointed out that a major challenge in our current project is that PETase cannot pass through the cell membrane. Besides the large size of the PETase molecule, its charge is also a
                    significant factor contributing to this problem. To address this issue, Dr. Wang suggested that we could try using signal peptides or exocytosis/endocytosis mechanisms. He also encouraged us to screen or find suitable signal peptides through literature research. The
                    experimental team has already used AI predictions to identify several signal peptides and plans to conduct experiments to test their feasibility. If these approaches are not feasible, we may also consider addressing the charge issue highlighted by Dr. Wang.
                </li>

                <li><b><strong>Environmental Safety Considerations:</strong></b>Regarding environmental safety, Dr. Wang emphasized the need to assess the ecological risks associated with introducing genetically modified organisms. He pointed out that comprehensive safety assessments must be
                    conducted during the experimental preparation stage, as this is an important aspect of the iGEM competition. Currently, the experiments are ongoing, so we need to conduct thorough environmental risk assessments before practical applications to avoid potential ecological
                    disruptions.
                </li>


                <li><b><strong>Advantages and Suggestions for the Project:</strong></b>Dr. Wang highlighted that the photosynthetic ability of cyanobacteria is a significant advantage for our project. Cyanobacteria can reduce greenhouse gases and provide additional organic matter to other
                    organisms, benefiting the environment. He suggested that we could further explore the specific environmental impacts of these additional organic substances, which would enhance the environmental effectiveness of our project.
                </li>

                <li><b><strong>Optimization of PETase Variants:</strong></b>Regarding the optimization of PETase variants, Dr. Wang recommended using random PCR to create a library of PETase variants and combining AI technology to predict and identify key mutations. This would improve the
                    efficiency of PETase, thereby enhancing the overall speed of plastic degradation in our project. Currently, Spark has successfully screened 8 effective PETase variants, but they still lack experimental validation. Dr. Wang’s suggestions inspired us to consider applying AI
                    technology to signal peptide screening or trying other methods based on the existing experiments.
                </li>

                <div class="img">
                    <img scr="https://static.igem.wiki/teams/5236/human-practices-pictures/7338c508cff4b9ef2734ef8872484c1d.jpeg">
                    <div>
                        <li><b><strong>Summary:</strong></b>Overall, we gained some small but valuable insights from this interview. The discussion not only provided specific details about protein transmembrane mechanisms but also highlighted the importance of charge in addition to protein size
                            in this process. This insight suggests that we need to consider the charge characteristics of PETase in its design to improve its practicality. These details offer directions for further optimizing our project design. Additionally, the discussion reminded us to
                            consider the long-term impact on ecosystems. Through this exchange, we became more aware of the importance of protecting the ecological environment while advancing the project. Lastly, we received several important pieces of information
                        </li>


                        <li><b><strong>The feasibility of using signal peptides was confirmed:</strong></b>We were inspired by a new approach: deploying PETase directly on the cell membrane of cyanobacteria, allowing PETase on the membrane to degrade any PET that cyanobacteria come into contact
                            with. This idea greatly motivates us to explore a new method.
                            The combination of PETase and Rhodococcus was validated. Although other companies have already found ways to degrade TPA (a monomer of PET), Rhodococcus can obtain energy through photosynthesis.
                        </li>


                        <h3>interview with Delonix company on Shanghai </h3>


                        <div class="img">
                            <img scr="">
                            <div>

                                <li><b><strong>Background:</strong></b>The Delonix company in Shanghai is a company that focus on building vaccines through synthetic biology. The founder of the company attended the iGEM competition in 2009. There were only a few teams back then compared to now.
                                    The founder got a gold medal for the competition and also met his wife while participating in the competition. The vaccine Delonix produce is mainly for bacterial uses. We used the chance of communicating with Dr. Li to introduce our own project and letting
                                    more people understand the importance of the microplastic pollution.
                                </li>

                                <li><b><strong>Purpose: </strong></b>This event’s main goal was to get a chance to learn how real scientists work. In addition, a second purpose is that we could get to know how successful synthetic biology engineers run their enterprise and how they became so
                                    successful.
                                </li>

                                <li><b><strong>Highlights:</strong></b>
                                    -1️⃣could be separated into sections, at first, there could be only one enzyme degrading one kind of plastic, then,
                                    -we could add more kinds of enzymes to degrade multiple kinds of plastic. But the E.coli might have to endure lots of pressure if it were engineered to produce so much different enzymes and it can’t regulate its own production of things it needs to survive.
                                    -2️⃣ we also need to acknowledge if the e. coli will produce pollution on the ecosystem
                                    -3️⃣ In general, the enzyme can work under constant temperature and humidity conditions in the laboratory, we need to considered wether the effect will be the same in the real-world environment outside the laboratory
                                    -4️⃣The most difficult thing about synthetic biology is not only to synthesize the corresponding substances by biological methods, but also to lower the cost than traditional methods. It can be a commission of existing traditional methods, or it can fill the
                                    original technical gaps
                                </li>
                            </div>

                            <div class="img">
                                <img scr="">
                            </div>
                            <div>
                                <li><b><strong>Feedback and Reflections: </strong></b>Our visit of Delonix not only made us understand iGEM even more, and how iGEM was like when it first started, but also broader our view on synthetic biology as a whole, and how its exploitation in modern
                                    enterprises. In addition, we learn from them that it is very hard to be successful in the field of synthetic biology, but there are procedures we can take. Such as focusing on domains that were not frequently used in the past. For example, if a vaccine for a
                                    kind of bacterial infection is already invented by other ways, like chemistry, then it is better to focus on other domain such as vaccine for another kind of bacterial infection.
                                </li>

                                <h3> interview with doctor Qi</h3>
                                <li><b><strong> Background and Purpose:</strong></b>To understand how to develop PETase enzymes that degrade microplastics, our group talked to Professor Qi at Shandong University. The goal of this conversation was to find out things which can help us increase the
                                    activity of PETases in our current project and make them easier to use for cleaning up the environment by putting them into cyanobacteria.
                                </li>
                                <li><b><strong>Highlights: </strong></b> A highly active PETase enzyme variant called LCC-A2 has been created by Professor Qi’s team. This variant can decompose more than 90% of post-consumer PET plastic in 3.3 hours, which was done through dynamic molecular
                                    docking-based substrate affinity analysis method.
                                    It’s hard to increase PETase’s thermal stability and activity at low temperatures, but it needs to be done. The researchers used computer design and dynamic simulation in order to enhance the enzyme’s performance(活性).
                                    In order for this process to work they had to heat up the PET waste by pre-treating it and then quickly cool it down so that there would be less crystallinity(结晶度), which speeds up degradation.
                                    Rhodococcus converts TPA monomers produced during PET degradation into CO2 and H2O.
                                </li>
                                <li><b><strong>Summary: </strong></b> Professor Qi’s team has made a lot of progress in producing PETase mutants which can make them work in higher temperatures and faster. Our plan is to take what they have done already and make it even more useful. We want to do
                                    this by growing certain kinds of bacteria so that they have the new forms of PETase inside them. That way, when it is mixed with water or other things that contain plastic, the bacteria will eat up the plastic and use it as food (aka surface display system).
                                </li>
                                <li><b><strong>Feedback and Reflections: </strong></b> The professor stressed that the creation of the high activity PETase mutant LCC-A2 is mainly due to his team’s wide knowledge in enzyme engineering. He further highlights the need for pre-treating plastic
                                    waste and sustaining enzyme activity at cold temperatures. The interview inspired our goal which is to optimize PETase mutants for room temperature since it will be more practical. We are thus warned by his advice not to overlook these difficulties while
                                    designing reactors that might get affected by the environment depending on factors such as temperature or nutrient availability etc. What’s more, we have been motivated to think outside the box in solving these problems.
                                </li>


                                <h3> Interview company(7.2)</h3>
                                <li><b><strong>Time: </strong></b>7/2 10:30 A.M.~11:00 A.M.</li>
                                <li><b><strong> Location: </strong></b>henzhen BaoYe Building</li>
                                <li><b><strong> Participants:</strong></b>Sophia, Harry, Miya</li>
                                <li><b><strong> Background and purpose:</strong></b>Our team wanted to know more about how businesses used chemical processes to break down plastic particles, and how chemical processes was different from biological processes. Thus, we interviewed Mr. Xu from
                                    KeMao (a firm) online to learn more about this.
                                </li>
                                <li><b><strong> Highlights:</strong></b>- Learned about what our project was missing in the part of productization and promotion.<br><br>
                                    - Learned about how to select plastic out of the sea.<br><br>
                                    - This interview helped us to open up our sight to a new type of Human Practices activity – charity sales events.<br><br>
                                    - Understood how to promote our project to different types of people during public speaking activities.
                                </li>
                                <li><b><strong> Summary:</strong></b>In KeMao company, by means of catalytic cracking, the plastic of waste film is transformed into petroleum essence to realize resource utilization. The difficulties faced by the project of KeMao company at the beginning of doing
                                    this project is mostly technical issues, but these problems are already solved by improving the technology that they ae using. The economic benefits generated by the project include the cost of recovery and return on investment, as well as the added value of
                                    products generated through chemical recycling. In addition, the project also cooperates with environmental protection associations to achieve market promotion. Finally, the way the project uses cyanobacteria to decompose microplastics has great potential in
                                    the field of environmental protection, and the technology needs to be continuously improved to meet the market demand.
                                </li>

                                <h3>Interview·company(7.3)</h3>
                                <li><b><strong> Time: </strong></b>7/3 2:00 – 2:30</li>
                                <li><b><strong>Participants: </strong>Miya, Sophia, Elaine,Fred(photography)</b></li><b>
                                <li><b><strong>Background:</strong></b>Our team wanted to understand how companies recycle and utilize plastic waste, and the techniques that they use in breaking down recycled plastic. We are also interested in their initiatives in designing products, and how
                                    they wish to solve the problem of microplastic pollution. We interviewed Ms. Song from WuYuZaiSheng to answer these questions.
                                </li>
                                <li><b><strong>Highlights:</strong></b>
                                    - We learned about the specific process of plastic recycling and reusage, including how they are made into sellable products.<br><br>
                                    - We learn about some flaws in our project, and how we could improve it to become more inclusive.<br><br>
                                    - We saw how their company created public influence by selling their products, and this creates more public awareness in plastic pollution.<br><br>
                                </li>
                                <li><b><strong>Summary:</strong></b>Ms. Song’s company has created a very efficient process in utilizing plastic waste. They first collect plastic garbage from trash collecting stations, then, an automatic production line will preform thirteen steps to break down
                                    and reconstruct the waste material into usable products, such as hats, towels, or bags. Through this process, they have recycled many ocean plastic waste, and also significantly reduced microplastic pollution, since when larger pieces of plastic are taken
                                    away, they will not have the chance to become microplastic.
                                </li>
                                <li><b><strong>Feedback and Reflection:</strong></b>Ms. Song pointed out a flaw in our project, which that while our project focuses on degrading PET microplastic, many of the plastic pollution in the ocean is cause by equipment like fishing nets, which are made
                                    from PP, PE, and Nylon. She suggests that we board our views, and also focus on the degradation of other types of plastic. We are inspired by this, and our team has discussed many ways we could also tackle the issue of pollution caused by other types of
                                    plastic.
                                </li>


                                <div class="col-lg-4">
                                    <h2>Inspirations</h2>
                                    <hr>
                                    <ul>
                                        <li><a href="https://2019.igem.org/Team:Thessaly/Human_Practices">2019 Thessaly</a></li>
                                        <li><a href="https://2019.igem.org/Team:Linkoping_Sweden/Human_Practices">2019 Linkoping Sweden</a></li>
                                        <li><a href="https://2019.igem.org/Team:FDR-HB_Peru/Human_Practices">2019 FDR HB Peru</a></li>
                                        <li><a href="https://2020.igem.org/Team:William_and_Mary/Human_Practices">2020 William and Mary</a></li>
                                        <li><a href="https://2020.igem.org/Team:Rochester/Human_Practices">2020 Rochester</a></li>
                                        <li><a href="https://2020.igem.org/Team:Leiden/Human_Practices">2020 Leiden</a></li>
                                        <li><a href="https://2020.igem.org/Team:Baltimore_BioCrew/Human_Practices">2020 Baltimore BioCrew</a></li>
                                    </ul>
                                </div>
                            </b></div><b>

                        </b></div><b>
                    </b></div><b>
                </b></div><b>
            </b></div><b>
        </b></div><b>

    </b></div><b>
</b></div><b>


<script>
    var TopDistance = 120;
    let elements = [document.getElementById('one'),
        document.getElementById('two')
        // document.getElementById('three'),
        // document.getElementById('four'),
        // document.getElementById('five')
    ];
    window.goTo = function (el) {
        document.documentElement.scrollTop += el.getBoundingClientRect().top - TopDistance;
        //  document.documentElement.scrollTop = -800;
        // console.log(document.documentElement.scrollTop)
    }


    function Highlight(el, subtitle) {
        if (el.getBoundingClientRect().top < TopDistance + 1 && el.getBoundingClientRect().bottom > TopDistance) {
            subtitle.style.color = "#18E9EE";
        } else {
            subtitle.style.color = "#F8F0E8";
        }
    }

    function HighlightCheck() {
        Highlight(elements[0], document.getElementById('subtitle1'));
        Highlight(elements[1], document.getElementById('subtitle2'));
        // Highlight(elements[2], document.getElementById('subtitle3'));
        // Highlight(elements[3], document.getElementById('subtitle4'));
        // Highlight(elements[4], document.getElementById('subtitle5'));
    }

    window.addEventListener("scroll", HighlightCheck);
</script>


{% endblock %}
</b></body></html>