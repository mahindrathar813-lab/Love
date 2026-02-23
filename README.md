<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>For Someone Special ❤️</title>
<style>
body{
    margin:0;
    overflow:hidden;
    background:black;
    display:flex;
    justify-content:center;
    align-items:center;
    height:100vh;
    font-family:Arial;
}

/* Rotating Heart */
.heart{
    position:absolute;
    width:150px;
    height:150px;
    background:red;
    transform:rotate(-45deg);
    animation:spin 6s linear infinite;
}

.heart:before,
.heart:after{
    content:"";
    position:absolute;
    width:150px;
    height:150px;
    background:red;
    border-radius:50%;
}

.heart:before{
    top:-75px;
    left:0;
}

.heart:after{
    left:75px;
    top:0;
}

@keyframes spin{
    0%{ transform:rotate(-45deg) rotate(0deg);}
    100%{ transform:rotate(-45deg) rotate(360deg);}
}

/* Rose Boy */
.boy{
    position:absolute;
    bottom:50px;
    font-size:60px;
    animation:bounce 2s infinite alternate;
}

@keyframes bounce{
    from{ transform:translateY(0);}
    to{ transform:translateY(-20px);}
}

/* Fountain Hearts */
.particle{
    position:absolute;
    color:pink;
    font-size:20px;
    animation:rise 3s linear infinite;
}

@keyframes rise{
    0%{ transform:translateY(0); opacity:1;}
    100%{ transform:translateY(-400px); opacity:0;}
}
</style>
</head>
<body>

<div class="heart"></div>
<div class="boy">🤵‍♂️🌹</div>

<script>
function createParticle(){
    const particle=document.createElement("div");
    particle.className="particle";
    particle.innerHTML="❤️";
    particle.style.left=Math.random()*window.innerWidth+"px";
    particle.style.bottom="0px";
    document.body.appendChild(particle);

    setTimeout(()=>{ particle.remove(); },3000);
}

setInterval(createParticle,200);
</script>

</body>
</html>
