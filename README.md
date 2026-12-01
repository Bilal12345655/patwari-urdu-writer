
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>J&K Urdu Land Records</title>

<style>
body {
  font-family: Arial, sans-serif;
  background: #f1f4f7;
  margin: 0;
  padding: 15px;
}
header {
  background: #145c42;
  color: white;
  padding: 20px;
  text-align: center;
  border-radius: 12px;
}
.card {
  background: white;
  padding: 16px;
  margin-top: 14px;
  border-radius: 10px;
}
button {
  background: #145c42;
  color: white;
  border: 0;
  border-radius: 7px;
  padding: 13px;
  margin: 5px 0;
  width: 100%;
  font-size: 16px;
}
input, textarea {
  width: 100%;
  box-sizing: border-box;
  padding: 12px;
  margin: 7px 0;
  border: 1px solid #bbb;
  border-radius: 6px;
  font-size: 16px;
}
label {
  font-weight: bold;
  display: block;
  margin-top: 12px;
}
.voice {
  background: #245e91;
}
#preview {
  white-space: pre-wrap;
  line-height: 2;
}
@media print {
  header, .buttons, .form, .actions {
    display: none !important;
  }
  body { background: white; }
}
</style>
</head>

<body>

<header>
<h2>Urdu Land Records</h2>
<p>Jammu & Kashmir Revenue Department</p>
</header>

<div class="card">
<h3>Land Record Services</h3>
<div class="buttons">
<button onclick="openForm('Jamabandi')">Extract of Jamabandi</button>
<button onclick="openForm('Girdawari')">Extract of Girdawari</button>
<button onclick="openForm('Mutation')">Extract of Mutation</button>
<button onclick="openForm('Fard')">Fard Preparation</button>
</div>
</div>

<div class="card form" id="form" style="display:none">
<h3 id="formTitle"></h3>
<div id="fields"></div>
<button onclick="generate()">Generate Record</button>
<button class="voice" onclick="startVoice()">🎤 Urdu Voice Typing</button>
</div>

<div class="card" id="result" style="display:none">
<h3>Record Preview</h3>
<div id="preview"></div>
<div class="actions">
<button onclick="window.print()">Print / Save PDF</button>
<button onclick="copyRecord()">Copy Record</button>
</div>
</div>

<script>

let current = '';

const templates = {
Jamabandi: [
'Village / موضع',
'Hadbast Number',
'Tehsil',
'District',
'Year',
'Khewat Number',
'Khata Number',
'Khasra Number',
'Owner Name / مالک',
'Father Name',
'Share / حصہ',
'Land Area / رقبہ',
'Land Type / قسم زمین',
'Remarks / نوٹ'
],

Girdawari: [
'Village / موضع',
'Tehsil',
'District',
'Khasra Number',
'Khewat Number',
'Khata Number',
'Season / فصل',
'Year',
'Cultivator Name / کاشتکار',
'Father Name',
'Crop / فصل',
'Land Area / رقبہ',
'Remarks / نوٹ'
],

Mutation: [
'Village / موضع',
'Tehsil',
'District',
'Mutation Number',
'Date',
'Khewat Number',
'Khasra Number',
'Previous Owner',
'New Owner',
'Father Name',
'Mutation Type',
'Land Area',
'Remarks'
],

Fard: [
'Village / موضع',
'Tehsil',
'District',
'Khewat Number',
'Khata Number',
'Khasra Number',
'Owner Name',
'Father Name',
'Share',
'Land Area',
'Purpose of Fard',
'Date'
]
};

function openForm(type) {
current = type;

document.getElementById('formTitle').innerText =
type + ' Extract';

document.getElementById('fields').innerHTML =
templates[type].map((field, i) =>
'<label>' + field + '</label>' +
'<input id="f' + i + '" placeholder="Enter ' +
field + '">'
).join('');

document.getElementById('form').style.display = 'block';
document.getElementById('result').style.display = 'none';
}

function startVoice() {
const Speech =
window.SpeechRecognition ||
window.webkitSpeechRecognition;

if (!Speech) {
alert('Use your phone keyboard microphone for Urdu voice typing.');
return;
}

let recognition = new Speech();
recognition.lang = 'ur-IN';
recognition.interimResults = false;

recognition.onresult = function(event) {
let text = event.results[0][0].transcript;
let inputs = document.querySelectorAll('#fields input');
let target = document.activeElement;

if (!target || !target.matches('#fields input')) {
target = inputs[inputs.length - 1];
}

if (target) {
target.value += (target.value ? ' ' : '') + text;
}
};

recognition.onerror = function() {
alert('Voice typing unavailable. Try your keyboard microphone.');
};

recognition.start();
}

function generate() {
let output = 'جمعبندی / ریونیو ریکارڈ\n';
output += 'Record Type: ' + current + '\n';
output += '--------------------------\n';

templates[current].forEach((field, i) => {
let value = document.getElementById('f' + i).value;
output += field + ' : ' + value + '\n';
});

output += '--------------------------\n';
output += 'Date: ' + new Date().toLocaleDateString();

document.getElementById('preview').textContent = output;
document.getElementById('result').style.display = 'block';
}

function copyRecord() {
navigator.clipboard.writeText(
document.getElementById('preview').textContent
).then(() => alert('Record copied'))
.catch(() => alert('Please copy the preview manually'));
}

</script>

</body>
</html>

