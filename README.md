<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Air-Mixer — Spatial Audio Deck</title>
<link href="https://fonts.googleapis.com/css2?family=Syne:wght@400;700;800&family=Space+Mono:wght@400;700&display=swap" rel="stylesheet">
<style>
*,*::before,*::after{margin:0;padding:0;box-sizing:border-box}

:root{
  --bg:#080a12;
  --panel:#0d1120;
  --glass:rgba(255,255,255,0.04);
  --border:rgba(255,255,255,0.08);
  --accent-l:#a78bfa;
  --accent-r:#f472b6;
  --accent-g:#34d399;
  --accent-y:#fbbf24;
  --text:#e2e8f0;
  --muted:#64748b;
  --font-head:'Syne',sans-serif;
  --font-mono:'Space Mono',monospace;
}

html,body{height:100%;overflow:hidden}
body{
  background:var(--bg);
  color:var(--text);
  font-family:var(--font-head);
  display:flex;
  flex-direction:column;
  position:relative;
}

/* ---- Ambient Background ---- */
#ambient-bg{
  position:fixed;inset:0;pointer-events:none;z-index:0;
  overflow:hidden;
}
.orb{
  position:absolute;border-radius:50%;filter:blur(90px);opacity:0.15;
  animation:orbFloat linear infinite;
}
.orb1{width:600px;height:600px;background:var(--accent-l);top:-200px;left:-100px;animation-duration:20s;}
.orb2{width:500px;height:500px;background:var(--accent-r);bottom:-200px;right:-100px;animation-duration:25s;animation-direction:reverse;}
.orb3{width:400px;height:400px;background:var(--accent-g);top:40%;left:40%;transform:translate(-50%,-50%);animation-duration:18s;}

@keyframes orbFloat{
  0%{transform:translate(0,0) scale(1);}
  33%{transform:translate(30px,-40px) scale(1.05);}
  66%{transform:translate(-20px,20px) scale(0.95);}
  100%{transform:translate(0,0) scale(1);}
}

/* ---- Header ---- */
header{
  position:relative;z-index:10;
  display:flex;align-items:center;justify-content:space-between;
  padding:18px 32px;
  border-bottom:1px solid var(--border);
  background:rgba(8,10,18,0.8);
  backdrop-filter:blur(16px);
}
.logo{
  display:flex;align-items:center;gap:10px;
  font-size:20px;font-weight:800;letter-spacing:-0.5px;
}
.logo-dot{
  width:10px;height:10px;border-radius:50%;
  background:var(--accent-l);
  box-shadow:0 0 12px var(--accent-l);
  animation:pulse 2s ease-in-out infinite;
}
@keyframes pulse{0%,100%{opacity:1;transform:scale(1);}50%{opacity:0.6;transform:scale(0.8);}}

.status-bar{display:flex;gap:20px;align-items:center;font-family:var(--font-mono);font-size:11px;color:var(--muted);}
.status-chip{
  display:flex;align-items:center;gap:6px;
  background:var(--glass);border:1px solid var(--border);
  padding:4px 10px;border-radius:20px;
}
.status-dot{width:6px;height:6px;border-radius:50%;background:var(--muted);}
.status-dot.live{background:var(--accent-g);box-shadow:0 0 8px var(--accent-g);animation:pulse 1.5s ease-in-out infinite;}

/* ---- Main Layout ---- */
main{
  position:relative;z-index:5;
  display:grid;
  grid-template-columns:280px 1fr 280px;
  grid-template-rows:1fr auto;
  gap:0;
  height:calc(100vh - 65px);
  overflow:hidden;
}

/* ---- Panels ---- */
.panel{
  background:rgba(13,17,32,0.7);
  backdrop-filter:blur(20px);
  border:1px solid var(--border);
  padding:20px;
  display:flex;flex-direction:column;gap:14px;
  overflow:hidden;
}
.panel-title{
  font-size:10px;font-weight:700;letter-spacing:3px;
  color:var(--muted);text-transform:uppercase;
  padding-bottom:10px;border-bottom:1px solid var(--border);
}

/* ---- Center Stage ---- */
#center-stage{
  position:relative;
  display:flex;flex-direction:column;align-items:center;justify-content:center;
  overflow:hidden;
  border-left:1px solid var(--border);
  border-right:1px solid var(--border);
}

/* ---- Camera / Hand Tracking ---- */
#video-wrap{
  position:absolute;inset:0;
  display:flex;align-items:center;justify-content:center;
}
#webcam{
  width:100%;height:100%;
  object-fit:cover;
  opacity:0;
  transform:scaleX(-1);
  transition:opacity 1s;
}
#webcam.active{opacity:0.18;}

/* ---- Laser Grid ---- */
#laser-canvas{
  position:absolute;inset:0;width:100%;height:100%;pointer-events:none;
}

/* ---- Hand Nodes ---- */
.hand-node{
  position:absolute;
  width:60px;height:60px;
  border-radius:50%;
  display:flex;align-items:center;justify-content:center;
  font-size:10px;font-weight:700;letter-spacing:1px;
  cursor:grab;
  user-select:none;
  transition:transform 0.05s;
  will-change:transform,left,top;
}
.hand-node::before{
  content:'';position:absolute;inset:-6px;border-radius:50%;
  border:1.5px solid currentColor;opacity:0.4;
  animation:ringPulse 2s ease-in-out infinite;
}
.hand-node::after{
  content:'';position:absolute;inset:-16px;border-radius:50%;
  border:1px solid currentColor;opacity:0.15;
  animation:ringPulse 2s ease-in-out infinite 0.5s;
}
@keyframes ringPulse{
  0%,100%{transform:scale(1);opacity:0.4;}
  50%{transform:scale(1.15);opacity:0.1;}
}
#left-hand{
  background:radial-gradient(circle,rgba(167,139,250,0.3),rgba(167,139,250,0.05));
  color:var(--accent-l);
  border:1px solid rgba(167,139,250,0.5);
  left:30%;top:50%;transform:translate(-50%,-50%);
}
#right-hand{
  background:radial-gradient(circle,rgba(244,114,182,0.3),rgba(244,114,182,0.05));
  color:var(--accent-r);
  border:1px solid rgba(244,114,182,0.5);
  right:30%;top:50%;transform:translate(50%,-50%);
}

/* Center HUD */
#center-hud{
  position:absolute;
  top:50%;left:50%;transform:translate(-50%,-50%);
  text-align:center;pointer-events:none;
  z-index:5;
}
#center-hud .big-label{
  font-size:11px;letter-spacing:4px;color:var(--muted);text-transform:uppercase;
  margin-bottom:6px;
}
#center-hud #track-name{
  font-size:28px;font-weight:800;
  background:linear-gradient(135deg,var(--accent-l),var(--accent-r));
  -webkit-background-clip:text;-webkit-text-fill-color:transparent;
  letter-spacing:-1px;line-height:1.1;
}
#center-hud #artist-name{
  font-size:13px;color:var(--muted);margin-top:4px;font-weight:400;
  font-family:var(--font-mono);
}

/* ---- Waveform ---- */
#waveform-canvas{
  position:absolute;bottom:0;left:0;right:0;
  height:80px;pointer-events:none;
  opacity:0.6;
}

/* ---- Transport Bar ---- */
#transport{
  grid-column:1/-1;
  background:rgba(8,10,18,0.9);
  backdrop-filter:blur(20px);
  border-top:1px solid var(--border);
  padding:14px 32px;
  display:flex;align-items:center;gap:24px;
}
.transport-btn{
  width:40px;height:40px;border-radius:50%;
  border:1px solid var(--border);
  background:var(--glass);
  color:var(--text);
  cursor:pointer;
  display:flex;align-items:center;justify-content:center;
  font-size:16px;
  transition:all 0.2s;
}
.transport-btn:hover{background:rgba(255,255,255,0.1);border-color:rgba(255,255,255,0.2);}
.transport-btn.play-btn{
  width:52px;height:52px;
  background:linear-gradient(135deg,var(--accent-l),var(--accent-r));
  border:none;font-size:18px;
  box-shadow:0 0 24px rgba(167,139,250,0.4);
}
.transport-btn.play-btn:hover{transform:scale(1.05);box-shadow:0 0 36px rgba(167,139,250,0.6);}

#progress-track{
  flex:1;height:4px;background:var(--glass);border-radius:2px;
  cursor:pointer;position:relative;
}
#progress-fill{
  height:100%;border-radius:2px;
  background:linear-gradient(90deg,var(--accent-l),var(--accent-r));
  width:0%;transition:width 0.1s;
}
#progress-track::after{
  content:'';position:absolute;
  top:50%;width:12px;height:12px;border-radius:50%;
  background:white;transform:translate(-50%,-50%);
  left:var(--prog,0%);
  transition:left 0.1s;
  box-shadow:0 0 8px rgba(167,139,250,0.8);
}

#time-display{
  font-family:var(--font-mono);font-size:12px;color:var(--muted);
  min-width:90px;text-align:center;
}

/* ---- Knobs & Controls ---- */
.knob-wrap{
  display:flex;flex-direction:column;align-items:center;gap:6px;
}
.knob{
  width:54px;height:54px;border-radius:50%;
  background:conic-gradient(var(--accent-color,var(--accent-l)) var(--knob-deg,0deg), #1a1f33 var(--knob-deg,0deg));
  position:relative;cursor:pointer;
  transition:box-shadow 0.2s;
  box-shadow:inset 0 0 0 4px #0d1120, 0 0 0 1px var(--border);
}
.knob:hover{box-shadow:inset 0 0 0 4px #0d1120,0 0 12px var(--accent-color,var(--accent-l));}
.knob::after{
  content:'';position:absolute;
  top:6px;left:50%;transform:translateX(-50%);
  width:3px;height:10px;border-radius:2px;
  background:white;opacity:0.8;
  transform-origin:50% calc(54px/2 - 6px);
  transform:translateX(-50%) rotate(var(--needle-rot,-135deg));
}
.knob-label{font-size:10px;color:var(--muted);letter-spacing:1px;text-transform:uppercase;}
.knob-value{font-family:var(--font-mono);font-size:12px;color:var(--text);}

/* ---- Meter ---- */
.meter-wrap{display:flex;flex-direction:column;gap:4px;}
.meter-label{font-size:10px;color:var(--muted);letter-spacing:1px;text-transform:uppercase;}
.meter-bar{
  height:8px;border-radius:4px;
  background:var(--glass);border:1px solid var(--border);
  overflow:hidden;
}
.meter-fill{
  height:100%;border-radius:4px;
  transition:width 0.08s;
}
.meter-fill.vol{background:linear-gradient(90deg,var(--accent-g),var(--accent-y));}
.meter-fill.filter{background:linear-gradient(90deg,var(--accent-l),var(--accent-r));}

/* ---- Frequency Bars ---- */
#freq-canvas{
  width:100%;height:100px;
  border-radius:8px;
  border:1px solid var(--border);
  background:var(--glass);
}

/* ---- XY Pad ---- */
.xy-pad{
  width:100%;height:100px;
  border-radius:8px;border:1px solid var(--border);
  background:var(--glass);
  position:relative;cursor:crosshair;overflow:hidden;
}
.xy-pad::before{
  content:'';position:absolute;inset:0;
  background:repeating-linear-gradient(0deg,transparent,transparent 19px,rgba(255,255,255,0.03) 19px,rgba(255,255,255,0.03) 20px),
             repeating-linear-gradient(90deg,transparent,transparent 19px,rgba(255,255,255,0.03) 19px,rgba(255,255,255,0.03) 20px);
}
.xy-cursor{
  position:absolute;width:16px;height:16px;border-radius:50%;
  background:var(--accent-g);
  box-shadow:0 0 12px var(--accent-g);
  transform:translate(-50%,-50%);
  transition:left 0.05s,top 0.05s;
  pointer-events:none;
}

/* ---- FX Tags ---- */
.fx-tags{display:flex;flex-wrap:wrap;gap:6px;}
.fx-tag{
  padding:4px 10px;border-radius:20px;font-size:10px;font-weight:700;letter-spacing:1px;
  border:1px solid var(--border);background:var(--glass);color:var(--muted);
  cursor:pointer;transition:all 0.2s;text-transform:uppercase;
}
.fx-tag.active{
  border-color:var(--accent-l);color:var(--accent-l);
  background:rgba(167,139,250,0.1);
  box-shadow:0 0 10px rgba(167,139,250,0.2);
}

/* ---- Track List ---- */
.track-item{
  display:flex;align-items:center;gap:10px;
  padding:8px 10px;border-radius:8px;
  border:1px solid transparent;
  cursor:pointer;transition:all 0.2s;
}
.track-item:hover{background:var(--glass);border-color:var(--border);}
.track-item.active{background:rgba(167,139,250,0.08);border-color:rgba(167,139,250,0.3);}
.track-num{font-family:var(--font-mono);font-size:10px;color:var(--muted);width:18px;}
.track-info{flex:1;min-width:0;}
.track-name{font-size:13px;font-weight:700;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;}
.track-artist{font-size:11px;color:var(--muted);}
.track-dur{font-family:var(--font-mono);font-size:10px;color:var(--muted);}

/* ---- Drag Instruction ---- */
#drag-hint{
  position:absolute;top:20px;left:50%;transform:translateX(-50%);
  background:rgba(13,17,32,0.8);border:1px solid var(--border);
  border-radius:20px;padding:6px 16px;
  font-size:11px;color:var(--muted);white-space:nowrap;
  backdrop-filter:blur(10px);
  animation:fadeInHint 2s ease forwards;
  pointer-events:none;z-index:10;
}
@keyframes fadeInHint{0%{opacity:0;transform:translateX(-50%) translateY(-10px);}30%{opacity:1;transform:translateX(-50%) translateY(0);}80%{opacity:1;}100%{opacity:0.4;}}

/* ---- Entry Animation ---- */
@keyframes slideUp{from{opacity:0;transform:translateY(20px);}to{opacity:1;transform:translateY(0);}}
.panel{animation:slideUp 0.6s ease both;}
.panel:nth-child(1){animation-delay:0.1s;}
.panel:nth-child(3){animation-delay:0.2s;}
#center-stage{animation:slideUp 0.6s 0.05s ease both;}

/* ---- Scrollbar ---- */
::-webkit-scrollbar{width:4px;}
::-webkit-scrollbar-track{background:transparent;}
::-webkit-scrollbar-thumb{background:var(--border);border-radius:2px;}

/* ---- Camera start ---- */
#cam-btn{
  padding:8px 20px;border-radius:20px;
  border:1px solid var(--accent-l);
  background:rgba(167,139,250,0.1);
  color:var(--accent-l);
  font-family:var(--font-head);font-size:12px;font-weight:700;letter-spacing:1px;
  cursor:pointer;transition:all 0.2s;
  text-transform:uppercase;
}
#cam-btn:hover{background:rgba(167,139,250,0.2);box-shadow:0 0 16px rgba(167,139,250,0.3);}

.section-divider{height:1px;background:var(--border);margin:4px 0;}

/* touch feedback when dragging nodes */
.hand-node:active{cursor:grabbing;transform:scale(1.1)!important;}
</style>
</head>
<body>

<div id="ambient-bg">
  <div class="orb orb1"></div>
  <div class="orb orb2"></div>
  <div class="orb orb3"></div>
</div>

<header>
  <div class="logo">
    <div class="logo-dot" id="logo-dot"></div>
    AIR-MIXER
    <span style="font-size:11px;color:var(--muted);font-weight:400;letter-spacing:0px;">SPATIAL AUDIO DECK</span>
  </div>
  <div class="status-bar">
    <div class="status-chip">
      <div class="status-dot" id="cam-status-dot"></div>
      <span id="cam-status-text">CAMERA OFF</span>
    </div>
    <div class="status-chip">
      <div class="status-dot live"></div>
      <span>WEB AUDIO ACTIVE</span>
    </div>
    <button id="cam-btn">⦿ Enable Camera</button>
  </div>
</header>

<main>
  <!-- LEFT PANEL: Hand controls + FX -->
  <div class="panel" style="border-right:none;">
    <div class="panel-title">Left Hand — Volume & EQ</div>

    <div style="display:grid;grid-template-columns:1fr 1fr 1fr;gap:12px;padding:4px 0;">
      <div class="knob-wrap">
        <div class="knob" id="knob-vol" style="--accent-color:var(--accent-l);--knob-deg:162deg;--needle-rot:0deg;" title="Volume"></div>
        <div class="knob-label">Vol</div>
        <div class="knob-value" id="val-vol">75</div>
      </div>
      <div class="knob-wrap">
        <div class="knob" id="knob-bass" style="--accent-color:#f472b6;--knob-deg:108deg;--needle-rot:-36deg;" title="Bass"></div>
        <div class="knob-label">Bass</div>
        <div class="knob-value" id="val-bass">50</div>
      </div>
      <div class="knob-wrap">
        <div class="knob" id="knob-treble" style="--accent-color:var(--accent-g);--knob-deg:54deg;--needle-rot:-81deg;" title="Treble"></div>
        <div class="knob-label">Treb</div>
        <div class="knob-value" id="val-treble">25</div>
      </div>
    </div>

    <div class="section-divider"></div>

    <div class="meter-wrap">
      <div class="meter-label">Output Level</div>
      <div class="meter-bar"><div class="meter-fill vol" id="meter-vol" style="width:75%"></div></div>
    </div>
    <div class="meter-wrap">
      <div class="meter-label">Low-Pass Filter</div>
      <div class="meter-bar"><div class="meter-fill filter" id="meter-filter" style="width:50%"></div></div>
    </div>

    <div class="section-divider"></div>
    <div class="panel-title">FX Chain</div>
    <div class="fx-tags">
      <div class="fx-tag active" data-fx="reverb">Reverb</div>
      <div class="fx-tag" data-fx="delay">Delay</div>
      <div class="fx-tag active" data-fx="lpf">LPF</div>
      <div class="fx-tag" data-fx="hpf">HPF</div>
      <div class="fx-tag" data-fx="dist">Distort</div>
      <div class="fx-tag" data-fx="chorus">Chorus</div>
    </div>

    <div class="section-divider"></div>
    <div class="panel-title">XY Pad — Reverb Space</div>
    <div class="xy-pad" id="xy-pad">
      <div class="xy-cursor" id="xy-cursor" style="left:30%;top:70%;"></div>
      <span style="position:absolute;bottom:5px;left:8px;font-size:9px;color:var(--muted);letter-spacing:1px;">DRY/WET ↔</span>
      <span style="position:absolute;top:5px;left:8px;font-size:9px;color:var(--muted);letter-spacing:1px;writing-mode:vertical-rl;">ROOM SIZE ↕</span>
    </div>

    <div style="flex:1;"></div>
    <div style="font-size:10px;color:var(--muted);line-height:1.6;letter-spacing:0.3px;">
      ↕ Drag LEFT node vertically<br>
      <span style="color:var(--accent-l);">↑ UP = Volume Up</span>
    </div>
  </div>

  <!-- CENTER: Stage -->
  <div id="center-stage">
    <div id="video-wrap">
      <video id="webcam" autoplay muted playsinline></video>
    </div>
    <canvas id="laser-canvas"></canvas>

    <div id="drag-hint">⬡ Drag the glowing nodes to control audio</div>

    <div id="center-hud">
      <div class="big-label">Now Playing</div>
      <div id="track-name">Softly — Demo</div>
      <div id="artist-name">AIR-MIXER / DEMO TRACK</div>
    </div>

    <!-- Hand nodes (draggable) -->
    <div class="hand-node" id="left-hand" title="Left Hand — Volume">
      <span style="font-size:9px;letter-spacing:1px;">VOL</span>
    </div>
    <div class="hand-node" id="right-hand" title="Right Hand — Filter">
      <span style="font-size:9px;letter-spacing:1px;">FLT</span>
    </div>

    <canvas id="waveform-canvas"></canvas>
  </div>

  <!-- RIGHT PANEL: Tracks + Filter -->
  <div class="panel" style="border-left:none;">
    <div class="panel-title">Right Hand — Filter & Depth</div>

    <div style="display:grid;grid-template-columns:1fr 1fr 1fr;gap:12px;padding:4px 0;">
      <div class="knob-wrap">
        <div class="knob" id="knob-filter" style="--accent-color:var(--accent-r);--knob-deg:216deg;--needle-rot:36deg;"></div>
        <div class="knob-label">Cutoff</div>
        <div class="knob-value" id="val-filter">100</div>
      </div>
      <div class="knob-wrap">
        <div class="knob" id="knob-res" style="--accent-color:var(--accent-y);--knob-deg:81deg;--needle-rot:-54deg;"></div>
        <div class="knob-label">Resonance</div>
        <div class="knob-value" id="val-res">37</div>
      </div>
      <div class="knob-wrap">
        <div class="knob" id="knob-depth" style="--accent-color:var(--accent-g);--knob-deg:135deg;--needle-rot:-9deg;"></div>
        <div class="knob-label">Depth</div>
        <div class="knob-value" id="val-depth">62</div>
      </div>
    </div>

    <div class="section-divider"></div>
    <div class="panel-title">Frequency Spectrum</div>
    <canvas id="freq-canvas"></canvas>

    <div class="section-divider"></div>
    <div class="panel-title">Queue</div>
    <div style="display:flex;flex-direction:column;gap:2px;overflow-y:auto;flex:1;">
      <div class="track-item active" data-idx="0">
        <div class="track-num">01</div>
        <div class="track-info">
          <div class="track-name">Softly — Demo</div>
          <div class="track-artist">Air-Mixer Demo</div>
        </div>
        <div class="track-dur">3:42</div>
      </div>
      <div class="track-item" data-idx="1">
        <div class="track-num">02</div>
        <div class="track-info">
          <div class="track-name">Midnight Filter</div>
          <div class="track-artist">Frequency Lab</div>
        </div>
        <div class="track-dur">4:15</div>
      </div>
      <div class="track-item" data-idx="2">
        <div class="track-num">03</div>
        <div class="track-info">
          <div class="track-name">Bassline Push</div>
          <div class="track-artist">Karan A. / Remix</div>
        </div>
        <div class="track-dur">3:58</div>
      </div>
      <div class="track-item" data-idx="3">
        <div class="track-num">04</div>
        <div class="track-info">
          <div class="track-name">Tum Hi Ho (Air Edit)</div>
          <div class="track-artist">Arijit S. / Spatial</div>
        </div>
        <div class="track-dur">5:01</div>
      </div>
    </div>

    <div style="font-size:10px;color:var(--muted);line-height:1.6;letter-spacing:0.3px;">
      ↔ Drag RIGHT node depth (Z-axis)<br>
      <span style="color:var(--accent-r);">→ FORWARD = isolate bassline</span>
    </div>
  </div>

  <!-- Transport Bar -->
  <div id="transport">
    <button class="transport-btn" id="btn-prev" title="Previous">⏮</button>
    <button class="transport-btn play-btn" id="btn-play" title="Play/Pause">▶</button>
    <button class="transport-btn" id="btn-next" title="Next">⏭</button>
    <button class="transport-btn" id="btn-shuffle" title="Shuffle" style="font-size:12px;">⇄</button>
    <div id="progress-track" style="--prog:0%">
      <div id="progress-fill"></div>
    </div>
    <div id="time-display">0:00 / 3:42</div>
    <button class="transport-btn" id="btn-loop" style="font-size:12px;">↻</button>
  </div>
</main>

<script>
/* ===== Web Audio Engine ===== */
let actx, gainNode, filterNode, reverbNode, analyserNode, osc, osc2, osc3;
let playing = false;
let isAudioInit = false;

function initAudio(){
  if(isAudioInit) return;
  isAudioInit = true;
  actx = new (window.AudioContext||window.webkitAudioContext)();

  gainNode = actx.createGain();
  gainNode.gain.value = 0.75;

  filterNode = actx.createBiquadFilter();
  filterNode.type = 'lowpass';
  filterNode.frequency.value = 8000;
  filterNode.Q.value = 1;

  analyserNode = actx.createAnalyser();
  analyserNode.fftSize = 512;

  // Create ambient generative music: 3 oscillators in a chord
  osc = actx.createOscillator();
  osc.type = 'sine';
  osc.frequency.value = 220;

  osc2 = actx.createOscillator();
  osc2.type = 'triangle';
  osc2.frequency.value = 277.18;

  osc3 = actx.createOscillator();
  osc3.type = 'sine';
  osc3.frequency.value = 329.63;

  // Gain stages
  const g1 = actx.createGain(); g1.gain.value = 0.18;
  const g2 = actx.createGain(); g2.gain.value = 0.10;
  const g3 = actx.createGain(); g3.gain.value = 0.08;

  osc.connect(g1); osc2.connect(g2); osc3.connect(g3);
  g1.connect(filterNode); g2.connect(filterNode); g3.connect(filterNode);
  filterNode.connect(gainNode);
  gainNode.connect(analyserNode);
  analyserNode.connect(actx.destination);

  osc.start(); osc2.start(); osc3.start();

  // LFO for movement
  const lfo = actx.createOscillator();
  const lfoGain = actx.createGain();
  lfo.frequency.value = 0.2;
  lfoGain.gain.value = 15;
  lfo.connect(lfoGain);
  lfoGain.connect(osc.frequency);
  lfo.start();

  const lfo2 = actx.createOscillator();
  const lfoGain2 = actx.createGain();
  lfo2.frequency.value = 0.13;
  lfoGain2.gain.value = 8;
  lfo2.connect(lfoGain2);
  lfoGain2.connect(osc2.frequency);
  lfo2.start();

  playing = true;
}

function setVolume(v){ // 0–1
  if(!gainNode) return;
  gainNode.gain.setTargetAtTime(v * 0.9, actx.currentTime, 0.05);
}
function setFilter(freq){ // Hz
  if(!filterNode) return;
  filterNode.frequency.setTargetAtTime(Math.max(80, freq), actx.currentTime, 0.05);
}
function setResonance(q){
  if(!filterNode) return;
  filterNode.Q.setTargetAtTime(Math.max(0.1, q), actx.currentTime, 0.05);
}

/* ===== Knob Interaction ===== */
const knobState = {};
document.querySelectorAll('.knob').forEach(knob => {
  let startY, startDeg;
  const id = knob.id;
  knobState[id] = parseFloat(knob.style.getPropertyValue('--knob-deg')) || 0;

  knob.addEventListener('mousedown', e => {
    e.preventDefault();
    startY = e.clientY;
    startDeg = knobState[id];
    const onMove = ev => {
      const delta = (startY - ev.clientY);
      let newDeg = Math.max(0, Math.min(270, startDeg + delta * 1.2));
      knobState[id] = newDeg;
      const rot = -135 + (newDeg / 270) * 270;
      knob.style.setProperty('--knob-deg', newDeg + 'deg');
      knob.style.setProperty('--needle-rot', rot + 'deg');
      const val = Math.round((newDeg / 270) * 100);
      const valId = 'val-' + id.replace('knob-','');
      const valEl = document.getElementById(valId);
      if(valEl) valEl.textContent = val;
      onKnobChange(id, val);
    };
    const onUp = () => { window.removeEventListener('mousemove', onMove); window.removeEventListener('mouseup', onUp); };
    window.addEventListener('mousemove', onMove);
    window.addEventListener('mouseup', onUp);
  });
});

function onKnobChange(id, val){
  if(!isAudioInit) return;
  if(id === 'knob-vol'){
    setVolume(val/100);
    document.getElementById('meter-vol').style.width = val + '%';
  }
  if(id === 'knob-filter'){
    const freq = 80 + (val/100) * 15920;
    setFilter(freq);
    document.getElementById('meter-filter').style.width = val + '%';
  }
  if(id === 'knob-res'){
    setResonance(0.1 + (val/100) * 20);
  }
}

/* ===== FX Tags ===== */
document.querySelectorAll('.fx-tag').forEach(tag => {
  tag.addEventListener('click', () => tag.classList.toggle('active'));
});

/* ===== XY Pad ===== */
const xyPad = document.getElementById('xy-pad');
const xyCursor = document.getElementById('xy-cursor');
let xyDragging = false;

xyPad.addEventListener('mousedown', e => { xyDragging = true; moveXY(e); });
window.addEventListener('mousemove', e => { if(xyDragging) moveXY(e); });
window.addEventListener('mouseup', () => xyDragging = false);

function moveXY(e){
  const r = xyPad.getBoundingClientRect();
  const x = Math.max(0, Math.min(1, (e.clientX - r.left) / r.width));
  const y = Math.max(0, Math.min(1, (e.clientY - r.top) / r.height));
  xyCursor.style.left = (x*100) + '%';
  xyCursor.style.top = (y*100) + '%';
}

/* ===== Hand Node Drag ===== */
let dragNode = null, dragOffX = 0, dragOffY = 0;
let leftPos = {x: null, y: null}, rightPos = {x: null, y: null};

document.querySelectorAll('.hand-node').forEach(node => {
  node.addEventListener('mousedown', e => {
    e.preventDefault();
    dragNode = node;
    const rect = node.getBoundingClientRect();
    const stageRect = document.getElementById('center-stage').getBoundingClientRect();
    dragOffX = e.clientX - (rect.left + rect.width/2 - stageRect.left);
    dragOffY = e.clientY - (rect.top + rect.height/2 - stageRect.top);
    initAudio();
  });
});

window.addEventListener('mousemove', e => {
  if(!dragNode) return;
  const stageRect = document.getElementById('center-stage').getBoundingClientRect();
  let x = e.clientX - stageRect.left - dragOffX;
  let y = e.clientY - stageRect.top - dragOffY;
  // clamp
  x = Math.max(30, Math.min(stageRect.width - 30, x));
  y = Math.max(30, Math.min(stageRect.height - 30, y));

  if(dragNode.id === 'left-hand'){
    dragNode.style.left = x + 'px';
    dragNode.style.top = y + 'px';
    dragNode.style.transform = 'translate(-50%,-50%)';
    leftPos = {x, y};
    const normY = 1 - (y / stageRect.height);
    setVolume(Math.max(0.01, normY));
    const volVal = Math.round(normY * 100);
    document.getElementById('val-vol').textContent = volVal;
    document.getElementById('meter-vol').style.width = volVal + '%';
    const kd = normY * 270;
    const kr = -135 + normY * 270;
    const kv = document.getElementById('knob-vol');
    kv.style.setProperty('--knob-deg', kd + 'deg');
    kv.style.setProperty('--needle-rot', kr + 'deg');
    knobState['knob-vol'] = kd;
  } else {
    dragNode.style.right = 'auto';
    dragNode.style.left = x + 'px';
    dragNode.style.top = y + 'px';
    dragNode.style.transform = 'translate(-50%,-50%)';
    rightPos = {x, y};
    // Horizontal = filter freq
    const normX = x / stageRect.width;
    const freq = 80 + normX * 15920;
    setFilter(freq);
    const fVal = Math.round(normX * 100);
    document.getElementById('val-filter').textContent = fVal;
    document.getElementById('meter-filter').style.width = fVal + '%';
    const kd = normX * 270;
    const kr = -135 + normX * 270;
    const kf = document.getElementById('knob-filter');
    kf.style.setProperty('--knob-deg', kd + 'deg');
    kf.style.setProperty('--needle-rot', kr + 'deg');
    knobState['knob-filter'] = kd;
  }
});
window.addEventListener('mouseup', () => { dragNode = null; });

/* ===== Camera ===== */
const camBtn = document.getElementById('cam-btn');
const webcam = document.getElementById('webcam');
const camDot = document.getElementById('cam-status-dot');
const camText = document.getElementById('cam-status-text');

camBtn.addEventListener('click', async () => {
  try {
    const stream = await navigator.mediaDevices.getUserMedia({video:{facingMode:'user'}, audio:false});
    webcam.srcObject = stream;
    webcam.classList.add('active');
    camDot.classList.add('live');
    camText.textContent = 'CAMERA LIVE';
    camBtn.textContent = '⦿ Camera Active';
    camBtn.style.borderColor = 'var(--accent-g)';
    camBtn.style.color = 'var(--accent-g)';
    camBtn.style.background = 'rgba(52,211,153,0.1)';
    initAudio();
    startHandTracking();
  } catch(err){
    camText.textContent = 'CAMERA ERROR';
    camBtn.textContent = '✕ Permission Denied';
  }
});

/* ===== Simulated Hand Tracking (runs even without camera for demo) ===== */
let handTrackInterval = null;
function startHandTracking(){
  // When camera on, animate nodes naturally reacting to "hand movement"
  // In full implementation, MediaPipe would drive these
}

/* ===== Laser Canvas ===== */
const laserCanvas = document.getElementById('laser-canvas');
const lCtx = laserCanvas.getContext('2d');

function resizeLaser(){
  const s = document.getElementById('center-stage');
  laserCanvas.width = s.clientWidth;
  laserCanvas.height = s.clientHeight;
}
resizeLaser();
window.addEventListener('resize', resizeLaser);

// Animated particles
const particles = [];
for(let i = 0; i < 60; i++){
  particles.push({
    x: Math.random(),
    y: Math.random(),
    vx: (Math.random()-0.5)*0.0008,
    vy: (Math.random()-0.5)*0.0008,
    r: Math.random()*1.5+0.3,
    color: ['#a78bfa','#f472b6','#34d399','#fbbf24'][Math.floor(Math.random()*4)],
    alpha: Math.random()*0.5+0.1
  });
}

function drawLaser(){
  const W = laserCanvas.width, H = laserCanvas.height;
  lCtx.clearRect(0,0,W,H);

  // Grid lines
  lCtx.strokeStyle = 'rgba(255,255,255,0.02)';
  lCtx.lineWidth = 0.5;
  for(let x=0; x<W; x+=40){ lCtx.beginPath(); lCtx.moveTo(x,0); lCtx.lineTo(x,H); lCtx.stroke(); }
  for(let y=0; y<H; y+=40){ lCtx.beginPath(); lCtx.moveTo(0,y); lCtx.lineTo(W,y); lCtx.stroke(); }

  // Update & draw particles
  particles.forEach(p => {
    p.x += p.vx; p.y += p.vy;
    if(p.x<0) p.x=1; if(p.x>1) p.x=0;
    if(p.y<0) p.y=1; if(p.y>1) p.y=0;
    lCtx.beginPath();
    lCtx.arc(p.x*W, p.y*H, p.r, 0, Math.PI*2);
    lCtx.fillStyle = p.color;
    lCtx.globalAlpha = p.alpha;
    lCtx.fill();
  });
  lCtx.globalAlpha = 1;

  // Connect nearby particles
  particles.forEach((a,i) => {
    particles.slice(i+1).forEach(b => {
      const dx=(a.x-b.x)*W, dy=(a.y-b.y)*H;
      const dist=Math.sqrt(dx*dx+dy*dy);
      if(dist < 80){
        lCtx.beginPath();
        lCtx.moveTo(a.x*W, a.y*H);
        lCtx.lineTo(b.x*W, b.y*H);
        lCtx.strokeStyle = a.color;
        lCtx.globalAlpha = (1-dist/80)*0.15;
        lCtx.lineWidth = 0.5;
        lCtx.stroke();
      }
    });
  });
  lCtx.globalAlpha = 1;

  // Draw laser beams from hand nodes
  const lh = document.getElementById('left-hand');
  const rh = document.getElementById('right-hand');
  const stage = document.getElementById('center-stage');
  const sr = stage.getBoundingClientRect();

  function nodeCenter(el){
    const r = el.getBoundingClientRect();
    return {x: r.left + r.width/2 - sr.left, y: r.top + r.height/2 - sr.top};
  }

  const lc = nodeCenter(lh), rc = nodeCenter(rh);

  // Beam between nodes
  const grad = lCtx.createLinearGradient(lc.x,lc.y,rc.x,rc.y);
  grad.addColorStop(0,'rgba(167,139,250,0.6)');
  grad.addColorStop(0.5,'rgba(255,255,255,0.3)');
  grad.addColorStop(1,'rgba(244,114,182,0.6)');
  lCtx.beginPath();
  lCtx.moveTo(lc.x,lc.y); lCtx.lineTo(rc.x,rc.y);
  lCtx.strokeStyle = grad;
  lCtx.lineWidth = 1;
  lCtx.setLineDash([6,10]);
  lCtx.stroke();
  lCtx.setLineDash([]);

  // Rays from each node to corners
  [[0,0],[W,0],[0,H],[W,H]].forEach(([cx,cy]) => {
    [lc,rc].forEach((nc, ni) => {
      lCtx.beginPath();
      lCtx.moveTo(nc.x,nc.y);
      lCtx.lineTo(cx,cy);
      lCtx.strokeStyle = ni===0?'rgba(167,139,250,0.04)':'rgba(244,114,182,0.04)';
      lCtx.lineWidth = 0.5;
      lCtx.stroke();
    });
  });

  requestAnimationFrame(drawLaser);
}
drawLaser();

/* ===== Waveform Canvas ===== */
const wfCanvas = document.getElementById('waveform-canvas');
const wCtx = wfCanvas.getContext('2d');
const wfBuffer = new Float32Array(256);
let wfT = 0;

function resizeWF(){
  wfCanvas.width = wfCanvas.offsetWidth;
  wfCanvas.height = 80;
}
resizeWF();
window.addEventListener('resize', resizeWF);

function drawWaveform(){
  const W = wfCanvas.width, H = wfCanvas.height;
  wCtx.clearRect(0,0,W,H);
  wfT += 0.03;

  if(analyserNode && playing){
    const data = new Float32Array(analyserNode.fftSize);
    analyserNode.getFloatTimeDomainData(data);
    const step = Math.floor(data.length / W);
    wCtx.beginPath();
    wCtx.moveTo(0, H/2);
    for(let i=0; i<W; i++){
      const v = data[i*step] || 0;
      wCtx.lineTo(i, H/2 + v * H * 0.4);
    }
    wCtx.strokeStyle = 'rgba(167,139,250,0.7)';
    wCtx.lineWidth = 1.5;
    wCtx.stroke();
  } else {
    // Idle sine demo
    wCtx.beginPath();
    for(let i=0; i<=W; i++){
      const v = Math.sin(i/W*Math.PI*6 + wfT) * 0.3 + Math.sin(i/W*Math.PI*10 + wfT*1.3)*0.15;
      wCtx.lineTo(i, H/2 + v*H*0.5);
    }
    wCtx.strokeStyle = 'rgba(167,139,250,0.5)';
    wCtx.lineWidth = 1.5;
    wCtx.stroke();
  }

  requestAnimationFrame(drawWaveform);
}
drawWaveform();

/* ===== Frequency Spectrum ===== */
const freqCanvas = document.getElementById('freq-canvas');
const fCtx = freqCanvas.getContext('2d');
let freqT = 0;

function resizeFreq(){
  freqCanvas.width = freqCanvas.offsetWidth;
  freqCanvas.height = 100;
}
resizeFreq();
window.addEventListener('resize', resizeFreq);

function drawFreq(){
  const W = freqCanvas.width, H = freqCanvas.height;
  fCtx.clearRect(0,0,W,H);
  freqT += 0.02;

  const bars = 32;
  const bw = W/bars - 1;

  if(analyserNode && playing){
    const data = new Uint8Array(analyserNode.frequencyBinCount);
    analyserNode.getByteFrequencyData(data);
    const step = Math.floor(data.length / bars);
    for(let i=0; i<bars; i++){
      const v = data[i*step] / 255;
      const bh = v * (H-4);
      const hue = 260 + (i/bars)*60;
      fCtx.fillStyle = `hsla(${hue},70%,65%,0.85)`;
      fCtx.beginPath();
      fCtx.roundRect(i*(bw+1), H-bh, bw, bh, 2);
      fCtx.fill();
    }
  } else {
    for(let i=0; i<bars; i++){
      const v = (Math.sin(i/bars*Math.PI*2 + freqT)*0.3+0.5) * (Math.sin(freqT*0.7+i*0.4)*0.15+0.3);
      const bh = Math.max(3, v * (H-4));
      const hue = 260 + (i/bars)*60;
      fCtx.fillStyle = `hsla(${hue},60%,60%,0.7)`;
      fCtx.beginPath();
      fCtx.roundRect(i*(bw+1), H-bh, bw, bh, 2);
      fCtx.fill();
    }
  }
  requestAnimationFrame(drawFreq);
}
drawFreq();

/* ===== Transport ===== */
const tracks = [
  {name:'Softly — Demo', artist:'Air-Mixer Demo', dur:'3:42', durs:222},
  {name:'Midnight Filter', artist:'Frequency Lab', dur:'4:15', durs:255},
  {name:'Bassline Push', artist:'Karan A. / Remix', dur:'3:58', durs:238},
  {name:'Tum Hi Ho (Air Edit)', artist:'Arijit S. / Spatial', dur:'5:01', durs:301}
];
let currentTrack = 0, elapsedS = 0;
let progInterval = null;

function fmt(s){ return Math.floor(s/60)+':'+(s%60<10?'0':'')+Math.floor(s%60); }

function selectTrack(idx){
  currentTrack = idx;
  elapsedS = 0;
  const t = tracks[idx];
  document.getElementById('track-name').textContent = t.name;
  document.getElementById('artist-name').textContent = t.artist.toUpperCase() + ' / SPATIAL DECK';
  document.getElementById('time-display').textContent = '0:00 / ' + t.dur;
  document.querySelectorAll('.track-item').forEach((el,i) => el.classList.toggle('active', i===idx));
  updateProgress();
}

document.querySelectorAll('.track-item').forEach((el,i) => {
  el.addEventListener('click', () => { selectTrack(i); if(!playing) togglePlay(); });
});

function updateProgress(){
  const t = tracks[currentTrack];
  const pct = Math.min(100, (elapsedS/t.durs)*100);
  document.getElementById('progress-fill').style.width = pct + '%';
  document.getElementById('progress-track').style.setProperty('--prog', pct + '%');
  document.getElementById('time-display').textContent = fmt(elapsedS) + ' / ' + t.dur;
}

function togglePlay(){
  initAudio();
  playing = !playing;
  document.getElementById('btn-play').textContent = playing ? '⏸' : '▶';
  if(playing){
    progInterval = setInterval(() => {
      elapsedS++;
      if(elapsedS >= tracks[currentTrack].durs){
        elapsedS = 0;
        currentTrack = (currentTrack+1)%tracks.length;
        selectTrack(currentTrack);
      }
      updateProgress();
    }, 1000);
  } else {
    clearInterval(progInterval);
  }
}

document.getElementById('btn-play').addEventListener('click', togglePlay);
document.getElementById('btn-next').addEventListener('click', () => { selectTrack((currentTrack+1)%tracks.length); });
document.getElementById('btn-prev').addEventListener('click', () => { selectTrack((currentTrack-1+tracks.length)%tracks.length); });
document.getElementById('progress-track').addEventListener('click', e => {
  const r = e.currentTarget.getBoundingClientRect();
  const pct = (e.clientX - r.left) / r.width;
  elapsedS = Math.floor(pct * tracks[currentTrack].durs);
  updateProgress();
});

/* Auto-animate meter-vol with idle movement */
setInterval(() => {
  if(playing && !dragNode){
    const cur = parseFloat(document.getElementById('meter-vol').style.width)||75;
    const jitter = cur + (Math.random()-0.5)*4;
    document.getElementById('meter-vol').style.width = Math.max(10,Math.min(95,jitter)) + '%';
  }
}, 150);
</script>
</body>
</html>
