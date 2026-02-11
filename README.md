<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="UTF-8">
<title>Sevgililer Günümüz 💖</title>
<style>
body {
    margin: 0;
    height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center; /* zarf orta ekranda */
    background: linear-gradient(135deg, #ff9a9e, #fad0c4);
    font-family: sans-serif;
    overflow: hidden;
}

/* Zarf */
.envelope {
    position: relative;
    width: 280px; 
    height: 180px;
    cursor: pointer;
    perspective: 1000px;
}

/* Kalp kapaklar */
.flap-left, .flap-right {
    position: absolute;
    width: 60px;
    height: 60px;
    background: #ff2a55;
    top: -60px;
    transform-origin: bottom;
    transition: transform 1s ease-in-out;
    /* Küçük kalp şekli */
    clip-path: polygon(
        50% 0%, 61% 12%, 70% 25%, 70% 40%, 50% 60%, 30% 40%, 30% 25%, 39% 12%
    );
}

.flap-left { left: 20px; }
.flap-right { right: 20px; }

/* Beyaz mektup */
.letter {
    position: absolute;
    width: 260px; 
    height: 550px; /* uzun kağıt */
    background: white;
    top: 20px;
    left: 10px;
    padding: 20px;
    box-sizing: border-box;
    border-radius: 10px;
    transform: translateY(0) scale(0.8);
    transition: transform 1s ease-in-out, opacity 1s ease-in-out;
    opacity: 0;
    box-shadow: 0 10px 20px rgba(0,0,0,0.2);
    display: flex;
    justify-content: center;
    align-items: center;
}

/* Açılma animasyonu */
.open .flap-left { transform: rotateZ(-120deg); }
.open .flap-right { transform: rotateZ(120deg); }
.open .letter {
    transform: translateY(-350px) scale(1);
    opacity: 1;
}

/* Yazı düz */
.message {
    font-size: 20px;
    color: #d6336c;
    text-align: center;
    line-height: 1.6;
    word-break: break-word;
}

/* Kalp animasyonu */
@keyframes hearts {
    0% { transform: translateY(0) scale(1); opacity: 1; }
    100% { transform: translateY(-150px) scale(1.5); opacity: 0; }
}
.heart {
    position: absolute;
    animation: hearts 3s ease-in forwards;
}
</style>
</head>
<body>

<div class="envelope" onclick="openEnvelope(this)">
    <div class="flap-left"></div>
    <div class="flap-right"></div>
    <div class="letter">
        <div class="message">
𝗦𝗲𝗻𝗶𝗻𝗹𝗲 𝗸𝗼𝗻𝘂𝘀̧𝗺𝗮𝘆𝗮 𝗯𝗮𝘀̧𝗹𝗮𝗱𝗶𝗴̆𝗶𝗺 𝗶𝗹𝗸 𝗮𝗻 𝗸𝗮𝗹𝗯𝗶𝗺 𝗰̧𝗮𝗿𝗽𝗺𝗮𝘆𝗮 𝗯𝗮𝘀̧𝗹𝗮𝗱𝗶. <br>
𝗛𝗲𝗿 𝗴𝘂̈𝗻𝘂̈𝗺𝘂 𝗴𝘂̈𝘇𝗲𝗹𝗹𝗲𝘀̧𝘁𝗶𝗿𝗱𝗶𝗴̆𝗶𝗻 𝘃𝗲 𝗴𝘂̈𝗹𝘂̈𝗺𝘀𝗲𝗺𝗲𝗻𝗶 𝗯𝗲𝗻𝗶𝗺𝗹𝗲 𝗽𝗮𝘆𝗹𝗮𝘀̧𝘁𝗶𝗴̆𝗶𝗻 𝗶̧𝗰̧𝗶𝗻 𝗰̧𝗼𝗸 𝘀̧𝗮𝗻𝘀𝗹𝗶𝘆𝗶𝗺. <br>
𝗦𝗲𝗻𝗶𝗻𝗹𝗲 𝗴𝗲𝗰̧𝗲𝗻 𝗵𝗲𝗿 𝗮𝗻 𝗯𝗶𝗿 𝗵𝗲𝗱𝗶𝘆𝗲𝗱𝗶𝗿. <br>
𝗦𝗲𝗻𝗶 𝗰̧𝗼𝗸 𝘀𝗲𝘃𝗶𝗼𝗿𝘂𝗺. <br>
𝗦𝗲𝘃𝗴𝗶𝗹𝗶𝗹𝗲𝗿 𝗚𝘂̈𝗻𝘂̈𝗺𝘂𝘇 𝗸𝘂𝘁𝗹𝘂 𝗼𝗹𝘀𝘂𝗻. <br>
𝗡𝗶𝗰𝗲 𝗴𝘂̈𝘇𝗲𝗹 𝘀𝗲𝗻𝗲𝗹𝗲𝗿𝗲 𝗮𝘀̧𝗸𝗶𝗺.
        </div>
    </div>
</div>

<script>
function openEnvelope(el) {
    el.classList.toggle("open");

    if(el.classList.contains("open")){
        const envelopeRect = el.getBoundingClientRect();

        for(let i=0;i<15;i++){
            const heart = document.createElement("div");
            heart.classList.add("heart");

            // Kalpler zarf üstüne yakın ve yoğun
            heart.style.left = (envelopeRect.left + 30 + Math.random() * (envelopeRect.width - 60)) + "px";
            heart.style.top = (envelopeRect.top - 50 + Math.random() * 40) + "px";

            // Kalpler büyük
            heart.style.fontSize = (30 + Math.random()*10) + "px";
            heart.textContent = "💗";

            // Animasyon süresi
            heart.style.animationDuration = (2 + Math.random()*2) + "s";

            document.body.appendChild(heart);
            setTimeout(() => heart.remove(), 4000);
        }
    }
}
</script>

</body>
</html>
