[index.html](https://github.com/user-attachments/files/36821332/index.html)
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1.0">
<title>EvaST</title>
<style>
:root{--bg:#0d091a;--app:#150f29;--hdr:#1f163d;--card:#271c4d;--txt:#ffffff;--sub:#bca8eb;--acc:#9d4edd;--brd:#3c2a73;--me:#7b2cbf;--me-txt:#ffffff;--other:#241947;--sb:#3c2a73}
body.t-lav{--bg:#dcd0ff;--app:#ede6ff;--hdr:#e2d6ff;--card:#ffffff;--txt:#231645;--sub:#6c589e;--acc:#7b2cbf;--brd:#cbb8ff;--me:#8338ec;--me-txt:#ffffff;--other:#f3edff;--sb:#bba3ff}
body.t-black{--bg:#000000;--app:#09090d;--hdr:#12121a;--card:#1a1a24;--txt:#ffffff;--sub:#8e8ea0;--acc:#a855f7;--brd:#2a2a38;--me:#7e22ce;--me-txt:#ffffff;--other:#1e1e2a;--sb:#2d2d3d}
body.t-white{--bg:#eef0f5;--app:#ffffff;--hdr:#f7f8fa;--card:#f2f3f7;--txt:#111111;--sub:#666666;--acc:#8338ec;--brd:#e0e2eb;--me:#8338ec;--me-txt:#ffffff;--other:#f0f1f5;--sb:#d0d3e0}
*{box-sizing:border-box;margin:0;padding:0;font-family:-apple-system,BlinkMacSystemFont,"SF Pro Text",system-ui,sans-serif;-webkit-tap-highlight-color:transparent;scrollbar-width:thin;scrollbar-color:var(--sb) transparent}
*::-webkit-scrollbar{width:5px;height:5px}*::-webkit-scrollbar-thumb{background:var(--sb);border-radius:10px}
.emo,.m-stk,#stk-bar span,.ava,.st-in,.c-ava{font-family:"Apple Color Emoji","Segoe UI Emoji","Noto Color Emoji",sans-serif;filter:drop-shadow(0 2px 4px rgba(0,0,0,.22))}
body{background:var(--bg);color:var(--txt);display:flex;justify-content:center;height:100dvh;overflow:hidden}
.app{width:100%;max-width:460px;background:var(--app);height:100%;display:flex;flex-direction:column;position:relative;box-shadow:0 0 40px rgba(0,0,0,.4)}
#splash{position:absolute;inset:0;background:#0d091a;z-index:99;display:flex;align-items:center;justify-content:center;transition:opacity .45s ease}
#splash.hide{opacity:0;pointer-events:none}
.sp-title{font-size:54px;font-weight:900;letter-spacing:4px;background:linear-gradient(135deg,#f3e8ff,#a855f7,#6366f1);-webkit-background-clip:text;-webkit-text-fill-color:transparent;animation:springIn .6s ease}
@keyframes springIn{from{opacity:0;transform:scale(.85)}to{opacity:1;transform:scale(1)}}
@keyframes msgPop{from{opacity:0;transform:translateY(12px) scale(.95)}to{opacity:1;transform:translateY(0) scale(1)}}
@keyframes pageSlide{from{opacity:0;transform:translateX(26px)}to{opacity:1;transform:translateX(0)}}
.hdr{background:var(--hdr);padding:12px 15px;display:flex;align-items:center;gap:8px;border-bottom:1px solid var(--brd);flex-shrink:0}
.scr{display:none;flex-direction:column;flex-grow:1;overflow:hidden}.scr.act{display:flex;animation:pageSlide .28s cubic-bezier(.22,1,.36,1)}
.box{padding:15px;display:flex;flex-direction:column;gap:11px;overflow-y:auto;flex-grow:1}
.lang-row,.set-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:6px;width:100%}.set-grid{grid-template-columns:1fr 1fr;gap:8px}
.l-btn,.th-opt,.ico-btn{padding:8px 6px;background:var(--card);border:2px solid var(--brd);border-radius:16px;color:var(--txt);font-size:12px;font-weight:700;cursor:pointer;text-align:center;transition:.15s}
.l-btn.sel,.th-opt.sel{border-color:var(--acc);background:var(--other)}
.avas{display:grid;grid-template-columns:repeat(5,1fr);gap:8px;width:100%}
.ava{font-size:23px;padding:7px;background:var(--card);border:2px solid var(--brd);border-radius:16px;text-align:center;cursor:pointer;transition:.15s}
.ava.sel{border-color:var(--acc);background:var(--other);transform:scale(1.06)}
.p-btn{width:100%;padding:11px;background:var(--card);color:var(--acc);border:2px dashed var(--acc);border-radius:18px;text-align:center;font-weight:700;cursor:pointer;font-size:13px}
.prev,.prev-emo{width:74px;height:74px;border-radius:50%;border:3px solid var(--acc);margin:0 auto;object-fit:cover;display:flex;align-items:center;justify-content:center;font-size:36px;background:var(--card)}
.inp{width:100%;padding:12px 15px;background:var(--card);color:var(--txt);border:2px solid var(--brd);border-radius:18px;font-size:14px;outline:none}
.inp:focus{border-color:var(--acc)}.inp:disabled{opacity:.6}
.btn{width:100%;padding:13px;background:var(--acc);color:#fff;border:none;border-radius:20px;font-size:15px;font-weight:700;cursor:pointer}
body.sq .inp,body.sq .btn,body.sq .item,body.sq .l-btn,body.sq .ava,body.sq .p-btn,body.sq .g-btn,body.sq .tab,body.sq .set-folder,body.sq .th-opt,body.sq .sw-row,body.sq .ico-btn,body.sq .s-bar input,body.sq .ctr input{border-radius:7px!important}
body.sq .m{border-radius:9px 9px 9px 2px!important}body.sq .m.me{border-radius:9px 9px 2px 9px!important}
body.glass .m{background:rgba(255,255,255,0.14)!important;backdrop-filter:blur(12px);-webkit-backdrop-filter:blur(12px);border:1px solid rgba(255,255,255,0.25);color:var(--txt)!important}
body.glass .m.me{background:rgba(157,78,221,0.4)!important;border-color:rgba(192,132,252,0.5);color:#fff!important}
body.t-white.glass .m,body.t-lav.glass .m{background:rgba(255,255,255,0.68)!important;color:#111!important}
body.t-white.glass .m.me,body.t-lav.glass .m.me{background:rgba(131,56,236,0.78)!important;color:#fff!important}
.s-bar{padding:10px 14px;display:flex;gap:6px;flex-shrink:0}.s-bar input{flex-grow:1;min-width:0;padding:10px 14px;background:var(--card);color:var(--txt);border:1px solid var(--brd);border-radius:22px;font-size:14px;outline:none}
.g-btn{padding:0 10px;background:var(--acc);color:#fff;border:none;border-radius:20px;font-weight:700;font-size:12px;cursor:pointer;white-space:nowrap}
.tabs{display:flex;gap:6px;padding:0 14px 8px;overflow-x:auto;flex-shrink:0}.tab{padding:5px 12px;background:var(--card);border:1px solid var(--brd);border-radius:14px;font-size:12px;font-weight:700;color:var(--sub);cursor:pointer;white-space:nowrap}.tab.act{background:var(--acc);color:#fff;border-color:var(--acc)}
.stories{display:flex;gap:11px;padding:4px 14px 10px;overflow-x:auto;flex-shrink:0}.st-item{display:flex;flex-direction:column;align-items:center;gap:4px;cursor:pointer;min-width:58px}
.st-ring{width:54px;height:54px;border-radius:50%;padding:2px;border:2px solid var(--brd)}.st-ring.has{border-color:#a855f7}
.st-in{width:100%;height:100%;border-radius:50%;background:var(--card);display:flex;align-items:center;justify-content:center;font-size:23px;overflow:hidden}.st-in img,.c-ava img{width:100%;height:100%;object-fit:cover}
.st-name{font-size:11px;font-weight:600;color:var(--sub);max-width:58px;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.list{flex-grow:1;overflow-y:auto;padding:8px 14px;display:flex;flex-direction:column;gap:8px;background-size:auto;background-repeat:repeat}
.ttl{font-size:11px;font-weight:800;color:var(--acc);text-transform:uppercase;margin-top:4px;letter-spacing:.5px}
.item{display:flex;align-items:center;gap:11px;padding:11px 13px;background:var(--card);border-radius:22px;cursor:pointer;border:1px solid var(--brd)}
.c-ava,.ai-badge{width:46px;height:46px;border-radius:50%;background:var(--other);display:flex;align-items:center;justify-content:center;font-size:22px;flex-shrink:0;overflow:hidden}.ai-badge{background:linear-gradient(135deg,#a855f7,#6366f1,#ec4899);color:#fff}
.add-f{margin-left:auto;padding:6px 11px;background:var(--acc);color:#fff;border:none;border-radius:14px;font-size:12px;font-weight:700;cursor:pointer}.add-f.ok{background:var(--other);color:var(--sub)}
#pin-bar,#rep-bar{display:none;padding:7px 14px;background:var(--hdr);border-bottom:1px solid var(--brd);font-size:12px;align-items:center;justify-content:space-between;cursor:pointer}#rep-bar{border-top:1px solid var(--brd);border-bottom:none;background:var(--card)}
#msgs{flex-grow:1;overflow-y:auto;padding:14px;display:flex;flex-direction:column;gap:8px;background-size:cover;background-position:center;position:relative}
.m{padding:10px 14px;background:var(--other);color:var(--txt);border-radius:20px 20px 20px 5px;max-width:82%;align-self:flex-start;word-break:break-word;font-size:14px;cursor:pointer;white-space:pre-line;animation:msgPop .22s ease}.m.me{background:var(--me);color:var(--me-txt);align-self:flex-end;border-radius:20px 20px 5px 20px}
.m-rep{border-left:3px solid var(--acc);padding:4px 8px;margin-bottom:4px;background:rgba(0,0,0,.16);border-radius:6px;font-size:11px}.m-h{font-size:11px;font-weight:800;opacity:.85;margin-bottom:2px}
.m-img,.m-vid{max-width:215px;max-height:235px;border-radius:14px;display:block;margin-top:4px}.m-aud{width:195px;height:34px;margin-top:4px}.m-stk{font-size:50px;line-height:1.1}.m-rx{display:inline-flex;gap:4px;margin-top:4px;padding:2px 7px;border-radius:12px;background:rgba(0,0,0,.22);font-size:12px}.m-t{font-size:10px;opacity:.65;text-align:right;margin-top:2px}
.chk-item.done{text-decoration:line-through;opacity:.55}.poll-opt{padding:7px 10px;margin-top:5px;background:rgba(0,0,0,.18);border-radius:10px;display:flex;justify-content:space-between;font-size:12px;font-weight:600}
#rx-pop{display:none;position:absolute;bottom:74px;left:50%;transform:translateX(-50%);background:var(--hdr);border:1px solid var(--brd);padding:7px 10px;border-radius:24px;gap:7px;z-index:50;align-items:center;flex-wrap:wrap;justify-content:center;max-width:94%}#rx-pop span{font-size:20px;cursor:pointer}
#ai-chips{display:none;gap:6px;padding:6px 10px;background:var(--hdr);overflow-x:auto;border-top:1px solid var(--brd);flex-shrink:0}#ai-chips button{padding:5px 11px;border-radius:16px;border:1px solid var(--acc);background:var(--card);color:var(--txt);font-size:12px;font-weight:700;cursor:pointer;white-space:nowrap}
#stk-bar{display:none;grid-template-columns:repeat(6,1fr);gap:6px;padding:10px;background:var(--hdr);border-top:1px solid var(--brd);max-height:160px;overflow-y:auto}#stk-bar span{font-size:26px;text-align:center;cursor:pointer;padding:4px}
.ctr{display:flex;align-items:center;gap:5px;padding:9px;background:var(--hdr);border-top:1px solid var(--brd);flex-shrink:0}.clip{width:36px;height:36px;border-radius:50%;background:var(--card);border:1px solid var(--brd);display:flex;align-items:center;justify-content:center;cursor:pointer;flex-shrink:0;font-size:15px}
.clip.rec{background:#ef4444;color:#fff;border-color:#ef4444}.clip.tmr{background:#f59e0b;color:#fff;border-color:#f59e0b}.ctr input[type=text]{flex-grow:1;min-width:0;padding:10px 13px;background:var(--card);color:var(--txt);border:1px solid var(--brd);border-radius:22px;font-size:14px;outline:none}.s-btn{width:38px;height:38px;border-radius:50%;background:var(--acc);color:#fff;border:none;font-size:16px;cursor:pointer;flex-shrink:0}
.set-folder{background:var(--card);border:1px solid var(--brd);border-radius:20px;overflow:hidden}.set-f-hdr{padding:13px 15px;display:flex;align-items:center;justify-content:space-between;cursor:pointer;font-weight:700;font-size:14px}.set-f-body{display:none;padding:12px 14px;flex-direction:column;gap:9px;border-top:1px solid var(--brd)}.set-f-body.open{display:flex}
.col-row{display:flex;gap:8px;justify-content:center;flex-wrap:wrap}.col-dot{width:32px;height:32px;border-radius:50%;border:3px solid var(--brd);cursor:pointer}.col-dot.sel{border-color:var(--acc);transform:scale(1.12)}
.sw-row{width:100%;padding:11px 13px;background:var(--other);border:1px solid var(--brd);border-radius:16px;display:flex;align-items:center;justify-content:space-between;cursor:pointer;font-size:13px;font-weight:600}.sw-pill{padding:3px 10px;border-radius:12px;font-size:11px;font-weight:800;background:var(--card);color:var(--sub)}.sw-pill.on{background:var(--acc);color:#fff}
#lock-scr,#story-modal,#crop-modal,#draw-modal{position:absolute;inset:0;background:rgba(13,9,26,.97);z-index:95;display:none;flex-direction:column;align-items:center;justify-content:center;padding:24px;gap:14px;text-align:center}
.crop-box{position:relative;width:240px;height:240px;border-radius:50%;overflow:hidden;border:3px solid var(--acc);background:#000;touch-action:none}.crop-grid{position:absolute;inset:0;display:grid;grid-template-columns:repeat(3,1fr);grid-template-rows:repeat(3,1fr);pointer-events:none}.crop-grid div{border:1px solid rgba(255,255,255,.35)}
.confetti{position:absolute;font-size:24px;pointer-events:none;z-index:100;animation:fall 1.6s ease-out forwards}@keyframes fall{0%{transform:translateY(-20px);opacity:1}100%{transform:translateY(420px) rotate(360deg);opacity:0}}
</style>
</head>
<body>
<div class="app" id="app-box">
  <div id="splash"><div class="sp-title">EvaST</div></div>
  <div id="lock-scr">
    <div style="font-size:44px">🔒</div>
    <h3 id="lk-user" style="color:#fff">Вход в EvaST</h3>
    <input id="lk-pin" type="password" inputmode="numeric" maxlength="6" class="inp" placeholder="6-значный код-пароль" style="text-align:center;letter-spacing:4px">
    <button class="btn" onclick="unlockApp()">Войти</button>
  </div>
  <div id="story-modal" onclick="this.style.display='none'">
    <div id="st-m-ava" class="emo" style="font-size:48px">⭐</div>
    <h3 id="st-m-title" style="color:#fff">История</h3>
    <p id="st-m-text" style="color:#e9d5ff;font-size:16px;max-width:320px"></p>
  </div>
  <div id="crop-modal">
    <h3 style="color:#fff">Выбери область аватарки</h3>
    <div class="crop-box" id="crop-box"><img id="crop-img" style="position:absolute;left:0;top:0;transform-origin:top left"><div class="crop-grid"><div></div><div></div><div></div><div></div><div></div><div></div><div></div><div></div><div></div></div></div>
    <input id="crop-zoom" type="range" min="1" max="3" step="0.05" value="1" oninput="updCrop()" style="width:220px">
    <div style="display:flex;gap:10px;width:240px"><button class="ico-btn" style="flex:1" onclick="document.getElementById('crop-modal').style.display='none'">Отмена</button><button class="btn" style="flex:1" onclick="applyCrop()">Готово</button></div>
  </div>
  <div id="draw-modal">
    <h3 style="color:#fff">Граффити 🎨</h3>
    <canvas id="draw-cv" width="260" height="260" style="background:#150f29;border:3px solid var(--acc);border-radius:18px;touch-action:none"></canvas>
    <div style="display:flex;gap:8px;width:260px"><button class="ico-btn" style="flex:1" onclick="clrDraw()">Стереть</button><button class="ico-btn" style="flex:1" onclick="document.getElementById('draw-modal').style.display='none'">Отмена</button><button class="btn" style="flex:1" onclick="sendDraw()">Отправить</button></div>
  </div>

  <div id="s1" class="scr act">
    <div class="hdr" style="justify-content:space-between"><h3 id="t-prof-h">Мой профиль EvaST</h3><button id="back-s1" class="ico-btn" onclick="goList()" style="display:none">Назад</button></div>
    <div class="box">
      <div class="lang-row" id="lang-row"></div>
      <div id="ava-prev" class="prev-emo">😎</div>
      <label class="p-btn">🖼️ Загрузить фото (с сеткой обрезки)<input type="file" accept="image/*" style="display:none" onchange="openCropper(this)"></label>
      <div class="avas" id="ava-grid"></div>
      <input id="u-name" class="inp" placeholder="Твоё имя (например: Иван)">
      <input id="u-bio" class="inp" placeholder="О себе (статус, необязательно)">
      <input id="u-login" class="inp" onfocus="fixAt(this)" oninput="fixAt(this)" placeholder="@username (от 3 символов)">
      <input id="u-pass" type="password" inputmode="numeric" maxlength="6" class="inp" placeholder="6-значный код-пароль">
      <button class="btn" id="btn-save-p" onclick="saveP()">Войти / Создать профиль</button>
      <button id="logout-btn" onclick="logout()" style="display:none;background:none;border:none;color:#ff6b6b;font-weight:700;padding:6px;cursor:pointer">Выйти из аккаунта</button>
    </div>
  </div>

  <div id="s2" class="scr">
    <div class="hdr" style="justify-content:space-between">
      <div style="display:flex;align-items:center;gap:9px;min-width:0"><div id="my-ava" class="c-ava">😎</div><div style="min-width:0"><div id="my-nm" style="font-weight:800;font-size:15px">User</div><div id="my-un" style="font-size:12px;color:var(--sub)">@user</div></div></div>
      <div style="display:flex;gap:6px"><button class="ico-btn" id="btn-prof" onclick="openProf()">Профиль</button><button class="ico-btn" onclick="openSet()">⚙️</button></div>
    </div>
    <div class="s-bar"><input id="q-in" onfocus="onSearchFocus()" oninput="onSearchInput()" placeholder="Поиск по @username..."><button class="g-btn" id="btn-mk-grp" onclick="makeGroup()">+ Группа</button><button class="g-btn" id="btn-mk-chn" onclick="makeChan()">+ Канал</button></div>
    <div class="tabs"><div class="tab act" id="tab-all" onclick="setTab('all',this)">Все</div><div class="tab" id="tab-dm" onclick="setTab('dm',this)">Личные</div><div class="tab" id="tab-grp" onclick="setTab('grp',this)">Группы</div><div class="tab" id="tab-chn" onclick="setTab('chn',this)">Каналы</div></div>
    <div class="stories" id="st-bar"></div>
    <div class="list" id="chat-list"></div>
  </div>

  <div id="s3" class="scr">
    <div class="hdr" style="justify-content:space-between">
      <div style="display:flex;align-items:center;gap:8px;min-width:0"><button class="ico-btn" onclick="goList()">←</button><div id="ch-ava" class="c-ava" style="width:38px;height:38px">✨</div><div style="min-width:0"><div id="ch-nm" style="font-weight:800;font-size:15px">Чат</div><div id="ch-sub" style="font-size:11px;color:var(--sub)">в сети</div></div></div>
      <div style="display:flex;gap:4px"><button class="ico-btn" onclick="makePoll()">📊</button><button class="ico-btn" onclick="openDraw()">🎨</button><button id="ren-btn" class="ico-btn" onclick="renamePeer()" style="display:none">✏️</button><button id="blk-btn" class="ico-btn" onclick="togBlock()" style="display:none">🚫</button><button class="ico-btn" onclick="clearChat()">🧹</button></div>
    </div>
    <div id="pin-bar" onclick="scrollToPin()"><span id="pin-txt">📌 Закреп</span><span onclick="unpinMsg(event)">✕</span></div>
    <div id="msgs" onclick="hideRx()"></div>
    <div id="rx-pop"><span class="emo" onclick="setRx('❤️')">❤️</span><span class="emo" onclick="setRx('👍')">👍</span><span class="emo" onclick="setRx('😂')">😂</span><span class="emo" onclick="setRx('🔥')">🔥</span><span class="emo" onclick="setRx('😮')">😮</span><span class="emo" onclick="setRx('😢')">😢</span><button class="ico-btn" onclick="replySel()">↩️</button><button class="ico-btn" onclick="editSel()">✏️</button><button class="ico-btn" onclick="pinSel()">📌</button><button class="ico-btn" onclick="delSel()" style="color:#ff6b6b">🗑️</button></div>
    <div id="rep-bar"><span id="rep-txt">↩️ Ответ</span><span onclick="cancelReply()">✕</span></div>
    <div id="ai-chips"><button onclick="send('крестики')">❌⭕ Крестики</button><button onclick="send('21')">🃏 21</button><button onclick="send('флаг')">🏳️ Флаги</button><button onclick="send('математика')">➕ Блиц</button><button onclick="send('виселица')">🔤 Виселица</button><button onclick="send('викторина')">🧠 Викторина</button><button onclick="send('кнб')">✊✌️ КНБ</button><button onclick="send('число')">🎲 Число</button><button onclick="send('загадка')">🧩 Загадка</button><button onclick="send('шар')">🔮 Шар</button><button onclick="send('монетка')">🪙 Монетка</button><button onclick="send('ник')">✨ Ник</button><button onclick="send('пароль')">🔐 Пароль</button></div>
    <div id="stk-bar"></div>
    <div class="ctr" id="chat-ctr">
      <label class="clip">📎<input type="file" accept="image/*,video/*" style="display:none" onchange="sendMedia(this)"></label>
      <div class="clip emo" onclick="togStk()">😊</div>
      <div class="clip" id="tmr-btn" onclick="togTimer()">⏳</div>
      <div class="clip" id="mic-btn" onclick="togVoice()"><svg width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="M12 2a3 3 0 0 0-3 3v7a3 3 0 0 0 6 0V5a3 3 0 0 0-3-3Z"/><path d="M19 10v2a7 7 0 0 1-14 0v-2"/><line x1="12" y1="19" x2="12" y2="22"/></svg></div>
      <input id="m-in" type="text" placeholder="Сообщение..." onkeydown="if(event.key==='Enter')send()">
      <button class="s-btn" onclick="send()">➤</button>
    </div>
  </div>
  <div id="s4" class="scr">
    <div class="hdr" style="gap:10px"><button class="ico-btn" onclick="goList()">←</button><h3 id="t-set-h">Настройки EvaST</h3></div>
    <div class="box">
      <div class="set-folder">
        <div class="set-f-hdr" onclick="togFolder('f-look')"><span id="fh-look">🎨 Внешний вид и СМС</span><span>▾</span></div>
        <div class="set-f-body open" id="f-look">
          <div class="ttl" id="lbl-th">Тема приложения</div>
          <div class="set-grid"><div class="th-opt" id="th-def" onclick="setTheme('')">💜 Фиолетовая</div><div class="th-opt" id="th-lav" onclick="setTheme('t-lav')">🌸 Лавандовая</div><div class="th-opt" id="th-black" onclick="setTheme('t-black')">🖤 Чёрная</div><div class="th-opt" id="th-white" onclick="setTheme('t-white')">🤍 Белая</div></div>
          <div class="ttl" id="lbl-shp">Форма интерфейса</div>
          <div class="set-grid"><div class="th-opt" id="sh-rnd" onclick="setShape(false)">⭕ Круглый</div><div class="th-opt" id="sh-sq" onclick="setShape(true)">🔲 Квадратный</div></div>
          <div class="sw-row" onclick="togGlass()"><span id="sp-gls">🪟 СМС как стекло</span><span id="gls-pill" class="sw-pill">ВЫКЛ</span></div>
          <div class="ttl" id="lbl-mc">Цвет твоих СМС (8 цветов)</div>
          <div class="col-row" id="msg-col-grid"></div>
          <div class="ttl" id="lbl-w1">Обои в чатах</div>
          <label class="p-btn">🖼️ Фото из галереи<input type="file" accept="image/*" style="display:none" onchange="setWallImg(this)"></label>
          <button id="clr-wall-btn" class="ico-btn" onclick="clrWall()" style="display:none;width:100%">Убрать фото-обои</button>
          <div class="col-row" id="col-grid"></div>
          <div class="avas" id="bg-em-grid"></div>
          <div class="ttl" id="lbl-w2">Фон главного меню (динозаврики)</div>
          <div class="avas" id="menu-em-grid"></div>
        </div>
      </div>
      <div class="set-folder">
        <div class="set-f-hdr" onclick="togFolder('f-priv')"><span id="fh-priv">🔒 Приватность и пароль</span><span>▾</span></div>
        <div class="set-f-body" id="f-priv">
          <div class="sw-row" onclick="togPriv(0)"><span id="sp-0">Показывать меня в поиске</span><span id="pv-0" class="sw-pill">ВКЛ</span></div>
          <div class="sw-row" onclick="togPriv(1)"><span id="sp-1">Сообщения только от друзей</span><span id="pv-1" class="sw-pill">ВЫКЛ</span></div>
          <div class="sw-row" onclick="togPriv(2)"><span id="sp-2">Показывать мой @username</span><span id="pv-2" class="sw-pill">ВКЛ</span></div>
          <div class="sw-row" onclick="togLock()"><span id="sp-lk">Код-пароль при входе</span><span id="lk-pill" class="sw-pill">ВЫКЛ</span></div>
          <div class="ttl" id="lbl-pass">Смена код-пароля</div>
          <input id="old-pass" type="password" inputmode="numeric" maxlength="6" class="inp" placeholder="Старый пароль...">
          <input id="new-pass" type="password" inputmode="numeric" maxlength="6" class="inp" placeholder="Новый пароль...">
          <button class="btn" id="btn-ch-p" onclick="changePass()">Сменить пароль 🔒</button>
        </div>
      </div>
      <div class="set-folder">
        <div class="set-f-hdr" onclick="togFolder('f-snd')"><span id="fh-snd">🔔 Звуки, язык и память</span><span>▾</span></div>
        <div class="set-f-body" id="f-snd">
          <div class="ttl" id="lbl-lng">Язык интерфейса</div>
          <div class="lang-row" id="lang-row-set"></div>
          <div class="sw-row" onclick="togSnd()"><span id="sp-snd">Звук сообщений</span><span id="snd-pill" class="sw-pill on">ВКЛ</span></div>
          <div class="set-grid" id="snd-grid" style="grid-template-columns:repeat(3,1fr)"></div>
          <button class="ico-btn" id="btn-clr-c" onclick="clearCache()" style="width:100%">Очистить локальный кэш</button>
        </div>
      </div>
    </div>
  </div>
<script>
const U=['https:/','/lozsgklzqbqhpekikgfu','.supabase.co/rest/v1/'].join('');
const K='sb_publishable_932bi0v4u9eI32XVg50pOM_IIIDFKmBl',AMP=String.fromCharCode(38);
const H={'apikey':K,'Content-Type':'application/json','Prefer':'resolution=merge-duplicates,return=representation'};
const api=(p,m,b)=>fetch(U+p,{method:m||'GET',headers:H,body:b?JSON.stringify(b):null}).then(r=>r.ok?r.json():new Array()).catch(()=>new Array());
const EM=['🦖','🦕','😎','🦊','🚀','🐱','👾','🐼','🔥','🦄','👻','💎','⚡','🎧','🌙','🦋','👑','🐺','🍀','🛸'];
const STKS=['😀','😂','🥰','😎','🥳','🤯','😭','😡','🥺','🤭','😴','🤮','👍','👎','❤️','🧡','💛','💚','💙','💜','🖤','🤍','💔','🔥','🎉','💯','🤝','🙏','👏','💪','👀','💀','🦖','🦕','👑','💎','🚀','⚡','🌟','🌈','🍕','🍔','☕','🎮','🎧','🚗','🏆','🎁'];
const COLS=['#0d091a','#1f1147','#dcd0ff','#050508','#ffffff','#2b1236'];
const MCOLS=['#7b2cbf','#2563eb','#059669','#db2777','#ea580c','#475569','#ca8a04','#0891b2'];
const LGS=[{id:'ru',n:'🇷🇺 RU'},{id:'en',n:'🇬🇧 EN'},{id:'es',n:'🇪🇸 ES'},{id:'de',n:'🇩🇪 DE'}];
const SNDS=[{id:'click',n:'⌨️ Щелчок'},{id:'drop',n:'💧 Капля'},{id:'tun',n:'🎵 Тын-тын'},{id:'swoosh',n:'💨 Свуш'},{id:'retro',n:'👾 Ретро'}];

const TR={
  ru:{prof:'Мой профиль EvaST',back:'Назад',save:'Войти / Создать профиль',out:'Выйти из аккаунта',pBtn:'Профиль',qPh:'Поиск по @username...',grp:'+ Группа',chn:'+ Канал',tAll:'Все',tDm:'Личные',tGrp:'Группы',tChn:'Каналы',mPh:'Сообщение...',setH:'Настройки EvaST',fLook:'🎨 Внешний вид и СМС',fPriv:'🔒 Приватность и пароль',fSnd:'🔔 Звуки, язык и память',th:'Тема приложения',shp:'Форма интерфейса',gls:'🪟 СМС как стекло',mc:'Цвет твоих СМС (8 цветов)',w1:'Обои в чатах',w2:'Фон главного меню (динозаврики)',pv0:'Показывать меня в поиске',pv1:'Сообщения только от друзей',pv2:'Показывать мой @username',lk:'Код-пароль при входе',pass:'Смена код-пароля',chP:'Сменить пароль 🔒',lng:'Язык интерфейса',snd:'Звук сообщений',clrC:'Очистить локальный кэш'},
  en:{prof:'My EvaST Profile',back:'Back',save:'Log In / Create Profile',out:'Log out',pBtn:'Profile',qPh:'Search @username...',grp:'+ Group',chn:'+ Channel',tAll:'All',tDm:'Direct',tGrp:'Groups',tChn:'Channels',mPh:'Message...',setH:'EvaST Settings',fLook:'🎨 Appearance & SMS',fPriv:'🔒 Privacy & Security',fSnd:'🔔 Sounds, Language & Cache',th:'App Theme',shp:'Interface Shape',gls:'🪟 Glass SMS',mc:'Your SMS Color (8 colors)',w1:'Chat Wallpapers',w2:'Main Menu Background',pv0:'Show me in search',pv1:'Messages from friends only',pv2:'Show my @username',lk:'App Passcode Lock',pass:'Change Passcode',chP:'Update Passcode 🔒',lng:'Interface Language',snd:'Send Message Sound',clrC:'Clear local cache'},
  es:{prof:'Mi perfil EvaST',back:'Atrás',save:'Entrar / Crear perfil',out:'Cerrar sesión',pBtn:'Perfil',qPh:'Buscar @username...',grp:'+ Grupo',chn:'+ Canal',tAll:'Todos',tDm:'Privados',tGrp:'Grupos',tChn:'Canales',mPh:'Mensaje...',setH:'Ajustes EvaST',fLook:'🎨 Apariencia y SMS',fPriv:'🔒 Privacidad y seguridad',fSnd:'🔔 Sonidos, idioma y caché',th:'Tema de la app',shp:'Forma de interfaz',gls:'🪟 SMS de cristal',mc:'Color de tus SMS (8 colores)',w1:'Fondo de chats',w2:'Fondo del menú principal',pv0:'Mostrarme en búsqueda',pv1:'Mensajes solo de amigos',pv2:'Mostrar mi @username',lk:'Bloqueo con código',pass:'Cambiar código',chP:'Actualizar código 🔒',lng:'Idioma',snd:'Sonido al enviar',clrC:'Limpiar caché'},
  de:{prof:'Mein EvaST-Profil',back:'Zurück',save:'Anmelden / Profil erstellen',out:'Abmelden',pBtn:'Profil',qPh:'@username suchen...',grp:'+ Gruppe',chn:'+ Kanal',tAll:'Alle',tDm:'Chats',tGrp:'Gruppen',tChn:'Kanäle',mPh:'Nachricht...',setH:'EvaST Einstellungen',fLook:'🎨 Design & SMS',fPriv:'🔒 Datenschutz & Sicherheit',fSnd:'🔔 Töne, Sprache & Cache',th:'App-Design',shp:'Interface-Form',gls:'🪟 Glas-SMS',mc:'Deine SMS-Farbe (8 Farben)',w1:'Chat-Hintergrund',w2:'Hauptmenü-Hintergrund',pv0:'In Suche anzeigen',pv1:'Nachrichten nur von Freunden',pv2:'Meinen @username zeigen',lk:'App-Passcode-Sperre',pass:'Passcode ändern',chP:'Passcode speichern 🔒',lng:'Sprache',snd:'Sendeton',clrC:'Cache leeren'}
};

let me=JSON.parse(localStorage.getItem('ev_u')||'null');
const getFrKey=()=>me?('ev_fr_'+me.id):'ev_fr_guest';
let friends=JSON.parse(localStorage.getItem(getFrKey())||'[]');
let aliases=JSON.parse(localStorage.getItem('ev_al')||'{}');
let pins=JSON.parse(localStorage.getItem('ev_pn')||'{}');
let localMsgs=JSON.parse(localStorage.getItem('ev_lm')||'{}');
let myStory=localStorage.getItem('ev_myst')||'';
let st=JSON.parse(localStorage.getItem('ev_st')||'{"th":"","sq":false,"glass":false,"mCol":"","wall":"","wCol":"","wEm":"","mEm":"","lock":false,"snd":true,"sType":"click","lang":"ru"}');
let ava=me?me.avatar:'😎',room='ai',peerU=null,selMid=null,replyObj=null,curTab='all',secTmr=false,pollT=null,aiGame=null;

setTimeout(()=>{const sp=document.getElementById('splash');if(sp)sp.classList.add('hide');},1200);

function playTun(){
  if(!st.snd)return;
  try{
    const c=new(window.AudioContext||window.webkitAudioContext)(),t=c.currentTime,tp=st.sType||'click';
    const o=c.createOscillator(),g=c.createGain();
    if(tp==='drop'){o.type='sine';o.frequency.setValueAtTime(380,t);o.frequency.exponentialRampToValueAtTime(780,t+0.09);g.gain.setValueAtTime(0.14,t);g.gain.exponentialRampToValueAtTime(0.001,t+0.1);}
    else if(tp==='tun'){o.type='sine';o.frequency.setValueAtTime(523,t);o.frequency.setValueAtTime(659,t+0.08);g.gain.setValueAtTime(0.1,t);g.gain.exponentialRampToValueAtTime(0.001,t+0.18);}
    else if(tp==='swoosh'){o.type='sine';o.frequency.setValueAtTime(140,t);o.frequency.exponentialRampToValueAtTime(520,t+0.07);g.gain.setValueAtTime(0.12,t);g.gain.exponentialRampToValueAtTime(0.001,t+0.08);}
    else if(tp==='retro'){o.type='square';o.frequency.setValueAtTime(440,t);o.frequency.setValueAtTime(880,t+0.04);g.gain.setValueAtTime(0.06,t);g.gain.exponentialRampToValueAtTime(0.001,t+0.09);}
    else{o.type='triangle';o.frequency.setValueAtTime(190,t);o.frequency.exponentialRampToValueAtTime(55,t+0.035);g.gain.setValueAtTime(0.18,t);g.gain.exponentialRampToValueAtTime(0.001,t+0.04);}
    o.connect(g);g.connect(c.destination);o.start(t);o.stop(t+0.2);
  }catch(e){}
}

function spawnConfetti(){
  const box=document.getElementById('app-box');
  ['🎉','✨','💜','🦖','🔥','🌟'].forEach(em=>{for(let k=0;k<3;k++){const el=document.createElement('div');el.className='confetti emo';el.textContent=em;el.style.left=Math.random()*90+'%';el.style.animationDelay=(Math.random()*0.4)+'s';box.appendChild(el);setTimeout(()=>el.remove(),2000);}});
}
function showScr(id){document.querySelectorAll('.scr').forEach(s=>s.classList.remove('act'));document.getElementById(id).classList.add('act');}
function fixAt(el){let v=el.value.toLowerCase().replace(/[^a-z0-9_]/g,'');el.value='@'+v;}
function avaHtml(a){return a&&a.startsWith('data:')?`<img src="${a}">`:(a||'😎');}

function applyStyles(){
  let cls=st.th||'';if(st.sq)cls+=' sq';if(st.glass)cls+=' glass';
  document.body.className=cls.trim();
  if(st.mCol)document.documentElement.style.setProperty('--me',st.mCol);else document.documentElement.style.removeProperty('--me');
}
function applyLang(){
  const d=TR[st.lang]||TR.ru,setT=(id,v)=>{const el=document.getElementById(id);if(el)el.textContent=v;};
  setT('t-prof-h',d.prof);setT('back-s1',d.back);setT('btn-save-p',d.save);setT('logout-btn',d.out);
  setT('btn-prof',d.pBtn);setT('btn-mk-grp',d.grp);setT('btn-mk-chn',d.chn);
  setT('tab-all',d.tAll);setT('tab-dm',d.tDm);setT('tab-grp',d.tGrp);setT('tab-chn',d.tChn);
  setT('t-set-h',d.setH);setT('fh-look',d.fLook);setT('fh-priv',d.fPriv);setT('fh-snd',d.fSnd);
  setT('lbl-th',d.th);setT('lbl-shp',d.shp);setT('sp-gls',d.gls);setT('lbl-mc',d.mc);
  setT('lbl-w1',d.w1);setT('lbl-w2',d.w2);setT('sp-0',d.pv0);setT('sp-1',d.pv1);setT('sp-2',d.pv2);
  setT('sp-lk',d.lk);setT('lbl-pass',d.pass);setT('btn-ch-p',d.chP);setT('lbl-lng',d.lng);setT('sp-snd',d.snd);setT('btn-clr-c',d.clrC);
  document.getElementById('q-in').placeholder=d.qPh;document.getElementById('m-in').placeholder=d.mPh;
}
function initUI(){
  applyStyles();
  const lHtml=LGS.map(l=>`<div class="l-btn ${st.lang===l.id?'sel':''}" onclick="setLang('${l.id}')">${l.n}</div>`).join('');
  document.getElementById('lang-row').innerHTML=lHtml;document.getElementById('lang-row-set').innerHTML=lHtml;
  document.getElementById('ava-grid').innerHTML=EM.map(e=>`<div class="ava ${ava===e?'sel':''}" onclick="pickEmo('${e}')">${e}</div>`).join('');
  document.getElementById('stk-bar').innerHTML=STKS.map(s=>`<span onclick="sendStk('${s}')">${s}</span>`).join('');
  document.getElementById('msg-col-grid').innerHTML=MCOLS.map(c=>`<div class="col-dot ${(st.mCol||'#7b2cbf')===c?'sel':''}" style="background:${c}" onclick="setMsgCol('${c}')"></div>`).join('');
  document.getElementById('col-grid').innerHTML=COLS.map(c=>`<div class="col-dot ${st.wCol===c?'sel':''}" style="background:${c}" onclick="setWallCol('${c}')"></div>`).join('');
  document.getElementById('bg-em-grid').innerHTML=EM.map(e=>`<div class="ava ${st.wEm===e?'sel':''}" onclick="setWallEm('${e}')">${e}</div>`).join('');
  document.getElementById('menu-em-grid').innerHTML=EM.map(e=>`<div class="ava ${st.mEm===e?'sel':''}" onclick="setMenuEm('${e}')">${e}</div>`).join('');
  document.getElementById('snd-grid').innerHTML=SNDS.map(s=>`<div class="th-opt ${(st.sType||'click')===s.id?'sel':''}" style="padding:8px;font-size:12px" onclick="setSndType('${s.id}')">${s.n}</div>`).join('');
  renderAvaPrev();updSetUI();applyMenuWall();applyLang();
}
function setLang(l){st.lang=l;saveSt();initUI();}
function setSndType(tp){st.sType=tp;st.snd=true;saveSt();initUI();playTun();}
function setMsgCol(c){st.mCol=c;saveSt();initUI();}
function pickEmo(e){ava=e;initUI();}
function renderAvaPrev(){const p=document.getElementById('ava-prev');if(ava.startsWith('data:'))p.outerHTML=`<img id="ava-prev" class="prev" src="${ava}">`;else p.outerHTML=`<div id="ava-prev" class="prev-emo">${ava}</div>`;}

let cImg=new Image(),cx=0,cy=0,drag=false,sx=0,sy=0;
function openCropper(inp){
  const f=inp.files[0];if(!f)return;const r=new FileReader();
  r.onload=e=>{cImg.onload=()=>{cx=0;cy=0;document.getElementById('crop-zoom').value=1;document.getElementById('crop-img').src=e.target.result;updCrop();document.getElementById('crop-modal').style.display='flex';};cImg.src=e.target.result;};
  r.readAsDataURL(f);
}
function updCrop(){
  const z=parseFloat(document.getElementById('crop-zoom').value),im=document.getElementById('crop-img');
  const ratio=Math.max(240/cImg.width,240/cImg.height)*z;
  im.style.width=(cImg.width*ratio)+'px';im.style.height=(cImg.height*ratio)+'px';im.style.left=cx+'px';im.style.top=cy+'px';
}
const cb=document.getElementById('crop-box');
cb.onpointerdown=e=>{drag=true;sx=e.clientX-cx;sy=e.clientY-cy;};
window.onpointermove=e=>{if(!drag)return;cx=e.clientX-sx;cy=e.clientY-sy;updCrop();};
window.onpointerup=()=>{drag=false;};
function applyCrop(){
  const cv=document.createElement('canvas');cv.width=200;cv.height=200;
  const ctx=cv.getContext('2d'),z=parseFloat(document.getElementById('crop-zoom').value);
  const ratio=Math.max(240/cImg.width,240/cImg.height)*z*(200/240);
  ctx.drawImage(cImg,cx*(200/240),cy*(200/240),cImg.width*ratio,cImg.height*ratio);
  ava=cv.toDataURL('image/jpeg',0.85);renderAvaPrev();document.getElementById('crop-modal').style.display='none';
}

async function syncMe(){if(me&&!me.isChan&&!me.isGrp)await api('users','POST',[me]);}

async function saveP(){
  const nIn=document.getElementById('u-name').value.trim();
  const bio=document.getElementById('u-bio').value.trim();
  const un=document.getElementById('u-login').value.trim().toLowerCase().replace(/^@+/,'');
  const p=document.getElementById('u-pass').value.trim();
  if(me){
    me.name=nIn||me.name||'Иван';me.bio=bio;me.avatar=ava;
    localStorage.setItem('ev_u',JSON.stringify(me));await syncMe();return goList();
  }
  if(un.length<3||!/^\d{6}$/.test(p))return alert('Введи @username (от 3 символов) и 6-значный пароль!');
  const found=await api('users?select=*'+AMP+'username=eq.'+encodeURIComponent(un));
  if(found.length){
    const f0=found[0];
    if(f0.isChan||f0.isGrp)return alert('Этот @username занят каналом или группой!');
    if(!f0.pass||f0.pass!==p)return alert('Неверный 6-значный пароль для @'+un+'! 🔒');
    me={...f0,name:nIn||f0.name,bio:bio||f0.bio||'',avatar:nIn?ava:f0.avatar};
  }else{
    me={id:'u_'+Date.now(),username:un,name:nIn||'Иван',bio,avatar:ava,pass:p,priv:'101',blocked:''};
  }
  await syncMe();localStorage.setItem('ev_u',JSON.stringify(me));
  friends=JSON.parse(localStorage.getItem(getFrKey())||'[]');
  goList();
}

function openProf(){
  document.getElementById('u-name').value=me.name;document.getElementById('u-bio').value=me.bio||'';
  document.getElementById('u-login').value='@'+me.username;document.getElementById('u-login').disabled=true;
  document.getElementById('u-pass').style.display='none';document.getElementById('back-s1').style.display='inline-block';
  document.getElementById('logout-btn').style.display='block';ava=me.avatar;initUI();showScr('s1');
}
function logout(){localStorage.removeItem('ev_u');location.reload();}

function setTab(t,el){curTab=t;document.querySelectorAll('.tab').forEach(x=>x.classList.remove('act'));if(el)el.classList.add('act');renderList(new Array(),new Array(),false);}

function goList(){
  clearInterval(pollT);syncMe();applyMenuWall();
  friends=JSON.parse(localStorage.getItem(getFrKey())||'[]');
  document.getElementById('my-ava').innerHTML=avaHtml(me.avatar);
  document.getElementById('my-nm').innerHTML=esc(me.name)+' <span style="color:#a855f7;font-size:13px">✔</span>';
  document.getElementById('my-un').textContent='@'+me.username+(me.bio?' • '+me.bio:'');
  document.getElementById('q-in').value='';renderStories();renderList(new Array(),new Array(),false);showScr('s2');
}

function applyMenuWall(){
  const box=document.getElementById('chat-list');if(!box)return;
  if(st.mEm){
    const ns=['http:/','/www.w3.org/2000/svg'].join('');
    const svg=`<svg xmlns='${ns}' width='68' height='68'><text x='16' y='42' font-size='28' opacity='0.14'>${st.mEm}</text></svg>`;
    box.style.backgroundImage=`url("data:image/svg+xml;utf8,${encodeURIComponent(svg)}")`;
  }else box.style.backgroundImage='none';
}

function renderStories(){
  const items=[{id:'add_st',n:'Моя история',a:'✨',has:!!myStory},{id:'fav_st',n:'Избранное',a:'⭐',has:true},{id:'ai',n:'EvaST AI',a:'🧠',has:true},...friends.filter(f=>!f.isGrp&&!f.isChan).map(f=>({id:f.id,n:aliases[f.username]||f.name,a:f.avatar,has:false}))];
  document.getElementById('st-bar').innerHTML=items.map(x=>`<div class="st-item" onclick="onStoryClick('${x.id}')"><div class="st-ring ${x.has?'has':''}"><div class="st-in">${avaHtml(x.a)}</div></div><div class="st-name">${x.n}</div></div>`).join('');
}
function onStoryClick(id){
  if(id==='add_st'){const txt=prompt('Выложи свою историю:',myStory);if(txt!==null){myStory=txt.trim();localStorage.setItem('ev_myst',myStory);renderStories();if(myStory)showStoryModal('✨','Моя история',myStory);}}
  else if(id==='fav_st')showStoryModal('⭐','Избранное','Отправляй сюда список покупок, заметки, фото, видео и голосовые!');
  else if(id==='ai')openChat('ai','EvaST AI','🧠',null);
  else{const f=friends.find(x=>x.id===id);if(f)openPeerObj(f);}
}
function showStoryModal(a,t,tx){document.getElementById('st-m-ava').textContent=a;document.getElementById('st-m-title').textContent=t;document.getElementById('st-m-text').textContent=tx;document.getElementById('story-modal').style.display='flex';}

function onSearchFocus(){const inp=document.getElementById('q-in');if(!inp.value.startsWith('@'))inp.value='@'+inp.value.replace(/^@+/,'');onSearchInput();}
async function onSearchInput(){
  const inp=document.getElementById('q-in');let raw=inp.value.toLowerCase().replace(/[^a-z0-9_@]/g,'');
  if(!raw){renderList(new Array(),new Array(),false);return;}
  if(!raw.startsWith('@'))raw='@'+raw.replace(/^@+/,'');
  inp.value=raw;const q=raw.slice(1);
  if(!q){renderList(new Array(),new Array(),false);return;}
  await syncMe();
  const myMatches=friends.filter(f=>f.username.includes(q));
  const res=await api(`users?select=*${AMP}username=ilike.*${encodeURIComponent(q)}*${AMP}limit=30`);
  const parsed=res.map(u=>{const p=(u.priv||'101').split('|');return{...u,isChan:p[1]==='chn',isGrp:p[1]==='grp',owner:p[2]||''};});
  const globalMatches=parsed.filter(u=>u.id!==me.id&&(u.priv||'101')[0]!=='0'&&!myMatches.some(m=>m.id===u.id));
  renderList(myMatches,globalMatches,true);
}
function renderList(myMatches,globalMatches,isSearch){
  let h='';
  if(!isSearch&&curTab==='all'){
    h+=`<div class="item" onclick="openChat('fav','Избранное','⭐',null)"><div class="c-ava">⭐</div><div><div style="font-weight:700">Избранное</div><div style="font-size:12px;color:var(--sub)">Список покупок и заметки</div></div></div><div class="item" onclick="openChat('ai','EvaST AI','🧠',null)"><div class="ai-badge">✨</div><div><div style="font-weight:700">EvaST AI <span style="color:#a855f7">✔</span></div><div style="font-size:12px;color:#4ade80">● всегда готов к работе • 13 функций</div></div></div>`;
  }
  if(isSearch){
    h+=`<div class="ttl">Мои контакты и подписки (${myMatches.length})</div>`;
    if(!myMatches.length)h+=`<div style="color:var(--sub);font-size:13px;padding:4px 8px">Совпадений в контактах нет</div>`;
    myMatches.forEach(u=>{const nm=aliases[u.username]||u.name;h+=`<div class="item" onclick='openPeerObj(${JSON.stringify(u)})'><div class="c-ava">${avaHtml(u.avatar)}</div><div><div style="font-weight:700">${nm}</div><div style="font-size:12px;color:var(--sub)">@${u.username}</div></div></div>`;});
    h+=`<div class="ttl">Глобальный поиск (${globalMatches.length})</div>`;
    if(!globalMatches.length)h+=`<div style="color:var(--sub);font-size:13px;padding:4px 8px">Людей или каналов не найдено</div>`;
    globalMatches.forEach(u=>{
      const isFr=friends.some(f=>f.id===u.id),unTxt=(u.priv||'101')[2]==='0'?'скрыт':'@'+u.username,badge=u.isChan?'📢 Канал':(u.isGrp?'👥 Группа':'+ Друг');
      h+=`<div class="item" onclick='openPeerObj(${JSON.stringify(u)})'><div class="c-ava">${avaHtml(u.avatar)}</div><div style="min-width:0"><div style="font-weight:700">${u.name}</div><div style="font-size:12px;color:var(--sub)">${unTxt}</div></div><button class="add-f ${isFr?'ok':''}" onclick='toggleFr(event,${JSON.stringify(u)})'>${isFr?'Добавлен':badge}</button></div>`;
    });
  }else{
    let list=friends;
    if(curTab==='dm')list=friends.filter(f=>!f.isGrp&&!f.isChan);
    else if(curTab==='grp')list=friends.filter(f=>f.isGrp);
    else if(curTab==='chn')list=friends.filter(f=>f.isChan);
    h+=`<div class="ttl">Чаты (${list.length})</div>`;
    if(!list.length)h+=`<div style="color:var(--sub);font-size:13px;padding:8px">В этой папке пока пусто. Найди людей или каналы через @username!</div>`;
    list.forEach(f=>{const nm=aliases[f.username]||f.name,sub=f.isChan?('Канал @'+f.username):(f.isGrp?('Группа @'+f.username):(f.bio||'@'+f.username));h+=`<div class="item" onclick='openPeerObj(${JSON.stringify(f)})'><div class="c-ava">${avaHtml(f.avatar)}</div><div><div style="font-weight:700">${nm}</div><div style="font-size:12px;color:var(--sub)">${sub}</div></div></div>`;});
  }
  document.getElementById('chat-list').innerHTML=h;
}

function toggleFr(e,u){e.stopPropagation();const idx=friends.findIndex(f=>f.id===u.id);if(idx>=0)friends.splice(idx,1);else friends.push(u);localStorage.setItem(getFrKey(),JSON.stringify(friends));onSearchInput();renderStories();}
function openPeerObj(u){const rm=(u.isGrp||u.isChan)?u.id:[me.id,u.id].sort().join('_');openChat(rm,aliases[u.username]||u.name,u.avatar,(u.isGrp||u.isChan)?null:u,u);}

function openChat(rm,nm,av,peer,obj){
  room=rm;peerU=peer;selMid=null;replyObj=null;hideRx();cancelReply();
  document.getElementById('stk-bar').style.display='none';
  document.getElementById('ai-chips').style.display=rm==='ai'?'flex':'none';
  document.getElementById('ch-nm').textContent=nm;
  const chAva=document.getElementById('ch-ava');
  if(rm==='ai'){chAva.className='ai-badge';chAva.style.width='38px';chAva.style.height='38px';chAva.innerHTML='✨';}
  else{chAva.className='c-ava';chAva.style.width='38px';chAva.style.height='38px';chAva.innerHTML=avaHtml(av);}
  document.getElementById('ch-sub').textContent=peer?(peer.bio||'@'+peer.username):(rm==='ai'?'всегда готов к работе • онлайн':(obj&&obj.isChan?('Канал @'+obj.username):'личное хранилище / группа'));
  document.getElementById('ren-btn').style.display=peer?'inline-block':'none';
  document.getElementById('blk-btn').style.display=peer?'inline-block':'none';
  const isReadOnly=obj&&obj.isChan&&obj.owner&&obj.owner!==me.id;
  document.getElementById('chat-ctr').style.display=isReadOnly?'none':'flex';
  applyWall();renderPin();loadMsgs();clearInterval(pollT);
  if(peer||(obj&&(obj.isChan||obj.isGrp)))pollT=setInterval(loadMsgs,2500);
  showScr('s3');
}

function applyWall(){
  const box=document.getElementById('msgs');box.style.backgroundImage='none';box.style.backgroundColor='transparent';
  if(st.wall)box.style.backgroundImage=`url(${st.wall})`;else if(st.wCol)box.style.backgroundColor=st.wCol;
  else if(st.wEm){const ns=['http:/','/www.w3.org/2000/svg'].join(''),svg=`<svg xmlns='${ns}' width='64' height='64'><text x='16' y='40' font-size='26' opacity='0.14'>${st.wEm}</text></svg>`;box.style.backgroundImage=`url("data:image/svg+xml;utf8,${encodeURIComponent(svg)}")`;}
}

async function loadMsgs(){
  let arr=new Array();
  if(room==='fav'||room==='ai'){
    arr=localMsgs[room]||new Array();
    if(room==='ai'&&!arr.length){arr=[{id:'m0',sender:'ai',name:'EvaST AI',text:'Привет! Я EvaST AI ✨ — всегда готов к работе!\nВыбери игру кнопками снизу или напиши мне!',time:nowT()}];localMsgs.ai=arr;saveLm();}
  }else{
    const res=await api(`messages?select=*${AMP}room=eq.${encodeURIComponent(room)}${AMP}order=id.asc`);
    if(res.length){const oldLen=(localMsgs[room]||new Array()).length;if(oldLen&&res.length>oldLen&&res[res.length-1].sender!==me.id)playTun();localMsgs[room]=res;saveLm();}
    arr=localMsgs[room]||new Array();
  }
  renderMsgs(arr);
}

function renderMsgs(arr){
  const box=document.getElementById('msgs'),atBot=box.scrollHeight-box.scrollTop-box.clientHeight<80;
  box.innerHTML=arr.map(m=>{
    const isMe=m.sender===me.id;let body='';
    if(m.text&&m.text.startsWith('IMG:'))body=`<img class="m-img" src="${m.text.slice(4)}">`;
    else if(m.text&&m.text.startsWith('VID:'))body=`<video class="m-vid" src="${m.text.slice(4)}" controls playsinline></video>`;
    else if(m.text&&m.text.startsWith('AUD:'))body=`<audio class="m-aud" src="${m.text.slice(4)}" controls></audio>`;
    else if(m.text&&m.text.startsWith('STK:'))body=`<div class="m-stk">${m.text.slice(4)}</div>`;
    else if(m.text&&m.text.startsWith('POLL:')){const pts=m.text.slice(5).split('|');body=`<div style="font-weight:800;margin-bottom:4px">📊 ${esc(pts[0])}</div>`+pts.slice(1).map((o,i)=>`<div class="poll-opt" onclick="votePoll(event,'${m.id}',${i})"><span>${esc(o)}</span><span>Голос</span></div>`).join('');}
    else body=`<div class="${m.done?'chk-item done':''}">${esc(m.text||'')}</div>`;
    const rep=m.rep?`<div class="m-rep">${esc(m.rep)}</div>`:'',rx=m.rx?`<div class="m-rx">${m.rx}</div>`:'';
    return `<div id="msg_${m.id}" class="m ${isMe?'me':''}" onclick="onMsgClick(event,'${m.id}')">${!isMe&&m.name?`<div class="m-h">${esc(m.name)}</div>`:''}${rep}${body}${rx}<div class="m-t">${m.time||''}</div></div>`;
  }).join('');
  if(atBot)box.scrollTop=box.scrollHeight;
}

function togTimer(){secTmr=!secTmr;document.getElementById('tmr-btn').classList.toggle('tmr',secTmr);alert(secTmr?'⏳ Таймер включён: следующее СМС исчезнет через 10 сек!':'⏳ Таймер выключен');}
function votePoll(e){e.stopPropagation();alert('✅ Твой голос учтён!');}
function makePoll(){const q=prompt('Вопрос опроса:');if(!q||!q.trim())return;const o1=prompt('Вариант 1:','Да'),o2=prompt('Вариант 2:','Нет');if(o1&&o2)send(`POLL:${q.trim()}|${o1.trim()}|${o2.trim()}`);}

async function send(customTxt){
  const inp=document.getElementById('m-in'),txt=customTxt!==undefined?customTxt:inp.value.trim();
  if(!txt)return;
  if(peerU&&getBlk().includes(peerU.username))return alert('Пользователь в чёрном списке!');
  if(peerU&&(peerU.priv||'101')[1]==='1'&&!friends.some(f=>f.id===peerU.id))return alert('Пользователь принимает сообщения только от друзей 🔒');
  if(customTxt===undefined)inp.value='';
  playTun();if(/ура|поздравляю|🎉|салют/i.test(txt))spawnConfetti();
  const mid='m_'+Date.now(),isSec=secTmr;
  if(secTmr){secTmr=false;document.getElementById('tmr-btn').classList.remove('tmr');}
  const msg={id:mid,room,sender:me.id,name:me.name,text:(isSec?'⏳ ':'')+txt,rep:replyObj?replyObj.txt:'',time:nowT(),rx:''};
  cancelReply();localMsgs[room]=[...(localMsgs[room]||new Array()),msg];saveLm();renderMsgs(localMsgs[room]);
  if(room==='ai')setTimeout(()=>aiReply(txt),350);else if(room!=='fav')await api('messages','POST',[msg]);
  if(isSec)setTimeout(()=>{selMid=mid;delSel();},10000);
}

function showBoard(b){const m=b.map((v,i)=>v||(i+1));return `${m[0]} | ${m[1]} | ${m[2]}\n---------\n${m[3]} | ${m[4]} | ${m[5]}\n---------\n${m[6]} | ${m[7]} | ${m[8]}`;}
function checkWin(b,s){return [[0,1,2],[3,4,5],[6,7,8],[0,3,6],[1,4,7],[2,5,8],[0,4,8],[2,4,6]].some(c=>b[c[0]]===s&&b[c[1]]===s&&b[c[2]]===s);}

function aiReply(q){
  const t=q.toLowerCase().trim();let ans='';
  if(t.includes('крестик')){aiGame={type:'ttt',b:new Array(9).fill('')};ans='❌⭕ Крестики-нолики! Ты за ❌. Пиши клетку (1–9):\n\n'+showBoard(aiGame.b);}
  else if(aiGame&&aiGame.type==='ttt'&&/^[1-9]$/.test(t)){
    const idx=parseInt(t,10)-1;
    if(aiGame.b[idx])ans='Клетка занята! Выбери другую (1–9):\n\n'+showBoard(aiGame.b);
    else{
      aiGame.b[idx]='❌';
      if(checkWin(aiGame.b,'❌')){ans='🏆 Ты победил!\n\n'+showBoard(aiGame.b);aiGame=null;spawnConfetti();}
      else if(!aiGame.b.includes('')){ans='🤝 Ничья!\n\n'+showBoard(aiGame.b);aiGame=null;}
      else{
        const free=aiGame.b.map((v,i)=>v===''?i:-1).filter(i=>i>=0);
        aiGame.b[free[Math.floor(Math.random()*free.length)]]='⭕';
        if(checkWin(aiGame.b,'⭕')){ans='✨ Я победил!\n\n'+showBoard(aiGame.b);aiGame=null;}
        else ans='Твой ход (1–9):\n\n'+showBoard(aiGame.b);
      }
    }
  }else if(t==='21'||t.includes('очко')){const c1=Math.floor(Math.random()*10)+2,c2=Math.floor(Math.random()*10)+2;aiGame={type:'bj',sum:c1+c2};ans=`🃏 21 очко! Карты: ${c1} и ${c2} (Сумма: ${aiGame.sum}).\nНапиши «ещё» или «стоп».`;}
  else if(aiGame&&aiGame.type==='bj'&&(t==='еще'||t==='ещё'||t==='стоп')){
    if(t.startsWith('ещ')){const c=Math.floor(Math.random()*10)+2;aiGame.sum+=c;if(aiGame.sum>21){ans=`💥 Выпало ${c}. Сумма: ${aiGame.sum} — перебор!`;aiGame=null;}else ans=`🃏 Выпало ${c}. Сумма: ${aiGame.sum}. «ещё» или «стоп»?`;}
    else{const bot=Math.floor(Math.random()*6)+17;ans=`Ты: ${aiGame.sum}, я: ${bot}. `+(aiGame.sum>=bot?'🏆 Ты победил!':'✨ Я победил!');aiGame=null;}
  }else if(t.includes('флаг')){const fl=[['🇯🇵','япония'],['🇧🇷','бразилия'],['🇨🇦','канада'],['🇫🇷','франция'],['🇩🇪','германия']],r=fl[Math.floor(Math.random()*fl.length)];aiGame={type:'flag',ans:r[1]};ans='🏳️ Чей флаг: '+r[0];}
  else if(aiGame&&aiGame.type==='flag'){ans=t.includes(aiGame.ans)?'🏆 Верно!':'Это: '+aiGame.ans.toUpperCase();aiGame=null;}
  else if(t.includes('математик')){const a=Math.floor(Math.random()*30)+10,b=Math.floor(Math.random()*30)+10;aiGame={type:'math',ans:String(a+b)};ans=`➕ Сколько будет ${a} + ${b}?`;}
  else if(aiGame&&aiGame.type==='math'){ans=t===aiGame.ans?'⚡ Точно!':'Ответ: '+aiGame.ans;aiGame=null;}
  else if(t.includes('виселиц')){const wds=['космос','телефон','пицца','ракета','динозавр','компьютер'],w=wds[Math.floor(Math.random()*wds.length)];aiGame={type:'hang',w,mask:new Array(w.length).fill('_'),tries:6};ans=`🔤 Слово из ${w.length} букв: ${aiGame.mask.join(' ')}\nПиши по одной букве.`;}
  else if(aiGame&&aiGame.type==='hang'&&/^[а-яё]$/.test(t)){
    if(aiGame.w.includes(t)){for(let i=0;i<aiGame.w.length;i++)if(aiGame.w[i]===t)aiGame.mask[i]=t;if(!aiGame.mask.includes('_')){ans=`🎉 Победа! Слово: «${aiGame.w.toUpperCase()}»!`;aiGame=null;}else ans=`✅ Есть! ${aiGame.mask.join(' ')}`;}
    else{aiGame.tries--;if(aiGame.tries<=0){ans=`💀 Было слово «${aiGame.w.toUpperCase()}».`;aiGame=null;}else ans=`❌ Нет. Попыток: ${aiGame.tries}\n${aiGame.mask.join(' ')}`;}
  }else if(t.includes('викторин')){const qs=[['Самая большая планета?','юпитер'],['Сколько континентов на Земле?','6'],['Самое глубокое озеро мира?','байкал']],r=qs[Math.floor(Math.random()*qs.length)];aiGame={type:'quiz',ans:r[1]};ans='🧠 '+r[0];}
  else if(aiGame&&aiGame.type==='quiz'){ans=t.includes(aiGame.ans)?'🏆 Верно!':'Ответ: '+aiGame.ans;aiGame=null;}
  else if(t.includes('кнб')||t==='камень'||t==='ножницы'||t==='бумага'){if(t.includes('кнб'))ans='✊✌️🖐️ Напиши: «камень», «ножницы» или «бумага».';else{const o=['камень','ножницы','бумага'],b=o[Math.floor(Math.random()*3)],w=(t==='камень'&&b==='ножницы')||(t==='ножницы'&&b==='бумага')||(t==='бумага'&&b==='камень');ans=`Мой выбор: ${b}! `+(t===b?'🤝 Ничья!':(w?'🎉 Ты выиграл!':'✨ Я выиграл!'));}}
  else if(t.includes('число')){aiGame={type:'num',val:Math.floor(Math.random()*50)+1,tries:0};ans='🎲 Загадал от 1 до 50! Пиши вариант.';}
  else if(aiGame&&aiGame.type==='num'&&/^\d+$/.test(t)){const g=parseInt(t,10);aiGame.tries++;if(g===aiGame.val){ans=`🎉 Точно! Это ${g}!`;aiGame=null;}else ans=g<aiGame.val?'⬆️ БОЛЬШЕ!':'⬇️ МЕНЬШЕ!';}
  else if(t.includes('загадк')){const r=[['Висит груша — нельзя скушать?','лампочка'],['Зимой и летом одним цветом?','ёлка']][Math.floor(Math.random()*2)];aiGame={type:'rid',ans:r[1]};ans='🧩 '+r[0];}
  else if(aiGame&&aiGame.type==='rid'){ans=t.includes(aiGame.ans)?'👏 Верно!':'Подсказка: на «'+aiGame.ans[0].toUpperCase()+'».';if(t.includes(aiGame.ans))aiGame=null;}
  else if(t.includes('шар'))ans=['Бесспорно! 🔮','Определённо да ✨','Спроси позже ⏳','Звёзды говорят — ДА! 🌟'][Math.floor(Math.random()*4)];
  else if(t.includes('монетк'))ans=Math.random()<0.5?'🪙 Выпал ОРЁЛ!':'🪙 Выпала РЕШКА!';
  else if(t.includes('ник'))ans='✨ Ник: @'+['shadow_rex','cyber_nova','neon_wolf','lunar_star','alpha_dino'][Math.floor(Math.random()*5)]+(Math.floor(Math.random()*89)+10);
  else if(t.includes('пароль'))ans='🔐 Пароль: '+(Math.floor(Math.random()*899999)+100000);
  else ans='Я всегда готов к работе! ✨ Выбери игру кнопкой снизу.';
  localMsgs.ai.push({id:'m_'+Date.now(),sender:'ai',name:'EvaST AI',text:ans,time:nowT(),rx:''});
  saveLm();playTun();if(room==='ai')renderMsgs(localMsgs.ai);
}

let dCv=document.getElementById('draw-cv'),dCtx=dCv.getContext('2d'),isDrw=false;
dCtx.strokeStyle='#c084fc';dCtx.lineWidth=4;dCtx.lineCap='round';
dCv.onpointerdown=e=>{isDrw=true;dCtx.beginPath();dCtx.moveTo(e.offsetX,e.offsetY);};
dCv.onpointermove=e=>{if(!isDrw)return;dCtx.lineTo(e.offsetX,e.offsetY);dCtx.stroke();};
window.addEventListener('pointerup',()=>{isDrw=false;});
function openDraw(){clrDraw();document.getElementById('draw-modal').style.display='flex';}
function clrDraw(){dCtx.fillStyle='#150f29';dCtx.fillRect(0,0,260,260);}
function sendDraw(){document.getElementById('draw-modal').style.display='none';send('IMG:'+dCv.toDataURL('image/png'));}

let rec=null,chunks=new Array();
async function togVoice(){
  const btn=document.getElementById('mic-btn');
  const micSvg='<svg width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="M12 2a3 3 0 0 0-3 3v7a3 3 0 0 0 6 0V5a3 3 0 0 0-3-3Z"/><path d="M19 10v2a7 7 0 0 1-14 0v-2"/><line x1="12" y1="19" x2="12" y2="22"/></svg>';
  const stopSvg='<svg width="15" height="15" viewBox="0 0 24 24" fill="currentColor"><rect x="4" y="4" width="16" height="16" rx="3"/></svg>';
  if(rec&&rec.state==='recording'){rec.stop();btn.classList.remove('rec');btn.innerHTML=micSvg;return;}
  try{
    const stream=await navigator.mediaDevices.getUserMedia({audio:true});
    rec=new MediaRecorder(stream);chunks=new Array();
    rec.ondataavailable=e=>{if(e.data.size>0)chunks.push(e.data);};
    rec.onstop=()=>{stream.getTracks().forEach(t=>t.stop());const blob=new Blob(chunks,{type:'audio/webm'});const r=new FileReader();r.onload=ev=>send('AUD:'+ev.target.result);r.readAsDataURL(blob);};
    rec.start();btn.classList.add('rec');btn.innerHTML=stopSvg;
  }catch(e){alert('Разреши доступ к микрофону (работает на HTTPS / Netlify) 🎤');}
}
function sendMedia(inp){const f=inp.files[0];if(!f)return;const v=f.type.startsWith('video/');const r=new FileReader();r.onload=e=>send((v?'VID:':'IMG:')+e.target.result);r.readAsDataURL(f);}
function togStk(){const b=document.getElementById('stk-bar');b.style.display=b.style.display==='grid'?'none':'grid';}
function sendStk(s){document.getElementById('stk-bar').style.display='none';send('STK:'+s);}
function onMsgClick(e,id){
  e.stopPropagation();
  if(room==='fav'){const m=(localMsgs.fav||new Array()).find(x=>x.id===id);if(m&&!m.text.includes(':')){m.done=!m.done;saveLm();renderMsgs(localMsgs.fav);return;}}
  selMid=id;document.getElementById('rx-pop').style.display='flex';
}
function hideRx(){document.getElementById('rx-pop').style.display='none';}
async function setRx(emo){if(!selMid)return;const arr=localMsgs[room]||new Array(),m=arr.find(x=>x.id===selMid);if(m){m.rx=m.rx===emo?'':emo;saveLm();renderMsgs(arr);if(peerU)await api('messages?id=eq.'+selMid,'PATCH',{rx:m.rx});}hideRx();}
function replySel(){const m=(localMsgs[room]||new Array()).find(x=>x.id===selMid);if(m){replyObj={txt:m.name+': '+(m.text.includes(':')?'Медиа':m.text)};document.getElementById('rep-bar').style.display='flex';document.getElementById('rep-txt').textContent='↩️ '+replyObj.txt;}hideRx();}
function cancelReply(){replyObj=null;document.getElementById('rep-bar').style.display='none';}
async function editSel(){const arr=localMsgs[room]||new Array(),m=arr.find(x=>x.id===selMid);if(m&&m.sender===me.id&&!m.text.includes(':')){const nt=prompt('Изменить:',m.text);if(nt&&nt.trim()){m.text=nt.trim();saveLm();renderMsgs(arr);if(peerU)await api('messages?id=eq.'+selMid,'PATCH',{text:m.text});}}hideRx();}
function pinSel(){const m=(localMsgs[room]||new Array()).find(x=>x.id===selMid);if(m){pins[room]={id:m.id,txt:m.text.includes(':')?'Медиа':m.text};localStorage.setItem('ev_pn',JSON.stringify(pins));renderPin();}hideRx();}
async function delSel(){if(!selMid)return;localMsgs[room]=(localMsgs[room]||new Array()).filter(x=>x.id!==selMid);saveLm();renderMsgs(localMsgs[room]);if(peerU)await api('messages?id=eq.'+selMid,'DELETE');hideRx();}
function clearChat(){if(confirm('Очистить чат?')){localMsgs[room]=new Array();saveLm();aiGame=null;loadMsgs();}}
function renderPin(){const pb=document.getElementById('pin-bar'),p=pins[room];if(p){pb.style.display='flex';document.getElementById('pin-txt').textContent='📌 '+p.txt;}else pb.style.display='none';}
function unpinMsg(e){e.stopPropagation();delete pins[room];localStorage.setItem('ev_pn',JSON.stringify(pins));renderPin();}
function scrollToPin(){const p=pins[room];if(p){const el=document.getElementById('msg_'+p.id);if(el)el.scrollIntoView({behavior:'smooth'});}}
function renamePeer(){if(!peerU)return;const nn=prompt('Новое имя:',aliases[peerU.username]||peerU.name);if(nn&&nn.trim()){aliases[peerU.username]=nn.trim();localStorage.setItem('ev_al',JSON.stringify(aliases));document.getElementById('ch-nm').textContent=nn.trim();}}
function getBlk(){return(me.blocked||'').split(',').filter(Boolean);}
function togBlock(){if(!peerU)return;let b=getBlk();if(b.includes(peerU.username))b=b.filter(x=>x!==peerU.username);else b.push(peerU.username);me.blocked=b.join(',');localStorage.setItem('ev_u',JSON.stringify(me));api('users?id=eq.'+me.id,'PATCH',{blocked:me.blocked});alert(b.includes(peerU.username)?'Заблокирован 🚫':'Разблокирован ✅');}

async function makeGroup(){
  const cnt=friends.filter(f=>f.isGrp).length;if(cnt>=4)return alert('Бесплатный лимит: 4 группы (4/4) 🔒');
  const gn=prompt(`Название группы (${cnt}/4):`);if(!gn||!gn.trim())return;
  const un=(prompt('Придумай @username группы:','grp_'+Math.floor(Math.random()*899+100))||'').toLowerCase().replace(/[^a-z0-9_]/g,'');
  if(un.length<3)return alert('Минимум 3 символа!');
  const g={id:'grp_'+Date.now(),username:un,name:gn.trim(),avatar:'👥',isGrp:true,owner:me.id};
  await api('users','POST',[{id:g.id,username:g.username,name:g.name,avatar:g.avatar,pass:'000000',priv:'101|grp|'+me.id,blocked:''}]);
  friends.unshift(g);localStorage.setItem(getFrKey(),JSON.stringify(friends));renderList(new Array(),new Array(),false);
}
async function makeChan(){
  const cnt=friends.filter(f=>f.isChan).length;if(cnt>=2)return alert('Бесплатный лимит: 2 канала (2/2) 🔒');
  const cn=prompt(`Название канала (${cnt}/2):`);if(!cn||!cn.trim())return;
  const un=(prompt('Придумай @username канала:','chn_'+Math.floor(Math.random()*899+100))||'').toLowerCase().replace(/[^a-z0-9_]/g,'');
  if(un.length<3)return alert('Минимум 3 символа!');
  const c={id:'chn_'+Date.now(),username:un,name:cn.trim(),avatar:'📢',isChan:true,owner:me.id};
  await api('users','POST',[{id:c.id,username:c.username,name:c.name,avatar:c.avatar,pass:'000000',priv:'101|chn|'+me.id,blocked:''}]);
  friends.unshift(c);localStorage.setItem(getFrKey(),JSON.stringify(friends));renderList(new Array(),new Array(),false);
}

function togFolder(id){document.getElementById(id).classList.toggle('open');}
function openSet(){updSetUI();showScr('s4');}
function updSetUI(){
  ['','t-lav','t-black','t-white'].forEach((t,i)=>document.getElementById(['th-def','th-lav','th-black','th-white'][i]).classList.toggle('sel',st.th===t));
  document.getElementById('sh-rnd').classList.toggle('sel',!st.sq);document.getElementById('sh-sq').classList.toggle('sel',!!st.sq);
  const gl=document.getElementById('gls-pill');gl.textContent=st.glass?'ВКЛ':'ВЫКЛ';gl.classList.toggle('on',!!st.glass);
  document.getElementById('clr-wall-btn').style.display=st.wall?'block':'none';
  const pv=(me&&me.priv)||'101';Array(0,1,2).forEach(i=>{const el=document.getElementById('pv-'+i),on=pv[i]==='1';el.textContent=on?'ВКЛ':'ВЫКЛ';el.classList.toggle('on',on);});
  const lk=document.getElementById('lk-pill');lk.textContent=st.lock?'ВКЛ':'ВЫКЛ';lk.classList.toggle('on',st.lock);
  const sn=document.getElementById('snd-pill');sn.textContent=st.snd?'ВКЛ':'ВЫКЛ';sn.classList.toggle('on',st.snd);
}
function setTheme(t){st.th=t;applyStyles();saveSt();updSetUI();}
function setShape(s){st.sq=s;applyStyles();saveSt();updSetUI();}
function togGlass(){st.glass=!st.glass;applyStyles();saveSt();updSetUI();}
function setWallImg(inp){const f=inp.files[0];if(!f)return;const r=new FileReader();r.onload=e=>{st.wall=e.target.result;st.wCol='';st.wEm='';saveSt();updSetUI();};r.readAsDataURL(f);}
function clrWall(){st.wall='';saveSt();updSetUI();}
function setWallCol(c){st.wCol=st.wCol===c?'':c;st.wall='';st.wEm='';saveSt();initUI();}
function setWallEm(e){st.wEm=st.wEm===e?'':e;st.wall='';st.wCol='';saveSt();initUI();}
function setMenuEm(e){st.mEm=st.mEm===e?'':e;saveSt();initUI();}
function togPriv(i){let a=((me.priv||'101').split('|')[0]).split('');a[i]=a[i]==='1'?'0':'1';me.priv=a.join('');localStorage.setItem('ev_u',JSON.stringify(me));api('users?id=eq.'+me.id,'PATCH',{priv:me.priv});updSetUI();}
function togLock(){st.lock=!st.lock;saveSt();updSetUI();}
function togSnd(){st.snd=!st.snd;saveSt();updSetUI();if(st.snd)playTun();}
async function changePass(){const op=document.getElementById('old-pass').value.trim(),np=document.getElementById('new-pass').value.trim();if(me.pass&&op!==me.pass)return alert('Старый пароль неверный!');if(!/^\d{6}$/.test(np))return alert('Нужно 6 цифр!');me.pass=np;localStorage.setItem('ev_u',JSON.stringify(me));await api('users?id=eq.'+me.id,'PATCH',{pass:np});document.getElementById('old-pass').value='';document.getElementById('new-pass').value='';alert('Пароль изменён! 🔒');}
function clearCache(){localMsgs=new Object();saveLm();alert('Кэш очищен!');}
function unlockApp(){if(document.getElementById('lk-pin').value.trim()===me.pass){document.getElementById('lock-scr').style.display='none';goList();}else alert('Неверный код-пароль!');}
function saveSt(){localStorage.setItem('ev_st',JSON.stringify(st));}
function saveLm(){localStorage.setItem('ev_lm',JSON.stringify(localMsgs));}
function nowT(){const d=new Date();return String(d.getHours()).padStart(2,'0')+':'+String(d.getMinutes()).padStart(2,'0');}
function esc(s){return s.replace(/[&<>]/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;'}[c]));}

initUI();
if(me){if(st.lock){document.getElementById('lk-user').textContent='Вход для @'+me.username;document.getElementById('lock-scr').style.display='flex';}else goList();}
</script>
</div>
</body>
</html>
