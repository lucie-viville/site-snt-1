<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Mode sombre + Chronomètre</title>
<style>
/* ---------- STYLE GENERAL ---------- */
body {
    font-family: Arial, sans-serif;
    margin: 0;
    padding: 20px;
    background-color: #ffffff;
    color: #333;
    text-align: center;
    transition: background-color 0.3s, color 0.3s;
}

/* ---------- MODE SOMBRE ---------- */
body.dark-mode {
    background-color: #1e1e2f;
    color: #e0e0e0;
}

/* ---------- CONTENEUR ---------- */
.container {
    max-width: 800px;
    margin: 0 auto;
    padding: 20px;
    border: 2px solid #ccc;
    border-radius: 10px;
    background-color: #f9f9f9;
}

body.dark-mode .container {
    border-color: #555;
    background-color: #2b2b2b;
}

/* ---------- TITRE ---------- */
h1 {
    font-size: 2.5em;
    margin: 20px 0;
    color: #0056b3;
    border: 3px solid #0056b3;
    padding: 10px;
    border-radius: 10px;
    background-color: #e6f0ff;
    display: inline-block;
}

body.dark-mode h1 {
    color: #ffcc00;
    border-color: #ffcc00;
    background-color: #333;
}

/* ---------- PARAGRAPHES ---------- */
p {
    font-size: 1.2em;
    margin: 20px auto;
    max-width: 600px;
    padding: 15px;
    border: 2px solid #444;
    border-radius: 5px;
    background-color: #f9f9f9;
}

body.dark-mode p {
    color: #d3d3d3;
    border-color: #666;
    background-color: #2b2b2b;
}

/* ---------- BOUTONS ---------- */
button {
    background-color: #ffa500;
    color: #fff;
    font-size: 1em;
    padding: 10px 20px;
    border: 2px solid #ff7f50;
    border-radius: 5px;
    cursor: pointer;
    margin: 10px;
    transition: background-color 0.3s, transform 0.2s, border-color 0.3s;
}

button:hover {
    background-color: #ff7f50;
    border-color: #ffa500;
    transform: scale(1.05);
}

body.dark-mode button {
    background-color: #444;
    color: #ffcc00;
    border-color: #555;
}

body.dark-mode button:hover {
    background-color: #555;
    border-color: #666;
}

/* ---------- CHRONOMÈTRE ---------- */
#chronometer {
    margin-top: 30px;
    display: inline-block;
    padding: 15px;
    border: 2px solid #006400;
    border-radius: 10px;
    background-color: #f0fff0;
}

body.dark-mode #chronometer {
    border-color: #32cd32;
    background-color: #2b3b2b;
}

#time {
    font-size: 2em;
    display: block;
    margin: 10px 0;
    color: #006400;
}

body.dark-mode #time {
    color: #32cd32;
}
</style>
</head>
<body>
<div class="container">
    <h1>Ma page interactive</h1>
    <p>Cliquez sur le bouton pour activer ou désactiver le mode sombre.</p>
    <button id="toggleDarkMode">Mode sombre</button>

    <div id="chronometer">
        <span>Chronomètre :</span>
        <span id="time">00:00:00</span>
        <br>
        <button id="startStop">Démarrer / Stop</button>
        <button id="reset">Réinitialiser</button>
    </div>
</div>

<script>
// ---------- MODE SOMBRE ----------
const toggleBtn = document.getElementById("toggleDarkMode");
toggleBtn.addEventListener("click", () => {
    document.body.classList.toggle("dark-mode");
});

// ---------- CHRONOMÈTRE ----------
let startTime = 0;
let elapsed = 0;
let timerInterval;
let running = false;

const timeDisplay = document.getElementById("time");
const startStopBtn = document.getElementById("startStop");
const resetBtn = document.getElementById("reset");

function updateTime() {
    const now = Date.now();
    const diff = now - startTime + elapsed;

    let hours = Math.floor(diff / (1000 * 60 * 60));
    let minutes = Math.floor((diff % (1000 * 60 * 60)) / (1000 * 60));
    let seconds = Math.floor((diff % (1000 * 60)) / 1000);

    timeDisplay.textContent =
        (hours < 10 ? "0"+hours : hours) + ":" +
        (minutes < 10 ? "0"+minutes : minutes) + ":" +
        (seconds < 10 ? "0"+seconds : seconds);
}

startStopBtn.addEventListener("click", () => {
    if(!running) {
        startTime = Date.now();
        timerInterval = setInterval(updateTime, 1000);
        running = true;
    } else {
        clearInterval(timerInterval);
        elapsed += Date.now() - startTime;
        running = false;
    }
});

resetBtn.addEventListener("click", () => {
    clearInterval(timerInterval);
    running = false;
    elapsed = 0;
    timeDisplay.textContent = "00:00:00";
});
</script>
</body>
</html>
