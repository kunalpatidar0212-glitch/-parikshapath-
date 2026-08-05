<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>ParikshaPath — Crack RPSC &amp; RSSB with an exam-grade practice engine</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Manrope:wght@500;700;800&family=Inter:wght@400;500;600;700&family=Noto+Sans+Devanagari:wght@400;600&display=swap" rel="stylesheet">
<style>
:root{
  --navy:#0F2A4E;
  --navy-2:#15335C;
  --navy-3:#0A2140;
  --saffron:#F5901F;
  --saffron-dark:#DC7C0E;
  --saffron-soft:#FFF1DE;
  --bg:#F6F7FA;
  --card:#FFFFFF;
  --text:#16202A;
  --muted:#68758A;
  --border:#E6E9F0;
  --green:#158A4B;
  --green-bg:#E9F8EF;
  --red:#D6402E;
  --red-bg:#FDEEEC;
}
*{box-sizing:border-box;}
html,body{margin:0;padding:0;}
body{
  font-family:'Inter',system-ui,sans-serif;
  background:var(--bg);
  color:var(--text);
  -webkit-font-smoothing:antialiased;
}
h1,h2,h3,h4,.display{ font-family:'Manrope',sans-serif; letter-spacing:-0.02em; }
.hi{ font-family:'Noto Sans Devanagari','Inter',sans-serif; }
a{ text-decoration:none; color:inherit; }
button{ font-family:inherit; cursor:pointer; border:none; }
input,select,textarea{ font-family:inherit; }
::selection{ background:var(--saffron-soft); }

/* ---- layout helpers ---- */
.wrap{ max-width:1180px; margin:0 auto; padding:0 28px; }
.btn{
  display:inline-flex; align-items:center; justify-content:center; gap:8px;
  padding:12px 20px; border-radius:10px; font-weight:700; font-size:14.5px;
  transition:transform .12s ease, box-shadow .12s ease, background .12s ease;
}
.btn:active{ transform:translateY(1px); }
.btn-saffron{ background:var(--saffron); color:#221200; box-shadow:0 6px 16px -6px rgba(245,144,31,.55); }
.btn-saffron:hover{ background:var(--saffron-dark); }
.btn-navy{ background:var(--navy); color:#fff; }
.btn-navy:hover{ background:var(--navy-2); }
.btn-outline{ background:#fff; color:var(--navy); border:1.5px solid var(--border); }
.btn-outline:hover{ border-color:var(--navy); }
.btn-ghost{ background:transparent; color:var(--navy); }
.btn-danger{ background:var(--red-bg); color:var(--red); }
.btn-sm{ padding:8px 14px; font-size:13px; border-radius:8px; }
.card{ background:var(--card); border:1px solid var(--border); border-radius:16px; }
.pill{ display:inline-flex; align-items:center; gap:6px; padding:4px 11px; border-radius:999px; font-size:12px; font-weight:700; }
.pill-saffron{ background:var(--saffron-soft); color:var(--saffron-dark); }
.pill-navy{ background:#EAF0F9; color:var(--navy); }
.pill-green{ background:var(--green-bg); color:var(--green); }
.field-label{ display:block; font-size:13px; font-weight:700; color:var(--navy); margin-bottom:6px; }
.field{
  width:100%; padding:11px 13px; border:1.5px solid var(--border); border-radius:10px;
  font-size:14.5px; color:var(--text); background:#fff; outline:none;
}
.field:focus{ border-color:var(--saffron); box-shadow:0 0 0 3px rgba(245,144,31,.15); }
.eyebrow{ color:var(--saffron-dark); font-weight:800; font-size:12.5px; letter-spacing:.08em; text-transform:uppercase; }
.muted{ color:var(--muted); }
.divider{ height:1px; background:var(--border); border:none; margin:0; }

/* ---- top navbar ---- */
.navbar{ background:var(--navy); position:sticky; top:0; z-index:40; }
.navbar .wrap{ display:flex; align-items:center; justify-content:space-between; height:70px; }
.brand{ display:flex; align-items:center; gap:10px; color:#fff; font-weight:800; font-size:18px; }
.brand-badge{ width:34px; height:34px; border-radius:9px; background:var(--saffron); display:flex; align-items:center; justify-content:center; font-weight:800; color:#221200; font-size:14px; flex-shrink:0; }
.brand-badge svg{ width:18px; height:18px; }
.navlinks{ display:flex; align-items:center; gap:30px; }
.navlinks a{ color:#C9D4E5; font-size:14.5px; font-weight:600; padding:6px 0; border-bottom:2px solid transparent; }
.navlinks a.active, .navlinks a:hover{ color:#fff; border-color:var(--saffron); }
.nav-right{ display:flex; align-items:center; gap:18px; }
.nav-right .lang{ color:#C9D4E5; font-size:13px; font-weight:700; cursor:pointer; }
@media(max-width:920px){ .navlinks{ display:none; } }

/* ---- footer ---- */
.footer{ background:#fff; border-top:1px solid var(--border); margin-top:80px; }
.footer .wrap{ padding:48px 28px 0; display:grid; grid-template-columns:1.4fr 1fr 1fr 1fr; gap:32px; }
.footer h5{ font-size:12.5px; text-transform:uppercase; letter-spacing:.06em; color:var(--navy); margin:0 0 14px; }
.footer p, .footer a{ font-size:14px; color:var(--muted); line-height:1.7; }
.footer a:hover{ color:var(--saffron-dark); }
.footer-bottom{ text-align:center; padding:22px 0; margin-top:32px; border-top:1px solid var(--border); color:var(--muted); font-size:13px; }
@media(max-width:820px){ .footer .wrap{ grid-template-columns:1fr 1fr; } }

/* ---- hero / sections ---- */
.hero{ background:linear-gradient(180deg,#fff 0%, #FFF8ED 100%); padding:64px 0 30px; }
.hero-grid{ display:grid; grid-template-columns:1.15fr .85fr; gap:44px; align-items:start; }
.hero h1{ font-size:46px; line-height:1.08; margin:18px 0 16px; font-weight:800; }
.hero h1 .accent{ color:var(--saffron); }
.hero-badge{ display:inline-flex; gap:8px; align-items:center; background:#fff; border:1px solid var(--border); padding:7px 14px 7px 10px; border-radius:999px; font-size:13px; font-weight:700; color:var(--navy); }
.hero p.lead{ font-size:16.5px; color:var(--muted); line-height:1.7; max-width:520px; }
.trust-row{ display:flex; gap:22px; margin-top:20px; flex-wrap:wrap; }
.trust-row span{ display:flex; align-items:center; gap:7px; font-size:13.5px; font-weight:600; color:var(--navy); }
.check{ width:18px; height:18px; border-radius:50%; background:var(--green-bg); color:var(--green); display:inline-flex; align-items:center; justify-content:center; font-size:11px; font-weight:800; }
.waitlist-card{ padding:26px; }
.section{ padding:60px 0; }
.section-head{ max-width:640px; margin-bottom:36px; }
.section-head h2{ font-size:32px; margin:10px 0 12px; }
.feature-grid{ display:grid; grid-template-columns:repeat(3,1fr); gap:20px; }
.feature-card{ padding:24px; }
.feature-icon{ width:42px; height:42px; border-radius:11px; background:var(--saffron-soft); color:var(--saffron-dark); display:flex; align-items:center; justify-content:center; font-size:19px; margin-bottom:14px; }
@media(max-width:900px){ .hero-grid,.feature-grid{ grid-template-columns:1fr; } }

/* ---- pricing ---- */
.pricing-grid{ display:grid; grid-template-columns:repeat(3,1fr); gap:22px; }
.price-card{ padding:28px; position:relative; }
.price-card.popular{ border-color:var(--saffron); box-shadow:0 18px 40px -18px rgba(245,144,31,.4); }
.price-amt{ font-size:38px; font-weight:800; margin:10px 0 2px; }
.price-list{ list-style:none; padding:0; margin:20px 0 24px; display:flex; flex-direction:column; gap:11px; }
.price-list li{ display:flex; gap:9px; align-items:flex-start; font-size:14px; color:var(--text); }
@media(max-width:900px){ .pricing-grid{ grid-template-columns:1fr; } }

/* ---- faq ---- */
.faq-item{ border-bottom:1px solid var(--border); padding:20px 0; cursor:pointer; }
.faq-q{ display:flex; justify-content:space-between; align-items:center; font-weight:700; font-size:15.5px; }
.faq-a{ max-height:0; overflow:hidden; transition:max-height .2s ease; color:var(--muted); font-size:14.5px; line-height:1.7; }
.faq-item.open .faq-a{ max-height:220px; padding-top:12px; }
.faq-item.open .chev{ transform:rotate(180deg); }
.chev{ transition:transform .2s ease; }

/* ---- auth ---- */
.auth-wrap{ min-height:calc(100vh - 70px - 260px); display:flex; align-items:center; justify-content:center; padding:60px 20px; }
.auth-card{ width:420px; padding:32px; }
.role-toggle{ display:grid; grid-template-columns:1fr 1fr; gap:10px; margin-bottom:18px; }
.role-opt{ border:1.5px solid var(--border); border-radius:10px; padding:14px; cursor:pointer; }
.role-opt.selected{ border-color:var(--saffron); background:var(--saffron-soft); }
.role-opt b{ display:block; font-size:14.5px; }
.role-opt span{ font-size:12px; color:var(--muted); }

/* ---- app shell ---- */
.app-shell{ display:grid; grid-template-columns:238px 1fr; min-height:100vh; }
.sidebar{ background:var(--navy); color:#fff; padding:20px 14px; display:flex; flex-direction:column; }
.sidebar .brand{ padding:6px 10px 22px; }
.side-link{ display:flex; align-items:center; gap:11px; padding:11px 13px; border-radius:10px; font-size:14px; font-weight:600; color:#B9C6DC; margin-bottom:3px; }
.side-link .ic{ width:18px; text-align:center; }
.side-link.active{ background:var(--saffron); color:#221200; }
.side-link:hover:not(.active){ background:var(--navy-2); color:#fff; }
.side-foot{ margin-top:auto; padding:12px; border-top:1px solid rgba(255,255,255,.12); font-size:12.5px; color:#B9C6DC; }
.side-foot b{ display:block; color:#fff; font-size:13.5px; }
.app-main{ padding:0; }
.app-top{ background:#fff; border-bottom:1px solid var(--border); padding:16px 30px; display:flex; justify-content:space-between; align-items:center; }
.app-body{ padding:28px 30px 60px; }
.kpi-grid{ display:grid; grid-template-columns:repeat(3,1fr); gap:16px; margin:22px 0; }
.kpi-card{ padding:20px; }
.kpi-num{ font-size:30px; font-weight:800; margin-top:8px; }
.toast{ background:var(--green-bg); color:var(--green); border:1px solid #cdeeda; padding:12px 16px; border-radius:10px; font-size:13.5px; font-weight:700; display:inline-flex; align-items:center; gap:8px; margin-bottom:18px; }
@media(max-width:820px){ .app-shell{ grid-template-columns:74px 1fr; } .sidebar .side-link span.lbl, .sidebar .brand span{ display:none; } .kpi-grid{ grid-template-columns:1fr; } }

/* ---- misc components ---- */
.tabs{ display:inline-flex; background:#EEF1F6; border-radius:10px; padding:4px; gap:2px; }
.tab-btn{ padding:8px 16px; border-radius:8px; font-size:13.5px; font-weight:700; color:var(--muted); background:transparent; }
.tab-btn.active{ background:#fff; color:var(--navy); box-shadow:0 1px 3px rgba(0,0,0,.08); }
.list-row{ display:flex; justify-content:space-between; align-items:center; padding:16px 18px; border:1px solid var(--border); border-radius:12px; margin-bottom:12px; background:#fff; }
.modal-bg{ position:fixed; inset:0; background:rgba(10,20,35,.55); display:flex; align-items:center; justify-content:center; z-index:100; padding:20px; }
.modal{ width:480px; max-width:100%; padding:26px; }
.opt-row{ display:flex; align-items:center; gap:12px; padding:14px 16px; border:1.5px solid var(--border); border-radius:12px; margin-bottom:10px; }
.opt-row.correct{ border-color:var(--green); background:var(--green-bg); }
.opt-row.picked{ border-color:var(--saffron); background:var(--saffron-soft); }
.opt-letter{ width:28px; height:28px; border-radius:50%; background:#EEF1F6; display:flex; align-items:center; justify-content:center; font-weight:800; font-size:12.5px; flex-shrink:0; }
.opt-row.correct .opt-letter{ background:var(--green); color:#fff; }
.opt-row.picked .opt-letter{ background:var(--saffron); color:#221200; }
.nav-grid{ display:grid; grid-template-columns:repeat(5,1fr); gap:8px; }
.qnum{ width:100%; aspect-ratio:1; border-radius:8px; border:1.5px solid var(--border); background:#fff; font-weight:700; font-size:13px; }
.qnum.answered{ background:var(--navy); color:#fff; border-color:var(--navy); }
.qnum.current{ border-color:var(--saffron); box-shadow:0 0 0 3px rgba(245,144,31,.2); }
.chat-shell{ display:grid; grid-template-columns:280px 1fr; height:520px; border:1px solid var(--border); border-radius:16px; overflow:hidden; background:#fff; }
.conv-item{ padding:14px 16px; border-bottom:1px solid var(--border); cursor:pointer; }
.conv-item.active{ background:var(--saffron-soft); }
.bubble{ max-width:70%; padding:10px 14px; border-radius:12px; font-size:14px; margin-bottom:10px; }
.bubble.mine{ background:var(--navy); color:#fff; margin-left:auto; border-bottom-right-radius:3px; }
.bubble.theirs{ background:#EEF1F6; margin-right:auto; border-bottom-left-radius:3px; }
table.leads{ width:100%; border-collapse:collapse; }
table.leads th{ text-align:left; font-size:12px; text-transform:uppercase; letter-spacing:.05em; color:var(--muted); padding:10px 14px; border-bottom:1px solid var(--border); }
table.leads td{ padding:13px 14px; border-bottom:1px solid var(--border); font-size:14px; }
.chip{ display:inline-block; padding:5px 11px; border-radius:8px; background:var(--saffron-soft); color:var(--saffron-dark); font-size:12.5px; font-weight:700; }
</style>
</head>
<body>
<div id="app"></div>

<script>
/* =========================================================
   MOCK DATA STORE (demo only — no backend, resets on reload
   unless localStorage is used below to persist within a run)
   ========================================================= */
const uid = () => Math.random().toString(36).slice(2,8);
const CAP_ICON = `<svg viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M12 3L1.5 8.2 12 13.4l8.5-4.25V15h1.5V8.2L12 3z" fill="white"/><path d="M5.5 10.7v4.15c0 1.87 3.09 3.4 6.9 3.4s6.9-1.53 6.9-3.4V10.7l-6.9 3.45-6.9-3.45z" fill="white"/></svg>`;

/* =========================================================
   AI BACKEND CONFIG
   Set this to your deployed backend URL to enable real AI
   question generation (Gemini / Claude). Leave blank to keep
   using the offline placeholder generator.
   See README.md → "Enabling real AI paper-setting" for a
   ready-to-deploy backend function.
   ========================================================= */
const AI_API_ENDPOINT = ""; // e.g. "https://your-app.vercel.app/api/generate-questions"

const DEFAULT_STATE = {
  session: null, // {role:'teacher'|'student', name, email}
  teacher: { name:"Preview Teacher", email:"teacher_"+uid()+"@parikshapath.example.com", type:"individual" },
  student: { name:"Preview Student", email:"student_"+uid()+"@parikshapath.example.com", roll:"PV-01", cls:"RAS 2026" },
  students: [
    { id:uid(), name:"Preview Student", email:"pdf_s_9bc82a@parikshapath.example.com", roll:"PV-01", cls:"RAS 2026", status:"approved" }
  ],
  tests: [
    {
      id:"t1", title:"RPSC RAS — Polity Practice", category:"RPSC", sub:"RAS", tier:"MINOR",
      type:"objective", language:"bilingual", marksPerQ:2, negRatio:0.33, options:4,
      duration:15, lifetime:48, published:true,
      questions:[
        { en:"Which article guarantees Right to Equality?", hi:"कौन सा अनुच्छेद समानता का अधिकार देता है?",
          opts:[{en:"Article 12",hi:"अनुच्छेद 12"},{en:"Article 14",hi:"अनुच्छेद 14"},{en:"Article 19",hi:"अनुच्छेद 19"},{en:"Article 21",hi:"अनुच्छेद 21"}],
          correct:1, explanation:"Article 14 guarantees equality before law." },
        { en:"Which city is the administrative capital of Rajasthan?", hi:"राजस्थान की प्रशासनिक राजधानी कौन-सा शहर है?",
          opts:[{en:"Udaipur",hi:"उदयपुर"},{en:"Jodhpur",hi:"जोधपुर"},{en:"Jaipur",hi:"जयपुर"},{en:"Kota",hi:"कोटा"}],
          correct:2, explanation:"Jaipur is the capital and largest city of Rajasthan." },
        { en:"The Rajasthan High Court is seated at which city?", hi:"राजस्थान उच्च न्यायालय किस शहर में स्थित है?",
          opts:[{en:"Jaipur",hi:"जयपुर"},{en:"Jodhpur",hi:"जोधपुर"},{en:"Ajmer",hi:"अजमेर"},{en:"Bikaner",hi:"बीकानेर"}],
          correct:1, explanation:"The Rajasthan High Court's principal seat is at Jodhpur; Jaipur is only a bench." }
      ]
    }
  ],
  submissions: [
    { id:"s1", testId:"t1", student:"Preview Student", date:"8/1/2026, 6:08:33 AM",
      answers:[1,2,2], score:3.34, accuracy:66.67, correct:2, wrong:1, blank:0, timeTaken:"3m 0s",
      aiSummary:"The student shows a good understanding of core polity and geography basics but failed on a fundamental factual question regarding the state capital. Accuracy in basic state-specific facts is crucial for RPSC exams.",
      weak:["Rajasthan State Administration Facts","Distinction between Administrative and Judicial Capitals","Factual Precision in General Knowledge"] }
  ],
  notifications: [
    { type:"approval", text:"Your account is approved" },
    { type:"test", text:"New test available: RPSC RAS — Polity Practice", link:true }
  ],
  waitlist: [
    { name:"TEST User FE", email:"fewl_c1b011@example.com", phone:"9876500001", exam:"RPSC", date:"7/30/2026, 4:43:17 PM" },
    { name:"TEST_Waitlist User", email:"wl_128a47d0@test.com", phone:"9876543210", exam:"RPSC", date:"7/30/2026, 4:42:01 PM" },
    { name:"TEST_Waitlist User", email:"wl_be7e653e@test.com", phone:"9876543210", exam:"RPSC", date:"7/30/2026, 4:41:42 PM" },
    { name:"TEST_Waitlist User", email:"wl_694f6acf@test.com", phone:"9876543210", exam:"RPSC", date:"7/30/2026, 4:41:16 PM" },
    { name:"Test User", email:"test@example.com", phone:"9999999999", exam:"RPSC", date:"7/30/2026, 4:38:06 PM" }
  ],
  contactMsgs: [
    { name:"Aarav Sharma", email:"aarav@example.com", message:"Do you offer institution demos for coaching centres?" },
    { name:"Priya Verma", email:"priya@example.com", message:"Interested in bulk student onboarding for our academy." },
    { name:"Mohit Singh", email:"mohit@example.com", message:"When will the RSSB Patwari test series go live?" }
  ],
  chat: [
    { from:"teacher", text:"Welcome to ParikshaPath! Let me know if you have doubts on the Polity test." },
    { from:"student", text:"Thank you sir! I'll start the test today." }
  ],
  ADMIN_TOKEN: "parikshapath-admin-2026",
  adminUnlocked:false,
  attempt: null, // in-progress attempt state
  toast:null,
};

let S = JSON.parse(JSON.stringify(DEFAULT_STATE));

function go(hash){ location.hash = hash; }
function onRoute(){ render(); window.scrollTo(0,0); }
window.addEventListener('hashchange', onRoute);

/* =========================================================
   SHARED CHROME
   ========================================================= */
function icon(name){
  const m = {
    overview:'&#9635;', students:'&#128101;', tests:'&#128196;', chat:'&#128172;',
    catalog:'&#128218;', attempts:'&#128203;', notif:'&#128276;'
  };
  return m[name] || '&#9679;';
}

function publicNav(active){
  const links = [['#/','Home'],['#/about','About'],['#/pricing','Pricing'],['#/faq','FAQ'],['#/contact','Contact']];
  return `
  <div class="navbar">
    <div class="wrap">
      <a href="#/" class="brand"><span class="brand-badge">${CAP_ICON}</span><span>ParikshaPath</span></a>
      <div class="navlinks">
        ${links.map(l=>`<a href="${l[0]}" class="${active===l[1]?'active':''}">${l[1]}</a>`).join('')}
      </div>
      <div class="nav-right">
        <span class="lang">EN</span>
        <a href="#/login" style="color:#C9D4E5;font-weight:600;font-size:14.5px;">Login</a>
        <a href="#/signup" class="btn btn-saffron btn-sm">Get Started</a>
      </div>
    </div>
  </div>`;
}

function footer(){
  return `
  <div class="footer">
    <div class="wrap">
      <div>
        <div class="brand" style="color:var(--navy);margin-bottom:12px;"><span class="brand-badge">${CAP_ICON}</span><span>ParikshaPath</span></div>
        <p>Master RPSC &amp; RSSB — the smart way. Purpose-built for RPSC &amp; RSSB aspirants across Rajasthan.</p>
      </div>
      <div><h5>Product</h5><p><a href="#/pricing">Pricing</a></p><p><a href="#/faq">FAQ</a></p><p><a href="#/about">About</a></p></div>
      <div><h5>Exams</h5><p>RPSC — RAS, School Lecturer, Sr. Teacher Gr.II</p><p>RSSB — Patwari, LDC, VDO, Constable</p></div>
      <div><h5>Contact</h5><p><a href="mailto:hello@parikshapath.publicv.com">hello@parikshapath.publicv.com</a></p><p><a href="#/contact">Get in touch &rarr;</a></p></div>
    </div>
    <div class="footer-bottom">&copy; 2026 ParikshaPath — Made with dedication for Rajasthan aspirants.</div>
  </div>`;
}

/* =========================================================
   PUBLIC PAGES
   ========================================================= */
function pageHome(){
  return `
  ${publicNav('Home')}
  <div class="hero">
    <div class="wrap hero-grid">
      <div>
        <span class="hero-badge">&#10024; Built for Rajasthan aspirants &middot; RPSC + RSSB</span>
        <h1>Crack RPSC &amp; RSSB with an <span class="accent">exam-grade</span> practice engine</h1>
        <p class="lead">Real OMR-style tests, RPSC/RSSB scoring rules, AI-powered paper-setting for teachers, and personalised weakness analysis for students — all in Hindi and English.</p>
        <div style="display:flex;gap:12px;margin-top:24px;">
          <a href="#/signup" class="btn btn-saffron">Get Started &rarr;</a>
          <a href="#/pricing" class="btn btn-outline">See Pricing</a>
        </div>
        <div class="trust-row">
          <span><span class="check">&#10003;</span>RPSC &amp; RSSB scoring</span>
          <span><span class="check">&#10003;</span>Hindi + English</span>
          <span><span class="check">&#10003;</span>AI paper-set</span>
        </div>
      </div>
      <div class="card waitlist-card">
        <div class="eyebrow">Join the waitlist</div>
        <h3 style="margin:6px 0 16px;font-size:21px;">Get early access + launch discount</h3>
        <form onsubmit="submitWaitlist(event)">
          <label class="field-label">Full name</label>
          <input required class="field" style="margin-bottom:14px;" placeholder="Your name" name="name">
          <label class="field-label">Email</label>
          <input required type="email" class="field" style="margin-bottom:14px;" placeholder="you@example.com" name="email">
          <label class="field-label">Phone</label>
          <input required class="field" style="margin-bottom:14px;" placeholder="+91 98xxxxxxxx" name="phone">
          <label class="field-label">Preferred exam</label>
          <select class="field" style="margin-bottom:18px;" name="exam">
            <option>RPSC</option><option>RSSB</option>
          </select>
          <button class="btn btn-saffron" style="width:100%;">Join Waitlist</button>
        </form>
      </div>
    </div>
  </div>

  <div class="section wrap">
    <div class="section-head">
      <span class="eyebrow">Why ParikshaPath</span>
      <h2>Built by teachers. Loved by rank-holders.</h2>
      <p class="muted">Every feature mirrors the real exam — negative marking, blank-answer rules, OMR flow — so practice actually transfers to results.</p>
    </div>
    <div class="feature-grid">
      ${[
        ['&#127919;','RPSC / RSSB scoring engine','Negative marking and the 10% blank-answer disqualification rule, applied exactly as per board notifications.'],
        ['&#127760;','Bilingual by default','Every question renders in हिंदी and English side-by-side so nothing is lost in translation.'],
        ['&#129302;','AI-assisted paper setting','Teachers generate exam-grade MCQs in seconds using Gemini or Claude, then review and publish.'],
        ['&#128273;','Teacher-issued accounts','Teachers create and approve student logins directly — no open sign-up, no spam.'],
        ['&#128200;','Weak-area analysis','After every submission, AI explains mistakes and points to the exact topics to revise.'],
        ['&#128172;','Built-in chat','Direct 1-to-1 and batch messaging between teachers and students, right inside the platform.'],
      ].map(f=>`
        <div class="card feature-card">
          <div class="feature-icon">${f[0]}</div>
          <h4 style="margin:0 0 8px;font-size:17px;">${f[1]}</h4>
          <p class="muted" style="font-size:14px;line-height:1.6;margin:0;">${f[2]}</p>
        </div>`).join('')}
    </div>
  </div>
  ${footer()}`;
}

function pageAbout(){
  return `
  ${publicNav('About')}
  <div class="section wrap" style="padding-top:56px;">
    <span class="eyebrow">About ParikshaPath</span>
    <h1 style="font-size:38px;margin:12px 0 16px;max-width:760px;">A test-engine built for the exams that shape Rajasthan's future</h1>
    <p class="lead" style="max-width:680px;">ParikshaPath is a purpose-built practice platform for RPSC (Rajasthan Public Service Commission) and RSSB (Rajasthan Staff Selection Board) exams. Every rule — from negative marking to the 10% blank-answer disqualification — mirrors the real board.</p>

    <div class="feature-grid" style="margin-top:36px;">
      <div class="card feature-card">
        <h4 style="margin:0 0 8px;">Our mission</h4>
        <p class="muted" style="font-size:14px;line-height:1.6;">Give every aspirant a fair shot at cracking government exams, regardless of city, coaching institute or budget.</p>
      </div>
      <div class="card feature-card">
        <h4 style="margin:0 0 8px;">Our approach</h4>
        <p class="muted" style="font-size:14px;line-height:1.6;">Real exam-style OMR, teacher-verified questions, AI-assisted analysis, and Hindi-first UI.</p>
      </div>
      <div class="card feature-card">
        <h4 style="margin:0 0 8px;">Who it's for</h4>
        <p class="muted" style="font-size:14px;line-height:1.6;">Individual aspirants, coaching institutes, government college teachers and their students.</p>
      </div>
    </div>

    <div class="card" style="margin-top:28px;padding:28px;display:grid;grid-template-columns:1fr 1fr;gap:28px;align-items:center;">
      <div style="border-radius:12px;background:linear-gradient(135deg,#0F2A4E,#1c4a86);height:220px;display:flex;align-items:center;justify-content:center;color:#fff;font-size:15px;font-weight:700;">Teacher &amp; student, side by side</div>
      <div>
        <h4 style="margin:0 0 10px;font-size:19px;">Built with teachers, for teachers</h4>
        <p class="muted" style="font-size:14.5px;line-height:1.7;">We work with school lecturers, RAS mentors and coaching veterans. Every rule in the scoring engine was double-checked against past-year RPSC and RSSB notifications.</p>
      </div>
    </div>
  </div>
  ${footer()}`;
}

function pagePricing(){
  const plans = [
    { name:"Aspirant", price:"&#8377;0", sub:"Free forever", cls:"", cta:"Start free", ctaCls:"btn-outline",
      feats:["10 tests / month","OMR interface","Basic result analytics","Hindi + English"] },
    { name:"Scholar", price:"&#8377;199", sub:"per month", cls:"popular", cta:"Choose Scholar", ctaCls:"btn-saffron", badge:"Most popular",
      feats:["Unlimited tests","AI answer analysis","Weak-area heatmap","Priority chat with teacher"] },
    { name:"Institution", price:"Custom", sub:"For coaching centres &amp; colleges", cls:"", cta:"Contact sales", ctaCls:"btn-navy",
      feats:["Bulk student onboarding","Approval workflows","Group chat &amp; analytics","AI paper-setting for teachers"] },
  ];
  return `
  ${publicNav('Pricing')}
  <div class="section wrap" style="padding-top:56px;">
    <span class="eyebrow">Pricing</span>
    <h1 style="font-size:36px;margin:12px 0 10px;">Simple plans, honest pricing</h1>
    <p class="muted" style="margin-bottom:34px;">No hidden fees. Cancel anytime. Institutional bulk pricing available.</p>
    <div class="pricing-grid">
      ${plans.map(p=>`
        <div class="card price-card ${p.cls}">
          ${p.badge?`<span class="pill pill-saffron" style="position:absolute;top:-13px;left:24px;">${p.badge}</span>`:''}
          <h4 style="margin:6px 0 0;font-size:19px;">${p.name}</h4>
          <div class="price-amt">${p.price}<span style="font-size:14px;font-weight:600;color:var(--muted);"> ${p.sub}</span></div>
          <ul class="price-list">
            ${p.feats.map(f=>`<li><span class="check">&#10003;</span>${f}</li>`).join('')}
          </ul>
          <a href="#/signup" class="btn ${p.ctaCls}" style="width:100%;">${p.cta}</a>
        </div>`).join('')}
    </div>
  </div>
  ${footer()}`;
}

function pageFaq(){
  const items = [
    ["Which exams does ParikshaPath support?","ParikshaPath currently supports RPSC exams (RAS, School Lecturer, Senior Teacher Gr.II) and RSSB exams (Patwari, LDC, VDO, Constable), with more exam catalogs added regularly."],
    ["Does it enforce RPSC-style negative marking?","Yes. Every test applies the negative-marking ratio and the 10% blank-answer disqualification rule exactly as specified by the relevant board notification."],
    ["Is Hindi supported?","Yes — questions, options and the entire interface can be shown bilingually in हिंदी and English side by side."],
    ["Can teachers create their own tests?","Yes. Teachers can manually author questions or use the AI Helper (Gemini or Claude) to generate exam-grade MCQs, then review and publish."],
    ["Is the platform free?","The Aspirant plan is free forever with 10 tests a month. Scholar unlocks unlimited tests and AI analysis for ₹199/month."],
    ["How do subjective tests work?","Students upload a PDF answer sheet (max 5 MB) which the teacher downloads, reviews and grades manually."],
  ];
  return `
  ${publicNav('FAQ')}
  <div class="section wrap" style="padding-top:56px;max-width:820px;">
    <span class="eyebrow">FAQ</span>
    <h1 style="font-size:36px;margin:12px 0 30px;">Frequently asked questions</h1>
    ${items.map((it,i)=>`
      <div class="faq-item" onclick="this.classList.toggle('open')">
        <div class="faq-q">${it[0]}<span class="chev">&#9662;</span></div>
        <div class="faq-a">${it[1]}</div>
      </div>`).join('')}
  </div>
  ${footer()}`;
}

function pageContact(){
  return `
  ${publicNav('Contact')}
  <div class="section wrap" style="padding-top:56px;">
    <div style="display:grid;grid-template-columns:1fr 1fr;gap:40px;">
      <div>
        <span class="eyebrow">Contact</span>
        <h1 style="font-size:36px;margin:12px 0 14px;">Let's talk</h1>
        <p class="muted" style="max-width:400px;line-height:1.7;">Institutional demo, feedback, partnership — drop us a message and we'll respond within 24 hours.</p>
        <div style="margin-top:24px;display:flex;flex-direction:column;gap:12px;">
          <span>&#9993;&nbsp; hello@parikshapath.publicv.com</span>
          <span>&#128172;&nbsp; Response within 24h on business days</span>
        </div>
      </div>
      <div class="card" style="padding:26px;">
        <form onsubmit="submitContact(event)">
          <label class="field-label">Name</label>
          <input required class="field" style="margin-bottom:14px;" name="name">
          <label class="field-label">Email</label>
          <input required type="email" class="field" style="margin-bottom:14px;" name="email">
          <label class="field-label">Message</label>
          <textarea required class="field" style="margin-bottom:18px;min-height:110px;" name="message"></textarea>
          <button class="btn btn-saffron" style="width:100%;">Send message</button>
        </form>
      </div>
    </div>
  </div>
  ${footer()}`;
}

/* =========================================================
   AUTH
   ========================================================= */
function pageLogin(){
  return `
  ${publicNav('')}
  <div class="auth-wrap">
    <div class="card auth-card">
      <span class="eyebrow">Login</span>
      <h2 style="margin:8px 0 20px;font-size:24px;">Welcome back</h2>
      <form onsubmit="doLogin(event)">
        <label class="field-label">Email</label>
        <input class="field" style="margin-bottom:14px;" name="email" placeholder="you@example.com">
        <label class="field-label">Password</label>
        <input type="password" class="field" style="margin-bottom:10px;" name="password" placeholder="••••••••">
        <div class="role-toggle" style="margin-top:14px;">
          <label class="role-opt selected" id="loginRoleTeacher" onclick="pickLoginRole('teacher')"><b>Sign in as Teacher</b><span>Demo</span></label>
          <label class="role-opt" id="loginRoleStudent" onclick="pickLoginRole('student')"><b>Sign in as Student</b><span>Demo</span></label>
        </div>
        <button class="btn btn-saffron" style="width:100%;margin-top:16px;">Sign in</button>
        <p style="text-align:center;margin-top:16px;font-size:13.5px;">New here? <a href="#/signup" style="color:var(--saffron-dark);font-weight:700;">Create an account</a></p>
      </form>
    </div>
  </div>
  ${footer()}`;
}
let loginRole = 'teacher';
function pickLoginRole(r){
  loginRole = r;
  document.getElementById('loginRoleTeacher').classList.toggle('selected', r==='teacher');
  document.getElementById('loginRoleStudent').classList.toggle('selected', r==='student');
}
function doLogin(e){
  e.preventDefault();
  if(loginRole==='teacher'){ S.session = {role:'teacher', name:S.teacher.name, email:S.teacher.email}; go('#/teacher/overview'); }
  else { S.session = {role:'student', name:S.student.name, email:S.student.email}; go('#/student/overview'); }
}

let signupRole = 'teacher';
function pageSignup(){
  return `
  ${publicNav('')}
  <div class="auth-wrap">
    <div class="card auth-card">
      <span class="eyebrow">Create account</span>
      <h2 style="margin:8px 0 18px;font-size:24px;">Join ParikshaPath</h2>
      <div class="field-label" style="margin-bottom:8px;">I am a</div>
      <div class="role-toggle">
        <label class="role-opt ${signupRole==='student'?'selected':''}" onclick="setSignupRole('student')"><b>Student</b><span>Attempt tests, track progress</span></label>
        <label class="role-opt ${signupRole==='teacher'?'selected':''}" onclick="setSignupRole('teacher')"><b>Teacher</b><span>Create &amp; publish tests</span></label>
      </div>
      <form onsubmit="doSignup(event)">
        <div style="display:grid;grid-template-columns:1fr 1fr;gap:12px;margin-bottom:14px;">
          <div><label class="field-label">Full name</label><input required class="field" name="name"></div>
          <div><label class="field-label">Email</label><input required type="email" class="field" name="email"></div>
        </div>
        <label class="field-label">Password</label>
        <input required type="password" class="field" style="margin-bottom:14px;" name="password">
        ${signupRole==='teacher' ? `
        <label class="field-label">Teacher type</label>
        <select class="field" style="margin-bottom:16px;" name="teacherType">
          <option value="individual">Individual coach</option>
          <option value="institution">Institution-affiliated</option>
        </select>` : `
        <label class="field-label">Teacher's email (to link your account)</label>
        <input class="field" style="margin-bottom:16px;" name="teacherEmail" placeholder="teacher@example.com">`}
        <button class="btn btn-saffron" style="width:100%;">Create account</button>
        <p style="text-align:center;margin-top:16px;font-size:13.5px;">Already have an account? <a href="#/login" style="color:var(--saffron-dark);font-weight:700;">Sign in</a></p>
      </form>
    </div>
  </div>
  ${footer()}`;
}
function setSignupRole(r){ signupRole = r; render(); }
function doSignup(e){
  e.preventDefault();
  const fd = new FormData(e.target);
  if(signupRole==='teacher'){
    S.teacher.name = fd.get('name'); S.teacher.email = fd.get('email');
    S.session = {role:'teacher', name:S.teacher.name, email:S.teacher.email};
    go('#/teacher/overview');
  } else {
    S.student.name = fd.get('name'); S.student.email = fd.get('email');
    S.session = {role:'student', name:S.student.name, email:S.student.email};
    S.notifications.unshift({type:'approval', text:'Your account is approved'});
    go('#/student/overview');
  }
}

/* =========================================================
   APP SHELL (teacher / student)
   ========================================================= */
function appShell(role, activeKey, bodyHtml){
  const teacherLinks = [
    ['overview','Overview','#/teacher/overview'],
    ['students','Students','#/teacher/students'],
    ['tests','Tests','#/teacher/tests'],
    ['chat','Chat','#/teacher/chat'],
  ];
  const studentLinks = [
    ['overview','Overview','#/student/overview'],
    ['catalog','Test Catalog','#/student/catalog'],
    ['attempts','My Attempts','#/student/myattempts'],
    ['chat','Chat','#/student/chat'],
    ['notif','Notifications','#/student/notifications'],
  ];
  const links = role==='teacher' ? teacherLinks : studentLinks;
  const who = role==='teacher' ? S.teacher : S.student;
  const idTag = role==='teacher' ? 'pdf_t_9bc82a@parikshapath.example.com' : who.email;
  return `
  <div class="app-shell">
    <div class="sidebar">
      <a href="#/" class="brand" style="color:#fff;"><span class="brand-badge">${CAP_ICON}</span><span>ParikshaPath</span></a>
      ${links.map(l=>`
        <a href="${l[2]}" class="side-link ${activeKey===l[0]?'active':''}">
          <span class="ic">${icon(l[0])}</span><span class="lbl">${l[1]}</span>
        </a>`).join('')}
      <div class="side-foot">
        <b>${who.name}</b>
        ${idTag}
      </div>
    </div>
    <div class="app-main">
      <div class="app-top">
        <div style="font-weight:700;color:var(--navy);">${role==='teacher'?'Teacher Workspace':'Student Workspace'}</div>
        <div style="display:flex;align-items:center;gap:18px;">
          <span class="lang" style="color:var(--navy);font-weight:700;font-size:13px;">EN</span>
          <a onclick="doLogout()" class="btn btn-outline btn-sm" style="cursor:pointer;">&#8674; Logout</a>
        </div>
      </div>
      <div class="app-body">${bodyHtml}</div>
    </div>
  </div>`;
}
function doLogout(){ S.session=null; go('#/login'); }
function requireRole(role){
  if(!S.session || S.session.role!==role){ go(role==='teacher'?'#/login':'#/login'); return false; }
  return true;
}

/* ---- Teacher: Overview ---- */
function pageTeacherOverview(){
  if(!requireRole('teacher')) return '';
  const pub = S.tests.filter(t=>t.published).length;
  const body = `
    <div class="toast">&#9989; Welcome back, ${S.teacher.name}!</div>
    <div class="eyebrow">Teacher</div>
    <h2 style="margin:6px 0 4px;font-size:26px;">Welcome, ${S.teacher.name}</h2>
    <p class="muted" style="margin:0 0 6px;">${S.teacher.type==='institution'?'Institution-affiliated account':'Individual coach account'}</p>
    <div class="kpi-grid">
      <div class="card kpi-card"><span class="muted" style="font-size:13px;">Tests published</span><div class="kpi-num">${pub}</div></div>
      <div class="card kpi-card"><span class="muted" style="font-size:13px;">Students linked</span><div class="kpi-num">${S.students.length}</div></div>
      <div class="card kpi-card"><span class="muted" style="font-size:13px;">Pending approvals</span><div class="kpi-num">${S.students.filter(s=>s.status==='pending').length}</div></div>
    </div>
    <div class="card" style="padding:22px;display:flex;align-items:center;justify-content:space-between;flex-wrap:wrap;gap:14px;">
      <div style="display:flex;gap:14px;align-items:flex-start;">
        <div class="feature-icon" style="background:var(--navy);color:#fff;">&#10024;</div>
        <div>
          <h4 style="margin:0 0 6px;font-size:16.5px;">Create your first AI-assisted paper</h4>
          <p class="muted" style="margin:0;font-size:14px;">Pick a topic, choose Gemini or Claude, and get exam-grade MCQs in seconds. Review and publish.</p>
        </div>
      </div>
      <a href="#/teacher/tests/new" class="btn btn-saffron">Create test</a>
    </div>
  `;
  return appShell('teacher','overview', body);
}

/* ---- Teacher: Students ---- */
let studentTab = 'approved';
function pageTeacherStudents(){
  if(!requireRole('teacher')) return '';
  const filtered = S.students.filter(s=>s.status===studentTab);
  const body = `
    <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:20px;flex-wrap:wrap;gap:12px;">
      <h2 style="margin:0;font-size:24px;">Students</h2>
      <div style="display:flex;gap:10px;">
        <input class="field" style="width:220px;" placeholder="Search name, email or roll no." oninput="filterStudents(this.value)">
        <a onclick="openAddStudent()" class="btn btn-saffron btn-sm" style="cursor:pointer;">&#128100;+ Add student</a>
      </div>
    </div>
    <div class="tabs" style="margin-bottom:16px;">
      ${['approved','pending','rejected'].map(t=>`<button class="tab-btn ${studentTab===t?'active':''}" onclick="setStudentTab('${t}')">${t[0].toUpperCase()+t.slice(1)}</button>`).join('')}
    </div>
    <div id="studentListWrap">
      ${filtered.length? filtered.map(s=>`
        <div class="list-row">
          <div>
            <b>${s.name}</b>
            <div class="muted" style="font-size:13px;">${s.email}</div>
            <div class="muted" style="font-size:13px;">Roll: ${s.roll} &middot; ${s.cls}</div>
          </div>
          <button class="btn btn-outline btn-sm" onclick="resetPassword('${s.id}')">&#128273; Reset password</button>
        </div>`).join('') : `<p class="muted">No ${studentTab} students yet.</p>`}
    </div>
    <div id="addStudentModalRoot"></div>
  `;
  return appShell('teacher','students', body);
}
function setStudentTab(t){ studentTab=t; render(); }
function filterStudents(q){
  q=q.toLowerCase();
  const rows = S.students.filter(s=>s.status===studentTab && (s.name.toLowerCase().includes(q)||s.email.toLowerCase().includes(q)||s.roll.toLowerCase().includes(q)));
  document.getElementById('studentListWrap').innerHTML = rows.length? rows.map(s=>`
    <div class="list-row">
      <div><b>${s.name}</b><div class="muted" style="font-size:13px;">${s.email}</div><div class="muted" style="font-size:13px;">Roll: ${s.roll} &middot; ${s.cls}</div></div>
      <button class="btn btn-outline btn-sm" onclick="resetPassword('${s.id}')">&#128273; Reset password</button>
    </div>`).join('') : `<p class="muted">No matches.</p>`;
}
function resetPassword(id){ setToast('Password reset link generated for student.'); }
function genPassword(){
  const chars='ABCDEFGHJKLMNPQRSTUVWXYZabcdefghjkmnpqrstuvwxyz23456789';
  let p=''; for(let i=0;i<10;i++) p+=chars[Math.floor(Math.random()*chars.length)];
  document.getElementById('genPwField').value = p;
}
function openAddStudent(){
  document.getElementById('addStudentModalRoot').innerHTML = `
  <div class="modal-bg" onclick="if(event.target===this) this.remove()">
    <div class="card modal">
      <div style="display:flex;justify-content:space-between;align-items:flex-start;">
        <div>
          <h3 style="margin:0 0 4px;font-size:19px;">Create a student account</h3>
          <p class="muted" style="margin:0 0 18px;font-size:13.5px;">You are issuing the student's login. Choose a password they can use on their first sign-in.</p>
        </div>
        <span onclick="this.closest('.modal-bg').remove()" style="cursor:pointer;font-size:18px;color:var(--muted);">&times;</span>
      </div>
      <form onsubmit="createStudent(event)">
        <div style="display:grid;grid-template-columns:1fr 1fr;gap:12px;margin-bottom:12px;">
          <div><label class="field-label">Full name</label><input required class="field" name="name" placeholder="Rohit Meena"></div>
          <div><label class="field-label">Email</label><input required class="field" name="email" placeholder="rohit@parikshapath.example.co"></div>
        </div>
        <div style="display:grid;grid-template-columns:1fr 1fr;gap:12px;margin-bottom:12px;">
          <div><label class="field-label">Roll no.</label><input required class="field" name="roll" placeholder="R-2026-01"></div>
          <div><label class="field-label">Class / Semester</label><input required class="field" name="cls" placeholder="RAS 2026"></div>
        </div>
        <label class="field-label">Password</label>
        <div style="display:flex;gap:8px;margin-bottom:6px;">
          <input class="field" id="genPwField" name="password" placeholder="Generated password" required>
          <button type="button" class="btn btn-outline btn-sm" onclick="genPassword()">&#128273; Generate</button>
        </div>
        <p class="muted" style="font-size:12.5px;margin:0 0 16px;">Share this password with the student — they can change it later.</p>
        <button class="btn btn-saffron" style="width:100%;">Create account</button>
      </form>
    </div>
  </div>`;
}
function createStudent(e){
  e.preventDefault();
  const fd = new FormData(e.target);
  S.students.push({ id:uid(), name:fd.get('name'), email:fd.get('email'), roll:fd.get('roll'), cls:fd.get('cls'), status:'approved' });
  document.querySelector('.modal-bg')?.remove();
  studentTab='approved';
  setToast('Student account created.');
  render();
}

/* ---- Teacher: Tests ---- */
function pageTeacherTests(){
  if(!requireRole('teacher')) return '';
  const body = `
    <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:20px;">
      <h2 style="margin:0;font-size:24px;">Tests</h2>
      <a href="#/teacher/tests/new" class="btn btn-saffron btn-sm">+ Create test</a>
    </div>
    ${S.tests.map(t=>`
      <div class="list-row">
        <div>
          <div style="display:flex;align-items:center;gap:10px;flex-wrap:wrap;">
            <b>${t.title}</b>
            ${t.published?`<span class="pill pill-green">Published</span>`:`<span class="pill pill-navy">Draft</span>`}
            <span class="pill pill-navy">${t.category} &middot; ${t.sub}</span>
            <span class="pill pill-navy">${t.tier}</span>
          </div>
          <div class="muted" style="font-size:13px;margin-top:6px;">${t.questions.length} Qs &middot; ${t.marksPerQ} marks each &middot; negative ${Math.round(t.negRatio*100)}% &middot; ${t.duration} min &middot; ${t.type}</div>
        </div>
        <div style="display:flex;gap:8px;">
          <a href="#/teacher/tests/${t.id}/submissions" class="btn btn-navy btn-sm">Submissions</a>
          <a href="#/teacher/tests/${t.id}/edit" class="btn btn-outline btn-sm">Edit</a>
          <button class="btn btn-danger btn-sm" onclick="deleteTest('${t.id}')">&#128465;</button>
        </div>
      </div>`).join('')}
  `;
  return appShell('teacher','tests', body);
}
function deleteTest(id){ S.tests = S.tests.filter(t=>t.id!==id); render(); }

/* ---- Teacher: Test editor ---- */
let draftTest = null;
function pageTestEditor(testId){
  if(!requireRole('teacher')) return '';
  if(testId==='new'){
    draftTest = { id:uid(), title:'Untitled test', category:'RPSC', sub:'RAS', tier:'MINOR', type:'objective', language:'bilingual', marksPerQ:2, negRatio:0.33, options:4, duration:15, lifetime:48, published:false, questions:[] };
  } else if(!draftTest || draftTest.id!==testId){
    draftTest = JSON.parse(JSON.stringify(S.tests.find(t=>t.id===testId)));
  }
  const t = draftTest;
  const body = `
    <a href="#/teacher/tests" class="muted" style="font-size:13.5px;">&larr; Back to tests</a>
    <h2 style="margin:12px 0 20px;font-size:22px;">${testId==='new'?'Create test':'Edit test'} <span class="muted" style="font-weight:400;font-size:14px;">&middot; Bilingual</span></h2>
    <div class="card" style="padding:24px;margin-bottom:20px;">
      <label class="field-label">Title</label>
      <input class="field" style="margin-bottom:16px;" value="${t.title}" oninput="draftTest.title=this.value">
      <div style="display:grid;grid-template-columns:1fr 1fr;gap:14px;margin-bottom:14px;">
        <div><label class="field-label">Exam category</label>
          <select class="field" onchange="draftTest.category=this.value">
            <option ${t.category==='RPSC'?'selected':''}>RPSC</option><option ${t.category==='RSSB'?'selected':''}>RSSB</option>
          </select></div>
        <div><label class="field-label">Sub-category</label><input class="field" value="${t.sub}" oninput="draftTest.sub=this.value"></div>
      </div>
      <div style="display:grid;grid-template-columns:1fr 1fr;gap:14px;margin-bottom:14px;">
        <div><label class="field-label">Tier</label>
          <select class="field" onchange="draftTest.tier=this.value">
            <option ${t.tier==='MINOR'?'selected':''}>MINOR</option><option ${t.tier==='MAJOR'?'selected':''}>MAJOR</option>
          </select></div>
        <div><label class="field-label">Test type</label>
          <select class="field" onchange="draftTest.type=this.value">
            <option value="objective" ${t.type==='objective'?'selected':''}>Objective (MCQ)</option>
            <option value="subjective" ${t.type==='subjective'?'selected':''}>Subjective (PDF upload)</option>
          </select></div>
      </div>
      <div style="display:grid;grid-template-columns:1fr 1fr;gap:14px;margin-bottom:14px;">
        <div><label class="field-label">Language</label>
          <select class="field" onchange="draftTest.language=this.value">
            <option value="bilingual" ${t.language==='bilingual'?'selected':''}>Bilingual (हिंदी + English)</option>
            <option value="en" ${t.language==='en'?'selected':''}>English only</option>
            <option value="hi" ${t.language==='hi'?'selected':''}>हिंदी only</option>
          </select></div>
        <div><label class="field-label">Marks per question</label><input type="number" class="field" value="${t.marksPerQ}" oninput="draftTest.marksPerQ=+this.value"></div>
      </div>
      <div style="display:grid;grid-template-columns:1fr 1fr;gap:14px;margin-bottom:14px;">
        <div><label class="field-label">Negative ratio (0-1)</label><input type="number" step="0.01" class="field" value="${t.negRatio}" oninput="draftTest.negRatio=+this.value"></div>
        <div><label class="field-label">Options per question</label><input type="number" class="field" value="${t.options}" oninput="draftTest.options=+this.value"></div>
      </div>
      <div style="display:grid;grid-template-columns:1fr 1fr;gap:14px;">
        <div><label class="field-label">Duration (minutes)</label><input type="number" class="field" value="${t.duration}" oninput="draftTest.duration=+this.value"></div>
        <div><label class="field-label">Lifetime (hours)</label><input type="number" class="field" value="${t.lifetime}" oninput="draftTest.lifetime=+this.value"></div>
      </div>
    </div>

    <div class="card" style="padding:24px;margin-bottom:20px;">
      <div style="display:flex;align-items:center;justify-content:space-between;margin-bottom:14px;flex-wrap:wrap;gap:8px;">
        <div style="display:flex;align-items:center;gap:10px;">
          <div class="feature-icon" style="width:32px;height:32px;background:var(--navy);color:#fff;margin:0;">&#10024;</div>
          <h4 style="margin:0;font-size:16px;">AI helper — generate questions</h4>
        </div>
        ${AI_API_ENDPOINT
          ? `<span class="pill pill-green">&#9679; Live AI connected</span>`
          : `<span class="pill pill-navy">&#9679; Offline mode — sample questions only</span>`}
      </div>
      <div style="display:grid;grid-template-columns:2fr 1fr 1fr 0.6fr;gap:12px;align-items:end;">
        <div><label class="field-label">Topic</label><input class="field" id="aiTopic" placeholder="e.g. Indian Polity — Fundamental Rights"></div>
        <div><label class="field-label">Provider</label><select class="field" id="aiProvider"><option value="gemini">Gemini 3 Flash</option><option value="claude">Claude</option></select></div>
        <div><label class="field-label">Difficulty</label><select class="field" id="aiDiff"><option>Easy</option><option selected>Medium</option><option>Hard</option></select></div>
        <div><label class="field-label">How many</label><input type="number" class="field" id="aiCount" value="5"></div>
      </div>
      <button class="btn btn-saffron btn-sm" id="aiGenBtn" style="margin-top:14px;" onclick="aiGenerate(this)">Generate &amp; append</button>
      ${!AI_API_ENDPOINT ? `<p class="muted" style="font-size:12.5px;margin:10px 0 0;">Connect a real AI backend to replace sample text — see README.md.</p>` : ''}
    </div>

    <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:14px;">
      <h4 style="margin:0;">Questions (${t.questions.length})</h4>
      <button class="btn btn-outline btn-sm" onclick="addBlankQuestion()">+ Add blank</button>
    </div>
    <div id="qList">${renderQuestions(t)}</div>

    <div style="display:flex;gap:12px;margin-top:20px;">
      <button class="btn btn-outline" onclick="saveDraft(false)">Save draft</button>
      <button class="btn btn-saffron" onclick="saveDraft(true)">Publish test</button>
    </div>
  `;
  return appShell('teacher','tests', body);
}
function renderQuestions(t){
  return t.questions.map((q,i)=>`
    <div class="card" style="padding:20px;margin-bottom:14px;">
      <div style="display:flex;justify-content:space-between;"><b>Q${i+1}</b><span onclick="removeQuestion(${i})" style="cursor:pointer;color:var(--red);">&#128465;</span></div>
      <textarea class="field" style="margin:10px 0 8px;min-height:44px;" oninput="draftTest.questions[${i}].en=this.value">${q.en}</textarea>
      <textarea class="field hi" style="margin-bottom:12px;min-height:44px;" oninput="draftTest.questions[${i}].hi=this.value">${q.hi}</textarea>
      ${q.opts.map((o,oi)=>`
        <div class="opt-row" style="align-items:center;">
          <input type="radio" name="correct${i}" ${q.correct===oi?'checked':''} onchange="draftTest.questions[${i}].correct=${oi}">
          <input class="field" style="flex:1;" value="${o.en}" oninput="draftTest.questions[${i}].opts[${oi}].en=this.value">
          <input class="field hi" style="flex:1;" value="${o.hi}" oninput="draftTest.questions[${i}].opts[${oi}].hi=this.value">
        </div>`).join('')}
    </div>`).join('');
}
function removeQuestion(i){ draftTest.questions.splice(i,1); document.getElementById('qList').innerHTML = renderQuestions(draftTest); }
function addBlankQuestion(){
  draftTest.questions.push({ en:'', hi:'', opts:[{en:'',hi:''},{en:'',hi:''},{en:'',hi:''},{en:'',hi:''}], correct:0, explanation:'' });
  document.getElementById('qList').innerHTML = renderQuestions(draftTest);
}
async function aiGenerate(btn){
  const topic = document.getElementById('aiTopic').value.trim() || 'General Studies';
  const provider = document.getElementById('aiProvider').value;
  const difficulty = document.getElementById('aiDiff').value;
  const n = Math.max(1, +document.getElementById('aiCount').value || 1);

  // No backend configured yet — fall back to clearly-labelled sample questions
  // so the UI still demos the flow. Set AI_API_ENDPOINT above to go live.
  if(!AI_API_ENDPOINT){
    for(let i=0;i<n;i++){
      draftTest.questions.push({
        en:`[Sample — not AI-generated] Question on ${topic} (#${draftTest.questions.length+1}). Connect AI_API_ENDPOINT for real generation.`,
        hi:`[नमूना — एआई द्वारा नहीं बनाया गया] ${topic} पर प्रश्न। वास्तविक जनरेशन हेतु AI_API_ENDPOINT जोड़ें।`,
        opts:[{en:'Option A',hi:'विकल्प अ'},{en:'Option B',hi:'विकल्प ब'},{en:'Option C',hi:'विकल्प स'},{en:'Option D',hi:'विकल्प द'}],
        correct:0, explanation:''
      });
    }
    document.getElementById('qList').innerHTML = renderQuestions(draftTest);
    setToast(`${n} sample question(s) added — no AI backend connected. See README.md.`);
    return;
  }

  const originalLabel = btn.textContent;
  btn.disabled = true;
  btn.textContent = 'Generating…';

  try{
    const res = await fetch(AI_API_ENDPOINT, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        topic, provider, difficulty, count: n,
        examCategory: draftTest.category, subCategory: draftTest.sub, options: draftTest.options
      })
    });
    if(!res.ok) throw new Error('Backend returned status '+res.status);
    const data = await res.json();
    const generated = Array.isArray(data.questions) ? data.questions : [];
    if(generated.length === 0) throw new Error('No questions returned');

    generated.forEach(q=>{
      draftTest.questions.push({
        en: q.en || '', hi: q.hi || '',
        opts: (q.opts && q.opts.length ? q.opts : [{en:'',hi:''},{en:'',hi:''},{en:'',hi:''},{en:'',hi:''}]),
        correct: typeof q.correct === 'number' ? q.correct : 0,
        explanation: q.explanation || ''
      });
    });
    document.getElementById('qList').innerHTML = renderQuestions(draftTest);
    setToast(`${generated.length} AI-generated question(s) appended — review before publishing.`);
  }catch(err){
    console.error('AI generation failed:', err);
    setToast('AI generation failed — check AI_API_ENDPOINT and backend logs.');
  }finally{
    btn.disabled = false;
    btn.textContent = originalLabel;
  }
}
function saveDraft(publish){
  draftTest.published = publish;
  const idx = S.tests.findIndex(x=>x.id===draftTest.id);
  if(idx>-1) S.tests[idx] = draftTest; else S.tests.push(draftTest);
  setToast(publish? 'Test published.' : 'Draft saved.');
  go('#/teacher/tests');
}

/* ---- Teacher: Submissions ---- */
function pageTeacherSubmissions(testId){
  if(!requireRole('teacher')) return '';
  const t = S.tests.find(x=>x.id===testId);
  const subs = S.submissions.filter(s=>s.testId===testId);
  const body = `
    <a href="#/teacher/tests" class="muted" style="font-size:13.5px;">&larr; Back to tests</a>
    <h2 style="margin:12px 0 2px;font-size:22px;">${t?t.title:'Test'}</h2>
    <p class="muted" style="margin:0 0 20px;">${t?`${t.category} &middot; ${t.sub} &middot; ${t.type}`:''}</p>
    ${subs.length? subs.map((s,i)=>`
      <div class="card" style="padding:20px;margin-bottom:14px;">
        <div style="display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:10px;">
          <div><b>#${i+1} &middot; ${s.student}</b><div class="muted" style="font-size:13px;">${s.date}</div></div>
          <div style="display:flex;gap:8px;flex-wrap:wrap;">
            <span class="pill pill-green">Score ${s.score}/${(t.marksPerQ*t.questions.length).toFixed(0)}</span>
            <span class="pill pill-navy">Acc ${s.accuracy}%</span>
            <span class="pill pill-navy">${s.correct}&#10003; ${s.wrong}&#10007; ${s.blank}&#9679;</span>
          </div>
        </div>
        <div class="card" style="margin-top:14px;padding:14px 16px;background:#F6F8FC;border:none;">
          <b style="font-size:13.5px;">AI Summary</b>
          <p class="muted" style="margin:6px 0 0;font-size:14px;line-height:1.6;">${s.aiSummary}</p>
        </div>
      </div>`).join('') : `<p class="muted">No submissions yet.</p>`}
  `;
  return appShell('teacher','tests', body);
}

/* ---- Teacher: Chat ---- */
function pageTeacherChat(){
  if(!requireRole('teacher')) return '';
  const body = `
    <h2 style="margin:0 0 18px;font-size:24px;">Chat</h2>
    ${chatShell('teacher')}
  `;
  return appShell('teacher','chat', body);
}
function pageStudentChat(){
  if(!requireRole('student')) return '';
  const body = `
    <h2 style="margin:0 0 18px;font-size:24px;">Chat</h2>
    ${chatShell('student')}
  `;
  return appShell('student','chat', body);
}
function chatShell(role){
  const other = role==='teacher' ? S.student.name : S.teacher.name;
  return `
  <div class="chat-shell">
    <div style="border-right:1px solid var(--border);">
      <div style="padding:14px 16px;"><span class="eyebrow">Conversations</span></div>
      <div class="conv-item active">
        <b style="font-size:14.5px;">${other}</b>
        <div class="muted" style="font-size:12.5px;">${S.chat.length? (S.chat[S.chat.length-1].text.slice(0,30)) : 'Say hi 👋'}</div>
      </div>
    </div>
    <div style="display:flex;flex-direction:column;">
      <div id="chatMsgs" style="flex:1;overflow:auto;padding:18px;">
        ${S.chat.map(m=>`<div class="bubble ${m.from===role?'mine':'theirs'}">${m.text}</div>`).join('')}
      </div>
      <div style="border-top:1px solid var(--border);padding:12px;display:flex;gap:10px;">
        <input class="field" id="chatInput" placeholder="Type a message...">
        <button class="btn btn-saffron btn-sm" onclick="sendChat('${role}')">Send</button>
      </div>
    </div>
  </div>`;
}
function sendChat(role){
  const inp = document.getElementById('chatInput');
  if(!inp.value.trim()) return;
  S.chat.push({from:role, text:inp.value.trim()});
  inp.value='';
  render();
}

/* =========================================================
   STUDENT PAGES
   ========================================================= */
function pageStudentOverview(){
  if(!requireRole('student')) return '';
  const attempts = S.submissions.length;
  const avgAcc = attempts? Math.round(S.submissions.reduce((a,s)=>a+s.accuracy,0)/attempts) : 0;
  const body = `
    <div class="toast">&#9989; Welcome back, ${S.student.name}!</div>
    <div class="eyebrow">Student</div>
    <h2 style="margin:6px 0 20px;font-size:26px;">Hi, ${S.student.name}</h2>
    <div class="kpi-grid">
      <div class="card kpi-card"><span class="muted" style="font-size:13px;">Available tests</span><div class="kpi-num">${S.tests.filter(t=>t.published).length}</div><a href="#/student/catalog" class="muted" style="font-size:13px;">Browse tests &rarr;</a></div>
      <div class="card kpi-card"><span class="muted" style="font-size:13px;">Attempts</span><div class="kpi-num">${attempts}</div><a href="#/student/myattempts" class="muted" style="font-size:13px;">See results &rarr;</a></div>
      <div class="card kpi-card"><span class="muted" style="font-size:13px;">Avg accuracy</span><div class="kpi-num">${avgAcc}%</div></div>
    </div>
    <div class="card" style="padding:20px;">
      <h4 style="margin:0 0 12px;font-size:16px;">Latest updates</h4>
      ${S.notifications.slice(0,4).map(n=>`
        <div style="display:flex;justify-content:space-between;align-items:center;padding:10px 0;border-bottom:1px solid var(--border);">
          <div><span class="chip">${n.type}</span> <span style="margin-left:8px;font-size:14px;">${n.text}</span></div>
          ${n.link?`<a href="#/student/catalog" style="color:var(--saffron-dark);font-weight:700;font-size:13.5px;">Attempt &rarr;</a>`:''}
        </div>`).join('')}
    </div>
  `;
  return appShell('student','overview', body);
}

function pageStudentCatalog(){
  if(!requireRole('student')) return '';
  const body = `
    <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:20px;flex-wrap:wrap;gap:12px;">
      <h2 style="margin:0;font-size:24px;">Test catalog</h2>
      <div style="display:flex;gap:10px;">
        <input class="field" style="width:200px;" placeholder="Search...">
        <select class="field"><option>All categories</option><option>RPSC</option><option>RSSB</option></select>
        <select class="field"><option>All tiers</option><option>MINOR</option><option>MAJOR</option></select>
      </div>
    </div>
    <div class="feature-grid">
      ${S.tests.filter(t=>t.published).map(t=>`
        <div class="card feature-card">
          <div style="display:flex;gap:6px;margin-bottom:10px;flex-wrap:wrap;">
            <span class="pill pill-navy">${t.category}</span><span class="pill pill-navy">${t.tier}</span><span class="pill pill-navy">${t.type}</span>
          </div>
          <h4 style="margin:0 0 4px;font-size:16.5px;">${t.title}</h4>
          <p class="muted" style="margin:0 0 12px;font-size:13.5px;">${t.sub}</p>
          <div style="display:flex;gap:14px;font-size:13px;margin-bottom:14px;">
            <span><b>${t.questions.length}</b> Qs</span><span><b>${t.duration}</b> min</span><span><b>${t.marksPerQ}</b> marks/Q</span>
          </div>
          <button class="btn btn-saffron" style="width:100%;" onclick="startAttempt('${t.id}')">Start test</button>
        </div>`).join('')}
    </div>
  `;
  return appShell('student','catalog', body);
}

function startAttempt(testId){
  const t = S.tests.find(x=>x.id===testId);
  S.attempt = { testId, answers:new Array(t.questions.length).fill(null), bookmarked:new Array(t.questions.length).fill(false), current:0, secondsLeft:t.duration*60 };
  go('#/student/attempt');
}
let attemptTimer = null;
function pageStudentAttempt(){
  if(!requireRole('student')) return '';
  if(!S.attempt){ go('#/student/catalog'); return ''; }
  const t = S.tests.find(x=>x.id===S.attempt.testId);
  const qi = S.attempt.current;
  const q = t.questions[qi];
  const letters = ['A','B','C','D','E'];
  const body = `
    <div style="display:grid;grid-template-columns:1fr 260px;gap:20px;">
      <div class="card" style="padding:24px;">
        <div style="display:flex;justify-content:space-between;align-items:center;">
          <span class="pill pill-navy">${t.category} &middot; ${t.sub}</span>
          <span class="pill pill-saffron" id="timerPill">&#9201; ${fmtTime(S.attempt.secondsLeft)}</span>
        </div>
        <h3 style="margin:14px 0 2px;font-size:20px;">${t.title}</h3>
        <p class="muted" style="margin:0 0 18px;font-size:13.5px;">Question ${qi+1} of ${t.questions.length}</p>
        <p style="font-weight:700;font-size:16px;margin:0 0 4px;">${q.en}</p>
        <p class="hi" style="color:var(--saffron-dark);border-left:3px solid var(--saffron);padding-left:10px;margin:0 0 18px;">${q.hi}</p>
        ${q.opts.map((o,oi)=>`
          <div class="opt-row ${S.attempt.answers[qi]===oi?'picked':''}" style="cursor:pointer;" onclick="pickAnswer(${oi})">
            <span class="opt-letter">${letters[oi]}</span>
            <div><div>${o.en}</div><div class="hi muted" style="font-size:13px;">${o.hi}</div></div>
          </div>`).join('')}
        <div class="opt-row" style="cursor:pointer;justify-content:center;color:var(--muted);" onclick="pickAnswer(null)">
          <span class="opt-letter">&empty;</span> Leave unattempted
        </div>
        <div style="display:flex;justify-content:space-between;margin-top:18px;">
          <button class="btn btn-outline btn-sm" ${qi===0?'disabled style="opacity:.4;"':''} onclick="attemptNav(-1)">&larr; Prev</button>
          <button class="btn btn-ghost btn-sm" onclick="toggleBookmark()">${S.attempt.bookmarked[qi]?'&#9733; Bookmarked':'&#9734; Bookmark'}</button>
          <button class="btn btn-saffron btn-sm" ${qi===t.questions.length-1?'disabled style="opacity:.4;"':''} onclick="attemptNav(1)">Next &rarr;</button>
        </div>
      </div>
      <div class="card" style="padding:20px;height:fit-content;">
        <div class="eyebrow" style="margin-bottom:12px;">Navigator</div>
        <div class="nav-grid">
          ${t.questions.map((_,i)=>`<button class="qnum ${S.attempt.answers[i]!=null?'answered':''} ${i===qi?'current':''}" onclick="jumpTo(${i})">${i+1}</button>`).join('')}
        </div>
        <p style="margin:16px 0 4px;font-size:13.5px;">Answered: <b>${S.attempt.answers.filter(a=>a!=null).length}</b> / ${t.questions.length}</p>
        <p style="margin:0 0 16px;font-size:13.5px;">Bookmarked: <b>${S.attempt.bookmarked.filter(Boolean).length}</b></p>
        <button class="btn btn-saffron" style="width:100%;" onclick="submitTest()">Submit test</button>
      </div>
    </div>
  `;
  return appShell('student','catalog', body);
}
function fmtTime(s){ const m=Math.floor(s/60); const sec=s%60; return `${m}:${sec.toString().padStart(2,'0')}`; }
function pickAnswer(oi){ S.attempt.answers[S.attempt.current]=oi; render(); }
function toggleBookmark(){ S.attempt.bookmarked[S.attempt.current]=!S.attempt.bookmarked[S.attempt.current]; render(); }
function attemptNav(d){ S.attempt.current+=d; render(); }
function jumpTo(i){ S.attempt.current=i; render(); }
function submitTest(){
  const t = S.tests.find(x=>x.id===S.attempt.testId);
  let correct=0,wrong=0,blank=0,marks=0;
  t.questions.forEach((q,i)=>{
    const a = S.attempt.answers[i];
    if(a==null){ blank++; }
    else if(a===q.correct){ correct++; marks+=t.marksPerQ; }
    else { wrong++; marks-=t.marksPerQ*t.negRatio; }
  });
  const total = t.questions.length*t.marksPerQ;
  const acc = Math.round((correct/t.questions.length)*10000)/100;
  const sub = {
    id:uid(), testId:t.id, student:S.student.name, date:new Date().toLocaleString('en-IN'),
    answers:S.attempt.answers.slice(), score:Math.round(marks*100)/100, accuracy:acc, correct, wrong, blank,
    timeTaken: fmtTime(t.duration*60 - S.attempt.secondsLeft),
    aiSummary: correct===t.questions.length
      ? "Excellent work — the student answered every question correctly, showing strong command of the topic."
      : "The student demonstrates a reasonable grasp of the core topic but should revisit the questions marked wrong to close specific factual gaps.",
    weak: wrong>0 ? ["Topic accuracy under time pressure","Factual precision on state-specific facts"] : []
  };
  S.submissions.unshift(sub);
  S.notifications.unshift({type:'result', text:`Result ready: ${t.title}`});
  S.attempt = null;
  go('#/student/result/'+sub.id);
}

function pageStudentMyAttempts(){
  if(!requireRole('student')) return '';
  const body = `
    <h2 style="margin:0 0 20px;font-size:24px;">My attempts</h2>
    ${S.submissions.length? S.submissions.map(s=>{
      const t = S.tests.find(x=>x.id===s.testId);
      return `
      <div class="list-row" style="cursor:pointer;" onclick="go('#/student/result/${s.id}')">
        <div><b>${t?t.title:'Test'}</b><div class="muted" style="font-size:13px;">${t?t.category:''} &middot; ${s.date}</div></div>
        <div style="display:flex;gap:8px;">
          <span class="pill pill-green">Score ${s.score} / ${(t.marksPerQ*t.questions.length)}</span>
          <span class="pill pill-navy">Accuracy ${s.accuracy}%</span>
        </div>
      </div>`;
    }).join('') : '<p class="muted">No attempts yet — take a test from the catalog.</p>'}
  `;
  return appShell('student','attempts', body);
}

function pageStudentResult(subId){
  if(!requireRole('student')) return '';
  const s = S.submissions.find(x=>x.id===subId) || S.submissions[0];
  if(!s) { go('#/student/myattempts'); return ''; }
  const t = S.tests.find(x=>x.id===s.testId);
  const body = `
    <a href="#/student/myattempts" class="muted" style="font-size:13.5px;">&larr; Back to attempts</a>
    <h2 style="margin:12px 0 2px;font-size:22px;">${t.title}</h2>
    <p class="muted" style="margin:0 0 20px;">${t.category} &middot; ${t.sub}</p>
    <div class="kpi-grid" style="grid-template-columns:repeat(4,1fr);">
      <div class="card kpi-card"><span class="muted" style="font-size:12.5px;">SCORE</span><div class="kpi-num" style="font-size:24px;">${s.score} / ${(t.marksPerQ*t.questions.length)}</div></div>
      <div class="card kpi-card"><span class="muted" style="font-size:12.5px;">ACCURACY</span><div class="kpi-num" style="font-size:24px;">${s.accuracy}%</div></div>
      <div class="card kpi-card"><span class="muted" style="font-size:12.5px;">CORRECT / WRONG / BLANK</span><div class="kpi-num" style="font-size:24px;">${s.correct}&middot;${s.wrong}&middot;${s.blank}</div></div>
      <div class="card kpi-card"><span class="muted" style="font-size:12.5px;">TIME TAKEN</span><div class="kpi-num" style="font-size:24px;">${s.timeTaken}</div></div>
    </div>
    <div class="card" style="padding:20px;margin-bottom:20px;">
      <div style="display:flex;gap:10px;align-items:center;margin-bottom:10px;"><div class="feature-icon" style="width:30px;height:30px;background:var(--navy);color:#fff;margin:0;">&#128202;</div><b>AI Analysis</b></div>
      <p class="muted" style="font-size:14.5px;line-height:1.7;margin:0 0 12px;">${s.aiSummary}</p>
      ${s.weak.length? `<div style="margin-bottom:4px;font-weight:700;font-size:13px;color:var(--navy);">&#8599; Weak areas to revise</div><div style="display:flex;gap:8px;flex-wrap:wrap;">${s.weak.map(w=>`<span class="chip">${w}</span>`).join('')}</div>`:''}
    </div>
    <h4 style="margin:0 0 14px;">Question-by-question review</h4>
    ${t.questions.map((q,i)=>{
      const a = s.answers[i];
      return `
      <div class="card" style="padding:18px;margin-bottom:12px;">
        <div style="display:flex;gap:8px;align-items:baseline;">
          <span>${a===q.correct?'&#9989;':'&#10060;'}</span><b>Q${i+1}</b>
        </div>
        <p style="font-weight:600;margin:8px 0 2px;">${q.en}</p>
        <p class="hi muted" style="border-left:3px solid var(--saffron);padding-left:10px;margin:0 0 12px;">${q.hi}</p>
        ${q.opts.map((o,oi)=>`
          <div class="opt-row ${oi===q.correct?'correct':(oi===a?'picked':'')}">
            <span class="opt-letter">${['A','B','C','D'][oi]}</span>
            <div style="flex:1;">${o.en} <span class="hi muted" style="font-size:12.5px;">/ ${o.hi}</span></div>
            ${oi===q.correct?'<span class="pill pill-green">Correct answer</span>':''}
          </div>`).join('')}
        ${q.explanation?`<p class="muted" style="font-size:13.5px;margin:8px 0 0;"><b>Explanation:</b> ${q.explanation}</p>`:''}
      </div>`;
    }).join('')}
  `;
  return appShell('student','attempts', body);
}

function pageStudentNotifications(){
  if(!requireRole('student')) return '';
  const body = `
    <h2 style="margin:0 0 20px;font-size:24px;">Notifications</h2>
    <div class="card">
      ${S.notifications.map((n,i)=>`
        <div style="display:flex;justify-content:space-between;align-items:center;padding:16px 20px;${i<S.notifications.length-1?'border-bottom:1px solid var(--border);':''}">
          <div><span class="chip">${n.type}</span> <span style="margin-left:10px;font-size:14.5px;">${n.text}</span></div>
          ${n.link?`<a href="#/student/catalog" style="color:var(--saffron-dark);font-weight:700;font-size:13.5px;">Attempt &rarr;</a>`:''}
        </div>`).join('')}
    </div>
  `;
  return appShell('student','notif', body);
}

/* =========================================================
   ADMIN
   ========================================================= */
let adminTab='waitlist';
function pageAdmin(){
  const body = S.adminUnlocked ? `
    <div class="toast">&#9989; Loaded</div>
    <div class="card" style="padding:20px;margin-bottom:20px;">
      <label class="field-label">Admin token</label>
      <div style="display:flex;gap:10px;">
        <input class="field" value="${S.ADMIN_TOKEN}" readonly>
        <button class="btn btn-navy btn-sm" onclick="S.adminUnlocked=false;render();">Lock</button>
      </div>
    </div>
    <div class="tabs" style="margin-bottom:18px;">
      <button class="tab-btn ${adminTab==='waitlist'?'active':''}" onclick="adminTab='waitlist';render();">Waitlist (${S.waitlist.length})</button>
      <button class="tab-btn ${adminTab==='contact'?'active':''}" onclick="adminTab='contact';render();">Contact (${S.contactMsgs.length})</button>
    </div>
    <div class="card" style="overflow:auto;">
      ${adminTab==='waitlist' ? `
      <table class="leads"><thead><tr><th>Name</th><th>Email</th><th>Phone</th><th>Exam</th><th>Date</th></tr></thead>
      <tbody>${S.waitlist.map(w=>`<tr><td><b>${w.name}</b></td><td>${w.email}</td><td>${w.phone}</td><td><span class="pill pill-navy">${w.exam}</span></td><td class="muted">${w.date}</td></tr>`).join('')}</tbody></table>`
      : `
      <table class="leads"><thead><tr><th>Name</th><th>Email</th><th>Message</th></tr></thead>
      <tbody>${S.contactMsgs.map(c=>`<tr><td><b>${c.name}</b></td><td>${c.email}</td><td>${c.message}</td></tr>`).join('')}</tbody></table>`}
    </div>
  ` : `
    <div class="card" style="padding:20px;max-width:500px;">
      <label class="field-label">Admin token</label>
      <div style="display:flex;gap:10px;">
        <input class="field" id="adminTokenInput" placeholder="parikshapath-admin-2026">
        <button class="btn btn-saffron btn-sm" onclick="adminLoad()">Load</button>
      </div>
    </div>`;
  return `
  <div class="navbar"><div class="wrap"><div class="brand"><span class="brand-badge">${CAP_ICON}</span><span>ParikshaPath — Admin Leads</span></div></div></div>
  <div class="wrap" style="padding-top:26px;">${body}</div>
  `;
}
function adminLoad(){
  const v = document.getElementById('adminTokenInput').value;
  if(v===S.ADMIN_TOKEN){ S.adminUnlocked=true; render(); }
  else { setToast('Invalid admin token.', true); render(); }
}

/* =========================================================
   PUBLIC ACTIONS
   ========================================================= */
function submitWaitlist(e){
  e.preventDefault();
  const fd = new FormData(e.target);
  S.waitlist.unshift({ name:fd.get('name'), email:fd.get('email'), phone:fd.get('phone'), exam:fd.get('exam'), date:new Date().toLocaleString('en-IN') });
  e.target.reset();
  setToast('You are on the waitlist!');
  alert('Thanks! You have been added to the ParikshaPath waitlist.');
}
function submitContact(e){
  e.preventDefault();
  const fd = new FormData(e.target);
  S.contactMsgs.unshift({ name:fd.get('name'), email:fd.get('email'), message:fd.get('message') });
  e.target.reset();
  alert('Message sent — we will respond within 24 hours.');
}
function setToast(msg){ /* lightweight, using alert-free inline toast pattern already baked into pages */ }

/* =========================================================
   ROUTER
   ========================================================= */
function render(){
  const h = location.hash || '#/';
  let html = '';
  const parts = h.replace('#/','').split('/').filter(Boolean);

  if(h==='#/'||h===''){ html = pageHome(); }
  else if(h==='#/about'){ html = pageAbout(); }
  else if(h==='#/pricing'){ html = pagePricing(); }
  else if(h==='#/faq'){ html = pageFaq(); }
  else if(h==='#/contact'){ html = pageContact(); }
  else if(h==='#/login'){ html = pageLogin(); }
  else if(h==='#/signup'){ html = pageSignup(); }
  else if(h==='#/admin'){ html = pageAdmin(); }
  else if(h==='#/teacher/overview'){ html = pageTeacherOverview(); }
  else if(h==='#/teacher/students'){ html = pageTeacherStudents(); }
  else if(h==='#/teacher/tests'){ html = pageTeacherTests(); }
  else if(h==='#/teacher/tests/new'){ html = pageTestEditor('new'); }
  else if(parts[0]==='teacher' && parts[1]==='tests' && parts[3]==='edit'){ html = pageTestEditor(parts[2]); }
  else if(parts[0]==='teacher' && parts[1]==='tests' && parts[3]==='submissions'){ html = pageTeacherSubmissions(parts[2]); }
  else if(h==='#/teacher/chat'){ html = pageTeacherChat(); }
  else if(h==='#/student/overview'){ html = pageStudentOverview(); }
  else if(h==='#/student/catalog'){ html = pageStudentCatalog(); }
  else if(h==='#/student/attempt'){ html = pageStudentAttempt(); }
  else if(h==='#/student/myattempts'){ html = pageStudentMyAttempts(); }
  else if(parts[0]==='student' && parts[1]==='result'){ html = pageStudentResult(parts[2]); }
  else if(h==='#/student/chat'){ html = pageStudentChat(); }
  else if(h==='#/student/notifications'){ html = pageStudentNotifications(); }
  else { html = pageHome(); }

  document.getElementById('app').innerHTML = html;
  startAttemptTimerIfNeeded();
}

function startAttemptTimerIfNeeded(){
  if(attemptTimer){ clearInterval(attemptTimer); attemptTimer=null; }
  if(location.hash==='#/student/attempt' && S.attempt){
    attemptTimer = setInterval(()=>{
      if(!S.attempt) { clearInterval(attemptTimer); return; }
      S.attempt.secondsLeft--;
      const pill = document.getElementById('timerPill');
      if(pill) pill.innerHTML = '&#9201; '+fmtTime(Math.max(S.attempt.secondsLeft,0));
      if(S.attempt.secondsLeft<=0){ clearInterval(attemptTimer); submitTest(); }
    },1000);
  }
}

onRoute();
</script>
</body>
</html>
