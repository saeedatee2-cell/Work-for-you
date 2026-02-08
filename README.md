# Work-for-you<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Be My Valentine?</title>

<style>
  body {
    margin: 0;
    padding: 0;
    height: 100vh;
    background: linear-gradient(135deg, #b24592, #f15f79);
    font-family: Arial, sans-serif;
    overflow: hidden;
    display: flex;
    align-items: center;
    justify-content: center;
    color: white;
  }

  .card {
    background: rgba(255,255,255,0.15);
    padding: 25px;
    border-radius: 20px;
    text-align: center;
    width: 90%;
    max-width: 420px;
    box-shadow: 0 10px 30px rgba(0,0,0,0.3);
    z-index: 2;
  }

  h1 {
    color: red;
    font-weight: bold;
    font-size: 1.8em;
  }

  .buttons {
    margin-top: 20px;
    display: flex;
    gap: 10px;
    justify-content: center;
    flex-wrap: wrap;
  }

  button {
    padding: 12px 25px;
    margin: 10px 5px;
    font-size: 1.2em;
    border-radius: 50px;
    border: none;
    cursor: pointer;
    transition: all 0.3s ease;
    position: relative;
  }

  button:active {
    transform: scale(0.95);
  }

  .yes {
    background: #2ecc71;
    color: white;
    min-width: 120px;
  }

  .yes:hover {
    background: #27ae60;
    transform: scale(1.05);
  }

  .no {
    background: black;
    color: white;
    min-width: 100px;
  }

  .no:hover {
    background: #333;
  }

  .message {
    margin-top: 20px;
    font-size: 1.2em;
    font-weight: bold;
  }

  .red {
    color: red;
  }

  .rose {
    font-size: 2.5em;
    margin: 10px 0;
  }

  .heart {
    position: absolute;
    bottom: -20px;
    font-size: 20px;
    animation: floatUp 6s linear infinite;
    opacity: 0.8;
  }

  @keyframes floatUp {
    0% { transform: translateY(0); opacity: 1; }
    100% { transform: translateY(-110vh); opacity: 0; }
  }

  .share-buttons {
    margin-top: 15px;
    display: flex;
    gap: 10px;
    justify-content: center;
    flex-wrap: wrap;
  }

  .share-btn {
    padding: 8px 15px;
    font-size: 0.9em;
    border-radius: 20px;
    border: none;
    cursor: pointer;
    background: rgba(255,255,255,0.2);
    color: white;
    transition: all 0.3s ease;
  }

  .share-btn:hover {
    background: rgba(255,255,255,0.4);
    transform: scale(1.05);
  }

  @media (max-width: 600px) {
    h1 {
      font-size: 1.4em;
    }

    button {
      padding: 14px 30px;
      margin: 8px 5px;
      font-size: 1.1em;
      min-width: 110px;
    }

    .rose {
      font-size: 2em;
    }

    .message {
      font-size: 1em;
    }

    .card {
      padding: 20px;
      max-width: 90%;
    }

    .share-btn {
      padding: 10px 18px;
      font-size: 0.85em;
    }
  }

  @media (max-width: 400px) {
    h1 {
      font-size: 1.2em;
    }

    button {
      padding: 12px 20px;
      font-size: 1em;
      margin: 6px 4px;
      min-width: 95px;
    }

    .rose {
      font-size: 1.8em;
    }

    .message {
      font-size: 0.95em;
    }
  }
</style>
</head>

<body>

<div class="card">
  <h1 id="question">Will you be my Valentine? ❤️</h1>

  <div class="buttons">
    <button class="yes" onclick="yesClick()">Yes 💗</button>
    <button class="no" id="noBtn" onclick="noClick()">No 😭</button>
  </div>

  <div class="message" id="message"></div>
  <div class="share-buttons" id="shareButtons" style="display: none;"></div>
</div>

<audio id="music">
  <source src="https://audio.jukehost.co.uk/9qYwHnW7bLabyrinth.mp3" type="audio/mpeg">
</audio>

<script>
  let noCount = 0;
  const message = document.getElementById("message");
  const question = document.getElementById("question");
  const music = document.getElementById("music");
  const noBtn = document.getElementById("noBtn");
  const shareButtons = document.getElementById("shareButtons");

  // GET NAME FROM URL
  const params = new URLSearchParams(window.location.search);
  const name = params.get("name");

  if (name) {
    question.innerHTML = `<b style=\"color:red\">${name}</b>, will you be my Valentine? ❤️`;
  }

  function noClick() {
    noCount++;
    
    if (noCount === 1) {
      message.innerHTML = "<span class='red'><b>Come on, Click Yes!</b></span>";
      moveNoButton();
    } else if (noCount === 2) {
      message.innerHTML = "You can't escape destiny! 💝";
      moveNoButton();
    } else if (noCount === 3) {
      message.innerHTML = "Stop running and say yes! 🏃💨";
      moveNoButton();
    } else {
      message.innerHTML = "You're making this harder than it needs to be! 😢";
      moveNoButton();
    }
  }

  function moveNoButton() {
    const randomX = Math.random() * 80 - 40;
    const randomY = Math.random() * 80 - 40;
    noBtn.style.transform = `translate(${randomX}px, ${randomY}px)`;
  }

  function yesClick() {
    question.innerHTML = "Yay!!! 🎉";
    message.innerHTML = `
      <div class=\"rose\">🌹🌹🌹</div>
      <div class=\"red\"><b>I knew you'd say yes!</b></div>
      <div>You made me the happiest 💖</div>
    `;
    music.play();
    
    // Save to localStorage
    localStorage.setItem("valentineAnswer", "yes");
    localStorage.setItem("valentineDate", new Date().toISOString());
    if (name) {
      localStorage.setItem("valentineName", name);
    }
    
    // Show share buttons
    showShareButtons();
  }

  function showShareButtons() {
    const shareText = name ? `${name} said yes to being my Valentine! 💖` : "I got a yes to being someone's Valentine! 💖";
    const pageUrl = window.location.href;
    
    shareButtons.style.display = "flex";
    shareButtons.innerHTML = `
      <button class=\"share-btn\" onclick=\"shareToTwitter('${encodeURIComponent(shareText)}', '${encodeURIComponent(pageUrl)}')\">
        Share on X/Twitter 𝕏
      </button>
      <button class=\"share-btn\" onclick=\"shareToFacebook('${encodeURIComponent(pageUrl)}')\">
        Share on Facebook 📘
      </button>
      <button class=\"share-btn\" onclick=\"copyToClipboard('${pageUrl}')\">
        Copy Link 📋
      </button>
    `;
  }

  function shareToTwitter(text, url) {
    const twitterUrl = `https://twitter.com/intent/tweet?text=${text}&url=${url}`;
    window.open(twitterUrl, "_blank", "width=500,height=400");
  }

  function shareToFacebook(url) {
    const facebookUrl = `https://www.facebook.com/sharer/sharer.php?u=${url}`;
    window.open(facebookUrl, "_blank", "width=500,height=400");
  }

  function copyToClipboard(url) {
    navigator.clipboard.writeText(url).then(() => {
      alert("Link copied to clipboard! 📋");
    }).catch(() => {
      alert("Failed to copy link");
    });
  }

  // Check if answer was previously saved
  window.addEventListener("load", () => {
    const savedAnswer = localStorage.getItem("valentineAnswer");
    const savedName = localStorage.getItem("valentineName");
    const savedDate = localStorage.getItem("valentineDate");
    
    if (savedAnswer === "yes") {
      const date = new Date(savedDate);
      const formattedDate = date.toLocaleDateString("en-US", { 
        year: "numeric", 
        month: "long", 
        day: "numeric" 
      });
      
      yesClick();
      message.innerHTML += `<div style=\"margin-top: 15px; font-size: 0.9em; opacity: 0.8;\">Remembered from ${formattedDate} ✨</div>`;
    }
  });

  // Floating hearts
  setInterval(() => {
    const heart = document.createElement("div");
    heart.className = "heart";
    heart.innerHTML = Math.random() > 0.5 ? "💗" : "❤️";
    heart.style.left = Math.random() * 100 + "vw";
    heart.style.animationDuration = (4 + Math.random() * 3) + "s";
    document.body.appendChild(heart);
    setTimeout(() => heart.remove(), 7000);
  }, 300);
</script>

</body>
</html>