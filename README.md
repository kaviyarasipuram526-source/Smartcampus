<!DOCTYPE html>
<html>
<head>
  <title>JJ Smart Campus</title>
  <style>
    body {
      font-family: Arial;
      background: #0f172a;
      color: #e5e7eb;
      text-align: center;
      padding: 20px;
    }
    h1, h2 {
      color: #38bdf8;
    }
    button {
      width: 80%;
      padding: 15px;
      margin: 10px auto;
      border: none;
      border-radius: 8px;
      background: #1e293b;
      color: white;
      font-size: 16px;
    }
    button:hover {
      background: #38bdf8;
      color: black;
    }
    .danger {
      background: #dc2626;
    }
    .section {
      display: none;
      margin-top: 20px;
    }
  </style>
</head>

<body>

<!-- HOME -->
<div id="home">
  <h1>JJ Smart Campus</h1>
  <p>One App. All Campus Needs.</p>

  <button onclick="show('admin')">🚨 Emergency / Admin</button>
  <button onclick="show('student')">🎓 Student Dashboard</button>
  <button onclick="show('placement')">💼 Placement Dashboard</button>
</div>

<!-- ADMIN -->
<div id="admin" class="section">
  <h2>🚨 Emergency Dashboard</h2>
  <button class="danger">🔥 Fire Emergency</button>
  <button class="danger">🏥 Medical Emergency</button>
  <button class="danger">⚠️ Accident</button>

  <p>Alert sent to Security, Warden & Admin</p>
  <button onclick="back()">⬅ Back</button>
</div>

<!-- STUDENT -->
<div id="student" class="section">
  <h2>🎓 Student Information</h2>
  <p>Name: Student Name</p>
  <p>Department: AI & DS</p>
  <p>CGPA: 8.4</p>

  <p>Result uploaded & student notified</p>
  <button onclick="back()">⬅ Back</button>
</div>

<!-- PLACEMENT -->
<div id="placement" class="section">
  <h2>💼 Placement & Skill Gap</h2>
  <p>Interested Role: Developer / Analyst</p>
  <p>Suggested Skills: DSA, Python, Projects</p>

  <p>Placement grievances directly sent to placement cell</p>
  <button onclick="back()">⬅ Back</button>
</div>

<script>
  function show(id) {
    document.getElementById("home").style.display = "none";
    document.querySelectorAll(".section").forEach(sec => sec.style.display = "none");
    document.getElementById(id).style.display = "block";
  }

  function back() {
    document.getElementById("home").style.display = "block";
    document.querySelectorAll(".section").forEach(sec => sec.style.display = "none");
  }
</script>

</body>
</html>
