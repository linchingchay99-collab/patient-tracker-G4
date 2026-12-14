<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Patient Tracker</title>
<style>
:root{font-family:Inter,Arial,sans-serif;color:#182b40;background:#f4f7fb}
*{box-sizing:border-box}body{margin:0}button,input,textarea,select{font:inherit}button{cursor:pointer}
.shell{display:none;grid-template-columns:220px minmax(0,1fr);min-height:100vh}
body.authed .shell{display:grid}
.side{background:#102a43;color:white;padding:23px 14px;display:flex;flex-direction:column;gap:24px}
.brand{display:flex;align-items:center;gap:10px;font-size:17px;font-weight:800;padding:0 7px}
.logo{background:#2dd4bf;color:#10314a;border-radius:11px;width:35px;height:35px;display:grid;place-items:center;font-size:20px}
.side small{color:#9eb3c8;font-size:10px;font-weight:700;letter-spacing:1.2px;padding:0 9px}
.nav{display:grid;gap:5px}.nav button{background:transparent;color:#c2d1df;border:0;border-radius:8px;text-align:left;padding:11px 10px;display:flex;align-items:center;gap:11px}
.nav button.active,.nav button:hover{background:#24445e;color:white}.nav .ico{width:20px;text-align:center;font-size:17px}
.side-foot{margin-top:auto;border-top:1px solid #315069;padding:15px 8px;color:#b9cad8;font-size:12px;line-height:1.6}
.main{min-width:0}.top{background:white;border-bottom:1px solid #e4eaf0;padding:13px 24px;display:flex;align-items:center;justify-content:space-between;gap:12px;flex-wrap:wrap}
.top h2{font-size:17px;margin:0}.top p{margin:3px 0 0;color:#8493a4;font-size:11px}.topright{display:flex;gap:10px;align-items:center}
.who{text-align:right;line-height:1.3}.who b{display:block;font-size:12px;color:#263e54}.who small{font-size:10px;color:#8493a4}
.avatar{height:34px;width:34px;border-radius:50%;background:#d9f4ee;color:#137c70;display:grid;place-items:center;font-weight:800}
.content{padding:23px 25px;max-width:1200px;margin:auto}.welcome{display:flex;justify-content:space-between;align-items:center;gap:12px;margin-bottom:20px;flex-wrap:wrap}
h1{font-size:23px;margin:0 0 5px;color:#17334d}.muted{color:#8090a1;font-size:12px}
.btn{border:0;border-radius:8px;padding:10px 14px;background:#167e80;color:white;font-weight:650}.btn:hover{filter:brightness(.95)}
.btn.secondary{background:#eaf3f5;color:#176c70;border:1px solid #d5e8e8}.btn.light{background:white;color:#30495f;border:1px solid #dce5ec}
.stats{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:12px;margin-bottom:19px}
.stat,.panel{background:white;border:1px solid #e7edf2;border-radius:12px;padding:16px}.stat .label{color:#7d8d9e;font-size:11px}
.stat strong{display:block;font-size:25px;margin:8px 0 3px;color:#183b54}.stat .hint{font-size:10px;color:#15917e}
.grid2{display:grid;grid-template-columns:1.35fr 1fr;gap:14px;margin-bottom:15px}.panel{margin-bottom:14px}
.panelhead{display:flex;justify-content:space-between;align-items:center;gap:10px;margin-bottom:14px;flex-wrap:wrap}
h3{font-size:14px;margin:0;color:#1c3a52}.link{border:0;background:transparent;color:#168080;font-weight:650;font-size:11px}
.tablewrap{overflow-x:auto}table{width:100%;border-collapse:collapse;text-align:left;white-space:nowrap}
th{font-size:10px;color:#8493a2;font-weight:650;padding:10px 8px;border-bottom:1px solid #e9eef3}
td{padding:12px 8px;border-bottom:1px solid #f0f3f6;font-size:11px;color:#42576a}
.person{display:flex;align-items:center;gap:9px}.miniavatar{height:29px;width:29px;border-radius:50%;display:grid;place-items:center;background:#e6f2f5;color:#28677b;font-weight:800}
.person b{display:block;color:#263e54;font-size:11px}.person small{font-size:10px;color:#92a0ad}
.pill{display:inline-block;padding:4px 8px;border-radius:30px;background:#e7f6f1;color:#168065;font-size:10px;font-weight:700}
.pill.blue{background:#eaf1fc;color:#4774b4}.pill.orange{background:#fff2df;color:#a86a18}
.activity{display:grid;gap:13px}.activityrow{display:flex;gap:11px;align-items:flex-start}.dot{height:30px;width:30px;border-radius:9px;background:#eaf5f5;display:grid;place-items:center}
.activityrow b{font-size:11px;color:#304a5f}.activityrow small{display:block;color:#94a0ac;margin-top:4px;font-size:10px}
.quick{display:grid;grid-template-columns:repeat(2,1fr);gap:9px}.quick button{border:1px solid #e1eaf0;background:#f9fbfc;border-radius:9px;padding:13px;text-align:left;color:#28445a}
.quick button span{display:block;font-size:19px;margin-bottom:7px}.quick button b{font-size:11px}
.search{width:100%;max-width:270px;border:1px solid #dce5ec;background:white;border-radius:8px;padding:9px 11px;outline-color:#168080}
.toolbar{display:flex;gap:9px;align-items:center;flex-wrap:wrap}.formgrid{display:grid;grid-template-columns:1fr 1fr;gap:12px}
.field{display:grid;gap:5px}.field.full{grid-column:1/-1}.field label{font-size:11px;font-weight:650;color:#50677a}
.field input,.field textarea,.field select{width:100%;border:1px solid #dce5ec;border-radius:8px;padding:10px;background:white;color:#263e54;outline-color:#168080}
.field input:disabled{background:#f3f6f9;color:#8a99a8}
.field textarea{min-height:75px;resize:vertical}.empty{text-align:center;padding:28px;color:#8a99a8;font-size:12px}
.profile{display:flex;align-items:center;gap:13px}.bigavatar{width:52px;height:52px;border-radius:50%;background:#dff3f0;display:grid;place-items:center;color:#137b73;font-size:18px;font-weight:800}
.docitem{display:flex;align-items:center;justify-content:space-between;gap:10px;padding:12px 0;border-bottom:1px solid #edf1f4}
.docitem:last-child{border:0}.docicon{background:#eef4fb;border-radius:8px;padding:9px;font-size:17px}
.docinfo{flex:1;min-width:0}.docinfo b{display:block;font-size:11px;overflow-wrap:anywhere}.docinfo small{font-size:10px;color:#8b99a7}
.modal{position:fixed;inset:0;background:#102a4377;display:none;align-items:center;justify-content:center;padding:15px;z-index:20}
.modal.show{display:flex}.dialog{background:white;border-radius:14px;padding:22px;width:min(510px,100%);max-height:90vh;overflow:auto;box-shadow:0 15px 60px #122b4433}
.dialoghead{display:flex;justify-content:space-between;align-items:center;margin-bottom:17px}.close{border:0;background:#f0f3f6;border-radius:8px;padding:5px 10px}
.notice{background:#fff7e8;border:1px solid #f1e0ba;border-radius:9px;padding:11px;color:#80602b;font-size:11px;line-height:1.5;margin-bottom:15px}
.toast{position:fixed;bottom:20px;right:20px;background:#173b52;color:white;border-radius:9px;padding:12px 17px;display:none;z-index:30;font-size:12px}
.toast.show{display:block}
/* Login / sign-up screen */
#auth{position:fixed;inset:0;background:linear-gradient(135deg,#102a43,#167e80);display:flex;align-items:center;justify-content:center;padding:16px;overflow:auto;z-index:15}
body.authed #auth{display:none}
.authcard{background:white;border-radius:16px;padding:28px;width:min(440px,100%);box-shadow:0 20px 70px #0006;margin:auto}
.authcard .brand{color:#102a43;padding:0;margin-bottom:18px}
.authcard h1{font-size:21px}
.seg{display:grid;grid-auto-flow:column;grid-auto-columns:1fr;background:#eef3f7;border-radius:10px;padding:4px;gap:4px;margin-top:8px}
.seg button{border:0;background:transparent;border-radius:7px;padding:9px;color:#50677a;font-weight:650}
.seg button.on{background:white;color:#167e80;box-shadow:0 1px 4px #0002}
.segl{font-size:11px;font-weight:650;color:#50677a;margin-top:16px}
.error{background:#fdecec;border:1px solid #f4c7c7;color:#a02828;border-radius:9px;padding:10px;font-size:12px;margin-top:14px;line-height:1.5}
.error:empty{display:none}
.authform{display:grid;gap:12px;margin-top:16px}
.authform .btn{width:100%;padding:12px}
.swap{text-align:center;font-size:12px;color:#7d8d9e;margin-top:14px}
.swap .link{font-size:12px}
@media(max-width:760px){.shell{grid-template-columns:1fr}.side{padding:12px;gap:10px}.brand{padding:3px}.side small,.side-foot{display:none}.nav{display:flex;overflow-x:auto}.nav button{white-space:nowrap;padding:9px}.content{padding:16px}.stats{grid-template-columns:repeat(2,1fr)}.grid2{grid-template-columns:1fr}.who{display:none}}
@media(max-width:420px){.formgrid{grid-template-columns:1fr}.field.full{grid-column:auto}.stats{gap:8px}.stat{padding:12px}.authcard{padding:22px}}
</style>
</head>
<body>

<!-- LOGIN / SIGN-UP SCREEN -->
<div id="auth">
 <div class="authcard">
  <div class="brand"><div class="logo">✚</div><span>Patient<span style="color:#168080">Track</span></span></div>
  <h1 id="auth-title">Welcome back</h1>
  <div class="muted" id="auth-sub"></div>
  <div class="segl">I am a…</div>
  <div class="seg" id="roleTabs"><button type="button" data-r="doctor" class="on">Doctor</button><button type="button" data-r="patient">Patient</button></div>
  <div class="seg" id="authTabs"><button type="button" data-tab="login" class="on">Sign in</button><button type="button" data-tab="signup">Create account</button></div>
  <div class="error" id="authError" role="alert"></div>
  <div id="authBody"></div>
 </div>
</div>

<!-- APP -->
<div class="shell">
<aside class="side">
 <div class="brand"><div class="logo">✚</div><span>Patient<span style="color:#5ee0cb">Track</span></span></div>
 <small>WORKSPACE</small>
 <div class="nav" id="nav">
  <button class="active" data-page="dashboard"><span class="ico">▦</span>Dashboard</button>
  <button data-page="patients"><span class="ico">♙</span>Patients</button>
  <button data-page="records"><span class="ico">▤</span>Medical records</button>
  <button data-page="prescriptions"><span class="ico">℞</span>Prescriptions</button>
  <button data-page="tests"><span class="ico">⚕</span>Medical tests</button>
  <button data-page="profile"><span class="ico">◉</span>My profile</button>
 </div>
 <div class="side-foot">Patient Tracker v1.1<br>Healthcare record management<br><span style="color:#5ee0cb">●</span> Demo environment</div>
</aside>
<main class="main">
<header class="top">
 <div><h2 id="page-title">Dashboard</h2><p>Welcome to your healthcare workspace</p></div>
 <div class="topright">
  <div class="who"><b id="who-name"></b><small id="who-role"></small></div>
  <div class="avatar" id="avatar">DR</div>
  <button class="btn light" id="logout">Log out</button>
 </div>
</header>
<div class="content" id="content"></div>
</main>
</div>
<div class="modal" id="modal"><div class="dialog"><div class="dialoghead"><h3 id="modal-title">Add information</h3><button class="close" id="close">✕</button></div><div id="modal-body"></div></div></div>
<div class="toast" id="toast"></div>

<script>
const $=s=>document.querySelector(s);

/* ---------- Storage (saved in this browser only) ---------- */
const store={
 get(k,d){try{const v=localStorage.getItem(k);return v?JSON.parse(v):d}catch(e){return d}},
 set(k,v){try{localStorage.setItem(k,JSON.stringify(v))}catch(e){}},
 del(k){try{localStorage.removeItem(k)}catch(e){}}
};
const defaults=()=>({
patients:[
{id:1,name:'Emma Johnson',age:32,gender:'Female',email:'emma.j@email.com',phone:'+1 555 0101',blood:'O+',condition:'Asthma',status:'Active'},
{id:2,name:'Noah Williams',age:45,gender:'Male',email:'noah.w@email.com',phone:'+1 555 0102',blood:'A+',condition:'Hypertension',status:'Active'},
{id:3,name:'Olivia Brown',age:27,gender:'Female',email:'olivia.b@email.com',phone:'+1 555 0103',blood:'B+',condition:'No known conditions',status:'Active'},
{id:4,name:'Liam Davis',age:61,gender:'Male',email:'liam.d@email.com',phone:'+1 555 0104',blood:'AB+',condition:'Type 2 diabetes',status:'Active'}],
records:[
{id:1,patient:1,type:'General checkup',date:'20 Nov 2026',doctor:'Dr. Sarah Miller',details:'Routine follow-up. Patient reports stable condition.',status:'Reviewed'},
{id:2,patient:2,type:'Blood pressure review',date:'18 Nov 2026',doctor:'Dr. Sarah Miller',details:'Blood pressure monitoring and lifestyle recommendations.',status:'Reviewed'},
{id:3,patient:3,type:'Initial consultation',date:'12 Nov 2026',doctor:'Dr. Sarah Miller',details:'Initial assessment and medical history collection.',status:'Pending'},
{id:4,patient:4,type:'Diabetes follow-up',date:'05 Nov 2026',doctor:'Dr. Sarah Miller',details:'Follow-up consultation and glucose monitoring.',status:'Reviewed'}],
prescriptions:[{id:1,patient:1,name:'Inhaler prescription.pdf',date:'20 Nov 2026',doctor:'Dr. Sarah Miller'},{id:2,patient:2,name:'Blood pressure medication.pdf',date:'18 Nov 2026',doctor:'Dr. Sarah Miller'}],
tests:[{id:1,patient:1,name:'Blood test results.pdf',date:'19 Nov 2026',kind:'Blood test'},{id:2,patient:4,name:'Glucose report.pdf',date:'05 Nov 2026',kind:'Glucose test'}]
});
const D=store.get('pt_data',null)||defaults();
let patients=D.patients,records=D.records,prescriptions=D.prescriptions,tests=D.tests;
let users=store.get('pt_users',[]);
let user=null,role='doctor',page='dashboard',selectedPatient=1,query='';
let authTab='login',authRole='doctor';
function save(){store.set('pt_data',{patients,records,prescriptions,tests});store.set('pt_users',users)}

/* ---------- Helpers ---------- */
const esc=s=>String(s??'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const initials=s=>String(s).split(' ').filter(Boolean).map(x=>x[0]).slice(0,2).join('').toUpperCase();
const patient=id=>patients.find(p=>p.id===Number(id));
const pid=()=>user?user.patientId:null;
const me=()=>patient(pid());
const today=()=>new Date().toLocaleDateString('en-GB',{day:'2-digit',month:'short',year:'numeric'});
const greet=()=>{const h=new Date().getHours();return h<12?'Good morning':h<18?'Good afternoon':'Good evening'};
function toast(t){$('#toast').textContent=t;$('#toast').classList.add('show');setTimeout(()=>$('#toast').classList.remove('show'),2500)}

/* ---------- Password hashing (demo-level, in the browser) ---------- */
const newSalt=()=>{try{return Array.from(crypto.getRandomValues(new Uint8Array(8))).map(x=>x.toString(16).padStart(2,'0')).join('')}catch(e){return Math.random().toString(36).slice(2)}};
async function hashPw(pw,salt){
 try{if(window.crypto&&crypto.subtle){const b=await crypto.subtle.digest('SHA-256',new TextEncoder().encode(salt+':'+pw));return Array.from(new Uint8Array(b)).map(x=>x.toString(16).padStart(2,'0')).join('')}}catch(e){}
 let h=5381;const s=salt+':'+pw;for(let i=0;i<s.length;i++)h=((h<<5)+h+s.charCodeAt(i))|0;return 'f'+(h>>>0).toString(16);
}

/* ---------- Demo accounts (created once) ---------- */
async function seedDemo(){
 if(users.length)return;
 const mk=async(o,pw)=>{const salt=newSalt();return {...o,salt,hash:await hashPw(pw,salt)}};
 users.push(await mk({id:1,role:'doctor',name:'Dr. Sarah Miller',email:'s.miller@clinic.example',phone:'+1 555 0199',specialty:'General Practitioner'},'demo1234'));
 users.push(await mk({id:2,role:'patient',name:'Emma Johnson',email:'emma.j@email.com',phone:'+1 555 0101',patientId:1},'demo1234'));
 save();
}

/* ---------- Auth screen ---------- */
function authError(msg){$('#authError').textContent=msg}
function loginForm(){return `<form class="authform" id="loginForm" autocomplete="on">
<div class="field"><label>Email address</label><input name="email" type="email" autocomplete="username" required placeholder="${authRole==='doctor'?'s.miller@clinic.example':'emma.j@email.com'}"></div>
<div class="field"><label>Password</label><input name="password" type="password" autocomplete="current-password" required></div>
<button class="btn">Sign in as ${authRole}</button>
<div class="swap">New here? <button type="button" class="link" data-tab="signup">Create an account</button></div>
<div class="notice" style="margin:4px 0 0"><b>Demo accounts</b> (password <b>demo1234</b>):<br>Doctor: s.miller@clinic.example<br>Patient: emma.j@email.com</div>
</form>`}
function signupForm(){const d=authRole==='doctor';return `<form class="authform" id="signupForm" autocomplete="on">
<div class="formgrid">
<div class="field full"><label>Full name</label><input name="name" autocomplete="name" required></div>
<div class="field full"><label>Email address</label><input name="email" type="email" autocomplete="username" required></div>
<div class="field"><label>Password (8+ characters)</label><input name="password" type="password" autocomplete="new-password" minlength="8" required></div>
<div class="field"><label>Confirm password</label><input name="confirm" type="password" autocomplete="new-password" minlength="8" required></div>
<div class="field"><label>Phone</label><input name="phone" type="tel"></div>
${d?`<div class="field"><label>Specialty</label><input name="specialty" placeholder="General Practitioner"></div>`
:`<div class="field"><label>Age</label><input name="age" type="number" min="0" required></div><div class="field"><label>Blood group</label><input name="blood"></div><div class="field"><label>Medical condition</label><input name="condition"></div>`}
</div>
<button class="btn">Create ${authRole} account</button>
<div class="swap">Already have an account? <button type="button" class="link" data-tab="login">Sign in</button></div>
</form>`}
function renderAuth(){
 const login=authTab==='login';
 $('#auth-title').textContent=login?'Welcome back':'Create your account';
 $('#auth-sub').textContent=login?`Sign in to your ${authRole==='doctor'?'clinic':'health'} workspace.`:`Register as a ${authRole} to get started.`;
 document.querySelectorAll('#authTabs button').forEach(b=>b.classList.toggle('on',b.dataset.tab===authTab));
 document.querySelectorAll('#roleTabs button').forEach(b=>b.classList.toggle('on',b.dataset.r===authRole));
 authError('');
 $('#authBody').innerHTML=login?loginForm():signupForm();
}
$('#auth').addEventListener('click',e=>{
 const t=e.target.closest('[data-tab]');if(t){authTab=t.dataset.tab;renderAuth();return}
 const r=e.target.closest('[data-r]');if(r){authRole=r.dataset.r;renderAuth()}
});

async function doLogin(f){
 const v=Object.fromEntries(new FormData(f).entries());
 const email=v.email.trim().toLowerCase();
 const u=users.find(x=>x.email.toLowerCase()===email);
 if(!u||await hashPw(v.password,u.salt)!==u.hash)return authError('Incorrect email or password.');
 if(u.role!==authRole)return authError(`This is a ${u.role} account. Switch to the "${u.role==='doctor'?'Doctor':'Patient'}" tab above to sign in.`);
 startSession(u);
}
async function doSignup(f){
 const v=Object.fromEntries(new FormData(f).entries());
 const email=v.email.trim().toLowerCase();
 if(v.password.length<8)return authError('Password must be at least 8 characters.');
 if(v.password!==v.confirm)return authError('Passwords do not match.');
 if(users.some(x=>x.email.toLowerCase()===email))return authError('An account with this email already exists. Try signing in instead.');
 const salt=newSalt();
 const u={id:Math.max(0,...users.map(x=>x.id))+1,role:authRole,name:v.name.trim(),email,phone:(v.phone||'').trim(),salt,hash:await hashPw(v.password,salt)};
 if(authRole==='doctor'){u.specialty=(v.specialty||'').trim()||'General Practitioner'}
 else{
  // If a doctor already registered a patient with this email, link to that record
  let p=patients.find(x=>x.email.toLowerCase()===email&&!users.some(y=>y.patientId===x.id));
  if(!p){p={id:Math.max(0,...patients.map(x=>x.id))+1,name:u.name,age:Number(v.age)||0,gender:'Not specified',email,phone:u.phone,blood:(v.blood||'').trim(),condition:(v.condition||'').trim()||'Not specified',status:'Active'};patients.push(p)}
  u.patientId=p.id;
 }
 users.push(u);save();startSession(u);toast('Account created. Welcome!');
}
document.addEventListener('submit',e=>{
 if(e.target.id==='loginForm'){e.preventDefault();doLogin(e.target)}
 if(e.target.id==='signupForm'){e.preventDefault();doSignup(e.target)}
});

function startSession(u){
 user=u;role=u.role;page='dashboard';query='';
 store.set('pt_session',u.id);
 document.body.classList.add('authed');
 window.scrollTo(0,0);render();
}
function logout(){
 user=null;store.del('pt_session');
 $('#modal').classList.remove('show');
 document.body.classList.remove('authed');
 authTab='login';renderAuth();
 toast('You have been signed out');
}
$('#logout').addEventListener('click',logout);

/* ---------- UI building blocks ---------- */
function stat(label,value,hint,icon){return `<div class="stat"><div class="label">${icon} ${label}</div><strong>${value}</strong><div class="hint">${hint}</div></div>`}
function person(p){return `<div class="person"><div class="miniavatar">${initials(p.name)}</div><div><b>${esc(p.name)}</b><small>${esc(p.email)}</small></div></div>`}
function pill(s){return `<span class="pill ${s==='Pending'?'orange':s==='Active'?'':'blue'}">${esc(s)}</span>`}
function btn(text,action,cls='btn'){return `<button class="${cls}" data-action="${action}">${text}</button>`}
function render(){
if(!user)return;
$('#page-title').textContent=({dashboard:'Dashboard',patients:role==='doctor'?'Patients':'My medical profile',records:'Medical records',prescriptions:'Prescriptions',tests:'Medical tests',profile:'My profile'})[page];
$('#avatar').textContent=initials(user.name);
$('#who-name').textContent=user.name;
$('#who-role').textContent=role==='doctor'?'Doctor':'Patient';
document.querySelector('#nav [data-page="patients"]').style.display=role==='doctor'?'':'none';
document.querySelectorAll('#nav button').forEach(b=>b.classList.toggle('active',b.dataset.page===page));
const c=$('#content');
if(page==='dashboard')c.innerHTML=dashboard();
if(page==='patients')c.innerHTML=patientsPage();
if(page==='records')c.innerHTML=recordsPage();
if(page==='prescriptions')c.innerHTML=documentsPage('prescriptions');
if(page==='tests')c.innerHTML=documentsPage('tests');
if(page==='profile')c.innerHTML=profilePage();
}
function dashboard(){
if(role==='doctor')return `<div class="welcome"><div><h1>${greet()}, ${esc(user.name)} 👋</h1><div class="muted">Here is an overview of your clinic today.</div></div>${btn('+ Add patient','add-patient')}</div>
<div class="stats">${stat('Total patients',patients.length,'Registered patients','♙')}${stat('Medical records',records.length,'Saved records','▤')}${stat('Prescriptions',prescriptions.length,'Uploaded documents','℞')}${stat('Medical tests',tests.length,'Test documents','⚕')}</div>
<div class="grid2"><section class="panel"><div class="panelhead"><h3>Recent patients</h3><button class="link" data-page="patients">View all →</button></div>${tablePatients(patients.slice(0,4))}</section><section class="panel"><div class="panelhead"><h3>Quick actions</h3></div><div class="quick"><button data-action="add-patient"><span>♙</span><b>Add patient</b></button><button data-action="add-record"><span>▤</span><b>New record</b></button><button data-action="add-prescription"><span>℞</span><b>Upload prescription</b></button><button data-action="add-test"><span>⚕</span><b>Upload test</b></button></div></section></div>
<section class="panel"><div class="panelhead"><h3>Recent medical activity</h3><button class="link" data-page="records">All records →</button></div><div class="activity">${records.slice(0,4).map(r=>`<div class="activityrow"><div class="dot">▤</div><div><b>${esc(r.type)} – ${esc(patient(r.patient)?.name||'Patient')}</b><small>${esc(r.date)} · ${esc(r.doctor)}</small></div>${pill(r.status)}</div>`).join('')||'<div class="empty">No activity yet.</div>'}</div></section>`;
const p=me(),id=pid();
return `<div class="welcome"><div><h1>Welcome back, ${esc(p.name)} 👋</h1><div class="muted">Your personal health information at a glance.</div></div></div>
<div class="stats">${stat('Medical records',records.filter(r=>r.patient===id).length,'Your saved records','▤')}${stat('Prescriptions',prescriptions.filter(r=>r.patient===id).length,'Available documents','℞')}${stat('Medical tests',tests.filter(r=>r.patient===id).length,'Uploaded test results','⚕')}${stat('Account status','Active','Your account is active','✓')}</div>
<div class="grid2"><section class="panel"><div class="panelhead"><h3>My health profile</h3><button class="link" data-page="profile">View profile →</button></div><div class="profile"><div class="bigavatar">${initials(p.name)}</div><div><b>${esc(p.name)}</b><div class="muted">${p.age} years · ${esc(p.gender)}</div><div style="margin-top:6px">${pill(p.status)}</div></div></div><hr style="border:0;border-top:1px solid #edf1f4;margin:15px 0"><div class="muted">Blood group</div><b>${esc(p.blood)||'—'}</b><p class="muted">Medical condition: ${esc(p.condition)}</p></section>
<section class="panel"><div class="panelhead"><h3>Quick access</h3></div><div class="quick"><button data-page="records"><span>▤</span><b>My records</b></button><button data-page="prescriptions"><span>℞</span><b>Prescriptions</b></button><button data-page="tests"><span>⚕</span><b>Test results</b></button><button data-page="profile"><span>◉</span><b>My profile</b></button></div></section></div>
<section class="panel"><div class="panelhead"><h3>Recent medical records</h3><button class="link" data-page="records">View all →</button></div>${records.filter(r=>r.patient===id).map(r=>`<div class="docitem"><div class="docicon">▤</div><div class="docinfo"><b>${esc(r.type)}</b><small>${esc(r.date)} · ${esc(r.doctor)}</small></div>${pill(r.status)}</div>`).join('')||'<div class="empty">No medical records yet.</div>'}</section>
<div class="notice">Your health information is private. Only authorized healthcare professionals should access your medical records.</div>`;
}
function tablePatients(list){return `<div class="tablewrap"><table><thead><tr><th>PATIENT</th><th>AGE</th><th>CONDITION</th><th>STATUS</th><th></th></tr></thead><tbody>${list.map(p=>`<tr><td>${person(p)}</td><td>${p.age}</td><td>${esc(p.condition)}</td><td>${pill(p.status)}</td><td><button class="link" data-action="view-patient" data-id="${p.id}">View profile →</button></td></tr>`).join('')}</tbody></table></div>`}
function patientsPage(){let list=patients.filter(p=>(p.name+' '+p.email+' '+p.condition).toLowerCase().includes(query.toLowerCase()));return `<div class="welcome"><div><h1>Patient directory</h1><div class="muted">Search and manage registered patient profiles.</div></div>${btn('+ Add patient','add-patient')}</div><section class="panel"><div class="panelhead"><h3>${list.length} registered patients</h3><input class="search" id="search" placeholder="Search patients..." value="${esc(query)}"></div>${tablePatients(list)}</section>`}
function recordsPage(){let list=records.filter(r=>(role==='doctor'||r.patient===pid())&&((r.type+' '+(patient(r.patient)?.name||'')+' '+r.doctor).toLowerCase().includes(query.toLowerCase())));return `<div class="welcome"><div><h1>Medical records</h1><div class="muted">${role==='doctor'?'Review and create patient consultation records.':'Your consultation history and medical information.'}</div></div>${role==='doctor'?btn('+ New medical record','add-record'):''}</div><section class="panel"><div class="panelhead"><h3>${list.length} records</h3><input class="search" id="search" placeholder="Search records..." value="${esc(query)}"></div><div class="tablewrap"><table><thead><tr><th>RECORD</th>${role==='doctor'?'<th>PATIENT</th>':''}<th>DATE</th><th>DOCTOR</th><th>STATUS</th></tr></thead><tbody>${list.map(r=>`<tr><td><b>${esc(r.type)}</b><div class="muted">${esc(r.details)}</div></td>${role==='doctor'?`<td>${esc(patient(r.patient)?.name||'')}</td>`:''}<td>${esc(r.date)}</td><td>${esc(r.doctor)}</td><td>${pill(r.status)}</td></tr>`).join('')||'<tr><td colspan="5">No records found.</td></tr>'}</tbody></table></div></section>`}
function docList(items,kind){return items.length?items.map(d=>`<div class="docitem"><div class="docicon">${kind==='Prescription'?'℞':'▧'}</div><div class="docinfo"><b>${esc(d.name)}</b><small>${esc(patient(d.patient)?.name||'Patient')} · ${esc(d.date)}${d.kind?' · '+esc(d.kind):''}</small></div><span class="pill">Uploaded</span></div>`).join(''):'<div class="empty">No documents available yet.</div>'}
function documentsPage(kind){let isRx=kind==='prescriptions',items=(isRx?prescriptions:tests).filter(d=>(role==='doctor'||d.patient===pid())&&((d.name+' '+(patient(d.patient)?.name||'')).toLowerCase().includes(query.toLowerCase())));return `<div class="welcome"><div><h1>${isRx?'Prescriptions':'Medical tests'}</h1><div class="muted">${isRx?'Prescriptions uploaded by your doctor.':'Medical test results and examination documents.'}</div></div>${role==='doctor'?btn(isRx?'+ Upload prescription':'+ Upload test',isRx?'add-prescription':'add-test'):''}</div><section class="panel"><div class="panelhead"><h3>${items.length} documents</h3><input class="search" id="search" placeholder="Search documents..." value="${esc(query)}"></div>${docList(items,isRx?'Prescription':'Test')}</section><div class="notice">Demo documents are represented by filenames. Actual secure file storage requires a backend.</div>`}
function profilePage(){
const isD=role==='doctor',p=isD?user:me();
return `<div class="welcome"><div><h1>My profile</h1><div class="muted">View and update your account information.</div></div></div><section class="panel"><div class="profile"><div class="bigavatar">${initials(p.name)}</div><div><b>${esc(p.name)}</b><div class="muted">${isD?'Healthcare professional':'Patient account'}</div></div></div><hr style="border:0;border-top:1px solid #edf1f4;margin:18px 0"><div class="formgrid"><div><div class="muted">Full name</div><b>${esc(p.name)}</b></div><div><div class="muted">Email</div><b>${esc(p.email)}</b></div><div><div class="muted">Phone</div><b>${esc(p.phone)||'—'}</b></div><div><div class="muted">${isD?'Specialty':'Blood group'}</div><b>${esc(isD?p.specialty:p.blood)||'—'}</b></div>${isD?'':`<div><div class="muted">Age</div><b>${p.age}</b></div><div><div class="muted">Medical condition</div><b>${esc(p.condition)}</b></div>`}</div><div style="margin-top:16px">${btn('Edit my profile','edit-profile','btn secondary')}</div></section>`}
function patientOptions(){return patients.map(p=>`<option value="${p.id}" ${p.id===selectedPatient?'selected':''}>${esc(p.name)}</option>`).join('')}
function openModal(title,html){$('#modal-title').textContent=title;$('#modal-body').innerHTML=html;$('#modal').classList.add('show')}
function addPatient(){openModal('Register a new patient',`<form id="form" data-submit="patient"><div class="formgrid"><div class="field"><label>Full name</label><input name="name" required></div><div class="field"><label>Age</label><input name="age" type="number" min="0" required></div><div class="field"><label>Email address</label><input name="email" type="email" required></div><div class="field"><label>Phone number</label><input name="phone" required></div><div class="field"><label>Blood group</label><input name="blood"></div><div class="field"><label>Medical condition</label><input name="condition"></div></div><p class="notice" style="margin-top:14px">The patient can later create their own login using this same email address and will see their records.</p><p style="text-align:right;margin:10px 0 0"><button class="btn">Register patient</button></p></form>`)}
function addRecord(){openModal('Create medical record',`<form id="form" data-submit="record"><div class="formgrid"><div class="field full"><label>Patient</label><select name="patient">${patientOptions()}</select></div><div class="field"><label>Record type</label><input name="type" required></div><div class="field"><label>Consultation date</label><input name="date" type="date"></div><div class="field full"><label>Medical details / notes</label><textarea name="details" required placeholder="Enter consultation details..."></textarea></div></div><p style="text-align:right;margin:17px 0 0"><button class="btn">Save medical record</button></p></form>`)}
function addDocument(kind){let rx=kind==='prescription';openModal(rx?'Upload prescription':'Upload medical test',`<form id="form" data-submit="${kind}"><div class="formgrid"><div class="field full"><label>Patient</label><select name="patient">${patientOptions()}</select></div><div class="field"><label>${rx?'Prescription name':'Test name'}</label><input name="name" required></div>${rx?'':`<div class="field"><label>Test type</label><input name="kind"></div>`}<div class="field full"><label>Select document (demo only)</label><input name="file" type="file" accept=".pdf,.png,.jpg,.jpeg"></div></div><p class="notice">This prototype stores document names only. It does not securely upload or store medical files.</p><p style="text-align:right"><button class="btn">Save document</button></p></form>`)}
function editProfile(){
const p=role==='patient'?me():null;
openModal('Edit profile',`<form id="form" data-submit="profile"><div class="formgrid"><div class="field full"><label>Full name</label><input name="name" value="${esc(user.name)}" required></div><div class="field full"><label>Email address (used to sign in)</label><input value="${esc(user.email)}" disabled></div><div class="field"><label>Phone</label><input name="phone" value="${esc(user.phone||'')}"></div>${role==='doctor'?`<div class="field"><label>Specialty</label><input name="specialty" value="${esc(user.specialty||'')}"></div>`:`<div class="field"><label>Age</label><input name="age" type="number" min="0" value="${p.age}"></div><div class="field"><label>Blood group</label><input name="blood" value="${esc(p.blood)}"></div><div class="field"><label>Medical condition</label><input name="condition" value="${esc(p.condition)}"></div>`}</div><p style="text-align:right;margin-top:15px"><button class="btn">Save changes</button></p></form>`)}

/* ---------- Events ---------- */
document.addEventListener('click',e=>{
let n=e.target.closest('[data-page]');if(n&&user){page=n.dataset.page;query='';render();return}
let b=e.target.closest('[data-action]');if(!b)return;let a=b.dataset.action;
if(a==='add-patient')addPatient();if(a==='add-record')addRecord();if(a==='add-prescription')addDocument('prescription');if(a==='add-test')addDocument('test');if(a==='edit-profile')editProfile();
if(a==='view-patient'){selectedPatient=Number(b.dataset.id);let p=patient(selectedPatient);openModal('Patient profile',`<div class="profile"><div class="bigavatar">${initials(p.name)}</div><div><b>${esc(p.name)}</b><div class="muted">Patient ID: PT-${String(p.id).padStart(4,'0')}</div></div></div><hr><p><b>Email:</b> ${esc(p.email)}</p><p><b>Phone:</b> ${esc(p.phone)}</p><p><b>Age:</b> ${p.age}</p><p><b>Blood group:</b> ${esc(p.blood)}</p><p><b>Condition:</b> ${esc(p.condition)}</p><p><b>Medical records:</b> ${records.filter(r=>r.patient===p.id).length}</p><p><b>Prescriptions:</b> ${prescriptions.filter(r=>r.patient===p.id).length}</p><p><b>Medical tests:</b> ${tests.filter(r=>r.patient===p.id).length}</p>`)}
});
document.addEventListener('input',e=>{if(e.target.id==='search'){let pos=e.target.selectionStart;query=e.target.value;render();let next=$('#search');if(next){next.focus();next.setSelectionRange(pos,pos)}}});
document.addEventListener('submit',e=>{
if(e.target.id!=='form')return;e.preventDefault();let f=e.target,v=Object.fromEntries(new FormData(f).entries()),type=f.dataset.submit;
if(type==='patient'){patients.push({id:Math.max(0,...patients.map(p=>p.id))+1,name:v.name,age:Number(v.age),gender:'Not specified',email:v.email.trim().toLowerCase(),phone:v.phone,blood:v.blood,condition:v.condition||'Not specified',status:'Active'});toast('Patient registered')}
if(type==='record'){records.unshift({id:Date.now(),patient:Number(v.patient),type:v.type,date:v.date||today(),doctor:user.name,details:v.details,status:'Reviewed'});toast('Medical record saved')}
if(type==='prescription'||type==='test'){let file=f.querySelector('[name=file]').files[0],doc={id:Date.now(),patient:Number(v.patient),name:v.name||file?.name||'Document',date:today()};if(type==='prescription'){doc.doctor=user.name;prescriptions.unshift(doc)}else{doc.kind=v.kind;tests.unshift(doc)}toast('Document information saved')}
if(type==='profile'){
 user.name=v.name.trim();user.phone=(v.phone||'').trim();
 if(role==='doctor'){user.specialty=(v.specialty||'').trim()}
 else{const p=me();Object.assign(p,{name:user.name,phone:user.phone,age:Number(v.age)||p.age,blood:(v.blood||'').trim(),condition:(v.condition||'').trim()||'Not specified'})}
 toast('Profile updated');
}
save();
$('#modal').classList.remove('show');render();
});
$('#close').addEventListener('click',()=>$('#modal').classList.remove('show'));
$('#modal').addEventListener('click',e=>{if(e.target.id==='modal')$('#modal').classList.remove('show')});

/* ---------- Start ---------- */
(async()=>{
 await seedDemo();
 renderAuth();
 const sid=store.get('pt_session',null);
 const u=users.find(x=>x.id===sid);
 if(u)startSession(u);
})();
</script>
</body>
</html>
