<!doctype html>
<html lang="zh-Hant">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>日常財務簿｜個人財務管理</title>
<style>
:root{--bg:#f7f5ef;--paper:#fffefa;--ink:#343b34;--muted:#858b80;--line:#e9e6dc;--green:#82977c;--green2:#e8eee4;--rose:#c58e7d;--gold:#c5a66b;--shadow:0 8px 28px #544b3510}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--ink);font:15px/1.55 system-ui,-apple-system,"Noto Sans TC",sans-serif}
button,input,select,textarea{font:inherit}button{cursor:pointer;border:0;border-radius:12px;padding:10px 14px;background:var(--green);color:white;font-weight:650}button.secondary{background:#f0eee6;color:var(--ink);border:1px solid var(--line)}button.danger{background:#f7e9e5;color:#9b5545}button.small{padding:7px 10px;font-size:13px}
header{background:#fbfaf5;border-bottom:1px solid var(--line);position:sticky;top:0;z-index:5}.head{max-width:1180px;margin:auto;padding:15px 22px;display:flex;align-items:center;justify-content:space-between;gap:12px}.brand{display:flex;align-items:center;gap:10px;font-weight:800;font-size:18px}.mark{width:36px;height:36px;border-radius:12px;background:var(--green2);display:grid;place-items:center;color:#61765d;font-size:19px}
nav{display:flex;gap:5px;flex-wrap:wrap}.navbtn{background:transparent;color:var(--muted);padding:9px 11px}.navbtn.active{background:var(--green2);color:#526b4e}
main{max-width:1180px;margin:26px auto;padding:0 22px 60px}.page{display:none}.page.active{display:block}.topline{display:flex;justify-content:space-between;align-items:end;gap:14px;margin-bottom:20px;flex-wrap:wrap}h1{font-size:26px;margin:0 0 4px;letter-spacing:.02em}h2{font-size:17px;margin:0 0 14px}p.sub{color:var(--muted);margin:0;font-size:13px}
.cards{display:grid;grid-template-columns:repeat(4,1fr);gap:14px;margin-bottom:18px}.card,.panel{background:var(--paper);border:1px solid var(--line);border-radius:18px;padding:18px;box-shadow:var(--shadow)}.metric-label{font-size:13px;color:var(--muted)}.metric{font-size:26px;font-weight:780;margin-top:7px;letter-spacing:-.03em}.positive{color:#668362}.negative{color:#b87968}.panel{margin-bottom:16px}.grid2{display:grid;grid-template-columns:1.2fr .8fr;gap:16px}.toolbar{display:flex;gap:8px;align-items:center;flex-wrap:wrap}.field{display:flex;flex-direction:column;gap:5px;margin-bottom:12px}.field label{font-size:13px;color:#687064;font-weight:650}.field input,.field select,.field textarea,.toolbar input,.toolbar select{border:1px solid var(--line);background:#fffefa;border-radius:10px;padding:10px 11px;color:var(--ink);min-width:0}.formgrid{display:grid;grid-template-columns:repeat(2,1fr);gap:0 12px}.formgrid .wide{grid-column:1/-1}.actions{display:flex;gap:8px;flex-wrap:wrap}.tablewrap{overflow:auto}table{width:100%;border-collapse:collapse;min-width:610px}th,td{text-align:left;padding:11px 9px;border-bottom:1px solid var(--line);font-size:13px}th{color:var(--muted);font-weight:650;background:#fbfaf6}td.amount{text-align:right;font-weight:700;font-variant-numeric:tabular-nums}.tag{display:inline-block;padding:3px 8px;border-radius:20px;background:#f0eee6;color:#66705f;font-size:12px}.empty{text-align:center;color:var(--muted);padding:28px}.bar{height:9px;background:#efeee8;border-radius:20px;overflow:hidden}.bar>span{display:block;height:100%;background:var(--green);border-radius:20px}.progressrow{margin:13px 0}.progresshead{display:flex;justify-content:space-between;font-size:13px;margin-bottom:6px}.muted{color:var(--muted)}.bigbalance{font-size:32px;font-weight:800}.split{display:flex;justify-content:space-between;align-items:center;gap:10px}.notice{background:#f5f2e8;border-radius:12px;padding:12px;color:#716b58;font-size:13px}.pilltabs{display:flex;gap:6px;flex-wrap:wrap}.pilltabs button{background:#f0eee6;color:#687064}.pilltabs button.active{background:var(--green);color:white}.chart{display:flex;align-items:end;gap:9px;height:180px;padding:12px 4px 0;border-bottom:1px solid var(--line)}.chartcol{flex:1;display:flex;flex-direction:column;justify-content:end;align-items:center;height:100%;gap:5px;min-width:0}.chartbar{width:min(28px,70%);background:#a9b79f;border-radius:7px 7px 2px 2px;min-height:2px}.chartlabel{font-size:10px;color:var(--muted)}.legend{display:flex;gap:12px;font-size:12px;color:var(--muted);margin-top:8px}.dot{display:inline-block;width:8px;height:8px;border-radius:50%;margin-right:5px}.modal{position:fixed;inset:0;background:#24282066;display:none;align-items:center;justify-content:center;padding:18px;z-index:10}.modal.show{display:flex}.dialog{width:min(620px,100%);max-height:90vh;overflow:auto;background:var(--paper);border-radius:20px;padding:22px;box-shadow:0 20px 70px #0003}.dialoghead{display:flex;justify-content:space-between;align-items:center;margin-bottom:16px}.dialoghead h2{margin:0}.close{background:#f0eee6;color:var(--ink);padding:6px 10px}.footnote{font-size:12px;color:var(--muted);margin-top:12px}.hidden{display:none!important}
@media(max-width:800px){.cards{grid-template-columns:repeat(2,1fr)}.grid2{grid-template-columns:1fr}.head{align-items:flex-start;flex-direction:column}nav{width:100%;overflow:auto;flex-wrap:nowrap}.navbtn{white-space:nowrap}main{padding:0 14px 40px;margin-top:18px}.metric{font-size:23px}}
@media(max-width:430px){.cards{gap:9px}.card{padding:13px}.metric{font-size:20px}h1{font-size:22px}.formgrid{grid-template-columns:1fr}.formgrid .wide{grid-column:auto}}
</style>
</head>
<body>
<header><div class="head"><div class="brand"><span class="mark">◒</span><span>日常財務簿</span></div><nav id="nav">
<button class="navbtn active" data-page="home">總覽</button><button class="navbtn" data-page="transactions">收支記帳</button><button class="navbtn" data-page="budgets">預算管理</button><button class="navbtn" data-page="reports">分析報表</button><button class="navbtn" data-page="goals">存款目標</button><button class="navbtn" data-page="assets">資產負債</button><button class="navbtn" data-page="recurring">定期支出</button><button class="navbtn" data-page="accounts">帳戶餘額</button><button class="navbtn" data-page="cards">信用卡帳單</button><button class="navbtn" data-page="wishlist">購買願望</button><button class="navbtn" data-page="backup">備份設定</button>
</nav></div></header>
<main>
<section class="page active" id="home">
<div class="topline"><div><h1>財務總覽</h1><p class="sub" id="todayLabel">掌握每一筆收支，慢慢建立理想生活。</p></div><div class="toolbar"><input type="month" id="homeMonth"><button onclick="openTx()">＋ 新增紀錄</button></div></div>
<div class="cards">
<div class="card"><div class="metric-label">本月收入</div><div class="metric positive" id="homeIncome">$0</div></div>
<div class="card"><div class="metric-label">本月支出</div><div class="metric negative" id="homeExpense">$0</div></div>
<div class="card"><div class="metric-label">本月結餘</div><div class="metric" id="homeNet">$0</div></div>
<div class="card"><div class="metric-label">總資產淨值</div><div class="metric" id="homeNetWorth">$0</div></div><div class="card"><div class="metric-label">每月固定支出估算</div><div class="metric" id="homeRecurring">$0</div></div>
</div>
<div class="grid2"><div class="panel"><div class="split"><h2>近 6 個月收支趨勢</h2><span class="tag">每月</span></div><div id="homeChart"></div><div class="legend"><span><i class="dot" style="background:#82977c"></i>收入</span><span><i class="dot" style="background:#c58e7d"></i>支出</span></div></div>
<div class="panel"><h2>本月預算使用狀況</h2><div id="homeBudgets"></div></div></div>
<div class="panel"><div class="split"><h2>最近交易</h2><button class="secondary small" onclick="go('transactions')">查看全部</button></div><div id="recentTx"></div></div>
<div class="notice">資料僅儲存在目前瀏覽器的本機空間。請定期到「備份設定」匯出備份，避免清除瀏覽器資料後遺失。</div>
</section>

<section class="page" id="transactions">
<div class="topline"><div><h1>收支記帳</h1><p class="sub">新增、搜尋、篩選與管理每一筆交易。</p></div><div class="actions"><button class="secondary" onclick="openCategoryManager()">管理自訂分類</button><button onclick="openTx()">＋ 新增紀錄</button></div></div>
<div class="panel"><div class="toolbar" style="margin-bottom:14px"><input id="txSearch" placeholder="搜尋備註或分類…" oninput="renderTx()"><input type="month" id="txMonth" onchange="renderTx()"><select id="txType" onchange="renderTx()"><option value="">全部類型</option><option value="expense">支出</option><option value="income">收入</option></select></div><div id="txTable"></div></div>
</section>

<section class="page" id="budgets">
<div class="topline"><div><h1>預算管理</h1><p class="sub">設定每月各分類的支出上限。</p></div><button onclick="openBudget()">＋ 設定預算</button></div>
<div class="panel"><div class="toolbar"><label>檢視月份</label><input type="month" id="budgetMonth" onchange="renderBudgets()"></div><div id="budgetList"></div></div>
</section>

<section class="page" id="reports">
<div class="topline"><div><h1>分析報表</h1><p class="sub">從消費結構與時間趨勢理解財務狀況。</p></div><div class="toolbar"><select id="reportYear" onchange="renderReports()"></select><select id="reportMode" onchange="renderReports()"><option value="month">月度分析</option><option value="year">年度總覽</option></select></div></div>
<div class="cards"><div class="card"><div class="metric-label">期間收入</div><div class="metric positive" id="reportIncome">$0</div></div><div class="card"><div class="metric-label">期間支出</div><div class="metric negative" id="reportExpense">$0</div></div><div class="card"><div class="metric-label">期間結餘</div><div class="metric" id="reportNet">$0</div></div><div class="card"><div class="metric-label">儲蓄率</div><div class="metric" id="reportRate">0%</div></div></div>
<div class="grid2"><div class="panel"><h2>每月收支</h2><div id="reportChart"></div><div class="legend"><span><i class="dot" style="background:#82977c"></i>收入</span><span><i class="dot" style="background:#c58e7d"></i>支出</span></div></div><div class="panel"><h2>支出分類排行</h2><div id="categoryBreakdown"></div></div></div>
</section>

<section class="page" id="goals">
<div class="topline"><div><h1>存款目標</h1><p class="sub">把想完成的事情，變成看得見的進度。</p></div><button onclick="openGoal()">＋ 新增目標</button></div><div id="goalList" class="cards"></div>
</section>

<section class="page" id="assets">
<div class="topline"><div><h1>資產與負債</h1><p class="sub">記錄現金、存款、投資與尚未償還的債務。</p></div><button onclick="openAsset()">＋ 新增項目</button></div>
<div class="cards"><div class="card"><div class="metric-label">資產總額</div><div class="metric positive" id="assetTotal">$0</div></div><div class="card"><div class="metric-label">負債總額</div><div class="metric negative" id="debtTotal">$0</div></div><div class="card"><div class="metric-label">淨資產</div><div class="metric" id="assetNet">$0</div></div><div class="card"><div class="metric-label">項目數</div><div class="metric" id="assetCount">0</div></div></div>
<div class="panel"><div id="assetTable"></div></div>
</section>

<section class="page" id="recurring">
<div class="topline"><div><h1>定期支出</h1><p class="sub">管理訂閱、帳單與固定週期費用。此頁不會自動扣款或自動新增交易。</p></div><button onclick="openRecurring()">＋ 新增定期項目</button></div><div class="panel"><div id="recurringTable"></div></div>
</section>


<section class="page" id="accounts">
<div class="topline"><div><h1>帳戶與支付工具</h1><p class="sub">管理銀行帳戶、現金、電子支付與信用卡目前餘額。</p></div><button onclick="openAccount()">＋ 新增帳戶</button></div>
<div class="cards"><div class="card"><div class="metric-label">銀行／現金／電子支付</div><div class="metric positive" id="liquidTotal">$0</div></div><div class="card"><div class="metric-label">信用卡未償餘額</div><div class="metric negative" id="cardDebtTotal">$0</div></div><div class="card"><div class="metric-label">帳戶數量</div><div class="metric" id="accountCount">0</div></div><div class="card"><div class="metric-label">可用資金扣除卡債</div><div class="metric" id="liquidNet">$0</div></div></div>
<div class="panel"><div id="accountTable"></div></div>
</section>

<section class="page" id="cards">
<div class="topline"><div><h1>信用卡帳單</h1><p class="sub">追蹤帳單金額、繳款期限與繳款狀態。此處的繳款狀態不會自動產生交易。</p></div><button onclick="openBill()">＋ 新增帳單</button></div>
<div class="cards"><div class="card"><div class="metric-label">待繳帳單總額</div><div class="metric negative" id="billUnpaid">$0</div></div><div class="card"><div class="metric-label">本月到期帳單</div><div class="metric" id="billDueMonth">$0</div></div><div class="card"><div class="metric-label">已繳帳單</div><div class="metric positive" id="billPaid">$0</div></div><div class="card"><div class="metric-label">逾期帳單</div><div class="metric" id="billOverdue">$0</div></div></div>
<div class="panel"><div id="billTable"></div></div>
</section>

<section class="page" id="wishlist">
<div class="topline"><div><h1>購買願望清單</h1><p class="sub">先把想買的物品收集起來，追蹤預算與購買進度。</p></div><button onclick="openWish()">＋ 新增願望</button></div>
<div class="cards"><div class="card"><div class="metric-label">願望項目</div><div class="metric" id="wishCount">0</div></div><div class="card"><div class="metric-label">預估總金額</div><div class="metric" id="wishTotal">$0</div></div><div class="card"><div class="metric-label">已存／已準備</div><div class="metric" id="wishSaved">$0</div></div><div class="card"><div class="metric-label">已購買項目</div><div class="metric" id="wishBought">0</div></div></div>
<div class="panel"><div class="toolbar" style="margin-bottom:12px"><select id="wishFilter" onchange="renderWishes()"><option value="">全部願望</option><option value="想買">想買</option><option value="考慮中">考慮中</option><option value="已購買">已購買</option></select></div><div id="wishList"></div></div>
</section>
<section class="page" id="backup">
<div class="topline"><div><h1>備份與設定</h1><p class="sub">資料保存在此瀏覽器，不會自動同步到其他裝置。</p></div></div>
<div class="grid2"><div class="panel"><h2>資料備份</h2><p class="sub" style="margin-bottom:14px">匯出完整 JSON 備份，日後可在其他裝置匯入還原。</p><div class="actions"><button onclick="exportJSON()">下載完整備份</button><button class="secondary" onclick="exportCSV()">匯出交易 CSV</button></div><div class="field" style="margin-top:18px"><label>匯入 JSON 備份</label><input type="file" id="importFile" accept=".json,application/json"></div><button class="secondary" onclick="importJSON()">匯入並還原</button></div>
<div class="panel"><h2>資料管理</h2><div class="notice">匯入備份會以備份檔內容取代目前資料。建議先下載目前備份。不同瀏覽器、不同裝置之間不會自動同步。</div><div style="margin-top:18px"><button class="danger" onclick="clearAll()">清除全部資料</button></div><p class="footnote">清除後無法復原，請先確認已完成備份。</p></div></div>
</section>
</main>

<div class="modal" id="modal"><div class="dialog"><div class="dialoghead"><h2 id="modalTitle">新增</h2><button class="close" onclick="closeModal()">✕</button></div><div id="modalBody"></div></div></div>
<script>
const KEY='dailyFinanceBook_v1';
const defaults=()=>({transactions:[],budgets:{},goals:[],assets:[],recurring:[],accounts:[],bills:[],wishes:[],customCategories:{expense:[],income:[]}});
let db=load();
function load(){try{return {...defaults(),...JSON.parse(localStorage.getItem(KEY)||'{}')}}catch(e){return defaults()}}
function save(){localStorage.setItem(KEY,JSON.stringify(db));renderAll()}
const $=id=>document.getElementById(id);
const money=n=>new Intl.NumberFormat('zh-TW',{style:'currency',currency:'TWD',maximumFractionDigits:0}).format(Number(n)||0);
const today=()=>new Date().toISOString().slice(0,10);
const monthNow=()=>today().slice(0,7);
const categories={expense:['餐飲','交通','購物','生活','娛樂','學習','醫療','居住','訂閱','其他'],income:['薪資','獎金','兼職','利息','退款','其他']};
function getCategories(type){return [...new Set([...(categories[type]||[]),...((db.customCategories||{})[type]||[])])]} 
function go(page){document.querySelectorAll('.page').forEach(x=>x.classList.toggle('active',x.id===page));document.querySelectorAll('.navbtn').forEach(x=>x.classList.toggle('active',x.dataset.page===page));renderAll();window.scrollTo({top:0,behavior:'smooth'})}
document.querySelectorAll('.navbtn').forEach(b=>b.addEventListener('click',()=>go(b.dataset.page)));
function openModal(title,html){$('modalTitle').textContent=title;$('modalBody').innerHTML=html;$('modal').classList.add('show')}
function closeModal(){$('modal').classList.remove('show')}
$('modal').addEventListener('click',e=>{if(e.target===$('modal'))closeModal()});

function openCategoryManager(){
 const renderOpts=type=>getCategories(type).map(c=>`<div class="split" style="padding:7px 0;border-bottom:1px solid var(--line)"><span>${esc(c)} ${categories[type].includes(c)?'<span class="tag">內建</span>':'<span class="tag">自訂</span>'}</span>${categories[type].includes(c)?'':`<button class="danger small" onclick="removeCustomCategory('${type}','${esc(c).replace(/'/g,"&#39;")}')">刪除</button>`}</div>`).join('');
 openModal('管理收支分類',`<div class="formgrid"><div class="field"><label>分類類型</label><select id="newCatType"><option value="expense">支出分類</option><option value="income">收入分類</option></select></div><div class="field"><label>新增分類名稱</label><input id="newCatName" maxlength="20" placeholder="例如：寵物、獎學金"></div></div><button onclick="addCustomCategory()">新增分類</button><div class="grid2" style="margin-top:18px"><div><h2>支出分類</h2><div id="expenseCats">${renderOpts('expense')}</div></div><div><h2>收入分類</h2><div id="incomeCats">${renderOpts('income')}</div></div></div><p class="footnote">內建分類不能刪除。刪除自訂分類不會修改既有交易紀錄，但舊紀錄仍會保留原分類文字。</p>`);
}
function addCustomCategory(){
 let type=$('newCatType').value,name=$('newCatName').value.trim();
 if(!name){alert('請輸入分類名稱。');return}
 if(getCategories(type).includes(name)){alert('這個分類已經存在。');return}
 db.customCategories=db.customCategories||{expense:[],income:[]};db.customCategories[type]=db.customCategories[type]||[];db.customCategories[type].push(name);
 $('newCatName').value='';save();openCategoryManager();
}
function removeCustomCategory(type,name){
 if(!confirm(`確定刪除自訂分類「${name}」？既有交易不會被刪除。`))return;
 db.customCategories[type]=(db.customCategories[type]||[]).filter(x=>x!==name);save();openCategoryManager();
}

function openTx(id=''){const t=db.transactions.find(x=>x.id===id)||{date:today(),type:'expense',category:'餐飲',amount:'',method:'現金',note:''};
openModal(id?'編輯交易':'新增交易',`<form id="txForm"><div class="formgrid">
<div class="field"><label>日期</label><input name="date" type="date" required value="${t.date}"></div>
<div class="field"><label>收支類型</label><select name="type" id="formType"><option value="expense" ${t.type==='expense'?'selected':''}>支出</option><option value="income" ${t.type==='income'?'selected':''}>收入</option></select></div>
<div class="field"><label>分類</label><select name="category" id="formCat"></select></div>
<div class="field"><label>金額（新台幣）</label><input name="amount" type="number" min="1" step="1" required value="${t.amount}"></div>
<div class="field"><label>支付方式</label><select name="method">${['現金','簽帳金融卡','信用卡','銀行轉帳','電子支付','其他'].map(x=>`<option ${t.method===x?'selected':''}>${x}</option>`).join('')}</select></div><div class="field"><label>扣款／入帳帳戶（選填）</label><select name="accountId"><option value="">不指定帳戶</option>${db.accounts.map(a=>`<option value="${a.id}" ${t.accountId===a.id?'selected':''}>${esc(a.name)}（${a.type==='credit'?'信用卡':'資金帳戶'}）</option>`).join('')}</select></div>
<div class="field"><label>備註</label><input name="note" maxlength="100" value="${esc(t.note)}" placeholder="例如：午餐、薪資"></div></div><div class="actions"><button type="submit">儲存紀錄</button><button type="button" class="secondary" onclick="closeModal()">取消</button></div></form>`);
const form=$('txForm'),cat=$('formCat'),type=$('formType');
function cats(){cat.innerHTML=getCategories(type.value).map(c=>`<option ${c===t.category?'selected':''}>${c}</option>`).join('')}
type.addEventListener('change',cats);cats();
form.onsubmit=e=>{e.preventDefault();const d=Object.fromEntries(new FormData(form));d.amount=Number(d.amount);if(id){Object.assign(t,d)}else db.transactions.push({id:crypto.randomUUID(),...d});closeModal();save()}
}
function esc(s=''){return String(s).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]))}
function txSums(list){return list.reduce((a,t)=>(a[t.type]+=Number(t.amount),a),{income:0,expense:0})}
function txTable(list){if(!list.length)return '<div class="empty">目前沒有符合條件的紀錄。</div>';return `<div class="tablewrap"><table><thead><tr><th>日期</th><th>類型</th><th>分類／備註</th><th>支付方式</th><th style="text-align:right">金額</th><th>操作</th></tr></thead><tbody>${list.map(t=>`<tr><td>${t.date}</td><td><span class="tag">${t.type==='income'?'收入':'支出'}</span></td><td>${esc(t.category)}<div class="muted">${esc(t.note||'—')}</div></td><td>${esc(t.method||'—')}</td><td class="amount ${t.type==='income'?'positive':'negative'}">${t.type==='income'?'+':'−'}${money(t.amount)}</td><td><button class="secondary small" onclick="openTx('${t.id}')">編輯</button> <button class="danger small" onclick="delTx('${t.id}')">刪除</button></td></tr>`).join('')}</tbody></table></div>`}
function delTx(id){if(confirm('確定刪除此筆交易？')){db.transactions=db.transactions.filter(x=>x.id!==id);save()}}
function renderTx(){let q=($('txSearch')?.value||'').toLowerCase(),m=$('txMonth')?.value||'',type=$('txType')?.value||'';let list=[...db.transactions].filter(t=>(!m||t.date.startsWith(m))&&(!type||t.type===type)&&(`${t.note} ${t.category} ${t.method}`.toLowerCase().includes(q))).sort((a,b)=>b.date.localeCompare(a.date));$('txTable').innerHTML=txTable(list)}
function chartHTML(incomes,expenses,labels,keys=labels){let max=Math.max(1,...incomes,...expenses);return `<div class="chart">${labels.map((l,i)=>`<div class="chartcol" role="button" tabindex="0" onclick="chartDrill('${keys[i]}')" title="點擊查看 ${keys[i]} 的交易明細"><div style="display:flex;align-items:end;gap:3px;height:100%;width:100%;justify-content:center"><div class="chartbar" style="height:${Math.max(2,incomes[i]/max*82)}%;background:#82977c" title="收入 ${money(incomes[i])}"></div><div class="chartbar" style="height:${Math.max(2,expenses[i]/max*82)}%;background:#c58e7d" title="支出 ${money(expenses[i])}"></div></div><span class="chartlabel">${l}</span></div>`).join('')}</div>`}
function chartDrill(month){$('txMonth').value=month;go('transactions')}
function lastMonths(n){let d=new Date();return Array.from({length:n},(_,i)=>{let x=new Date(d.getFullYear(),d.getMonth()-n+1+i,1);return x.toISOString().slice(0,7)})}
function renderHome(){let m=$('homeMonth').value||monthNow(),list=db.transactions.filter(t=>t.date.startsWith(m)),s=txSums(list);$('homeIncome').textContent=money(s.income);$('homeExpense').textContent=money(s.expense);$('homeNet').textContent=money(s.income-s.expense);let at=db.assets.filter(x=>x.type==='asset').reduce((a,x)=>a+x.amount,0),de=db.assets.filter(x=>x.type==='debt').reduce((a,x)=>a+x.amount,0);$('homeNetWorth').textContent=money(at-de);$('homeRecurring').textContent=money(db.recurring.reduce((sum,r)=>sum+monthlyEquivalent(r.amount,r.cycle),0));
let ms=lastMonths(6),inc=[],exp=[];ms.forEach(k=>{let z=txSums(db.transactions.filter(t=>t.date.startsWith(k)));inc.push(z.income);exp.push(z.expense)});$('homeChart').innerHTML=chartHTML(inc,exp,ms.map(x=>x.slice(5)),ms);
let b=Object.entries(db.budgets).filter(([k])=>k.startsWith(m));$('homeBudgets').innerHTML=b.length?b.map(([k,v])=>{let c=k.split('|')[1],spent=db.transactions.filter(t=>t.date.startsWith(m)&&t.type==='expense'&&t.category===c).reduce((a,t)=>a+t.amount,0),p=Math.min(100,spent/v*100);return `<div class="progressrow"><div class="progresshead"><span>${esc(c)}</span><b>${money(spent)} / ${money(v)}</b></div><div class="bar"><span style="width:${p}%"></span></div></div>`}).join(''):'<div class="empty">尚未設定本月預算。</div>';
$('recentTx').innerHTML=txTable([...db.transactions].sort((a,b)=>b.date.localeCompare(a.date)).slice(0,5))}
function openBudget(){openModal('設定每月預算',`<form id="budgetForm"><div class="field"><label>月份</label><input type="month" name="month" required value="${monthNow()}"></div><div class="field"><label>支出分類</label><select name="category">${getCategories('expense').map(x=>`<option>${x}</option>`).join('')}</select></div><div class="field"><label>預算金額</label><input type="number" name="amount" min="1" required></div><button>儲存預算</button></form>`);$('budgetForm').onsubmit=e=>{e.preventDefault();let d=Object.fromEntries(new FormData(e.target));db.budgets[d.month+'|'+d.category]=Number(d.amount);closeModal();save()}}
function renderBudgets(){let m=$('budgetMonth').value||monthNow(),items=Object.entries(db.budgets).filter(([k])=>k.startsWith(m));$('budgetList').innerHTML=items.length?items.map(([k,v])=>{let c=k.split('|')[1],s=db.transactions.filter(t=>t.date.startsWith(m)&&t.type==='expense'&&t.category===c).reduce((a,t)=>a+t.amount,0),p=Math.min(100,s/v*100);return `<div class="progressrow"><div class="progresshead"><b>${esc(c)}</b><span>${money(s)} / ${money(v)}　${Math.round(s/v*100)}%</span></div><div class="bar"><span style="width:${p}%;background:${s>v?'#c58e7d':'#82977c'}"></span></div><div class="actions" style="margin-top:7px"><button class="danger small" onclick="deleteBudget('${esc(k)}')">刪除預算</button></div></div>`}).join(''):'<div class="empty">這個月份還沒有預算設定。</div>'}
function deleteBudget(k){delete db.budgets[k];save()}
function renderReports(){let y=$('reportYear').value||String(new Date().getFullYear()),mode=$('reportMode').value,months=mode==='year'?Array.from({length:12},(_,i)=>`${y}-${String(i+1).padStart(2,'0')}`):lastMonths(6).filter(m=>m.startsWith(y));if(!months.length)months=Array.from({length:12},(_,i)=>`${y}-${String(i+1).padStart(2,'0')}`);let inc=[],exp=[],all=[];months.forEach(m=>{let z=txSums(db.transactions.filter(t=>t.date.startsWith(m)));inc.push(z.income);exp.push(z.expense);all.push(...db.transactions.filter(t=>t.date.startsWith(m)&&t.type==='expense'))});let a=inc.reduce((x,v)=>x+v,0),b=exp.reduce((x,v)=>x+v,0);$('reportIncome').textContent=money(a);$('reportExpense').textContent=money(b);$('reportNet').textContent=money(a-b);$('reportRate').textContent=(a?Math.round((a-b)/a*100):0)+'%';$('reportChart').innerHTML=chartHTML(inc,exp,months.map(x=>x.slice(5)),months);let cats={};all.forEach(t=>cats[t.category]=(cats[t.category]||0)+t.amount);let sorted=Object.entries(cats).sort((a,b)=>b[1]-a[1]);$('categoryBreakdown').innerHTML=sorted.length?sorted.map(([c,v])=>`<div class="progressrow"><div class="progresshead"><span>${esc(c)}</span><b>${money(v)}</b></div><div class="bar"><span style="width:${v/Math.max(...sorted.map(x=>x[1]))*100}%"></span></div></div>`).join(''):'<div class="empty">目前沒有支出資料。</div>'}
function openGoal(id=''){let g=db.goals.find(x=>x.id===id)||{name:'',target:'',saved:'',deadline:''};openModal(id?'編輯存款目標':'新增存款目標',`<form id="goalForm"><div class="field"><label>目標名稱</label><input name="name" required value="${esc(g.name)}"></div><div class="formgrid"><div class="field"><label>目標金額</label><input name="target" type="number" min="1" required value="${g.target}"></div><div class="field"><label>目前已存</label><input name="saved" type="number" min="0" required value="${g.saved}"></div><div class="field wide"><label>預計完成日（選填）</label><input name="deadline" type="date" value="${g.deadline||''}"></div></div><button>儲存目標</button></form>`);$('goalForm').onsubmit=e=>{e.preventDefault();let d=Object.fromEntries(new FormData(e.target));d.target=Number(d.target);d.saved=Number(d.saved);if(id)Object.assign(g,d);else db.goals.push({id:crypto.randomUUID(),...d});closeModal();save()}}
function renderGoals(){$('goalList').innerHTML=db.goals.length?db.goals.map(g=>{let p=Math.min(100,g.saved/g.target*100);return `<div class="card"><div class="split"><span class="tag">存款目標</span><button class="danger small" onclick="deleteGoal('${g.id}')">刪除</button></div><h2 style="margin-top:13px">${esc(g.name)}</h2><div class="bigbalance">${money(g.saved)}</div><p class="sub">目標 ${money(g.target)} · ${g.deadline?'預計 '+g.deadline:'未設定期限'}</p><div class="bar" style="margin:14px 0 7px"><span style="width:${p}%"></span></div><div class="split"><span class="muted">${Math.round(p)}% 已完成</span><button class="secondary small" onclick="openGoal('${g.id}')">編輯</button></div></div>`}).join(''):'<div class="panel empty" style="grid-column:1/-1">尚未建立存款目標。</div>'}
function deleteGoal(id){if(confirm('刪除此存款目標？')){db.goals=db.goals.filter(x=>x.id!==id);save()}}
function openAsset(id=''){let a=db.assets.find(x=>x.id===id)||{name:'',type:'asset',amount:'',note:''};openModal(id?'編輯資產／負債':'新增資產／負債',`<form id="assetForm"><div class="field"><label>項目名稱</label><input name="name" required value="${esc(a.name)}" placeholder="例如：銀行存款、信用卡未繳款"></div><div class="formgrid"><div class="field"><label>類型</label><select name="type"><option value="asset" ${a.type==='asset'?'selected':''}>資產</option><option value="debt" ${a.type==='debt'?'selected':''}>負債</option></select></div><div class="field"><label>目前金額</label><input name="amount" type="number" min="0" required value="${a.amount}"></div><div class="field wide"><label>備註</label><input name="note" value="${esc(a.note)}"></div></div><button>儲存項目</button></form>`);$('assetForm').onsubmit=e=>{e.preventDefault();let d=Object.fromEntries(new FormData(e.target));d.amount=Number(d.amount);if(id)Object.assign(a,d);else db.assets.push({id:crypto.randomUUID(),...d});closeModal();save()}}
function renderAssets(){let a=db.assets.filter(x=>x.type==='asset').reduce((s,x)=>s+x.amount,0),d=db.assets.filter(x=>x.type==='debt').reduce((s,x)=>s+x.amount,0);$('assetTotal').textContent=money(a);$('debtTotal').textContent=money(d);$('assetNet').textContent=money(a-d);$('assetCount').textContent=db.assets.length;$('assetTable').innerHTML=db.assets.length?`<div class="tablewrap"><table><thead><tr><th>項目</th><th>類型</th><th>備註</th><th style="text-align:right">金額</th><th>操作</th></tr></thead><tbody>${db.assets.map(x=>`<tr><td>${esc(x.name)}</td><td><span class="tag">${x.type==='asset'?'資產':'負債'}</span></td><td>${esc(x.note||'—')}</td><td class="amount">${money(x.amount)}</td><td><button class="secondary small" onclick="openAsset('${x.id}')">編輯</button> <button class="danger small" onclick="deleteAsset('${x.id}')">刪除</button></td></tr>`).join('')}</tbody></table></div>`:'<div class="empty">尚未新增資產或負債。</div>'}
function deleteAsset(id){if(confirm('刪除此項目？')){db.assets=db.assets.filter(x=>x.id!==id);save()}}
function openRecurring(id=''){let r=db.recurring.find(x=>x.id===id)||{name:'',amount:'',category:'訂閱',cycle:'每月',nextDate:'',note:''};openModal(id?'編輯定期項目':'新增定期項目',`<form id="recForm"><div class="field"><label>項目名稱</label><input name="name" required value="${esc(r.name)}" placeholder="例如：影音平台訂閱"></div><div class="formgrid"><div class="field"><label>金額</label><input name="amount" type="number" min="1" required value="${r.amount}"></div><div class="field"><label>分類</label><select name="category">${getCategories('expense').map(x=>`<option ${x===r.category?'selected':''}>${x}</option>`).join('')}</select></div><div class="field"><label>週期</label><select name="cycle">${['每週','每月','每季','每年'].map(x=>`<option ${x===r.cycle?'selected':''}>${x}</option>`).join('')}</select></div><div class="field"><label>下次扣款日</label><input name="nextDate" type="date" value="${r.nextDate||''}"></div><div class="field wide"><label>備註</label><input name="note" value="${esc(r.note)}"></div></div><button>儲存項目</button></form>`);$('recForm').onsubmit=e=>{e.preventDefault();let d=Object.fromEntries(new FormData(e.target));d.amount=Number(d.amount);if(id)Object.assign(r,d);else db.recurring.push({id:crypto.randomUUID(),...d});closeModal();save()}}
function renderRecurring(){$('recurringTable').innerHTML=db.recurring.length?`<div class="tablewrap"><table><thead><tr><th>項目</th><th>分類</th><th>週期</th><th>下次日期</th><th style="text-align:right">金額</th><th>操作</th></tr></thead><tbody>${db.recurring.map(r=>`<tr><td>${esc(r.name)}<div class="muted">${esc(r.note||'')}</div></td><td>${esc(r.category)}</td><td>${esc(r.cycle)}</td><td>${r.nextDate||'未設定'}</td><td class="amount">${money(r.amount)}</td><td><button class="secondary small" onclick="openRecurring('${r.id}')">編輯</button> <button class="danger small" onclick="deleteRecurring('${r.id}')">刪除</button></td></tr>`).join('')}</tbody></table></div>`:'<div class="empty">尚未新增定期項目。</div>'}
function deleteRecurring(id){if(confirm('刪除此定期項目？')){db.recurring=db.recurring.filter(x=>x.id!==id);save()}}

function monthlyEquivalent(amount,cycle){let n=Number(amount)||0;return n*(cycle==='每週'?52/12:cycle==='每月'?1:cycle==='每季'?1/3:cycle==='每年'?1/12:1)}
function accountBalance(a){
 let linked=db.transactions.filter(t=>t.accountId===a.id);
 let delta=linked.reduce((s,t)=>s+(a.type==='credit'?(t.type==='expense'?Number(t.amount):-Number(t.amount)):(t.type==='income'?Number(t.amount):-Number(t.amount))),0);
 return Number(a.opening||0)+delta;
}
function openAccount(id=''){
 let a=db.accounts.find(x=>x.id===id)||{name:'',type:'bank',opening:'0',note:''};
 openModal(id?'編輯帳戶':'新增帳戶',`<form id="accountForm"><div class="field"><label>帳戶／支付工具名稱</label><input name="name" required value="${esc(a.name)}" placeholder="例如：台新銀行、現金、LINE Pay"></div><div class="formgrid"><div class="field"><label>類型</label><select name="type"><option value="bank" ${a.type==='bank'?'selected':''}>銀行帳戶</option><option value="cash" ${a.type==='cash'?'selected':''}>現金</option><option value="wallet" ${a.type==='wallet'?'selected':''}>電子支付</option><option value="credit" ${a.type==='credit'?'selected':''}>信用卡</option></select></div><div class="field"><label>初始餘額／初始欠款</label><input name="opening" type="number" min="0" required value="${a.opening}"></div><div class="field wide"><label>備註</label><input name="note" value="${esc(a.note)}"></div></div><p class="footnote">資金帳戶：收入增加餘額、支出減少餘額。信用卡：支出增加欠款、收入可用於記錄退款或還款。請勿同時把信用卡消費和信用卡繳款都記成一般支出，避免重複計算。</p><button>儲存帳戶</button></form>`);
 $('accountForm').onsubmit=e=>{e.preventDefault();let d=Object.fromEntries(new FormData(e.target));d.opening=Number(d.opening);if(id)Object.assign(a,d);else db.accounts.push({id:crypto.randomUUID(),...d});closeModal();save()}
}
function renderAccounts(){
 let liquid=db.accounts.filter(a=>a.type!=='credit').reduce((s,a)=>s+accountBalance(a),0),credit=db.accounts.filter(a=>a.type==='credit').reduce((s,a)=>s+accountBalance(a),0);
 $('liquidTotal').textContent=money(liquid);$('cardDebtTotal').textContent=money(credit);$('accountCount').textContent=db.accounts.length;$('liquidNet').textContent=money(liquid-credit);
 $('accountTable').innerHTML=db.accounts.length?`<div class="tablewrap"><table><thead><tr><th>帳戶</th><th>類型</th><th>備註</th><th style="text-align:right">目前餘額／欠款</th><th>操作</th></tr></thead><tbody>${db.accounts.map(a=>`<tr><td>${esc(a.name)}</td><td><span class="tag">${({bank:'銀行帳戶',cash:'現金',wallet:'電子支付',credit:'信用卡'})[a.type]}</span></td><td>${esc(a.note||'—')}</td><td class="amount ${a.type==='credit'?'negative':'positive'}">${money(accountBalance(a))}</td><td><button class="secondary small" onclick="openAccount('${a.id}')">編輯</button> <button class="danger small" onclick="deleteAccount('${a.id}')">刪除</button></td></tr>`).join('')}</tbody></table></div>`:'<div class="empty">尚未建立帳戶。建立後可在新增交易時指定扣款／入帳帳戶。</div>'
}
function deleteAccount(id){if(db.transactions.some(t=>t.accountId===id)){alert('此帳戶已有交易紀錄，請先編輯相關交易並解除帳戶連結。');return}if(confirm('刪除此帳戶？')){db.accounts=db.accounts.filter(a=>a.id!==id);save()}}
function openBill(id=''){
 let b=db.bills.find(x=>x.id===id)||{cardId:'',period:monthNow(),amount:'',dueDate:'',paid:'0',note:''};
 openModal(id?'編輯信用卡帳單':'新增信用卡帳單',`<form id="billForm"><div class="field"><label>信用卡</label><select name="cardId" required>${db.accounts.filter(a=>a.type==='credit').map(a=>`<option value="${a.id}" ${b.cardId===a.id?'selected':''}>${esc(a.name)}</option>`).join('')}</select></div><div class="formgrid"><div class="field"><label>帳單月份</label><input name="period" type="month" required value="${b.period}"></div><div class="field"><label>繳款截止日</label><input name="dueDate" type="date" required value="${b.dueDate}"></div><div class="field"><label>帳單金額</label><input name="amount" type="number" min="0" required value="${b.amount}"></div><div class="field"><label>已繳金額</label><input name="paid" type="number" min="0" required value="${b.paid}"></div><div class="field wide"><label>備註</label><input name="note" value="${esc(b.note)}"></div></div><p class="footnote">先到「帳戶與支付工具」新增信用卡，才能建立帳單。更新已繳金額即可追蹤部分繳款；帳單管理不會自動建立交易。</p><button ${db.accounts.some(a=>a.type==='credit')?'':'disabled'}>儲存帳單</button></form>`);
 $('billForm').onsubmit=e=>{e.preventDefault();let d=Object.fromEntries(new FormData(e.target));d.amount=Number(d.amount);d.paid=Number(d.paid);if(d.paid>d.amount){alert('已繳金額不能大於帳單金額。');return}if(id)Object.assign(b,d);else db.bills.push({id:crypto.randomUUID(),...d});closeModal();save()}
}
function renderBills(){
 let unpaid=0,paidTotal=0,dueMonth=0,overdue=0,now=today(),m=monthNow();
 db.bills.forEach(b=>{let remain=Math.max(0,b.amount-b.paid);if(remain>0){unpaid+=remain;if(b.dueDate?.startsWith(m))dueMonth+=remain;if(b.dueDate&&b.dueDate<now)overdue+=remain}paidTotal+=b.paid});
 $('billUnpaid').textContent=money(unpaid);$('billDueMonth').textContent=money(dueMonth);$('billPaid').textContent=money(paidTotal);$('billOverdue').textContent=money(overdue);
 let sorted=[...db.bills].sort((a,b)=>(a.dueDate||'').localeCompare(b.dueDate||''));
 $('billTable').innerHTML=sorted.length?`<div class="tablewrap"><table><thead><tr><th>信用卡／月份</th><th>繳款截止日</th><th style="text-align:right">帳單金額</th><th style="text-align:right">已繳／未繳</th><th>狀態</th><th>操作</th></tr></thead><tbody>${sorted.map(b=>{let remain=Math.max(0,b.amount-b.paid),card=db.accounts.find(a=>a.id===b.cardId),status=remain===0?'已繳清':(b.dueDate&&b.dueDate<now?'已逾期':'待繳');return `<tr><td>${esc(card?.name||'已刪除的卡片')}<div class="muted">${esc(b.period)}</div></td><td>${b.dueDate||'—'}</td><td class="amount">${money(b.amount)}</td><td class="amount">${money(b.paid)} / ${money(remain)}</td><td><span class="tag" style="${status==='已逾期'?'background:#f7e9e5;color:#9b5545':''}">${status}</span></td><td><button class="secondary small" onclick="openBill('${b.id}')">編輯</button> <button class="danger small" onclick="deleteBill('${b.id}')">刪除</button></td></tr>`}).join('')}</tbody></table></div>`:'<div class="empty">尚未建立信用卡帳單。請先新增信用卡帳戶。</div>'
}
function deleteBill(id){if(confirm('刪除此帳單？')){db.bills=db.bills.filter(b=>b.id!==id);save()}}


function openWish(id=''){
 let w=db.wishes.find(x=>x.id===id)||{name:'',price:'',saved:'0',priority:'普通',status:'想買',category:'購物',url:'',note:''};
 openModal(id?'編輯願望':'新增購買願望',`<form id="wishForm"><div class="field"><label>物品名稱</label><input name="name" required maxlength="80" value="${esc(w.name)}" placeholder="例如：降噪耳機"></div><div class="formgrid"><div class="field"><label>預估價格（NT$）</label><input name="price" type="number" min="0" required value="${w.price}"></div><div class="field"><label>已準備金額（NT$）</label><input name="saved" type="number" min="0" required value="${w.saved}"></div><div class="field"><label>購買後記帳分類</label><select name="category">${getCategories('expense').map(x=>`<option ${x===(w.category||'購物')?'selected':''}>${esc(x)}</option>`).join('')}</select></div><div class="field"><label>優先程度</label><select name="priority">${['高','普通','低'].map(x=>`<option ${x===w.priority?'selected':''}>${x}</option>`).join('')}</select></div><div class="field"><label>狀態</label><select name="status">${['想買','考慮中','已購買'].map(x=>`<option ${x===w.status?'selected':''}>${x}</option>`).join('')}</select></div><div class="field"><label>商品連結（選填）</label><input name="url" type="url" value="${esc(w.url)}" placeholder="https://…"></div><div class="field wide"><label>備註</label><input name="note" maxlength="160" value="${esc(w.note)}"></div></div><p class="footnote">購買分類會用於預算統計。實際購買時，請使用「購買並記帳」，系統會建立一筆支出並同步更新預算與帳戶餘額。</p><button>儲存願望</button></form>`);
 $('wishForm').onsubmit=e=>{e.preventDefault();let d=Object.fromEntries(new FormData(e.target));d.price=Number(d.price);d.saved=Number(d.saved);if(id)Object.assign(w,d);else db.wishes.push({id:crypto.randomUUID(),...d});closeModal();save()}
}
function renderWishes(){
 let filter=$('wishFilter')?.value||'',items=db.wishes.filter(w=>!filter||w.status===filter);
 $('wishCount').textContent=db.wishes.filter(w=>w.status!=='已購買').length;
 $('wishTotal').textContent=money(db.wishes.filter(w=>w.status!=='已購買').reduce((s,w)=>s+w.price,0));
 $('wishSaved').textContent=money(db.wishes.reduce((s,w)=>s+w.saved,0));
 $('wishBought').textContent=db.wishes.filter(w=>w.status==='已購買').length;
 $('wishList').innerHTML=items.length?`<div class="tablewrap"><table><thead><tr><th>願望項目</th><th>優先度／狀態</th><th style="text-align:right">預估價格</th><th style="text-align:right">已準備</th><th>操作</th></tr></thead><tbody>${items.map(w=>`<tr><td><b>${esc(w.name)}</b><div class="muted">${esc(w.note||'')} · 分類：${esc(w.category||'購物')}${w.url?` · <a href="${esc(w.url)}" target="_blank" rel="noopener">商品連結</a>`:''}</div></td><td>${esc(w.priority)}／${esc(w.status)}</td><td class="amount">${money(w.price)}</td><td class="amount">${money(w.saved)}</td><td>${w.status!=='已購買'?`<button class="small" onclick="purchaseWish('${w.id}')">購買並記帳</button> `:''}<button class="secondary small" onclick="openWish('${w.id}')">編輯</button> <button class="danger small" onclick="deleteWish('${w.id}')">刪除</button></td></tr>`).join('')}</tbody></table></div>`:'<div class="empty">還沒有購買願望，新增一項想買的物品吧。</div>';
}
function deleteWish(id){if(confirm('刪除此願望項目？')){db.wishes=db.wishes.filter(w=>w.id!==id);save()}}

function purchaseWish(id){
 let w=db.wishes.find(x=>x.id===id);if(!w||w.status==='已購買')return;
 let defaultAccount=db.accounts.find(a=>a.type!=='credit')||db.accounts[0];
 let cat=w.category||'購物';
 openModal('購買願望並記帳',`<div class="notice" style="margin-bottom:14px">完成購買後，系統會新增一筆支出交易，並自動納入當月分類預算與帳戶餘額計算。這不會自動支付信用卡帳單。</div><form id="purchaseWishForm"><div class="field"><label>購買項目</label><input value="${esc(w.name)}" disabled></div><div class="formgrid"><div class="field"><label>實際購買日期</label><input name="date" id="wishBuyDate" type="date" required value="${today()}"></div><div class="field"><label>實際成交金額（NT$）</label><input name="amount" id="wishBuyAmount" type="number" min="1" required value="${Number(w.price)||0}"></div><div class="field"><label>支出分類</label><select name="category" id="wishBuyCategory">${getCategories('expense').map(x=>`<option ${x===cat?'selected':''}>${esc(x)}</option>`).join('')}</select></div><div class="field"><label>支付方式</label><select name="method" id="wishBuyMethod">${['現金','簽帳金融卡','信用卡','銀行轉帳','電子支付','其他'].map(x=>`<option>${x}</option>`).join('')}</select></div><div class="field wide"><label>扣款／入帳帳戶（選填）</label><select name="accountId"><option value="">不指定帳戶</option>${db.accounts.map(a=>`<option value="${a.id}" ${a.id===defaultAccount?.id?'selected':''}>${esc(a.name)}（${a.type==='credit'?'信用卡':'資金帳戶'}）</option>`).join('')}</select></div></div><div id="wishBudgetPreview" class="notice" style="margin:10px 0 14px"></div><div class="actions"><button type="submit">確認購買並新增支出</button><button type="button" class="secondary" onclick="closeModal()">取消</button></div></form>`);
 const form=$('purchaseWishForm');
 function preview(){
   let date=$('wishBuyDate').value||today(),amount=Number($('wishBuyAmount').value)||0,category=$('wishBuyCategory').value,month=date.slice(0,7),budget=db.budgets[month+'|'+category];
   let spent=db.transactions.filter(t=>t.type==='expense'&&t.date.startsWith(month)&&t.category===category).reduce((sum,t)=>sum+Number(t.amount),0);
   if(budget){let after=spent+amount,remaining=budget-after;$('wishBudgetPreview').innerHTML=`${month}「${esc(category)}」預算：${money(budget)}<br>目前已使用：${money(spent)}<br>購買後預計使用：<b>${money(after)}</b> · ${remaining>=0?'剩餘':'超出'} <b>${money(Math.abs(remaining))}</b>`}
   else $('wishBudgetPreview').textContent=`${month} 尚未設定「${category}」預算；這筆支出仍會正常記入分類報表。`;
 }
 ['wishBuyDate','wishBuyAmount','wishBuyCategory'].forEach(id=>$(id).addEventListener('input',preview));preview();
 form.onsubmit=e=>{
   e.preventDefault();let d=Object.fromEntries(new FormData(form));d.amount=Number(d.amount);
   if(!d.amount||d.amount<1){alert('請輸入有效的實際購買金額。');return}
   let tx={id:crypto.randomUUID(),date:d.date,type:'expense',category:d.category,amount:d.amount,method:d.method,accountId:d.accountId,note:'願望清單購買：'+w.name,wishId:w.id};
   db.transactions.push(tx);w.status='已購買';w.category=d.category;w.actualPrice=d.amount;w.purchasedDate=d.date;w.transactionId=tx.id;
   closeModal();save();
 };
}


function exportJSON(){let blob=new Blob([JSON.stringify({...db,exportedAt:new Date().toISOString(),app:'日常財務簿'},null,2)],{type:'application/json'});download(blob,`日常財務簿備份_${today()}.json`)}
function exportCSV(){let rows=[['日期','類型','分類','金額','支付方式','備註'],...db.transactions.map(t=>[t.date,t.type==='income'?'收入':'支出',t.category,t.amount,t.method,t.note])];let csv='\uFEFF'+rows.map(r=>r.map(v=>'"'+String(v??'').replace(/"/g,'""')+'"').join(',')).join('\r\n');download(new Blob([csv],{type:'text/csv;charset=utf-8'}),`交易紀錄_${today()}.csv`)}
function download(blob,name){let a=document.createElement('a');a.href=URL.createObjectURL(blob);a.download=name;a.click();URL.revokeObjectURL(a.href)}
function importJSON(){let f=$('importFile').files[0];if(!f){alert('請先選擇 JSON 備份檔。');return}if(!confirm('匯入會取代目前所有資料，確定繼續？'))return;let r=new FileReader();r.onload=()=>{try{let x=JSON.parse(r.result);if(!x||!Array.isArray(x.transactions)||!x.budgets||!Array.isArray(x.goals)||!Array.isArray(x.assets)||!Array.isArray(x.recurring))throw Error();db={transactions:x.transactions,budgets:x.budgets,goals:x.goals,assets:x.assets,recurring:x.recurring,accounts:Array.isArray(x.accounts)?x.accounts:[],bills:Array.isArray(x.bills)?x.bills:[],wishes:Array.isArray(x.wishes)?x.wishes:[],customCategories:x.customCategories&&typeof x.customCategories==='object'?x.customCategories:{expense:[],income:[]}};save();alert('備份還原完成。')}catch(e){alert('檔案格式不正確，無法匯入。')}};r.readAsText(f)}
function clearAll(){if(confirm('確定清除所有記帳資料？此動作無法復原。')&&confirm('再次確認：你已備份或確定不需要這些資料？')){db=defaults();save();alert('資料已清除。')}}
function renderAll(){renderHome();renderTx();renderBudgets();renderReports();renderGoals();renderAssets();renderRecurring();renderAccounts();renderBills();renderWishes()}
function init(){let m=monthNow();['homeMonth','txMonth','budgetMonth'].forEach(id=>$(id).value=m);let y=new Date().getFullYear();$('reportYear').innerHTML=Array.from({length:8},(_,i)=>`<option>${y-i}</option>`).join('');$('todayLabel').textContent=new Date().toLocaleDateString('zh-TW',{year:'numeric',month:'long',day:'numeric',weekday:'long'})+'　記錄生活，也看見財務的累積。';$('homeMonth').addEventListener('change',renderHome);renderAll()}
init();
</script>
</body></html>
