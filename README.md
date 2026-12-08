<!DOCTYPE html>
<html lang="th">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>เกมภารกิจฝึกพูดภาษาจีน</title>
  <style>
    :root {
      --bg: #f3f5f8;
      --card: #ffffff;
      --text: #1e293b;
      --muted: #64748b;
      --teal: #1b8a7a;
      --teal-dark: #13685c;
      --orange: #e85d2a;
      --border: #e2e8f0;
    }

    * { box-sizing: border-box; font-family: 'Sarabun', -apple-system, BlinkMacSystemFont, sans-serif; }
    body {
      margin: 0;
      background: var(--bg);
      color: var(--text);
      display: flex;
      justify-content: center;
      min-height: 100vh;
    }

    .app-container {
      width: 100%;
      max-width: 440px;
      background: var(--card);
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      box-shadow: 0 10px 30px rgba(0,0,0,0.06);
    }

    /* Top Bar */
    .top-bar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 16px 20px;
      border-bottom: 1px solid var(--border);
    }
    .mission-badge {
      background: #e6f4f1;
      color: var(--teal);
      font-weight: 700;
      padding: 6px 14px;
      border-radius: 20px;
      font-size: 14px;
    }
    .score-badge {
      font-size: 14px;
      font-weight: 600;
      color: var(--muted);
    }

    /* Main Card */
    .main-area {
      flex: 1;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      padding: 24px 20px;
      text-align: center;
    }
    .instruction {
      font-size: 15px;
      color: var(--muted);
      margin-bottom: 12px;
    }
    .prompt-text {
      font-size: 36px;
      font-weight: 700;
      color: var(--text);
      margin: 8px 0;
      line-height: 1.3;
    }
    .hint-box {
      min-height: 44px;
      margin-top: 8px;
      font-size: 16px;
      color: var(--teal);
      font-weight: 600;
    }

    /* Mic Button */
    .mic-wrapper {
      margin: 28px 0 16px;
      position: relative;
    }
    .mic-btn {
      width: 96px;
      height: 96px;
      border-radius: 50%;
      border: none;
      background: var(--teal);
      color: #fff;
      font-size: 36px;
      cursor: pointer;
      box-shadow: 0 8px 20px rgba(27, 138, 122, 0.35);
      transition: all 0.2s ease;
      display: flex;
      align-items: center;
      justify-content: center;
    }
    .mic-btn:active { transform: scale(0.95); }
    .mic-btn.listening {
      background: var(--orange);
      box-shadow: 0 0 0 14px rgba(232, 93, 42, 0.2);
      animation: pulse 1.3s infinite;
    }
    @keyframes pulse {
      0% { box-shadow: 0 0 0 0 rgba(232, 93, 42, 0.45); }
      70% { box-shadow: 0 0 0 18px rgba(232, 93, 42, 0); }
      100% { box-shadow: 0 0 0 0 rgba(232, 93, 42, 0); }
    }

    .status-label {
      font-weight: 700;
      font-size: 16px;
      margin-bottom: 6px;
    }
    .heard-text {
      font-size: 14px;
      color: var(--muted);
      min-height: 22px;
      background: #f8fafc;
      padding: 6px 14px;
      border-radius: 12px;
      margin-top: 8px;
    }

    /* Success Banner */
    .success-panel {
      display: none;
      background: #ecfdf5;
      border: 1px solid #a7f3d0;
      border-radius: 16px;
      padding: 16px;
      width: 100%;
      margin-top: 16px;
    }
    .success-panel.show { display: block; }
    .success-title {
      color: #059669;
      font-weight: 800;
      font-size: 18px;
      margin-bottom: 4px;
    }
    .next-btn {
      margin-top: 12px;
      width: 100%;
      padding: 12px;
      border: none;
      border-radius: 12px;
      background: var(--teal);
      color: white;
      font-size: 16px;
      font-weight: 700;
      cursor: pointer;
    }

    /* Bottom Controls */
    .bottom-bar {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 10px;
      padding: 16px 20px 24px;
      border-top: 1px solid var(--border);
      background: #fafafa;
    }
    .tool-btn {
      padding: 10px 8px;
      border: 1px solid var(--border);
      border-radius: 12px;
      background: #fff;
      color: var(--text);
      font-size: 13px;
      font-weight: 600;
      cursor: pointer;
    }
    .tool-btn:hover { background: #f1f5f9; }
  </style>
</head>
<body>

<div class="app-container">
  <div class="top-bar">
    <div class="mission-badge" id="missionBadge">ภารกิจที่ 1 / 5</div>
    <div class="score-badge" id="scoreBadge">ผ่านแล้ว: 0 ด่าน</div>
  </div>

  <div class="main-area">
    <div class="instruction" id="instructionText">พูดประโยคนี้เป็นภาษาจีน</div>
    <div class="prompt-text" id="promptText">สวัสดี</div>
    <div class="hint-box" id="hintBox"></div>

    <div class="mic-wrapper">
      <button class="mic-btn" id="micBtn" onclick="toggleMic()">🎙️</button>
    </div>
    <div class="status-label" id="statusLabel">กดไมค์เพื่อพูด</div>
    <div class="heard-text" id="heardText">ระบบจะแสดงคำที่ได้ยินตรงนี้...</div>

    <div class="success-panel" id="successPanel">
      <div class="success-title">โจมตีสำเร็จ! ออกเสียงถูกต้อง</div>
      <div id="answerDetail" style="font-size:14px; color:#065f46;"></div>
      <button class="next-btn" onclick="nextMission()">ด่านถัดไป ➔</button>
    </div>
  </div>

  <div class="bottom-bar">
    <button class="tool-btn" onclick="speakAnswer()">🔊 ฟังเสียงต้นแบบ</button>
    <button class="tool-btn" onclick="toggleHint()">💡 ดูคำตอบ</button>
    <button class="tool-btn" onclick="nextMission()">⏭️ ข้ามด่าน</button>
  </div>
</div>

<script>
  // รายการด่านภารกิจ (สามารถเพิ่มหรือแก้ไขโจทย์ได้ที่นี่)
  const missions = [
    {
      type: "translate",
      instruction: "พูดประโยคนี้เป็นภาษาจีน",
      prompt: "สวัสดี",
      targetZh: "你好",
      pinyin: "Nǐ hǎo"
    },
    {
      type: "translate",
      instruction: "พูดประโยคนี้เป็นภาษาจีน",
      prompt: "ฉันรักคุณ",
      targetZh: "我爱你",
      pinyin: "Wǒ ài nǐ"
    },
    {
      type: "read",
      instruction: "อ่านออกเสียงประโยคภาษาจีนนี้",
      prompt: "今天天气很好",
      targetZh: "今天天气很好",
      pinyin: "Jīntiān tiānqì hěn hǎo (วันนี้อากาศดีมาก)"
    },
    {
      type: "translate",
      instruction: "พูดประโยคนี้เป็นภาษาจีน",
      prompt: "ขอบคุณมาก",
      targetZh: "非常感谢",
      pinyin: "Fēicháng gǎnxiè"
    },
    {
      type: "read",
      instruction: "อ่านออกเสียงประโยคภาษาจีนนี้",
      prompt: "我想学习汉语",
      targetZh: "我想学习汉语",
      pinyin: "Wǒ xiǎng xuéxí Hànyǔ (ฉันอยากเรียนภาษาจีน)"
    }
  ];

  let currentIdx = 0;
  let score = 0;
  let isListening = false;
  let recognition = null;

  // ตั้งค่า Web Speech API (SpeechRecognition)
  const SpeechRecognition = window.SpeechRecognition || window.webkitSpeechRecognition;
  if (SpeechRecognition) {
    recognition = new SpeechRecognition();
    recognition.lang = 'zh-CN';
    recognition.interimResults = true;
    recognition.maxAlternatives = 1;

    recognition.onstart = () => {
      isListening = true;
      document.getElementById('micBtn').classList.add('listening');
      document.getElementById('statusLabel').textContent = 'กำลังฟัง...';
      document.getElementById('statusLabel').style.color = '#e85d2a';
    };

    recognition.onresult = (event) => {
      let transcript = '';
      for (let i = event.resultIndex; i < event.results.length; ++i) {
        transcript += event.results[i][0].transcript;
      }
      // ลบเครื่องหมายวรรคตอนออกเพื่อเทียบคำง่ายขึ้น
      const cleanHeard = transcript.replace(/[。，！？、\s]/g, '');
      const cleanTarget = missions[currentIdx].targetZh.replace(/[。，！？、\s]/g, '');

      document.getElementById('heardText').textContent = `ได้ยินว่า: "${cleanHeard}"`;

      if (cleanHeard.includes(cleanTarget)) {
        recognition.stop();
        handleSuccess();
      }
    };

    recognition.onerror = (event) => {
      document.getElementById('heardText').textContent = `เกิดข้อผิดพลาด: ${event.error} (กรุณาอนุญาตใช้ไมค์)`;
      resetMicUI();
    };

    recognition.onend = () => {
      resetMicUI();
    };
  } else {
    alert('เบราว์เซอร์นี้ไม่รองรับการรับเสียง กรุณาเปิดผ่าน Google Chrome หรือ Safari');
  }

  function resetMicUI() {
    isListening = false;
    document.getElementById('micBtn').classList.remove('listening');
    document.getElementById('statusLabel').textContent = 'กดไมค์เพื่อพูด';
    document.getElementById('statusLabel').style.color = '#1e293b';
  }

  function toggleMic() {
    if (!recognition) return;
    if (isListening) {
      recognition.stop();
    } else {
      document.getElementById('successPanel').classList.remove('show');
      recognition.start();
    }
  }

  function loadMission() {
    const m = missions[currentIdx];
    document.getElementById('missionBadge').textContent = `ภารกิจที่ ${currentIdx + 1} / ${missions.length}`;
    document.getElementById('instructionText').textContent = m.instruction;
    document.getElementById('promptText').textContent = m.prompt;
    document.getElementById('hintBox').textContent = '';
    document.getElementById('heardText').textContent = 'ระบบจะแสดงคำที่ได้ยินตรงนี้...';
    document.getElementById('successPanel').classList.remove('show');
  }

  function handleSuccess() {
    const panel = document.getElementById('successPanel');
    if (!panel.classList.contains('show')) {
      score++;
      document.getElementById('scoreBadge').textContent = `ผ่านแล้ว: ${score} ด่าน`;
    }
    const m = missions[currentIdx];
    document.getElementById('answerDetail').textContent = `${m.targetZh} (${m.pinyin})`;
    panel.classList.add('show');
  }

  function nextMission() {
    currentIdx = (currentIdx + 1) % missions.length;
    loadMission();
  }

  function toggleHint() {
    const m = missions[currentIdx];
    const hintBox = document.getElementById('hintBox');
    hintBox.textContent = hintBox.textContent ? '' : `${m.targetZh} • ${m.pinyin}`;
  }

  function speakAnswer() {
    const m = missions[currentIdx];
    window.speechSynthesis.cancel();
    const utterance = new SpeechSynthesisUtterance(m.targetZh);
    utterance.lang = 'zh-CN';
    utterance.rate = 0.85;
    window.speechSynthesis.speak(utterance);
  }

  loadMission();
</script>
</body>
</html>
