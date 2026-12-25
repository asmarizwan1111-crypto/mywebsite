<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Usama & Aysha | Wedding Invitation</title>

<link href="https://fonts.googleapis.com/css2?family=Great+Vibes&family=Playfair+Display:wght@400;500;600&family=Poppins:wght@300;400;500&display=swap" rel="stylesheet">

<style>
*{margin:0;padding:0;box-sizing:border-box}
html{scroll-behavior:smooth}
body{
 background:#fff8fa;color:#754b5d;
 font-family:'Poppins',sans-serif;
 overflow-x:hidden;
}
.cover{
 min-height:100vh;display:flex;align-items:center;
 justify-content:center;text-align:center;padding:25px;
 background:linear-gradient(140deg,#fff0f4,#f9dce7,#fff8f5);
 position:relative;overflow:hidden;
}
.cover:before,.cover:after{
 content:"🌸";position:absolute;font-size:100px;opacity:.35;
 animation:float 5s infinite ease-in-out;
}
.cover:before{top:8%;left:5%}
.cover:after{bottom:8%;right:5%;animation-delay:2s}
@keyframes float{50%{transform:translateY(-20px) rotate(15deg)}}
.frame{
 border:1px solid #d8a7b8;padding:45px 25px;
 width:100%;max-width:500px;border-radius:180px 180px 20px 20px;
 background:#ffffff99;box-shadow:0 10px 40px #bd829522;
}
.small{letter-spacing:4px;font-size:11px;color:#a8798d}
.script{font-family:'Great Vibes',cursive;color:#ad718b}
.cover h1{font-size:clamp(48px,10vw,75px);line-height:1.3;font-weight:400;margin:15px 0}
.heart{color:#d48da7;font-size:28px}
button{
 background:#bd829a;color:white;border:0;padding:15px 32px;
 border-radius:40px;cursor:pointer;font-family:inherit;
 letter-spacing:1px;box-shadow:0 5px 15px #bd829944;
 transition:.3s;
}
button:hover{background:#985d77;transform:translateY(-3px)}
#invitation{display:none}
section{padding:75px 20px;text-align:center}
.heading{font-family:'Great Vibes',cursive;font-size:48px;color:#b87991;margin-bottom:15px}
.subtitle{font-size:12px;letter-spacing:3px;color:#b78a9c;margin-bottom:25px}
.names{font-family:'Great Vibes',cursive;font-size:clamp(48px,9vw,72px);color:#ae718b}
.intro{background:#fff}
.guests{background:#faeaf0}
.guest-list{max-width:550px;margin:auto;line-height:2.3}
.brothers{font-family:'Playfair Display',serif;font-size:21px;color:#a86c84;margin-top:20px}
.events{background:linear-gradient(#fff7fa,#f9e6ed)}
.event{
 max-width:480px;margin:35px auto;padding:35px 20px;
 background:#fff;border:1px solid #e8c4d1;
 border-radius:15px;box-shadow:0 8px 30px #bd829922;
}
.event h3{font-family:'Great Vibes',cursive;font-size:42px;color:#b87991}
.event .date{font-family:'Playfair Display',serif;font-size:23px;margin:15px}
.event p{line-height:2}
.map{
 display:inline-block;margin-top:18px;padding:10px 20px;
 border:1px solid #c48ba2;border-radius:30px;
 color:#a86c84;text-decoration:none;font-size:13px;
}
.closing{background:#f9e5ed}
footer{padding:25px;text-align:center;background:#f3dce5;font-size:12px}
.reveal{opacity:0;transform:translateY(35px);transition:1s}
.reveal.show{opacity:1;transform:translateY(0)}
.music{position:fixed;right:15px;bottom:15px;z-index:5}
#musicStatus{font-size:10px;margin-top:5px;color:#985d77}
@media(prefers-reduced-motion:reduce){
 *,*:before,*:after{animation:none!important;transition:none!important;scroll-behavior:auto!important}
}
</style>
</head>

<body>

<div class="cover" id="cover">
 <div class="frame">
  <p class="small">BISMILLAH IR RAHMAN IR RAHEEM</p>
  <p class="script" style="font-size:35px;margin-top:25px">Wedding Invitation</p>
  <h1 class="script">Usama <span class="heart">&</span><br>Aysha</h1>
  <p class="subtitle">REQUEST THE HONOUR OF YOUR PRESENCE</p>
  <p style="margin:20px 0 30px">Together with their families</p>
  <button onclick="openInvitation()">OPEN INVITATION ✿</button>
  <p style="margin-top:25px;color:#b87991;font-size:12px">01 — 03 JANUARY 2027</p>
 </div>
</div>

<div id="invitation">

 <section class="intro">
  <p class="subtitle reveal">WITH LOVE AND BLESSINGS</p>
  <div class="reveal">
   <p class="script" style="font-size:35px">We joyfully invite you to celebrate</p>
   <h2 class="names">Usama Saleem</h2>
   <p class="heart">♥</p>
   <h2 class="names">Aysha Saleem</h2>
   <p style="margin-top:25px;line-height:2">
    Two hearts, two families and one beautiful beginning.
    Your presence will make our celebration more special.
   </p>
  </div>
 </section>

 <section class="guests">
  <div class="reveal">
   <h2 class="heading">Special Guests</h2>
   <p class="subtitle">WITH RESPECT AND LOVE</p>
   <div class="guest-list">
    <p>Respected Grandfathers & Grandmothers</p>
    <p>Respected Maternal Uncles (Mamoos)</p>
    <p>Respected Paternal Uncles (Chachas)</p>
    <p>All Uncles & Aunts</p>
    <p>All Family Elders</p>
    <p>All Respected Relatives</p>
   </div>
  </div>
 </section>

 <section style="background:#fff">
  <div class="reveal">
   <h2 class="heading">Looking Forward To</h2>
   <p class="subtitle">CELEBRATING WITH YOU</p>
   <p style="line-height:2.5">
    All Cousins<br>
    All Friends<br>
    All Family Members
   </p>
   <div class="brothers">
    Rizwan Saleem<br>&<br>Usman Saleem
   </div>
   <p style="font-size:12px;margin-top:15px">With love from the Groom's Brothers</p>
  </div>
 </section>

 <section class="events">
  <h2 class="heading reveal">Wedding Celebrations</h2>
  <p class="subtitle reveal">THREE DAYS OF LOVE & HAPPINESS</p>

  <div class="event reveal">
   <p style="font-size:35px">🌸</p>
   <h3>Mehndi</h3>
   <p class="date">01 January 2027</p>
   <p>Friday · 7:00 PM</p>
   <p><strong>Venue</strong></p>
   <p>Al Habib Marquee</p>
   <a class="map" target="_blank" rel="noopener" href="https://www.google.com/maps/search/?api=1&query=Al+Habib+Marquee">VIEW LOCATION ↗</a>
  </div>

  <div class="event reveal">
   <p style="font-size:35px">💍</p>
   <h3>Baraat</h3>
   <p class="date">02 January 2027</p>
   <p>Saturday · 7:00 PM</p>
   <p><strong>Venue</strong></p>
   <p>Al Habib Marquee</p>
   <a class="map" target="_blank" rel="noopener" href="https://www.google.com/maps/search/?api=1&query=Al+Habib+Marquee">VIEW LOCATION ↗</a>
  </div>

  <div class="event reveal">
   <p style="font-size:35px">🌷</p>
   <h3>Walima</h3>
   <p class="date">03 January 2027</p>
   <p>Sunday · 7:00 PM</p>
   <p><strong>Venue</strong></p>
   <p>Al Habib Marquee</p>
   <a class="map" target="_blank" rel="noopener" href="https://www.google.com/maps/search/?api=1&query=Al+Habib+Marquee">VIEW LOCATION ↗</a>
  </div>
 </section>

 <section class="closing">
  <div class="reveal">
   <h2 class="heading">With Love & Blessings</h2>
   <p style="line-height:2">
    Your presence is the greatest gift.<br>
    We look forward to celebrating these beautiful moments with you.
   </p>
   <h2 class="script" style="font-size:48px;margin-top:25px">Usama & Aysha</h2>
   <p class="subtitle" style="margin-top:15px">JANUARY 2027</p>
  </div>
 </section>

 <footer>MADE WITH LOVE ♥ | WEDDING INVITATION 2027</footer>

</div>

<div class="music" id="musicControl" style="display:none">
 <button onclick="toggleMusic()" id="musicButton">♫ Music: OFF</button>
 <p id="musicStatus">Add your music file to enable audio</p>
 <audio id="weddingMusic" src="music.mp3" loop preload="none"></audio>
</div>

<script>
function openInvitation(){
 document.getElementById('cover').style.display='none';
 document.getElementById('invitation').style.display='block';
 document.getElementById('musicControl').style.display='block';
 window.scrollTo(0,0);
 revealItems();
}

function revealItems(){
 const observer=new IntersectionObserver(entries=>{
  entries.forEach(entry=>{
   if(entry.isIntersecting){
    entry.target.classList.add('show');
    observer.unobserve(entry.target);
   }
  });
 },{threshold:.12});
 document.querySelectorAll('.reveal').forEach(el=>observer.observe(el));
}

async function toggleMusic(){
 const audio=document.getElementById('weddingMusic');
 const button=document.getElementById('musicButton');
 const status=document.getElementById('musicStatus');
 if(audio.paused){
  try{
   await audio.play();
   button.textContent='♫ Music: ON';
   status.textContent='Enjoy the celebration!';
  }catch(e){
   status.textContent='Please upload music.mp3 first';
  }
 }else{
  audio.pause();
  button.textContent='♫ Music: OFF';
  status.textContent='Music paused';
 }
}
</script>

</body>
</html>
