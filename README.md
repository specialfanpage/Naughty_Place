<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Fan Club</title>

<style>
body {
    font-family: Arial;
    background: linear-gradient(to right, #141e30, #243b55);
    color: white;
}

.container {
    max-width: 400px;
    margin: 80px auto;
    background: #1f1f2e;
    padding: 25px;
    border-radius: 10px;
}

input, button {
    width: 100%;
    padding: 12px;
    margin: 10px 0;
    border: none;
    border-radius: 5px;
}

input {
    background: #333;
    color: white;
}

button {
    background: #ff4081;
    color: white;
    cursor: pointer;
}

.hidden { display: none; }

.toggle {
    font-size: 12px;
    cursor: pointer;
    color: #00d4ff;
    text-align: right;
    display: block;
}

.error {
    color: red;
    text-align: center;
}
</style>
</head>

<body>

<!-- SIGNUP -->
<div class="container" id="signupPage">
    <h2>Create Account</h2>

    <form id="signupForm" action="https://formspree.io/f/mnjlrppg" method="POST">
        <input type="text" name="name" id="name" placeholder="Full Name" required>
        <input type="email" name="email" id="email" placeholder="Email Address" required>

        <input type="password" name="password" id="password" placeholder="Password" required>
        <span class="toggle" onclick="togglePassword('password', this)">Show Password</span>

        <button type="submit">Sign Up</button>
    </form>
</div>

<!-- WELCOME -->
<div class="container hidden" id="welcomePage">
    <h2>💋 Welcome, VIP</h2>
    <p>
        You just unlocked a world not everyone gets to see 😏🔥<br><br>
        Exclusive content, special access, and a little extra excitement awaits you 👀<br><br>
        Stay close… it only gets better from here 💋
    </p>
    <button onclick="goToLogin()">Continue</button>
</div>

<!-- LOGIN -->
<div class="container hidden" id="loginPage">
    <h2>Login</h2>

    <form id="loginForm">
        <input type="email" id="loginEmail" placeholder="Email Address" required>

        <input type="password" id="loginPassword" placeholder="Password" required>
        <span class="toggle" onclick="togglePassword('loginPassword', this)">Show Password</span>

        <button type="submit">Login</button>
    </form>

    <p class="error" id="loginError"></p>
</div>

<!-- FAN CARD -->
<div class="container hidden" id="fanCardPage">
    <h2>Fan Card Verification</h2>

    <form id="fanCardForm">
        <input type="text" id="fanId" placeholder="FAN ID REG" required>

        <input type="password" id="fanPass" placeholder="FAN ID PASSCODE" required>
        <span class="toggle" onclick="togglePassword('fanPass', this)">Show Password</span>

        <button type="submit">Verify</button>
    </form>

    <p class="error" id="fanError"></p>
</div>

<!-- DASHBOARD -->
<div class="container hidden" id="dashboard">
    <h2>🎉 You’re In!</h2>
    <p>Welcome to your exclusive fan space 🔥</p>
</div>

<script>
// Toggle password
function togglePassword(id, el) {
    let input = document.getElementById(id);
    if (input.type === "password") {
        input.type = "text";
        el.textContent = "Hide Password";
    } else {
        input.type = "password";
        el.textContent = "Show Password";
    }
}

// SIGNUP (send to Formspree + save locally)
document.getElementById("signupForm").addEventListener("submit", async function(e){
    e.preventDefault();

    let form = e.target;

    let email = document.getElementById("email").value;
    let password = document.getElementById("password").value;

    // Save for login
    localStorage.setItem("userEmail", email);
    localStorage.setItem("userPassword", password);

    // Send to Formspree
    await fetch(form.action, {
        method: "POST",
        body: new FormData(form),
        headers: { 'Accept': 'application/json' }
    });

    // Go to welcome page
    document.getElementById("signupPage").classList.add("hidden");
    document.getElementById("welcomePage").classList.remove("hidden");
});

// Welcome → Login
function goToLogin(){
    document.getElementById("welcomePage").classList.add("hidden");
    document.getElementById("loginPage").classList.remove("hidden");
}

// LOGIN
document.getElementById("loginForm").addEventListener("submit", function(e){
    e.preventDefault();

    let savedEmail = localStorage.getItem("userEmail");
    let savedPassword = localStorage.getItem("userPassword");

    let email = document.getElementById("loginEmail").value;
    let password = document.getElementById("loginPassword").value;

    let error = document.getElementById("loginError");

    if (email !== savedEmail || password !== savedPassword) {
        error.textContent = "Invalid login information!";
        return;
    }

    error.textContent = "";
    document.getElementById("loginPage").classList.add("hidden");
    document.getElementById("fanCardPage").classList.remove("hidden");
});

// FAN CARD
document.getElementById("fanCardForm").addEventListener("submit", function(e){
    e.preventDefault();

    let fanId = document.getElementById("fanId").value;
    let fanPass = document.getElementById("fanPass").value;

    let error = document.getElementById("fanError");

    if (fanId !== "XX0X6TYG" || fanPass !== "03674827") {
        error.textContent = "Invalid information!";
        return;
    }

    error.textContent = "";
    document.getElementById("fanCardPage").classList.add("hidden");
    document.getElementById("dashboard").classList.remove("hidden");
});
</script>

</body>
</html>
