
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>for you —To 赵子豪的孩子们</title>
<style>
  * { margin: 0; padding: 0; box-sizing: border-box; }
  html, body {
    width: 100%; height: 100%;
    background: #090616;
    overflow: hidden;
    font-family: "Songti SC", "SimSun", "Microsoft YaHei", serif;
    user-select: none;
    -webkit-tap-highlight-color: transparent;
  }
  #stage {
    position: relative;
    width: 100vw; height: 100vh;
    overflow: hidden;
  }
  canvas {
    display: block;
    width: 100%; height: 100%;
    touch-action: none;
  }
  #coverUI {
    position: absolute;
    inset: 0;
    pointer-events: none;
    transition: opacity 0.6s ease;
  }
  #coverUI.hidden { opacity: 0; }
  .top-group {
    position: absolute;
    top: 10vh; left: 0; right: 0;
    text-align: center;
    color: #f7ead0;
  }
  .title {
    font-family: "Brush Script MT", "Georgia", cursive;
    font-size: clamp(32px, 6.5vh, 68px);
    color: #f9eed3;
    text-shadow: 0 0 18px rgba(255, 225, 170, 0.65);
    letter-spacing: 2px;
    line-height: 1.15;
  }
  .subtitle {
    margin-top: 8px;
    font-size: clamp(14px, 2.2vh, 22px);
    letter-spacing: 2px;
    color: #e2d3f0;
    text-shadow: 0 0 10px rgba(210, 180, 255, 0.4);
  }
  .bottom-group {
    position: absolute;
    bottom: 9vh; left: 0; right: 0;
    display: flex;
    flex-direction: column;
    align-items: center;
    text-align: center;
  }
  .prompt {
    font-size: clamp(14px, 2.2vh, 22px);
    color: #e6d9f2;
    letter-spacing: 2px;
    text-shadow: 0 2px 10px rgba(0,0,0,0.6);
  }
  #openBtn {
    margin-top: 18px;
    padding: 11px 34px;
    border-radius: 999px;
    border: 1px solid rgba(255, 235, 200, 0.55);
    background: rgba(45, 30, 68, 0.55);
    color: #fff4df;
    font-size: clamp(14px, 2vh, 19px);
    letter-spacing: 2px;
    cursor: pointer;
    pointer-events: auto;
    backdrop-filter: blur(6px);
    box-shadow: 0 0 20px rgba(180, 140, 255, 0.25);
    transition: all 0.25s ease;
  }
  #openBtn:active { transform: scale(0.95); }

  #cloudUI {
    position: absolute;
    top: 3.2vh; right: 3vw;
    display: flex;
    align-items: center;
    gap: 10px;
    padding: 7px 14px;
    border-radius: 999px;
    background: rgba(18, 12, 36, 0.68);
    border: 1px solid rgba(210, 180, 255, 0.28);
    color: #d9c9f2;
    font-size: 13px;
    letter-spacing: 1px;
    backdrop-filter: blur(8px);
    opacity: 0;
    pointer-events: none;
    transition: opacity 0.5s ease;
    z-index: 10;
  }
  #cloudUI.show {
    opacity: 1;
    pointer-events: auto;
  }
  #cloudUI .dot {
    width: 7px; height: 7px;
    border-radius: 50%;
    background: #7df0c8;
    box-shadow: 0 0 8px #7df0c8;
  }
  #cloudUI button {
    background: rgba(255,255,255,0.1);
    border: 1px solid rgba(255,255,255,0.22);
    color: #fff;
    border-radius: 999px;
    padding: 3px 10px;
    font-size: 12px;
    cursor: pointer;
  }
  #cloudUI button:active { transform: scale(0.94); }

  #actionGroup {
    position: absolute;
    right: 4vw; bottom: 5vh;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 12px;
    z-index: 10;
  }
  #fireworkBtn {
    padding: 9px 18px;
    border-radius: 999px;
    border: 1px solid rgba(255, 200, 140, 0.65);
    background: rgba(75, 35, 85, 0.72);
    color: #ffe9c4;
    font-size: 13px;
    letter-spacing: 1px;
    cursor: pointer;
    opacity: 0;
    pointer-events: none;
    transition: all 0.4s ease;
    box-shadow: 0 0 16px rgba(255, 170, 120, 0.35);
  }
  #fireworkBtn.show {
    opacity: 1;
    pointer-events: auto;
  }
  #backBtn {
    width: 42px; height: 42px;
    border-radius: 50%;
    background: rgba(28, 16, 42, 0.78);
    border: 1px solid rgba(255, 210, 240, 0.35);
    color: #fff;
    display: flex; align-items: center; justify-content: center;
    font-size: 20px;
    cursor: pointer;
    opacity: 0;
    pointer-events: none;
    transition: opacity 0.5s ease;
  }
  #backBtn.show {
    opacity: 1;
    pointer-events: auto;
  }
</style>
</head>
<body>
<div id="stage">
  <canvas id="canvas"></canvas>

  <div id="coverUI">
    <div class="top-group">
      <div class="title">for you</div>
      <div class="subtitle">—To 赵子豪的孩子们</div>
    </div>
    <div class="bottom-group">
      <div class="prompt">是否要收下这份新年礼物？</div>
      <button id="openBtn">✦ 轻触启封</button>
    </div>
  </div>

  <div id="cloudUI">
    <span class="dot"></span>
    <span>拖动旋转 · 点击词放大</span>
    <button id="resetViewBtn">回正</button>
  </div>

  <div id="actionGroup">
    <button id="fireworkBtn">🎆 燃放烟花</button>
    <div id="backBtn">‹</div>
  </div>
</div>
  <script>
const canvas = document.getElementById('canvas');
const ctx = canvas.getContext('2d');
const coverUI = document.getElementById('coverUI');
const openBtn = document.getElementById('openBtn');
const backBtn = document.getElementById('backBtn');
const cloudUI = document.getElementById('cloudUI');
const resetViewBtn = document.getElementById('resetViewBtn');
const fireworkBtn = document.getElementById('fireworkBtn');

let W = 0, H = 0, DPR = 1;
let stage = 1;
let stageStartTime = performance.now();

function resize() {
  W = document.documentElement.clientWidth || window.innerWidth;
  H = document.documentElement.clientHeight || window.innerHeight;
  DPR = Math.min(window.devicePixelRatio || 1, 2);
  canvas.width = Math.round(W * DPR);
  canvas.height = Math.round(H * DPR);
  ctx.setTransform(DPR, 0, 0, DPR, 0, 0);
  generateStars();
  if (stage >= 3 && stage <= 4) {
    initHeartTextCloud();
  }
  if (typeof ensureFireworkLayer === 'function' && stage >= 6) {
    ensureFireworkLayer();
  }
}
window.addEventListener('resize', resize);

/* ==================== 星空背景与信封 ==================== */
const stars = [];
function generateStars() {
  stars.length = 0;
  const count = Math.floor((W * H) / 6000);
  for (let i = 0; i < count; i++) {
    stars.push({
      x: Math.random() * W,
      y: Math.random() * H,
      r: Math.random() * 1.5 + 0.35,
      alpha: Math.random() * 0.72 + 0.22,
      speed: Math.random() * 1.5 + 0.5
    });
  }
}

function drawNebulaBackground(t) {
  const g = ctx.createRadialGradient(W * 0.5, H * 0.48, 30, W * 0.5, H * 0.5, Math.max(W, H) * 0.8);
  g.addColorStop(0, '#2c1954');
  g.addColorStop(0.45, '#150e32');
  g.addColorStop(1, '#080514');
  ctx.fillStyle = g;
  ctx.fillRect(0, 0, W, H);

  ctx.save();
  ctx.globalAlpha = 0.34;
  const neb = ctx.createRadialGradient(W * 0.72, H * 0.42, 20, W * 0.65, H * 0.48, W * 0.55);
  neb.addColorStop(0, '#7d4dd0');
  neb.addColorStop(0.5, '#3a2078');
  neb.addColorStop(1, 'transparent');
  ctx.fillStyle = neb;
  ctx.fillRect(0, 0, W, H);
  ctx.restore();

  for (const s of stars) {
    const twinkle = 0.5 + 0.5 * Math.sin(t * 0.002 * s.speed + s.x);
    ctx.fillStyle = `rgba(228, 218, 255, ${s.alpha * twinkle})`;
    ctx.beginPath();
    ctx.arc(s.x, s.y, s.r, 0, Math.PI * 2);
    ctx.fill();
  }
}

function getEnvelopeWidth() {
  return Math.min(W * 0.68, H * 0.44);
}

function drawEnvelope(cx, cy, scale, alpha = 1) {
  ctx.save();
  ctx.translate(cx, cy);
  ctx.scale(scale, scale);
  ctx.globalAlpha = alpha;

  ctx.strokeStyle = 'rgba(255, 220, 190, 0.28)';
  ctx.lineWidth = 1.5 / Math.max(scale, 0.3);
  ctx.beginPath();
  ctx.ellipse(0, 0, 98, 54, -0.2, 0, Math.PI * 2);
  ctx.stroke();

  ctx.shadowColor = 'rgba(255, 190, 140, 0.7)';
  ctx.shadowBlur = 24 / Math.max(scale, 0.3);

  const w = 148, h = 102;
  const grad = ctx.createLinearGradient(-w/2, -h/2, w/2, h/2);
  grad.addColorStop(0, '#fff4dc');
  grad.addColorStop(0.55, '#f6dfba');
  grad.addColorStop(1, '#e4c493');
  ctx.fillStyle = grad;

  const r = 10;
  ctx.beginPath();
  ctx.moveTo(-w/2 + r, -h/2);
  ctx.lineTo(w/2 - r, -h/2);
  ctx.quadraticCurveTo(w/2, -h/2, w/2, -h/2 + r);
  ctx.lineTo(w/2, h/2 - r);
  ctx.quadraticCurveTo(w/2, h/2, w/2 - r, h/2);
  ctx.lineTo(-w/2 + r, h/2);
  ctx.quadraticCurveTo(-w/2, h/2, -w/2, h/2 - r);
  ctx.lineTo(-w/2, -h/2 + r);
  ctx.quadraticCurveTo(-w/2, -h/2, -w/2 + r, -h/2);
  ctx.closePath();
  ctx.fill();
  ctx.shadowBlur = 0;

  ctx.strokeStyle = 'rgba(195, 155, 105, 0.48)';
  ctx.lineWidth = 1.4;
  ctx.beginPath();
  ctx.moveTo(-w/2, -h/2 + 6);
  ctx.lineTo(0, 10);
  ctx.lineTo(w/2, -h/2 + 6);
  ctx.stroke();

  ctx.beginPath();
  ctx.moveTo(-w/2 + 4, h/2 - 4);
  ctx.lineTo(-22, 6);
  ctx.moveTo(w/2 - 4, h/2 - 4);
  ctx.lineTo(22, 6);
  ctx.stroke();

  ctx.beginPath();
  ctx.arc(0, 8, 21, 0, Math.PI * 2);
  const sealGrad = ctx.createRadialGradient(-4, 3, 2, 0, 8, 22);
  sealGrad.addColorStop(0, '#e3564c');
  sealGrad.addColorStop(1, '#a32622');
  ctx.fillStyle = sealGrad;
  ctx.shadowColor = 'rgba(255, 90, 80, 0.6)';
  ctx.shadowBlur = 10;
  ctx.fill();
  ctx.shadowBlur = 0;

  ctx.fillStyle = '#fff2e6';
  ctx.beginPath();
  const hs = 7;
  ctx.moveTo(0, 8 + hs * 0.75);
  ctx.bezierCurveTo(-hs * 1.4, 8, -hs * 1.1, 8 - hs, 0, 8 - hs * 0.35);
  ctx.bezierCurveTo(hs * 1.1, 8 - hs, hs * 1.4, 8, 0, 8 + hs * 0.75);
  ctx.fill();

  ctx.restore();
}

/* ==================== 启封粒子消散 ==================== */
const burstParticles = [];

function spawnOpenParticles(cx, cy) {
  const envW = getEnvelopeWidth();
  for (let i = 0; i < 170; i++) {
    const angle = Math.random() * Math.PI * 2;
    const speed = Math.random() * 5.5 + 1.2;
    const isHeart = Math.random() < 0.35;
    burstParticles.push({
      x: cx + (Math.random() - 0.5) * envW * 0.85,
      y: cy + (Math.random() - 0.5) * envW * 0.6,
      vx: Math.cos(angle) * speed * 0.75,
      vy: Math.sin(angle) * speed - 1.8,
      size: Math.random() * 5 + 2,
      alpha: 1,
      decay: Math.random() * 0.016 + 0.01,
      color: ['#fff5d6', '#ffb8d0', '#ff7fa8', '#e4c8ff'][Math.floor(Math.random() * 4)],
      isHeart
    });
  }
}

function drawOpenParticles() {
  for (let i = burstParticles.length - 1; i >= 0; i--) {
    const p = burstParticles[i];
    p.x += p.vx;
    p.y += p.vy;
    p.vy -= 0.04;
    p.alpha -= p.decay;
    if (p.alpha <= 0) {
      burstParticles.splice(i, 1);
      continue;
    }
    ctx.save();
    ctx.globalAlpha = p.alpha;
    ctx.fillStyle = p.color;
    if (p.isHeart) {
      ctx.translate(p.x, p.y);
      const s = p.size * 0.9;
      ctx.beginPath();
      ctx.moveTo(0, s * 0.7);
      ctx.bezierCurveTo(-s * 1.4, 0, -s * 1.1, -s, 0, -s * 0.3);
      ctx.bezierCurveTo(s * 1.1, -s, s * 1.4, 0, 0, s * 0.7);
      ctx.fill();
    } else {
      ctx.beginPath();
      ctx.arc(p.x, p.y, p.size * 0.6, 0, Math.PI * 2);
      ctx.fill();
    }
    ctx.restore();
  }
}
    /* ==================== 粉色樱花背景 + 边缘樱花散落 + 文字爱心 ==================== */
function heartPoint(tau, scale = 1, ratio = 1) {
  const t = Math.PI + tau;
  const x = 16 * Math.pow(Math.sin(t), 3);
  const y = -(13 * Math.cos(t) - 5 * Math.cos(2 * t) - 2 * Math.cos(3 * t) - Math.cos(4 * t));
  const centerY = 2.2;
  return {
    x: x * scale * ratio,
    y: (centerY + (y - centerY) * ratio) * scale
  };
}

const mainBlessings = [
  '平安喜乐', '岁岁常欢愉', '前程似锦', '所求皆如愿',
  '新年快乐呀', '未来可期', '一切都将变好的', '别熬夜',
  '好好爱自己', '奔赴下一场山海', '所行化坦途', '保持微笑呀',
  '万象更新', '想成真', '万事顺意', '跨年快乐'
];

const subBlessings = [
  '期待初见', '好好爱自己', '万事顺意', '兜里有拿铁',
  '愿你所求皆如愿', '保持梦想成真', '多喜乐长安宁', '万事尽可期',
  '奔向下一场山海', '烟火向星辰', '所愿皆成真', '跨年快乐',
  '平安喜乐', '愿你眼里有光', '心中有爱', '暴富暴美',
  '顺遂无忧', '岁岁平安', '年年有余', '未来可期'
];

let textNodes = [];
let sakuraPetals = [];
let heartScale = 1;
let penScale = 1;
let lastPetalSpawn = 0;

function initHeartTextCloud() {
  textNodes = [];
  sakuraPetals = [];
  const targetW = Math.min(W * 0.78, H * 0.62);
  heartScale = targetW / 32;
  penScale = Math.max(0.38, Math.min(0.85, targetW / 380));

  const layers = 7;
  let mainIndex = 0;

  for (let layer = 0; layer < layers; layer++) {
    const ratio = 0.58 + (layer / (layers - 1)) * 0.42;
    let tau = (layer * 0.18) % (Math.PI * 2);

    while (tau < Math.PI * 2 + (layer * 0.18)) {
      const curTau = tau % (Math.PI * 2);
      const pt = heartPoint(curTau, 1, ratio);
      const pt2 = heartPoint((curTau + 0.05) % (Math.PI * 2), 1, ratio);
      const dsPerRad = Math.hypot((pt2.x - pt.x) * heartScale, (pt2.y - pt.y) * heartScale) / 0.05;
      if (dsPerRad < 1) break;

      const isMain = (layer === 2 || layer === 3 || layer === 4) && (Math.random() < 0.42);
      let text, fontSize, weight, color, alpha;

      if (isMain) {
        text = mainBlessings[mainIndex % mainBlessings.length];
        mainIndex++;
        fontSize = Math.max(10, heartScale * (0.95 + Math.random() * 0.25));
        weight = 'bold';
        color = ['#c82364', '#d43576', '#bd1e5a', '#e04c8a'][mainIndex % 4];
        alpha = 0.95;
      } else {
        text = subBlessings[Math.floor(Math.random() * subBlessings.length)];
        fontSize = Math.max(7, heartScale * (0.58 + Math.random() * 0.32));
        weight = 'normal';
        color = ['#d95c8c', '#e57da5', '#c94c7e', '#f09bb9', '#d88f78'][Math.floor(Math.random() * 5)];
        alpha = 0.42 + Math.random() * 0.4;
      }

      const textW = text.length * fontSize;
      const dArc = textW * (isMain ? 0.72 : 0.62);
      const dTau = dArc / dsPerRad;

      const pos = heartPoint(curTau, heartScale, ratio);
      textNodes.push({
        tau: curTau,
        x: pos.x + (Math.random() - 0.5) * heartScale * 0.3,
        y: pos.y + (Math.random() - 0.5) * heartScale * 0.3,
        text, fontSize, weight, color, alpha
      });

      tau += Math.max(dTau, 0.045);
    }
  }
  textNodes.sort((a, b) => a.tau - b.tau);

  const cx = W / 2, cy = H * 0.5;
  for (let i = 0; i < 36; i++) {
    const tau = (i / 36) * Math.PI * 2;
    const pt = heartPoint(tau, heartScale, 0.96 + Math.random() * 0.14);
    spawnSakuraPetal(cx + pt.x, cy + pt.y, true);
  }
}

function spawnSakuraPetal(x, y, initial = false) {
  const angle = Math.random() * Math.PI * 2;
  const drift = heartScale * (0.18 + Math.random() * 0.35);
  sakuraPetals.push({
    x: x + (Math.random() - 0.5) * heartScale * 0.5,
    y: y + (Math.random() - 0.5) * heartScale * 0.5,
    vx: Math.cos(angle) * drift * (initial ? 0.15 : 0.55),
    vy: Math.sin(angle) * drift * 0.35 + (initial ? 0.15 : 0.65),
    size: Math.max(4.5, heartScale * (0.22 + Math.random() * 0.24)),
    rot: Math.random() * Math.PI * 2,
    vrot: (Math.random() - 0.5) * 0.04,
    alpha: initial ? (0.65 + Math.random() * 0.3) : 0.9,
    decay: 0.0035 + Math.random() * 0.004,
    swayPhase: Math.random() * Math.PI * 2,
    color: Math.random() < 0.45 ? '#fff4f8' : (Math.random() < 0.7 ? '#ffd2e4' : '#f79abb')
  });
}

function drawFivePetalFlower(x, y, r, rot, alpha, color) {
  ctx.save();
  ctx.translate(x, y);
  ctx.rotate(rot);
  ctx.globalAlpha = alpha;
  ctx.fillStyle = color;
  for (let i = 0; i < 5; i++) {
    ctx.save();
    ctx.rotate((i * Math.PI * 2) / 5);
    ctx.beginPath();
    ctx.moveTo(0, 0);
    ctx.bezierCurveTo(-r * 0.55, -r * 0.45, -r * 0.42, -r * 1.15, 0, -r * 1.05);
    ctx.bezierCurveTo(r * 0.42, -r * 1.15, r * 0.55, -r * 0.45, 0, 0);
    ctx.fill();
    ctx.restore();
  }
  ctx.fillStyle = '#e85d94';
  ctx.beginPath();
  ctx.arc(0, 0, r * 0.22, 0, Math.PI * 2);
  ctx.fill();
  ctx.restore();
}

function updateAndDrawSakuraPetals(now, activeEdgeX, activeEdgeY, progress) {
  const cx = W / 2, cy = H * 0.5;

  if (now - lastPetalSpawn > 45 && sakuraPetals.length < 150) {
    lastPetalSpawn = now;
    if (stage === 3 && activeEdgeX !== undefined) {
      spawnSakuraPetal(activeEdgeX, activeEdgeY, false);
      const randTau = Math.random() * Math.max(0.1, progress * Math.PI * 2);
      const pt = heartPoint(randTau, heartScale, 0.95 + Math.random() * 0.16);
      spawnSakuraPetal(cx + pt.x, cy + pt.y, false);
    } else if (stage === 4) {
      const randTau = Math.random() * Math.PI * 2;
      const pt = heartPoint(randTau, heartScale, 0.92 + Math.random() * 0.2);
      spawnSakuraPetal(cx + pt.x, cy + pt.y, false);
      if (Math.random() < 0.35) {
        const pt2 = heartPoint((randTau + 1.3) % (Math.PI * 2), heartScale, 1.04);
        spawnSakuraPetal(cx + pt2.x, cy + pt2.y, false);
      }
    }
  }

  for (let i = sakuraPetals.length - 1; i >= 0; i--) {
    const p = sakuraPetals[i];
    p.swayPhase += 0.04;
    p.x += p.vx + Math.sin(p.swayPhase) * 0.55;
    p.y += p.vy;
    p.vy += 0.008;
    p.rot += p.vrot;
    p.alpha -= p.decay;

    if (p.alpha <= 0 || p.y > H + 30) {
      sakuraPetals.splice(i, 1);
      continue;
    }

    ctx.save();
    ctx.translate(p.x, p.y);
    ctx.rotate(p.rot);
    ctx.scale(1, 0.55 + 0.45 * Math.abs(Math.sin(p.swayPhase)));
    ctx.globalAlpha = p.alpha;
    ctx.fillStyle = p.color;

    const s = p.size;
    ctx.beginPath();
    ctx.moveTo(0, s * 0.8);
    ctx.bezierCurveTo(-s * 0.95, s * 0.3, -s * 0.85, -s * 0.75, -s * 0.22, -s * 0.5);
    ctx.lineTo(0, -s * 0.18);
    ctx.lineTo(s * 0.22, -s * 0.5);
    ctx.bezierCurveTo(s * 0.85, -s * 0.75, s * 0.95, s * 0.3, 0, s * 0.8);
    ctx.fill();
    ctx.restore();
  }
}

function drawSakuraBackground() {
  const g = ctx.createRadialGradient(W * 0.45, H * 0.48, 30, W * 0.5, H * 0.5, Math.max(W, H) * 0.8);
  g.addColorStop(0, '#fffdf7');
  g.addColorStop(0.45, '#fceef2');
  g.addColorStop(0.8, '#f7d4e2');
  g.addColorStop(1, '#efb9cf');
  ctx.fillStyle = g;
  ctx.fillRect(0, 0, W, H);

  ctx.strokeStyle = 'rgba(180, 120, 145, 0.35)';
  ctx.lineWidth = 1;
  ctx.beginPath();
  ctx.moveTo(W * 0.36, H * 0.085);
  ctx.lineTo(W * 0.495, H * 0.085);
  ctx.moveTo(W * 0.505, H * 0.085);
  ctx.lineTo(W * 0.64, H * 0.085);
  ctx.stroke();

  const cScale = Math.min(W, H) / 660;
  drawCornerBlossoms(0, 0, cScale, 1, 1);
  drawCornerBlossoms(W, 0, cScale, -1, 1);
  drawCornerBlossoms(0, H, cScale, 1, -1);
  drawCornerBlossoms(W, H, cScale, -1, -1);
}

function drawCornerBlossoms(cx, cy, scale, sx, sy) {
  ctx.save();
  ctx.translate(cx, cy);
  ctx.scale(sx * scale, sy * scale);

  const g = ctx.createRadialGradient(45, 45, 5, 45, 45, 185);
  g.addColorStop(0, 'rgba(246, 165, 200, 0.55)');
  g.addColorStop(1, 'transparent');
  ctx.fillStyle = g;
  ctx.fillRect(-20, -20, 240, 240);

  ctx.strokeStyle = 'rgba(135, 78, 96, 0.62)';
  ctx.lineWidth = 2.4;
  ctx.beginPath();
  ctx.moveTo(6, 78);
  ctx.quadraticCurveTo(70, 55, 152, 10);
  ctx.moveTo(52, 56);
  ctx.quadraticCurveTo(88, 92, 124, 112);
  ctx.moveTo(92, 34);
  ctx.quadraticCurveTo(105, 18, 128, 20);
  ctx.stroke();

  const blossoms = [
    [42, 54, 9], [64, 40, 10], [86, 28, 9], [108, 18, 10],
    [132, 22, 8], [36, 72, 8], [74, 62, 9], [98, 78, 9],
    [122, 48, 8], [52, 32, 7], [112, 68, 8], [142, 12, 7],
    [66, 82, 8], [128, 96, 7]
  ];
  for (let i = 0; i < blossoms.length; i++) {
    const [bx, by, br] = blossoms[i];
    const color = i % 3 === 0 ? '#fff6fa' : (i % 3 === 1 ? '#ffe0ee' : '#ffd1e4');
    drawFivePetalFlower(bx, by, br, i * 0.7, 0.92, color);
  }
  ctx.restore();
}

function roundRect(x, y, w, h, r) {
  ctx.beginPath();
  ctx.moveTo(x + r, y);
  ctx.lineTo(x + w - r, y);
  ctx.quadraticCurveTo(x + w, y, x + w, y + r);
  ctx.lineTo(x + w, y + h - r);
  ctx.quadraticCurveTo(x + w, y + h, x + w - r, y + h);
  ctx.lineTo(x + r, y + h);
  ctx.quadraticCurveTo(x, y + h, x, y + h - r);
  ctx.lineTo(x, y + r);
  ctx.quadraticCurveTo(x, y, x + r, y);
  ctx.closePath();
}

function drawPen(x, y, angle, scale) {
  ctx.save();
  ctx.translate(x, y);
  ctx.rotate(angle);
  ctx.scale(scale, scale);

  const glow = ctx.createRadialGradient(0, 0, 1, 0, 0, 24);
  glow.addColorStop(0, 'rgba(255, 120, 175, 0.8)');
  glow.addColorStop(1, 'transparent');
  ctx.fillStyle = glow;
  ctx.beginPath();
  ctx.arc(0, 0, 24, 0, Math.PI * 2);
  ctx.fill();

  ctx.shadowColor = 'rgba(255, 110, 165, 0.5)';
  ctx.shadowBlur = 10;

  const bodyGrad = ctx.createLinearGradient(0, 0, 0, -78);
  bodyGrad.addColorStop(0, '#ff9ebd');
  bodyGrad.addColorStop(0.5, '#f76aa0');
  bodyGrad.addColorStop(1, '#d94b93');
  ctx.fillStyle = bodyGrad;
  roundRect(-9, -74, 18, 56, 8);
  ctx.fill();

  ctx.fillStyle = '#f9a8c9';
  roundRect(-9, -88, 18, 16, 7);
  ctx.fill();

  ctx.fillStyle = '#ffd7b5';
  ctx.beginPath();
  ctx.moveTo(-8, -18);
  ctx.lineTo(8, -18);
  ctx.lineTo(0, 0);
  ctx.closePath();
  ctx.fill();

  ctx.fillStyle = '#c72c68';
  ctx.beginPath();
  ctx.moveTo(-3.5, -7);
  ctx.lineTo(3.5, -7);
  ctx.lineTo(0, 0);
  ctx.closePath();
  ctx.fill();

  ctx.fillStyle = '#fff';
  ctx.beginPath();
  ctx.arc(0, -46, 2.5, 0, Math.PI * 2);
  ctx.fill();
  ctx.restore();
}

/* ==================== 爱心爆裂过渡到 3D 词云 ==================== */
let explodeParticles = [];
let heartExploded = false;
let cloudTransitionStart = 0;

function triggerHeartExplosion() {
  if (heartExploded) return;
  heartExploded = true;
  const cx = W / 2;
  const cy = H * 0.5;
  const minDim = Math.min(W, H);
  const speedUnit = Math.max(0.45, minDim / 850);

  for (const node of textNodes) {
    const x = cx + node.x;
    const y = cy + node.y;
    const dx = x - cx;
    const dy = y - cy;
    const dist = Math.hypot(dx, dy) || 1;
    const baseSpeed = (Math.random() * 7 + 4) * (0.65 + dist / (minDim * 0.25)) * speedUnit;

    explodeParticles.push({
      x, y,
      vx: (dx / dist) * baseSpeed + (Math.random() - 0.5) * 3,
      vy: (dy / dist) * baseSpeed + (Math.random() - 0.5) * 3,
      size: Math.max(1.5, node.fontSize * (Math.random() * 0.22 + 0.14)),
      alpha: 1,
      decay: Math.random() * 0.014 + 0.01,
      color: node.color,
      isHeart: Math.random() < 0.3
    });
  }

  for (const p of sakuraPetals) {
    explodeParticles.push({
      x: p.x, y: p.y,
      vx: (p.x - cx) * 0.05 + (Math.random() - 0.5) * 4,
      vy: (p.y - cy) * 0.05 - 1.5,
      size: p.size * 0.75,
      alpha: 0.95,
      decay: 0.016,
      color: p.color,
      isHeart: false
    });
  }

  for (let i = 0; i < 120; i++) {
    const a = Math.random() * Math.PI * 2;
    const sp = (Math.random() * 9 + 3) * speedUnit;
    const radius = Math.min(W * 0.78, H * 0.62) * 0.42;
    explodeParticles.push({
      x: cx + Math.cos(a) * Math.random() * radius,
      y: cy + Math.sin(a) * Math.random() * radius,
      vx: Math.cos(a) * sp,
      vy: Math.sin(a) * sp,
      size: Math.random() * 3.2 + 1.2,
      alpha: 1,
      decay: Math.random() * 0.016 + 0.012,
      color: ['#ff78a8', '#ffd6e6', '#fff1c9', '#e6d2ff'][i % 4],
      isHeart: true
    });
  }

  init3DCloud();
  cloudTransitionStart = performance.now();
  cloudUI.classList.add('show');
  fireworkBtn.classList.add('show');
}

function drawHeartScene(now) {
  drawSakuraBackground();
  const cx = W / 2;
  const cy = H * 0.5;

  ctx.save();
  ctx.globalAlpha = 0.18;
  ctx.strokeStyle = '#ff8cb8';
  ctx.lineWidth = Math.max(8, heartScale * 1.4);
  ctx.filter = 'blur(8px)';
  ctx.beginPath();
  for (let i = 0; i <= 80; i++) {
    const tau = (i / 80) * Math.PI * 2;
    const pt = heartPoint(tau, heartScale, 1.03);
    if (i === 0) ctx.moveTo(cx + pt.x, cy + pt.y);
    else ctx.lineTo(cx + pt.x, cy + pt.y);
  }
  ctx.closePath();
  ctx.stroke();
  ctx.restore();

  if (stage === 3) {
    const drawDuration = 4000;
    const progress = Math.min((now - stageStartTime) / drawDuration, 1);
    const maxTau = progress * Math.PI * 2;

    for (const node of textNodes) {
      if (node.tau > maxTau) continue;
      ctx.save();
      ctx.globalAlpha = node.alpha;
      ctx.fillStyle = node.color;
      ctx.font = `${node.weight} ${node.fontSize}px "Microsoft YaHei", "PingFang SC", sans-serif`;
      ctx.textAlign = 'center';
      ctx.textBaseline = 'middle';
      ctx.fillText(node.text, cx + node.x, cy + node.y);
      ctx.restore();
    }

    const pt = heartPoint(maxTau, heartScale, 0.85);
    updateAndDrawSakuraPetals(now, cx + pt.x, cy + pt.y, progress);

    if (progress < 1) {
      drawPen(cx + pt.x, cy + pt.y, -0.3, penScale);
    } else {
      stage = 4;
      stageStartTime = now;
      canvas.style.cursor = 'pointer';
    }
  } else if (stage === 4) {
    for (const node of textNodes) {
      ctx.save();
      ctx.globalAlpha = node.alpha;
      ctx.fillStyle = node.color;
      ctx.font = `${node.weight} ${node.fontSize}px "Microsoft YaHei", "PingFang SC", sans-serif`;
      ctx.textAlign = 'center';
      ctx.textBaseline = 'middle';
      ctx.fillText(node.text, cx + node.x, cy + node.y);
      ctx.restore();
    }
    updateAndDrawSakuraPetals(now);
  }
}
    /* ==================== 阶段5：3D可旋转星空祝福词云 ==================== */
const cloudPhrases = [
  '新岁启封', '万事皆胜意', '2027你好', '跨年快乐', '新年快乐呀',
  '前程似锦', '平安喜乐', '保持微笑呀', '保持好心情', '万象更新',
  '所行化坦途', '愿所有烦恼都消失', '暴富暴美', '多喜乐，长安宁',
  '早点休息', '别熬夜', '照顾好自己', '梦想成真', '好运连连',
  '岁岁常欢愉', '岁岁有今朝', '年年有今日', '所求皆如愿',
  '奔赴下一场山海', '一切都会变好的', '要相信自己奥', '烟火向星辰',
  '顺顺利利', '好好爱自己', '未来可期', '新岁启封', '万事皆胜意',
  '保持微笑呀', '愿所有烦恼都消失', '跨年快乐', '平安喜乐'
];

let cloudNodes = [];
let cloudYaw = 0, cloudPitch = 0;
let targetYaw = 0, targetPitch = 0;
let autoRotate = true;
let isDragging = false;
let dragMoved = 0;
let lastPointerX = 0, lastPointerY = 0;
let cloudVelocityYaw = 0, cloudVelocityPitch = 0;
let focusedNodeIndex = -1;
const cloudSparkles = [];

function init3DCloud() {
  cloudNodes = [];
  const minDim = Math.min(W, H);
  const baseRadius = Math.min(W * 0.52, H * 0.46);
  const count = cloudPhrases.length;

  for (let i = 0; i < count; i++) {
    const phi = Math.acos(1 - 2 * ((i + 0.5) / count));
    const theta = Math.PI * (1 + Math.sqrt(5)) * (i + 0.5);
    const r = baseRadius * (0.62 + Math.random() * 0.38);

    const x = r * Math.sin(phi) * Math.cos(theta);
    const y = r * Math.cos(phi) * 0.85;
    const z = r * Math.sin(phi) * Math.sin(theta);

    const text = cloudPhrases[i];
    const isBig = i < 8 || Math.random() < 0.32;
    const baseFont = Math.max(14, minDim * (isBig ? 0.036 : 0.024) * (0.85 + Math.random() * 0.35));

    const colorType = Math.random();
    let color;
    if (colorType < 0.38) color = '#f7e6c4';
    else if (colorType < 0.72) color = '#f3ecff';
    else color = '#f694be';

    cloudNodes.push({
      text, x, y, z,
      baseFont,
      fontSize: baseFont,
      targetScale: 1,
      currentScale: 1,
      color,
      alpha: 1,
      projX: 0, projY: 0, projScale: 1, projZ: 0
    });
  }

  cloudSparkles.length = 0;
  for (let i = 0; i < 70; i++) {
    cloudSparkles.push({
      x: (Math.random() - 0.5) * baseRadius * 2.1,
      y: (Math.random() - 0.5) * baseRadius * 2.0,
      z: (Math.random() - 0.5) * baseRadius * 2.1,
      size: Math.random() * 3.2 + 1.5,
      type: Math.random() < 0.45 ? 'heart' : 'star',
      phase: Math.random() * Math.PI * 2,
      color: Math.random() < 0.5 ? '#ff8ab8' : '#fff2cf'
    });
  }
}

function rotate3D(x, y, z, yaw, pitch) {
  const cosY = Math.cos(yaw), sinY = Math.sin(yaw);
  const x1 = x * cosY - z * sinY;
  const z1 = x * sinY + z * cosY;
  const cosX = Math.cos(pitch), sinX = Math.sin(pitch);
  const y2 = y * cosX - z1 * sinX;
  const z2 = y * sinX + z1 * cosX;
  return { x: x1, y: y2, z: z2 };
}

function draw3DCloudScene(now) {
  drawNebulaBackground(now);

  ctx.save();
  ctx.globalAlpha = 0.35;
  const neb2 = ctx.createRadialGradient(W * 0.3, H * 0.6, 20, W * 0.35, H * 0.55, W * 0.55);
  neb2.addColorStop(0, '#6a3bbd');
  neb2.addColorStop(1, 'transparent');
  ctx.fillStyle = neb2;
  ctx.fillRect(0, 0, W, H);
  ctx.restore();

  const elapsedTrans = now - cloudTransitionStart;
  if (elapsedTrans < 1100) {
    const fade = 1 - elapsedTrans / 1100;
    for (let i = explodeParticles.length - 1; i >= 0; i--) {
      const p = explodeParticles[i];
      p.x += p.vx;
      p.y += p.vy;
      p.vx *= 0.94;
      p.vy *= 0.94;
      p.alpha -= p.decay;
      if (p.alpha <= 0) {
        explodeParticles.splice(i, 1);
        continue;
      }
      ctx.save();
      ctx.globalAlpha = p.alpha * fade;
      ctx.fillStyle = p.color;
      ctx.beginPath();
      ctx.arc(p.x, p.y, p.size * 0.85, 0, Math.PI * 2);
      ctx.fill();
      ctx.restore();
    }
  }

  if (!isDragging) {
    if (autoRotate) targetYaw += 0.0022;
    targetYaw += cloudVelocityYaw;
    targetPitch += cloudVelocityPitch;
    cloudVelocityYaw *= 0.94;
    cloudVelocityPitch *= 0.94;
  }
  cloudYaw += (targetYaw - cloudYaw) * 0.12;
  cloudPitch += (targetPitch - cloudPitch) * 0.12;

  const cx = W / 2;
  const cy = H * 0.5;
  const fov = Math.min(W, H) * 0.95;
  const cameraZ = Math.min(W, H) * 0.85;

  const introProgress = Math.min(elapsedTrans / 950, 1);
  const introEase = 1 - Math.pow(1 - introProgress, 3);

  const renderList = [];
  for (let i = 0; i < cloudNodes.length; i++) {
    const n = cloudNodes[i];
    const expand = 0.15 + 0.85 * introEase;
    const rPt = rotate3D(n.x * expand, n.y * expand, n.z * expand, cloudYaw, cloudPitch);

    const depth = cameraZ + rPt.z;
    if (depth <= 40) continue;
    const persp = fov / depth;

    n.projX = cx + rPt.x * persp;
    n.projY = cy + rPt.y * persp;
    n.projScale = persp;
    n.projZ = rPt.z;

    n.targetScale = (i === focusedNodeIndex) ? 1.85 : 1.0;
    n.currentScale += (n.targetScale - n.currentScale) * 0.16;

    n.fontSize = n.baseFont * persp * n.currentScale * introEase;
    const zNorm = (rPt.z + Math.min(W, H) * 0.5) / Math.min(W, H);
    n.alpha = Math.max(0.32, Math.min(1, 0.68 + zNorm * 0.65)) * introEase;

    renderList.push(n);
  }

  renderList.sort((a, b) => a.projZ - b.projZ);

  for (const s of cloudSparkles) {
    const p = rotate3D(s.x * introEase, s.y * introEase, s.z * introEase, cloudYaw, cloudPitch);
    const depth = cameraZ + p.z;
    if (depth <= 40) continue;
    const persp = fov / depth;
    const sx = cx + p.x * persp;
    const sy = cy + p.y * persp;
    const pulse = 0.65 + 0.35 * Math.sin(now * 0.004 + s.phase);
    const sz = s.size * persp * pulse * introEase;

    ctx.save();
    ctx.globalAlpha = Math.max(0.2, Math.min(0.95, (p.z + 450) / 700)) * introEase;
    ctx.fillStyle = s.color;
    if (s.type === 'heart') {
      ctx.translate(sx, sy);
      ctx.beginPath();
      const hs = sz * 1.15;
      ctx.moveTo(0, hs * 0.7);
      ctx.bezierCurveTo(-hs * 1.4, 0, -hs * 1.1, -hs, 0, -hs * 0.3);
      ctx.bezierCurveTo(hs * 1.1, -hs, hs * 1.4, 0, 0, hs * 0.7);
      ctx.fill();
    } else {
      ctx.translate(sx, sy);
      ctx.beginPath();
      for (let k = 0; k < 8; k++) {
        const ang = (k * Math.PI) / 4;
        const rad = k % 2 === 0 ? sz * 1.5 : sz * 0.45;
        const px = Math.cos(ang) * rad;
        const py = Math.sin(ang) * rad;
        if (k === 0) ctx.moveTo(px, py);
        else ctx.lineTo(px, py);
      }
      ctx.closePath();
      ctx.fill();
    }
    ctx.restore();
  }

  for (const n of renderList) {
    if (n.fontSize < 5) continue;
    const isFocused = (cloudNodes.indexOf(n) === focusedNodeIndex);
    ctx.save();
    ctx.globalAlpha = Math.min(1, n.alpha + (isFocused ? 0.25 : 0));
    ctx.translate(n.projX, n.projY);

    if (isFocused) {
      const glowR = n.fontSize * n.text.length * 0.62;
      const g = ctx.createRadialGradient(0, 0, 2, 0, 0, Math.max(glowR, 60));
      g.addColorStop(0, 'rgba(255, 185, 220, 0.42)');
      g.addColorStop(1, 'transparent');
      ctx.fillStyle = g;
      ctx.beginPath();
      ctx.arc(0, 0, Math.max(glowR, 60), 0, Math.PI * 2);
      ctx.fill();
    }

    ctx.font = `${isFocused ? 'bold ' : ''}${n.fontSize}px "Microsoft YaHei", "PingFang SC", sans-serif`;
    ctx.textAlign = 'center';
    ctx.textBaseline = 'middle';

    if (isFocused) {
      ctx.shadowColor = 'rgba(255, 120, 180, 0.95)';
      ctx.shadowBlur = 22;
    } else {
      ctx.shadowColor = 'rgba(190, 140, 255, 0.55)';
      ctx.shadowBlur = 8;
    }

    ctx.fillStyle = n.color;
    ctx.fillText(n.text, 0, 0);
    ctx.restore();
  }
}

function hitTestCloudWord(px, py) {
  let bestIdx = -1;
  let bestDist = 32;

  for (let i = 0; i < cloudNodes.length; i++) {
    const n = cloudNodes[i];
    const dx = px - n.projX;
    const dy = py - n.projY;
    const w = Math.max(36, n.fontSize * n.text.length * 0.55);
    const h = Math.max(24, n.fontSize * 0.85);

    if (Math.abs(dx) <= w && Math.abs(dy) <= h) {
      const dist = Math.hypot(dx, dy);
      if (dist < bestDist + w * 0.25) {
        bestDist = dist;
        bestIdx = i;
      }
    }
  }
  return bestIdx;
}
    /* ==================== 阶段6：锐利低泛光低噪点全屏烟花 ==================== */
let fireworkLayer = null;
let fireworkCtx = null;
let fireworkBgCache = null;
let fireworkBgKey = '';
let fireworkSpriteCache = {};
let fireworkParticles = [];
let fireworkPool = [];
let fireworkRockets = [];
let fireworkStartTime = 0;
let nextFireworkSpawn = 0;
let fireworkLoopActive = false;
let lastFireworkFrame = 0;

const MAX_FIREWORK_PARTICLES = 860;
const FIREWORK_DPR_CAP = 2;

const FIREWORK_PALETTE = [
  '#ff4f94', '#ffc0df', '#ffffff',
  '#ffd15c', '#fff3c4', '#ff9955',
  '#9e6fff', '#e6d8ff', '#ff62e0',
  '#48f0d0', '#ccfff6', '#6fb0ff',
  '#ff4040', '#ffb399', '#ffe266'
];

function hexToRgba(hex, alpha) {
  const h = hex.replace('#', '');
  const full = h.length === 3 ? h.split('').map(c => c + c).join('') : h;
  const n = parseInt(full, 16);
  return `rgba(${(n >> 16) & 255},${(n >> 8) & 255},${n & 255},${alpha})`;
}

function getFireworkSprite(color, kind = 'glow') {
  const key = color + '_' + kind;
  if (fireworkSpriteCache[key]) return fireworkSpriteCache[key];

  const size = kind === 'star' ? 48 : 32;
  const half = size / 2;
  const c = document.createElement('canvas');
  c.width = c.height = size;
  const gctx = c.getContext('2d');

  const g = gctx.createRadialGradient(half, half, 0, half, half, half);
  if (kind === 'star') {
    g.addColorStop(0, 'rgba(255,255,255,1)');
    g.addColorStop(0.20, hexToRgba(color, 1));
    g.addColorStop(0.40, hexToRgba(color, 0.32));
    g.addColorStop(0.64, hexToRgba(color, 0.04));
    g.addColorStop(1, 'rgba(0,0,0,0)');
  } else {
    g.addColorStop(0, 'rgba(255,255,255,1)');
    g.addColorStop(0.28, hexToRgba(color, 0.98));
    g.addColorStop(0.50, hexToRgba(color, 0.24));
    g.addColorStop(0.74, hexToRgba(color, 0.03));
    g.addColorStop(1, 'rgba(0,0,0,0)');
  }
  gctx.fillStyle = g;
  gctx.fillRect(0, 0, size, size);

  if (kind === 'star') {
    gctx.globalCompositeOperation = 'lighter';
    gctx.strokeStyle = 'rgba(255,255,255,0.92)';
    gctx.lineWidth = 1.5;
    gctx.beginPath();
    gctx.moveTo(half, 5); gctx.lineTo(half, size - 5);
    gctx.moveTo(5, half); gctx.lineTo(size - 5, half);
    gctx.moveTo(half - 6, half - 6); gctx.lineTo(half + 6, half + 6);
    gctx.moveTo(half + 6, half - 6); gctx.lineTo(half - 6, half + 6);
    gctx.stroke();
  }

  fireworkSpriteCache[key] = c;
  return c;
}

function ensureFireworkLayer() {
  if (!fireworkLayer) fireworkLayer = document.createElement('canvas');
  const fwDpr = Math.min(DPR, FIREWORK_DPR_CAP);
  const tw = Math.max(1, Math.round(W * fwDpr));
  const th = Math.max(1, Math.round(H * fwDpr));

  if (fireworkLayer.width !== tw || fireworkLayer.height !== th || !fireworkCtx) {
    fireworkLayer.width = tw;
    fireworkLayer.height = th;
    fireworkCtx = fireworkLayer.getContext('2d');
    fireworkCtx.setTransform(fwDpr, 0, 0, fwDpr, 0, 0);
  }

  const key = `${W}x${H}x${fwDpr}`;
  if (key !== fireworkBgKey) {
    fireworkBgKey = key;
    fireworkBgCache = document.createElement('canvas');
    fireworkBgCache.width = tw;
    fireworkBgCache.height = th;
    const bctx = fireworkBgCache.getContext('2d');
    bctx.setTransform(fwDpr, 0, 0, fwDpr, 0, 0);

    const g = bctx.createRadialGradient(W * 0.5, H * 0.48, 30, W * 0.5, H * 0.5, Math.max(W, H) * 0.85);
    g.addColorStop(0, '#28164f');
    g.addColorStop(0.45, '#130c2e');
    g.addColorStop(1, '#06030f');
    bctx.fillStyle = g;
    bctx.fillRect(0, 0, W, H);

    const neb = bctx.createRadialGradient(W * 0.7, H * 0.4, 20, W * 0.65, H * 0.48, W * 0.56);
    neb.addColorStop(0, 'rgba(118,66,205,0.34)');
    neb.addColorStop(0.5, 'rgba(52,26,112,0.18)');
    neb.addColorStop(1, 'transparent');
    bctx.fillStyle = neb;
    bctx.fillRect(0, 0, W, H);

    const neb2 = bctx.createRadialGradient(W * 0.28, H * 0.62, 20, W * 0.35, H * 0.56, W * 0.55);
    neb2.addColorStop(0, 'rgba(96,48,176,0.30)');
    neb2.addColorStop(1, 'transparent');
    bctx.fillStyle = neb2;
    bctx.fillRect(0, 0, W, H);

    for (const s of stars) {
      bctx.fillStyle = `rgba(224,214,255,${s.alpha * 0.58})`;
      bctx.beginPath();
      bctx.arc(s.x, s.y, s.r * 0.85, 0, Math.PI * 2);
      bctx.fill();
    }
  }
}

function acquireFwParticle() {
  return fireworkPool.pop() || {};
}

function releaseFwParticle(p) {
  if (fireworkPool.length < 1500) fireworkPool.push(p);
}

function spawnRocket(targetX, targetY, burstType, colorGroup) {
  const startX = targetX + (Math.random() - 0.5) * W * 0.06;
  const startY = H + 8;
  const dx = targetX - startX;
  const dy = targetY - startY;
  const dist = Math.hypot(dx, dy) || 1;
  const duration = 440 + Math.random() * 200;
  const vx = (dx / dist) * (dist / duration) * 16.6;
  const vy = (dy / dist) * (dist / duration) * 16.6;

  fireworkRockets.push({
    x: startX,
    y: startY,
    vx,
    vy,
    targetY,
    burstType,
    colorGroup,
    age: 0,
    duration,
    lastSpark: 0
  });
}

function explodeFirework(x, y, burstType, colorGroup) {
  const pal = FIREWORK_PALETTE;
  const cA = pal[colorGroup % pal.length];
  const cB = pal[(colorGroup + 1) % pal.length];
  const cC = pal[(colorGroup + 2) % pal.length];

  const budget = Math.max(160, MAX_FIREWORK_PARTICLES - fireworkParticles.length);
  const speedScale = Math.max(0.62, Math.min(W, H) / 860);

  function pushBurstParticle(vx, vy, color, size, decay, gravity, drag, isStar) {
    if (fireworkParticles.length >= MAX_FIREWORK_PARTICLES) return;
    const p = acquireFwParticle();
    p.x = x;
    p.y = y;
    p.vx = vx;
    p.vy = vy;
    p.size = size;
    p.alpha = 1;
    p.decay = decay;
    p.gravity = gravity;
    p.drag = drag;
    p.color = color;
    p.isStar = isStar;
    p.isFlash = false;
    fireworkParticles.push(p);
  }

  const flash = acquireFwParticle();
  flash.x = x; flash.y = y;
  flash.vx = 0; flash.vy = 0;
  flash.size = 18;
  flash.alpha = 0.92;
  flash.decay = 0.095;
  flash.gravity = 0;
  flash.drag = 1;
  flash.color = '#ffffff';
  flash.isStar = true;
  flash.isFlash = true;
  fireworkParticles.push(flash);

  const innerFlash = acquireFwParticle();
  innerFlash.x = x; innerFlash.y = y;
  innerFlash.vx = 0; innerFlash.vy = 0;
  innerFlash.size = 24;
  innerFlash.alpha = 0.5;
  innerFlash.decay = 0.085;
  innerFlash.gravity = 0;
  innerFlash.drag = 1;
  innerFlash.color = cB;
  innerFlash.isStar = false;
  innerFlash.isFlash = true;
  fireworkParticles.push(innerFlash);

  if (burstType === 'heart') {
    const count = Math.min(96, Math.floor(budget * 0.48));
    for (let i = 0; i < count; i++) {
      const t = (i / count) * Math.PI * 2;
      const hx = 16 * Math.pow(Math.sin(t), 3);
      const hy = -(13 * Math.cos(t) - 5 * Math.cos(2 * t) - 2 * Math.cos(3 * t) - Math.cos(4 * t));
      const k = (0.14 + Math.random() * 0.022) * speedScale;
      pushBurstParticle(
        hx * k,
        hy * k,
        i % 3 === 0 ? '#ffffff' : (i % 2 === 0 ? cA : cB),
        1.05 + Math.random() * 0.95,
        0.011 + Math.random() * 0.008,
        0.018,
        0.982,
        i % 4 === 0
      );
    }
  } else if (burstType === 'ring') {
    const c1 = Math.min(60, Math.floor(budget * 0.30));
    for (let i = 0; i < c1; i++) {
      const ang = (i / c1) * Math.PI * 2;
      const sp = (2.25 + Math.random() * 0.28) * speedScale;
      pushBurstParticle(
        Math.cos(ang) * sp, Math.sin(ang) * sp,
        i % 2 === 0 ? cA : '#ffffff',
        1.05 + Math.random() * 0.85,
        0.012 + Math.random() * 0.006,
        0.015, 0.984, i % 5 === 0
      );
    }
    const c2 = Math.min(46, Math.floor(budget * 0.23));
    for (let i = 0; i < c2; i++) {
      const ang = (i / c2) * Math.PI * 2 + 0.05;
      const sp = (1.36 + Math.random() * 0.22) * speedScale;
      pushBurstParticle(
        Math.cos(ang) * sp, Math.sin(ang) * sp,
        cB,
        0.95 + Math.random() * 0.75,
        0.012 + Math.random() * 0.006,
        0.013, 0.985, i % 6 === 0
      );
    }
  } else if (burstType === 'willow') {
    const count = Math.min(84, Math.floor(budget * 0.40));
    for (let i = 0; i < count; i++) {
      const ang = (i / count) * Math.PI * 2 + (Math.random() - 0.5) * 0.08;
      const sp = (1.15 + Math.random() * 1.15) * speedScale;
      pushBurstParticle(
        Math.cos(ang) * sp,
        Math.sin(ang) * sp * 0.85 - 0.2,
        i % 3 === 0 ? '#fff2c2' : cA,
        0.95 + Math.random() * 0.9,
        0.008 + Math.random() * 0.005,
        0.038, 0.988, i % 5 === 0
      );
    }
  } else {
    const layers = [
      { n: Math.floor(budget * 0.26), spMin: 1.45, spMax: 2.05, col: cA, size: 1.0 },
      { n: Math.floor(budget * 0.22), spMin: 2.2, spMax: 2.85, col: cB, size: 1.1 },
      { n: Math.floor(budget * 0.12), spMin: 3.0, spMax: 3.45, col: '#ffffff', size: 0.95 }
    ];
    for (const ly of layers) {
      const n = Math.min(ly.n, 54);
      for (let i = 0; i < n; i++) {
        const ang = (i / n) * Math.PI * 2 + (i % 2) * 0.03;
        const sp = (ly.spMin + Math.random() * (ly.spMax - ly.spMin)) * speedScale;
        pushBurstParticle(
          Math.cos(ang) * sp,
          Math.sin(ang) * sp,
          ly.col,
          ly.size + Math.random() * 0.85,
          0.0105 + Math.random() * 0.007,
          0.019 + Math.random() * 0.010,
          0.981,
          i % 4 === 0
        );
      }
    }
  }

  const starCount = Math.min(10, Math.floor(budget * 0.05));
  for (let i = 0; i < starCount; i++) {
    const ang = (i / starCount) * Math.PI * 2 + Math.random() * 0.2;
    const sp = (1.0 + Math.random() * 1.8) * speedScale;
    pushBurstParticle(
      Math.cos(ang) * sp,
      Math.sin(ang) * sp,
      i % 2 === 0 ? '#ffe9a8' : cC,
      0.85 + Math.random() * 0.5,
      0.018 + Math.random() * 0.010,
      0.012,
      0.985,
      true
    );
  }
}

function launchFirework(targetX, targetY, immediate = false) {
  const sx = targetX !== undefined ? targetX : W * (0.14 + Math.random() * 0.72);
  const sy = targetY !== undefined ? targetY : H * (0.15 + Math.random() * 0.46);
  const types = ['peony', 'ring', 'heart', 'willow', 'peony', 'ring'];
  const burstType = types[Math.floor(Math.random() * types.length)];
  const colorGroup = Math.floor(Math.random() * 5) * 3;

  if (immediate) {
    explodeFirework(sx, sy, burstType, colorGroup);
  } else {
    spawnRocket(sx, sy, burstType, colorGroup);
  }
}
    function startFireworkFinale() {
  if (stage === 6) return;
  stage = 6;
  ensureFireworkLayer();
  if (fireworkCtx) fireworkCtx.clearRect(0, 0, W, H);

  fireworkStartTime = performance.now();
  lastFireworkFrame = fireworkStartTime;
  fireworkLoopActive = true;
  nextFireworkSpawn = fireworkStartTime + 140;

  cloudUI.classList.remove('show');
  fireworkBtn.classList.remove('show');
  canvas.style.cursor = 'default';

  explodeFirework(W * 0.50, H * 0.34, 'peony', 3);
  explodeFirework(W * 0.25, H * 0.42, 'ring', 6);
  explodeFirework(W * 0.75, H * 0.40, 'heart', 0);
  explodeFirework(W * 0.62, H * 0.26, 'willow', 9);
}

function drawFireworkScene(now) {
  ensureFireworkLayer();

  if (now - lastFireworkFrame > 80) lastFireworkFrame = now - 16.67;
  const dt = Math.max(0.5, Math.min(now - lastFireworkFrame, 50));
  lastFireworkFrame = now;
  const dtScale = Math.max(0.2, Math.min(dt / 16.6667, 2.4));

  if (fireworkBgCache) {
    ctx.drawImage(fireworkBgCache, 0, 0, W, H);
  } else {
    drawNebulaBackground(now);
  }

  if (fireworkLoopActive && now >= nextFireworkSpawn) {
    launchFirework();
    if (Math.random() < 0.35) {
      const tx = W * (0.18 + Math.random() * 0.64);
      const ty = H * (0.18 + Math.random() * 0.38);
      const cg = Math.floor(Math.random() * 5) * 3;
      spawnRocket(tx, ty, Math.random() < 0.3 ? 'heart' : 'peony', cg);
    }
    nextFireworkSpawn = now + 260 + Math.random() * 200;
  }

  const fwc = fireworkCtx;

  fwc.save();
  fwc.globalCompositeOperation = 'destination-out';
  const eraseAlpha = Math.min(0.46, 1 - Math.pow(0.80, dtScale));
  fwc.fillStyle = `rgba(0,0,0,${eraseAlpha})`;
  fwc.fillRect(0, 0, W, H);
  fwc.restore();

  fwc.save();
  fwc.globalCompositeOperation = 'lighter';
  for (let i = fireworkRockets.length - 1; i >= 0; i--) {
    const r = fireworkRockets[i];
    r.age += dt;
    r.x += r.vx * dtScale;
    r.y += r.vy * dtScale;
    r.vy += 0.018 * dtScale;

    if (r.age - r.lastSpark > 28) {
      r.lastSpark = r.age;
      if (fireworkParticles.length < MAX_FIREWORK_PARTICLES) {
        const p = acquireFwParticle();
        p.x = r.x + (Math.random() - 0.5) * 1.2;
        p.y = r.y + Math.random() * 2.5;
        p.vx = -r.vx * 0.05;
        p.vy = 0.35 + Math.random() * 0.45;
        p.size = 0.72 + Math.random() * 0.35;
        p.alpha = 0.78;
        p.decay = 0.042 + Math.random() * 0.015;
        p.gravity = 0.01;
        p.drag = 0.97;
        p.color = '#ffe3b0';
        p.isStar = false;
        p.isFlash = false;
        fireworkParticles.push(p);
      }
    }

    const rocketSprite = getFireworkSprite('#fff4d8', 'glow');
    const rs = 6.5 * dtScale * 0.4 + 5.5;
    fwc.globalAlpha = 0.62;
    fwc.drawImage(rocketSprite, r.x - rs / 2, r.y - rs / 2, rs, rs);

    if (r.age >= r.duration || r.y <= H * 0.14) {
      explodeFirework(r.x, r.y, r.burstType, r.colorGroup);
      fireworkRockets.splice(i, 1);
    }
  }
  fwc.restore();

  fwc.save();
  fwc.globalCompositeOperation = 'lighter';
  let writeIdx = 0;
  const total = fireworkParticles.length;

  for (let i = 0; i < total; i++) {
    const p = fireworkParticles[i];

    if (!p.isFlash) {
      p.x += p.vx * dtScale;
      p.y += p.vy * dtScale;
      p.vy += p.gravity * dtScale;
      const dragScale = 1 - (1 - p.drag) * dtScale;
      p.vx *= dragScale;
      p.vy *= dragScale;
    }

    p.alpha -= p.decay * dtScale;
    if (p.alpha <= 0) {
      releaseFwParticle(p);
      continue;
    }

    if (writeIdx !== i) fireworkParticles[writeIdx] = p;
    writeIdx++;

    const sprite = getFireworkSprite(p.color, p.isStar ? 'star' : 'glow');

    if (p.isFlash) {
      const rad = p.size * (1 + (1 - p.alpha) * 2.1);
      fwc.globalAlpha = Math.min(1, p.alpha * 0.58);
      fwc.drawImage(sprite, p.x - rad, p.y - rad, rad * 2, rad * 2);
    } else {
      const drawSize = p.size * (p.isStar ? 6.0 : 4.2);
      const a = Math.min(1, p.alpha * (p.isStar ? 0.62 : 0.52));
      fwc.globalAlpha = a;
      fwc.drawImage(sprite, p.x - drawSize / 2, p.y - drawSize / 2, drawSize, drawSize);
    }
  }
  fireworkParticles.length = writeIdx;
  fwc.restore();

  ctx.save();
  ctx.globalCompositeOperation = 'source-over';
  ctx.drawImage(fireworkLayer, 0, 0, W, H);
  ctx.restore();

  const elapsed = now - fireworkStartTime;
  const textElapsed = elapsed - 500;
  if (textElapsed > 0) {
    const textProgress = Math.min(textElapsed / 620, 1);
    const easeOut = 1 - Math.pow(1 - textProgress, 3);
    const textScale = 0.92 + 0.08 * easeOut;

    ctx.save();
    ctx.translate(W / 2, H * 0.47);
    ctx.scale(textScale, textScale);
    ctx.globalAlpha = easeOut * 0.98;
    ctx.textAlign = 'center';
    ctx.textBaseline = 'middle';

    const halo = ctx.createRadialGradient(0, 0, 10, 0, 0, Math.min(W, H) * 0.34);
    halo.addColorStop(0, 'rgba(28, 12, 58, 0.56)');
    halo.addColorStop(0.6, 'rgba(28, 12, 58, 0.18)');
    halo.addColorStop(1, 'transparent');
    ctx.fillStyle = halo;
    ctx.beginPath();
    ctx.arc(0, 0, Math.min(W, H) * 0.34, 0, Math.PI * 2);
    ctx.fill();

    ctx.shadowColor = 'rgba(255, 190, 220, 0.72)';
    ctx.shadowBlur = 14;
    ctx.fillStyle = '#fff6e2';
    ctx.font = `bold ${Math.max(24, Math.min(W, H) * 0.056)}px "Microsoft YaHei", "PingFang SC", serif`;
    ctx.fillText('新年快乐 · 万事胜意', 0, -Math.min(W, H) * 0.025);

    ctx.shadowBlur = 8;
    ctx.fillStyle = '#f7d6ff';
    ctx.font = `${Math.max(15, Math.min(W, H) * 0.029)}px "Microsoft YaHei", "PingFang SC", sans-serif`;
    ctx.fillText('for you —To 赵子豪的孩子们', 0, Math.min(W, H) * 0.032);
    ctx.restore();
  }
}

/* ==================== 交互事件 ==================== */
canvas.addEventListener('pointerdown', (e) => {
  const rect = canvas.getBoundingClientRect();
  const x = e.clientX - rect.left;
  const y = e.clientY - rect.top;

  if (stage === 4) {
    const cx = W / 2, cy = H * 0.5;
    const radius = Math.min(W * 0.78, H * 0.62) * 0.62;
    if (Math.hypot(x - cx, y - cy) <= radius) {
      triggerHeartExplosion();
      stage = 5;
      stageStartTime = performance.now();
      canvas.style.cursor = 'default';
    }
    return;
  }

  if (stage === 5) {
    isDragging = true;
    lastPointerX = x;
    lastPointerY = y;
    dragMoved = 0;
    autoRotate = false;
    cloudVelocityYaw = 0;
    cloudVelocityPitch = 0;
    canvas.setPointerCapture && canvas.setPointerCapture(e.pointerId);
  }
});

canvas.addEventListener('pointermove', (e) => {
  if (stage !== 5 || !isDragging) return;
  const rect = canvas.getBoundingClientRect();
  const x = e.clientX - rect.left;
  const y = e.clientY - rect.top;

  const dx = x - lastPointerX;
  const dy = y - lastPointerY;
  lastPointerX = x;
  lastPointerY = y;
  dragMoved += Math.hypot(dx, dy);

  targetYaw += dx * 0.0068;
  targetPitch += dy * 0.0052;
  targetPitch = Math.max(-Math.PI * 0.38, Math.min(Math.PI * 0.38, targetPitch));

  cloudVelocityYaw = dx * 0.0022;
  cloudVelocityPitch = dy * 0.0016;
});

canvas.addEventListener('pointerup', (e) => {
  if (stage !== 5 || !isDragging) return;
  isDragging = false;

  if (dragMoved < 10) {
    const rect = canvas.getBoundingClientRect();
    const x = e.clientX - rect.left;
    const y = e.clientY - rect.top;
    const hit = hitTestCloudWord(x, y);
    if (hit !== -1) {
      focusedNodeIndex = (focusedNodeIndex === hit) ? -1 : hit;
    }
  }
});

resetViewBtn.addEventListener('click', () => {
  targetYaw = 0;
  targetPitch = 0;
  cloudVelocityYaw = 0;
  cloudVelocityPitch = 0;
  focusedNodeIndex = -1;
  autoRotate = true;
});

openBtn.addEventListener('click', () => {
  if (stage !== 1) return;
  coverUI.classList.add('hidden');
  stage = 2;
  stageStartTime = performance.now();
  spawnOpenParticles(W / 2, H * 0.5);
});

fireworkBtn.addEventListener('click', (e) => {
  e.stopPropagation();
  startFireworkFinale();
});

backBtn.addEventListener('click', () => {
  stage = 1;
  stageStartTime = performance.now();
  heartExploded = false;
  burstParticles.length = 0;
  explodeParticles.length = 0;
  sakuraPetals.length = 0;

  for (let i = 0; i < fireworkParticles.length; i++) {
    releaseFwParticle(fireworkParticles[i]);
  }
  fireworkParticles.length = 0;
  fireworkRockets.length = 0;
  if (fireworkCtx) fireworkCtx.clearRect(0, 0, W, H);

  focusedNodeIndex = -1;
  cloudYaw = cloudPitch = targetYaw = targetPitch = 0;
  autoRotate = true;
  coverUI.classList.remove('hidden');
  cloudUI.classList.remove('show');
  fireworkBtn.classList.remove('show');
  backBtn.classList.remove('show');
  canvas.style.cursor = 'default';
});

/* ==================== 主渲染循环 ==================== */
function animate(now) {
  requestAnimationFrame(animate);

  if (stage === 1) {
    drawNebulaBackground(now);
    const floatY = Math.sin(now * 0.0025) * 6;
    const envScale = getEnvelopeWidth() / 148;
    drawEnvelope(W / 2, H * 0.5 + floatY, envScale, 1);
  } else if (stage === 2) {
    const elapsed = now - stageStartTime;
    drawNebulaBackground(now);
    const baseScale = getEnvelopeWidth() / 148;
    drawEnvelope(
      W / 2,
      H * 0.5 - elapsed * 0.02,
      baseScale * (1 + elapsed * 0.0003),
      Math.max(0, 1 - elapsed / 520)
    );
    drawOpenParticles();

    if (elapsed >= 1350) {
      initHeartTextCloud();
      stage = 3;
      stageStartTime = now;
      backBtn.classList.add('show');
    }
  } else if (stage === 3 || stage === 4) {
    drawHeartScene(now);
  } else if (stage === 5) {
    draw3DCloudScene(now);
  } else if (stage === 6) {
    drawFireworkScene(now);
  }
}

resize();
requestAnimationFrame(animate);
</script>
</body>
</html>
