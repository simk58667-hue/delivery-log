<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="mobile-web-app-capable" content="yes">
<meta name="theme-color" content="#004ea2">
<title>산양유 배송일지</title>
<link rel="icon" type="image/svg+xml" href="data:image/svg+xml,<svg xmlns='http://w3.org' viewBox='0 0 100 100'><rect width='100' height='100' rx='22' fill='%23004ea2'/><text x='50' y='66' font-size='54' text-anchor='middle'>🚚</text></svg>">
<style>
body{font-family:sans-serif;margin:0;padding:12px;background:#f2f5f9}
.top{background:#004ea2;color:#fff;padding:14px;border-radius:8px;text-align:center;font-weight:bold;font-size:18px;margin-bottom:12px}
.box{background:#fff;padding:14px;border-radius:8px;margin-bottom:12px;box-shadow:0 1px 3px rgba(0,0,0,.1)}
.tit{font-weight:bold;color:#004ea2;border-bottom:1px solid #eee;padding-bottom:6px;margin-bottom:10px;font-size:15px}
.row{display:flex;gap:8px;margin-bottom:10px}.col{flex:1}
label{display:flex;align-items:center;justify-content:space-between;font-size:12px;font-weight:bold;color:#555;margin-bottom:4px}
input,select{width:100%;padding:9px;border:1px solid #ccc;border-radius:5px;box-sizing:border-box;font-size:14px;background:#fff}
.fbtn{background:#eef4fc;color:#004ea2;border:1px solid #b6d4fe;border-radius:4px;padding:2px 6px;font-size:11px;font-weight:bold;cursor:pointer}
.sbtn{width:100%;padding:8px;margin-top:6px;background:#e9ecef;border:1px solid #ccc;border-radius:5px;font-size:13px;font-weight:bold}
canvas{border:2px solid #004ea2;border-radius:6px;background:#fff;touch-action:none;display:block;width:100%;max-width:340px;height:150px;margin:4px auto 0}
.mbtn{width:100%;padding:14px;border:none;border-radius:8px;font-size:16px;font-weight:bold;margin-bottom:10px}
.b2{background:#fee500;color:#000}.b4{background:#dc3545;color:#fff;font-size:14px;padding:11px}
img{width:100%;max-height:180px;object-fit:contain;margin-top:8px;display:none;border-radius:5px;border:1px solid #ddd}
</style>
</head>
<body>
<div class="top">🚚 산양유 배송일지 (괴산 자연드림)</div>

<div class="box">
  <div class="tit">1. 운행 및 상차 정보 (나주 다도면)</div>
  <div class="row">
    <div class="col"><label>배송일자 (수/토)</label><input type="date" id="d1" onchange="autoSave()"></div>
    <div class="col"><label>상차/출발시간</label><input type="time" id="d2" value="09:00" onchange="autoSave()"><button type="button" class="sbtn" onclick="now('d2')">현재시간</button></div>
  </div>
  <div class="row">
    <div class="col"><label>납품수량 (1차)</label><input type="number" id="d3" placeholder="예: 100" oninput="autoSave()"></div>
    <div class="col"><label>2차 납품수량</label><input type="number" id="d4" placeholder="예: 50" oninput="autoSave()"></div>
  </div>
</div>

<div class="box">
  <div class="tit">2. 상행 충전 및 괴산 하차</div>
  <div class="row">
    <div class="col">
      <label>상행 <button type="button" class="fbtn" id="sb1" onclick="toggleSort('d5','sb1')">휴게소명 ⇅</button></label>
      <select id="d5" onchange="autoSave()"></select>
    </div>
    <div class="col"><label>상행 충전 금액(원)</label><input type="number" id="d6" placeholder="예: 18500" oninput="autoSave()"></div>
  </div>
  <div class="row">
    <div class="col"><label>괴산 도착/하차시간</label><input type="time" id="d7" value="12:45" onchange="autoSave()"><button type="button" class="sbtn" onclick="now('d7')">현재시간</button></div>
    <div class="col"><label>하차 냉장온도 (숫자)</label><input type="number" step="0.1" id="d8" placeholder="예: 2.5" oninput="autoSave()"></div>
  </div>
</div>

<div class="box">
  <div class="tit">3. 하행 충전 및 나주 복귀</div>
  <div class="row">
    <div class="col">
      <label>하행 <button type="button" class="fbtn" id="sb2" onclick="toggleSort('d9','sb2')">휴게소명 ⇅</button></label>
      <select id="d9" onchange="autoSave()"></select>
    </div>
    <div class="col"><label>하행 충전 금액(원)</label><input type="number" id="d10" placeholder="예: 21000" oninput="autoSave()"></div>
  </div>
  <div class="row">
    <div class="col"><label>나주 복귀시간</label><input type="time" id="d11" value="16:50" onchange="autoSave()"><button type="button" class="sbtn" onclick="now('d11')">현재시간</button></div>
  </div>
  <div class="row">
    <div class="col"><label>목적지 근처 추가 충전소</label><input type="text" id="d12_name" placeholder="예: 다도면사무소" oninput="autoSave()"></div>
    <div class="col"><label>추가 충전 금액(원)</label><input type="number" id="d12" placeholder="예: 2000" oninput="autoSave()"></div>
  </div>
</div>

<div class="box">
  <div class="tit">4. 증빙 사진 첨부</div>
  <label>📸 납품사진 1</label><input type="file" id="f1" accept="image/*" onchange="img(this,'p1')"><img id="p1">
  <label style="margin-top:12px">📸 납품사진 2</label><input type="file" id="f2" accept="image/*" onchange="img(this,'p2')"><img id="p2">
  <label style="margin-top:12px">🌡️ 온도기록지사진</label><input type="file" id="f3" accept="image/*" onchange="img(this,'p3')"><img id="p3">
</div>

<div class="box">
  <div class="tit">5. 거래처 수령 확인 서명</div>
  <label>✍️ 아래 파란 칸에 손가락으로 서명해 주세요</label>
  <canvas id="cv" width="340" height="150"></canvas>
  <button type="button" class="sbtn" onclick="clr()">서명 지우기</button>
</div>
<script>
const ids=['d1','d2','d3','d4','d5','d6','d7','d8','d9','d10','d11','d12_name','d12'];
const $=id=>document.getElementById(id),cv=$('cv'),ctx=cv.getContext('2d');
const stations=['이서휴게소','익산미륵사지휴게소','벌곡휴게소','신탄진휴게소','죽암휴게소','오창휴게소'];
const sortState={d5:0,d9:0};
let ok=false,drw=false;

function renderStations(selId,defaultVal){
  const sel=$(selId),cur=sel.value||defaultVal;
  let list=[...stations];
  if(sortState[selId]===1)list.sort((a,b)=>a.localeCompare(b,'ko'));
  else if(sortState[selId]===2)list.sort((a,b)=>b.localeCompare(a,'ko'));
  sel.innerHTML=list.map(s=>`<option value="${s}">${s}</option>`).join('');
  if(list.includes(cur))sel.value=cur;
}

function toggleSort(selId,btnId){
  sortState[selId]=(sortState[selId]+1)%3;
  const labels=['휴게소명 ⇅','휴게소명 🔼','휴게소명 🔽'];
  $(btnId).innerText=labels[sortState[selId]];
  renderStations(selId,$(selId).value);
  autoSave();
}

const autoSave=()=>ids.forEach(k=>localStorage.setItem(k,$(k).value));

window.onload=()=>{
  renderStations('d5','신탄진휴게소');
  renderStations('d9','오창휴게소');
  $('d1').value=localStorage.getItem('d1')||new Date().toISOString().split('T')[0];
  ids.slice(1).forEach(k=>{if(localStorage.getItem(k))$(k).value=localStorage.getItem(k);});
  clr();
};

const now=id=>{const d=new Date();$(id).value=String(d.getHours()).padStart(2,'0')+':'+String(d.getMinutes()).padStart(2,'0');autoSave();};
const img=(el,pid)=>{const im=$(pid);if(el.files&&el.files[0]){const r=new FileReader();r.onload=e=>{im.src=e.target.result;im.style.display='block';};r.readAsDataURL(el.files[0]);}else im.style.display='none';};
const rst=()=>{if(confirm('현재 화면의 입력칸을 모두 비울까요?')){ids.forEach(k=>localStorage.removeItem(k));location.reload();}};
const ld=s=>new Promise(r=>{if(!s)return r(null);const i=new Image();i.onload=()=>r(i);i.onerror=()=>r(null);i.src=s;});

async function makeImg(lines){
  const p1=await ld($('p1').style.display==='block'?$('p1').src:'');
  const p2=await ld($('p2').style.display==='block'?$('p2').src:'');
  const p3=await ld($('p3').style.display==='block'?$('p3').src:'');
  return new Promise(r=>{
    const c=document.createElement('canvas');c.width=600;c.height=680;
    const x=c.getContext('2d');
    x.fillStyle='#fff';x.fillRect(0,0,600,680);
    x.fillStyle='#004ea2';x.fillRect(0,0,600,64);
    x.fillStyle='#fff';x.font='bold 24px sans-serif';x.fillText('🚚 산양유 배송일지 운행보고',24,42);
    x.fillStyle='#111';x.font='bold 20px sans-serif';
    lines.forEach((t,i)=>x.fillText(t,24,102+i*33));
    x.strokeStyle='#ccc';x.lineWidth=2;x.beginPath();x.moveTo(20,442);x.lineTo(580,442);x.stroke();
    x.font='bold 15px sans-serif';x.fillStyle='#004ea2';x.fillText('📸 증빙사진 및 거래처 수령 서명',24,468);
    const lbls=['납품사진 1','납품사진 2','온도기록지','수취인서명'];
    [p1,p2,p3,ok?cv:null].forEach((it,i)=>{
      const x0=20+i*142;
      x.strokeStyle='#004ea2';x.lineWidth=2;x.strokeRect(x0,480,134,155);
      if(it)x.drawImage(it,x0+2,482,130,151);
      else{x.fillStyle='#999';x.font='13px sans-serif';x.fillText('미첨부',x0+47,562);}
      x.fillStyle='#333';x.font='bold 12px sans-serif';x.textAlign='center';
      x.fillText(lbls[i],x0+67,655);x.textAlign='left';
    });
    x.strokeStyle='#004ea2';x.lineWidth=4;x.strokeRect(2,2,596,676);
    c.toBlob(r,'image/png');
  });
}

async function kakao(){
  autoSave();
  const q1=+$('d3').value||0,q2=+$('d4').value||0,f=n=>n?Number(n).toLocaleString()+'원':'0원';
  const extName=$('d12_name').value.trim(),extAmt=$('d12').value;
  const extTxt=(extName||extAmt)?` (추가: ${extName?extName+' ':''}${f(extAmt)})`:'';
  const lines=[
    '📅 '+$('d1').value+' (총 '+(q1+q2)+'개)',
    '🥛 1차 '+q1+'개 / 2차 '+q2+'개',
    '━━━━━━━━━━━━━━━━━━',
    '1️⃣ 출발: '+$('d2').value,
    '⚡ 상행: '+$('d5').value.replace('휴게소','')+' ('+f($('d6').value)+')',
    '2️⃣ 하차: '+$('d7').value+' ('+($('d8').value?'냉장 '+$('d8').value+'℃':'냉장 미입력')+')',
    '✍️ 수령: '+(ok?'서명완료':'확인완료'),
    '⚡ 하행: '+$('d9').value.replace('휴게소','')+' ('+f($('d10').value)+')',
    '3️⃣ 복귀 예상시간: '+$('d11').value+extTxt
  ];
  const txt='[산양유 배송일지 운행보고]\n'+lines.join('\n');
  try{await navigator.clipboard.writeText(txt);}catch(e){}
  const rb=await makeImg(lines),fs=rb?[new File([rb],'산양유_배송일지_'+$('d1').value+'.png',{type:'image/png'})]:[];
  if(navigator.share){
    try{await navigator.share(fs.length&&navigator.canShare&&navigator.canShare({files:fs})?{title:'산양유 배송일지',text:txt,files:fs}:{title:'산양유 배송일지',text:txt});}catch(e){}
  }else alert('보고서 텍스트가 복사되었습니다. 카톡에 붙여넣기 하세요.');
}

function clr(){ctx.fillStyle='#fff';ctx.fillRect(0,0,cv.width,cv.height);ctx.strokeStyle='#000';ctx.lineWidth=3;ctx.lineCap='round';ctx.lineJoin='round';ok=false;}
const pos=e=>{const r=cv.getBoundingClientRect(),cx=e.touches?e.touches[0].clientX:e.clientX,cy=e.touches?e.touches[0].clientY:e.clientY;return{x:(cx-r.left)*(cv.width/r.width),y:(cy-r.top)*(cv.height/r.height)};};
cv.ontouchstart=cv.onmousedown=e=>{if(e.cancelable)e.preventDefault();drw=true;const p=pos(e);ctx.beginPath();ctx.moveTo(p.x,p.y);};
cv.ontouchmove=cv.onmousemove=e=>{if(!drw)return;if(e.cancelable)e.preventDefault();const p=pos(e);ctx.lineTo(p.x,p.y);ctx.stroke();ok=true;};
cv.ontouchend=cv.onmouseup=cv.onmouseleave=()=>{drw=false;};
</script>
</body>
</html>

<button type="button" class="mbtn b2" onclick="kakao()">💬 최종담당자 카카오톡 전송</button>
<button type="button" class="mbtn b4" onclick="rst()">🔄 일일 데이터 초기화</button>
