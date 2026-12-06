
<!DOCTYPE html>
<html lang="bn">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#0b1020">
<title>Timestamp Studio</title>

<style>
*{box-sizing:border-box}
body{
 margin:0;padding:18px;
 background:#0b1020;color:#f1f5f9;
 font-family:Arial,sans-serif;
}
.container{max-width:800px;margin:auto}
header{text-align:center;padding:25px 0}
.logo{font-size:42px}
h1{color:#829cff;margin:10px}
.subtitle{color:#9ca9c0;font-size:14px}
.card{
 background:#151e32;
 border:1px solid #293650;
 border-radius:16px;
 padding:20px;margin:18px 0;
}
h2{font-size:18px;margin-top:0}
.upload{
 border:2px dashed #526a9b;
 border-radius:14px;padding:28px 12px;
 text-align:center;background:#101a2d;
}
.upload p{color:#aab7ce;font-size:14px}
button{
 background:#5578f5;color:white;border:0;
 border-radius:10px;padding:14px 20px;
 font-size:15px;font-weight:bold;
 cursor:pointer;
}
button:disabled{opacity:.5;cursor:not-allowed}
select{
 width:100%;padding:13px;
 border-radius:9px;background:#101a2d;
 color:white;border:1px solid #354663;
 margin-top:8px;
}
label{display:block;margin:17px 0 6px;color:#cbd5e1}
.info{
 background:#101a2d;padding:14px;
 border-radius:10px;margin-top:15px;
 font-size:14px;line-height:2;
 overflow-wrap:anywhere;
}
audio,video{width:100%;margin-top:15px}
video{max-height:300px}
.status{color:#9fb5ff;font-size:14px;margin-top:14px}
.footer{text-align:center;color:#71809b;font-size:12px;padding:20px}
.hidden{display:none}
</style>
</head>

<body>
<div class="container">

<header>
 <div class="logo">🎙️</div>
 <h1>Timestamp Studio</h1>
 <div class="subtitle">
 AI-Powered Word-Level Timestamp Generator
 </div>
</header>

<div class="card">
 <h2>📁 Upload Audio / Video</h2>

 <div class="upload">
  <div style="font-size:40px">📤</div>
  <p>আপনার Audio অথবা Video ফাইল নির্বাচন করুন</p>

  <button id="chooseBtn">Choose File</button>

  <input id="fileInput" type="file"
   accept="audio/*,video/*" hidden>

  <p>MP3, WAV, M4A, MP4, MOV</p>
 </div>

 <div id="fileInfo" class="info hidden"></div>
 <div id="preview"></div>
</div>

<div class="card">
 <h2>⚙️ Transcription Settings</h2>

 <label for="language">Language</label>
 <select id="language">
  <option value="auto">Auto Detect</option>
  <option value="bn">বাংলা (Bengali)</option>
  <option value="en">English</option>
  <option value="both">বাংলা + English</option>
 </select>

 <label for="accuracy">Timestamp Accuracy</label>
 <select id="accuracy">
  <option value="maximum">Maximum Accuracy</option>
  <option value="standard">Standard</option>
 </select>

 <label for="format">Output Format</label>
 <select id="format">
  <option value="json">JSON</option>
  <option value="srt">SRT</option>
  <option value="txt">TXT</option>
 </select>

 <button id="startBtn"
  style="width:100%;margin-top:22px" disabled>
  Generate Timestamps
 </button>

 <div id="status" class="status">
  প্রথমে একটি Audio অথবা Video ফাইল নির্বাচন করুন।
 </div>
</div>

<div class="card">
 <h2>📝 Timestamp Results</h2>
 <div id="result" class="info">
  এখনো কোনো ফলাফল তৈরি হয়নি।
 </div>
</div>

<div class="footer">
 Timestamp Studio © 2026
</div>

</div>

<script>
const fileInput=document.getElementById('fileInput');
const chooseBtn=document.getElementById('chooseBtn');
const fileInfo=document.getElementById('fileInfo');
const preview=document.getElementById('preview');
const startBtn=document.getElementById('startBtn');
const statusBox=document.getElementById('status');

let selectedFile=null;
let previewURL=null;

chooseBtn.addEventListener('click',()=>{
 fileInput.click();
});

fileInput.addEventListener('change',()=>{
 const file=fileInput.files[0];
 if(!file)return;

 selectedFile=file;
 startBtn.disabled=false;

 if(previewURL)URL.revokeObjectURL(previewURL);
 previewURL=URL.createObjectURL(file);

 fileInfo.classList.remove('hidden');

 fileInfo.textContent=
  'File: '+file.name+
  ' | Size: '+(file.size/1024/1024).toFixed(2)+' MB';

 preview.innerHTML='';

 const media=document.createElement(
  file.type.startsWith('video/')?'video':'audio'
 );

 media.src=previewURL;
 media.controls=true;
 preview.appendChild(media);

 media.addEventListener('loadedmetadata',()=>{
  const duration=media.duration;
  const mins=Math.floor(duration/60);
  const secs=Math.floor(duration%60);

  fileInfo.textContent+=
   ' | Duration: '+mins+':'+String(secs).padStart(2,'0');
 });

 statusBox.textContent=
  'ফাইল প্রস্তুত। AI Backend পরবর্তী ধাপে যুক্ত হবে।';
});

startBtn.addEventListener('click',()=>{
 if(!selectedFile)return;

 statusBox.textContent=
  'AI Backend এখনো সংযুক্ত করা হয়নি। পরবর্তী ধাপে সংযুক্ত করব।';
});
</script>

</body>
  </html>
  
