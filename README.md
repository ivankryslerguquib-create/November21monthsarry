<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Happy Monthsary</title>
<style>
    body {
        margin: 0;
        height: 100vh;
        background: #ffdde1;
        background: linear-gradient(120deg, #ff9a9e, #fad0c4);
        display: flex;
        flex-direction: column;
        justify-content: center;
        align-items: center;
        overflow: hidden;
        font-family: "Poppins", sans-serif;
        text-align: center;
    }

    /* Glowing Title */
    h1 {
        font-size: 40px;
        color: white;
        margin: 10px 0;
        text-shadow: 0 0 10px #ff6b81, 0 0 20px #ff4757, 0 0 40px #ff6b81;
        animation: glow 2s ease-in-out infinite;
    }

    @keyframes glow {
        0% { text-shadow: 0 0 20px #ff6b81; }
        50% { text-shadow: 0 0 40px #ff4757; }
        100% { text-shadow: 0 0 20px #ff6b81; }
    }

    /* Message Box */
    .message {
        position: absolute;
        bottom: 25px;
        font-size: 22px;
        color: white;
        opacity: 0;
        animation: fadeIn 3s ease forwards 2s;
    }

    @keyframes fadeIn {
        0% { opacity: 0; transform: translateY(20px); }
        100% { opacity: 1; transform: translateY(0); }
    }

    /* Floating Hearts */
    .heart {
        position: absolute;
        color: #ff2e63;
        font-size: 25px;
        animation: floatUp 6s linear infinite;
        opacity: 0.7;
    }

    @keyframes floatUp {
        0% { transform: translateY(100vh) scale(1); opacity: 1; }
        100% { transform: translateY(-20vh) scale(1.5); opacity: 0; }
    }
</style>
</head>

<body>

<h1>💖 Happy Monthsary lovey 💖</h1>
<h1>Thank you for being my comfort, my happiness,</h1>
<h1>and my favorite person.</h1>
<h1>I love you so much, lovey 😘</h1>

<div class="message">From: lovey 😘</div>

<!-- Floating Hearts (auto loops) -->
<script>
    function createHeart() {
        const heart = document.createElement("div");
        heart.className = "heart";
        heart.innerHTML = "❤️";
        heart.style.left = Math.random() * window.innerWidth + "px";
        heart.style.animationDuration = (4 + Math.random() * 3) + "s";
        heart.style.fontSize = (20 + Math.random() * 20) + "px";
        document.body.appendChild(heart);

        setTimeout(() => { heart.remove(); }, 7000);
    }

    setInterval(createHeart, 400);
</script>

</body>
</html>
