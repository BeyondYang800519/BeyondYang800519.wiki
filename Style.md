/* past team page css, partially used */




.box-resp{
    width: 100%;
    overflow: hidden;
    border: 2px solid #000;
    padding: 10px;
    border-radius: 5px;
}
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
    color: #FFF;
    padding: 0px 10px;

    box-sizing: border-box;
    margin: 0;
 padding: 0px 4px;
    border: 1px solid #000;
    border-radius: 5px;
    margin-right: 2px;
    font-size: 8px;
    font-weight: normal;
    white-space:nowrap;
}
.tag-school{
    background: #3255A4;
    color: #FFF;
}
.bar{
    border: 1px solid #000;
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




/* new css for team page, including animations */




.circle-wrap .img{
    position: absolute;
    top: 0;
    width: 100%;
    height: 100%;
    border-radius: 100%;
    overflow: hidden;
    transition: .5s ease;
}
.circle-wrap .img .label{
    position: absolute;
    bottom: 10%;
    text-align: center;
    width: 100%;
    color: #FFF;
}
.circle-wrap .overlay{
    position: absolute;
    top: 0;
    transform: scaleX(0%);
    overflow: hidden;
    height: 100%;
    transition: .5s ease;
}
.circle-wrap:hover .overlay{
    transform: scaleX(100%);
}
.circle-wrap:hover .img{
    transform: scaleX(0%);
}
.circle-wrap .overlay .img-half{
    position: relative;
    width: 100%;
    height: 100%;
    border-radius: 100%;
    overflow: hidden;
}
.circle-wrap .overl lay .img-half img{
    width: 50%;
}
.circle-wrap .overlay .desc-half{
    width: 50%;
    height: 100%;
    position: absolute;
    top:0;
    right: 0;
    background: var(--logo-green1-light);
    padding: 10px;
}

/* past description page styles (1) */
.contentbox:nth-child(4n-3){
    background: var(--logo-blue);
}
.contentbox:nth-child(4n-2){
    background: var(--logo-green1);
}
.contentbox:nth-child(4n-1){
    background: var(--logo-green2);
}
.contentbox:nth-child(4n){
    background: var(--logo-green3);
}
.contentbox{
    padding: 20px;
}
.contentbox h3{
    position: relative;
