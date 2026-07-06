# HOCTIENGVIETCUNGSAM<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Vương Quốc Chính Tả & Danh Từ</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Baloo+2:wght@500;600;700;800&family=Nunito:wght@500;700;800;900&display=swap" rel="stylesheet">
<style>
  :root{
    --cream:#FFF6E9;
    --cream-2:#FFEFD6;
    --sun:#FFC93C;
    --bubble:#FF6F91;
    --sky:#3FC1E0;
    --grass:#6FCF5C;
    --plum:#3A2E5C;
    --tangerine:#FF9245;
    --grape:#9B7BF0;
    --teal:#2FBBA6;
    --white:#FFFFFF;
    --shadow: 0 6px 0 rgba(58,46,92,0.18);
  }
  *{box-sizing:border-box;}
  html,body{margin:0;padding:0;}
  body{
    font-family:'Nunito',sans-serif;
    background: radial-gradient(circle at 10% 10%, #FFF9EE 0%, var(--cream) 45%, var(--cream-2) 100%);
    color:var(--plum);
    min-height:100vh;
    overflow-x:hidden;
  }
  h1,h2,h3, .display{ font-family:'Baloo 2', cursive; }
  button{font-family:'Nunito',sans-serif;}

  /* ---------- Header ---------- */
  .topbar{
    display:flex; align-items:center; justify-content:space-between;
    padding:14px 22px; gap:12px; flex-wrap:wrap;
    background:var(--white);
    border-bottom:4px solid var(--plum);
    position:sticky; top:0; z-index:50;
  }
  .brand{display:flex; align-items:center; gap:10px;}
  .brand-badge{
    width:46px;height:46px;border-radius:50%;
    background:conic-gradient(from 180deg, var(--sun), var(--bubble), var(--sky), var(--grass), var(--sun));
    display:flex;align-items:center;justify-content:center;
    font-size:22px; box-shadow:var(--shadow); border:3px solid var(--plum);
  }
  .brand h1{font-size:20px;margin:0;line-height:1.1;color:var(--plum);}
  .brand span.sub{display:block;font-family:'Nunito';font-weight:800;font-size:12px;color:var(--bubble);letter-spacing:.5px;}

  .stats{display:flex;align-items:center;gap:12px; flex-wrap:wrap;}
  .pill{
    display:flex;align-items:center;gap:6px;
    background:var(--cream-2); border:3px solid var(--plum); border-radius:999px;
    padding:6px 14px; font-weight:800; font-size:15px;
  }
  .music-box{
    display:flex; align-items:center; gap:8px;
    background:var(--cream-2); border:3px solid var(--plum); border-radius:999px;
    padding:6px 12px 6px 6px;
  }
  .icon-btn{
    border:3px solid var(--plum); background:var(--white); border-radius:14px;
    width:42px;height:42px; display:flex;align-items:center;justify-content:center;
    cursor:pointer; font-size:18px; box-shadow:var(--shadow); transition:transform .12s;
  }
  .icon-btn:active{transform:translateY(4px); box-shadow:none;}
  .music-box input[type=range]{ width:70px; accent-color: var(--bubble); }

  /* ---------- Path / stations nav ---------- */
  .path-wrap{ overflow-x:auto; padding:18px 16px 6px; background:transparent; }
  .path{ display:flex; align-items:center; gap:6px; min-width:max-content; margin:0 auto; max-width:1100px; padding: 4px 6px; }
  .station-btn{ display:flex; flex-direction:column; align-items:center; gap:6px; background:none; border:none; cursor:pointer; padding:4px; min-width:78px; }
  .station-dot{ width:52px;height:52px;border-radius:50%; display:flex;align-items:center;justify-content:center; font-size:22px; border:3px solid var(--plum); background:var(--white); box-shadow:var(--shadow); transition:transform .15s; }
  .station-btn.active .station-dot{background:var(--sun); transform:scale(1.12);}
  .station-btn.done .station-dot{background:var(--grass); color:white;}
  .station-label{font-size:11px; font-weight:800; text-align:center; color:var(--plum); max-width:80px;}
  .path-line{height:5px; width:26px; background:var(--plum); opacity:.25; border-radius:3px;}

  /* ---------- Stage ---------- */
  main{max-width:980px; margin:0 auto; padding:10px 18px 70px;}
  .card{
    background:var(--white); border:4px solid var(--plum); border-radius:28px;
    padding:26px 26px 30px; box-shadow: 0 10px 0 rgba(58,46,92,0.15);
    margin-top:14px; position:relative; overflow:hidden;
  }
  .card::before{ content:""; position:absolute; top:-40px; right:-40px; width:140px;height:140px; background:var(--sun); opacity:.18; border-radius:50%; }
  .station-title{display:flex; align-items:center; gap:12px; margin-bottom:6px;}
  .station-title .emoji{font-size:34px;}
  .station-title h2{font-size:26px; margin:0; color:var(--plum);}
  .station-meta{font-weight:800; color:var(--bubble); font-size:13px; margin-bottom:18px;}

  .mascot-row{display:flex; gap:18px; align-items:center; flex-wrap:wrap; margin-bottom:16px;}
  .mascot{ width:90px;height:90px; border-radius:50%; display:flex; align-items:center; justify-content:center; font-size:38px; border:4px solid var(--plum); box-shadow:var(--shadow); flex-shrink:0; }
  .rule-box{ flex:1; min-width:220px; background:var(--cream-2); border:3px dashed var(--plum); border-radius:18px; padding:14px 16px; font-weight:700; font-size:15.5px; line-height:1.5; }

  .btn{ font-family:'Baloo 2'; font-weight:700; font-size:16px; cursor:pointer; border:3px solid var(--plum); border-radius:16px; padding:12px 22px; background:var(--sun); color:var(--plum); box-shadow:var(--shadow); transition: transform .12s; }
  .btn:active{transform:translateY(5px); box-shadow:none;}
  .btn.pink{background:var(--bubble); color:white;}
  .btn.blue{background:var(--sky); color:white;}
  .btn.green{background:var(--grass); color:white;}
  .btn.teal{background:var(--teal); color:white;}
  .btn.ghost{background:var(--white);}
  .btn.small{padding:8px 16px;font-size:14px;}
  .btn:disabled{opacity:.4; cursor:not-allowed;}

  .nav-row{display:flex; justify-content:space-between; margin-top:26px; gap:10px; flex-wrap:wrap;}

  .tabs{display:flex; gap:8px; flex-wrap:wrap; margin-bottom:16px;}
  .tab-btn{ font-family:'Baloo 2'; font-weight:700; font-size:14px; border:3px solid var(--plum); border-radius:999px; padding:8px 16px; background:var(--white); cursor:pointer; }
  .tab-btn.active{background:var(--grape); color:white;}

  /* word chips & baskets */
  .chip-pool{display:flex; flex-wrap:wrap; gap:10px; margin:14px 0;}
  .chip{ font-family:'Baloo 2'; font-weight:700; font-size:16px; background:var(--white); border:3px solid var(--plum); border-radius:14px; padding:9px 16px; cursor:pointer; box-shadow: 0 4px 0 rgba(58,46,92,.18); transition: transform .12s, opacity .2s; }
  .chip:hover{transform:translateY(-2px);}
  .chip.placed{opacity:0; pointer-events:none; transform:scale(.5);}
  .chip.selected{background:var(--sun);}
  .baskets{display:flex; gap:16px; flex-wrap:wrap; margin-top:6px;}
  .basket{ flex:1; min-width:180px; border-radius:22px; border:4px solid var(--plum); padding:14px; min-height:150px; cursor:pointer;}
  .basket h3{margin:0 0 8px; font-size:18px;}
  .basket-items{display:flex; flex-wrap:wrap; gap:8px;}
  .basket-chip{ font-family:'Baloo 2'; font-weight:700; background:white; border:2px solid var(--plum); border-radius:10px; padding:6px 12px; font-size:14px; }
  .feedback{font-weight:900; margin-top:10px; font-size:15px; min-height:22px;}
  .feedback.ok{color:#2E8B45;}
  .feedback.bad{color:var(--bubble);}
  .score-row{display:flex; gap:10px; align-items:center; margin-top:10px; font-weight:800;}

  /* reading passage */
  .passage{ background:var(--cream-2); border-radius:18px; padding:18px 20px; font-size:17px; line-height:1.8; border:3px solid var(--plum); margin-bottom:16px; }
  .quiz-q{margin-bottom:16px; font-weight:800; font-size:16px;}
  .quiz-opts{display:flex; flex-direction:column; gap:8px; margin-top:8px;}
  .opt-btn{ text-align:left; font-family:'Nunito'; font-weight:700; font-size:15px; background:white; border:3px solid var(--plum); border-radius:14px; padding:10px 14px; cursor:pointer; }
  .opt-btn.correct{background:var(--grass); color:white;}
  .opt-btn.wrong{background:var(--bubble); color:white;}

  /* fill in the blank */
  .fill-item{ background:var(--cream-2); border:3px solid var(--plum); border-radius:18px; padding:16px 18px; margin-bottom:14px; }
  .fill-sentence{font-weight:800; font-size:16.5px; margin-bottom:10px; line-height:1.6;}
  .fill-blank{ display:inline-block; min-width:90px; border-bottom:3px dashed var(--plum); text-align:center; font-weight:900; }
  .fill-choices{display:flex; gap:10px; flex-wrap:wrap;}

  .stars-final{font-size:52px; text-align:center; margin:10px 0;}
  .confetti{position:fixed; top:-20px; font-size:22px; animation: fall linear forwards; pointer-events:none; z-index:200;}
  @keyframes fall{ to{ transform:translateY(110vh) rotate(360deg); opacity:0.2; } }

  @media (max-width:600px){
    .brand h1{font-size:16px;}
    .station-title h2{font-size:21px;}
    .mascot{width:70px;height:70px;font-size:30px;}
  }
</style>
</head>
<body>

<div class="topbar">
  <div class="brand">
    <div class="brand-badge">🗺️</div>
    <div>
      <h1>Vương Quốc Chính Tả &amp; Danh Từ</h1>
      <span class="sub">HÀNH TRÌNH TIẾNG VIỆT VUI · CHƠI THOẢI MÁI, KHÔNG TÍNH GIỜ</span>
    </div>
  </div>
  <div class="stats">
    <div class="pill">⭐ <span id="starCount">0</span></div>
    <div class="music-box">
      <button class="icon-btn" id="musicBtn" title="Bật / tắt nhạc nền">🎵</button>
      <input type="range" id="musicVol" min="0" max="100" value="35" title="Âm lượng nhạc nền">
    </div>
  </div>
</div>

<div class="path-wrap">
  <div class="path" id="pathNav"></div>
</div>

<main>
  <div class="card" id="stage"></div>
</main>

<script>
/* ================= Background music (generated, royalty-free, no lyrics) ================= */
let audioCtx = null;
let masterGain = null;
let musicPlaying = false;
let musicLoopTimer = null;
let padOsc = [];

const scale = [261.63, 293.66, 329.63, 392.00, 440.00, 523.25, 587.33, 659.25]; // C major pentatonic-ish, gentle
let noteIndex = 0;

function ensureAudio(){
  if(!audioCtx){
    audioCtx = new (window.AudioContext || window.webkitAudioContext)();
    masterGain = audioCtx.createGain();
    masterGain.gain.value = document.getElementById('musicVol').value / 100 * 0.5;
    masterGain.connect(audioCtx.destination);
  }
}

function playBell(freq, time, dur, vol){
  const osc = audioCtx.createOscillator();
  const gain = audioCtx.createGain();
  osc.type = 'sine';
  osc.frequency.value = freq;
  gain.gain.setValueAtTime(0, time);
  gain.gain.linearRampToValueAtTime(vol, time + 0.08);
  gain.gain.exponentialRampToValueAtTime(0.001, time + dur);
  osc.connect(gain);
  gain.connect(masterGain);
  osc.start(time);
  osc.stop(time + dur + 0.05);
}

function startPad(){
  const chord = [130.81, 164.81, 196.00]; // soft C major drone, low
  padOsc = chord.map(f=>{
    const osc = audioCtx.createOscillator();
    const gain = audioCtx.createGain();
    osc.type = 'triangle';
    osc.frequency.value = f;
    gain.gain.value = 0;
    osc.connect(gain); gain.connect(masterGain);
    osc.start();
    gain.gain.linearRampToValueAtTime(0.035, audioCtx.currentTime + 2);
    return {osc, gain};
  });
}
function stopPad(){
  padOsc.forEach(p=>{
    try{
      p.gain.gain.linearRampToValueAtTime(0, audioCtx.currentTime + 1);
      p.osc.stop(audioCtx.currentTime + 1.2);
    }catch(e){}
  });
  padOsc = [];
}

function scheduleLoop(){
  if(!musicPlaying) return;
  const now = audioCtx.currentTime;
  // gentle wandering melody, plays every ~1.1s
  const idx = Math.floor(Math.random()*scale.length);
  playBell(scale[idx], now + 0.02, 1.6, 0.06);
  if(Math.random() < 0.4){
    const idx2 = Math.min(scale.length-1, idx + (Math.random()<0.5?2:-2));
    if(idx2 >= 0) playBell(scale[Math.abs(idx2)], now + 0.55, 1.3, 0.045);
  }
  musicLoopTimer = setTimeout(scheduleLoop, 1100);
}

function toggleMusic(){
  ensureAudio();
  if(audioCtx.state === 'suspended') audioCtx.resume();
  musicPlaying = !musicPlaying;
  document.getElementById('musicBtn').textContent = musicPlaying ? '🔊' : '🎵';
  if(musicPlaying){
    startPad();
    scheduleLoop();
  } else {
    clearTimeout(musicLoopTimer);
    stopPad();
  }
}
document.getElementById('musicBtn').onclick = toggleMusic;
document.getElementById('musicVol').oninput = (e)=>{
  if(masterGain) masterGain.gain.value = e.target.value/100 * 0.5;
};

/* ================= Data: stations ================= */
const stations = [
  {id:0, emoji:"🎈", label:"Khởi động", key:"warmup"},
  {id:1, emoji:"🔎", label:"Bí kíp chính tả", key:"rule"},
  {id:2, emoji:"🧺", label:"Chợ phân loại", key:"sort"},
  {id:3, emoji:"📖", label:"Khu vườn của bà", key:"reading"},
  {id:4, emoji:"✏️", label:"Điền chữ còn thiếu", key:"fillblank"},
  {id:5, emoji:"🏷️", label:"Danh từ Chung–Riêng", key:"nouns"},
  {id:6, emoji:"🏆", label:"Tổng kết", key:"finish"},
];

let current = 0;
let stars = 0;
const completed = new Set();

/* ================= Stars & confetti ================= */
function addStar(n=1){
  stars += n;
  document.getElementById('starCount').textContent = stars;
  burstConfetti();
}
function burstConfetti(){
  const emojis = ["⭐","🎉","✨","🌟"];
  for(let i=0;i<10;i++){
    const el = document.createElement('div');
    el.className='confetti';
    el.textContent = emojis[Math.floor(Math.random()*emojis.length)];
    el.style.left = Math.random()*100+"vw";
    el.style.animationDuration = (1.6+Math.random()*1.2)+"s";
    el.style.fontSize = (16+Math.random()*14)+"px";
    document.body.appendChild(el);
    setTimeout(()=>el.remove(), 3000);
  }
}

/* ================= Path nav render ================= */
function renderPath(){
  const nav = document.getElementById('pathNav');
  nav.innerHTML = "";
  stations.forEach((s, i)=>{
    if(i>0){
      const line = document.createElement('div');
      line.className='path-line';
      nav.appendChild(line);
    }
    const btn = document.createElement('button');
    btn.className = 'station-btn' + (i===current?' active':'') + (completed.has(i)?' done':'');
    btn.innerHTML = `<div class="station-dot">${completed.has(i)?'✔️':s.emoji}</div><div class="station-label">${s.label}</div>`;
    btn.onclick = ()=>goTo(i);
    nav.appendChild(btn);
  });
}
function goTo(i){
  current = i;
  renderPath();
  renderStage();
  window.scrollTo({top:0, behavior:'smooth'});
}
function markDone(i){
  completed.add(i);
  renderPath();
}

/* ================= Stage renderer ================= */
function navButtons(){
  return `<div class="nav-row">
    <button class="btn ghost" onclick="goTo(Math.max(0,current-1))" ${current===0?'disabled':''}>⬅ Trạm trước</button>
    <button class="btn pink" onclick="nextStation()">${current===stations.length-1?'Xem kết quả 🎉':'Trạm tiếp theo ➡'}</button>
  </div>`;
}
function nextStation(){
  markDone(current);
  if(current < stations.length-1){ goTo(current+1); } else { goTo(current); }
}

function renderStage(){
  const s = stations[current];
  const stage = document.getElementById('stage');
  stage.innerHTML = `<div class="station-title"><div class="emoji">${s.emoji}</div><h2>${s.label}</h2></div>
    <div id="stationBody"></div>`;
  const body = document.getElementById('stationBody');
  renderers[s.key](body);
}

/* ================= Shared rule/category data ================= */
const categories = [
  {
    id:'ln', label:'L / N',
    tip:'<b>Chữ L</b> đứng được trước hầu hết mọi vần, kể cả oa/oe/uy (loa, loè, luyến). <b>Chữ N</b> thì "nhút nhát" — không bao giờ đứng trước oa/oe/uy/uê.',
    baskets:[ {id:'L', label:'🧡 Giỏ chữ L', color:'#FFE6D2'}, {id:'N', label:'💜 Giỏ chữ N', color:'#EDE3FF'} ],
    words:[
      {w:'lá', b:'L'}, {w:'nón', b:'N'}, {w:'lúa', b:'L'}, {w:'nắng', b:'N'},
      {w:'làng', b:'L'}, {w:'nước', b:'N'}, {w:'lụa', b:'L'}, {w:'nói', b:'N'},
      {w:'long lanh', b:'L'}, {w:'no nê', b:'N'}, {w:'lung linh', b:'L'}, {w:'nõn nà', b:'N'},
      {w:'lạnh lẽo', b:'L'}, {w:'nặng nề', b:'N'}, {w:'lấp lánh', b:'L'}, {w:'náo nức', b:'N'}
    ]
  },
  {
    id:'chtr', label:'CH / TR',
    tip:'<b>CH</b> xuất hiện nhiều hơn và đi được với hầu hết các vần. <b>TR</b> hiếm khi đứng trước các vần bắt đầu bằng "oa, oă, oe" và ít gặp trong từ láy âm đầu. Mẹo: đa số từ chỉ quan hệ gia đình dùng CH (cha, chú, cháu), còn TR hay đi với những gì "nặng, chắc" (trâu, tre, trụ).',
    baskets:[ {id:'CH', label:'🐘 Giỏ chữ CH', color:'#FFE1EC'}, {id:'TR', label:'🐂 Giỏ chữ TR', color:'#DFF6D8'} ],
    words:[
      {w:'chăm chỉ', b:'CH'}, {w:'trâu', b:'TR'}, {w:'cha mẹ', b:'CH'}, {w:'tre trúc', b:'TR'},
      {w:'chợ', b:'CH'}, {w:'trắng trẻo', b:'TR'}, {w:'chiều', b:'CH'}, {w:'trời', b:'TR'},
      {w:'cháu', b:'CH'}, {w:'trẻ con', b:'TR'}, {w:'chuồn chuồn', b:'CH'}, {w:'tranh giành', b:'TR'},
      {w:'chú', b:'CH'}, {w:'trưa', b:'TR'}
    ]
  },
  {
    id:'sx', label:'S / X',
    tip:'<b>S</b> hay gặp trong tên các con vật, hiện tượng tự nhiên (sâu, sông, sương, sao). <b>X</b> thường gặp trong từ chỉ màu sắc, hình dáng, cảm giác (xanh, xinh, xa).',
    baskets:[ {id:'S', label:'🐛 Giỏ chữ S', color:'#FFE6D2'}, {id:'X', label:'🌈 Giỏ chữ X', color:'#EDE3FF'} ],
    words:[
      {w:'sông', b:'S'}, {w:'xanh', b:'X'}, {w:'sạch sẽ', b:'S'}, {w:'xa xôi', b:'X'},
      {w:'sương', b:'S'}, {w:'xinh xắn', b:'X'}, {w:'su su', b:'S'}, {w:'xe đạp', b:'X'},
      {w:'sách', b:'S'}, {w:'xà phòng', b:'X'}, {w:'sâu bọ', b:'S'}, {w:'xóm làng', b:'X'},
      {w:'sao', b:'S'}, {w:'xôi', b:'X'}
    ]
  },
  {
    id:'dgir', label:'D / GI / R',
    tip:'Ba chữ D, GI, R đọc gần giống nhau nên rất dễ nhầm. Mẹo: <b>R</b> thường tạo cảm giác rung, rối, rơi (rung rinh, rì rào). <b>GI</b> hay đi với các từ trang trọng, gốc Hán Việt (gia đình, giảng dạy). <b>D</b> thường đi với các từ chỉ hành động nhẹ nhàng, đơn giản (da, dạy, dì).',
    baskets:[ {id:'D', label:'🌤️ Giỏ chữ D', color:'#FFF3C4'}, {id:'GI', label:'🏠 Giỏ chữ GI', color:'#DDEBFF'}, {id:'R', label:'💧 Giỏ chữ R', color:'#E4FBEA'} ],
    words:[
      {w:'da dẻ', b:'D'}, {w:'gia đình', b:'GI'}, {w:'rung rinh', b:'R'},
      {w:'dạy học', b:'D'}, {w:'giảng dạy', b:'GI'}, {w:'rì rào', b:'R'},
      {w:'dì', b:'D'}, {w:'giữ gìn', b:'GI'}, {w:'rổ rá', b:'R'},
      {w:'dòng sông', b:'D'}, {w:'giọt nước', b:'GI'}, {w:'rừng núi', b:'R'}
    ]
  },
  {
    id:'hoinga', label:'Dấu HỎI / NGÃ',
    tip:'Trong từ láy, hai tiếng thường "hoà thanh" với nhau: tiếng có dấu <b>huyền, nặng</b> hay đi cùng tiếng có dấu <b>ngã</b>; tiếng có dấu <b>sắc, hỏi, ngang</b> hay đi cùng tiếng có dấu <b>hỏi</b>. Ví dụ: "sẵn sàng" (ngã – huyền), "nhỏ nhắn" (hỏi – sắc).',
    baskets:[ {id:'HOI', label:'❓ Giỏ dấu HỎI', color:'#FFE6D2'}, {id:'NGA', label:'〰️ Giỏ dấu NGÃ', color:'#EDE3FF'} ],
    words:[
      {w:'nghĩ ngợi', b:'NGA'}, {w:'sẵn sàng', b:'NGA'}, {w:'nhỏ nhắn', b:'HOI'}, {w:'mạnh mẽ', b:'NGA'},
      {w:'vui vẻ', b:'HOI'}, {w:'rực rỡ', b:'NGA'}, {w:'lặng lẽ', b:'NGA'}, {w:'khỏe mạnh', b:'HOI'},
      {w:'nhẹ nhàng', b:'NGA'}, {w:'thoải mái', b:'HOI'}
    ]
  }
];

/* shuffle helper */
function shuffle(arr){
  const a = arr.slice();
  for(let i=a.length-1;i>0;i--){ const j=Math.floor(Math.random()*(i+1)); [a[i],a[j]]=[a[j],a[i]]; }
  return a;
}

/* ================= Individual station content ================= */
const renderers = {

  warmup(body){
    const pairs = [
      {correct:'lung linh', wrong:'nung linh'},
      {correct:'chăm chỉ', wrong:'tram chỉ'},
      {correct:'trắng trẻo', wrong:'chắng chẻo'},
      {correct:'xinh xắn', wrong:'sinh sắn'},
      {correct:'giữ gìn', wrong:'dữ gìn'},
      {correct:'vui vẻ', wrong:'vui vẽ'},
      {correct:'rực rỡ', wrong:'rực rợ'},
      {correct:'sạch sẽ', wrong:'xạch xẽ'},
    ];
    body.innerHTML = `
      <p style="font-weight:700;font-size:16px;">Mỗi cặp dưới đây có một từ viết đúng và một từ viết sai chính tả. Con hãy bấm vào <b>từ viết đúng</b> nhé!</p>
      <div id="warmList"></div>
      <div class="score-row">Đã chọn đúng: <span id="warmScore">0</span> / ${pairs.length}</div>
      ${navButtons()}
    `;
    const list = document.getElementById('warmList');
    let score = 0;
    shuffle(pairs).forEach(p=>{
      const row = document.createElement('div');
      row.style.marginBottom = '14px';
      const options = shuffle([{t:p.correct, ok:true}, {t:p.wrong, ok:false}]);
      row.innerHTML = `<div class="chip-pool"></div>`;
      const pool = row.querySelector('.chip-pool');
      options.forEach(o=>{
        const c = document.createElement('button');
        c.className = 'chip';
        c.textContent = o.t;
        c.onclick = ()=>{
          [...pool.children].forEach(ch=>ch.disabled = true);
          if(o.ok){ c.style.background='var(--grass)'; c.style.color='white'; score++; document.getElementById('warmScore').textContent = score; addStar(1); }
          else{
            c.style.background='var(--bubble)'; c.style.color='white';
            [...pool.children].forEach(ch=>{ if(ch.textContent===p.correct){ ch.style.background='var(--grass)'; ch.style.color='white'; } });
          }
        };
        pool.appendChild(c);
      });
      list.appendChild(row);
    });
  },

  rule(body){
    let html = '';
    categories.forEach(cat=>{
      html += `<div class="mascot-row">
        <div class="mascot" style="background:var(--sun);">🔤</div>
        <div class="rule-box"><b style="color:var(--bubble);">${cat.label}</b><br>${cat.tip}</div>
      </div>`;
    });
    html += navButtons();
    body.innerHTML = html;
  },

  sort(body){
    body.innerHTML = `
      <p style="font-weight:700;">Chọn một quy tắc chính tả để luyện tập, rồi bấm vào từ và xếp vào đúng giỏ nhé!</p>
      <div class="tabs" id="sortTabs"></div>
      <div id="sortArea"></div>
      ${navButtons()}
    `;
    const tabs = document.getElementById('sortTabs');
    categories.forEach((cat, i)=>{
      const t = document.createElement('button');
      t.className = 'tab-btn' + (i===0?' active':'');
      t.textContent = cat.label;
      t.onclick = ()=>{
        [...tabs.children].forEach(x=>x.classList.remove('active'));
        t.classList.add('active');
        loadCategory(cat);
      };
      tabs.appendChild(t);
    });
    function loadCategory(cat){
      const area = document.getElementById('sortArea');
      const items = shuffle(cat.words);
      let basketsHtml = '';
      cat.baskets.forEach(bk=>{
        basketsHtml += `<div class="basket" style="background:${bk.color};" data-basket="${bk.id}"><h3>${bk.label}</h3><div class="basket-items" id="basket-${bk.id}"></div></div>`;
      });
      area.innerHTML = `
        <div class="chip-pool" id="sortChips"></div>
        <div class="baskets">${basketsHtml}</div>
        <div class="score-row">Đã xếp đúng: <span id="sortScore">0</span> / ${items.length}</div>
        <div class="feedback" id="sortFb"></div>
      `;
      const pool = document.getElementById('sortChips');
      let correctCount = 0, selected = null;
      items.forEach(it=>{
        const c = document.createElement('button');
        c.className = 'chip';
        c.textContent = it.w;
        c.onclick = ()=>{
          [...pool.children].forEach(ch=>ch.classList.remove('selected'));
          c.classList.add('selected');
          selected = {el:c, ...it};
          document.getElementById('sortFb').textContent = `Đã chọn "${it.w}" — giờ bấm vào đúng giỏ!`;
          document.getElementById('sortFb').className = 'feedback';
        };
        pool.appendChild(c);
      });
      cat.baskets.forEach(bk=>{
        document.querySelector(`.basket[data-basket="${bk.id}"]`).onclick = ()=>{
          const fb = document.getElementById('sortFb');
          if(!selected){ fb.textContent = "Hãy bấm chọn một từ trước đã nhé!"; fb.className = 'feedback bad'; return; }
          if(selected.b === bk.id){
            selected.el.classList.add('placed');
            const basket = document.getElementById('basket-'+bk.id);
            const b = document.createElement('span');
            b.className = 'basket-chip'; b.textContent = selected.w;
            basket.appendChild(b);
            correctCount++;
            document.getElementById('sortScore').textContent = correctCount;
            fb.textContent = "Chuẩn luôn! ⭐"; fb.className = 'feedback ok';
            addStar(1);
          } else {
            fb.textContent = "Ơ chưa đúng giỏ rồi, thử giỏ khác xem!"; fb.className = 'feedback bad';
          }
          selected = null;
        };
      });
    }
    loadCategory(categories[0]);
  },

  reading(body){
    const text = `Chủ nhật, Nam theo bà ra khu vườn nhỏ sau nhà. Trong vườn có luống rau non xanh mướt và mấy khóm hoa hồng rực rỡ đang nở. Nắng sớm chiếu lung linh trên từng chiếc lá, những giọt sương long lanh còn đọng trên cánh hoa. Bà bảo Nam mang nước tưới cho luống rau, còn bà thì chăm sóc từng gốc hoa nhỏ. Một đàn ong bay lượn quanh những bông hoa, tiếng chim hót trong trẻo trên cành cây. Chú mèo mướp nằm sưởi nắng cạnh hàng rào, còn con trâu của bác hàng xóm đang gặm cỏ ngoài bãi. Nam thấy lòng mình thật nhẹ nhàng và vui vẻ khi được giúp bà chăm sóc khu vườn.`;
    body.innerHTML = `
      <div class="passage">${text}</div>
      <div id="readingQuiz"></div>
      ${navButtons()}
    `;
    const quiz = [
      {q:"Nam ra vườn cùng ai?", opts:["Mẹ","Bà","Bạn hàng xóm"], correct:1},
      {q:"Nam được nhờ làm việc gì?", opts:["Chăm sóc gốc hoa","Mang nước tưới rau","Hái hoa hồng"], correct:1},
      {q:"Tìm một danh từ chỉ con vật xuất hiện trong bài:", opts:["luống rau","con trâu","khu vườn"], correct:1},
      {q:"Từ nào dưới đây có chứa vần bắt đầu bằng chữ TR?", opts:["trong trẻo","chăm sóc","nhẹ nhàng"], correct:0},
      {q:"Từ \"vui vẻ\" trong bài dùng dấu gì ở tiếng thứ hai?", opts:["Dấu ngã","Dấu hỏi","Dấu sắc"], correct:1},
      {q:"Từ nào chứa chữ X?", opts:["xanh mướt","sương","rực rỡ"], correct:0},
    ];
    const qbox = document.getElementById('readingQuiz');
    quiz.forEach((item, qi)=>{
      const qdiv = document.createElement('div');
      qdiv.className = 'quiz-q';
      qdiv.innerHTML = `${qi+1}. ${item.q} <div class="quiz-opts"></div>`;
      const optsDiv = qdiv.querySelector('.quiz-opts');
      item.opts.forEach((opt, oi)=>{
        const ob = document.createElement('button');
        ob.className = 'opt-btn';
        ob.textContent = opt;
        ob.onclick = ()=>{
          [...optsDiv.children].forEach(c=>c.disabled = true);
          if(oi === item.correct){ ob.classList.add('correct'); addStar(1); }
          else{ ob.classList.add('wrong'); optsDiv.children[item.correct].classList.add('correct'); }
        };
        optsDiv.appendChild(ob);
      });
      qbox.appendChild(qdiv);
    });
  },

  fillblank(body){
    const items = [
      {sentence:"Bà em __ khu vườn mỗi ngày.", choices:["chăm sóc","tram sóc"], correct:0},
      {sentence:"Nước sông chảy rất __.", choices:["chong xanh","trong xanh"], correct:1},
      {sentence:"Đàn ong bay __ quanh vườn hoa.", choices:["lượn","nượn"], correct:0},
      {sentence:"Bầu trời hôm nay rất __.", choices:["xanh","sanh"], correct:0},
      {sentence:"Em bé cười trông rất __.", choices:["vui vẻ","vui vẽ"], correct:0},
      {sentence:"Mẹ luôn __ sức khỏe cho cả nhà.", choices:["dữ gìn","giữ gìn"], correct:1},
      {sentence:"Cả nhà cùng nhau __ vào cuối tuần.", choices:["sinh hoạt","xinh hoạt"], correct:0},
      {sentence:"Con đường làng quanh co, __ chiếu lung linh.", choices:["nắng","lắng"], correct:0},
    ];
    body.innerHTML = `
      <p style="font-weight:700;">Đọc câu và chọn từ đúng để điền vào chỗ trống nhé. Chơi thoải mái, không giới hạn thời gian!</p>
      <div id="fillList"></div>
      <div class="score-row">Đã điền đúng: <span id="fillScore">0</span> / ${items.length}</div>
      ${navButtons()}
    `;
    const list = document.getElementById('fillList');
    let score = 0;
    shuffle(items).forEach(it=>{
      const div = document.createElement('div');
      div.className = 'fill-item';
      const [before, after] = it.sentence.split('__');
      div.innerHTML = `
        <div class="fill-sentence">${before}<span class="fill-blank" data-slot>...</span>${after}</div>
        <div class="fill-choices"></div>
      `;
      const slot = div.querySelector('[data-slot]');
      const choicesDiv = div.querySelector('.fill-choices');
      const options = it.choices.map((c,i)=>({t:c, ok:i===it.correct}));
      shuffle(options).forEach(o=>{
        const c = document.createElement('button');
        c.className = 'chip';
        c.textContent = o.t;
        c.onclick = ()=>{
          [...choicesDiv.children].forEach(ch=>ch.disabled = true);
          if(o.ok){
            slot.textContent = o.t;
            c.style.background = 'var(--grass)'; c.style.color = 'white';
            score++; document.getElementById('fillScore').textContent = score;
            addStar(1);
          } else {
            c.style.background = 'var(--bubble)'; c.style.color = 'white';
            slot.textContent = it.choices[it.correct];
            [...choicesDiv.children].forEach(ch=>{ if(ch.textContent === it.choices[it.correct]){ ch.style.background='var(--grass)'; ch.style.color='white'; } });
          }
        };
        choicesDiv.appendChild(c);
      });
      list.appendChild(div);
    });
  },

  nouns(body){
    const items = [
      {w:"con mèo", ans:"chung"}, {w:"Hà Nội", ans:"riêng"}, {w:"cái bàn", ans:"chung"},
      {w:"Nguyễn An", ans:"riêng"}, {w:"bông hoa", ans:"chung"}, {w:"sông Hồng", ans:"riêng"},
      {w:"quyển sách", ans:"chung"}, {w:"Việt Nam", ans:"riêng"}, {w:"con trâu", ans:"chung"},
      {w:"chợ Bến Thành", ans:"riêng"}
    ];
    const shuffled = shuffle(items);
    body.innerHTML = `
      <div class="rule-box" style="margin-bottom:16px;">
        📌 <b>Danh từ chung</b>: gọi tên chung cho một loại sự vật (con mèo, cái bàn...).<br>
        📌 <b>Danh từ riêng</b>: gọi tên riêng của một người/nơi chốn cụ thể, luôn <u>viết hoa</u> (Hà Nội, Nguyễn An...).
      </div>
      <p style="font-weight:700;">Bấm chọn từ rồi xếp vào đúng giỏ Chung hay Riêng!</p>
      <div class="chip-pool" id="nounChips"></div>
      <div class="baskets">
        <div class="basket" style="background:#DFF6D8;" data-basket="chung"><h3>🍀 Danh từ chung</h3><div class="basket-items" id="basketChung"></div></div>
        <div class="basket" style="background:#FFE1EC;" data-basket="rieng"><h3>👑 Danh từ riêng</h3><div class="basket-items" id="basketRieng"></div></div>
      </div>
      <div class="score-row">Đã xếp đúng: <span id="nounScore">0</span> / ${items.length}</div>
      <div class="feedback" id="nounFb"></div>
      ${navButtons()}
    `;
    const pool = document.getElementById('nounChips');
    let correctCount = 0, selected = null;
    shuffled.forEach(it=>{
      const c = document.createElement('button');
      c.className = 'chip'; c.textContent = it.w;
      c.onclick = ()=>{
        [...pool.children].forEach(ch=>ch.classList.remove('selected'));
        c.classList.add('selected');
        selected = {el:c, ...it};
        document.getElementById('nounFb').textContent = `Đã chọn "${it.w}" — bấm giỏ Chung hoặc Riêng!`;
        document.getElementById('nounFb').className = 'feedback';
      };
      pool.appendChild(c);
    });
    function dropInto(kind){
      const fb = document.getElementById('nounFb');
      if(!selected){ fb.textContent = "Chọn một từ trước đã nhé!"; fb.className = 'feedback bad'; return; }
      if(selected.ans === kind){
        selected.el.classList.add('placed');
        const basket = document.getElementById(kind==='chung' ? 'basketChung' : 'basketRieng');
        const b = document.createElement('span'); b.className = 'basket-chip'; b.textContent = selected.w; basket.appendChild(b);
        correctCount++; document.getElementById('nounScore').textContent = correctCount;
        fb.textContent = "Chính xác! ⭐"; fb.className = 'feedback ok'; addStar(1);
      } else {
        fb.textContent = "Chưa đúng giỏ, thử lại nhé!"; fb.className = 'feedback bad';
      }
      selected = null;
    }
    document.querySelector('.basket[data-basket="chung"]').onclick = ()=>dropInto('chung');
    document.querySelector('.basket[data-basket="rieng"]').onclick = ()=>dropInto('rieng');
  },

  finish(body){
    let msg = "Con đã hoàn thành hành trình thật xuất sắc!";
    let medal = "🥉";
    if(stars>=30){ medal="🥇"; msg="Xuất sắc! Con đã chinh phục trọn vẹn Vương quốc Chính tả và Danh từ!"; }
    else if(stars>=18){ medal="🥈"; msg="Rất giỏi! Con đã nắm khá chắc các quy tắc chính tả và Danh từ rồi!"; }
    body.innerHTML = `
      <div style="text-align:center;">
        <div class="stars-final">${medal}</div>
        <h2>Tổng kết hành trình</h2>
        <p style="font-size:18px;font-weight:700;">${msg}</p>
        <div class="pill" style="display:inline-flex;font-size:20px;margin:14px 0;">⭐ Tổng số sao: ${stars}</div>
        <div class="rule-box" style="text-align:left;margin-top:10px;">
          📝 <b>Ghi nhớ hôm nay:</b><br>
          • N không đứng trước oa/oe/uy/uê, còn L thì đứng được.<br>
          • TR ít gặp trước oa/oe, CH phổ biến hơn và hay đi với từ chỉ người thân.<br>
          • S hay gặp ở tên con vật, hiện tượng tự nhiên; X hay gặp ở từ chỉ màu sắc, hình dáng.<br>
          • D, GI, R dễ nhầm — để ý cảm giác của từ (rung rinh dùng R, gia đình dùng GI).<br>
          • Trong từ láy: huyền – nặng thường đi với ngã; sắc – hỏi – ngang thường đi với hỏi.<br>
          • Danh từ chung gọi tên loại sự vật, danh từ riêng viết hoa và chỉ tên riêng.
        </div>
      </div>
      <div class="nav-row" style="justify-content:center;">
        <button class="btn green" onclick="location.reload()">🔄 Chơi lại từ đầu</button>
      </div>
    `;
    burstConfetti();
  }
};

/* ================= Init ================= */
renderPath();
renderStage();
</script>
</body>
</html>
