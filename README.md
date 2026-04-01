<!DOCTYPE html>

<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>이관 고객 약속잡기 RP 도우미</title>
<link href="https://fonts.googleapis.com/css2?family=Noto+Serif+KR:wght@400;600;700&family=Noto+Sans+KR:wght@300;400;500;600&display=swap" rel="stylesheet">
<style>
  :root {
    --navy: #1c2b4a;
    --navy-mid: #263d6b;
    --gold: #b8963e;
    --gold-light: #d4ae65;
    --cream: #f6f2ec;
    --text-dark: #1a1a1a;
    --text-mid: #484848;
    --text-soft: #909090;
    --border: #e0d9ce;
    --success: #2e6e4e;
    --call-color: #1c4a8a;
    --sms-color: #4a1c6a;
  }
  * { box-sizing: border-box; margin: 0; padding: 0; }
  body { font-family: 'Noto Sans KR', sans-serif; background: var(--cream); color: var(--text-dark); min-height: 100vh; }

header {
background: linear-gradient(160deg, #1c2b4a 0%, #2a4070 100%);
padding: 30px 28px 26px; position: relative; overflow: hidden;
}
header::before {
content: ‘’; position: absolute; top: -60px; right: -60px;
width: 220px; height: 220px; border-radius: 50%;
background: radial-gradient(circle, rgba(184,150,62,0.2) 0%, transparent 70%);
}
header::after {
content: ‘’; position: absolute; bottom: 0; left: 0; right: 0; height: 2px;
background: linear-gradient(90deg, transparent 0%, var(–gold) 40%, var(–gold-light) 60%, transparent 100%);
}
.header-tag {
display: inline-block; font-size: 10px; letter-spacing: 2.5px;
color: var(–gold-light); text-transform: uppercase; margin-bottom: 10px;
font-weight: 600; border: 1px solid rgba(184,150,62,0.4); padding: 3px 10px; border-radius: 20px;
}
header h1 { font-family: ‘Noto Serif KR’, serif; font-size: 21px; color: #fff; font-weight: 700; line-height: 1.45; }
.header-meta { margin-top: 12px; display: flex; gap: 8px; flex-wrap: wrap; }
.meta-chip { font-size: 11.5px; padding: 4px 10px; border-radius: 20px; background: rgba(255,255,255,0.1); color: rgba(255,255,255,0.75); border: 1px solid rgba(255,255,255,0.15); }

main { max-width: 700px; margin: 0 auto; padding: 22px 18px 64px; }

.progress-wrap { margin-bottom: 20px; }
.progress-bar { height: 3px; background: var(–border); border-radius: 2px; overflow: hidden; }
.progress-fill { height: 100%; background: linear-gradient(90deg, var(–navy), var(–gold)); border-radius: 2px; transition: width 0.5s cubic-bezier(.4,0,.2,1); }
.progress-label { display: flex; justify-content: space-between; margin-top: 8px; }
.progress-label span { font-size: 11px; color: var(–text-soft); }
.progress-label .p-active { color: var(–navy); font-weight: 600; }

.steps { display: flex; align-items: center; background: white; border-radius: 14px; border: 1px solid var(–border); padding: 14px 16px; margin-bottom: 20px; box-shadow: 0 2px 8px rgba(0,0,0,0.05); }
.step-item { flex: 1; display: flex; flex-direction: column; align-items: center; gap: 5px; cursor: pointer; }
.step-dot { width: 30px; height: 30px; border-radius: 50%; display: flex; align-items: center; justify-content: center; font-size: 12px; font-weight: 700; border: 2px solid var(–border); background: white; color: var(–text-soft); transition: all 0.3s; }
.step-item.active .step-dot { background: var(–navy); border-color: var(–navy); color: white; box-shadow: 0 0 0 4px rgba(28,43,74,0.12); }
.step-item.done .step-dot { background: var(–gold); border-color: var(–gold); color: white; }
.step-lbl { font-size: 10.5px; color: var(–text-soft); text-align: center; }
.step-item.active .step-lbl { color: var(–navy); font-weight: 600; }
.step-item.done .step-lbl { color: var(–gold); }
.step-line { flex: 0 0 20px; height: 1px; background: var(–border); margin-bottom: 16px; }

.card { background: white; border-radius: 16px; border: 1px solid var(–border); padding: 24px 22px; margin-bottom: 16px; box-shadow: 0 2px 12px rgba(0,0,0,0.05); animation: fadeUp 0.35s ease; }
@keyframes fadeUp { from { opacity:0; transform:translateY(10px); } to { opacity:1; transform:translateY(0); } }
.card-title { font-family: ‘Noto Serif KR’, serif; font-size: 15px; font-weight: 700; color: var(–navy); margin-bottom: 18px; display: flex; align-items: center; gap: 9px; }
.icon-box { width: 30px; height: 30px; background: var(–navy); border-radius: 8px; display: flex; align-items: center; justify-content: center; font-size: 14px; flex-shrink: 0; }

.situation-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }
.sit-btn { padding: 15px 13px; border: 1.5px solid var(–border); border-radius: 12px; background: white; cursor: pointer; text-align: left; transition: all 0.2s; font-family: ‘Noto Sans KR’, sans-serif; }
.sit-btn:hover { border-color: var(–navy); background: #f0f4fa; }
.sit-btn.selected { border-color: var(–navy); background: #eef1f9; box-shadow: 0 0 0 3px rgba(28,43,74,0.08); }
.sit-btn .s-icon { font-size: 22px; margin-bottom: 7px; display: block; }
.sit-btn .s-title { font-size: 13px; font-weight: 600; color: var(–navy); display: block; }
.sit-btn .s-sub { font-size: 11px; color: var(–text-soft); margin-top: 4px; display: block; line-height: 1.5; }

.principle-list { display: flex; flex-direction: column; gap: 12px; }
.principle-item { display: flex; gap: 12px; align-items: flex-start; }
.p-num { width: 24px; height: 24px; flex-shrink: 0; background: var(–navy); border-radius: 50%; color: white; font-size: 11px; font-weight: 700; display: flex; align-items: center; justify-content: center; margin-top: 2px; }
.p-text { font-size: 13px; line-height: 1.75; color: var(–text-dark); }
.p-text strong { color: var(–navy); display: block; margin-bottom: 2px; }
.p-text span { color: var(–text-mid); }

.script-wrap { background: #f4f7fc; border: 1px solid #d8e0ef; border-radius: 12px; padding: 20px; position: relative; margin-top: 4px; }
.script-wrap.sms-style { background: #f7f0fc; border-color: #ddd0ef; }
.script-lbl { font-size: 10px; letter-spacing: 2px; font-weight: 700; text-transform: uppercase; margin-bottom: 12px; }
.script-lbl.call { color: var(–call-color); }
.script-lbl.sms { color: var(–sms-color); }
.script-body { font-size: 14px; line-height: 1.9; color: var(–text-dark); white-space: pre-line; }
.copy-btn { position: absolute; top: 14px; right: 14px; padding: 5px 12px; background: var(–navy); color: white; border: none; border-radius: 6px; font-size: 11px; cursor: pointer; font-family: ‘Noto Sans KR’, sans-serif; transition: all 0.2s; }
.copy-btn:hover { background: var(–navy-mid); }
.copy-btn.done { background: var(–success); }

.point-box { margin-top: 12px; padding: 13px 15px; background: linear-gradient(135deg, #fffbf0, #fff6e0); border: 1px solid #e8d48a; border-left: 3px solid var(–gold); border-radius: 8px; font-size: 12.5px; color: #5a4710; line-height: 1.75; }
.point-box strong { color: #3d2f05; }

.seq-box { background: #f0f4fa; border: 1px solid #d0daf0; border-radius: 10px; padding: 14px 16px; margin-top: 14px; font-size: 13px; line-height: 1.8; color: var(–text-dark); }
.seq-box .seq-title { font-weight: 600; color: var(–navy); margin-bottom: 6px; font-size: 12.5px; }

.obj-list { display: flex; flex-direction: column; gap: 10px; }
.obj-item { border: 1px solid var(–border); border-radius: 10px; overflow: hidden; }
.obj-q { padding: 14px 16px; background: #f4f6fa; font-size: 13.5px; font-weight: 500; color: var(–text-dark); cursor: pointer; display: flex; align-items: center; justify-content: space-between; transition: background 0.2s; }
.obj-q:hover { background: #e8edf6; }
.obj-q .arr { font-size: 11px; color: var(–text-soft); transition: transform 0.3s; }
.obj-q.open .arr { transform: rotate(180deg); }
.obj-a { display: none; padding: 16px; background: white; border-top: 1px solid var(–border); }
.obj-a.open { display: block; animation: fadeDown 0.25s ease; }
@keyframes fadeDown { from { opacity:0; transform:translateY(-5px); } to { opacity:1; transform:translateY(0); } }
.obj-a-lbl { font-size: 10px; letter-spacing: 2px; color: var(–success); font-weight: 700; margin-bottom: 8px; text-transform: uppercase; }
.obj-a-text { font-size: 13.5px; line-height: 1.85; color: var(–text-dark); white-space: pre-line; }
.obj-tip { margin-top: 10px; padding-top: 10px; border-top: 1px solid var(–border); font-size: 12px; color: var(–text-soft); font-style: italic; }

.flow { display: flex; flex-direction: column; }
.flow-step { display: flex; gap: 14px; align-items: flex-start; position: relative; }
.flow-step:not(:last-child)::before { content: ‘’; position: absolute; left: 16px; top: 34px; width: 2px; height: calc(100% - 18px); background: linear-gradient(to bottom, var(–navy), #c0cce0); }
.f-num { width: 32px; height: 32px; border-radius: 50%; background: var(–navy); color: white; display: flex; align-items: center; justify-content: center; font-size: 13px; font-weight: 700; flex-shrink: 0; position: relative; z-index: 1; }
.f-content { background: #f4f7fc; border: 1px solid #d8e0ef; border-radius: 10px; padding: 14px 16px; flex: 1; margin-bottom: 12px; }
.f-content.sms-style { background: #f7f0fc; border-color: #ddd0ef; }
.f-content.green-style { background: #f0f6ee; border-color: #c0dcc8; }
.f-title { font-size: 13px; font-weight: 600; color: var(–navy); margin-bottom: 5px; }
.f-title.green { color: var(–success); }
.f-desc { font-size: 12.5px; color: var(–text-mid); line-height: 1.75; }
.f-timing { display: inline-block; margin-top: 8px; font-size: 11px; background: var(–navy); color: white; padding: 2px 9px; border-radius: 20px; }
.f-timing.gold { background: var(–gold); }

.content-grid { display: flex; flex-direction: column; gap: 8px; }
.content-item { padding: 13px 14px; background: #f4f7fc; border-radius: 8px; font-size: 13px; line-height: 1.75; }

.nav-row { display: flex; gap: 10px; margin-top: 8px; }
.btn { flex: 1; padding: 14px; border-radius: 10px; font-size: 14px; font-family: ‘Noto Sans KR’, sans-serif; font-weight: 500; cursor: pointer; border: none; transition: all 0.2s; text-align: center; }
.btn-primary { background: var(–navy); color: white; }
.btn-primary:hover { background: var(–navy-mid); transform: translateY(-1px); }
.btn-secondary { background: white; color: var(–navy); border: 1.5px solid var(–navy); }
.btn-secondary:hover { background: #f0f4fa; }

.page { display: none; }
.page.active { display: block; }
.footer-note { text-align: center; font-size: 11.5px; color: var(–text-soft); margin-top: 40px; line-height: 1.85; }

@media (max-width: 460px) { .situation-grid { grid-template-columns: 1fr; } header { padding: 22px 18px 20px; } }
</style>

</head>
<body>

<header>
  <div class="header-tag">Insurance RP Assistant</div>
  <h1>이관 고객 약속잡기<br>RP 도우미</h1>
  <div class="header-meta">
    <span class="meta-chip">📞 전화 + 문자</span>
    <span class="meta-chip">👥 40~50대 중심</span>
    <span class="meta-chip">🎯 청구 발굴 · 신뢰 구축</span>
  </div>
</header>

<main>
  <div class="progress-wrap">
    <div class="progress-bar"><div class="progress-fill" id="pFill" style="width:25%"></div></div>
    <div class="progress-label">
      <span id="pLabel" class="p-active">1단계 · 상황 선택</span>
      <span id="pStep">1 / 4</span>
    </div>
  </div>

  <div class="steps">
    <div class="step-item active" id="sd1" onclick="goPage(1)"><div class="step-dot">1</div><div class="step-lbl">상황</div></div>
    <div class="step-line"></div>
    <div class="step-item" id="sd2" onclick="goPage(2)"><div class="step-dot">2</div><div class="step-lbl">스크립트</div></div>
    <div class="step-line"></div>
    <div class="step-item" id="sd3" onclick="goPage(3)"><div class="step-dot">3</div><div class="step-lbl">거절 대응</div></div>
    <div class="step-line"></div>
    <div class="step-item" id="sd4" onclick="goPage(4)"><div class="step-dot">4</div><div class="step-lbl">접촉 흐름</div></div>
  </div>

  <!-- PAGE 1 -->

  <div class="page active" id="page1">
    <div class="card">
      <div class="card-title"><span class="icon-box">🎯</span> 고객 상황을 선택하세요</div>
      <div class="situation-grid">
        <button class="sit-btn selected" onclick="selectSit('new')" id="sit-new">
          <span class="s-icon">👋</span><span class="s-title">첫 연락</span>
          <span class="s-sub">이관 후 한 번도 연락 안 한 고객</span>
        </button>
        <button class="sit-btn" onclick="selectSit('cold')" id="sit-cold">
          <span class="s-icon">🙅</span><span class="s-title">한 번 거절한 고객</span>
          <span class="s-sub">"바빠요" "괜찮아요" 이미 거절</span>
        </button>
        <button class="sit-btn" onclick="selectSit('warm')" id="sit-warm">
          <span class="s-icon">☕</span><span class="s-title">반응은 있지만 흐지부지</span>
          <span class="s-sub">대화는 됐지만 "나중에요"로 끊김</span>
        </button>
        <button class="sit-btn" onclick="selectSit('long')" id="sit-long">
          <span class="s-icon">📅</span><span class="s-title">장기 미연락</span>
          <span class="s-sub">6개월 이상 연락 없었던 고객</span>
        </button>
      </div>
    </div>

```
<div class="card">
  <div class="card-title"><span class="icon-box">💡</span> 40~50대 고객 접근 포인트</div>
  <div class="principle-list">
    <div class="principle-item">
      <div class="p-num">✓</div>
      <div class="p-text"><strong>손해 회피 동기가 가장 강하다</strong><span>"받을 수 있는 돈을 못 받고 계신 것 같다"는 말이 이 연령대에 가장 빠르게 마음을 엽니다</span></div>
    </div>
    <div class="principle-item">
      <div class="p-num">✓</div>
      <div class="p-text"><strong>문자보다 전화를 신뢰</strong><span>문자로 분위기를 먼저 만들고, 전화로 약속을 확정하는 순서가 타율 최고</span></div>
    </div>
    <div class="principle-item">
      <div class="p-num">✓</div>
      <div class="p-text"><strong>압박받으면 마음이 닫힌다</strong><span>설득하려 하지 말고, 거절 안에서 다음 접점을 만드는 것이 핵심</span></div>
    </div>
    <div class="principle-item">
      <div class="p-num">✓</div>
      <div class="p-text"><strong>신뢰는 첫인상이 아닌 반복에서</strong><span>한 번의 연락보다 가치 있는 정보를 꾸준히 전달하는 것이 약속으로 이어짐</span></div>
    </div>
  </div>
</div>

<div class="nav-row">
  <button class="btn btn-primary" onclick="goPage(2)">스크립트 보기 →</button>
</div>
```

  </div>

  <!-- PAGE 2 -->

  <div class="page" id="page2">
    <div class="card">
      <div class="card-title">
        <span class="icon-box">📞</span> 전화 스크립트
        <span id="sit-badge" style="font-size:11px;padding:2px 9px;background:#eef1f9;color:var(--navy);border-radius:20px;font-weight:500;margin-left:4px;"></span>
      </div>
      <div class="script-wrap">
        <div class="script-lbl call">📞 전화 스크립트</div>
        <button class="copy-btn" onclick="copyText('call-text',this)">복사</button>
        <div class="script-body" id="call-text"></div>
      </div>
      <div class="point-box" id="call-point"></div>
    </div>

```
<div class="card">
  <div class="card-title"><span class="icon-box">💬</span> 전화 전 선발송 문자</div>
  <div class="script-wrap sms-style">
    <div class="script-lbl sms">💬 문자 — 전화 1~2시간 전에 미리 보내세요</div>
    <button class="copy-btn" onclick="copyText('sms-text',this)">복사</button>
    <div class="script-body" id="sms-text"></div>
  </div>
  <div class="seq-box">
    <div class="seq-title">📌 추천 순서 (40~50대 타율 최적화)</div>
    문자 발송 → 1~2시간 후 전화 → "아까 문자 보내드렸는데요"로 자연스럽게 연결<br>
    <span style="font-size:12px;color:var(--text-soft);">고객이 이미 "어, 저 사람 누구지?" 인식한 상태에서 전화를 받게 됩니다.</span>
  </div>
</div>

<div class="card">
  <div class="card-title"><span class="icon-box">⚡</span> 약속 잡는 3원칙</div>
  <div class="principle-list">
    <div class="principle-item">
      <div class="p-num">1</div>
      <div class="p-text"><strong>"받으실 수 있는 보험금이 있을 것 같아서요"</strong><span>40~50대 최강 오프닝. 목적보다 결과를 먼저 말하면 궁금증이 생깁니다</span></div>
    </div>
    <div class="principle-item">
      <div class="p-num">2</div>
      <div class="p-text"><strong>날짜 2개 제시 → 고르게 하기</strong><span>"언제 편하세요?" ❌ → "화요일이나 목요일 중 어떠세요?" ✅</span></div>
    </div>
    <div class="principle-item">
      <div class="p-num">3</div>
      <div class="p-text"><strong>거절 시 다음 연결고리 심기</strong><span>약속 못 잡아도 "그럼 유용한 정보 가끔 문자로 드려도 될까요?"로 끊기지 않게</span></div>
    </div>
  </div>
</div>

<div class="nav-row">
  <button class="btn btn-secondary" onclick="goPage(1)">← 상황 변경</button>
  <button class="btn btn-primary" onclick="goPage(3)">거절 대응 →</button>
</div>
```

  </div>

  <!-- PAGE 3 -->

  <div class="page" id="page3">
    <div class="card">
      <div class="card-title"><span class="icon-box">🛡</span> 자주 나오는 거절 & 대응 멘트</div>
      <div class="obj-list" id="obj-list"></div>
    </div>
    <div class="card">
      <div class="card-title"><span class="icon-box">🧠</span> 거절 대응 핵심 원칙</div>
      <div style="font-size:13.5px;line-height:1.85;color:var(--text-dark);">
        거절을 <strong>설득하려 하지 말고</strong>, 거절 안에서 <strong>다음 접점을 만드세요.</strong><br><br>
        40~50대는 압박받는다고 느끼는 순간 마음이 닫힙니다.<br>
        "그렇군요, 그럼~"으로 자연스럽게 넘기고, 작은 허락(문자 동의, 다음 연락 시기 확정)만 받아도 관계는 유지됩니다.
      </div>
    </div>
    <div class="nav-row">
      <button class="btn btn-secondary" onclick="goPage(2)">← 스크립트</button>
      <button class="btn btn-primary" onclick="goPage(4)">접촉 흐름 →</button>
    </div>
  </div>

  <!-- PAGE 4 -->

  <div class="page" id="page4">
    <div class="card">
      <div class="card-title"><span class="icon-box">🗺</span> 전화+문자 혼합 접촉 흐름</div>
      <div class="flow">
        <div class="flow-step">
          <div class="f-num">1</div>
          <div class="f-content sms-style">
            <div class="f-title">💬 문자 선발송 — 청구 가치 한 줄</div>
            <div class="f-desc">"안녕하세요, 담당으로 새로 배정된 [이름]입니다. 계약 검토 중 혹시 놓치신 청구 건이 있을 것 같아 잠시 후 연락드리겠습니다."<br>짧고 궁금증만 남기기. 길게 쓰지 않습니다.</div>
            <span class="f-timing">D-day 오전</span>
          </div>
        </div>
        <div class="flow-step">
          <div class="f-num">2</div>
          <div class="f-content">
            <div class="f-title">📞 1차 전화 — 약속 제안</div>
            <div class="f-desc">"아까 문자 보내드렸는데요, 고객님 보험에서 받으실 수 있는 건 있는지 확인해드리고 싶어서요. 20분이면 되는데, 화요일이나 목요일 어떠세요?"</div>
            <span class="f-timing">D-day 오후 (문자 후 1~2시간)</span>
          </div>
        </div>
        <div class="flow-step">
          <div class="f-num">3</div>
          <div class="f-content sms-style">
            <div class="f-title">💬 2차 문자 — 새 가치 (약속 미성사 시)</div>
            <div class="f-desc">"고객님, 실손 청구는 3년 안에 하셔야 소멸이 안 됩니다. 오래된 병원비 있으시면 확인해드릴 수 있어요 😊"<br>부담 없이 정보 제공 → 답장 자연스럽게 유도</div>
            <span class="f-timing">D+5~7</span>
          </div>
        </div>
        <div class="flow-step">
          <div class="f-num">4</div>
          <div class="f-content">
            <div class="f-title">📞 2차 전화 — 장소·시간 양보</div>
            <div class="f-desc">"고객님 편하신 곳으로 제가 직접 찾아뵐게요. 회사 근처나 카페 어디든 좋아요. 딱 15분만 내주시면 됩니다."<br>고객이 결정 권한을 갖게 해서 수용률을 높입니다.</div>
            <span class="f-timing">D+10</span>
          </div>
        </div>
        <div class="flow-step">
          <div class="f-num">5</div>
          <div class="f-content green-style">
            <div class="f-title green">🔄 장기 관계 유지 (약속 끝내 안 잡힐 때)</div>
            <div class="f-desc">월 1회 유용 정보 문자 → 갱신·청구 이슈 시 적극 연락<br>"고객님이 필요할 때 제일 먼저 생각나는 담당자"가 목표.<br><span style="font-size:12px;color:var(--text-soft);">포기하지 않으면, 6개월~1년 후 고객이 먼저 연락해오는 경우가 많습니다.</span></div>
            <span class="f-timing gold">매월 1회</span>
          </div>
        </div>
      </div>
    </div>

```
<div class="card">
  <div class="card-title"><span class="icon-box">📨</span> 문자에 쓸 수 있는 가치 메시지 4가지</div>
  <div class="content-grid">
    <div class="content-item">🏥 <strong>실손 청구 소멸 경고</strong><br><span style="color:var(--text-mid);">"병원비는 3년 안에 청구 안 하시면 소멸됩니다. 오래된 영수증 있으시면 확인해드려요."</span></div>
    <div class="content-item">📋 <strong>연말정산 보험료 공제</strong><br><span style="color:var(--text-mid);">"보험료 연말정산 최대 100만원 공제 가능한 거 알고 계세요? 놓치시는 분들이 많아요."</span></div>
    <div class="content-item">⚠️ <strong>갱신 전 사전 안내</strong><br><span style="color:var(--text-mid);">"고객님 보험 갱신 시점이 다가오는데, 갱신 전에 확인해두시면 유리한 부분이 있어요."</span></div>
    <div class="content-item">💰 <strong>중복 보장 정리로 절약</strong><br><span style="color:var(--text-mid);">"보험 여러 개이신 분들 중에 중복 보장 정리하면 보험료 줄이실 수 있는 경우가 있어요."</span></div>
  </div>
</div>

<div class="nav-row">
  <button class="btn btn-secondary" onclick="goPage(3)">← 거절 대응</button>
  <button class="btn btn-primary" onclick="goPage(1)">처음부터 다시</button>
</div>

<div class="footer-note">
  거절은 거부가 아니라 아직 신뢰가 충분하지 않다는 신호입니다.<br>
  접촉을 이어가는 것 자체가 신뢰를 쌓는 과정입니다 🤝
</div>
```

  </div>
</main>

<script>
  let currentSit = 'new';
  const sitLabels = { new:'첫 연락', cold:'거절 후 재접촉', warm:'반응 있지만 흐지부지', long:'장기 미연락' };

  const scripts = {
    new: {
      call: `안녕하세요, [고객명]님. 갑자기 연락드려서 죄송합니다.
저는 이번에 고객님 담당으로 새로 배정된 [이름]이라고 합니다.

다름이 아니라, 처음에 고객님 계약 내용을 확인해보다가요—
혹시 받으실 수 있는 보험금인데 그냥 넘어가신 게 있을 수 있어서요.

오래된 병원비나 청구 안 하신 내역이 있으신지 한번 확인해드리고 싶은데,
20분이면 충분해요. 이번 주 화요일이나 목요일 오후 괜찮으세요?`,
      sms: `안녕하세요, [고객명]님 🙂
이번에 담당으로 새로 배정된 [이름]입니다.

계약 내용 검토 중에 혹시 놓치신 청구 건이 있을 것 같아
잠시 후 전화드리겠습니다.`,
      callPoint: `<strong>🎯 핵심:</strong> "담당자 인사드리려고요" ❌ → "받으실 수 있는 보험금이 있을 것 같아서요" ✅<br><br>40~50대는 손해 회피 동기가 강합니다. "못 받고 넘어간 돈이 있을 수 있다"는 말이 가장 빠르게 마음을 엽니다.`
    },
    cold: {
      call: `[고객명]님, 안녕하세요. 저번에 바쁘실 때 연락드려서 죄송했어요.

오늘은 다른 용건인데요—
고객님처럼 보험을 오래 유지하신 분들 중에 청구 기간이 지나서
그냥 넘기신 병원비가 있으신 경우가 꽤 있거든요.

한 번 확인해드리면, 있으면 바로 청구 도와드리고
없으면 없다고 솔직히 말씀드릴게요.
15분이면 되는데, 한번 기회 주시겠어요?`,
      sms: `[고객명]님, 안녕하세요. [이름]입니다.
지난번에 연락드렸던 거 기억하실지 모르겠어요.

오늘은 고객님 보험에서 혹시 못 챙기신 청구 건 있는지
확인해드리고 싶어서요. 잠시 후 전화드려도 될까요?`,
      callPoint: `<strong>🎯 핵심:</strong> 이전 거절과 <strong>다른 이유</strong>로 다시 접근하는 것이 핵심입니다.<br><br>"또 만나자는 연락"이 아닌 "당신 돈을 찾아드리려는 연락"으로 인식하게 만들면, 이전 거절과 별개의 상황이 됩니다.`
    },
    warm: {
      call: `[고객명]님, 안녕하세요! [이름]입니다.
저번에 한번 얘기 나눴는데 기억하시죠?

다름이 아니라, 고객님 보험 갱신 시점이 슬슬 다가오고 있거든요.
갱신 전에 한번 확인해두시면 유리한 게 있어서요—
지금 내고 계신 보험료에서 줄일 수 있는 것도 있을 수 있고,
못 받으신 청구 건도 같이 확인해드릴 수 있어요.

이번 주 안에 20분만 시간 내주시겠어요?
편하신 날 말씀해주시면 제가 맞출게요.`,
      sms: `[고객명]님, 안녕하세요 😊 [이름]입니다.
저번에 연락드렸는데 그 뒤로 뜸했죠?

고객님 갱신 일정이 다가오고 있어서 미리 챙겨드리려고요.
잠시 후 전화드려도 될까요?`,
      callPoint: `<strong>🎯 핵심:</strong> "나중에요"로 흐지부지된 상황에서 <strong>갱신 일정이라는 새 명분</strong>을 추가했습니다.<br><br>"그냥 한번 봐요" 대신 "갱신 전에 확인해야 한다"는 시간적 이유를 주면 고객이 지금 움직여야 할 이유가 생깁니다.`
    },
    long: {
      call: `[고객명]님, 안녕하세요. 갑자기 연락드려서 놀라셨죠?
저는 이번에 담당으로 배정된 [이름]이라고 합니다.

연락드리기가 조심스럽기도 했는데요—
오래 유지해오신 보험이다 보니, 처음 가입하셨을 때랑
지금 상황이 달라지신 부분이 있을 수 있거든요.

그동안 병원 다니셨는데 청구를 못 하신 게 있으시거나,
안 쓰고 계신 보장이 있으시면 정리해드릴 수 있어요.

부담 없이 한 번만 기회 주시면 감사하겠습니다.`,
      sms: `안녕하세요, [고객명]님.
이번에 담당으로 새로 배정된 [이름]입니다 🙏

오래 유지해오신 보험인데 한 번도 점검을 못 드렸네요.
청구 확인 및 보장 점검 관련해서 잠시 연락드려도 될까요?`,
      callPoint: `<strong>🎯 핵심:</strong> 장기 미연락 고객에게는 <strong>낮은 자세 + 명확한 가치</strong>가 핵심입니다.<br><br>"연락을 못 드렸다"는 인정 + "오래됐으니 한번쯤 확인이 필요하다"는 자연스러운 명분. 죄책감 없이 고객이 수용하기 쉬운 구조입니다.`
    }
  };

  const objections = [
    { q:`🙅 "오래 잘 유지할 건데 왜 만나요?"`, a:`네, 맞아요. 오래 잘 유지하시는 게 최고인데요.\n사실 오래 유지하실수록, 처음 가입하셨을 때 못 청구하고 넘어가신 게 쌓여있는 경우가 많거든요.\n그게 있는지 확인해드리는 게 목적이에요.\n없으면 없다고 말씀드릴게요. 20분이면 됩니다.`, tip:`⭐ 포인트: "잘 유지하시니까 오히려 확인이 필요하다"는 논리 전환` },
    { q:`⏰ "바빠요, 시간이 없어요"`, a:`그렇군요, 바쁘실 때 연락드려서 죄송해요.\n그럼 제가 직접 찾아뵐게요.\n고객님 회사 근처나 편하신 카페 어디든 괜찮아요.\n딱 15분만 내주시면 되는데, 언제가 그나마 나으세요?`, tip:`⭐ 포인트: 시간 단축 + 장소 양보 + 열린 질문으로 고객이 선택하게` },
    { q:`💸 "보험 더 들리려는 거 아니에요?"`, a:`솔직히 말씀드릴게요.\n오히려 줄이는 게 나은 경우도 많아요.\n지금 내고 계신 보험료에서 불필요한 걸 정리해드리는 것도 제 일이거든요.\n추가 가입이 아니라, 지금 가진 보험을 제대로 쓰고 계신지 확인해드리는 거예요.`, tip:`⭐ 포인트: 선제적으로 오해 해소. "줄여드릴 수도 있다"가 핵심` },
    { q:`📞 "전화로 얘기하면 안 돼요?"`, a:`전화로도 말씀드릴 수 있는데요—\n고객님 청구 가능한 건 있는지 확인하려면 계약 내용 직접 보면서 해야 정확하거든요.\n전화로 할 때보다 직접 뵐 때 2~3개씩 더 찾아드리는 경우가 많아요.\n딱 한 번만 시간 내주시면, 그 뒤론 제가 알아서 챙겨드릴게요.`, tip:`⭐ 포인트: 대면이 필요한 구체적 이유 + 이후 편리함 강조` },
    { q:`😶 "나중에 연락주세요"`, a:`네, 알겠습니다. 그럼 언제쯤 연락드리면 될까요?\n다음 달 초? 아니면 이달 말 이후?\n그때 맞춰서 다시 연락드릴게요.\n그 전까지 유용한 정보 있으면 문자로 가끔 드려도 될까요?`, tip:`⭐ 포인트: 시기를 고객에게 결정하게 해서 작은 약속 만들기 + 문자 동의 얻기` },
    { q:`🤷 "담당자 바뀐 거 상관없어요"`, a:`맞아요, 담당자가 바뀌었다고 꼭 만나야 하는 건 아니죠.\n근데 저는 인사드리려는 게 아니라—\n고객님이 받으실 수 있는 보험금을 놓치고 계신 게 있는지 확인해드리고 싶어서요.\n그게 제가 담당으로서 해드릴 수 있는 일이라서요.\n한 번만 기회 주시면 감사하겠습니다.`, tip:`⭐ 포인트: "인사" 목적 부정 → "청구 발굴" 가치로 리프레이밍` }
  ];

  function selectSit(sit) {
    currentSit = sit;
    document.querySelectorAll('.sit-btn').forEach(b => b.classList.remove('selected'));
    document.getElementById('sit-' + sit).classList.add('selected');
  }

  function renderScripts() {
    const s = scripts[currentSit];
    document.getElementById('sit-badge').textContent = sitLabels[currentSit];
    document.getElementById('call-text').textContent = s.call;
    document.getElementById('sms-text').textContent = s.sms;
    document.getElementById('call-point').innerHTML = s.callPoint;
  }

  function renderObjections() {
    document.getElementById('obj-list').innerHTML = objections.map((o, i) => `
      <div class="obj-item">
        <div class="obj-q" onclick="toggleObj(${i},this)"><span>${o.q}</span><span class="arr">▼</span></div>
        <div class="obj-a" id="oa${i}">
          <div class="obj-a-lbl">✅ 이렇게 대응하세요</div>
          <div class="obj-a-text">${o.a}</div>
          <div class="obj-tip">${o.tip}</div>
        </div>
      </div>`).join('');
  }

  function toggleObj(i, el) {
    const a = document.getElementById('oa' + i);
    const isOpen = a.classList.contains('open');
    document.querySelectorAll('.obj-a').forEach(x => x.classList.remove('open'));
    document.querySelectorAll('.obj-q').forEach(x => x.classList.remove('open'));
    if (!isOpen) { a.classList.add('open'); el.classList.add('open'); }
  }

  function copyText(id, btn) {
    const text = document.getElementById(id).textContent;
    navigator.clipboard.writeText(text).then(() => {
      btn.textContent = '복사됨 ✓'; btn.classList.add('done');
      setTimeout(() => { btn.textContent = '복사'; btn.classList.remove('done'); }, 2000);
    });
  }

  const pageLabels = ['','상황 선택','스크립트 확인','거절 대응','접촉 흐름'];

  function goPage(n) {
    if (n === 2) renderScripts();
    if (n === 3) renderObjections();
    document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
    document.getElementById('page' + n).classList.add('active');
    for (let i = 1; i <= 4; i++) {
      const d = document.getElementById('sd' + i);
      d.classList.remove('active','done');
      if (i < n) d.classList.add('done');
      else if (i === n) d.classList.add('active');
    }
    document.getElementById('pFill').style.width = (n * 25) + '%';
    document.getElementById('pLabel').textContent = n + '단계 · ' + pageLabels[n];
    document.getElementById('pStep').textContent = n + ' / 4';
    window.scrollTo({ top: 0, behavior: 'smooth' });
  }

  selectSit('new');
</script>

</body>
</html>