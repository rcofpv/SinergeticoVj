[index.html](https://github.com/user-attachments/files/35699317/index.html)
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Sinergético VJ</title>
<style>
  * { box-sizing: border-box; }
  body { margin: 0; background: #111; color: #ddd; font-family: system-ui, sans-serif; height: 100vh; display: flex; flex-direction: column; overflow: hidden; }
  header, footer { display: flex; gap: 10px; align-items: center; padding: 8px 12px; background: #1b1b1b; flex-wrap: wrap; }
  header { border-bottom: 1px solid #333; }
  footer { border-top: 1px solid #333; }
  h1 { font-size: 16px; margin: 0; color: #7fe0c4; margin-right: auto; }
  button { background: #2a2a2a; color: #ddd; border: 1px solid #444; padding: 6px 10px; border-radius: 4px; cursor: pointer; font-size: 13px; }
  button:hover { border-color: #7fe0c4; }
  button.on { background: #7fe0c4; color: #111; }
  label { font-size: 12px; display: flex; gap: 6px; align-items: center; }
  input[type=range] { accent-color: #7fe0c4; }

  #main { flex: 1; min-height: 0; display: flex; }
  #top { width: 44%; flex-shrink: 0; display: flex; flex-direction: column; gap: 10px; align-items: center; justify-content: flex-start; padding: 12px; background: #161616; border-right: 1px solid #333; overflow: auto; }
  #right { flex: 1; min-width: 0; display: flex; flex-direction: column; }
  #top .panel { flex: none; max-width: none; align-items: center; }
  #top .box { width: auto; height: 26vh; max-width: 100%; aspect-ratio: 16 / 9; }
  #top .cap, #top .tl { width: 100%; }
  #top #takeCol { flex-direction: row; justify-content: center; }
  .panel { flex: 1; max-width: 46%; display: flex; flex-direction: column; gap: 4px; }
  .tag { font-size: 11px; letter-spacing: 1px; color: #888; }
  .box { position: relative; width: 100%; aspect-ratio: 16 / 9; background: #000; border: 1px solid #333; overflow: hidden; }
  .box video { position: absolute; inset: 0; width: 100%; height: 100%; object-fit: contain; }
  #pv { opacity: 1; }
  #out { position: absolute; inset: 0; opacity: 1; transition: opacity .2s; }
  #out video { opacity: 0; }
  #pvOut { position: absolute; inset: 0; width: 100%; height: 100%; object-fit: contain; opacity: 0; }
  #out.isPv #pvOut { opacity: 1; }
  #out.isPv #vA, #out.isPv #vB { opacity: 0 !important; }
  .cap { font-size: 11px; color: #aaa; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; min-height: 14px; }

  .tl { position: relative; height: 14px; margin-top: 4px; background: #333; border-radius: 3px; cursor: pointer; touch-action: none; }
  #tlProg { position: absolute; left: 0; top: 0; bottom: 0; width: 0; background: #7fe0c4; opacity: .6; border-radius: 3px; pointer-events: none; }
  #tlHead { position: absolute; top: -3px; bottom: -3px; left: 0; width: 3px; margin-left: -1px; background: #ffd166; pointer-events: none; }
  #tlTip { position: absolute; bottom: 22px; transform: translateX(-50%); display: none; background: #000; border: 1px solid #555; padding: 4px; border-radius: 4px; text-align: center; pointer-events: none; z-index: 20; }
  #tlCanvas { display: block; width: 160px; height: 90px; background: #111; }
  #tlTime { display: block; font-size: 11px; color: #ddd; margin-top: 2px; }
  #ptlProg { position: absolute; left: 0; top: 0; bottom: 0; width: 0; background: #7fe0c4; opacity: .6; border-radius: 3px; pointer-events: none; }
  #ptlHead { position: absolute; top: -3px; bottom: -3px; left: 0; width: 3px; margin-left: -1px; background: #ffd166; pointer-events: none; }
  body.salida #ptl, body.salida #ptlLabel { display: none; }

  #takeCol { display: flex; flex-direction: column; align-items: center; gap: 6px; }
  #takeBtn { background: #7fe0c4; color: #111; font-weight: 700; padding: 14px 18px; font-size: 15px; border: none; }
  #takeBtn:hover { filter: brightness(1.1); border: none; }

  #dayBar { display: flex; gap: 6px; align-items: center; flex-wrap: wrap; padding: 6px 12px; background: #1b1b1b; border-bottom: 1px solid #333; }
  .dayTab { display: flex; gap: 6px; align-items: center; padding: 5px 10px; border: 1px solid #444; border-radius: 4px; background: #2a2a2a; cursor: pointer; font-size: 13px; }
  .dayTab.on { border-color: #7fe0c4; color: #7fe0c4; }
  .dayTab [contenteditable] { outline: none; min-width: 40px; }
  .dayTab [contenteditable]:focus { background: #111; border-radius: 3px; padding: 0 3px; }
  .dayTab .dx { background: none; border: none; color: #888; padding: 0 2px; cursor: pointer; }

  #sections { flex: 1; min-height: 0; overflow: auto; padding: 6px; }
  .sec { margin-bottom: 12px; }
  .sec-head { display: flex; align-items: center; gap: 8px; margin-bottom: 4px; }
  .secTitle { font-size: 13px; font-weight: 700; color: #7fe0c4; letter-spacing: .5px; padding: 4px 2px; outline: none; margin-right: auto; }
  .secTitle:focus { background: #222; border-radius: 3px; }
  .sec-head button { font-size: 12px; padding: 3px 8px; }
  .grid { display: grid; grid-template-columns: repeat(8, 1fr); grid-auto-rows: minmax(56px, 1fr); gap: 4px; }
  .slot { position: relative; background: #262626; border: 1px solid #333; border-radius: 4px; cursor: pointer; overflow: hidden; min-height: 56px; }
  .slot.preview { border-color: #ffd166; box-shadow: 0 0 8px #ffd16699; }
  .slot.playing { border-color: #7fe0c4; box-shadow: 0 0 10px #7fe0c4aa; }
  .slot.preview.playing { border-color: #7fe0c4; box-shadow: 0 0 0 2px #ffd166, 0 0 10px #7fe0c4aa; }
  .slot.dragover { border-color: #fff; background-color: #333; }
  .slot .name { position: absolute; left: 4px; right: 22px; bottom: 3px; font-size: 11px; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; background: #000a; padding: 1px 3px; border-radius: 2px; }
  .slot .idx { position: absolute; left: 4px; top: 3px; font-size: 10px; color: #888; }
  .slot .clear, .slot .edit { position: absolute; top: 2px; display: none; background: #000a; border: none; color: #ccc; padding: 0 5px; border-radius: 3px; cursor: pointer; }
  .slot .clear { right: 2px; }
  .slot .edit { right: 26px; }
  .slot:hover .clear, .slot:hover .edit { display: block; }

  #slotTip { position: fixed; display: none; max-width: 260px; background: #000; border: 1px solid #7fe0c4; border-radius: 4px; padding: 6px 8px; font-size: 12px; color: #ddd; z-index: 50; pointer-events: none; white-space: pre-wrap; }
  #slotTip b { color: #7fe0c4; display: block; margin-bottom: 3px; }
  #modal { position: fixed; inset: 0; background: #000a; display: none; align-items: center; justify-content: center; z-index: 60; }
  #modal .card { background: #1b1b1b; border: 1px solid #333; border-radius: 6px; padding: 16px; width: 360px; display: flex; flex-direction: column; gap: 8px; }
  #modal input, #modal textarea { background: #111; color: #ddd; border: 1px solid #444; border-radius: 4px; padding: 6px; font: inherit; font-size: 13px; }
  #modal textarea { min-height: 90px; resize: vertical; }
  #modal .row { display: flex; gap: 8px; justify-content: flex-end; }

  /* Modo salida: solo el programa a pantalla completa */
  body.salida { background: #000; }
  body.salida > header, body.salida > footer, body.salida #dayBar, body.salida #sections, body.salida .tag, body.salida .cap,
  body.salida .panel:first-child, body.salida #takeCol { display: none; }
  body.salida #main { display: block; }
  body.salida #top { display: block; width: 100%; padding: 0; border: 0; background: #000; }
  body.salida #stage { position: fixed; inset: 0; width: 100vw; height: 100vh; aspect-ratio: auto; border: 0; z-index: 5; }
  body.salida #out { position: absolute; inset: 0; }
  body.salida .panel:last-child { max-width: none; flex: none; }
</style>
</head>
<body>
<header>
  <h1>Sinergético VJ</h1>
  <button id="blackBtn" title="Tecla B">Blackout (B)</button>
  <button id="clearBtn" title="Quita de inmediato lo que está en el programa (tecla Q)" style="background:#7a2a2a;border-color:#a33;color:#fff;font-weight:700">QUITAR PROGRAMA (Q)</button>
  <button id="out1Btn">Abrir Salida 1</button>
  <select id="role1" title="Qué muestra la salida 1"><option value="programa" selected>Programa</option><option value="preview">Preview</option></select>
  <button id="out2Btn">Abrir Salida 2</button>
  <select id="role2" title="Qué muestra la salida 2"><option value="programa">Programa</option><option value="preview" selected>Preview</option></select>
  <button id="saveBtn" class="on">Guardar</button>
  <span id="saveStatus" style="font-size:12px;color:#888"></span>
  <button id="fsBtn">Pantalla completa del programa</button>
</header>

<div id="main"><section id="top">
  <div class="panel">
    <div class="tag">PREVIEW</div>
    <div class="box"><video id="pv" muted playsinline></video></div>
    <div class="cap" id="pvName"></div>
    <div class="tl" id="tl"><div id="tlProg"></div><div id="tlHead"></div><div id="tlTip"><canvas id="tlCanvas" width="160" height="90"></canvas><span id="tlTime"></span></div></div>
    <div class="cap" id="tlLabel">0:00 / 0:00</div>
  </div>
  <div id="takeCol">
    <button id="takeBtn" title="Enter o Espacio">TAKE ▶</button>
  </div>
  <div class="panel">
    <div class="tag">PROGRAMA</div>
    <div class="box" id="stage"><div id="out"><video id="vA" playsinline></video><video id="vB" playsinline></video><video id="pvOut" muted playsinline></video></div></div>
    <div class="tl" id="ptl"><div id="ptlProg"></div><div id="ptlHead"></div></div>
    <div class="cap" id="ptlLabel">0:00 / 0:00</div>
    <div class="cap" id="progName"></div>
  </div>
</section>

<div id="right">
<div id="dayBar"></div>
<div id="sections"></div>
</div>
</div>

<footer>
  <label>Fade <input id="fade" type="range" min="0" max="5" step="0.1" value="1"> <span id="fadeV">1.0 s</span></label>
  <label><input id="audioBox" type="checkbox" checked> Audio</label>
  <label><input id="loopBox" type="checkbox"> Repetir al terminar</label>
  <label>Master <input id="master" type="range" min="0" max="1" step="0.01" value="1"> <span id="masterV">100%</span></label>
  <span style="margin-left:auto;font-size:12px;color:#888">Clic = preview · Doble clic, Enter o Espacio = TAKE · 1–8 = primera fila de la primera sección · B = blackout</span>
</footer>

<div id="modal"><div class="card"><div class="tag">NOMBRE Y DETALLES DEL VIDEO</div><input id="mName" placeholder="Nombre del video"><textarea id="mDetails" placeholder="Detalles: duración, tema, cuándo usarlo, notas"></textarea><div class="row"><button id="mCancel">Cancelar</button><button id="mSave" class="on">Guardar</button></div></div></div>
<input type="file" id="picker" accept="video/*" style="display:none">
<video id="thumbV" muted playsinline preload="auto" style="position:absolute;width:1px;height:1px;opacity:0;pointer-events:none"></video>

<script>
(function () {
  const MODE = (location.hash.match(/^#salida(\d)$/) || [])[1];
  const OUTPUT = !!MODE;
  if (OUTPUT) document.body.classList.add('salida');
  const COLS = 8;
  const LS_KEY = 'sinergetico-vj-show';

  const out = document.getElementById('out');
  const vA = document.getElementById('vA');
  const vB = document.getElementById('vB');
  const pv = document.getElementById('pv');
  const pvName = document.getElementById('pvName');
  const progName = document.getElementById('progName');
  const fade = document.getElementById('fade');
  const fadeV = document.getElementById('fadeV');
  const master = document.getElementById('master');
  const masterV = document.getElementById('masterV');
  const audioBox = document.getElementById('audioBox');
  const loopBox = document.getElementById('loopBox');
  const blackBtn = document.getElementById('blackBtn');
  const takeBtn = document.getElementById('takeBtn');
  const picker = document.getElementById('picker');
  const tl = document.getElementById('tl');
  const tlProg = document.getElementById('tlProg');
  const tlHead = document.getElementById('tlHead');
  const tlTip = document.getElementById('tlTip');
  const tlCanvas = document.getElementById('tlCanvas');
  const tlCtx = tlCanvas.getContext('2d');
  const tlTime = document.getElementById('tlTime');
  const tlLabel = document.getElementById('tlLabel');
  const ptl = document.getElementById('ptl');
  const ptlProg = document.getElementById('ptlProg');
  const ptlHead = document.getElementById('ptlHead');
  const ptlLabel = document.getElementById('ptlLabel');
  const thumbV = document.getElementById('thumbV');
  const stage = document.getElementById('stage');
  const modal = document.getElementById('modal');
  const mName = document.getElementById('mName');
  const mDetails = document.getElementById('mDetails');
  const mSave = document.getElementById('mSave');
  const mCancel = document.getElementById('mCancel');
  const dayBar = document.getElementById('dayBar');
  const sectionsEl = document.getElementById('sections');
  const saveStatus = document.getElementById('saveStatus');
  const out1Btn = document.getElementById('out1Btn');
  const role1 = document.getElementById('role1');
  const role2 = document.getElementById('role2');
  const pvOut = document.getElementById('pvOut');
  const outRole = { 1: 'programa', 2: 'preview' };
  function postRole(n) { if (isOpen(n)) outWins[n].postMessage({ t: 'role', role: outRole[n] }, '*'); }
  const out2Btn = document.getElementById('out2Btn');
  const slotTip = document.createElement('div');
  slotTip.id = 'slotTip';
  document.body.appendChild(slotTip);

  // ---- Estado ----
  let nextId = 1;
  const cells = new Map();   // id -> { id, url, name, details, thumb, file, el }
  let days = [];
  let curDay = 0;
  let active = null;
  let activeId = null;
  let previewId = null;
  let blackout = false;
  let pendingCell = null;
  let editing = null;
  let scrubbing = false, wasPlaying = false;

  function newCell() {
    const c = { id: nextId++, url: null, name: '', details: '', thumb: null, file: null, el: null };
    cells.set(c.id, c);
    return c;
  }
  function addRows(sec, n) { for (let k = 0; k < n * COLS; k++) sec.cells.push(newCell()); }
  function newSection(name) { const s = { name, cells: [] }; addRows(s, 2); return s; }
  function newDay(n) { return { name: 'Día ' + n, sections: [newSection('CORTINILLAS'), newSection('VIDEOS DE SPEAKER')] }; }

  // ---- Salidas: ventanas aparte que reciben el programa ----
  const outWins = { 1: null, 2: null };
  function postOutputs(m) {
    for (const n of [1, 2]) {
      const w = outWins[n];
      if (w && !w.closed) w.postMessage(m, '*');
    }
  }
  function isOpen(n) { return !!(outWins[n] && !outWins[n].closed); }
  function updateOutBtns() {
    [[1, out1Btn], [2, out2Btn]].forEach(([n, b]) => {
      b.textContent = (isOpen(n) ? 'Cerrar' : 'Abrir') + ' Salida ' + n;
      b.classList.toggle('on', isOpen(n));
    });
  }
  async function toggleOutput(n) {
    if (isOpen(n)) { outWins[n].close(); outWins[n] = null; updateOutBtns(); return; }
    const url = location.href.split('#')[0] + '#salida' + n;
    const win = window.open(url, 'salida' + n, 'popup=yes,width=960,height=540');
    outWins[n] = win;
    updateOutBtns();
    // Colocar la ventana en la pantalla correspondiente (Chrome pide permiso la primera vez)
    try {
      if (win && window.getScreenDetails) {
        const sd = await window.getScreenDetails();
        const others = sd.screens.filter(s => !s.isPrimary);
        const target = others[n - 1] || sd.screens[n - 1] || sd.screens[0];
        if (target) {
          win.moveTo(target.availLeft, target.availTop);
          win.resizeTo(target.availWidth, target.availHeight);
        }
      }
    } catch (err) {}
  }
  function sendStateTo(w) {
    cells.forEach(c => { if (c.file) w.postMessage({ t: 'slot', id: c.id, file: c.file, name: c.name }, '*'); });
    w.postMessage({ t: 'opts', fade: fade.value, loop: loopBox.checked, audio: audioBox.checked }, '*');
    w.postMessage({ t: 'black', on: blackout }, '*');
    w.postMessage({ t: 'master', v: master.value }, '*');
    if (activeId != null) w.postMessage({ t: 'play', id: activeId }, '*');
    const n = outWins[1] === w ? 1 : 2;
    w.postMessage({ t: 'role', role: outRole[n] }, '*');
    if (previewId != null) {
      w.postMessage({ t: 'pvSet', id: previewId, loop: loopBox.checked }, '*');
      w.postMessage({ t: 'pvState', playing: !pv.paused, pos: pv.currentTime }, '*');
    }
  }
  function sendOpts() { postOutputs({ t: 'opts', fade: fade.value, loop: loopBox.checked, audio: audioBox.checked }); }

  window.addEventListener('message', (e) => {
    const m = e.data;
    if (!m) return;
    if (!OUTPUT) { if (m.t === 'ready' && e.source) sendStateTo(e.source); return; }
    handleOutput(m);
  });
  if (OUTPUT && window.opener) window.opener.postMessage({ t: 'ready' }, '*');

  function handleOutput(m) {
    switch (m.t) {
      case 'slot': {
        let c = cells.get(m.id);
        if (!c) { c = { id: m.id, url: null, name: '', el: null }; cells.set(m.id, c); }
        if (c.url) URL.revokeObjectURL(c.url);
        c.url = URL.createObjectURL(m.file);
        c.name = m.name;
        break;
      }
      case 'clear': {
        const c = cells.get(m.id);
        if (c && c.url) URL.revokeObjectURL(c.url);
        if (c) c.url = null;
        if (activeId === m.id) stopOutput();
        break;
      }
      case 'name': {
        const c = cells.get(m.id);
        if (c) c.name = m.name;
        break;
      }
      case 'opts':
        fade.value = m.fade;
        loopBox.checked = m.loop;
        audioBox.checked = m.audio;
        vA.loop = vB.loop = m.loop;
        pvOut.loop = m.loop;
        applyAudio();
        break;
      case 'play': {
        const c = cells.get(m.id);
        if (c && c.url) trigger(c);
        break;
      }
      case 'role':
        out.classList.toggle('isPv', m.role === 'preview');
        break;
      case 'pvSet': {
        const c = cells.get(m.id);
        if (c && c.url) { pvOut.src = c.url; pvOut.currentTime = 0; pvOut.muted = true; pvOut.loop = m.loop; pvOut.play().catch(() => {}); }
        break;
      }
      case 'pvSeek':
        try { pvOut.currentTime = m.pos; } catch (err) {}
        break;
      case 'pvState':
        try { pvOut.currentTime = m.pos; } catch (err) {}
        if (m.playing) pvOut.play().catch(() => {}); else pvOut.pause();
        break;
      case 'pvClear':
        pvOut.pause(); pvOut.removeAttribute('src'); pvOut.load();
        break;
      case 'progSeek': {
        const v = progVid();
        if (v) { try { v.currentTime = m.pos; } catch (err) {} }
        break;
      }
      case 'progState': {
        const v = progVid();
        if (v) {
          try { v.currentTime = m.pos; } catch (err) {}
          if (m.playing) v.play().catch(() => {}); else v.pause();
        }
        break;
      }
      case 'stop': stopOutput(); break;
      case 'black':
        blackout = m.on;
        blackBtn.classList.toggle('on', blackout);
        updateMaster();
        break;
      case 'master':
        master.value = m.v;
        updateMaster();
        break;
    }
  }

  // ---- Días, secciones y filas ----
  function renderBoard() {
    renderDays();
    renderSections();
    renderAll();
  }

  function renderDays() {
    dayBar.innerHTML = '';
    days.forEach((d, di) => {
      const tab = document.createElement('div');
      tab.className = 'dayTab' + (di === curDay ? ' on' : '');
      const name = document.createElement('span');
      name.contentEditable = 'true';
      name.spellcheck = false;
      name.textContent = d.name;
      name.addEventListener('input', () => { d.name = name.textContent.trim() || d.name; });
      tab.addEventListener('click', (e) => {
        if (e.target === name) return;
        curDay = di;
        renderBoard();
      });
      tab.appendChild(name);
      if (days.length > 1) {
        const x = document.createElement('button');
        x.className = 'dx';
        x.textContent = '✕';
        x.title = 'Borrar día';
        x.addEventListener('click', (e) => { e.stopPropagation(); deleteDay(di); });
        tab.appendChild(x);
      }
      dayBar.appendChild(tab);
    });
    const add = document.createElement('button');
    add.textContent = '+ Día';
    add.addEventListener('click', () => {
      days.push(newDay(days.length + 1));
      curDay = days.length - 1;
      renderBoard();
    });
    dayBar.appendChild(add);
  }

  function deleteDay(di) {
    days[di].sections.forEach(s => s.cells.forEach(removeCell));
    days.splice(di, 1);
    if (curDay >= days.length) curDay = days.length - 1;
    renderBoard();
  }

  function removeCell(c) {
    if (activeId === c.id) stopOutput();
    if (previewId === c.id) clearPreview();
    if (c.url) { URL.revokeObjectURL(c.url); postOutputs({ t: 'clear', id: c.id }); }
    cells.delete(c.id);
  }

  function renderSections() {
    sectionsEl.innerHTML = '';
    const d = days[curDay];
    if (!d) return;
    d.sections.forEach((s, si) => {
      const sec = document.createElement('div');
      sec.className = 'sec';
      const head = document.createElement('div');
      head.className = 'sec-head';
      const title = document.createElement('span');
      title.className = 'secTitle';
      title.contentEditable = 'true';
      title.spellcheck = false;
      title.textContent = s.name;
      title.addEventListener('input', () => { s.name = title.textContent.trim() || s.name; });
      const addRow = document.createElement('button');
      addRow.textContent = '+ Fila';
      addRow.addEventListener('click', () => { addRows(s, 1); renderBoard(); });
      const delSec = document.createElement('button');
      delSec.textContent = '✕ Sección';
      delSec.addEventListener('click', () => {
        if (d.sections.length <= 1) return;
        s.cells.forEach(removeCell);
        d.sections.splice(si, 1);
        renderBoard();
      });
      head.append(title, addRow, delSec);
      const grid = document.createElement('div');
      grid.className = 'grid';
      s.cells.forEach((c, ci) => grid.appendChild(makeSlotEl(c, ci)));
      sec.append(head, grid);
      sectionsEl.appendChild(sec);
    });
    const addSec = document.createElement('div');
    addSec.style.padding = '4px 2px';
    const b = document.createElement('button');
    b.textContent = '+ Sección';
    b.addEventListener('click', () => { d.sections.push(newSection('NUEVA SECCIÓN')); renderBoard(); });
    addSec.appendChild(b);
    sectionsEl.appendChild(addSec);
  }

  function makeSlotEl(c, ci) {
    const el = document.createElement('div');
    el.className = 'slot';
    el.innerHTML = '<span class="idx">' + (Math.floor(ci / COLS) + 1) + '.' + ((ci % COLS) + 1) + '</span>' +
                   '<span class="name"></span>' +
                   '<button class="edit" title="Editar nombre y detalles">✎</button>' +
                   '<button class="clear" title="Quitar video">✕</button>';
    c.el = el;
    el.addEventListener('click', (e) => {
      if (e.target.closest('.clear') || e.target.closest('.edit')) return;
      if (c.url) setPreview(c);
      else { pendingCell = c; picker.click(); }
    });
    el.addEventListener('dblclick', (e) => {
      if (e.target.closest('.clear') || e.target.closest('.edit')) return;
      if (c.url) take(c);
    });
    el.addEventListener('dragover', (e) => { e.preventDefault(); el.classList.add('dragover'); });
    el.addEventListener('dragleave', () => el.classList.remove('dragover'));
    el.addEventListener('drop', (e) => {
      e.preventDefault();
      el.classList.remove('dragover');
      const f = [...e.dataTransfer.files].find(f => f.type.startsWith('video/'));
      if (f) loadFile(c, f);
    });
    el.querySelector('.edit').addEventListener('click', (e) => { e.stopPropagation(); if (c.url) openEditor(c); });
    el.querySelector('.clear').addEventListener('click', (e) => { e.stopPropagation(); clearCell(c); });
    el.addEventListener('mouseenter', () => showSlotTip(c, el));
    el.addEventListener('mouseleave', hideSlotTip);
    updateSlotEl(c);
    return el;
  }

  function updateSlotEl(c) {
    const el = c.el;
    if (!el || !el.isConnected) return;
    el.classList.toggle('playing', c.id === activeId);
    el.classList.toggle('preview', c.id === previewId);
    el.querySelector('.name').textContent = c.url ? c.name : '';
    el.style.backgroundImage = c.thumb ? 'url(' + c.thumb + ')' : '';
    el.style.backgroundSize = 'cover';
    el.style.backgroundPosition = 'center';
  }

  function renderAll() {
    cells.forEach(updateSlotEl);
    const ac = activeId != null ? cells.get(activeId) : null;
    progName.textContent = ac && ac.url ? ac.name : '';
  }

  picker.addEventListener('change', (e) => {
    const f = e.target.files[0];
    if (f && pendingCell) loadFile(pendingCell, f);
    picker.value = '';
    pendingCell = null;
  });

  // ---- Carga, miniatura y edición ----
  function loadFile(c, file) {
    if (c.url) URL.revokeObjectURL(c.url);
    c.url = URL.createObjectURL(file);
    c.name = file.name;
    c.details = '';
    c.thumb = null;
    c.file = file;
    postOutputs({ t: 'slot', id: c.id, file, name: c.name });
    makeThumb(c);
    renderAll();
    openEditor(c);
  }

  function makeThumb(c) {
    const url = c.url;
    const v = document.createElement('video');
    v.muted = true;
    v.playsInline = true;
    v.preload = 'auto';
    v.src = url;
    const draw = () => {
      try {
        const cv = document.createElement('canvas');
        cv.width = 160;
        cv.height = 90;
        cv.getContext('2d').drawImage(v, 0, 0, cv.width, cv.height);
        if (c.url === url) {
          c.thumb = cv.toDataURL('image/jpeg', 0.7);
          renderAll();
        }
      } catch (err) {}
      v.removeAttribute('src');
      v.load();
    };
    v.addEventListener('loadeddata', () => {
      const t = Math.min(1, (v.duration || 0) / 2);
      if (t > 0) v.currentTime = t; else draw();
    });
    v.addEventListener('seeked', draw);
  }

  function clearCell(c) {
    if (!c.url) return;
    if (activeId === c.id) stopOutput();
    if (previewId === c.id) clearPreview();
    URL.revokeObjectURL(c.url);
    c.url = null; c.name = ''; c.details = ''; c.thumb = null; c.file = null;
    postOutputs({ t: 'clear', id: c.id });
    renderAll();
  }

  function openEditor(c) {
    if (!c.url) return;
    editing = c;
    mName.value = c.name;
    mDetails.value = c.details || '';
    modal.style.display = 'flex';
    mName.focus();
  }

  function closeEditor() {
    modal.style.display = 'none';
    editing = null;
  }

  function showSlotTip(c, el) {
    if (!c.url) return;
    slotTip.innerHTML = '';
    const b = document.createElement('b');
    b.textContent = c.name;
    const p = document.createElement('div');
    p.textContent = c.details || 'Sin detalles';
    slotTip.append(b, p);
    slotTip.style.display = 'block';
    const r = el.getBoundingClientRect();
    const h = slotTip.offsetHeight;
    const left = Math.max(4, Math.min(r.left, window.innerWidth - slotTip.offsetWidth - 4));
    const top = r.bottom + 6 + h > window.innerHeight ? r.top - h - 6 : r.bottom + 6;
    slotTip.style.left = left + 'px';
    slotTip.style.top = Math.max(4, top) + 'px';
  }

  function hideSlotTip() { slotTip.style.display = 'none'; }

  mSave.addEventListener('click', () => {
    if (editing && editing.url) {
      editing.name = mName.value.trim() || editing.name;
      editing.details = mDetails.value.trim();
      postOutputs({ t: 'name', id: editing.id, name: editing.name });
      renderAll();
    }
    closeEditor();
  });
  mCancel.addEventListener('click', closeEditor);
  modal.addEventListener('click', (e) => { if (e.target === modal) closeEditor(); });

  // ---- Guardar y cargar (en este navegador: estructura + videos) ----
  function setStatus(t) { saveStatus.textContent = t; }

  function idb() {
    return new Promise((res, rej) => {
      const r = indexedDB.open('sinergetico-vj', 1);
      r.onupgradeneeded = () => r.result.createObjectStore('files');
      r.onsuccess = () => res(r.result);
      r.onerror = () => rej(r.error);
    });
  }
  async function idbPut(key, val) {
    const db = await idb();
    return new Promise((res, rej) => {
      const tx = db.transaction('files', 'readwrite');
      tx.objectStore('files').put(val, key);
      tx.oncomplete = () => res();
      tx.onerror = () => rej(tx.error);
    });
  }
  async function idbGet(key) {
    const db = await idb();
    return new Promise((res, rej) => {
      const tx = db.transaction('files', 'readonly');
      const q = tx.objectStore('files').get(key);
      q.onsuccess = () => res(q.result);
      q.onerror = () => rej(q.error);
    });
  }

  async function saveShow() {
    try {
      const structure = days.map(d => ({
        name: d.name,
        sections: d.sections.map(s => ({
          name: s.name,
          cells: s.cells.map(c => ({ id: c.id, name: c.name, details: c.details, thumb: c.thumb, hasFile: !!c.file }))
        }))
      }));
      for (const c of cells.values()) if (c.file) await idbPut('f' + c.id, c.file);
      localStorage.setItem(LS_KEY, JSON.stringify({ days: structure }));
      setStatus('Guardado ' + new Date().toLocaleTimeString('es-MX', { hour: '2-digit', minute: '2-digit' }));
    } catch (err) {
      setStatus('No se pudo guardar');
    }
  }

  async function loadShow() {
    try {
      const raw = localStorage.getItem(LS_KEY);
      if (!raw) return false;
      const data = JSON.parse(raw);
      if (!data || !Array.isArray(data.days)) return false;
      cells.forEach(c => { if (c.url) URL.revokeObjectURL(c.url); });
      cells.clear();
      days = data.days.map(d => ({
        name: d.name || 'Día',
        sections: (d.sections || []).map(s => ({
          name: s.name || 'SECCIÓN',
          cells: (s.cells || []).map(sc => {
            const c = { id: sc.id, url: null, name: sc.name || '', details: sc.details || '', thumb: sc.thumb || null, file: null, el: null, hasFile: !!sc.hasFile };
            cells.set(c.id, c);
            return c;
          })
        }))
      }));
      let maxId = 0;
      cells.forEach(c => { if (c.id > maxId) maxId = c.id; });
      nextId = maxId + 1;
      for (const c of cells.values()) {
        if (c.hasFile) {
          const f = await idbGet('f' + c.id);
          if (f) { c.file = f; c.url = URL.createObjectURL(f); }
        }
      }
      if (!days.length) days.push(newDay(1));
      curDay = 0;
      renderBoard();
      setStatus('Cargado de este navegador');
      return true;
    } catch (err) {
      setStatus('No se pudo cargar');
      return false;
    }
  }

  document.getElementById('saveBtn').addEventListener('click', saveShow);

  // ---- Preview ----
  function setPreview(c) {
    if (!c.url) return;
    previewId = c.id;
    pv.src = c.url;
    pv.loop = loopBox.checked;
    pv.currentTime = 0;
    pv.play().catch(() => {});
    thumbV.src = c.url;
    pvName.textContent = c.name;
    postOutputs({ t: 'pvSet', id: c.id, loop: loopBox.checked });
    renderAll();
  }

  function clearPreview() {
    previewId = null;
    pv.pause();
    pv.removeAttribute('src');
    pv.load();
    pvName.textContent = '';
    postOutputs({ t: 'pvClear' });
    thumbV.removeAttribute('src'); thumbV.load();
    tlProg.style.width = '0'; tlLabel.textContent = '0:00 / 0:00';
    renderAll();
  }

  function take(c) {
    if (!c) c = cells.get(previewId);
    if (!c || !c.url) return;
    sendOpts();
    postOutputs({ t: 'play', id: c.id });
    trigger(c);
  }

  // ---- Línea de tiempo del preview ----
  const fmt = s => {
    if (!isFinite(s) || s < 0) s = 0;
    const m = Math.floor(s / 60), r = Math.floor(s % 60);
    return m + ':' + String(r).padStart(2, '0');
  };

  function ratioFromEvent(e) {
    const rect = tl.getBoundingClientRect();
    return Math.min(1, Math.max(0, (e.clientX - rect.left) / rect.width));
  }

  function updateProgress() {
    const d = pv.duration || 0;
    const r = d ? pv.currentTime / d : 0;
    tlProg.style.width = (r * 100) + '%';
    tlHead.style.left = (r * 100) + '%';
    tlLabel.textContent = fmt(pv.currentTime) + ' / ' + fmt(d);
  }

  function seekFromEvent(e) {
    if (pv.duration) pv.currentTime = ratioFromEvent(e) * pv.duration;
    updateProgress();
  }

  function showTip(e) {
    if (previewId == null || !isFinite(pv.duration)) return;
    const rect = tl.getBoundingClientRect();
    const t = ratioFromEvent(e) * pv.duration;
    tlTip.style.display = 'block';
    tlTip.style.left = (e.clientX - rect.left) + 'px';
    tlTime.textContent = fmt(t) + ' / ' + fmt(pv.duration);
    try { thumbV.currentTime = t; } catch (err) {}
  }

  pv.addEventListener('timeupdate', () => { if (!scrubbing) updateProgress(); });
  pv.addEventListener('loadedmetadata', updateProgress);
  thumbV.addEventListener('seeked', () => {
    try { tlCtx.drawImage(thumbV, 0, 0, tlCanvas.width, tlCanvas.height); } catch (err) {}
  });

  tl.addEventListener('pointerdown', (e) => {
    if (previewId == null) return;
    scrubbing = true;
    wasPlaying = !pv.paused;
    pv.pause();
    tl.setPointerCapture(e.pointerId);
    seekFromEvent(e);
    showTip(e);
  });
  tl.addEventListener('pointermove', (e) => {
    if (previewId == null) return;
    showTip(e);
    if (scrubbing) { seekFromEvent(e); postOutputs({ t: 'pvSeek', pos: pv.currentTime }); }
  });
  tl.addEventListener('pointerleave', () => { if (!scrubbing) tlTip.style.display = 'none'; });
  tl.addEventListener('pointerup', (e) => {
    if (!scrubbing) return;
    scrubbing = false;
    tl.releasePointerCapture(e.pointerId);
    if (wasPlaying) pv.play().catch(() => {});
    postOutputs({ t: 'pvState', playing: wasPlaying, pos: pv.currentTime });
    tlTip.style.display = 'none';
  });

  // ---- Barra de tiempo del programa ----
  let pScrub = false, pWasPlaying = false;
  const progVid = () => active === 'A' ? vA : (active === 'B' ? vB : null);
  function updateProgBar() {
    const v = progVid();
    const d = v && isFinite(v.duration) ? v.duration : 0;
    const r = d ? v.currentTime / d : 0;
    ptlProg.style.width = (r * 100) + '%';
    ptlHead.style.left = (r * 100) + '%';
    ptlLabel.textContent = v ? fmt(v.currentTime) + ' / ' + fmt(d) : '0:00 / 0:00';
  }
  function seekProgFromEvent(e) {
    const v = progVid();
    const rect = ptl.getBoundingClientRect();
    const r = Math.min(1, Math.max(0, (e.clientX - rect.left) / rect.width));
    if (v && isFinite(v.duration)) v.currentTime = r * v.duration;
    updateProgBar();
  }
  [vA, vB].forEach(v => {
    v.addEventListener('timeupdate', () => { if (!pScrub && v === progVid()) updateProgBar(); });
    v.addEventListener('loadedmetadata', () => { if (v === progVid()) updateProgBar(); });
  });
  ptl.addEventListener('pointerdown', (e) => {
    const v = progVid(); if (!v) return;
    pScrub = true; pWasPlaying = !v.paused; v.pause();
    ptl.setPointerCapture(e.pointerId);
    seekProgFromEvent(e);
    if (!OUTPUT) postOutputs({ t: 'progSeek', pos: v.currentTime });
  });
  ptl.addEventListener('pointermove', (e) => {
    if (!pScrub) return;
    seekProgFromEvent(e);
    if (!OUTPUT && progVid()) postOutputs({ t: 'progSeek', pos: progVid().currentTime });
  });
  ptl.addEventListener('pointerup', (e) => {
    if (!pScrub) return;
    pScrub = false;
    ptl.releasePointerCapture(e.pointerId);
    const v = progVid(); if (!v) return;
    if (pWasPlaying) v.play().catch(() => {});
    if (!OUTPUT) postOutputs({ t: 'progState', playing: pWasPlaying, pos: v.currentTime });
  });

  // ---- Programa ----
  function trigger(c) {
    if (!c || !c.url) return;
    const dur = parseFloat(fade.value);
    const nextEl = active === 'A' ? vB : vA;
    const prevEl = active === 'A' ? vA : vB;

    nextEl.src = c.url;
    nextEl.currentTime = 0;
    nextEl.loop = loopBox.checked;
    nextEl.style.transition = 'opacity ' + dur + 's linear';
    prevEl.style.transition = 'opacity ' + dur + 's linear';
    nextEl.play().catch(() => { nextEl.muted = true; nextEl.play().catch(() => {}); });
    nextEl.style.opacity = 1;
    prevEl.style.opacity = 0;

    clearTimeout(prevEl._stopTimer);
    prevEl._stopTimer = setTimeout(() => {
      prevEl.pause(); prevEl.removeAttribute('src'); prevEl.load();
    }, dur * 1000 + 150);

    active = nextEl === vA ? 'A' : 'B';
    applyAudio();
    activeId = c.id;
    updateProgBar();
    renderAll();
  }

  function stopOutput() {
    [vA, vB].forEach(v => { v.pause(); v.style.opacity = 0; v.removeAttribute('src'); v.load(); });
    activeId = null;
    active = null;
    updateProgBar();
    if (!OUTPUT) postOutputs({ t: 'stop' });
    renderAll();
  }

  function applyAudio() {
    const on = audioBox.checked;
    vA.muted = !on || active !== 'A';
    vB.muted = !on || active !== 'B';
  }

  function updateMaster() {
    masterV.textContent = Math.round(master.value * 100) + '%';
    out.style.opacity = blackout ? 0 : master.value;
  }

  function toggleBlackout() {
    blackout = !blackout;
    blackBtn.classList.toggle('on', blackout);
    updateMaster();
    postOutputs({ t: 'black', on: blackout });
  }

  function toggleFullscreen() {
    try {
      if (document.fullscreenElement) document.exitFullscreen();
      else stage.requestFullscreen();
    } catch (err) {}
  }

  takeBtn.addEventListener('click', () => { if (!OUTPUT) take(); });
  document.getElementById('clearBtn').addEventListener('click', () => { if (!OUTPUT) stopOutput(); });
  blackBtn.addEventListener('click', toggleBlackout);
  master.addEventListener('input', () => { updateMaster(); postOutputs({ t: 'master', v: master.value }); });
  fade.addEventListener('input', () => { fadeV.textContent = parseFloat(fade.value).toFixed(1) + ' s'; sendOpts(); });
  loopBox.addEventListener('change', () => { vA.loop = vB.loop = pv.loop = loopBox.checked; sendOpts(); });
  audioBox.addEventListener('change', () => { applyAudio(); sendOpts(); });
  document.getElementById('fsBtn').addEventListener('click', toggleFullscreen);
  stage.addEventListener('dblclick', () => { if (OUTPUT) toggleFullscreen(); });
  out1Btn.addEventListener('click', () => toggleOutput(1));
  out2Btn.addEventListener('click', () => toggleOutput(2));
  role1.addEventListener('change', () => { outRole[1] = role1.value; postRole(1); });
  role2.addEventListener('change', () => { outRole[2] = role2.value; postRole(2); });
  setInterval(updateOutBtns, 1000);

  document.addEventListener('keydown', (e) => {
    if (OUTPUT) { if (e.key.toLowerCase() === 'f') toggleFullscreen(); return; }
    if (e.target.tagName === 'INPUT' || e.target.tagName === 'TEXTAREA' || e.target.isContentEditable) return;
    const k = e.key.toLowerCase();
    if (k === 'b') return toggleBlackout();
    if (k === 'q') return stopOutput();
    if (e.key === ' ' || e.key === 'Enter') { e.preventDefault(); take(); return; }
    if (e.key >= '1' && e.key <= '8') {
      const sec0 = days[curDay] && days[curDay].sections[0];
      const c = sec0 && sec0.cells[parseInt(e.key, 10) - 1];
      if (c && c.url) { setPreview(c); take(c); }
    }
  });

  // ---- Arranque ----
  updateMaster();
  updateOutBtns();
  if (!OUTPUT) {
    (async () => {
      const loaded = await loadShow();
      if (!loaded) { days.push(newDay(1)); renderBoard(); }
    })();
  } else {
    renderAll();
    const hint = document.createElement('div');
    hint.textContent = 'Haz clic aquí para activar el audio · Doble clic o F = pantalla completa';
    hint.style.cssText = 'position:fixed;left:12px;bottom:12px;color:#7fe0c4;background:#000a;padding:6px 10px;border-radius:4px;font:13px system-ui,sans-serif;z-index:9;transition:opacity 1s';
    document.body.appendChild(hint);
    setTimeout(() => { hint.style.opacity = '0'; }, 5000);
    // Un clic dentro de la salida da permiso de audio a Chrome: reanuda y desmutea el clip actual
    document.addEventListener('click', () => {
      [vA, vB].forEach(v => { if (v.src && v.paused) v.play().catch(() => {}); });
      applyAudio();
    });
  }
})();
</script>
</body>
</html>
