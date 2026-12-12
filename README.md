[index (2).html](https://github.com/user-attachments/files/36261297/index.2.html)
<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">[CLAUDE.md](https://github.com/user-attachments/files/36261309/CLAUDE.md)# Project: Aura One headphones – one-page site

## Goal
One-page site advertising a pair of headphones. Workshop deliverable: public GitHub repo + live page (GitHub Pages or Cloudflare Pages).

## Style
Minimal / clean in white and grey (reference: Novaire headphone store). Serif headings, sans body, rounded grey cards, black pill buttons. No dark mode.

## Structure (fixed order, Contact always last)
Image (hero + 3D viewer), Details, Pros, Cons, Review, Buy, Contact

## Requirements
- Single `index.html`, inline CSS and JS, no build step. Three.js r128 from cdnjs.
- Sticky navbar; each link scrolls smoothly to its section.
- Thai/English toggle button in the navbar (all text lives in the `L` dictionary in the script; choice saved in localStorage).
- 3D viewer built from primitives: 3 designs (Air, Studio, Flex), 5 colours, drag to rotate, wheel/pinch/buttons to zoom, reset button. Model is framed to fit inside the stage at any size.
- Responsive to 360px, visible focus, respects prefers-reduced-motion.

## TODO before submitting
Replace sample specs, prices, review, store link and email with real ones (both languages).


<title>Aura One</title>
<meta name="description" content="Aura One headphones">
<style>
:root{--bg:#fff;--grey:#f4f4f4;--grey2:#e9e9e9;--ink:#111;--muted:#6e6e6e;--line:#e4e4e4;--serif:"Iowan Old Style","Palatino Linotype",Palatino,Georgia,"Times New Roman",serif}
*{box-sizing:border-box;margin:0}
html{scroll-behavior:smooth}
body{background:var(--bg);color:var(--ink);font-family:"Helvetica Neue",Arial,"Noto Sans Thai","Sarabun",sans-serif;line-height:1.7;-webkit-font-smoothing:antialiased}
h1,h2,h3,blockquote,.price{font-family:var(--serif);font-weight:400;letter-spacing:-.02em}
p{color:var(--muted);max-width:58ch}
button{font:inherit;color:inherit;cursor:pointer}
:focus-visible{outline:2px solid var(--ink);outline-offset:2px}
nav{position:sticky;top:0;z-index:10;display:grid;grid-template-columns:1fr auto 1fr;align-items:center;gap:16px;padding:12px 4vw;background:rgba(255,255,255,.9);backdrop-filter:blur(10px);border-bottom:1px solid var(--line)}
.brand{font-family:var(--serif);font-size:1.25rem}
nav ul{display:flex;gap:2px;list-style:none;padding:0;overflow-x:auto}
nav a{display:block;padding:6px 12px;border-radius:99px;color:var(--muted);text-decoration:none;font-size:.9rem;white-space:nowrap}
nav a:hover{color:var(--ink);background:var(--grey)}
#lang{justify-self:end;border:1px solid var(--ink);background:none;border-radius:99px;padding:5px 16px;font-size:.85rem}
#lang:hover{background:var(--ink);color:#fff}
section{scroll-margin-top:64px;padding:88px 4vw;max-width:1120px;margin:0 auto}
h2{font-size:clamp(2rem,5vw,3rem);line-height:1.15;margin-bottom:32px}
.btn{display:inline-block;background:var(--ink);color:#fff;text-decoration:none;border:0;border-radius:99px;padding:12px 28px;font-weight:500}
.btn:hover{background:#333}
#image{text-align:center;padding-top:56px}
h1{font-size:clamp(2.6rem,7vw,4.8rem);line-height:1.05}
#heroP{margin:18px auto 0;font-size:1.1rem}
#view{position:relative;margin-top:36px;border-radius:32px;background:radial-gradient(circle at 50% 45%,#fff 0,#f1f1f1 72%);overflow:hidden}
#stage{width:100%;aspect-ratio:16/10;cursor:grab;touch-action:pan-y}
#stage:active{cursor:grabbing}
#stage canvas{width:100%;height:100%;display:block}
.zoom{position:absolute;top:16px;right:16px;display:flex;gap:6px}
.zoom button{width:38px;height:38px;border-radius:50%;border:0;background:#fff;box-shadow:0 1px 6px rgba(0,0,0,.12);font-size:1.1rem;line-height:1}
.zoom button:hover{background:var(--ink);color:#fff}
#hint{font-size:.82rem;margin:10px auto 0}
.ctrl{display:flex;flex-wrap:wrap;justify-content:center;align-items:center;gap:18px 32px;margin-top:24px}
.grp{display:flex;align-items:center;gap:12px;flex-wrap:wrap;justify-content:center}
.seg{display:flex;background:var(--grey);border-radius:99px;padding:4px}
.seg button{border:0;background:none;border-radius:99px;padding:7px 20px;font-size:.92rem}
.seg button[aria-pressed=true]{background:var(--ink);color:#fff}
.sw{display:flex;gap:10px}
.sw button{width:30px;height:30px;border-radius:50%;border:1px solid var(--line);background:var(--c);box-shadow:0 0 0 3px #fff inset}
.sw button[aria-pressed=true]{outline:2px solid var(--ink);outline-offset:2px}
#cap{font-size:.92rem;margin:14px auto 0;text-align:center}
#cta{margin-top:28px}
dl{display:grid;grid-template-columns:minmax(130px,240px) 1fr;border-top:1px solid var(--line)}
dt,dd{padding:18px 0;border-bottom:1px solid var(--line)}
dt{color:var(--muted)}dd{font-weight:500}
.note{font-size:.82rem;margin-top:14px}
.cards{display:grid;grid-template-columns:repeat(auto-fit,minmax(230px,1fr));gap:16px}
.cards article{background:var(--grey);border-radius:28px;padding:30px 28px}
#cons article{background:#fff;border:1px solid var(--line)}
.cards h3{font-size:1.4rem;line-height:1.25;margin-bottom:8px}
.panel{background:var(--grey);border-radius:36px;padding:clamp(32px,6vw,72px)}
blockquote{font-size:clamp(1.5rem,3.4vw,2.3rem);line-height:1.35;max-width:26em}
cite{display:block;margin-top:22px;font-style:normal;color:var(--muted);font-size:.92rem}
.price{font-size:3rem;margin-bottom:12px}
ol{display:grid;gap:12px;max-width:58ch;padding-left:1.2em;color:var(--muted);margin-bottom:28px}
ol b{color:var(--ink);font-weight:500}
#contact .panel{background:var(--ink);color:#fff}
#contact p{color:#bbb;margin-bottom:24px}
#contact .btn{background:#fff;color:var(--ink)}
footer{padding:36px 4vw;text-align:center;color:var(--muted);font-size:.85rem;border-top:1px solid var(--line)}
@media(max-width:700px){nav{grid-template-columns:1fr auto}.brand{display:none}nav ul{grid-row:1;grid-column:1}section{padding:60px 5vw}#stage{aspect-ratio:1/1}dl{grid-template-columns:1fr}dt{border:0;padding-bottom:0}}
@media(prefers-reduced-motion:reduce){html{scroll-behavior:auto}}
</style>
</head>
<body>
<nav aria-label="Main">
  <span class="brand">Aura One</span>
  <ul>
    <li><a href="#image">Image</a></li><li><a href="#details">Details</a></li><li><a href="#pros">Pros</a></li><li><a href="#cons">Cons</a></li><li><a href="#review">Review</a></li><li><a href="#buy">Buy</a></li><li><a href="#contact">Contact</a></li>
  </ul>
  <button id="lang" type="button" aria-label="Switch language">EN</button>
</nav>

<section id="image">
  <h1 data-i="h1"></h1>
  <p id="heroP" data-i="heroP"></p>
  <div id="view">
    <div id="stage" role="img" data-aria="stage"></div>
    <div class="zoom">
      <button type="button" data-z="out" data-aria="zout">−</button>
      <button type="button" data-z="in" data-aria="zin">+</button>
      <button type="button" data-z="reset" data-aria="zreset">⟲</button>
    </div>
  </div>
  <p id="hint" data-i="hint"></p>
  <div class="ctrl">
    <div class="grp"><span data-i="lblDesign"></span>
      <div class="seg" role="group"><button type="button" data-d="air"></button><button type="button" data-d="studio"></button><button type="button" data-d="flex"></button></div>
    </div>
    <div class="grp"><span data-i="lblColor"></span>
      <div class="sw" role="group">
        <button type="button" data-c="graphite" style="--c:#2b2d31"></button>
        <button type="button" data-c="pearl" style="--c:#ecebe7"></button>
        <button type="button" data-c="sand" style="--c:#d6c4a8"></button>
        <button type="button" data-c="sage" style="--c:#9db3a1"></button>
        <button type="button" data-c="blue" style="--c:#8ea8c8"></button>
      </div>
    </div>
  </div>
  <p id="cap"></p>
  <a id="cta" class="btn" href="#buy" data-i="cta"></a>
</section>

<section id="details"><h2 data-i="hDetails"></h2><dl id="specs"></dl><p class="note" data-i="note"></p></section>
<section id="pros"><h2 data-i="hPros"></h2><div class="cards" id="prosList"></div></section>
<section id="cons"><h2 data-i="hCons"></h2><div class="cards" id="consList"></div></section>
<section id="review"><div class="panel"><blockquote data-i="quote"></blockquote><cite data-i="cite"></cite></div></section>
<section id="buy"><h2 data-i="hBuy"></h2><div class="price" id="price"></div><ol id="steps"></ol><a class="btn" href="#" rel="noopener" data-i="store"></a></section>
<section id="contact"><div class="panel"><h2 data-i="hContact"></h2><p data-i="contactP"></p><a class="btn" href="mailto:you@example.com">you@example.com</a></div></section>
<footer>© 2026 Aura One workshop project</footer>

<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script>
(function(){
var $=function(s){return document.querySelector(s)},$$=function(s){return [].slice.call(document.querySelectorAll(s))};
var clamp=function(v,a,b){return Math.max(a,Math.min(b,v))};
var L={
th:{title:"Aura One – หูฟังครอบหูตัดเสียงรบกวน",desc:"หน้าแนะนำหูฟัง Aura One เลือกดีไซน์และสีได้ พร้อมโมเดล 3 มิติ",
 h1:"เสียงชัด เงียบจริง<br>ใส่สบายทั้งวัน",heroP:"หูฟังครอบหูไร้สายสำหรับคนทำงานและคนเดินทาง เลือกดีไซน์และสีที่ใช่ แล้วหมุนดูได้รอบด้าน",
 hint:"ลากเพื่อหมุน เลื่อนล้อเมาส์หรือหยิกสองนิ้วเพื่อซูม",lblDesign:"ดีไซน์",lblColor:"สี",colorLbl:"สี",
 designs:{air:"Air",studio:"Studio",flex:"Flex"},dd:{air:"บางเบา ใส่สบายทั้งวัน",studio:"ถ้วยหูใหญ่ เสียงเต็มอิ่ม",flex:"โครงปรับได้ ทนทาน"},
 colors:{graphite:"กราไฟต์",pearl:"ขาวมุก",sand:"ทราย",sage:"เขียวเสจ",blue:"ฟ้าอ่อน"},
 zin:"ซูมเข้า",zout:"ซูมออก",zreset:"รีเซ็ตมุมมอง",stage:"โมเดล 3 มิติของหูฟัง Aura One ลากเพื่อหมุน",
 cta:"ดูวิธีซื้อ",hDetails:"รายละเอียด",hPros:"ข้อดี",hCons:"ข้อเสีย",hBuy:"วิธีซื้อ",hContact:"ติดต่อ",
 note:"ข้อมูลในหน้านี้เป็นตัวอย่าง ให้แก้เป็นสเปกจริงของหูฟังที่คุณเลือก",
 spec:[["ประเภท","ครอบหู ไร้สาย (Bluetooth 5.3)"],["ตัดเสียงรบกวน","ANC ปรับระดับได้"],["แบตเตอรี่","ใช้งานได้ประมาณ 40 ชั่วโมง"],["ชาร์จ","USB-C ชาร์จ 10 นาที ใช้ได้ราว 4 ชั่วโมง"],["น้ำหนัก","ประมาณ 250 กรัม"],["ไมโครโฟน","4 ไมค์ สำหรับโทรและประชุม"]],
 pros:[["ใส่สบาย","น้ำหนักเบา ฟองน้ำนุ่ม ใส่หลายชั่วโมงไม่ปวดหู"],["ตัดเสียงได้ดี","เสียงเครื่องยนต์และแอร์เบาลงชัดเจน"],["แบตอึด","ชาร์จสัปดาห์ละครั้งก็พอ"],["เสียงสมดุล","เสียงร้องชัด เบสแน่นแต่ไม่กลบเสียงอื่น"],["เชื่อมต่อ 2 อุปกรณ์","สลับมือถือกับคอมได้ทันที"]],
 cons:[["ไม่กันน้ำ","ไม่เหมาะกับการออกกำลังกายหนักหรือโดนฝน"],["พับเก็บได้จำกัด","พับแล้วยังกินที่ในกระเป๋าพอสมควร"],["ราคา","สูงกว่าหูฟังระดับเริ่มต้นหลายรุ่น"]],
 quote:"“ใช้ทำงานทุกวันมาหลายเดือน เปิดปุ๊บโลกเงียบปั๊บ ใส่ทั้งวันแล้วยังไม่รู้สึกว่าใส่อยู่”",cite:"ชื่อของคุณ ผู้ใช้งานจริง ให้ใส่รีวิวของคุณเองแทนข้อความนี้",
 steps:[["เลือกร้านที่เชื่อถือได้","เช่น ร้านทางการของแบรนด์ หรือร้านที่มีรีวิวดี"],["เทียบราคา","ดูโปรโมชันและระยะเวลารับประกัน"],["เก็บหลักฐานการซื้อ","เพื่อใช้เคลมประกัน"]],
 store:"ไปที่หน้าร้าน",contactP:"สงสัยเรื่องการใช้งานหรืออยากให้ช่วยเลือกรุ่น ส่งข้อความมาได้เลย"},
en:{title:"Aura One – Noise-cancelling over-ear headphones",desc:"Aura One headphones: pick a design and colour, with an interactive 3D model.",
 h1:"Clear sound. True quiet.<br>Comfortable all day.",heroP:"Wireless over-ear headphones for people who work and commute. Pick your design and colour, then look at it from every angle.",
 hint:"Drag to rotate. Scroll or pinch to zoom.",lblDesign:"Design",lblColor:"Colour",colorLbl:"Colour",
 designs:{air:"Air",studio:"Studio",flex:"Flex"},dd:{air:"Slim and light for all-day wear",studio:"Large cups, full sound",flex:"Adjustable, built to last"},
 colors:{graphite:"Graphite",pearl:"Pearl",sand:"Sand",sage:"Sage",blue:"Mist blue"},
 zin:"Zoom in",zout:"Zoom out",zreset:"Reset view",stage:"3D model of Aura One headphones. Drag to rotate.",
 cta:"How to buy",hDetails:"Details",hPros:"Pros",hCons:"Cons",hBuy:"How to buy",hContact:"Contact",
 note:"This content is a sample. Replace it with the real specs of your headphones.",
 spec:[["Type","Over-ear, wireless (Bluetooth 5.3)"],["Noise cancelling","Adjustable ANC"],["Battery","About 40 hours"],["Charging","USB-C, 10 minutes gives about 4 hours"],["Weight","About 250 g"],["Microphone","4 microphones for calls and meetings"]],
 pros:[["Comfortable","Light, with soft cushions. No ear pain after hours of wear."],["Strong noise cancelling","Engine and air-con noise drop clearly."],["Long battery","One charge a week is enough."],["Balanced sound","Clear vocals, tight bass that does not drown the rest."],["Two devices at once","Switch between phone and computer instantly."]],
 cons:[["Not water resistant","Not suited to hard workouts or rain."],["Limited folding","Still takes up space in a bag when folded."],["Price","Higher than many entry-level headphones."]],
 quote:"“I have used it for work every day for months. Switch it on and the world goes quiet. After a full day I forget I am wearing it.”",cite:"Your name, real user. Replace this with your own review.",
 steps:[["Pick a trusted store","Such as the brand’s official shop or a well-reviewed seller."],["Compare prices","Check promotions and warranty length."],["Keep your receipt","You will need it for warranty claims."]],
 store:"Go to the store",contactP:"Questions about using it, or need help choosing a model? Send a message."}
};
var PRICE={air:[4990,149],studio:[7990,229],flex:[6490,189]};
var HEX={graphite:0x2b2d31,pearl:0xecebe7,sand:0xd6c4a8,sage:0x9db3a1,blue:0x8ea8c8};
var lang="th",design="air",color="graphite";
try{if(localStorage.getItem("lang")==="en")lang="en"}catch(e){}

function render(){
  var t=L[lang];
  document.documentElement.lang=lang;document.title=t.title;
  $("meta[name=description]").setAttribute("content",t.desc);
  $$("[data-i]").forEach(function(e){e.innerHTML=t[e.getAttribute("data-i")]});
  $$("[data-aria]").forEach(function(e){e.setAttribute("aria-label",t[e.getAttribute("data-aria")])});
  $("#lang").textContent=lang==="th"?"EN":"TH";
  $("#specs").innerHTML=t.spec.map(function(r){return "<dt>"+r[0]+"</dt><dd>"+r[1]+"</dd>"}).join("");
  var card=function(a){return "<article><h3>"+a[0]+"</h3><p>"+a[1]+"</p></article>"};
  $("#prosList").innerHTML=t.pros.map(card).join("");
  $("#consList").innerHTML=t.cons.map(card).join("");
  $("#steps").innerHTML=t.steps.map(function(a){return "<li><b>"+a[0]+"</b> "+a[1]+"</li>"}).join("");
  $$("[data-d]").forEach(function(b){var k=b.getAttribute("data-d");b.textContent=t.designs[k];b.setAttribute("aria-pressed",k===design)});
  $$("[data-c]").forEach(function(b){var k=b.getAttribute("data-c");b.setAttribute("aria-label",t.colors[k]);b.title=t.colors[k];b.setAttribute("aria-pressed",k===color)});
  $("#cap").textContent="Aura One "+t.designs[design]+" · "+t.dd[design]+" · "+t.colorLbl+": "+t.colors[color];
  var p=PRICE[design];$("#price").textContent=lang==="th"?"฿"+p[0].toLocaleString("en-US"):"$"+p[1];
}
$("#lang").addEventListener("click",function(){lang=lang==="th"?"en":"th";try{localStorage.setItem("lang",lang)}catch(e){}render()});

/* ---------- 3D ---------- */
var api={design:function(){},color:function(){},zoom:function(){}};
(function(){
  var box=$("#stage");
  if(!window.THREE){box.innerHTML="<p style='padding:40px;text-align:center;margin:auto'>3D unavailable</p>";return;}
  var scene=new THREE.Scene(),camera=new THREE.PerspectiveCamera(35,1,.1,100);
  var renderer=new THREE.WebGLRenderer({antialias:true,alpha:true});
  renderer.setPixelRatio(Math.min(devicePixelRatio,2));box.appendChild(renderer.domElement);
  scene.add(new THREE.HemisphereLight(0xffffff,0xaaaaaa,1));
  var key=new THREE.DirectionalLight(0xffffff,.8);key.position.set(3,5,6);scene.add(key);
  var fill=new THREE.DirectionalLight(0xffffff,.35);fill.position.set(-5,1,-3);scene.add(fill);
  var shell=new THREE.MeshStandardMaterial({color:HEX.graphite,roughness:.42,metalness:.1});
  var soft=new THREE.MeshStandardMaterial({color:0x3a3d42,roughness:.9});
  var metal=new THREE.MeshStandardMaterial({color:0xc9ced6,roughness:.3,metalness:.8});
  var led=new THREE.MeshStandardMaterial({color:0x2f5bff,emissive:0x1030aa,emissiveIntensity:.6});
  var g=new THREE.Group(),m=new THREE.Group();g.add(m);scene.add(g);
  var P={
    air:{bR:1.5,bT:.06,cR:.55,cH:.3,sy:1.15,pad:0,ring:0,yoke:0,cy:.27},
    studio:{bR:1.55,bT:.11,cR:.68,cH:.5,sy:1,pad:1,ring:1,yoke:0,cy:.21},
    flex:{bR:1.45,bT:.09,cR:.6,cH:.4,sy:1.25,pad:0,ring:0,yoke:1,cy:.02}
  };
  function add(geo,mat,x,y,z,rx,ry,rz,sx,sy,sz){var o=new THREE.Mesh(geo,mat);o.position.set(x,y,z);o.rotation.set(rx||0,ry||0,rz||0);o.scale.set(sx||1,sy||1,sz||1);m.add(o);return o}
  function build(k){
    while(m.children.length){var c=m.children.pop();c.geometry.dispose()}
    var p=P[k],H=Math.PI/2,cupY=.12-p.cR*p.sy-(p.yoke?.07:0);
    m.position.y=-p.cy;
    add(new THREE.TorusGeometry(p.bR,p.bT,20,80,Math.PI),shell,0,.1,0);
    if(p.pad)add(new THREE.TorusGeometry(p.bR-.12,.12,16,60,Math.PI*.55),soft,0,.1,0,0,0,Math.PI*.225,1,1,1.15);
    [-1,1].forEach(function(s){
      add(new THREE.CylinderGeometry(p.cR,p.cR,p.cH,48),shell,s*p.bR,cupY,0,0,0,H,p.sy,1,1);
      add(new THREE.CylinderGeometry(p.cR*.72,p.cR*.72,.05,48),metal,s*(p.bR+p.cH/2),cupY,0,0,0,H,p.sy,1,1);
      add(new THREE.SphereGeometry(.05,16,16),led,s*(p.bR+p.cH/2+.03),cupY+p.cR*p.sy*.55,0);
      add(new THREE.TorusGeometry(p.cR*.78,.17,20,48),soft,s*(p.bR-p.cH/2-.04),cupY,0,0,H,0,1,p.sy,1);
      if(p.ring)add(new THREE.TorusGeometry(p.cR*.92,.03,12,48),metal,s*(p.bR+p.cH/2),cupY,0,0,H,0,1,1,1);
      if(p.yoke){var R=p.cR*p.sy+.06;add(new THREE.TorusGeometry(R,.05,12,40,Math.PI),metal,s*p.bR,cupY,0,0,H,0,(p.cR+.06)/R,1,1)}
      else add(new THREE.BoxGeometry(.1,.4,.14),metal,s*p.bR,.0,0);
    });
  }
  var rotY=.6,rotX=.1,auto=true,zt=1,zc=1,base=8.5,idle=0,ptr={},pd=0;
  var still=matchMedia("(prefers-reduced-motion:reduce)").matches;
  function size(){var w=box.clientWidth,h=box.clientHeight||1;renderer.setSize(w,h);camera.aspect=w/h;camera.updateProjectionMatrix();base=Math.max(8.5,8.5/camera.aspect)}
  new ResizeObserver(size).observe(box);size();
  function pdist(){var k=Object.keys(ptr);if(k.length<2)return 0;var a=ptr[k[0]],b=ptr[k[1]];return Math.hypot(a.x-b.x,a.y-b.y)}
  box.addEventListener("pointerdown",function(e){box.setPointerCapture(e.pointerId);ptr[e.pointerId]={x:e.clientX,y:e.clientY};auto=false;clearTimeout(idle);pd=pdist()});
  box.addEventListener("pointermove",function(e){var p=ptr[e.pointerId];if(!p)return;var n=Object.keys(ptr).length;
    if(n===1){rotY+=(e.clientX-p.x)*.01;rotX=clamp(rotX+(e.clientY-p.y)*.006,-.7,.7)}
    p.x=e.clientX;p.y=e.clientY;
    if(n===2){var d=pdist();if(pd&&d)zt=clamp(zt*pd/d,.4,1.6);pd=d}});
  function up(e){delete ptr[e.pointerId];pd=0;if(!Object.keys(ptr).length){idle=setTimeout(function(){if(!still)auto=true},2500)}}
  box.addEventListener("pointerup",up);box.addEventListener("pointercancel",up);
  box.addEventListener("wheel",function(e){e.preventDefault();zt=clamp(zt*Math.exp(e.deltaY*.0015),.4,1.6)},{passive:false});
  api.design=build;
  api.color=function(k){shell.color.setHex(HEX[k]);shell.roughness=k==="pearl"?.5:.42};
  api.zoom=function(a){if(a==="in")zt=clamp(zt*.78,.4,1.6);else if(a==="out")zt=clamp(zt/.78,.4,1.6);else{zt=1;rotY=.6;rotX=.1}};
  build(design);api.color(color);
  (function loop(){
    if(auto&&!still)rotY+=.005;
    zc+=(zt-zc)*.12;camera.position.set(0,.3*zc,base*zc);camera.lookAt(0,0,0);
    g.rotation.y=rotY;g.rotation.x=rotX;
    renderer.render(scene,camera);requestAnimationFrame(loop);
  })();
})();

document.addEventListener("click",function(e){
  var b=e.target.closest("button");if(!b)return;
  if(b.hasAttribute("data-d")){design=b.getAttribute("data-d");api.design(design);render()}
  else if(b.hasAttribute("data-c")){color=b.getAttribute("data-c");api.color(color);render()}
  else if(b.hasAttribute("data-z"))api.zoom(b.getAttribute("data-z"));
});
render();
})();
</script>
</body>
</html>
