<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>A Question for You ❤️</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial, Helvetica, sans-serif;
}

body{
    background:linear-gradient(135deg,#ff9a9e,#fad0c4);
    height:100vh;
    display:flex;
    justify-content:center;
    align-items:center;
    overflow:hidden;
}

.card{
    background:white;
    padding:40px;
    border-radius:25px;
    text-align:center;
    box-shadow:0 15px 35px rgba(0,0,0,.2);
    max-width:450px;
}

h1{
    color:#ff4d6d;
    margin-bottom:15px;
}

p{
    color:#555;
    margin-bottom:30px;
    line-height:1.6;
}

button{
    border:none;
    padding:15px 35px;
    border-radius:30px;
    font-size:18px;
    cursor:pointer;
    transition:.3s;
}

#yes{
    background:#ff4d6d;
    color:white;
    margin-right:15px;
}

#yes:hover{
    transform:scale(1.08);
}

#no{
    background:#ddd;
    position:absolute;
}

#message{
    margin-top:25px;
    color:#ff4d6d;
    font-size:22px;
    font-weight:bold;
}
</style>
</head>

<body>

<div class="card">
    <h1>Hey, Gorgeous ❤️</h1>

    <p>
        I've really enjoyed getting to know you, and I'd love the chance
        to spend some time together.
        <br><br>
        <strong>Would you go on a date with me? 🌹</strong>
    </p>

    <button id="yes">Yes 💖</button>
    <button id="no">No 🙈</button>

    <div id="message"></div>
</div>

<script>
const noBtn = document.getElementById("no");
const yesBtn = document.getElementById("yes");
const msg = document.getElementById("message");

noBtn.addEventListener("mouseover", () => {
    const x = Math.random() * (window.innerWidth - 100);
    const y = Math.random() * (window.innerHeight - 60);
    noBtn.style.left = x + "px";
    noBtn.style.top = y + "px";
});

yesBtn.addEventListener("click", () => {
    document.body.innerHTML = `
    <div style="
        display:flex;
        justify-content:center;
        align-items:center;
        height:100vh;
        background:linear-gradient(135deg,#ff9a9e,#fad0c4);
        flex-direction:column;
        color:white;
        text-align:center;
        font-family:Arial;">
        <h1 style="font-size:60px;">🥹❤️</h1>
        <h2>YAY!!</h2>
        <p style="font-size:24px;margin-top:15px;">
            You just made me the happiest person alive.<br><br>
            I can't wait to take you on our date. 🌹
        </p>
    </div>`;
});
</script>

</body>
</html>
