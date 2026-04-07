<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>ParkSmart</title>
<style>
body {
  font-family: Arial, sans-serif;
  margin: 0;
  background: linear-gradient(135deg, #1d2b64, #f8cdda);
  color: #333;
}
header {
  background: rgba(0,0,0,0.6);
  color: white;
  padding: 20px;
  text-align: center;
  letter-spacing: 2px;
}
nav {
  background: rgba(0,0,0,0.5);
  padding: 12px;
  text-align: center;
}
nav a {
  color: white;
  margin: 15px;
  text-decoration: none;
  font-weight: bold;
  transition: 0.3s;
}
nav a:hover {
  color: #ffd700;
}
.container {
  width: 80%;
  margin: 25px auto;
  background: rgba(255, 255, 255, 0.15);
  backdrop-filter: blur(10px);
  padding: 25px;
  border-radius: 15px;
  box-shadow: 0 10px 25px rgba(0,0,0,0.3);
  color: white;
}
button {
  padding: 12px 18px;
  margin: 8px;
  border: none;
  background: linear-gradient(45deg, #00c6ff, #0072ff);
  color: white;
  border-radius: 10px;
  cursor: pointer;
  font-weight: bold;
  transition: 0.3s;
}
button:hover {
  transform: scale(1.05);
  background: linear-gradient(45deg, #0072ff, #00c6ff);
}
.slot {
  padding: 15px;
  margin: 10px 0;
  border-radius: 10px;
  font-weight: bold;
  text-align: center;
  font-size: 16px;
}
.empty { background: rgba(0, 255, 150, 0.3); }
.occupied { background: rgba(255, 80, 80, 0.4); }
input { padding: 10px; border-radius: 8px; border: none; width: 50%; margin: 10px 0; outline: none; }
footer {
  text-align: center;
  padding: 12px;
  background: rgba(0,0,0,0.6);
  color: white;
  margin-top: 20px;
}
.page { display: none; }
.active { display: block; }
.input-box { display: none; margin-top: 10px; }
</style>
</head>
<body>

<header>
  <h1>ParkSmart</h1>
  <p>Smart Parking Made Simple</p>
</header>

<nav>
  <a onclick="showPage('home')">Home</a>
  <a onclick="showPage('about')">About Us</a>
  <a onclick="showPage('contact')">Contact Us</a>
</nav>

<div id="home" class="container page active">
  <h2>Parking System</h2>
  <button onclick="showInput('park')">Park Vehicle</button>
  <button onclick="showInput('remove')">Remove Vehicle</button>
  <button onclick="viewSlots()">View Slots</button>

  <div class="input-box" id="inputBox">
    <input type="text" id="slotInput" placeholder="Enter slot number (1-3)">
    <input type="text" id="plateInput" placeholder="Enter Plate Number (ABC123)">
  </div>

  <div id="output"></div>
</div>
  <div id="about" class="container page">
  <h2>About Us</h2>
  <p>ParkSmart is a modern parking management system designed to simplify and optimize the way people park their vehicles. Our goal is to reduce the stress of finding a parking space, save time, and provide a seamless parking experience for both drivers and parking lot operators.</p>
  
  <p><b>Our Vision:</b> To become the leading smart parking solution, creating a world where parking is hassle-free, efficient, and fully integrated with technology.</p>
  
  <p><b>Our Mission:</b> 
  <ul>
    <li>To provide an easy-to-use parking system for drivers.</li>
    <li>To enable parking operators to manage their spaces effectively.</li>
    <li>To implement smart technology for real-time updates on available slots.</li>
    <li>To promote efficient use of urban space and reduce congestion caused by parking.</li>
  </ul>
  </p>
  
  <p><b>Our Values:</b></p>
  <ul>
    <li><b>Innovation:</b> We continuously improve our system to adopt the latest technology.</li>
    <li><b>Reliability:</b> Users can trust our system to provide accurate, real-time information.</li>
    <li><b>User-Centric:</b> Our solutions are designed with drivers and operators in mind.</li>
    <li><b>Sustainability:</b> We aim to reduce the environmental impact of parking by reducing congestion and wasted fuel.</li>
  </ul>
  
  <p>At ParkSmart, we believe that parking should not be a hassle. We are committed to delivering a seamless, efficient, and intelligent parking experience for everyone.</p>
</div>
</div>

<div id="contact" class="container page">
  <h2>Contact Us</h2>
  <p>Email: parksmart@email.com</p>
  <p>Phone: +63 967 6659 297</p>
</div>

<footer>
  <p> 2026 ParkSmart</p>
</footer>

<script>
function showPage(pageId) {
  document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
  document.getElementById(pageId).classList.add('active');
}

let slots = [false, false, false];
let plateNumbers = ["", "", ""];
let currentAction = '';

function showInput(action) {
  currentAction = action;
  document.getElementById('inputBox').style.display = 'block';
  document.getElementById('slotInput').value = '';
  document.getElementById('plateInput').value = '';
  if(action === 'remove') {
    document.getElementById('plateInput').style.display = 'none';
  } else {
    document.getElementById('plateInput').style.display = 'inline';
  }
  document.getElementById('slotInput').focus();
}

// HANDLE ENTER
document.getElementById('slotInput').addEventListener('keydown', function(e){
  if(e.key === 'Enter') handleInput();
});
document.getElementById('plateInput').addEventListener('keydown', function(e){
  if(e.key === 'Enter') handleInput();
});

function handleInput() {
  let slot = parseInt(document.getElementById('slotInput').value) - 1;
  let plate = document.getElementById('plateInput').value.toUpperCase();

  if(slot < 0 || slot > 2) {
    alert('Invalid slot!');
    return;
  }

  if(currentAction === 'park') {
    if(slots[slot]) {
      alert('Slot occupied!');
      return;
    }
    if(!/^[A-Z]{3}[0-9]{3}$/.test(plate)) {
      alert('Invalid plate format!');
      return;
    }
    slots[slot] = true;
    plateNumbers[slot] = plate;
    alert('Vehicle parked in slot ' + (slot+1));
  } else if(currentAction === 'remove') {
    if(!slots[slot]) {
      alert('Slot empty!');
      return;
    }
    slots[slot] = false;
    plateNumbers[slot] = '';
    alert('Vehicle removed from slot ' + (slot+1));
  }

  document.getElementById('inputBox').style.display = 'none';
  viewSlots();
}

function viewSlots() {
  let output = document.getElementById('output');
  output.innerHTML = '';
  for(let i=0;i<3;i++){
    let div = document.createElement('div');
    div.className = slots[i] ? 'slot occupied' : 'slot empty';
    div.textContent = slots[i] ? 'Slot '+(i+1)+' | Plate: '+plateNumbers[i] : 'Slot '+(i+1)+' - Empty';
    output.appendChild(div);
  }
}
</script>

</body>
</html>
