# caderno-seguran-a-iA
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Gerador de Senhas Seguras</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial, Helvetica, sans-serif;
}

body{
    background:#0f172a;
    display:flex;
    justify-content:center;
    align-items:center;
    min-height:100vh;
    color:white;
}

.container{
    width:420px;
    background:#1e293b;
    padding:30px;
    border-radius:15px;
    box-shadow:0 15px 40px rgba(0,0,0,.4);
}

h1{
    text-align:center;
    margin-bottom:20px;
}

.output{
    display:flex;
    gap:10px;
}

.output input{
    flex:1;
    padding:12px;
    border:none;
    border-radius:8px;
    font-size:18px;
    background:#0f172a;
    color:#00ff95;
}

button{
    cursor:pointer;
    border:none;
    border-radius:8px;
    transition:.3s;
}

#copy{
    width:50px;
    background:#2563eb;
    color:white;
}

#copy:hover{
    background:#1d4ed8;
}

.options{
    margin-top:20px;
}

.row{
    margin:15px 0;
    display:flex;
    justify-content:space-between;
    align-items:center;
}

input[type=range]{
    width:100%;
}

.generate{
    width:100%;
    padding:14px;
    background:#16a34a;
    color:white;
    font-size:18px;
    margin-top:20px;
}

.generate:hover{
    background:#15803d;
}

.strength{
    margin-top:20px;
}

.bar{
    width:100%;
    height:10px;
    background:#334155;
    border-radius:30px;
    overflow:hidden;
}

.progress{
    height:100%;
    width:0%;
    transition:.3s;
}

.info{
    margin-top:8px;
    font-size:14px;
}

.footer{
    text-align:center;
    font-size:12px;
    margin-top:20px;
    color:#cbd5e1;
}
</style>
</head>
<body>

<div class="container">

<h1>🔐 Gerador de Senhas</h1>

<div class="output">
<input id="password" readonly>
<button id="copy">📋</button>
</div>

<div class="options">

<div class="row">
<label>Tamanho:
<b id="lengthValue">16</b>
</label>
</div>

<input type="range" id="length" min="8" max="64" value="16">

<div class="row">
<label>Maiúsculas</label>
<input type="checkbox" id="upper" checked>
</div>

<div class="row">
<label>Minúsculas</label>
<input type="checkbox" id="lower" checked>
</div>

<div class="row">
<label>Números</label>
<input type="checkbox" id="numbers" checked>
</div>

<div class="row">
<label>Símbolos</label>
<input type="checkbox" id="symbols" checked>
</div>

<button class="generate" id="generate">
Gerar Senha
</button>

<div class="strength">

<div class="bar">
<div class="progress" id="progress"></div>
</div>

<div class="info" id="strengthText">
Força: —
</div>

</div>

<div class="footer">
As senhas são geradas localmente usando a API Crypto do navegador.
</div>

</div>

</div>

<script>

const upper="ABCDEFGHIJKLMNOPQRSTUVWXYZ";
const lower="abcdefghijklmnopqrstuvwxyz";
const numbers="0123456789";
const symbols="!@#$%&*()_-+=<>?/{}[]";

const password=document.getElementById("password");
const progress=document.getElementById("progress");
const strengthText=document.getElementById("strengthText");

document.getElementById("length").addEventListener("input",e=>{
document.getElementById("lengthValue").innerText=e.target.value;
});

function randomChar(chars){
const array=new Uint32Array(1);
crypto.getRandomValues(array);
return chars[array[0]%chars.length];
}

function shuffle(array){

for(let i=array.length-1;i>0;i--){

const rand=new Uint32Array(1);

crypto.getRandomValues(rand);

const j=rand[0]%(i+1);

[array[i],array[j]]=[array[j],array[i]];

}

return array;

}

function generatePassword(){

const length=parseInt(document.getElementById("length").value);

const useUpper=document.getElementById("upper").checked;
const useLower=document.getElementById("lower").checked;
const useNumbers=document.getElementById("numbers").checked;
const useSymbols=document.getElementById("symbols").checked;

let chars="";
let result=[];

if(useUpper){
chars+=upper;
result.push(randomChar(upper));
}

if(useLower){
chars+=lower;
result.push(randomChar(lower));
}

if(useNumbers){
chars+=numbers;
result.push(randomChar(numbers));
}

if(useSymbols){
chars+=symbols;
result.push(randomChar(symbols));
}

if(chars===""){
alert("Selecione pelo menos uma opção.");
return;
}

while(result.length<length){
result.push(randomChar(chars));
}

password.value=shuffle(result).join("");

checkStrength();

}

function checkStrength(){

let score=0;

const pass=password.value;

if(pass.length>=12) score++;
if(pass.length>=16) score++;

if(/[A-Z]/.test(pass)) score++;
if(/[a-z]/.test(pass)) score++;
if(/[0-9]/.test(pass)) score++;
if(/[^A-Za-z0-9]/.test(pass)) score++;

let percent=(score/6)*100;

progress.style.width=percent+"%";

if(score<=2){
progress.style.background="#ef4444";
strengthText.innerHTML="Força: Fraca";
}
else if(score<=4){
progress.style.background="#f59e0b";
strengthText.innerHTML="Força: Média";
}
else{
progress.style.background="#22c55e";
strengthText.innerHTML="Força: Forte";
}

}

document.getElementById("generate").onclick=generatePassword;

document.getElementById("copy").onclick=async()=>{

if(!password.value) return;

await navigator.clipboard.writeText(password.value);

alert("Senha copiada!");

};

generatePassword();

</script>

</body>
</html>
