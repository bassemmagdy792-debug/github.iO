<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1"/>
<title>Improve Your English with Toki</title>
<link href="https://fonts.googleapis.com/css2?family=Nunito:wght@400;600;700;800;900&family=Baloo+2:wght@700;800&display=swap" rel="stylesheet"/>
<script src="https://unpkg.com/react@18/umd/react.production.min.js"></script>
<script src="https://unpkg.com/react-dom@18/umd/react-dom.production.min.js"></script>
<script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.0/dist/chart.umd.min.js"></script>
<style>
  *{box-sizing:border-box;margin:0;padding:0;-webkit-tap-highlight-color:transparent}
  :root{
    --blue:#003B8E;--blue2:#1a56c4;--yellow:#FFD400;--yellow2:#ffe566;
    --white:#fff;--bg:#eef2ff;--gray:#64748b;--light:#f8fafc;
    --green:#16a34a;--red:#dc2626;--orange:#ea580c;
    --shadow:0 4px 24px rgba(0,59,142,.12);--shadow2:0 8px 40px rgba(0,59,142,.18);
    --r:16px;--r2:24px;--r3:32px;
  }
  html,body{height:100%;overflow:hidden}
  body{font-family:'Nunito',sans-serif;background:var(--bg);color:#1e293b}
  #root{height:100vh;display:flex;flex-direction:column;overflow:hidden}

  /* Buttons */
  .btn{display:inline-flex;align-items:center;justify-content:center;gap:8px;padding:11px 22px;border-radius:14px;border:none;cursor:pointer;font-family:'Nunito',sans-serif;font-weight:800;font-size:14px;transition:all .18s;outline:none;white-space:nowrap}
  .btn:active{transform:scale(.97)}
  .btn-primary{background:var(--blue);color:#fff;box-shadow:0 4px 14px rgba(0,59,142,.3)}
  .btn-primary:hover{background:var(--blue2)}
  .btn-yellow{background:var(--yellow);color:var(--blue)}
  .btn-yellow:hover{background:var(--yellow2)}
  .btn-ghost{background:rgba(255,255,255,.18);color:#fff;border:1.5px solid rgba(255,255,255,.3)}
  .btn-ghost:hover{background:rgba(255,255,255,.28)}
  .btn-outline{background:transparent;color:var(--blue);border:2px solid var(--blue)}
  .btn-outline:hover{background:#dbeafe}
  .btn-danger{background:var(--red);color:#fff}
  .btn-success{background:var(--green);color:#fff}
  .btn-sm{padding:7px 14px;font-size:13px;border-radius:10px}
  .btn-xs{padding:4px 10px;font-size:12px;border-radius:8px}
  .btn:disabled{opacity:.5;cursor:not-allowed}

  /* Inputs */
  input,textarea,select{
    width:100%;padding:12px 16px;border:2px solid #e2e8f0;border-radius:12px;
    font-size:15px;font-family:'Nunito',sans-serif;outline:none;
    transition:border .2s,box-shadow .2s;background:#fff;color:#1e293b
  }
  input:focus,textarea:focus,select:focus{border-color:var(--blue);box-shadow:0 0 0 3px rgba(0,59,142,.1)}
  textarea{resize:vertical;min-height:90px}

  /* Cards */
  .card{background:#fff;border-radius:var(--r2);padding:20px;box-shadow:var(--shadow)}
  .card-sm{background:#fff;border-radius:var(--r);padding:14px 16px;box-shadow:0 2px 10px rgba(0,59,142,.08)}

  /* Pills / badges */
  .pill{display:inline-flex;align-items:center;padding:3px 11px;border-radius:20px;font-size:12px;font-weight:800}
  .pill-blue{background:#dbeafe;color:#1d4ed8}
  .pill-green{background:#dcfce7;color:#15803d}
  .pill-yellow{background:#fef9c3;color:#854d0e}
  .pill-red{background:#fee2e2;color:#b91c1c}
  .pill-gray{background:#f1f5f9;color:#475569}
  .pill-purple{background:#ede9fe;color:#6d28d9}
  .pill-orange{background:#fff7ed;color:#c2410c}

  /* Avatar */
  .avatar{width:40px;height:40px;border-radius:50%;background:var(--blue);color:#fff;display:flex;align-items:center;justify-content:center;font-weight:900;font-size:14px;flex-shrink:0}

  /* Modal */
  .modal-backdrop{position:fixed;inset:0;background:rgba(15,23,42,.55);backdrop-filter:blur(4px);display:flex;align-items:flex-end;justify-content:center;z-index:200;padding:0}
  @media(min-width:640px){.modal-backdrop{align-items:center;padding:16px}}
  .modal-box{background:#fff;border-radius:28px 28px 0 0;width:100%;max-width:520px;max-height:92vh;overflow-y:auto;padding:24px 20px 32px;animation:slideUp .25s ease}
  @media(min-width:640px){.modal-box{border-radius:28px;padding:28px}}
  @keyframes slideUp{from{transform:translateY(60px);opacity:0}to{transform:translateY(0);opacity:1}}

  /* Toast */
  .toast{position:fixed;bottom:100px;left:50%;transform:translateX(-50%);background:#1e293b;color:#fff;padding:12px 22px;border-radius:100px;font-weight:800;font-size:14px;z-index:300;white-space:nowrap;animation:toastIn .25s ease}
  @keyframes toastIn{from{opacity:0;transform:translateX(-50%) translateY(10px)}to{opacity:1;transform:translateX(-50%) translateY(0)}}

  /* Nav */
  .bottom-nav{position:fixed;bottom:0;left:0;right:0;background:#fff;border-top:1.5px solid #e2e8f0;display:flex;justify-content:space-around;padding:6px 0 calc(6px + env(safe-area-inset-bottom));z-index:100;box-shadow:0 -4px 20px rgba(0,59,142,.08)}
  .nav-btn{display:flex;flex-direction:column;align-items:center;gap:3px;padding:6px 16px;border:none;background:transparent;cursor:pointer;color:#94a3b8;font-family:'Nunito',sans-serif;font-size:11px;font-weight:700;border-radius:12px;transition:all .2s;min-width:60px}
  .nav-btn.active{color:var(--blue)}
  .nav-btn .nav-icon{font-size:22px;line-height:1;transition:transform .2s}
  .nav-btn.active .nav-icon{transform:scale(1.15)}

  /* Top bar */
  .topbar{background:var(--blue);color:#fff;padding:12px 16px;display:flex;align-items:center;justify-content:space-between;flexShrink:0}
  .topbar-title{font-family:'Baloo 2',sans-serif;font-size:18px;font-weight:800}

  /* Scroll area */
  .scroll-area{flex:1;overflow-y:auto;padding:16px;padding-bottom:90px;-webkit-overflow-scrolling:touch}

  /* Challenge card */
  .challenge-hero{background:linear-gradient(135deg,#003B8E 0%,#1a56c4 60%,#2563eb 100%);color:#fff;border-radius:var(--r2);padding:22px;margin-bottom:14px;position:relative;overflow:hidden}
  .challenge-hero::before{content:'';position:absolute;right:-30px;top:-30px;width:140px;height:140px;border-radius:50%;background:rgba(255,212,0,.12)}
  .challenge-hero::after{content:'';position:absolute;right:30px;bottom:-40px;width:90px;height:90px;border-radius:50%;background:rgba(255,255,255,.06)}

  /* Stats grid */
  .stats-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:10px;margin-bottom:14px}
  .stat-box{background:#fff;border-radius:var(--r);padding:14px 10px;text-align:center;box-shadow:0 2px 10px rgba(0,59,142,.07)}
  .stat-val{font-family:'Baloo 2',sans-serif;font-size:26px;font-weight:800;color:var(--blue);line-height:1}
  .stat-lbl{font-size:11px;color:var(--gray);font-weight:700;margin-top:3px}

  /* Submission row */
  .sub-row{background:#fff;border-radius:var(--r);padding:14px;border-left:4px solid var(--blue);margin-bottom:10px;box-shadow:0 2px 8px rgba(0,59,142,.06)}
  .sub-row.approved{border-left-color:var(--green)}
  .sub-row.rejected{border-left-color:var(--red)}
  .sub-row.pending{border-left-color:var(--yellow)}

  /* Toki bubble */
  .toki-wrap{display:flex;align-items:flex-end;gap:10px;margin-bottom:16px}
  .toki-face{width:50px;height:50px;border-radius:50%;background:var(--yellow);display:flex;align-items:center;justify-content:center;font-size:26px;flex-shrink:0;box-shadow:0 4px 14px rgba(255,212,0,.4);animation:tokiFloat 3s ease-in-out infinite}
  @keyframes tokiFloat{0%,100%{transform:translateY(0)}50%{transform:translateY(-4px)}}
  .toki-msg{background:var(--yellow);border-radius:16px 16px 16px 4px;padding:12px 16px;font-weight:800;color:var(--blue);font-size:14px;line-height:1.5;max-width:260px;box-shadow:0 4px 14px rgba(255,212,0,.25)}

  /* Leaderboard */
  .lb-row{display:flex;align-items:center;gap:12px;padding:12px 14px;border-radius:14px;margin-bottom:8px;transition:transform .15s}
  .lb-row:hover{transform:scale(1.01)}
  .lb-row.gold{background:linear-gradient(135deg,#fef9c3,#fef3c7)}
  .lb-row.silver{background:linear-gradient(135deg,#f1f5f9,#e2e8f0)}
  .lb-row.bronze{background:linear-gradient(135deg,#fff7ed,#fed7aa)}
  .lb-row.normal{background:#f8fafc}

  /* Badge */
  .badge-card{border-radius:14px;padding:14px;text-align:center;transition:transform .15s}
  .badge-card:hover{transform:scale(1.04)}
  .badge-card.unlocked{background:linear-gradient(135deg,#fef9c3,#fef3c7);border:2px solid #fcd34d}
  .badge-card.locked{background:#f1f5f9;opacity:.55}

  /* Progress bar */
  .pbar{background:#e2e8f0;border-radius:100px;height:8px;overflow:hidden}
  .pbar-fill{height:8px;border-radius:100px;background:linear-gradient(90deg,var(--blue),var(--blue2));transition:width .6s ease}

  /* Section header */
  .sec-hd{display:flex;align-items:center;justify-content:space-between;margin-bottom:12px}
  .sec-title{font-family:'Baloo 2',sans-serif;font-size:17px;font-weight:800;color:var(--blue)}

  /* Type selector */
  .type-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:8px;margin-bottom:14px}
  .type-btn{padding:10px 6px;border-radius:12px;border:2px solid #e2e8f0;background:#fff;cursor:pointer;text-align:center;font-family:'Nunito',sans-serif;font-size:12px;font-weight:800;color:var(--gray);transition:all .18s}
  .type-btn.selected{border-color:var(--blue);background:#dbeafe;color:var(--blue)}
  .type-btn .type-icon{font-size:20px;display:block;margin-bottom:4px}

  /* Announcement banner */
  .announce{background:linear-gradient(135deg,#fef9c3,#fffbeb);border:1.5px solid #fcd34d;border-radius:var(--r);padding:12px 14px;margin-bottom:14px;font-size:14px;font-weight:700;color:#854d0e}

  /* Points chip */
  .pts-chip{background:var(--yellow);color:var(--blue);border-radius:100px;padding:5px 14px;font-weight:900;font-size:14px;font-family:'Baloo 2',sans-serif}

  /* Group chip */
  .group-chip{background:#dbeafe;color:var(--blue);border-radius:8px;padding:2px 8px;font-size:11px;font-weight:800}

  /* Form label */
  .flabel{display:block;font-size:13px;font-weight:800;color:#334155;margin-bottom:5px}

  /* Empty state */
  .empty{text-align:center;padding:40px 20px;color:var(--gray)}
  .empty-icon{font-size:48px;margin-bottom:10px}
  .empty-title{font-weight:800;font-size:16px;margin-bottom:4px}
  .empty-sub{font-size:13px}

  /* Tab bar */
  .tab-bar{display:flex;gap:6px;margin-bottom:14px;overflow-x:auto;padding-bottom:2px;scrollbar-width:none}
  .tab-bar::-webkit-scrollbar{display:none}
  .tab-item{padding:8px 16px;border-radius:100px;font-weight:800;font-size:13px;cursor:pointer;border:none;font-family:'Nunito',sans-serif;white-space:nowrap;transition:all .18s;background:#e2e8f0;color:var(--gray)}
  .tab-item.active{background:var(--blue);color:#fff}

  /* Celebration */
  @keyframes bounce{0%,100%{transform:scale(1)}50%{transform:scale(1.08)}}
  .celebrate{animation:bounce .5s ease 3}

  /* Scrollbar */
  ::-webkit-scrollbar{width:4px;height:4px}
  ::-webkit-scrollbar-track{background:transparent}
  ::-webkit-scrollbar-thumb{background:#cbd5e1;border-radius:4px}

  /* Divider */
  .divider{height:1px;background:#f1f5f9;margin:12px 0}

  /* Safe area */
  .safe-bottom{padding-bottom:calc(80px + env(safe-area-inset-bottom))}

  /* Activity card */
  .activity-card{background:#fff;border-radius:var(--r2);padding:20px;margin-bottom:14px;box-shadow:var(--shadow);transition:transform .15s}
  .activity-card:hover{transform:scale(1.02)}
  .activity-media{width:100%;border-radius:12px;margin-bottom:12px;background:#f8fafc;min-height:200px;display:flex;align-items:center;justify-content:center;color:#94a3b8;font-size:14px}
  .activity-media img,.activity-media video{width:100%;border-radius:12px;object-fit:cover}
  .activity-poll-option{background:#f8fafc;border:2px solid #e2e8f0;border-radius:12px;padding:12px;margin-bottom:8px;cursor:pointer;transition:all .18s}
  .activity-poll-option:hover{border-color:var(--blue);background:#dbeafe}
  .activity-poll-option.selected{border-color:var(--blue);background:#dbeafe;color:var(--blue)}

  /* File upload */
  .file-upload{border:2px dashed #cbd5e1;border-radius:12px;padding:20px;text-align:center;background:#f8fafc;cursor:pointer;transition:all .18s}
  .file-upload:hover{border-color:var(--blue);background:#dbeafe}
  .file-upload.dragging{border-color:var(--blue);background:#dbeafe}
</style>
</head>
<body>
<div id="root"></div>
<script type="text/babel">
const {useState,useEffect,useRef,useCallback,useMemo}=React;

/* ═══════════════════ DATABASE ═══════════════════ */
const DB='toki_v5';
function getDB(){try{const d=localStorage.getItem(DB);return d?JSON.parse(d):null}catch{return null}}
function saveDB(db){try{localStorage.setItem(DB,JSON.stringify(db))}catch{}}
function freshDB(){
  return{
    admins:[{phone:'01093179016',password:'admin123',name:'Admin Teacher'}],
    groups:['English Heroes 1','English Heroes 2','English Heroes 3'],
    students:[
      {id:'s1',name:'Ahmed Mohamed',phone:'01001111111',password:'123456',group:'English Heroes 1',points:120,createdAt:new Date().toISOString()},
      {id:'s2',name:'Sara Ali',phone:'01002222222',password:'123456',group:'English Heroes 1',points:85,createdAt:new Date().toISOString()},
      {id:'s3',name:'Omar Hassan',phone:'01003333333',password:'123456',group:'English Heroes 2',points:200,createdAt:new Date().toISOString()},
      {id:'s4',name:'Nour Khaled',phone:'01004444444',password:'123456',group:'English Heroes 2',points:45,createdAt:new Date().toISOString()},
      {id:'s5',name:'Youssef Sameh',phone:'01005555555',password:'123456',group:'English Heroes 3',points:160,createdAt:new Date().toISOString()},
    ],
    challenges:[
      {id:'c1',day:1,title:'Weather Words',description:'Record yourself saying weather words',instructions:'Say: Today is sunny and windy.',deadline:'Today 8 PM',group:'All',type:'voice',createdAt:new Date().toISOString()},
      {id:'c2',day:2,title:'Self Introduction',description:'Introduce yourself in English',instructions:'Say your name, age, and favorite color.',deadline:'Tomorrow 7 PM',group:'All',type:'video',createdAt:new Date().toISOString()},
    ],
    submissions:[],
    announcements:[{id:'a1',text:'🎉 Welcome to Improve Your English with Toki! Start your learning journey now!',createdAt:new Date().toISOString()}],
    activities:[],
    activityResponses:[]
  };
}
function loadDB(){
  const d=getDB();
  if(d)return d;
  const n=freshDB();
  saveDB(n);
  return n;
}
function uid(){return Date.now().toString(36)+Math.random().toString(36).slice(2)}
function initials(name){return(name||'?').split(' ').slice(0,2).map(n=>n[0]||'').join('').toUpperCase()}
function fmtDate(iso){return new Date(iso).toLocaleString('en-US',{month:'short',day:'numeric',hour:'2-digit',minute:'2-digit'})}
function today(){return new Date().toDateString()}

/* ═══════════════════ TOKI ═══════════════════ */
function Toki({msg}){
  return(
    <div className="toki-wrap">
      <div className="toki-face">🐥</div>
      <div className="toki-msg">{msg}</div>
    </div>
  );
}

/* ═══════════════════ TOAST ═══════════════════ */
function Toast({message,onDone}){
  useEffect(()=>{const t=setTimeout(onDone,2400);return()=>clearTimeout(t)},[]);
  return <div className="toast">{message}</div>;
}

/* ═══════════════════ LOGIN ═══════════════════ */
function Login({onLogin}){
  const [phone,setPhone]=useState('');
  const [pass,setPass]=useState('');
  const [err,setErr]=useState('');
  const [loading,setLoading]=useState(false);

  function doLogin(){
    setErr('');setLoading(true);
    setTimeout(()=>{
      const db=loadDB();
      const admin=db.admins.find(a=>a.phone===phone&&a.password===pass);
      if(admin){onLogin({role:'admin',user:admin});return}
      const student=db.students.find(s=>s.phone===phone&&s.password===pass);
      if(student){onLogin({role:'student',user:student});return}
      setErr('Wrong phone or password. Try again.');
      setLoading(false);
    },500);
  }

  return(
    <div style={{minHeight:'100vh',display:'flex',flexDirection:'column',alignItems:'center',justifyContent:'center',background:'linear-gradient(160deg,#003B8E 0%,#1a56c4 50%,#003B8E 100%)',padding:20}}>
      {/* Decorative circles */}
      <div style={{position:'fixed',top:-60,right:-60,width:220,height:220,borderRadius:'50%',background:'rgba(255,212,0,.1)',pointerEvents:'none'}}/>
      <div style={{position:'fixed',bottom:-80,left:-80,width:280,height:280,borderRadius:'50%',background:'rgba(255,255,255,.05)',pointerEvents:'none'}}/>

      <div style={{width:'100%',maxWidth:380,position:'relative',zIndex:1}}>
        {/* Logo */}
        <div style={{textAlign:'center',marginBottom:32}}>
          <div style={{width:80,height:80,borderRadius:'50%',background:'#FFD400',display:'flex',alignItems:'center',justifyContent:'center',fontSize:44,margin:'0 auto 14px',boxShadow:'0 8px 28px rgba(255,212,0,.5)',animation:'tokiFloat 3s ease-in-out infinite'}}>🐥</div>
          <h1 style={{fontFamily:"'Baloo 2',sans-serif",fontSize:32,fontWeight:800,color:'#fff',letterSpacing:'-0.5px'}}>Improve Your English with Toki</h1>
          <p style={{color:'rgba(255,255,255,.65)',fontSize:14,marginTop:4,fontWeight:600}}>English Learning Platform</p>
        </div>

        {/* Card */}
        <div style={{background:'#fff',borderRadius:28,padding:28,boxShadow:'0 20px 60px rgba(0,0,0,.25)'}}>
          <div style={{textAlign:'center',marginBottom:24}}>
            <div style={{width:60,height:60,borderRadius:'50%',background:'#FFD400',display:'flex',alignItems:'center',justifyContent:'center',fontSize:32,margin:'0 auto 12px',boxShadow:'0 8px 28px rgba(255,212,0,.5)',animation:'tokiFloat 3s ease-in-out infinite'}}>🐥</div>
            <h1 style={{fontFamily:"'Baloo 2',sans-serif",fontSize:24,fontWeight:800,color:'#003B8E',marginBottom:4}}>Improve Your English with Toki</h1>
          </div>
          <div style={{marginBottom:14}}>
            <label className="flabel">📱 Phone</label>
            <input value={phone} onChange={e=>setPhone(e.target.value)} placeholder="01XXXXXXXXX" type="tel" autoComplete="tel"/>
          </div>
          <div style={{marginBottom:18}}>
            <label className="flabel">🔒 Password</label>
            <input value={pass} onChange={e=>setPass(e.target.value)} placeholder="Password" type="password" onKeyDown={e=>e.key==='Enter'&&doLogin()}/>
          </div>
          {err&&<div style={{background:'#fee2e2',color:'#b91c1c',borderRadius:10,padding:'9px 14px',fontSize:13,fontWeight:700,marginBottom:12}}>⚠️ {err}</div>}
          <button className="btn btn-primary" style={{width:'100%',fontSize:16,padding:14,borderRadius:14}} onClick={doLogin} disabled={loading}>
            {loading?'Logging in...':'Login'}
          </button>
        </div>
      </div>
    </div>
  );
}

/* ═══════════════════ ADMIN APP ═══════════════════ */
function AdminApp({session,onLogout}){
  const [tab,setTab]=useState('dashboard');
  const [db,setDb]=useState(loadDB);
  const [toast,setToast]=useState('');

  function update(newDb){
  saveDB(newDb);
  setDb({...newDb});
}
  function showToast(msg){setToast(msg);setTimeout(()=>setToast(''),2500)}

  const todaySubs=db.submissions.filter(s=>new Date(s.submittedAt).toDateString()===today());
  const uniqueToday=new Set(todaySubs.map(s=>s.studentId)).size;
  const missing=db.students.filter(s=>!todaySubs.find(t=>t.studentId===s.id));
  const participation=db.students.length?Math.round(uniqueToday/db.students.length*100):0;

  const tabs=[['dashboard','📊','Dashboard'],['activities','📱','Activities'],['challenges','🎯','Challenges'],['students','👥','Students'],['leaderboard','🏆','Leaders']];

  return(
    <div style={{height:'100vh',display:'flex',flexDirection:'column',overflow:'hidden'}}>
      {/* Topbar */}
      <div className="topbar">
        <div style={{display:'flex',alignItems:'center',gap:10}}>
          <div style={{fontSize:28}}>🐥</div>
          <div>
            <div className="topbar-title">Improve Your English with Toki</div>
            <div style={{fontSize:11,opacity:.7}}>Admin Dashboard</div>
          </div>
        </div>
        <div style={{display:'flex',alignItems:'center',gap:8}}>
          <div className="pts-chip">Admin</div>
          <button className="btn btn-ghost btn-xs" onClick={onLogout}>Logout</button>
        </div>
      </div>

      {/* Tab bar */}
      <div style={{background:'#fff',borderBottom:'1.5px solid #e2e8f0',padding:'8px 16px 0',flexShrink:0,overflowX:'auto'}}>
        <div style={{display:'flex',gap:4,minWidth:'max-content'}}>
          {tabs.map(([key,icon,label])=>(
            <button key={key} className={`tab-item${tab===key?' active':''}`} onClick={()=>setTab(key)}>
              {icon} {label}
            </button>
          ))}
        </div>
      </div>

      {/* Content */}
      <div className="scroll-area" style={{paddingBottom:20}}>
        {tab==='dashboard'&&<AdminDashboard db={db} update={update} showToast={showToast} uniqueToday={uniqueToday} todaySubs={todaySubs} missing={missing} participation={participation}/>}
        {tab==='activities'&&<AdminActivities db={db} update={update} showToast={showToast}/>}
        {tab==='challenges'&&<AdminChallenges db={db} update={update} showToast={showToast}/>}
        {tab==='students'&&<AdminStudents db={db} update={update} showToast={showToast}/>}
        {tab==='leaderboard'&&<Leaderboard db={db}/>}
      </div>

      {toast&&<Toast message={toast} onDone={()=>setToast('')}/>}
    </div>
  );
}

/* ═══════════════════ ADMIN DASHBOARD ═══════════════════ */
function AdminDashboard({db,update,showToast,uniqueToday,todaySubs,missing,participation}){
  const chartRef=useRef(null);
  const chartInst=useRef(null);

  useEffect(()=>{
    if(!chartRef.current)return;
    if(chartInst.current)chartInst.current.destroy();
    const map={};
    db.submissions.forEach(s=>{
      const d=new Date(s.submittedAt).toLocaleDateString('en',{month:'short',day:'numeric'});
      map[d]=(map[d]||0)+1;
    });
    const keys=Object.keys(map).slice(-7);
    chartInst.current=new Chart(chartRef.current,{
      type:'bar',
      data:{labels:keys.length?keys:['No data'],datasets:[{label:'Submissions',data:keys.length?keys.map(k=>map[k]):[0],backgroundColor:'#FFD400',borderRadius:8,borderSkipped:false}]},
      options:{responsive:true,maintainAspectRatio:false,plugins:{legend:{display:false}},scales:{y:{beginAtZero:true,ticks:{stepSize:1},grid:{color:'#f1f5f9'}},x:{grid:{display:false}}}}
    });
    return()=>{if(chartInst.current)chartInst.current.destroy()};
  },[db.submissions]);

  const pending=db.submissions.filter(s=>s.status==='pending').length;
  const voiceCount=todaySubs.filter(s=>s.type==='voice').length;
  const videoCount=todaySubs.filter(s=>s.type==='video').length;
  const totalActivities=db.activities.length;
  const activityResponses=db.activityResponses.length;

  return(
    <div>
      <Toki msg={`Today: ${uniqueToday} students submitted! ${missing.length} still missing 👀`}/>

      {/* Stats */}
      <div className="stats-grid" style={{gridTemplateColumns:'repeat(3,1fr)'}}>
        {[['👥',db.students.length,'Students','#003B8E'],['✅',uniqueToday,'Active Today','#16a34a'],['❌',missing.length,'Missing','#dc2626'],['🎤',voiceCount,'Voice','#7c3aed'],['🎥',videoCount,'Videos','#ea580c'],['⏳',pending,'Pending','#d97706'],['📱',totalActivities,'Activities','#0ea5e9'],['💬',activityResponses,'Responses','#0891b2']].map(([icon,val,lbl,color])=>(
          <div key={lbl} className="stat-box">
            <div style={{fontSize:20,marginBottom:2}}>{icon}</div>
            <div className="stat-val" style={{color}}>{val}</div>
            <div className="stat-lbl">{lbl}</div>
          </div>
        ))}
      </div>

      {/* Participation */}
      <div className="card" style={{marginBottom:14}}>
        <div style={{display:'flex',justifyContent:'space-between',marginBottom:8}}>
          <span style={{fontWeight:800,fontSize:15}}>Today's Participation</span>
          <span style={{fontFamily:"'Baloo 2',sans-serif",fontSize:20,fontWeight:800,color:'#003B8E'}}>{participation}%</span>
        </div>
        <div className="pbar"><div className="pbar-fill" style={{width:participation+'%'}}/></div>
        <div style={{fontSize:12,color:'#64748b',marginTop:6}}>{uniqueToday} of {db.students.length} students submitted today</div>
      </div>

      {/* Chart */}
      <div className="card" style={{marginBottom:14}}>
        <div className="sec-hd"><div className="sec-title">📈 Submissions (Last 7 Days)</div></div>
        <div style={{height:160}}><canvas ref={chartRef}/></div>
      </div>

      {/* Missing students */}
      {missing.length>0&&(
        <div className="card">
          <div className="sec-hd">
            <div className="sec-title" style={{color:'#dc2626'}}>❌ Missing Students ({missing.length})</div>
          </div>
          <div style={{display:'grid',gridTemplateColumns:'repeat(auto-fill,minmax(160px,1fr))',gap:8}}>
            {missing.map(s=>(
              <div key={s.id} style={{background:'#fef2f2',borderRadius:12,padding:'10px 12px',display:'flex',alignItems:'center',gap:8}}>
                <div className="avatar" style={{background:'#dc2626',width:34,height:34,fontSize:12}}>{initials(s.name)}</div>
                <div>
                  <div style={{fontSize:13,fontWeight:800}}>{s.name}</div>
                  <div style={{fontSize:11,color:'#64748b'}}>{s.phone}</div>
                </div>
              </div>
            ))}
          </div>
        </div>
      )}
    </div>
  );
}

/* ═══════════════════ ADMIN ACTIVITIES ═══════════════════ */
function AdminActivities({db,update,showToast}){
  const [showForm,setShowForm]=useState(false);
  const [form,setForm]=useState({type:'text',title:'',content:'',pollOptions:[]});
  const [err,setErr]=useState('');
  const [selectedFile,setSelectedFile]=useState(null);

  function addActivity(){
    if(!form.title.trim()){setErr('Title is required');return}
    const newDb={...db};
    const activity={
      id:uid(),
      type:form.type,
      title:form.title,
      content:form.content,
      pollOptions:form.type==='poll'?form.pollOptions:[],
      fileName:selectedFile?selectedFile.name:null,
      createdAt:new Date().toISOString()
    };
    newDb.activities=[...db.activities,activity];
    update(newDb);
    setShowForm(false);
    setForm({type:'text',title:'',content:'',pollOptions:[]});
    setSelectedFile(null);
    setErr('');
    showToast('✅ Activity posted! Students will see it now.');
  }

  function del(id){
    if(!confirm('Delete this activity?'))return;
    update({...db,activities:db.activities.filter(a=>a.id!==id),activityResponses:db.activityResponses.filter(r=>r.activityId!==id)});
    showToast('Activity deleted');
  }

  const types=[['text','💬','Text Post'],['image','📷','Image'],['video','🎥','Video with Caption'],['poll','📊','Poll']];

  return(
    <div>
      <div className="sec-hd">
        <div className="sec-title">📱 Activities ({db.activities.length})</div>
        <button className="btn btn-primary btn-sm" onClick={()=>setShowForm(true)}>+ New Activity</button>
      </div>

      {db.activities.length===0&&<div className="empty"><div className="empty-icon">📱</div><div className="empty-title">No activities yet</div><div className="empty-sub">Create your first activity to engage students!</div></div>}

      {[...db.activities].reverse().map(activity=>{
        const responses=db.activityResponses.filter(r=>r.activityId===activity.id);
        const typeIcons={text:'💬',image:'📷',video:'🎥',poll:'📊'};
        return(
          <div key={activity.id} className="activity-card">
            <div style={{display:'flex',justifyContent:'space-between',alignItems:'flex-start',gap:8,marginBottom:12}}>
              <div style={{display:'flex',gap:6,flexWrap:'wrap',alignItems:'center'}}>
                <span className="pill pill-blue">{typeIcons[activity.type]} {activity.type}</span>
                <span style={{fontWeight:800,fontSize:15}}>{activity.title}</span>
              </div>
              <button className="btn btn-danger btn-xs" onClick={()=>del(activity.id)}>🗑</button>
            </div>
            
            {activity.fileName&&(
              <div style={{background:'#f8fafc',borderRadius:8,padding:'8px 12px',marginBottom:8,fontSize:12,color:'#64748b'}}>
                📎 File: {activity.fileName}
              </div>
            )}
            
            {activity.content&&(
              <div style={{fontSize:14,lineHeight:1.6,color:'#475569',marginBottom:12}}>
                {activity.content}
              </div>
            )}
            
            {activity.type==='poll'&&activity.pollOptions.length>0&&(
              <div style={{marginBottom:12}}>
                {activity.pollOptions.map((opt,i)=>(
                  <div key={i} style={{background:'#f8fafc',borderRadius:8,padding:'8px 12px',marginBottom:4,fontSize:13}}>
                    {opt} ({responses.filter(r=>r.pollOption===opt).length} votes)
                  </div>
                ))}
              </div>
            )}
            
            <div style={{fontSize:12,color:'#94a3b8',display:'flex',justifyContent:'space-between'}}>
              <span>📊 {responses.length} responses</span>
              <span>{fmtDate(activity.createdAt)}</span>
            </div>
          </div>
        );
      })}

      {showForm&&(
        <div className="modal-backdrop" onClick={e=>e.target.classList.contains('modal-backdrop')&&setShowForm(false)}>
          <div className="modal-box">
            <h3 style={{fontFamily:"'Baloo 2',sans-serif",fontSize:20,color:'#003B8E',marginBottom:16}}>New Activity</h3>
            {err&&<div style={{background:'#fee2e2',color:'#b91c1c',borderRadius:8,padding:'8px 12px',fontSize:13,fontWeight:700,marginBottom:10}}>⚠️ {err}</div>}
            
            <div style={{marginBottom:12}}>
              <label className="flabel">Activity Type</label>
              <div className="type-grid">
                {types.map(([key,icon,label])=>(
                  <div key={key} className={`type-btn${form.type===key?' selected':''}`} onClick={()=>setForm({...form,type:key})}>
                    <span className="type-icon">{icon}</span>{label}
                  </div>
                ))}
              </div>
            </div>

            <div style={{marginBottom:12}}>
              <label className="flabel">Title</label>
              <input value={form.title} onChange={e=>setForm({...form,title:e.target.value})} placeholder="Activity title"/>
            </div>

            {form.type!=='poll'&&(
              <div style={{marginBottom:12}}>
                <label className="flabel">{form.type==='text'?'Content':'Caption'}</label>
                <textarea value={form.content} onChange={e=>setForm({...form,content:e.target.value})} placeholder="Write your content here..."/>
              </div>
            )}

            {(form.type==='image'||form.type==='video')&&(
              <div style={{marginBottom:12}}>
                <label className="flabel">Upload File</label>
                <div className="file-upload" onClick={()=>document.getElementById('fileInput').click()}>
                  <div style={{fontSize:24,marginBottom:4}}>📁</div>
                  <div>{selectedFile?selectedFile.name:'Click to upload file'}</div>
                </div>
                <input id="fileInput" type="file" style={{display:'none'}} onChange={e=>setSelectedFile(e.target.files[0])} accept={form.type==='image'?'image/*':'video/*'}/>
                {selectedFile && (
                  <div style={{fontSize:12,color:'#16a34a',marginTop:4}}>
                    ✓ File selected: {selectedFile.name}
                  </div>
                )}
              </div>
            )}

            {form.type==='poll'&&(
              <div style={{marginBottom:12}}>
                <label className="flabel">Poll Options (one per line)</label>
                <textarea value={form.pollOptions.join('\n')} onChange={e=>setForm({...form,pollOptions:e.target.value.split('\n').filter(o=>o.trim())})} placeholder="Option 1&#10;Option 2&#10;Option 3"/>
              </div>
            )}

            <div style={{display:'flex',gap:8}}>
              <button className="btn btn-primary" style={{flex:1}} onClick={addActivity}>✓ Post Activity</button>
              <button className="btn btn-outline" onClick={()=>setShowForm(false)}>Cancel</button>
            </div>
          </div>
        </div>
      )}
    </div>
  );
}

/* ═══════════════════ ADMIN CHALLENGES ═══════════════════ */
function AdminChallenges({db,update,showToast}){
  const [showForm,setShowForm]=useState(false);
  const [form,setForm]=useState({day:'',title:'',description:'',instructions:'',deadline:'Today 8 PM',group:'All',type:'voice'});
  const [err,setErr]=useState('');

  function addChallenge(){
    if(!form.title.trim()||!form.day){setErr('Title and Day are required');return}
    const newDb={...db,challenges:[...db.challenges,{...form,id:uid(),createdAt:new Date().toISOString()}]};
    update(newDb);setShowForm(false);
    setForm({day:'',title:'',description:'',instructions:'',deadline:'Today 8 PM',group:'All',type:'voice'});
    setErr('');showToast('✅ Challenge added!');
  }
  function del(id){
    if(!confirm('Delete this challenge?'))return;
    update({...db,challenges:db.challenges.filter(c=>c.id!==id)});
    showToast('Deleted');
  }

  return(
    <div>
      <div className="sec-hd">
        <div className="sec-title">🎯 Daily Challenges ({db.challenges.length})</div>
        <button className="btn btn-primary btn-sm" onClick={()=>setShowForm(true)}>+ New</button>
      </div>

      {db.challenges.length===0&&<div className="empty"><div className="empty-icon">🎯</div><div className="empty-title">No challenges yet</div><div className="empty-sub">Add your first challenge!</div></div>}

      {[...db.challenges].sort((a,b)=>a.day-b.day).map(c=>{
        const subs=db.submissions.filter(s=>s.challengeId===c.id);
        const typeIcons={voice:'🎤',video:'🎥',text:'💬',image:'📷',any:'📎'};
        return(
          <div key={c.id} className="card" style={{marginBottom:10}}>
            <div style={{display:'flex',justifyContent:'space-between',alignItems:'flex-start',gap:8}}>
              <div style={{flex:1}}>
                <div style={{display:'flex',gap:6,flexWrap:'wrap',alignItems:'center',marginBottom:6}}>
                  <span className="pill pill-blue">Day {c.day}</span>
                  <span style={{fontWeight:800,fontSize:15}}>{c.title}</span>
                  <span className="pill pill-gray">{typeIcons[c.type]||'📎'} {c.type}</span>
                  <span className="pill pill-green">{c.group}</span>
                </div>
                {c.description&&<p style={{fontSize:13,color:'#475569',marginBottom:4}}>{c.description}</p>}
                {c.instructions&&<p style={{fontSize:13,background:'#f0f4ff',borderRadius:8,padding:'8px 10px',marginBottom:6,lineHeight:1.5}}>{c.instructions}</p>}
                <div style={{fontSize:12,color:'#94a3b8'}}>⏰ {c.deadline} · 📊 {subs.length} submissions</div>
              </div>
              <button className="btn btn-danger btn-xs" onClick={()=>del(c.id)}>🗑</button>
            </div>
          </div>
        );
      })}

      {showForm&&(
        <div className="modal-backdrop" onClick={e=>e.target.classList.contains('modal-backdrop')&&setShowForm(false)}>
          <div className="modal-box">
            <h3 style={{fontFamily:"'Baloo 2',sans-serif",fontSize:20,color:'#003B8E',marginBottom:16}}>New Challenge</h3>
            {err&&<div style={{background:'#fee2e2',color:'#b91c1c',borderRadius:8,padding:'8px 12px',fontSize:13,fontWeight:700,marginBottom:10}}>⚠️ {err}</div>}
            <div style={{display:'grid',gridTemplateColumns:'1fr 2fr',gap:10,marginBottom:10}}>
              <div><label className="flabel">Day #</label><input type="number" value={form.day} onChange={e=>setForm({...form,day:e.target.value})} placeholder="1"/></div>
              <div><label className="flabel">Title</label><input value={form.title} onChange={e=>setForm({...form,title:e.target.value})} placeholder="Challenge title"/></div>
            </div>
            {['Description','description','Brief description','Instructions','instructions','Full instructions for students','Deadline','deadline','e.g. Today 8 PM'].map(([lbl,key,ph])=>(
              <div key={key} style={{marginBottom:10}}>
                <label className="flabel">{lbl}</label>
                {key==='instructions'?<textarea value={form[key]} onChange={e=>setForm({...form,[key]:e.target.value})} placeholder={ph}/>:<input value={form[key]} onChange={e=>setForm({...form,[key]:e.target.value})} placeholder={ph}/>}
              </div>
            ))}
            <div style={{display:'grid',gridTemplateColumns:'1fr 1fr',gap:10,marginBottom:16}}>
              <div>
                <label className="flabel">Type</label>
                <select value={form.type} onChange={e=>setForm({...form,type:e.target.value})}>
                  {['voice','video','text','image','any'].map(t=><option key={t}>{t}</option>)}
                </select>
              </div>
              <div>
                <label className="flabel">Group</label>
                <select value={form.group} onChange={e=>setForm({...form,group:e.target.value})}>
                  <option value="All">All Groups</option>
                  {db.groups.map(g=><option key={g}>{g}</option>)}
                </select>
              </div>
            </div>
            <div style={{display:'flex',gap:8}}>
              <button className="btn btn-primary" style={{flex:1}} onClick={addChallenge}>✓ Add Challenge</button>
              <button className="btn btn-outline" onClick={()=>setShowForm(false)}>Cancel</button>
            </div>
          </div>
        </div>
      )}
    </div>
  );
}

/* ═══════════════════ ADMIN STUDENTS ═══════════════════ */
function AdminStudents({db,update,showToast}){
  const [showForm,setShowForm]=useState(false);
  const [form,setForm]=useState({name:'',phone:'',password:'123456',group:''});
  const [err,setErr]=useState('');
  const [search,setSearch]=useState('');

  useEffect(()=>{if(db.groups.length)setForm(f=>({...f,group:f.group||db.groups[0]}));},[db.groups]);

  function add(){
    if(!form.name.trim()||!form.phone.trim()){setErr('Name and phone are required');return}
    if(db.students.find(s=>s.phone===form.phone)){setErr('Phone already registered');return}
    update({...db,students:[...db.students,{...form,id:uid(),points:0,createdAt:new Date().toISOString()}]});
    setShowForm(false);setErr('');showToast('✅ Student added!');
    setForm({name:'',phone:'',password:'123456',group:db.groups[0]||''});
  }
  function del(id){
    if(!confirm('Remove this student?'))return;
    update({...db,students:db.students.filter(s=>s.id!==id)});
    showToast('Student removed');
  }

  const filtered=db.students.filter(s=>!search||s.name.toLowerCase().includes(search.toLowerCase())||s.phone.includes(search));

  return(
    <div>
      <div className="sec-hd">
        <div className="sec-title">👥 Students ({db.students.length})</div>
        <button className="btn btn-primary btn-sm" onClick={()=>setShowForm(true)}>+ Add</button>
      </div>
      <input value={search} onChange={e=>setSearch(e.target.value)} placeholder="🔍 Search..." style={{marginBottom:12}}/>
      {db.groups.map(group=>{
        const list=filtered.filter(s=>s.group===group);
        if(!list.length&&search)return null;
        return(
          <div key={group} style={{marginBottom:14}}>
            <div style={{display:'flex',alignItems:'center',gap:8,marginBottom:8}}>
              <span className="sec-title" style={{fontSize:15}}>{group}</span>
              <span className="pill pill-blue">{db.students.filter(s=>s.group===group).length}</span>
            </div>
            {list.map(s=>{
              const subs=db.submissions.filter(sub=>sub.studentId===s.id);
              return(
                <div key={s.id} className="card-sm" style={{marginBottom:8}}>
                  <div style={{display:'flex',alignItems:'center',gap:10,justifyContent:'space-between',flexWrap:'wrap',gap:8}}>
                    <div style={{display:'flex',alignItems:'center',gap:10}}>
                      <div className="avatar" style={{width:36,height:36,fontSize:12}}>{initials(s.name)}</div>
                      <div>
                        <div style={{fontWeight:800,fontSize:14}}>{s.name}</div>
                        <div style={{fontSize:12,color:'#64748b'}}>{s.phone} · ⭐ {s.points} pts · 📝 {subs.length}</div>
                      </div>
                    </div>
                    <button className="btn btn-danger btn-xs" onClick={()=>del(s.id)}>Remove</button>
                  </div>
                </div>
              );
            })}
            {!list.length&&<div style={{fontSize:13,color:'#94a3b8',padding:'8px 0'}}>No students in this group</div>}
          </div>
        );
      })}

      {showForm&&(
        <div className="modal-backdrop" onClick={e=>e.target.classList.contains('modal-backdrop')&&setShowForm(false)}>
          <div className="modal-box">
            <h3 style={{fontFamily:"'Baloo 2',sans-serif",fontSize:20,color:'#003B8E',marginBottom:16}}>Add Student</h3>
            {err&&<div style={{background:'#fee2e2',color:'#b91c1c',borderRadius:8,padding:'8px 12px',fontSize:13,fontWeight:700,marginBottom:10}}>⚠️ {err}</div>}
            {['Name','name','text','Full name','Phone','phone','tel','01XXXXXXXXX','Password','password','text','Default: 123456'].map(([lbl,key,type,ph])=>(
              <div key={key} style={{marginBottom:10}}>
                <label className="flabel">{lbl}</label>
                <input type={type} value={form[key]} onChange={e=>setForm({...form,[key]:e.target.value})} placeholder={ph}/>
              </div>
            ))}
            <div style={{marginBottom:16}}>
              <label className="flabel">Group</label>
              <select value={form.group} onChange={e=>setForm({...form,group:e.target.value})}>
                {db.groups.map(g=><option key={g}>{g}</option>)}
              </select>
            </div>
            <div style={{display:'flex',gap:8}}>
              <button className="btn btn-primary" style={{flex:1}} onClick={add}>✓ Add Student</button>
              <button className="btn btn-outline" onClick={()=>setShowForm(false)}>Cancel</button>
            </div>
          </div>
        </div>
      )}
    </div>
  );
}

/* ═══════════════════ LEADERBOARD ═══════════════════ */
function Leaderboard({db}){
  const sorted=[...db.students].sort((a,b)=>b.points-a.points);
  const medals=['🥇','🥈','🥉'];
  const rowStyles=['gold','silver','bronze'];
  return(
    <div>
      <Toki msg="Our top English Heroes! Keep up the great work! 🏆"/>
      <div className="card" style={{marginBottom:14,background:'linear-gradient(135deg,#003B8E,#1a56c4)',color:'#fff'}}>
        <div style={{textAlign:'center',padding:'8px 0'}}>
          <div style={{fontFamily:"'Baloo 2',sans-serif",fontSize:22,fontWeight:800}}>🏆 Hall of Fame</div>
          <div style={{fontSize:13,opacity:.8,marginTop:2}}>{db.students.length} students competing</div>
        </div>
      </div>
      {sorted.map((s,i)=>{
        const subs=db.submissions.filter(sub=>sub.studentId===s.id).length;
        return(
          <div key={s.id} className={`lb-row ${rowStyles[i]||'normal'}`}>
            <div style={{fontSize:i<3?26:16,width:36,textAlign:'center'}}>{medals[i]||`#${i+1}`}</div>
            <div className="avatar" style={{width:38,height:38,fontSize:13}}>{initials(s.name)}</div>
            <div style={{flex:1}}>
              <div style={{fontWeight:800,fontSize:14}}>{s.name}</div>
              <div style={{fontSize:12,color:'#64748b'}}>{s.group} · {subs} submissions</div>
            </div>
            <div style={{textAlign:'right'}}>
              <div style={{fontFamily:"'Baloo 2',sans-serif",fontWeight:800,fontSize:18,color:'#003B8E'}}>{s.points}</div>
              <div style={{fontSize:11,color:'#94a3b8'}}>pts</div>
            </div>
          </div>
        );
      })}
      {sorted.length===0&&<div className="empty"><div className="empty-icon">🏆</div><div className="empty-title">No students yet</div></div>}
    </div>
  );
}

/* ═══════════════════ STUDENT APP ═══════════════════ */
function StudentApp({session,onLogout}){
  const [tab,setTab]=useState('home');
  const [db,setDb]=useState(loadDB);
  const [toast,setToast]=useState('');
  const [celebrate,setCelebrate]=useState(false);

  function update(newDb){
  saveDB(newDb);
  setDb({...newDb});
}
  function showToast(msg){setToast(msg);setTimeout(()=>setToast(''),2500)}

  const student=useMemo(()=>db.students.find(s=>s.id===session.user.id),[db,session]);
  if(!student)return<div style={{padding:20,textAlign:'center'}}><p>Session expired.</p><button className="btn btn-primary" onClick={onLogout} style={{marginTop:12}}>Logout</button></div>;

  const mySubs=db.submissions.filter(s=>s.studentId===student.id);
  const todaySubs=mySubs.filter(s=>new Date(s.submittedAt).toDateString()===today());

  const navTabs=[['home','🏠','Home'],['activities','📱','Activities'],['history','📋','History'],['rewards','🏅','Rewards']];

  return(
    <div style={{height:'100vh',display:'flex',flexDirection:'column',overflow:'hidden'}}>
      {/* Topbar */}
      <div className="topbar">
        <div style={{display:'flex',alignItems:'center',gap:10}}>
          <div style={{fontSize:28}}>🐥</div>
          <div>
            <div className="topbar-title">Improve Your English with Toki</div>
            <div style={{fontSize:11,opacity:.7}}>Hi, {student.name.split(' ')[0]}! 👋</div>
          </div>
        </div>
        <div style={{display:'flex',alignItems:'center',gap:8}}>
          <div className={`pts-chip${celebrate?' celebrate':''}`}>⭐ {student.points}</div>
          <button className="btn btn-ghost btn-xs" onClick={onLogout}>Out</button>
        </div>
      </div>

      {/* Content */}
      <div className="scroll-area">
        {tab==='home'&&<StudentHome db={db} student={student} update={update} showToast={showToast} setCelebrate={setCelebrate} todaySubs={todaySubs}/>}
        {tab==='activities'&&<StudentActivities db={db} student={student} update={update} showToast={showToast}/>}
        {tab==='history'&&<StudentHistory db={db} student={student} mySubs={mySubs}/>}
        {tab==='rewards'&&<StudentRewards db={db} student={student} mySubs={mySubs}/>}
      </div>

      {/* Bottom Nav */}
      <div className="bottom-nav">
        {navTabs.map(([key,icon,label])=>(
          <button key={key} className={`nav-btn${tab===key?' active':''}`} onClick={()=>setTab(key)}>
            <span className="nav-icon">{icon}</span>
            {label}
          </button>
        ))}
      </div>

      {toast&&<Toast message={toast} onDone={()=>setToast('')}/>}
    </div>
  );
}

/* ═══════════════════ STUDENT HOME ═══════════════════ */
function StudentHome({db,student,update,showToast,setCelebrate,todaySubs}){
  const [showSubmit,setShowSubmit]=useState(null);
  const [submitType,setSubmitType]=useState('text');
  const [text,setText]=useState('');
  const [submitted,setSubmitted]=useState(false);

  const challenges=useMemo(()=>db.challenges.filter(c=>c.group==='All'||c.group===student.group).sort((a,b)=>b.day-a.day),[db.challenges,student.group]);
  const latestC=challenges[0];
  const newActivities=db.activities.filter(a=>{
    const lastView=localStorage.getItem(`viewed_${a.id}`);
    return !lastView || new Date(a.createdAt) > new Date(lastView);
  });

  function submit(){
    if(!showSubmit)return;
    const newSub={id:uid(),studentId:student.id,challengeId:showSubmit.id,type:submitType,text,status:'pending',submittedAt:new Date().toISOString()};
    const newDb={...db,submissions:[...db.submissions,newSub]};
    update(newDb);
    setText('');setShowSubmit(null);
    setSubmitted(true);setCelebrate(true);
    setTimeout(()=>{setSubmitted(false);setCelebrate(false)},3000);
    showToast('🎉 Submitted! Great job!');
  }

  const types=[['text','💬','Text'],['voice','🎤','Voice'],['video','🎥','Video']];

  return(
    <div>
      {/* Celebration */}
      {submitted&&(
        <div style={{background:'linear-gradient(135deg,#FFD400,#ffe566)',borderRadius:20,padding:20,marginBottom:16,textAlign:'center',boxShadow:'0 8px 28px rgba(255,212,0,.4)'}}>
          <div style={{fontSize:44,marginBottom:6}}>🎉</div>
          <div style={{fontFamily:"'Baloo 2',sans-serif",fontWeight:800,color:'#003B8E',fontSize:18}}>Amazing job!</div>
          <div style={{fontSize:14,color:'#003B8E',opacity:.8,marginTop:2}}>Your submission is received! Keep going! ⭐</div>
        </div>
      )}

      {/* New activities notification */}
      {newActivities.length>0&&(
        <div className="announce" style={{background:'linear-gradient(135deg,#dcfce7,#f0fdf4)',borderColor:'#16a34a',color:#15803d}}>
          🎉 {newActivities.length} new activit{newActivities.length===1?'y':'ies'} posted! Check Activities tab 👆
        </div>
      )}

      {/* Announcement */}
      {db.announcements?.length>0&&(
        <div className="announce">📢 {db.announcements[db.announcements.length-1].text}</div>
      )}

      {/* Toki message */}
      {todaySubs.length===0&&latestC&&<Toki msg={`Ready for Day ${latestC.day}? Submit your challenge! 🎤`}/>}
      {todaySubs.length>0&&<Toki msg={`You submitted ${todaySubs.length} time${todaySubs.length>1?'s':''} today! Amazing! ⭐`}/>}
      {challenges.length===0&&<Toki msg="No challenges yet. Your teacher will post one soon! 🕐"/>}

      {/* Challenge cards */}
      {challenges.map(ch=>{
        const mySub=db.submissions.find(s=>s.studentId===student.id&&s.challengeId===ch.id);
        const typeIcons={voice:'🎤',video:'🎥',text:'💬',image:'📷',any:'📎'};
        return(
          <div key={ch.id} className="challenge-hero" style={{opacity:mySub?.status==='approved'?0.9:1}}>
            <div style={{display:'flex',justifyContent:'space-between',alignItems:'flex-start',marginBottom:10,flexWrap:'wrap',gap:6}}>
              <div style={{display:'flex',gap:6,flexWrap:'wrap'}}>
                <span style={{background:'rgba(255,255,255,.2)',borderRadius:20,padding:'3px 12px',fontSize:12,fontWeight:800}}>Day {ch.day}</span>
                <span style={{background:'rgba(255,212,0,.25)',borderRadius:20,padding:'3px 12px',fontSize:12,fontWeight:800}}>{typeIcons[ch.type]||'📎'} {ch.type}</span>
              </div>
              {mySub&&<span style={{background:'#FFD400',color:'#003B8E',borderRadius:20,padding:'3px 12px',fontSize:12,fontWeight:800}}>✓ {mySub.status}</span>}
            </div>
            <h2 style={{fontFamily:"'Baloo 2',sans-serif",fontSize:20,fontWeight:800,marginBottom:6}}>{ch.title}</h2>
            <p style={{fontSize:14,opacity:.85,marginBottom:8}}>{ch.description}</p>
            <div style={{background:'rgba(255,255,255,.15)',borderRadius:10,padding:'10px 14px',marginBottom:14,fontSize:14,lineHeight:1.6}}>
              📌 {ch.instructions}
            </div>
            <div style={{display:'flex',justifyContent:'space-between',alignItems:'center',flexWrap:'wrap',gap:8}}>
              <span style={{fontSize:13,opacity:.75}}>⏰ {ch.deadline}</span>
              {!mySub?(
                <button className="btn btn-yellow" onClick={()=>{setShowSubmit(ch);setSubmitType('text')}}>Submit Now →</button>
              ):(
                <span style={{fontSize:13,opacity:.75}}>✓ Already submitted</span>
              )}
            </div>
          </div>
        );
      })}

      {/* Submit modal */}
      {showSubmit&&(
        <div className="modal-backdrop" onClick={e=>e.target.classList.contains('modal-backdrop')&&setShowSubmit(null)}>
          <div className="modal-box">
            <div style={{textAlign:'center',marginBottom:16}}>
              <div style={{fontSize:32,marginBottom:4}}>🐥</div>
              <h3 style={{fontFamily:"'Baloo 2',sans-serif",fontSize:18,color:'#003B8E'}}>{showSubmit.title}</h3>
              <p style={{fontSize:13,color:'#64748b',marginTop:2}}>Day {showSubmit.day}</p>
            </div>
            <div style={{background:'#f0f4ff',borderRadius:12,padding:'10px 14px',marginBottom:14,fontSize:13,lineHeight:1.6}}>
              📌 {showSubmit.instructions}
            </div>
            <label className="flabel" style={{marginBottom:8}}>Choose submission type:</label>
            <div className="type-grid">
              {types.map(([key,icon,label])=>(
                <div key={key} className={`type-btn${submitType===key?' selected':''}`} onClick={()=>setSubmitType(key)}>
                  <span className="type-icon">{icon}</span>{label}
                </div>
              ))}
            </div>
            <div style={{marginBottom:14}}>
              <label className="flabel">{submitType==='text'?'Your Answer':'Notes (optional)'}</label>
              <textarea value={text} onChange={e=>setText(e.target.value)} placeholder={submitType==='text'?'Write your answer here...':'Add a note or description...'}/>
            </div>
            {submitType==='voice'&&(
              <div style={{background:'#f0f4ff',borderRadius:10,padding:12,marginBottom:14,fontSize:13,color:'#64748b',textAlign:'center'}}>
                🎤 Voice recording will be available soon! For now, use text submission.
              </div>
            )}
            {submitType==='video'&&(
              <div style={{background:'#f0f4ff',borderRadius:10,padding:12,marginBottom:14,fontSize:13,color:'#64748b',textAlign:'center'}}>
                🎥 Video recording will be available soon! For now, use text submission.
              </div>
            )}
            <div style={{display:'flex',gap:8}}>
              <button className="btn btn-primary" style={{flex:1}} onClick={submit}>🚀 Submit!</button>
              <button className="btn btn-outline" onClick={()=>setShowSubmit(null)}>Cancel</button>
            </div>
          </div>
        </div>
      )}
    </div>
  );
}

/* ═══════════════════ STUDENT ACTIVITIES ═══════════════════ */
function StudentActivities({db,student,update,showToast}){
  const [showResponse,setShowResponse]=useState(null);
  const [responseText,setResponseText]=useState('');
  const [selectedPollOption,setSelectedPollOption]=useState('');

  useEffect(()=>{
    // Mark activities as viewed
    db.activities.forEach(activity=>{
      localStorage.setItem(`viewed_${activity.id}`,new Date().toISOString());
    });
  },[db.activities]);

  function submitResponse(){
    if(!showResponse)return;
    const newResponse={
      id:uid(),
      activityId:showResponse.id,
      studentId:student.id,
      text:responseText,
      pollOption:selectedPollOption,
      createdAt:new Date().toISOString()
    };
    const newDb={...db,activityResponses:[...db.activityResponses,newResponse]};
    update(newDb);
    setResponseText('');setSelectedPollOption('');setShowResponse(null);
    showToast('✅ Response submitted!');
  }

  const activities=[...db.activities].reverse();

  return(
    <div>
      <Toki msg="Check out the latest activities from your teacher! 📱"/>
      
      {activities.length===0&&<div className="empty"><div className="empty-icon">📱</div><div className="empty-title">No activities yet</div><div className="empty-sub">Your teacher will post activities soon!</div></div>}

      {activities.map(activity=>{
        const myResponse=db.activityResponses.find(r=>r.activityId===activity.id&&r.studentId===student.id);
        const typeIcons={text:'💬',image:'📷',video:'🎥',poll:'📊'};
        const allResponses=db.activityResponses.filter(r=>r.activityId===activity.id);
        
        return(
          <div key={activity.id} className="activity-card">
            <div style={{display:'flex',gap:6,flexWrap:'wrap',alignItems:'center',marginBottom:12}}>
              <span className="pill pill-blue">{typeIcons[activity.type]} {activity.type}</span>
              <span style={{fontWeight:800,fontSize:15}}>{activity.title}</span>
              {myResponse&&<span className="pill pill-green">✓ Responded</span>}
            </div>
            
            {activity.fileName&&(
              <div style={{background:'#f8fafc',borderRadius:8,padding:'8px 12px',marginBottom:8,fontSize:12,color:'#64748b'}}>
                📎 {activity.fileName}
              </div>
            )}
            
            {activity.content&&(
              <div style={{fontSize:14,lineHeight:1.6,color:'#475569',marginBottom:12}}>
                {activity.content}
              </div>
            )}
            
            {activity.type==='poll'&&activity.pollOptions.length>0&&(
              <div style={{marginBottom:12}}>
                <div style={{fontSize:12,color:'#64748b',marginBottom:6}}>
                  {allResponses.length} responses
                </div>
                {activity.pollOptions.map((opt,i)=>(
                  <div key={i} className={`activity-poll-option${myResponse?.pollOption===opt?' selected':''}`} style={{position:'relative'}}>
                    <div style={{display:'flex',justifyContent:'space-between',alignItems:'center'}}>
                      <span>{opt}</span>
                      <span style={{fontSize:12,color:'#64748b'}}>
                        {allResponses.filter(r=>r.pollOption===opt).length} votes
                      </span>
                    </div>
                    {allResponses.length>0&&(
                      <div style={{position:'absolute',top:0,left:0,height:'100%',background:'rgba(0,59,142,0.1)',borderRadius:8,width:Math.round(allResponses.filter(r=>r.pollOption===opt).length/allResponses.length*100)+'%'}}/>
                    )}
                  </div>
                ))}
              </div>
            )}
            
            <div style={{fontSize:12,color:'#94a3b8',marginBottom:12}}>
              {fmtDate(activity.createdAt)} · {allResponses.length} responses
            </div>
            
            {!myResponse&&(
              <button className="btn btn-primary btn-sm" onClick={()=>setShowResponse(activity)}>
                {activity.type==='poll'?'Vote':'Respond'}
              </button>
            )}
            
            {myResponse&&(
              <div style={{background:'#f8fafc',borderRadius:8,padding:'8px 12px',fontSize:12,color:'#64748b'}}>
                ✓ Your response: {myResponse.pollOption||myResponse.text}
              </div>
            )}
          </div>
        );
      })}

      {/* Response modal */}
      {showResponse&&(
        <div className="modal-backdrop" onClick={e=>e.target.classList.contains('modal-backdrop')&&setShowResponse(null)}>
          <div className="modal-box">
            <h3 style={{fontFamily:"'Baloo 2',sans-serif",fontSize:18,color:'#003B8E',marginBottom:16}}>{showResponse.title}</h3>
            
            {showResponse.content&&(
              <div style={{background:'#f8fafc',borderRadius:8,padding:'10px 14px',marginBottom:16,fontSize:13,lineHeight:1.6}}>
                {showResponse.content}
              </div>
            )}
            
            {showResponse.type==='poll'?(
              <div style={{marginBottom:16}}>
                <label className="flabel">Choose your answer:</label>
                {showResponse.pollOptions.map((opt,i)=>(
                  <div key={i} className={`activity-poll-option${selectedPollOption===opt?' selected':''}`} onClick={()=>setSelectedPollOption(opt)} style={{cursor:'pointer',marginBottom:8}}>
                    {opt}
                  </div>
                ))}
              </div>
            ):(
              <div style={{marginBottom:16}}>
                <label className="flabel">Your response:</label>
                <textarea value={responseText} onChange={e=>setResponseText(e.target.value)} placeholder="Write your response here..."/>
              </div>
            )}
            
            <div style={{display:'flex',gap:8}}>
              <button className="btn btn-primary" style={{flex:1}} onClick={submitResponse}>
                {showResponse.type==='poll'?'Submit Vote':'Submit Response'}
              </button>
              <button className="btn btn-outline" onClick={()=>setShowResponse(null)}>Cancel</button>
            </div>
          </div>
        </div>
      )}
    </div>
  );
}

/* ═══════════════════ STUDENT HISTORY ═══════════════════ */
function StudentHistory({db,student,mySubs}){
  const subs=[...mySubs].sort((a,b)=>new Date(b.submittedAt)-new Date(a.submittedAt));
  const approved=subs.filter(s=>s.status==='approved').length;
  const pending=subs.filter(s=>s.status==='pending').length;
  const typeIcons={voice:'🎤',video:'🎥',text:'💬',image:'📷',file:'📎'};
  return(
    <div>
      <Toki msg={`${subs.length} total submissions! ${approved} approved, ${pending} pending 📚`}/>
      <div className="stats-grid" style={{gridTemplateColumns:'repeat(3,1fr)'}}>
        {['📝',subs.length,'Total','✅',approved,'Approved','⏳',pending,'Pending'].map(([icon,val,lbl],i)=>(
          <div key={lbl} className="stat-box">
            <div style={{fontSize:18}}>{icon}</div>
            <div className="stat-val">{val}</div>
            <div className="stat-lbl">{lbl}</div>
          </div>
        ))}
      </div>
      {subs.length===0&&<div className="empty"><div className="empty-icon">📭</div><div className="empty-title">No submissions yet</div><div className="empty-sub">Start with today's challenge!</div></div>}
      {subs.map(s=>{
        const ch=db.challenges.find(c=>c.id===s.challengeId);
        return(
          <div key={s.id} className={`sub-row ${s.status}`}>
            <div style={{display:'flex',justifyContent:'space-between',flexWrap:'wrap',gap:4,marginBottom:4}}>
              <span style={{fontWeight:800}}>{ch?.title||'Challenge'}</span>
              <span className={`pill pill-${s.status==='approved'?'green':s.status==='rejected'?'red':'yellow'}`}>{s.status}</span>
            </div>
            <div style={{fontSize:12,color:'#64748b'}}>{typeIcons[s.type]||'📎'} {s.type} · {fmtDate(s.submittedAt)}</div>
            {s.text&&<p style={{fontSize:13,background:'#f8fafc',borderRadius:8,padding:'8px 10px',marginTop:6,lineHeight:1.5}}>{s.text}</p>}
            {s.status==='approved'&&<div style={{fontSize:12,color:'#16a34a',marginTop:4,fontWeight:700}}>✓ +10 points earned!</div>}
          </div>
        );
      })}
    </div>
  );
}

/* ═══════════════════ STUDENT REWARDS ═══════════════════ */
function StudentRewards({db,student,mySubs}){
  const allStudents=[...db.students].sort((a,b)=>b.points-a.points);
  const rank=allStudents.findIndex(s=>s.id===student.id)+1;
  const approved=mySubs.filter(s=>s.status==='approved').length;
  const voiceSubs=mySubs.filter(s=>s.type==='voice').length;
  const videoSubs=mySubs.filter(s=>s.type==='video').length;

  const badgeDefs=[
    {id:'star',label:'First Step',icon:'⭐',desc:'Submit for the first time',unlocked:mySubs.length>=1},
    {id:'fire',label:'On Fire!',icon:'🔥',desc:'Submit 5 times',unlocked:mySubs.length>=5},
    {id:'crown',label:'Champion',icon:'👑',desc:'Reach 100 points',unlocked:student.points>=100},
    {id:'mic',label:'Voice Hero',icon:'🎤',desc:'Submit 3 voice notes',unlocked:voiceSubs>=3},
    {id:'video',label:'Video Star',icon:'🎥',desc:'Submit 3 videos',unlocked:videoSubs>=3},
    {id:'legend',label:'Legend',icon:'🌟',desc:'Reach 500 points',unlocked:student.points>=500},
  ];
  const earned=badgeDefs.filter(b=>b.unlocked).length;
  const nextTarget=100-student.points>0?100:500;
  const progress=Math.min(100,Math.round(student.points/nextTarget*100));

  return(
    <div>
      <Toki msg={`Rank #${rank} with ${student.points} points! ${earned} badges earned! 🏅`}/>

      {/* Stats */}
      <div className="stats-grid">
        {['⭐',student.points,'Points','🏅',rank,'Rank','✅',approved,'Approved'].map(([icon,val,lbl],i)=>(
          <div key={lbl} className="stat-box">
            <div style={{fontSize:18}}>{icon}</div>
            <div className="stat-val">{val}</div>
            <div className="stat-lbl">{lbl}</div>
          </div>
        ))}
      </div>

      {/* Progress */}
      <div className="card" style={{marginBottom:14}}>
        <div style={{display:'flex',justifyContent:'space-between',marginBottom:6}}>
          <span style={{fontWeight:800}}>Progress to {nextTarget} pts</span>
          <span style={{fontWeight:800,color:'#003B8E'}}>{student.points}/{nextTarget}</span>
        </div>
        <div className="pbar"><div className="pbar-fill" style={{width:progress+'%'}}/></div>
        <div style={{fontSize:12,color:'#64748b',marginTop:6}}>{nextTarget-student.points>0?`${nextTarget-student.points} more points to next milestone!`:'🎉 Milestone reached!'}</div>
      </div>

      {/* Badges */}
      <div className="card">
        <div className="sec-hd"><div className="sec-title">🏅 Badges ({earned}/{badgeDefs.length})</div></div>
        <div style={{display:'grid',gridTemplateColumns:'repeat(3,1fr)',gap:10}}>
          {badgeDefs.map(b=>(
            <div key={b.id} className={`badge-card ${b.unlocked?'unlocked':'locked'}`}>
              <div style={{fontSize:28,marginBottom:4}}>{b.icon}</div>
              <div style={{fontWeight:800,fontSize:12,marginBottom:2}}>{b.label}</div>
              <div style={{fontSize:11,color:'#64748b',lineHeight:1.4}}>{b.desc}</div>
              {b.unlocked&&<div style={{fontSize:11,color:'#16a34a',fontWeight:800,marginTop:4}}>✓ Earned!</div>}
            </div>
          ))}
        </div>
      </div>
    </div>
  );
}

/* ═══════════════════ ROOT APP ═══════════════════ */
function App(){
  const [session,setSession]=useState(null);

  useEffect(()=>{
    try{
      const saved=localStorage.getItem('toki_session');
      if(!saved)return;
      const parsed=JSON.parse(saved);
      const db=loadDB();
      if(parsed.role==='admin'){
        const admin=db.admins.find(a=>a.phone===parsed.phone);
        if(admin)setSession({role:'admin',user:admin});
      } else {
        const student=db.students.find(s=>s.id===parsed.id);
        if(student)setSession({role:'student',user:student});
      }
    }catch{}
  },[]);

  function handleLogin(sess){
    setSession(sess);
    const key=sess.role==='admin'?{role:'admin',phone:sess.user.phone}:{role:'student',id:sess.user.id};
    localStorage.setItem('toki_session',JSON.stringify(key));
  }
  function handleLogout(){
    setSession(null);
    localStorage.removeItem('toki_session');
  }

  if(!session)return<Login onLogin={handleLogin}/>;
  if(session.role==='admin')return<AdminApp session={session} onLogout={handleLogout}/>;
  return<StudentApp session={session} onLogout={handleLogout}/>;
}

ReactDOM.createRoot(document.getElementById('root')).render(<App/>);
</script>
</body>
</html>
