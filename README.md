<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Will You Go Out With Me?</title>

<style>
body{
    font-family: Arial, sans-serif;
    background: linear-gradient(135deg,#ff9a9e,#fad0c4);
    height:100vh;
    display:flex;
    justify-content:center;
    align-items:center;
    text-align:center;
    overflow:hidden;
}

.card{
    background:white;
    padding:40px;
    border-radius:20px;
    box-shadow:0 10px 30px rgba(0,0,0,.2);
    width:500px;
    animation: pop 1s ease;
}

@keyframes pop{
    from{transform:scale(0);}
    to{transform:scale(1);}
}

h1{
    color:#ff4d6d;
}

button{
    padding:12px 25px;
    margin:10px;
    border:none;
    border-radius:30px;
    cursor:pointer;
    font-size:16px;
}

#yesBtn{
    background:#ff4d6d;
    color:white;
}

#noBtn{
    background:#ccc;
}

.hidden{
    display:none;
}

select,input{
    width:100%;
    padding:10px;
    margin-top:10px;
    margin-bottom:15px;
}

#summary{
    font-size:18px;
    line-height:1.8;
}

.heart{
    position:absolute;
    color:red;
    animation: float 5s linear infinite;
}

@keyframes float{
    from{
        transform:translateY(100vh);
        opacity:1;
    }
    to{
        transform:translateY(-100px);
        opacity:0;
    }
}
</style>
</head>

<body>

<div class="card">

<div id="question">
    <h1>❤️ Will You Go On A Date With Me? ❤️</h1>
    <p>I promise good food and great company 😊</p>

    <button id="yesBtn">YES 💖</button>
    <button id="noBtn">NO 😅</button>
</div>

<div id="form" class="hidden">
    <h2>Yay! 🎉</h2>

    <label>Date:</label>
    <input type="date" id="date">

    <label>What would you like to eat?</label>
    <select id="food">
        <option>Japanese 🍣</option>
        <option>Korean 🍜</option>
        <option>Italian 🍝</option>
        <option>Steak 🥩</option>
        <option>Burger 🍔</option>
        <option>Coffee & Dessert ☕</option>
    </select>

    <label>Activity:</label>
    <select id="activity">
        <option>Movie 🎬</option>
        <option>Coffee Date ☕</option>
        <option>Walk in the Park 🌳</option>
        <option>Arcade 🎮</option>
        <option>Museum 🏛️</option>
    </select>

    <button onclick="generatePlan()">Create Our Plan ❤️</button>
</div>

<div id="result" class="hidden">
    <h2>Our Date Plan 💕</h2>
    <div id="summary"></div>
</div>

</div>

<script>

const noBtn = document.getElementById("noBtn");

noBtn.addEventListener("mouseover", () => {
    noBtn.style.position = "absolute";
    noBtn.style.left = Math.random()*80 + "%";
    noBtn.style.top = Math.random()*80 + "%";
});

document.getElementById("yesBtn").onclick = () => {
    document.getElementById("question").classList.add("hidden");
    document.getElementById("form").classList.remove("hidden");
};

function generatePlan(){

    const date = document.getElementById("date").value;
    const food = document.getElementById("food").value;
    const activity = document.getElementById("activity").value;

    document.getElementById("form").classList.add("hidden");
    document.getElementById("result").classList.remove("hidden");

    document.getElementById("summary").innerHTML = `
        <p>📅 Date: <b>${date}</b></p>
        <p>🍽️ Food: <b>${food}</b></p>
        <p>🎉 Activity: <b>${activity}</b></p>
        <hr>
        <p>Looking forward to spending time with you ❤️</p>
    `;
}

setInterval(() => {
    const heart = document.createElement("div");
    heart.classList.add("heart");
    heart.innerHTML = "❤️";
    heart.style.left = Math.random()*100 + "vw";
    heart.style.fontSize = (Math.random()*20+15) + "px";

    document.body.appendChild(heart);

    setTimeout(()=>{
        heart.remove();
    },5000);
},500);

</script>

</body>
</html>
