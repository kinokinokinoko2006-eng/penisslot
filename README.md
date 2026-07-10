<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<title>おチンぽルーレット</title>

<style>
body{
background:#111;
color:white;
font-family:sans-serif;
text-align:center;
}

h1{
color:gold;
}

#money{
font-size:40px;
margin:20px;
color:gold;
}

#wheel{
font-size:90px;
margin:30px;
}

button{
padding:12px 25px;
margin:5px;
font-size:18px;
cursor:pointer;
border:none;
border-radius:10px;
}

.red{
background:red;
color:white;
}

.black{
background:black;
color:white;
border:1px solid white;
}

.green{
background:green;
color:white;
}

#result{
margin-top:20px;
font-size:28px;
min-height:40px;
}
</style>

</head>

<body>

<h1>🎰おチンぽルーレット🎰</h1>

<div id="money">1000円</div>

<p>賭ける物を選んでください（100円）</p>

<button class="red" onclick="spin('🍑')">ケツ</button>

<button class="black" onclick="spin('💩')">クソ</button>

<button class="green" onclick="spin('🍌')">チン</button>

<div id="wheel">❔</div>

<div id="result"></div>

<script>

let money=1000;

function spin(choice){

if(money<100){

alert("お金がありません");

return;

}

money-=100;

let r=Math.random();

let result;

if(r<0.47){

result="🍑";

}else if(r<0.94){

result="💩";

}else{

result="🍌";

}

document.getElementById("wheel").innerHTML=result;

let win=0;

if(choice==result){

if(result=="🍌"){

win=1400;

}else{

win=200;

}

money+=win;

document.getElementById("result").innerHTML=

"🎉 "+win+"円獲得！";

}else{

document.getElementById("result").innerHTML=

"😭 ハズレ";

}

document.getElementById("money").innerHTML=

money.toLocaleString()+"円";

}

</script>

</body>
</html>
