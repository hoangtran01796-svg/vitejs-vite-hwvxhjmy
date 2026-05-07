import { useState, useRef, useEffect, useCallback } from "react";

const WORDS = [
  { word: "xin",   tone: "Flat",    toneVi: "Thanh ngang", path: [[0,0.5],[1,0.5]], audioUrl: null,
    hint: "Draw a perfectly flat horizontal line — pitch stays completely level the whole time." },
  { word: "không", tone: "Flat",    toneVi: "Thanh ngang", path: [[0,0.5],[1,0.5]], audioUrl: null,
    hint: "Flat tone — keep your line as straight and horizontal as possible." },
  { word: "cơm",   tone: "Flat",    toneVi: "Thanh ngang", path: [[0,0.5],[1,0.5]], audioUrl: null,
    hint: "Flat tone — draw across the middle row without rising or falling." },
  { word: "chào",  tone: "Falling", toneVi: "Thanh huyền", path: [[0,0.25],[1,0.8]], audioUrl: null,
    hint: "Draw a straight line falling from upper-left to lower-right. Pitch drops steadily." },
  { word: "nhà",   tone: "Falling", toneVi: "Thanh huyền", path: [[0,0.25],[1,0.8]], audioUrl: null,
    hint: "Falling tone — your line should slope downward the whole way." },
  { word: "gà",    tone: "Falling", toneVi: "Thanh huyền", path: [[0,0.25],[1,0.8]], audioUrl: null,
    hint: "Heavy, slow fall — draw low, from upper-left down to the bottom-right area." },
];

const TOTAL = WORDS.length;
const W = 300, H = 240;

function lerp(a, b, t) { return a + (b - a) * t; }

function pathToPoints(path, w, h, n = 60) {
  return Array.from({ length: n }, (_, i) => {
    const t = i / (n - 1);
    const segs = path.length - 1;
    const seg = Math.min(Math.floor(t * segs), segs - 1);
    const st = t * segs - seg;
    return [lerp(path[seg][0], path[seg+1][0], st)*w, lerp(path[seg][1], path[seg+1][1], st)*h];
  });
}

function calcScore(drawn, ideal) {
  if (drawn.length < 3) return 0;
  const iN = pathToPoints(ideal, 1, 1, 40);
  const dN = drawn.map(([x,y]) => [x/W, y/H]);
  let tot = 0;
  for (const [ix,iy] of iN) {
    let min = Infinity;
    for (const [dx,dy] of dN) min = Math.min(min, Math.hypot(dx-ix, dy-iy));
    tot += min;
  }
  return Math.max(0, Math.min(100, Math.round((1 - (tot/iN.length)*2.8)*100)));
}

function playWord(word, url) {
  if (url) {
    const a = new Audio(url);
    a.play().catch(() => tts(word));
  } else {
    tts(word);
  }
}
function tts(word) {
  if (!window.speechSynthesis) return;
  window.speechSynthesis.cancel();
  const u = new SpeechSynthesisUtterance(word);
  u.lang = "vi-VN"; u.rate = 0.85;
  const voices = window.speechSynthesis.getVoices();
  const vi = voices.find(v => v.lang.startsWith("vi"));
  if (vi) u.voice = vi;
  window.speechSynthesis.speak(u);
}

function DrawCanvas({ wordData, showHint, onScore, onReset, scored }) {
  const ref = useRef(null);
  const isDrawing = useRef(false);
  const pts = useRef([]);
  const hasFired = useRef(false);

  const redraw = useCallback(() => {
    const ctx = ref.current?.getContext("2d");
    if (!ctx) return;
    ctx.clearRect(0, 0, W, H);
    ctx.fillStyle = "#F4F7FC";
    ctx.fillRect(0, 0, W, H);

    for (let r = 0; r <= 3; r++) {
      const y = (r/3)*H;
      ctx.beginPath();
      ctx.strokeStyle = (r===0||r===3) ? "#BFCFDF" : "#D8E5F0";
      ctx.lineWidth = (r===0||r===3) ? 1.5 : 1;
      ctx.setLineDash((r===0||r===3) ? [] : [4,4]);
      ctx.moveTo(0,y); ctx.lineTo(W,y); ctx.stroke();
    }
    for (let c = 0; c <= 3; c++) {
      const x = (c/3)*W;
      ctx.beginPath();
      ctx.strokeStyle = (c===0||c===3) ? "#BFCFDF" : "#D8E5F0";
      ctx.lineWidth = (c===0||c===3) ? 1.5 : 1;
      ctx.setLineDash((c===0||c===3) ? [] : [4,4]);
      ctx.moveTo(x,0); ctx.lineTo(x,H); ctx.stroke();
    }
    ctx.setLineDash([]);

    ctx.font = "500 10.5px sans-serif";
    ctx.fillStyle = "#9BAFCA";
    ctx.textAlign = "right";
    ctx.fillText("HIGH", 31, 14);
    ctx.fillText("MID",  31, H/2+4);
    ctx.fillText("LOW",  31, H-6);

    if (showHint || scored) {
      const ipts = pathToPoints(wordData.path, W, H, 60);
      ctx.beginPath();
      ipts.forEach(([x,y],i) => i===0 ? ctx.moveTo(x,y) : ctx.lineTo(x,y));
      ctx.strokeStyle = (wordData.tone==="Flat" ? "#4A7FD4" : "#E05C5C") + "66";
      ctx.lineWidth = 3; ctx.setLineDash([9,6]);
      ctx.lineJoin="round"; ctx.lineCap="round";
      ctx.stroke(); ctx.setLineDash([]);
    }

    if (pts.current.length > 1) {
      ctx.beginPath();
      pts.current.forEach(([x,y],i) => i===0 ? ctx.moveTo(x,y) : ctx.lineTo(x,y));
      ctx.strokeStyle = "#2C3E50"; ctx.lineWidth = 3;
      ctx.lineJoin="round"; ctx.lineCap="round"; ctx.stroke();
      const [sx,sy] = pts.current[0];
      const [ex,ey] = pts.current[pts.current.length-1];
      ctx.beginPath(); ctx.arc(sx,sy,5,0,Math.PI*2); ctx.fillStyle="#4A7FD4"; ctx.fill();
      ctx.beginPath(); ctx.arc(ex,ey,5,0,Math.PI*2); ctx.fillStyle="#E05C5C"; ctx.fill();
    }
  }, [wordData, showHint, scored]);

  useEffect(() => { pts.current=[]; hasFired.current=false; redraw(); }, [wordData]);
  useEffect(() => { redraw(); }, [showHint, scored, redraw]);

  const pos = (e) => {
    const r = ref.current.getBoundingClientRect();
    const sx=W/r.width, sy=H/r.height;
    if (e.touches) return [(e.touches[0].clientX-r.left)*sx,(e.touches[0].clientY-r.top)*sy];
    return [(e.clientX-r.left)*sx,(e.clientY-r.top)*sy];
  };

  const start = (e) => {
    if (scored) return;
    e.preventDefault();
    isDrawing.current=true; hasFired.current=false;
    pts.current=[pos(e)];
    playWord(wordData.word, wordData.audioUrl);
    redraw();
  };
  const move = (e) => {
    if (!isDrawing.current||scored) return;
    e.preventDefault();
    pts.current.push(pos(e)); redraw();
  };
  const end = () => {
    if (!isDrawing.current||scored) return;
    isDrawing.current=false;
    if (!hasFired.current && pts.current.length>5) {
      hasFired.current=true;
      onScore(calcScore(pts.current, wordData.path));
    }
  };
  const clear = () => { pts.current=[]; hasFired.current=false; onReset(); redraw(); };

  return (
    <div style={{display:"flex",flexDirection:"column",alignItems:"center",gap:10}}>
      <canvas ref={ref} width={W} height={H}
        style={{width:"min(300px,88vw)",height:"min(240px,70vw)",borderRadius:14,
          border:"2px solid #C2CFDF",cursor:scored?"default":"crosshair",
          touchAction:"none",boxShadow:"0 2px 16px rgba(74,127,212,0.10)"}}
        onMouseDown={start} onMouseMove={move} onMouseUp={end} onMouseLeave={end}
        onTouchStart={start} onTouchMove={move} onTouchEnd={end}
      />
      {!scored && pts.current.length>0 &&
        <button onClick={clear} style={S.clearBtn}>↺ Clear</button>}
    </div>
  );
}

function Badge({ s }) {
  const [label,bg] = s>=80?["Excellent! 🎉","#27AE60"]:s>=60?["Good try! 👍","#F39C12"]:s>=40?["Keep going 💪","#E67E22"]:["Try again 🔄","#E05C5C"];
  return (
    <div style={{background:bg,color:"#fff",borderRadius:12,padding:"10px 20px",textAlign:"center"}}>
      <div style={{fontSize:28,fontWeight:800,lineHeight:1}}>{s}%</div>
      <div style={{fontSize:13,marginTop:2}}>{label}</div>
    </div>
  );
}

const Leg = ({type,color,label}) => (
  <div style={{display:"flex",alignItems:"center",gap:5,fontSize:11,color:"#8FA3B8"}}>
    {type==="dot"
      ? <div style={{width:9,height:9,borderRadius:"50%",background:color}}/>
      : <div style={{width:22,height:2.5,background:color,borderRadius:2,opacity:0.55}}/>}
    {label}
  </div>
);

const S = {
  page:{minHeight:"100vh",background:"#EEF3FA",display:"flex",alignItems:"flex-start",
    justifyContent:"center",padding:"24px 12px",fontFamily:"sans-serif"},
  card:{background:"#fff",borderRadius:20,boxShadow:"0 4px 28px rgba(74,127,212,0.10)",
    padding:"26px 26px 22px",maxWidth:420,width:"100%"},
  progLabel:{fontSize:11,fontWeight:700,letterSpacing:1.2,color:"#4A7FD4",marginBottom:8},
  bar:{height:6,background:"#DDE8F7",borderRadius:99,marginBottom:18,overflow:"hidden"},
  fill:{height:"100%",background:"linear-gradient(90deg,#4A7FD4,#6FA3E8)",borderRadius:99,transition:"width 0.4s"},
  qBox:{background:"#EEF3FA",borderRadius:12,padding:"14px 16px"},
  instruction:{margin:0,fontSize:15,fontWeight:600,color:"#2C3E50",lineHeight:1.5},
  row:{display:"flex",justifyContent:"space-between",alignItems:"center",
    background:"#F4F7FC",borderRadius:10,padding:"8px 14px"},
  hintBtn:{display:"block",margin:"12px 0 0",background:"none",border:"none",
    color:"#4A7FD4",fontSize:13,fontWeight:600,cursor:"pointer",padding:0},
  hintBox:{background:"#FFF8E1",border:"1px solid #FFD54F",borderRadius:10,
    padding:"10px 14px",fontSize:13,color:"#7A5800",marginTop:8,lineHeight:1.5},
  clearBtn:{background:"none",border:"1.5px solid #C2CFDF",borderRadius:8,
    color:"#8FA3B8",fontSize:12,padding:"5px 14px",cursor:"pointer"},
  nextBtn:{display:"block",width:"100%",marginTop:12,background:"#4A7FD4",
    color:"#fff",border:"none",borderRadius:10,padding:"13px 0",fontSize:15,fontWeight:700,cursor:"pointer"},
};

export default function App() {
  const [idx,setIdx]   = useState(0);
  const [sc,setSc]     = useState(null);
  const [all,setAll]   = useState([]);
  const [hint,setHint] = useState(false);
  const [done,setDone] = useState(false);

  const word = WORDS[idx];
  const isFlat = word.tone==="Flat";
  const toneColor = isFlat ? "#4A7FD4" : "#E05C5C";

  const next = () => {
    const s=[...all, sc??0];
    if (idx+1>=TOTAL){setAll(s);setDone(true);}
    else{setAll(s);setIdx(i=>i+1);setSc(null);setHint(false);}
  };
  const restart = () => {setIdx(0);setSc(null);setAll([]);setDone(false);setHint(false);};

  if (done) {
    const avg=Math.round(all.reduce((a,b)=>a+b,0)/all.length);
    return (
      <div style={S.page}>
        <div style={S.card}>
          <div style={{textAlign:"center"}}>
            <div style={{fontSize:48}}>🎉</div>
            <div style={S.progLabel}>EXERCISE COMPLETE</div>
            <div style={{fontSize:20,fontWeight:700,color:"#2C3E50",marginTop:4}}>Your Overall Score</div>
            <div style={{fontSize:58,fontWeight:800,color:avg>=70?"#27AE60":"#E67E22",lineHeight:1.1,marginTop:6}}>{avg}%</div>
            <div style={{marginTop:18,display:"flex",flexDirection:"column",gap:8}}>
              {WORDS.map((w,i)=>(
                <div key={i} style={S.row}>
                  <span style={{fontWeight:700,fontSize:17,color:"#2C3E50"}}>{w.word}</span>
                  <span style={{fontSize:11,color:"#8FA3B8"}}>{w.tone} tone</span>
                  <span style={{fontWeight:700,color:(all[i]??0)>=60?"#27AE60":"#E05C5C"}}>{all[i]??0}%</span>
                </div>
              ))}
            </div>
            <button onClick={restart} style={{...S.nextBtn,marginTop:20}}>Try Again ↺</button>
          </div>
        </div>
      </div>
    );
  }

  return (
    <div style={S.page}>
      <div style={S.card}>
        <div style={S.progLabel}>QUESTION {idx+1} OF {TOTAL}</div>
        <div style={S.bar}><div style={{...S.fill,width:`${(idx/TOTAL)*100}%`}}/></div>

        <div style={S.qBox}>
          <p style={S.instruction}>
            Say{" "}
            <span style={{color:toneColor,fontWeight:800,fontSize:20}}>{word.word}</span>
            {" "}out loud while drawing its pitch below
          </p>
        </div>

        <div style={{display:"flex",alignItems:"center",gap:8,margin:"10px 0 4px"}}>
          <span style={{background:isFlat?"#EBF2FF":"#FDECEA",color:toneColor,
            borderRadius:8,padding:"3px 12px",fontSize:12,fontWeight:700}}>
            {word.tone} tone
          </span>
          <span style={{fontSize:12,color:"#8FA3B8"}}>{word.toneVi}</span>
        </div>

        <p style={{fontSize:12,color:"#8FA3B8",margin:"0 0 10px"}}>
          🎵 Audio plays when you begin drawing — say it along!
        </p>

        <DrawCanvas wordData={word} showHint={hint}
          onScore={setSc} onReset={()=>setSc(null)} scored={sc!==null}/>

        <div style={{display:"flex",gap:14,flexWrap:"wrap",marginTop:10}}>
          <Leg type="dot" color="#4A7FD4" label="Start"/>
          <Leg type="dot" color="#E05C5C" label="End"/>
          {(hint||sc!==null)&&<Leg type="line" color={toneColor} label="Ideal path"/>}
        </div>

        <button onClick={()=>setHint(h=>!h)} style={S.hintBtn}>
          {hint?"▲ Hide hint":"💡 Show hint"}
        </button>
        {hint&&<div style={S.hintBox}>{word.hint}</div>}

        {sc!==null&&(
          <div style={{marginTop:12}}>
            <Badge s={sc}/>
            <button onClick={next} style={S.nextBtn}>
              {idx+1>=TOTAL?"See Results →":"Next →"}
            </button>
          </div>
        )}
      </div>
    </div>
  );
}