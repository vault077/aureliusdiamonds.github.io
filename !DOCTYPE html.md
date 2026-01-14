<!DOCTYPE html>  
<html lang="en">  
<head>  
<meta charset="UTF-8">  
<title>Aurelius Diamonds | Private Vault</title>  
<meta name="viewport" content="width=device-width, initial-scale=1.0">  
<style>  
body {  
    background: #0b0b0b;  
    color: #eaeaea;  
    font-family: Arial, sans-serif;  
    display: flex;  
    justify-content: center;  
    align-items: center;  
    height: 100vh;  
}  
  
.vault-box {  
    background: #111;  
    padding: 50px;  
    border: 1px solid #222;  
    width: 100%;  
    max-width: 420px;  
    text-align: center;  
}  
  
h1 {  
    color: #d4af37;  
    margin-bottom: 20px;  
}  
  
input {  
    width: 100%;  
    padding: 14px;  
    margin: 15px 0;  
    background: #000;  
    border: 1px solid #333;  
    color: #fff;  
}  
  
button {  
    background: #d4af37;  
    border: none;  
    padding: 14px;  
    width: 100%;  
    font-weight: bold;  
    cursor: pointer;  
}  
  
.note {  
    font-size: 12px;  
    color: #777;  
    margin-top: 15px;  
}  
</style>  
</head>  
<body>  
  
<div class="vault-box">  
    <h1>Private Vault Access</h1>  
    <p>Authorized investors only</p>  
  
    <input type="password" id="password" placeholder="Vault Access Code">  
    <button onclick="unlock()">Enter Vault</button>  
  
    <div class="note">Unauthorized access is prohibited.</div>  
</div>  
  
<script>  
function unlock() {  
    const password = document.getElementById("password").value;  
    if (password === "AURELIUS2026") {  
        window.location.href = "index.html";  
    } else {  
        alert("Invalid access code");  
    }  
}  
</script>  
  
</body>  
- [ ] </html>  
