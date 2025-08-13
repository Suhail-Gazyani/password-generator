<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Password Generator</title>
  <style>
    :root{
      --bg:#0f172a; /* slate-900 */
      --panel:#111827; /* gray-900 */
      --muted:#94a3b8; /* slate-400 */
      --text:#e5e7eb;  /* gray-200 */
      --accent:#22d3ee; /* cyan-400 */
      --accent-2:#a78bfa; /* violet-400 */
      --danger:#f43f5e; /* rose-500 */
      --ok:#34d399; /* emerald-400 */
    }
    *{box-sizing:border-box}
    html,body{height:100%}
    body{
      margin:0; font-family:system-ui,-apple-system,Segoe UI,Roboto,Ubuntu,Cantarell,Noto Sans,sans-serif;
      background: radial-gradient(1200px 600px at 20% 10%, rgba(34,211,238,.08), transparent 60%),
                  radial-gradient(1000px 500px at 90% 10%, rgba(167,139,250,.10), transparent 60%),
                  var(--bg);
      color:var(--text);
      display:grid; place-items:center; padding:24px;
    }
    .card{
      width:min(880px, 100%);
      background:linear-gradient(180deg, rgba(255,255,255,.06), rgba(255,255,255,.02));
      border:1px solid rgba(255,255,255,.08);
      border-radius:20px; padding:20px; box-shadow:0 10px 40px rgba(0,0,0,.35);
      backdrop-filter: blur(6px);
    }
    h1{margin:0 0 8px 0; font-size:clamp(22px, 3vw, 34px)}
    p.sub{margin-top:0; color:var(--muted)}

    .row{display:flex; gap:12px; flex-wrap:wrap; align-items:center}
    .field{display:grid; gap:8px; margin:10px 0}
    label{color:#cbd5e1}
    input[type="text"], .output{
      width:100%; padding:14px 16px; border-radius:12px; background:#0b1220; color:var(--text);
      border:1px solid rgba(255,255,255,.08); font-size:16px; letter-spacing:.3px;
    }
    button{
      border:0; background:linear-gradient(135deg, var(--accent), var(--accent-2));
      color:#0b1020; padding:12px 16px; border-radius:12px; font-weight:700; cursor:pointer;
      box-shadow:0 6px 18px rgba(34,211,238,.25);
    }
    button.secondary{background:#0b1220; color:var(--text); border:1px solid rgba(255,255,255,.1); box-shadow:none}
    button:disabled{opacity:.6; cursor:not-allowed}

    .grid{display:grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap:14px}
    .opt{background:#0b1220; border:1px solid rgba(255,255,255,.08); padding:12px; border-radius:12px}

    .meter{height:10px; border-radius:999px; background:#0b1220; border:1px solid rgba(255,255,255,.08); overflow:hidden}
    .meter>div{height:100%; width:0%; transition:width .25s ease;}

    .hint{color:var(--muted); font-size:13px}
    .inline{display:flex; align-items:center; gap:10px}
    .kbd{font:inherit; background:#0b1220; border:1px solid rgba(255,255,255,.15); border-bottom-width:2px; padding:2px 6px; border-radius:6px}

    .mono{font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, "Liberation Mono", monospace}
  </style>
</head>
<body>
  <main class="card" role="main">
    <header>
      <h1 aria-label="Password Generator">🔐 Password Generator</h1>
      <p class="sub">Create strong, unique passwords with one click. Tweak options, check strength, and copy safely.</p>
    </header>

    <section class="field">
      <label for="password" class="inline">Generated password
        <span class="hint">(click to copy)</span>
      </label>
      <div class="row">
        <input id="password" class="mono" type="text" readonly value="" title="Click to copy" />
        <button id="copyBtn" aria-label="Copy password">Copy</button>
        <button id="refreshBtn" class="secondary" aria-label="Generate new password">Generate</button>
      </div>
      <div class="meter" aria-label="Strength meter" aria-live="polite"><div id="meterBar"></div></div>
      <div class="row" style="justify-content:space-between">
        <span id="strengthText" class="hint">Strength: —</span>
        <span id="entropyText" class="hint">Entropy: —</span>
      </div>
    </section>

    <section class="grid" aria-labelledby="optionsTitle">
      <h2 id="optionsTitle" style="position:absolute; left:-10000px">Options</h2>

      <div class="opt field">
        <label for="length">Length: <strong><span id="lenVal">16</span></strong></label>
        <input id="length" type="range" min="6" max="64" value="16" />
        <div class="row hint"><span>Tip: Use 16+ for most accounts.</span></div>
      </div>

      <div class="opt field">
        <label>Character sets</label>
        <div class="row" style="justify-content:space-between">
          <label><input type="checkbox" id="lower" checked /> a–z</label>
          <label><input type="checkbox" id="upper" checked /> A–Z</label>
          <label><input type="checkbox" id="digits" checked /> 0–9</label>
          <label><input type="checkbox" id="symbols" /> Symbols</label>
        </div>
        <details class="hint" style="margin-top:6px">
          <summary>Customize symbols</summary>
          <input id="symbolSet" type="text" class="output mono" value="!@#$%^&*()-_=+[]{};:,.?/" />
        </details>
      </div>

      <div class="opt field">
        <label>Filters</label>
        <label><input type="checkbox" id="noAmbig" checked /> Exclude look-alike characters (O,0, l,1, I)</label>
        <label><input type="checkbox" id="noRepeat" /> Avoid immediate repeats (e.g., "aa")</label>
        <label><input type="checkbox" id="noSeq" /> Avoid sequences (abc, 123)</label>
      </div>

      <div class="opt field">
        <label>Quality & export</label>
        <div class="hint">Never reuse passwords. Consider a password manager.</div>
        <div class="row" style="margin-top:8px">
          <button id="copyMaskedBtn" class="secondary" title="Copy but briefly hide on screen">Copy (mask)</button>
          <button id="downloadBtn" class="secondary" title="Download password as a .txt file">Download .txt</button>
        </div>
      </div>
    </section>

    <footer class="hint" style="margin-top:16px">
      💡 Quick copy: <span class="kbd">Enter</span> to generate, <span class="kbd">Ctrl/Cmd+C</span> to copy when focused.
    </footer>
  </main>

  <script>
    const el = id => document.getElementById(id);
    const passwordEl = el('password');
    const copyBtn = el('copyBtn');
    const refreshBtn = el('refreshBtn');
    const copyMaskedBtn = el('copyMaskedBtn');
    const downloadBtn = el('downloadBtn');

    const lower = el('lower');
    const upper = el('upper');
    const digits = el('digits');
    const symbols = el('symbols');
    const symbolSet = el('symbolSet');

    const noAmbig = el('noAmbig');
    const noRepeat = el('noRepeat');
    const noSeq = el('noSeq');

    const length = el('length');
    const lenVal = el('lenVal');

    const meterBar = el('meterBar');
    const strengthText = el('strengthText');
    const entropyText = el('entropyText');

    const AMBIG = new Set(['O','0','l','1','I']);

    const sets = {
      lower: 'abcdefghijklmnopqrstuvwxyz',
      upper: 'ABCDEFGHIJKLMNOPQRSTUVWXYZ',
      digits: '0123456789',
    };

    function buildPool(){
      let pool = '';
      if(lower.checked) pool += sets.lower;
      if(upper.checked) pool += sets.upper;
      if(digits.checked) pool += sets.digits;
      if(symbols.checked) pool += symbolSet.value;

      if(noAmbig.checked){
        pool = [...pool].filter(ch => !AMBIG.has(ch)).join('');
      }
      // Remove duplicates if user typed overlapping symbols
      pool = [...new Set(pool.split(''))].join('');
      return pool;
    }

    function randomInt(max){
      // cryptographically secure int in [0, max)
      const buf = new Uint32Array(1);
      let x;
      do{ crypto.getRandomValues(buf); x = buf[0] & 0x7fffffff; } while(x >= Math.floor(0x80000000 / max) * max);
      return x % max;
    }

    function generate(){
      const L = parseInt(length.value, 10);
      const pool = buildPool();
      if(!pool){
        alert('Please select at least one character set.');
        return '';
      }
      let pw = '';
      let prev = '';
      while(pw.length < L){
        const ch = pool[randomInt(pool.length)];
        if(noRepeat.checked && ch === prev) continue;
        if(noSeq.checked && prev && isSequential(prev, ch)) continue;
        pw += ch; prev = ch;
      }
      updateStrength(pool.length, L);
      return pw;
    }

    function isSequential(a, b){
      const all = sets.lower + sets.upper + sets.digits;
      const ia = all.indexOf(a), ib = all.indexOf(b);
      return ib === ia + 1; // only checks immediate forward sequence; good enough to reduce obvious patterns
    }

    function updateStrength(poolSize, L){
      const entropy = Math.log2(Math.pow(poolSize, L));
      const pct = Math.max(0, Math.min(100, (entropy/128)*100));
      meterBar.style.width = pct + '%';
      meterBar.style.background = entropy < 40 ? 'var(--danger)' : entropy < 60 ? '#f59e0b' : entropy < 80 ? '#10b981' : 'var(--ok)';
      strengthText.textContent = 'Strength: ' + (entropy < 40 ? 'Weak' : entropy < 60 ? 'Okay' : entropy < 80 ? 'Strong' : 'Excellent');
      entropyText.textContent = 'Entropy: ' + entropy.toFixed(1) + ' bits';
    }

    function copy(text){
      return navigator.clipboard?.writeText(text)
        .catch(async ()=>{
          // fallback
          const ta = document.createElement('textarea');
          ta.value = text; document.body.appendChild(ta); ta.select();
          try { document.execCommand('copy'); } finally { document.body.removeChild(ta); }
        });
    }

    function download(text){
      const blob = new Blob([text + '\n'], {type:'text/plain'});
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url; a.download = 'password.txt'; a.click();
      URL.revokeObjectURL(url);
    }

    function refresh(){
      const pw = generate();
      passwordEl.value = pw;
    }

    // Events
    length.addEventListener('input', ()=>{ lenVal.textContent = length.value; refresh(); });
    [lower,upper,digits,symbols,symbolSet,noAmbig,noRepeat,noSeq].forEach(elm => {
      elm.addEventListener('input', refresh);
      elm.addEventListener('change', refresh);
    });

    refreshBtn.addEventListener('click', refresh);

    copyBtn.addEventListener('click', async ()=>{
      if(!passwordEl.value) refresh();
      await copy(passwordEl.value);
      copyBtn.textContent = 'Copied!';
      setTimeout(()=> copyBtn.textContent = 'Copy', 1200);
    });

    copyMaskedBtn.addEventListener('click', async ()=>{
      passwordEl.type = 'password';
      await copy(passwordEl.value || generate());
      setTimeout(()=> passwordEl.type = 'text', 500);
    });

    passwordEl.addEventListener('click', async ()=>{
      await copy(passwordEl.value);
      passwordEl.select();
    });

    downloadBtn.addEventListener('click', ()=>{
      if(!passwordEl.value) refresh();
      download(passwordEl.value);
    });

    document.addEventListener('keydown', (e)=>{
      if(e.key === 'Enter') { e.preventDefault(); refresh(); }
      if((e.ctrlKey||e.metaKey) && e.key.toLowerCase()==='c' && document.activeElement===passwordEl){
        copy(passwordEl.value);
      }
    });

    // Initial
    refresh();
  </script>
</body>
</html>
