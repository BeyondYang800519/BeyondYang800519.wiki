:root{
body { padding-top: 56px; }
.left-aligned { margin-left: auto; }
.bg-dark { background-color: #5798fa  !important; }
.bg-hero { background-color: #45b06cff; }

/* CALLOUT */
.bd-callout { padding:1.25rem; margin-top:1.25rem; margin-bottom:1.25rem; border:1px solid #e9ecef; border-left-width:.25rem; border-radius:.25rem }
.bd-callout h4 { margin-bottom:.25rem }
.bd-callout p:last-child { margin-bottom:0 }
.bd-callout code { border-radius:.25rem }
.bd-callout+.bd-callout { margin-top:-.25rem }
.bd-callout-info { border-left-color:#5bc0de }
.bd-callout-warning { border-left-color:#f0ad4e }
.bd-callout-danger { border-left-color:#d9534f }

/* footer */
footer a { color: rgb(215, 252, 250); font-weight: bold; text-decoration: none; }
footer a:hover { color: rgb(190, 250, 247); text-decoration: underline; }

/* past team page css, partially used */
.box-resp{
    width: 100%;
    overflow: hidden;
    border: 2px solid #050200 ;
    padding: 10px;
    border-radius: 5px;
}
/* This is */
.box-resp h3{
    margin: 0;
    padding-bottom: 5px;
}
.box-resp .img{
    position: relative;
    width: 100%;
    overflow: hidden;
}
.box-resp .img::before{
    content: "";
    display: block;
    padding-top: 66.67%;
}
.box-resp .img img{
    position: absolute;
    top:0;
    height: 100%;
}
.box-resp .img p{
    width: 100%;
    height: 0%;
    position: absolute;
    top: 0;
    overflow-x: auto;
    transition: .5s ease;
    color: rgb(152, 250, 250);
    padding: 0px 10px;

    box-sizing: border-box;
    margin: 0;
}
.container-resp:nth-child(4n+1) p{background: rgba(116, 141, 250, 0.7)}
.container-resp:nth-child(4n+2) p{background: rgba(69, 88, 250, 0.7)}
.container-resp:nth-child(4n+3) p{background: rgba(3, 24, 247, 0.7)}
.container-resp:nth-child(4n) p{background: rgba(1, 13, 179, 0.7)}

.box-resp .img:hover p{
    height: 100%;
    padding: 10px;
}
.box-resp .tags{
    padding: 2px 0px;
}
.tag{
    padding: 0px 4px;
    border: 1px solid rgb(6, 110, 245);
    border-radius: 5px;
    margin-right: 2px;
    font-size: 8px;
    font-weight: normal;
    white-space:nowrap;
}
.tag-school{
  background: rgb(250, 249, 249)
  color; rgb(118, 200, 250);
}

.bar{
    border: 1px solid rgb(6, 84, 253);
    padding: 10px;
    position: relative;
}
.bar h4{
    margin:0;
}
.dropbar{
    max-height: 0;
    transition: 1s;
    overflow: hidden;
}
.dropbar-show{
    max-height: 100px;
}

/* line:17.18.83.54 changed color*/


html, body {
  scroll-behavior: smooth;
  scroll-padding-top: 120px;
}
