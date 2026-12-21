<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>SEHARA MD MINI</title>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  background: #080b12;
  color: white;
  font-family: Arial, sans-serif;
  text-align: center;
}

header {
  padding: 35px 15px;
  background: #111827;
  border-bottom: 2px solid #00e5ff;
}

h1 {
  color: #00e5ff;
  font-size: 27px;
}

.subtitle {
  color: #aaa;
}

.menu {
  max-width: 400px;
  margin: 30px auto;
  padding: 20px;
}

.menu button {
  display: block;
  width: 100%;
  margin: 13px 0;
  padding: 17px;
  background: #151d2c;
  color: white;
  border: 1px solid #00e5ff;
  border-radius: 12px;
  font-size: 16px;
}

.menu button:active {
  background: #007c91;
}

footer {
  color: #777;
  padding: 25px;
}
</style>
</head>

<body>

<header>
  <h1>SEHARA MD MINI</h1>
  <p class="subtitle">Welcome to My WhatsApp Bot</p>
</header>

<div class="menu">
  <h2>🤖 BOT MENU</h2>

  <button onclick="showMenu(1)">1. Bot Information</button>
  <button onclick="showMenu(2)">2. Owner Information</button>
  <button onclick="showMenu(3)">3. Bot Features</button>
  <button onclick="showMenu(4)">4. Contact Owner</button>
</div>

<footer>
  © 2026 SEHARA MD MINI
</footer>

<script>
function showMenu(number) {
  const messages = {
    1: "SEHARA MD MINI - WhatsApp Bot",
    2: "Owner: SEHARA",
    3: "More features coming soon!",
    4: "Contact the owner for more information."
  };

  alert(messages[number]);
}
</script>

</body>
</html>
