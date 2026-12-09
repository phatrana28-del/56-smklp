
<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>SECRET STORE</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=Kanit:wght@300;400;500;600;700;800&display=swap');
:root{--bg:#080810;--panel:#141421;--text:#fff;--muted:#aaa;--accent:#ff315c}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--text);font-family:Kanit,sans-serif;overflow-x:hidden}
button,input,textarea,select{font:inherit}
button{cursor:pointer;border:0;border-radius:10px;padding:10px 15px;background:linear-gradient(110deg,#ff315c,#a52cff,#258cff);color:white;font-weight:600}
button:disabled{opacity:.4;cursor:not-allowed}
input,textarea,select{width:100%;padding:12px;background:#090914;color:white;border:1px solid #39394d;border-radius:9px;margin:5px 0 12px}
textarea{min-height:75px}
.rainbow{background:linear-gradient(90deg,red,orange,yellow,lime,cyan,#a855f7,red);background-size:300%;color:transparent;background-clip:text;animation:rainbow 5s linear infinite}
@keyframes rainbow{to{background-position:300%}}
@keyframes glow{50%{box-shadow:0 0 20px #b12cff}}
@keyframes spin{to{transform:rotate(360deg)}}
@keyframes pop{0%{transform:scale(.4);opacity:0}70%{transform:scale(1.15)}100%{transform:scale(1);opacity:1}}
header{position:sticky;top:0;z-index:5;background:#090912ed;backdrop-filter:blur(15px);border-bottom:1px solid #333;padding:12px 4%;display:flex;align-items:center;justify-content:space-between;gap:10px;flex-wrap:wrap}
.logo{font-size:25px;font-weight:800}
nav{display:flex;gap:7px;flex-wrap:wrap}
nav button{padding:8px 12px;font-size:13px}
.wrap{width:min(1100px,94%);margin:20px auto}
.hero{border:1px solid #7139a5;border-radius:18px;overflow:hidden;position:relative;background:linear-gradient(120deg,#19102c,#101020,#24102b);padding:35px 20px;text-align:center;animation:glow 5s infinite}
.hero img{width:100%;max-height:260px;object-fit:cover;border-radius:12px;margin-bottom:15px}
.hero h1{font-size:clamp(32px,7vw,58px);margin:5px}
.stats,.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(155px,1fr));gap:12px;margin:18px 0}
.card,.stat{background:var(--panel);border:1px solid #38304d;border-radius:14px;padding:15px;min-width:0}
.stat{text-align:center}
.stat strong{display:block;font-size:23px;color:#d79aff}
.product{overflow:hidden;border:1px solid #693e88;animation:glow 6s infinite}
.product img{width:100%;height:165px;object-fit:cover;border-radius:9px;background:#222}
.product h3{margin:10px 0 3px}
.muted{color:var(--muted);font-size:13px}
.price{color:#ffda72;font-weight:700;font-size:18px}
.row{display:flex;gap:8px;flex-wrap:wrap;align-items:center}
.row>*{flex:1}
.section{margin:25px 0}
.section h2{border-left:4px solid #c54cff;padding-left:10px}
.hidden{display:none!important}
.small{font-size:12px}
footer{text-align:center;color:#888;padding:35px}
.modal{position:fixed;inset:0;background:#000c;z-index:20;display:grid;place-items:center;padding:15px}
.modalbox{background:#171725;border:1px solid #8e4bd3;border-radius:16px;padding:22px;width:min(440px,100%);max-height:90vh;overflow:auto}
.notice{position:fixed;bottom:15px;left:50%;transform:translateX(-50%);z-index:40;background:#28213c;border:1px solid #aa5cff;padding:12px 20px;border-radius:12px;display:none}
.check{font-size:55px;color:#36e98a;animation:pop .6s}
.maintenance{position:fixed;inset:0;z-index:50;background:radial-gradient(circle,#241438,#07070d 70%);display:grid;place-items:center;text-align:center;padding:20px}
.maintenance .box{width:min(500px,100%);padding:25px;border:1px solid #b34cff;border-radius:20px;background:#12121eeF}
.admin{border:1px solid #a74cff}
.tag{background:#29223b;border-radius:20px;padding:4px 10px;font-size:12px}
hr{border-color:#333}
</style>
</head>
<body>
<header>
 <div class="logo rainbow">✦ SECRET STORE ✦</div>
 <nav>
  <button onclick="showPage('shop')">หน้าร้าน</button>
  <button onclick="showPage('mail')">จดหมาย <span id="mailCount">0</span></button>
  <button onclick="showPage('wallet')">กระเป๋า</button>
  <button onclick="showPage('chat')">แชท</button>
  <button onclick="showPage('wheel')">วงล้อ</button>
  <button onclick="showPage('adminLogin')">เข้าสู่ระบบ</button>
 </nav>
</header>
<main class="wrap" id="main">
 <section id="shopPage">
  <div class="hero" id="hero">
   <div id="bannerArea"></div>
   <h1 class="rainbow" id="shopTitle">SECRET STORE</h1>
   <p id="welcome">ยินดีต้อนรับสู่ร้าน SECRET STORE</p>
   <div class="row">
    <span class="tag">เครดิต <b id="topBalance">30</b></span>
    <span class="tag">ผู้เข้าชม <b id="visitors">1953010</b></span>
    <span class="tag">ขายแล้ว <b id="sales">3729582</b></span>
   </div>
  </div>
  <div class="stats">
   <div class="stat">ผู้เข้าชมทั้งหมด<strong id="statVisitors">1,953,010</strong></div>
   <div class="stat">สินค้าที่ขายแล้ว<strong id="statSales">3,729,582</strong></div>
   <div class="stat">เครดิตของคุณ<strong id="statBalance">30</strong></div>
  </div>
  <section class="section">
   <h2>สินค้าในร้าน</h2>
   <div id="products" class="grid"></div>
  </section>
  <section class="section card">
   <h2>🔑 แลกรับเครดิตด้วยคีย์</h2>
   <input id="redeemInput" placeholder="กรอกคีย์รับเครดิต">
   <button onclick="redeemKey()">ยืนยันรับเครดิต</button>
  </section>
  <section class="section card">
   <h2>🎁 ขอคีย์จากร้าน</h2>
   <p class="muted">ขอคีย์ได้ตามเวลาที่ผู้ดูแลกำหนด</p>
   <button onclick="requestKey()">ขอคีย์</button>
  </section>
 </section>

 <section id="mailPage" class="hidden">
  <h2>📩 จดหมายของฉัน</h2><div id="mailList"></div>
 </section>

 <section id="walletPage" class="hidden">
  <h2>💰 กระเป๋าเครดิต</h2>
  <div class="card"><p>เครดิตปัจจุบัน</p><h1 class="rainbow" id="walletBalance">30</h1></div>
  <h3>แลกคีย์เติมเครดิต</h3>
  <input id="walletKey" placeholder="ใส่คีย์">
  <button onclick="redeemWallet()">ยืนยัน</button>
 </section>

 <section id="chatPage" class="hidden">
  <h2>💬 ติดต่อแอดมิน</h2>
  <div class="card">
   <input id="chatName" placeholder="ชื่อผู้ใช้">
   <div id="chatMessages"></div>
   <textarea id="chatText" placeholder="พิมพ์ข้อความ..."></textarea>
   <button onclick="sendChat()">ส่งข้อความ</button>
   <button onclick="sendIssue()">แจ้งปัญหา</button>
  </div>
 </section>

 <section id="wheelPage" class="hidden">
  <h2>🎡 วงล้อรางวัล</h2>
  <div class="card" style="text-align:center">
   <div id="wheelVisual" style="font-size:65px">🎡</div>
   <p>หมุนได้วันละ 1 ครั้ง</p>
   <button onclick="spinWheel()">หมุนวงล้อ</button>
   <p id="wheelResult"></p>
   <div id="prizeList"></div>
  </div>
 </section>

 <section id="adminLoginPage" class="hidden">
  <div class="card" style="max-width:400px;margin:40px auto;text-align:center">
   <h2 class="rainbow">เข้าสู่ระบบผู้ดูแล</h2>
   <input type="password" id="adminPass" placeholder="รหัสผ่าน">
   <button onclick="adminLogin()">ยืนยัน</button>
  </div>
 </section>

 <section id="adminPage" class="hidden">
  <h2 class="rainbow">✦ SECRET ADMIN PANEL ✦</h2>
  <div class="row">
   <button onclick="adminTab('products')">สินค้า</button>
   <button onclick="adminTab('keys')">สร้างคีย์</button>
   <button onclick="adminTab('settings')">ตั้งค่าเว็บ</button>
   <button onclick="adminTab('maintenance')">ปิดปรับปรุง</button>
   <button onclick="adminTab('users')">ผู้ใช้/แชท</button>
   <button onclick="adminTab('wheel')">ตั้งวงล้อ</button>
  </div>
  <div id="adminProducts" class="card admin">
   <h3>เพิ่มสินค้า</h3>
   <input id="pName" placeholder="ชื่อสินค้า">
   <textarea id="pDesc" placeholder="รายละเอียด"></textarea>
   <input id="pPrice" type="number" placeholder="ราคาเครดิต">
   <input id="pImage" placeholder="ลิงก์รูปภาพ">
   <label>หรือเลือกรูปจากมือถือ</label><input id="pUpload" type="file" accept="image/*">
   <input id="pLink1" placeholder="ลิงก์สินค้า 1">
   <input id="pLink2" placeholder="ลิงก์สินค้า 2">
   <input id="pKey1" placeholder="Key สินค้า 1">
   <input id="pKey2" placeholder="Key สินค้า 2">
   <input id="pStock" type="number" value="99" placeholder="จำนวนสินค้า">
   <button onclick="addProduct()">บันทึกสินค้า</button>
   <hr><h3>รายการสินค้า</h3><div id="adminProductList"></div>
  </div>

  <div id="adminKeys" class="card admin hidden">
   <h3>สร้างคีย์เครดิตอัตโนมัติ</h3>
   <input id="keyAmount" type="number" placeholder="เครดิตต่อคีย์">
   <input id="keyCount" type="number" placeholder="จำนวนคีย์">
   <input id="keyUses" type="number" value="1" placeholder="จำนวนผู้ใช้ต่อคีย์">
   <button onclick="generateKeys()">สร้างคีย์</button>
   <button onclick="copyAllKeys()">คัดลอกคีย์ทั้งหมด</button>
   <textarea id="generatedKeys" readonly placeholder="คีย์ที่สร้างจะแสดงที่นี่"></textarea>
   <hr><h3>คีย์ทั้งหมด</h3><div id="keyList"></div>
  </div>

  <div id="adminSettings" class="card admin hidden">
   <h3>ตั้งค่าร้าน</h3>
   <input id="setTitle" placeholder="ชื่อร้าน">
   <input id="setWelcome" placeholder="ข้อความต้อนรับ">
   <input id="setBanner1" placeholder="ลิงก์แบนเนอร์ 1">
   <input id="setBanner2" placeholder="ลิงก์แบนเนอร์ 2">
   <input id="setVisitors" type="number" placeholder="จำนวนผู้เข้าชมเริ่มต้น">
   <input id="setSales" type="number" placeholder="ยอดขายเริ่มต้น">
   <input id="setColor" type="color" value="#ff315c">
   <input id="setAdminPass" type="password" placeholder="เปลี่ยนรหัสแอดมิน">
   <input id="setSecret" type="password" placeholder="รหัสผ่านลัดผ่านหน้าปรับปรุง">
   <button onclick="saveSettings()">บันทึกการตั้งค่า</button>
  </div>

  <div id="adminMaintenance" class="card admin hidden">
   <h3>🚧 ระบบปิดปรับปรุง</h3>
   <textarea id="maintMessage" placeholder="ข้อความปิดปรับปรุง"></textarea>
   <input id="maintTime" type="number" value="10" placeholder="จำนวนเวลา">
   <select id="maintUnit">
    <option value="1000">วินาที</option><option value="60000">นาที</option>
    <option value="3600000">ชั่วโมง</option><option value="86400000">วัน</option>
   </select>
   <button onclick="startMaintenance()">เปิดโหมดปิดปรับปรุง</button>
   <button onclick="stopMaintenance()">ปิดโหมดปรับปรุง</button>
  </div>

  <div id="adminUsers" class="card admin hidden">
   <h3>ข้อความจากลูกค้า</h3><div id="adminChats"></div>
   <h3>ประวัติการใช้งาน</h3><div id="logs"></div>
  </div>

  <div id="adminWheel" class="card admin hidden">
   <h3>ตั้งค่าวงล้อ</h3>
   <textarea id="wheelConfig" placeholder="ใส่รางวัล รูปแบบ: จำนวนเงิน,เปอร์เซ็นต์ ต่อบรรทัด"></textarea>
   <button onclick="saveWheel()">บันทึกรางวัล</button>
   <p class="muted">ระบบตัวอย่างจะสุ่มจากเปอร์เซ็นต์ที่ตั้งไว้</p>
  </div>
  <button onclick="showPage('shop')">กลับหน้าร้าน</button>
 </section>
</main>

<div id="maintenanceScreen" class="maintenance hidden">
 <div class="box">
  <h1 class="rainbow">🚧 ปิดปรับปรุงเว็บไซต์</h1>
  <p id="maintenanceMessage">ขณะนี้เว็บไซต์กำลังปรับปรุง</p>
  <h2 id="countdown">00:00:00</h2>
  <hr>
  <h3>เข้าก่อนกำหนดด้วยรหัสลับ</h3>
  <input type="password" id="bypassPass" placeholder="กรอกรหัสลับ">
  <button onclick="bypassMaintenance()">ยืนยัน</button>
  <p id="bypassStatus"></p>
 </div>
</div>
<div id="modal" class="modal hidden"><div class="modalbox" id="modalContent"></div></div>
<div id="notice" class="notice"></div>

<script>
const $=id=>document.getElementById(id);
const defaultData={
 balance:30,products:[],mails:[],keys:[],logs:[],chats:[],
 title:"SECRET STORE",welcome:"ยินดีต้อนรับสู่ร้าน SECRET STORE",
 visitors:1953010,sales:3729582,adminPass:"admin123",secretPass:"we123",
 banner1:"",banner2:"",color:"#ff315c",maintenance:null,
 prizes:[{name:"0 เครดิต",value:0,weight:99.98},{name:"100 เครดิต",value:100,weight:.01},{name:"10000 เครดิต",value:10000,weight:.01}],
 lastSpin:"",requestAt:0,bannedUntil:0
};
let data;
try{data={...defaultData,...JSON.parse(localStorage.getItem("secretStoreData")||"{}")}}catch(e){data={...defaultData}}
let currentPage="shop";
let admin=false;
function save(){localStorage.setItem("secretStoreData",JSON.stringify(data));refresh()}
function escapeHTML(s){return String(s??"").replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]))}
function notify(s){$("notice").textContent=s;$("notice").style.display="block";setTimeout(()=>$("notice").style.display="none",2600);speak(s)}
function speak(s){try{let u=new SpeechSynthesisUtterance(s);u.lang="th-TH";speechSynthesis.speak(u)}catch(e){}}
function sound(){try{let c=new AudioContext(),o=c.createOscillator(),g=c.createGain();o.connect(g);g.connect(c.destination);o.frequency.value=650;g.gain.value=.04;o.start();o.stop(c.currentTime+.06)}catch(e){}}
document.addEventListener("click",e=>{if(e.target.closest("button"))sound()});
function showPage(p){
 if(p==="adminPage"&&!admin)p="adminLogin";
 currentPage=p;
 ["shop","mail","wallet","chat","wheel","adminLogin","admin"].forEach(x=>$(x+"Page").classList.toggle("hidden",x!==p));
 if(p==="admin")refreshAdmin();
 if(p==="mail")renderMails();
 if(p==="chat")renderChats();
 if(p==="wheel")renderPrizes();
 window.scrollTo(0,0);
}
function refresh(){
 $("topBalance").textContent=data.balance;$("statBalance").textContent=data.balance;$("walletBalance").textContent=data.balance;
 $("mailCount").textContent=data.mails.length;
 $("shopTitle").textContent=data.title;$("welcome").textContent=data.welcome;
 $("visitors").textContent=Number(data.visitors).toLocaleString();
 $("statVisitors").textContent=Number(data.visitors).toLocaleString();
 $("sales").textContent=Number(data.sales).toLocaleString();
 $("statSales").textContent=Number(data.sales).toLocaleString();
 document.documentElement.style.setProperty("--accent",data.color);
 $("bannerArea").innerHTML=[data.banner1,data.banner2].filter(Boolean).map(x=>`<img src="${escapeHTML(x)}" alt="แบนเนอร์">`).join("");
 renderProducts();renderMails();
 if(currentPage==="admin")refreshAdmin();
}
function renderProducts(){
 $("products").innerHTML=data.products.length?data.products.map((p,i)=>`
 <article class="card product">
 ${p.image?`<img src="${escapeHTML(p.image)}" alt="">`:"<div style='height:165px;display:grid;place-items:center;font-size:50px'>🎮</div>"}
 <h3>${escapeHTML(p.name)}</h3><p class="muted">${escapeHTML(p.desc)}</p>
 <div class="price">${Number(p.price)} เครดิต</div>
 <p class="muted">คงเหลือ ${p.stock===-1?"ไม่จำกัด":p.stock}</p>
 <button style="width:100%" onclick="buyProduct(${i})">ซื้อสินค้า</button>
 </article>`).join(""):"<p class='muted'>ยังไม่มีสินค้า กรุณารอสินค้าใหม่</p>";
}
function addProduct(){
 let name=$("pName").value.trim(),price=Number($("pPrice").value),stock=Number($("pStock").value);
 if(!name||price<0||!Number.isFinite(price)){notify("กรอกข้อมูลสินค้าให้ครบ");return}
 let image=$("pImage").value.trim();
 let file=$("pUpload").files[0];
 const finish=img=>{
 data.products.push({name,desc:$("pDesc").value,price,image:img,link1:$("pLink1").value,link2:$("pLink2").value,key1:$("pKey1").value,key2:$("pKey2").value,stock:stock>0?stock:-1});
 save();notify("เพิ่มสินค้าแล้ว");
 ["pName","pDesc","pPrice","pImage","pLink1","pLink2","pKey1","pKey2"].forEach(x=>$(x).value="");
 $("pUpload").value="";
 };
 if(file){let r=new FileReader();r.onload=()=>finish(r.result);r.readAsDataURL(file)}else finish(image);
}
function buyProduct(i){
 let p=data.products[i];
 if(!p||data.balance<p.price){notify("เครดิตไม่เพียงพอ");return}
 if(p.stock===0){notify("สินค้าหมด");return}
 if(!confirm("ยืนยันซื้อ "+p.name+" ราคา "+p.price+" เครดิต?"))return;
 data.balance-=p.price;
 if(p.stock>0)p.stock--;
 save();
 let box=$("modalContent");
 $("modal").classList.remove("hidden");
 box.innerHTML=`<div style="text-align:center"><h2>กำลังดำเนินการ</h2><div id="buyTimer" style="font-size:35px">5</div><div class="check hidden" id="buyCheck">✓</div><p>กรุณารอสักครู่ ระบบกำลังจัดส่งสินค้า</p></div>`;
 let n=5;let t=setInterval(()=>{
 n--;$("buyTimer").textContent=n;
 if(n<=0){clearInterval(t);$("buyTimer").classList.add("hidden");$("buyCheck").classList.remove("hidden");
 setTimeout(()=>{
 data.mails.unshift({title:"คำสั่งซื้อ: "+p.name,body:"ขอบคุณที่สั่งซื้อสินค้า",link1:p.link1,link2:p.link2,key1:p.key1,key2:p.key2,date:new Date().toLocaleString("th-TH"),delivered:true});
 data.sales++;save();$("modal").classList.add("hidden");notify("จัดส่งสินค้าไปยังจดหมายแล้ว");
 },1000)}
 },1000);
}
function renderMails(){
 $("mailList").innerHTML=data.mails.length?data.mails.map((m,i)=>`
 <div class="card"><h3>📩 ${escapeHTML(m.title)}</h3><p>${escapeHTML(m.body)}</p><small>${escapeHTML(m.date)}</small>
 ${[["ลิงก์ 1",m.link1],["ลิงก์ 2",m.link2],["Key 1",m.key1],["Key 2",m.key2]].filter(x=>x[1]).map(x=>`<p>${x[0]}: <button onclick="copyText(${JSON.stringify(x[1])})">คัดลอก</button></p>`).join("")}
 </div>`).join(""):"<p>ยังไม่มีจดหมาย</p>";
}
function copyText(t){navigator.clipboard?.writeText(t).then(()=>notify("คัดลอกแล้ว")).catch(()=>notify("ไม่สามารถคัดลอกได้"))}
function redeemKey(){
 let k=$("redeemInput").value.trim();if(!k)return;
 let x=data.keys.find(x=>x.code===k&&x.used<x.uses);
 if(!x){notify("คีย์ไม่ถูกต้องหรือใช้ครบแล้ว");return}
 x.used++;data.balance+=x.amount;data.logs.unshift("ใช้คีย์ "+k+" รับ "+x.amount+" เครดิต");
 $("redeemInput").value="";save();notify("เติมเครดิตสำเร็จ "+x.amount);
}
function redeemWallet(){$("redeemInput").value=$("walletKey").value;redeemKey();$("walletKey").value=""}
function randomCode(){let chars="ABCDEFGHJKLMNPQRSTUVWXYZ";let out="";for(let i=0;i<18;i++)out+=chars[Math.floor(Math.random()*chars.length)];return out}
function generateKeys(){
 let amount=Number($("keyAmount").value),count=Math.floor(Number($("keyCount").value)),uses=Math.floor(Number($("keyUses").value));
 if(amount<=0||count<1||count>5000||uses<1){notify("กรอกจำนวนและเครดิตให้ถูกต้อง (สูงสุด 5000 ต่อครั้ง)");return}
 let made=[];
 for(let i=0;i<count;i++){let code;do{code=randomCode()}while(data.keys.some(k=>k.code===code));data.keys.push({code,amount,uses,used:0});made.push(code)}
 $("generatedKeys").value=made.join("\n");save();notify("สร้างคีย์ "+count+" รายการแล้ว");
}
function copyAllKeys(){copyText(data.keys.map(k=>k.code).join("\n"))}
function requestKey(){
 let now=Date.now();if(now-data.requestAt<180000){notify("กรุณารออีก "+Math.ceil((180000-(now-data.requestAt))/1000)+" วินาที");return}
 data.requestAt=now;data.mails.unshift({title:"คำขอคีย์",body:"ได้รับคำขอแล้ว กรุณาติดต่อแอดมิน",date:new Date().toLocaleString("th-TH")});save();notify("ส่งคำขอแล้ว");
}
function sendChat(){
 let name=$("chatName").value.trim()||"ผู้ใช้",msg=$("chatText").value.trim();if(!msg)return;
 data.chats.push({name,msg,admin:false,date:new Date().toLocaleString("th-TH")});$("chatText").value="";save();renderChats();notify("ส่งข้อความแล้ว");
}
function sendIssue(){$("chatText").value="แจ้งปัญหา: "+$("chatText").value;sendChat()}
function renderChats(){
 $("chatMessages").innerHTML=data.chats.map(c=>`<p><b>${c.admin?"แอดมิน":escapeHTML(c.name)}</b>: ${escapeHTML(c.msg)} <small>${escapeHTML(c.date)}</small></p>`).join("")||"ยังไม่มีข้อความ";
}
function adminLogin(){
 if($("adminPass").value!==data.adminPass){notify("รหัสผ่านไม่ถูกต้อง");return}
 $("adminPass").value="";
 let n=5;$("modal").classList.remove("hidden");$("modalContent").innerHTML="<h2 style='text-align:center'>กำลังตรวจสอบ <span id='loginTimer'>5</span></h2>";
 let t=setInterval(()=>{n--;$("loginTimer").textContent=n;if(n<=0){clearInterval(t);$("modalContent").innerHTML="<div class='check' style='text-align:center'>✓</div><p style='text-align:center'>ยืนยันสำเร็จ</p>";setTimeout(()=>{$("modal").classList.add("hidden");admin=true;showPage("admin")},800)}},1000);
}
function adminTab(tab){
 ["products","keys","settings","maintenance","users","wheel"].forEach(x=>$("admin"+x.charAt(0).toUpperCase()+x.slice(1)).classList.toggle("hidden",x!==tab));
}
function refreshAdmin(){
 $("adminProductList").innerHTML=data.products.map((p,i)=>`<p>${escapeHTML(p.name)} • ${p.price} เครดิต <button onclick="deleteProduct(${i})">ลบ</button></p>`).join("");
 $("keyList").innerHTML=data.keys.slice(-100).map(k=>`<p>${k.code} • ${k.used}/${k.uses} <button onclick="copyText('${k.code}')">คัดลอก</button></p>`).join("");
 $("adminChats").innerHTML=data.chats.map((c,i)=>`<p><b>${escapeHTML(c.name)}</b>: ${escapeHTML(c.msg)} <button onclick="replyChat(${i})">ตอบกลับ</button></p>`).join("");
 $("logs").innerHTML=data.logs.slice(0,100).map(x=>`<p>${escapeHTML(x)}</p>`).join("");
 $("setTitle").value=data.title;$("setWelcome").value=data.welcome;
 $("setBanner1").value=data.banner1;$("setBanner2").value=data.banner2;
 $("setVisitors").value=data.visitors;$("setSales").value=data.sales;
 $("setColor").value=data.color;
}
function deleteProduct(i){if(confirm("ลบสินค้านี้?")){data.products.splice(i,1);save()}}
function replyChat(i){let msg=prompt("ข้อความตอบกลับ");if(msg){data.chats.push({name:"แอดมิน",msg,admin:true,date:new Date().toLocaleString("th-TH")});save();notify("ส่งคำตอบแล้ว")}}
function saveSettings(){
 data.title=$("setTitle").value||data.title;data.welcome=$("setWelcome").value;
 data.banner1=$("setBanner1").value;data.banner2=$("setBanner2").value;
 data.visitors=Number($("setVisitors").value)||data.visitors;data.sales=Number($("setSales").value)||data.sales;
 data.color=$("setColor").value;
 if($("setAdminPass").value)data.adminPass=$("setAdminPass").value;
 if($("setSecret").value)data.secretPass=$("setSecret").value;
 save();notify("บันทึกการตั้งค่าแล้ว");
}
function startMaintenance(){
 let time=Number($("maintTime").value)*Number($("maintUnit").value);
 if(!time||time<1000){notify("กรุณาตั้งเวลา");return}
 data.maintenance={end:Date.now()+time,message:$("maintMessage").value||"เว็บไซต์กำลังปรับปรุง"};
 save();notify("เปิดโหมดปิดปรับปรุงแล้ว");checkMaintenance();
}
function stopMaintenance(){data.maintenance=null;save();$("maintenanceScreen").classList.add("hidden");notify("เปิดเว็บไซต์แล้ว")}
function bypassMaintenance(){
 let n=5,pass=$("bypassPass").value;$("bypassStatus").textContent="กำลังตรวจสอบ 5";
 let t=setInterval(()=>{n--;$("bypassStatus").textContent="กำลังตรวจสอบ "+n;
 if(n<=0){clearInterval(t);if(pass===data.secretPass){$("bypassStatus").innerHTML="<span class='check'>✓</span> ถูกต้อง";$("maintenanceScreen").classList.add("hidden")}else{$("bypassStatus").innerHTML="<span style='color:red;font-size:35px'>✕</span> รหัสไม่ถูกต้อง";$("bypassPass").value=""}}
 },1000);
}
function checkMaintenance(){
 let m=data.maintenance;
 if(!m){$("maintenanceScreen").classList.add("hidden");return}
 if(Date.now()>=m.end){data.maintenance=null;save();$("maintenanceScreen").classList.add("hidden");return}
 $("maintenanceScreen").classList.remove("hidden");$("maintenanceMessage").textContent=m.message;
 let remain=Math.max(0,m.end-Date.now()),s=Math.floor(remain/1000);
 $("countdown").textContent=String(Math.floor(s/3600)).padStart(2,"0")+":"+String(Math.floor(s%3600/60)).padStart(2,"0")+":"+String(s%60).padStart(2,"0");
}
function renderPrizes(){$("prizeList").innerHTML=data.prizes.map(p=>`<p>${escapeHTML(p.name)} — ${p.weight}%</p>`).join("")}
function saveWheel(){
 let lines=$("wheelConfig").value.trim().split("\n"),prizes=[];
 for(let line of lines){let [value,weight]=line.split(",").map(Number);if(Number.isFinite(value)&&Number.isFinite(weight)&&weight>=0)prizes.push({name:value+" เครดิต",value,weight})}
 if(!prizes.length){notify("รูปแบบไม่ถูกต้อง");return}
 data.prizes=prizes;save();renderPrizes();notify("บันทึกวงล้อแล้ว");
}
function spinWheel(){
 let today=new Date().toDateString();if(data.lastSpin===today){notify("วันนี้คุณหมุนไปแล้ว");return}
 let total=data.prizes.reduce((s,p)=>s+p.weight,0);if(total<=0)return;
 let r=Math.random()*total,win=data.prizes.find(p=>(r-=p.weight)<=0)||data.prizes[data.prizes.length-1];
 $("wheelVisual").style.animation="spin 2s ease";
 setTimeout(()=>{$("wheelVisual").style.animation="";$("wheelResult").textContent="ผลรางวัล: "+win.name;if(win.value>0)data.balance+=win.value;data.lastSpin=today;data.mails.unshift({title:"รางวัลวงล้อ",body:win.name,date:new Date().toLocaleString("th-TH")});save();notify("วงล้อหยุดแล้ว")},2000);
}
setInterval(checkMaintenance,1000);
data.visitors++;
refresh();
checkMaintenance();
showPage("shop");
speak(data.welcome);
</script>
</body>
</html>
