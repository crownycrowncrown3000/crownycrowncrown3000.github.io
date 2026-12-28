```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Link Lock Converter (Code + CAPTCHA)</title>
  <style>
    :root {
      --bg: #0f1117;
      --panel: #171a24;
      --panel-2: #1f2433;
      --text: #eef1f7;
      --muted: #9aa3b8;
      --accent: #6c8cff;
      --accent-hover: #5778f5;
      --border: #2b3145;
      --ok: #34d399;
      --err: #f87171;
    }
    * { box-sizing: border-box; }
    body {
      margin: 0;
      min-height: 100vh;
      font-family: ui-sans-serif, system-ui, -apple-system, Segoe UI, Roboto, sans-serif;
      background: radial-gradient(circle at top, #1b2136, var(--bg) 55%);
      color: var(--text);
      display: grid;
      place-items: center;
      padding: 24px;
    }
    .card {
      width: 100%;
      max-width: 600px;
      background: var(--panel);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 28px;
      box-shadow: 0 20px 60px rgba(0, 0, 0, 0.45);
    }
    h1 { margin: 0 0 6px; font-size: 1.4rem; }
    p.sub { margin: 0 0 22px; color: var(--muted); font-size: 0.94rem; line-height: 1.45; }
    label { display: block; font-size: 0.85rem; color: var(--muted); margin-bottom: 6px; }
    input[type="url"],
    input[type="password"],
    input[type="text"],
    select {
      width: 100%;
      padding: 12px 14px;
      border-radius: 10px;
      border: 1px solid var(--border);
      background: var(--panel-2);
      color: var(--text);
      font-size: 0.98rem;
      outline: none;
    }
    input:focus, select:focus { border-color: var(--accent); }
    .field { margin-bottom: 16px; }
    .seg {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 6px;
      background: var(--panel-2);
      padding: 4px;
      border-radius: 10px;
      border: 1px solid var(--border);
    }
    .seg.two { grid-template-columns: repeat(3, 1fr); }
    .seg button {
      border: 0;
      background: transparent;
      color: var(--muted);
      padding: 9px 8px;
      border-radius: 7px;
      font-weight: 600;
      font-size: 0.88rem;
      cursor: pointer;
    }
    .seg button.active { background: var(--accent); color: #fff; }
    .row { display: flex; gap: 10px; align-items: center; }
    .row input { flex: 1; }
    .btn {
      border: 0;
      border-radius: 10px;
      padding: 11px 14px;
      font-weight: 600;
      cursor: pointer;
      background: var(--panel-2);
      color: var(--text);
      border: 1px solid var(--border);
    }
    .btn.primary {
      width: 100%;
      background: var(--accent);
      border-color: var(--accent);
      color: #fff;
      padding: 13px;
      font-size: 1rem;
      margin-top: 6px;
    }
    .btn.primary:hover { background: var(--accent-hover); }
    .box-soft {
      background: var(--panel-2);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 14px;
      margin-bottom: 16px;
    }
    .hidden { display: none; }
    .out {
      margin-top: 20px;
      padding-top: 18px;
      border-top: 1px solid var(--border);
      display: none;
    }
    .out.show { display: block; }
    textarea {
      width: 100%;
      height: 120px;
      border-radius: 10px;
      border: 1px solid var(--border);
      background: var(--panel-2);
      color: var(--text);
      padding: 10px;
      font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
      font-size: 0.8rem;
      resize: vertical;
    }
    .actions { display: flex; gap: 10px; margin-top: 10px; flex-wrap: wrap; }
    .msg { font-size: 0.88rem; margin-top: 10px; min-height: 1.2em; }
    .ok { color: var(--ok); }
    .err { color: var(--err); }
    .note { font-size: 0.8rem; color: var(--muted); margin-top: 6px; line-height: 1.35; }
  </style>
</head>
<body>
  <main class="card">
    <h1>Link Lock Converter</h1>
    <p class="sub">Wrap any link in a standalone HTML lock page with a PIN, password, passcode, CAPTCHA, or both.</p>

    <form id="converterForm">
      <div class="field">
        <label for="targetUrl">Target Link (URL)</label>
        <input id="targetUrl" type="url" placeholder="https://example.com/your-page" required />
      </div>

      <div class="field">
        <label>Protection Layer</label>
        <div class="seg" role="group" aria-label="Protection Layer">
          <button type="button" id="layerBoth" class="active">Code + CAPTCHA</button>
          <button type="button" id="layerCode">Code Only</button>
          <button type="button" id="layerCaptcha">CAPTCHA Only</button>
        </div>
      </div>

      <div id="codeSection" class="box-soft">
        <div class="field">
          <label>Code Type</label>
          <div class="seg two" role="group" aria-label="Code Type">
            <button type="button" id="codePin" class="active">PIN</button>
            <button type="button" id="codePassword">Password</button>
            <button type="button" id="codePasscode">Passcode</button>
          </div>
        </div>
        <div class="field" style="margin-bottom:0;">
          <label id="codeLabel" for="passcode">Custom PIN</label>
          <div class="row">
            <input id="passcode" type="password" inputmode="numeric" autocomplete="off" placeholder="e.g. 4829" />
            <button type="button" class="btn" id="toggleVis">Show</button>
          </div>
        </div>
      </div>

      <div id="captchaSection" class="box-soft">
        <div class="field" style="margin-bottom:0;">
          <label for="captchaType">CAPTCHA Style</label>
          <select id="captchaType">
            <option value="canvas">Distorted Text CAPTCHA (Canvas)</option>
            <option value="math">Math Challenge CAPTCHA</option>
          </select>
          <div class="note">Client-side CAPTCHAs add bot friction in static HTML files; combine with a code for real encryption.</div>
        </div>
      </div>

      <div class="field">
        <label for="titleText">Optional Lock Screen Title</label>
        <input id="titleText" type="text" placeholder="Protected Link" />
      </div>

      <button class="btn primary" type="submit">Convert &amp; Generate Locked HTML</button>
      <div id="statusMsg" class="msg"></div>
    </form>

    <section id="outputSection" class="out">
      <label for="htmlOutput">Generated Locked HTML</label>
      <textarea id="htmlOutput" readonly></textarea>
      <div class="actions">
        <button type="button" class="btn" id="downloadBtn">Download .html</button>
        <button type="button" class="btn" id="copyHtmlBtn">Copy HTML</button>
        <button type="button" class="btn" id="copyDataUrlBtn">Copy Data-URL Link</button>
      </div>
    </section>
  </main>

  <script>
    const enc = new TextEncoder();
    let layer = "both"; // "both" | "code" | "captcha"
    let codeType = "pin"; // "pin" | "password" | "passcode"
    let latestHtml = "";

    const codeSection = document.getElementById("codeSection");
    const captchaSection = document.getElementById("captchaSection");
    const passcodeInput = document.getElementById("passcode");
    const codeLabel = document.getElementById("codeLabel");
    const toggleVisBtn = document.getElementById("toggleVis");
    const statusMsg = document.getElementById("statusMsg");
    const outputSection = document.getElementById("outputSection");
    const htmlOutput = document.getElementById("htmlOutput");

    const layerBtns = {
      both: document.getElementById("layerBoth"),
      code: document.getElementById("layerCode"),
      captcha: document.getElementById("layerCaptcha")
    };
    const codeBtns = {
      pin: document.getElementById("codePin"),
      password: document.getElementById("codePassword"),
      passcode: document.getElementById("codePasscode")
    };

    function setLayer(next) {
      layer = next;
      Object.entries(layerBtns).forEach(([k, b]) => b.classList.toggle("active", k === next));
      const usesCode = next === "both" || next === "code";
      const usesCaptcha = next === "both" || next === "captcha";
      codeSection.classList.toggle("hidden", !usesCode);
      captchaSection.classList.toggle("hidden", !usesCaptcha);
      passcodeInput.required = usesCode;
    }

    function setCodeType(next) {
      codeType = next;
      Object.entries(codeBtns).forEach(([k, b]) => b.classList.toggle("active", k === next));
      if (next === "pin") {
        codeLabel.textContent = "Custom PIN";
        passcodeInput.inputMode = "numeric";
        passcodeInput.placeholder = "e.g. 4829";
      } else if (next === "password") {
        codeLabel.textContent = "Custom Password";
        passcodeInput.inputMode = "text";
        passcodeInput.placeholder = "Enter a password";
      } else {
        codeLabel.textContent = "Custom Passcode";
        passcodeInput.inputMode = "text";
        passcodeInput.placeholder = "Enter a passcode (letters, numbers, or symbols)";
      }
      passcodeInput.value = "";
    }

    Object.entries(layerBtns).forEach(([k, b]) => b.addEventListener("click", () => setLayer(k)));
    Object.entries(codeBtns).forEach(([k, b]) => b.addEventListener("click", () => setCodeType(k)));

    toggleVisBtn.addEventListener("click", () => {
      const hidden = passcodeInput.type === "password";
      passcodeInput.type = hidden ? "text" : "password";
      toggleVisBtn.textContent = hidden ? "Hide" : "Show";
    });

    function toBase64(bytes) {
      let bin = "";
      for (let i = 0; i < bytes.length; i++) bin += String.fromCharCode(bytes[i]);
      return btoa(bin);
    }

    async function encryptUrl(url, secret) {
      const salt = crypto.getRandomValues(new Uint8Array(16));
      const iv = crypto.getRandomValues(new Uint8Array(12));
      const keyMaterial = await crypto.subtle.importKey("raw", enc.encode(secret), "PBKDF2", false, ["deriveKey"]);
      const key = await crypto.subtle.deriveKey(
        { name: "PBKDF2", salt, iterations: 250000, hash: "SHA-256" },
        keyMaterial,
        { name: "AES-GCM", length: 256 },
        false,
        ["encrypt"]
      );
      const cipher = await crypto.subtle.encrypt({ name: "AES-GCM", iv }, key, enc.encode(url));
      return { salt: toBase64(salt), iv: toBase64(iv), data: toBase64(new Uint8Array(cipher)) };
    }

    function escapeHtml(s) {
      return s.replace(/[&<>"']/g, (c) => ({
        "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;"
      }[c]));
    }

    function buildLockedPage(cfg) {
      const safeTitle = escapeHtml(cfg.title || "Protected Link");
      const configJson = JSON.stringify({
        layer: cfg.layer,
        codeType: cfg.codeType,
        captchaType: cfg.captchaType,
        encrypted: cfg.encrypted || null,
        plainUrlB64: cfg.plainUrlB64 || null
      });

      return `<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>${safeTitle}</title>
  <style>
    body {
      margin: 0; min-height: 100vh; display: grid; place-items: center;
      font-family: ui-sans-serif, system-ui, sans-serif;
      background: #0f1117; color: #eef1f7; padding: 20px;
    }
    .box {
      width: 100%; max-width: 400px; background: #171a24;
      border: 1px solid #2b3145; border-radius: 14px; padding: 24px;
      text-align: center;
    }
    h1 { margin: 0 0 8px; font-size: 1.25rem; }
    p { margin: 0 0 16px; color: #9aa3b8; font-size: 0.92rem; }
    input {
      width: 100%; padding: 12px; border-radius: 10px; box-sizing: border-box;
      border: 1px solid #2b3145; background: #1f2433; color: #eef1f7;
      font-size: 1rem; text-align: center; margin-bottom: 12px;
    }
    .captcha-box {
      background: #1f2433; border: 1px solid #2b3145; border-radius: 10px;
      padding: 10px; margin-bottom: 12px;
    }
    .captcha-top { display: flex; gap: 8px; align-items: center; justify-content: center; }
    canvas { border-radius: 6px; background: #101420; }
    .math-q { font-size: 1.15rem; font-weight: 700; padding: 10px 6px; flex: 1; }
    .refresh {
      padding: 8px 10px; border-radius: 8px; border: 1px solid #2b3145;
      background: #272e42; color: #eef1f7; cursor: pointer; font-size: 0.85rem;
    }
    button.main {
      width: 100%; padding: 12px; border: 0; border-radius: 10px;
      background: #6c8cff; color: #fff; font-weight: 600; font-size: 1rem; cursor: pointer;
    }
    .err { color: #f87171; font-size: 0.88rem; margin-top: 10px; min-height: 1.2em; }
    .hidden { display: none; }
  </style>
</head>
<body>
  <form class="box" id="unlockForm">
    <h1>${safeTitle}</h1>
    <p id="subtitle">Complete the verification to open this link.</p>

    <div id="codeWrap" class="hidden">
      <input id="codeInput" type="password" autocomplete="off" />
    </div>

    <div id="captchaWrap" class="captcha-box hidden">
      <div class="captcha-top">
        <canvas id="captchaCanvas" width="180" height="52"></canvas>
        <div id="mathQuestion" class="math-q hidden"></div>
        <button type="button" class="refresh" id="refreshCaptcha">New</button>
      </div>
      <input id="captchaInput" type="text" autocomplete="off" placeholder="Enter CAPTCHA" style="margin-top:10px;margin-bottom:0;" />
    </div>

    <button class="main" type="submit">Unlock &amp; Continue</button>
    <div class="err" id="err"></div>
  </form>

  <script>
    const CFG = ${configJson};
    const dec = new TextDecoder();
    const enc = new TextEncoder();
    const usesCode = CFG.layer === "both" || CFG.layer === "code";
    const usesCaptcha = CFG.layer === "both" || CFG.layer === "captcha";

    const codeWrap = document.getElementById("codeWrap");
    const codeInput = document.getElementById("codeInput");
    const captchaWrap = document.getElementById("captchaWrap");
    const captchaCanvas = document.getElementById("captchaCanvas");
    const mathQuestion = document.getElementById("mathQuestion");
    const captchaInput = document.getElementById("captchaInput");
    const subtitle = document.getElementById("subtitle");
    const errEl = document.getElementById("err");

    let expectedCaptcha = "";

    if (usesCode) {
      codeWrap.classList.remove("hidden");
      if (CFG.codeType === "pin") {
        codeInput.inputMode = "numeric";
        codeInput.pattern = "[0-9]*";
        codeInput.placeholder = "Enter PIN";
      } else if (CFG.codeType === "password") {
        codeInput.placeholder = "Enter password";
      } else {
        codeInput.placeholder = "Enter passcode";
      }
    }

    function makeCaptcha() {
      captchaInput.value = "";
      if (CFG.captchaType === "math") {
        captchaCanvas.classList.add("hidden");
        mathQuestion.classList.remove("hidden");
        const a = Math.floor(Math.random() * 9) + 2;
        const b = Math.floor(Math.random() * 9) + 1;
        expectedCaptcha = String(a + b);
        mathQuestion.textContent = a + " + " + b + " = ?";
      } else {
        mathQuestion.classList.add("hidden");
        captchaCanvas.classList.remove("hidden");
        const chars = "ABCDEFGHJKLMNPQRSTUVWXYZ23456789";
        let text = "";
        for (let i = 0; i < 6; i++) text += chars[Math.floor(Math.random() * chars.length)];
        expectedCaptcha = text;

        const ctx = captchaCanvas.getContext("2d");
        ctx.clearRect(0, 0, captchaCanvas.width, captchaCanvas.height);
        ctx.fillStyle = "#101420";
        ctx.fillRect(0, 0, captchaCanvas.width, captchaCanvas.height);
        for (let i = 0; i < 6; i++) {
          ctx.strokeStyle = "rgba(108,140,255,0.35)";
          ctx.beginPath();
          ctx.moveTo(Math.random() * 180, Math.random() * 52);
          ctx.lineTo(Math.random() * 180, Math.random() * 52);
          ctx.stroke();
        }
        for (let i = 0; i < text.length; i++) {
          ctx.save();
          ctx.translate(22 + i * 24, 33);
          ctx.rotate((Math.random() - 0.5) * 0.45);
          ctx.font = "bold 24px ui-monospace, monospace";
          ctx.fillStyle = "#eef1f7";
          ctx.fillText(text[i], 0, 0);
          ctx.restore();
        }
      }
    }

    if (usesCaptcha) {
      captchaWrap.classList.remove("hidden");
      makeCaptcha();
      document.getElementById("refreshCaptcha").addEventListener("click", makeCaptcha);
    }

    if (usesCode && usesCaptcha) subtitle.textContent = "Enter your " + CFG.codeType + " and complete the CAPTCHA.";
    else if (usesCode) subtitle.textContent = "Enter your " + CFG.codeType + " to continue.";
    else subtitle.textContent = "Complete the CAPTCHA to continue.";

    function fromBase64(b64) {
      const bin = atob(b64);
      const out = new Uint8Array(bin.length);
      for (let i = 0; i < bin.length; i++) out[i] = bin.charCodeAt(i);
      return out;
    }

    document.getElementById("unlockForm").addEventListener("submit", async (e) => {
      e.preventDefault();
      errEl.textContent = "";

      if (usesCaptcha && captchaInput.value.trim().toUpperCase() !== expectedCaptcha.toUpperCase()) {
        errEl.textContent = "CAPTCHA check failed. Try again.";
        makeCaptcha();
        return;
      }

      try {
        let url = "";
        if (usesCode) {
          const secret = codeInput.value;
          const p = CFG.encrypted;
          const keyMaterial = await crypto.subtle.importKey("raw", enc.encode(secret), "PBKDF2", false, ["deriveKey"]);
          const key = await crypto.subtle.deriveKey(
            { name: "PBKDF2", salt: fromBase64(p.salt), iterations: 250000, hash: "SHA-256" },
            keyMaterial,
            { name: "AES-GCM", length: 256 },
            false,
            ["decrypt"]
          );
          const plain = await crypto.subtle.decrypt(
            { name: "AES-GCM", iv: fromBase64(p.iv) },
            key,
            fromBase64(p.data)
          );
          url = dec.decode(plain);
        } else {
          url = dec.decode(fromBase64(CFG.plainUrlB64));
        }

        if (!/^https?:\\/\\//i.test(url)) throw new Error("Invalid URL");
        window.location.replace(url);
      } catch {
        errEl.textContent = "Incorrect " + CFG.codeType + ".";
      }
    });
  <\/script>
</body>
</html>`;
    }

    document.getElementById("converterForm").addEventListener("submit", async (e) => {
      e.preventDefault();
      statusMsg.className = "msg";
      statusMsg.textContent = "";

      const rawUrl = document.getElementById("targetUrl").value.trim();
      const title = document.getElementById("titleText").value.trim();
      const captchaType = document.getElementById("captchaType").value;
      const usesCode = layer === "both" || layer === "code";

      let parsed;
      try {
        parsed = new URL(rawUrl);
        if (!["http:", "https:"].includes(parsed.protocol)) throw new Error();
      } catch {
        statusMsg.className = "msg err";
        statusMsg.textContent = "Please enter a valid http:// or https:// URL.";
        return;
      }

      let encrypted = null;
      let plainUrlB64 = null;

      if (usesCode) {
        const secret = passcodeInput.value;
        if (!secret) {
          statusMsg.className = "msg err";
          statusMsg.textContent = "Please enter a code.";
          return;
        }
        if (codeType === "pin" && !/^\d+$/.test(secret)) {
          statusMsg.className = "msg err";
          statusMsg.textContent = "PIN mode requires digits only (0-9).";
          return;
        }
        encrypted = await encryptUrl(parsed.toString(), secret);
      } else {
        plainUrlB64 = toBase64(enc.encode(parsed.toString()));
      }

      latestHtml = buildLockedPage({ title, layer, codeType, captchaType, encrypted, plainUrlB64 });
      htmlOutput.value = latestHtml;
      outputSection.classList.add("show");
      statusMsg.className = "msg ok";
      statusMsg.textContent = `Generated (${layer.toUpperCase()}${usesCode ? " · " + codeType.toUpperCase() : ""}).`;
    });

    document.getElementById("downloadBtn").addEventListener("click", () => {
      if (!latestHtml) return;
      const blob = new Blob([latestHtml], { type: "text/html;charset=utf-8" });
      const a = document.createElement("a");
      a.href = URL.createObjectURL(blob);
      a.download = "protected-link.html";
      a.click();
      URL.revokeObjectURL(a.href);
    });

    document.getElementById("copyHtmlBtn").addEventListener("click", async () => {
      if (!latestHtml) return;
      await navigator.clipboard.writeText(latestHtml);
      statusMsg.className = "msg ok";
      statusMsg.textContent = "Locked HTML copied to clipboard.";
    });

    document.getElementById("copyDataUrlBtn").addEventListener("click", async () => {
      if (!latestHtml) return;
      const dataUrl = "data:text/html;charset=utf-8," + encodeURIComponent(latestHtml);
      await navigator.clipboard.writeText(dataUrl);
      statusMsg.className = "msg ok";
      statusMsg.textContent = "Data URL copied.";
    });
  </script>
</body>
</html>
```
