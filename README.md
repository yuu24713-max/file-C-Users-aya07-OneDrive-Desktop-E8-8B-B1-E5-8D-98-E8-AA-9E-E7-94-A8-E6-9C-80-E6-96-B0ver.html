# file-C-Users-aya07-OneDrive-Desktop-E8-8B-B1-E5-8D-98-E8-AA-9E-E7-94-A8-E6-9C-80-E6-96-B0ver.htmlスマホアプリのようなデザイン


<!DOCTYPE html><html lang='ja'><head><meta charset='utf-8'><meta name='viewport' content='width=device-width,initial-scale=1'>
<style>
body{font-family:sans-serif;background:#6ec6ff;display:flex;justify-content:center;align-items:center;min-height:100vh;margin:0}
.c{background:#fff;padding:20px;border-radius:20px;max-width:520px;width:92%}.row{display:flex;gap:10px}.f{flex:1}label{display:block;font-weight:bold}input,select,button{width:100%;padding:10px;margin-top:5px}#quiz{display:none}
</style></head><body><div class='c'>
<div id='setup'>
<div class='row'><div class='f'><label>単語</label><input class='w'></div><div class='f'><label>意味</label><input class='m'></div></div>
<div id='list'></div>
<button onclick='add()'>追加</button>
<label>問題の出し方</label>
<select id='mode'><option value='meaning'>意味 → 単語</option><option value='word'>単語 → 意味</option></select>
<button onclick='start()'>スタート</button></div>
<div id='quiz'><h2>問題</h2><div id='q' style='font-size:28px;margin:20px'></div><input id='ans'><button onclick='check()'>丸つけ</button><button onclick='back()'>戻る</button><div id='res'></div></div>
<script>
let arr=[],cur;
function add(){list.insertAdjacentHTML('beforeend','<div class="row"><div class="f"><input class="w"></div><div class="f"><input class="m"></div></div>')}
function start(){arr=[];let ws=document.querySelectorAll('.w'),ms=document.querySelectorAll('.m');for(let i=0;i<ws.length;i++)if(ws[i].value&&ms[i].value)arr.push({w:ws[i].value,m:ms[i].value});if(!arr.length)return alert('登録してください');setup.style.display='none';quiz.style.display='block';next();}
function next(){cur=arr[Math.floor(Math.random()*arr.length)];q.textContent=mode.value==='meaning'?cur.m:cur.w;ans.value='';res.textContent=''}
function check(){let ok=mode.value==='meaning'?ans.value.trim()===cur.w:ans.value.trim()===cur.m;res.innerHTML=ok?'⭕ 正解':'❌ 正解：'+(mode.value==='meaning'?cur.w:cur.m);setTimeout(next,1500)}
function back(){quiz.style.display='none';setup.style.display='block'}
</script></div></body></html>
