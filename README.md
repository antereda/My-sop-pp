<!DOCTYPE html>
<html lang="am">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>ኦርደር እና ዱቤ</title>
<style>
:root{--bg:#f6f5f1;--c:#fff;--t:#1d1d1b;--m:#6b6b66;--a:#0f6e56;--x:#fff;--b:#e2e0d8;--w:#fdf0d5}
@media(prefers-color-scheme:dark){:root{--bg:#161615;--c:#222220;--t:#f1efe8;--m:#a3a29a;--a:#3ecf9e;--x:#06281e;--b:#38372f;--w:#3b2e10}}
*{box-sizing:border-box}
body{margin:0 auto;background:var(--bg);color:var(--t);font:16px system-ui,"Noto Sans Ethiopic",sans-serif;max-width:640px;padding:12px 12px 80px}
.card{background:var(--c);border:1px solid var(--b);border-radius:12px;padding:12px;margin:8px 0}.card.w{background:var(--w)}
input,textarea,select{width:100%;padding:10px;margin:4px 0;border:1px solid var(--b);border-radius:8px;background:var(--bg);color:var(--t);font:inherit}
button{padding:10px 14px;border:0;border-radius:10px;background:var(--a);color:var(--x);font:inherit;font-weight:600;margin:2px}button.g{background:none;color:var(--t);border:1px solid var(--b)}
.r{display:flex;justify-content:space-between;align-items:center;gap:6px;flex-wrap:wrap}.m{color:var(--m);font-size:13px}.done{opacity:.7}h3{margin:16px 0 4px}.s{font-weight:700}
</style>
</head>
<body>
<div id="app"></div>

<script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-app-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-auth-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-firestore-compat.js"></script>
<script>
// Firebase Console > Project settings > Your apps (Web) አዋቂ
var CFG={apiKey:"AIzaSyCrk97zsgCOMdPqSVXzfKUoOsaSlY5v6WI",authDomain:"foyad-629c8.firebaseapp.com",projectId:"foyad-629c8",appId:"1:16621219161:web:296eaaf9e02d254f27b048"};

firebase.initializeApp(CFG);
var auth=firebase.auth(),db=firebase.firestore();
db.enablePersistence({synchronizeTabs:true}).catch(function(){});
var me=null,uid="",O=[],PR={},CO={},DB=[],ST=[],tab="o",subs=[],pk="",first=false,A=document.getElementById("app"),app2=null;
function E(t,c,x){var e=document.createElement(t);if(c)e.className=c;if(x!=null)e.textContent=x;return e}
function B(x,f,g){var b=E("button",g?"g":"",x);b.onclick=f;return b}
function money(n){return(Number(n)||0).toLocaleString("en-US")+" ብር"}
function fmt(t){return new Date(t).toLocaleString([],{dateStyle:"short",timeStyle:"short"})}
function owner(){return me&&me.role==="owner"}
function can(p){return owner()||!!(me&&me.perm&&me.perm[p])}
function beep(m){try{var c=new(window.AudioContext||window.webkitAudioContext)(),o=c.createOscillator();o.connect(c.destination);o.frequency.value=880;o.start();setTimeout(function(){o.stop()},250)}catch(e){}
 var b=E("div","card w",m);A.prepend(b);setTimeout(function(){b.remove()},12000)}
function login(){
 A.textContent="";var c=E("div","card"),p=E("input"),e=E("input"),m=E("div","m"),ow=false;
 c.appendChild(E("h2","","ግባ"));p.type="password";p.inputMode="numeric";p.placeholder="ፒን";e.type="email";e.placeholder="ኢሜይል (ለባለቤት)";e.style.display="none";
 var t=B("ባለቤት ነኝ",function(){ow=!ow;e.style.display=ow?"":"none"},1);
 c.append(e,p,B("ግባ",function(){var em=ow&&e.value.trim(),pw=p.value.trim();if(!pw)return;
  auth.signInWithEmailAndPassword(em||pw+"@s.shop.app",em?pw:pw+"Sx").catch(function(){m.textContent="ፒን ወይም ኢሜይል ትክክል አይደለም"})}),t,m);A.appendChild(c)}
auth.onAuthStateChanged(function(u){
 subs.forEach(function(f){f()});subs=[];me=null;pk="";if(!u)return login();uid=u.uid;
 subs.push(db.collection("users").doc(uid).onSnapshot(function(d){
  if(!d.exists||d.data().active===false){A.textContent="መለያዎ አልተፈቀደም";auth.signOut();return}
  me=d.data();var k=JSON.stringify([me.role,me.perm]);if(k!==pk){pk=k;data()}R()},function(){}))});
function w(q,f){subs.push(q.onSnapshot(f,function(){}))}
function map(s){var m={};s.forEach(function(d){m[d.id]=d.data()});return m}
function data(){
 w(db.collection("orders").orderBy("at","desc").limit(300),function(s){
  if(owner()&&first)s.docChanges().forEach(function(c){if(c.doc.metadata.hasPendingWrites)return;var o=c.doc.data();
   if(c.type==="added")beep("🆕 አዲስ ኦርደር: "+(o.cust||"")+" ("+o.byName+")");else if(c.type==="modified"&&o.done)beep("✓ ራይት: "+(o.cust||"")+" — "+o.doneByName)});
  first=true;O=s.docs.map(function(d){return Object.assign({id:d.id},d.data())});R()});
 PR={};CO={};DB=[];ST=[];
 if(can("price"))w(db.collection("prices"),function(s){PR=map(s);R()});
 if(can("cost"))w(db.collection("costs"),function(s){CO=map(s);R()});
 if(can("credit"))w(db.collection("debts"),function(s){DB=s.docs.map(function(d){return Object.assign({id:d.id},d.data())});R()});
 if(owner())w(db.collection("users"),function(s){ST=s.docs.map(function(d){return Object.assign({id:d.id},d.data())}).filter(function(u){return u.role==="staff"});R()})}
function R(){
 if(!me)return;A.textContent="";
 var h=E("div","r");h.append(E("b","",me.name+(owner()?" (ባለቤት)":"")),B("ውጣ",function(){auth.signOut()},1));A.appendChild(h);
 var n=E("div","r");n.append(B("ኦርደሮች",function(){tab="o";R()},tab!=="o"));
 if(can("credit"))n.append(B("ዱቤ",function(){tab="d";R()},tab!=="d"));
 if(owner())n.append(B("ሰራተኞች",function(){tab="s";R()},tab!=="s"));A.appendChild(n);
 if(tab==="d"&&can("credit"))return debts();if(tab==="s"&&owner())return staff();orders()}
function H(t){A.appendChild(E("h3","",t))}
function card(o){
 var c=E("div","card"+(o.done?" done":""));c.appendChild(E("strong","",o.cust||"ደንበኛ"));if(o.items)c.appendChild(E("div","",o.items));
 var p=PR[o.id],k=CO[o.id];
 if(p)c.appendChild(E("div","s","መሸጫ "+money(p.price)));if(k)c.appendChild(E("div","m","መግዣ "+money(k.cost)));
 if(p&&k)c.appendChild(E("div","m","ትርፍ "+money(p.price-k.cost)));
 c.appendChild(E("div","m","በ "+o.byName+" · "+fmt(o.at)+(o.done?" · ✓ "+o.doneByName:"")));
 var a=E("div");a.appendChild(B(o.done?"መልስ":"✓ ራይት",function(){db.collection("orders").doc(o.id).update(o.done?{done:false,doneBy:"",doneByName:"",doneAt:0}:{done:true,doneBy:uid,doneByName:me.name,doneAt:Date.now()})}));
 if(owner()){a.appendChild(B("ዋጋ/ዱቤ",function(){pbox(o)},1));a.appendChild(B("ሰርዝ",function(){if(confirm("ይሰረዝ?"))db.collection("orders").doc(o.id).delete()},1))}
 c.appendChild(a);A.appendChild(c)}
function pbox(o){
 var k=CO[o.id],p=PR[o.id],co=prompt("መግዣ ዋጋ",k?k.cost:"");if(co===null)return;var pr=prompt("መሸጫ ዋጋ",p?p.price:"");if(pr===null)return;
 var cr=confirm("ዱቤ ነው? (ደንበኛው አልከፈለም)"),b=db.batch();
 b.set(db.collection("costs").doc(o.id),{cost:Number(co)||0});b.set(db.collection("prices").doc(o.id),{price:Number(pr)||0});
 var dr=db.collection("debts").doc("o_"+o.id);
 if(cr)b.set(dr,{type:"owedToMe",party:o.cust||"ደንበኛ",amount:Number(pr)||0,orderId:o.id,at:o.at,paid:false});else b.delete(dr);
 b.commit()}
function orders(){
 var c=E("div","card"),n=E("input"),t=E("textarea");n.placeholder="የደንበኛ ስም";t.rows=2;t.placeholder="ዝርዝር";
 c.append(n,t,B("ኦርደር መዝግብ",function(){if(!n.value.trim()&&!t.value.trim())return;
  db.collection("orders").add({cust:n.value.trim(),items:t.value.trim(),by:uid,byName:me.name,at:Date.now(),done:false});n.value=t.value=""}));A.appendChild(c);
 var un=owner()?O.filter(function(o){return!PR[o.id]}):[];
 if(un.length){H("⚠ ዋጋ የሚጠብቁ ("+un.length+")");un.forEach(card)}
 var vis=function(o){return!owner()||PR[o.id]},op=O.filter(function(o){return!o.done&&vis(o)}),dn=O.filter(function(o){return o.done&&vis(o)});
 H("ያልተጠናቀቁ ("+op.length+")");op.forEach(card);H("የተጠናቀቁ ("+dn.length+")");dn.forEach(card);
 if(can("price")||can("cost")){var sp=0,sc=0,pf=0;dn.forEach(function(o){var p=PR[o.id],k=CO[o.id];if(p)sp+=p.price;if(k)sc+=k.cost;if(p&&k)pf+=p.price-k.cost});
  var t2=E("div","card");t2.appendChild(E("b","","ጠቅላላ (የተጠናቀቁ)"));
  if(can("price"))t2.appendChild(E("div","s","ሽያጭ: "+money(sp)));if(can("cost"))t2.appendChild(E("div","","መግዣ: "+money(sc)));
  if(can("price")&&can("cost"))t2.appendChild(E("div","s","ትርፍ: "+money(pf)));A.appendChild(t2)}}
function debts(){
 if(owner()){var c=E("div","card"),ty=E("select"),pa=E("input"),am=E("input");
  [["owedToMe","ያለኝ (ደንበኛ ይከፍለኛል)"],["iOwe","ያለብኝ (እኔ እከፍላለሁ)"]].forEach(function(x){var o=E("option","",x[1]);o.value=x[0];ty.appendChild(o)});
  pa.placeholder="ስም";am.type="number";am.placeholder="መጠን (ብር)";
  c.append(ty,pa,am,B("ዱቤ መዝግብ",function(){if(!pa.value.trim()||!Number(am.value))return;db.collection("debts").add({type:ty.value,party:pa.value.trim(),amount:Number(am.value),at:Date.now(),paid:false});pa.value=am.value=""}));A.appendChild(c)}
 var s={owedToMe:0,iOwe:0};DB.forEach(function(d){if(!d.paid)s[d.type]+=d.amount});
 var t=E("div","card");t.append(E("div","s","ያለኝ: "+money(s.owedToMe)),E("div","s","ያለብኝ: "+money(s.iOwe)),E("div","m","ልዩነት: "+money(s.owedToMe-s.iOwe)));A.appendChild(t);
 [["owedToMe","ያለኝ ዱቤ"],["iOwe","ያለብኝ ዱቤ"]].forEach(function(g){H(g[1]);
  var l=DB.filter(function(d){return d.type===g[0]&&!d.paid}).sort(function(a,b){return b.at-a.at});if(!l.length)A.appendChild(E("p","m","ምንም የለም"));
  l.forEach(function(d){var r=E("div","card r");r.append(E("span","",d.party+" · "+money(d.amount)+" · "+new Date(d.at).toLocaleDateString()));
   if(owner())r.appendChild(B("ተከፍሏል",function(){db.collection("debts").doc(d.id).update({paid:true})},1));A.appendChild(r)})})}
function staff(){
 var c=E("div","card"),n=E("input"),p=E("input");n.placeholder="የሰራተኛ ስም";p.placeholder="ፒን (4+ አሃዝ፣ 6 ይመከራል)";p.inputMode="numeric";
 c.append(n,p,B("ሰራተኛ ጨምር",function(){var pin=p.value.trim();if(!n.value.trim()||pin.length<4)return;
  if(!app2)app2=firebase.initializeApp(CFG,"s2");var a2=app2.auth();
  a2.createUserWithEmailAndPassword(pin+"@s.shop.app",pin+"Sx").then(function(x){var id=x.user.uid;return a2.signOut().then(function(){return db.collection("users").doc(id).set({role:"staff",name:n.value.trim(),active:true,perm:{price:false,cost:false,credit:false}})})})
  .then(function(){n.value=p.value=""}).catch(function(e){alert(e.code==="auth/email-already-in-use"?"ይህ ፒን ተይዟል":e.message)})}));A.appendChild(c);
 ST.forEach(function(u){var x=E("div","card"),pm=u.perm||{};x.appendChild(E("strong","",u.name+(u.active===false?" (ተዘግቷል)":"")));
  var r=E("div");[["price","መሸጫ ዋጋ"],["cost","መግዣ ዋጋ"],["credit","ዱቤ"]].forEach(function(k){
   r.appendChild(B(k[1]+": "+(pm[k[0]]?"ON ✓":"OFF"),function(){var o={};o["perm."+k[0]]=!pm[k[0]];db.collection("users").doc(u.id).update(o)},!pm[k[0]]))});
  x.appendChild(r);x.appendChild(B(u.active===false?"ክፈት":"ዝጋ (መግባት ይከለክል)",function(){db.collection("users").doc(u.id).update({active:u.active===false})},1));A.appendChild(x)})}
</script>
</body>
</html>
