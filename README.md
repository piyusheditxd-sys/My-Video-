<!DOCTYPE html>
<html>
<head>
  <title>Locked Video</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <style>
    body {
      background: black;
      color: white;
      text-align: center;
      font-family: Arial, sans-serif;
      padding-top: 80px;
    }
    input, button {
      padding: 10px;
      font-size: 16px;
      margin-top: 10px;
      border-radius: 5px;
      border: none;
    }
    button {
      background: #00ff9d;
      cursor: pointer;
    }
    video {
      margin-top: 20px;
      width: 90%;
      max-width: 350px;
    }
  </style>
</head>
<body>

<h2>🔐 Enter Password</h2>

<input type="password" id="pass" placeholder="Enter password">
<br>
<button onclick="unlock()">Unlock</button>

<p id="msg"></p>

<video id="video" controls style="display:none;">
  <source src="VID-20251111-WA0012.mp4" type="video/mp4">
</video>

<script>
function unlock() {
  var userPass = document.getElementById("pass").value;

  var correctPassword = "1234";   // 👈 yaha apna password change kar sakte ho

  if (userPass === correctPassword) {
    document.getElementById("video").style.display = "block";
    document.getElementById("msg").innerHTML = "✅ Access Granted";
  } else {
    document.getElementById("msg").innerHTML = "❌ Wrong Password";
  }
}
</script>

</body>
</html>
