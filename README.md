
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>رسائل | RASAEL</title>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  background: #071c24;
  color: white;
  font-family: Arial, sans-serif;
}

.card {
  width: 90%;
  max-width: 400px;
  padding: 30px 24px;
  background: #10333b;
  border-radius: 18px;
  text-align: center;
  box-shadow: 0 8px 30px #0005;
}

h1 {
  color: #d4af37;
  font-size: 38px;
}

p {
  color: #cbd8d5;
}

input {
  width: 100%;
  padding: 15px;
  margin: 10px 0;
  border: 1px solid #52716e;
  border-radius: 9px;
  background: #071c24;
  color: white;
  font-size: 16px;
}

button {
  width: 100%;
  padding: 15px;
  margin-top: 15px;
  background: #087f68;
  color: white;
  border: none;
  border-radius: 9px;
  font-size: 17px;
  cursor: pointer;
}

#message {
  margin-top: 18px;
  overflow-wrap: anywhere;
}
</style>
</head>

<body>

<div class="card">

  <h1>رسائل</h1>

  <p>منصة التواصل الخاصة بك</p>

  <form id="loginForm">

    <input
      id="email"
      type="email"
      placeholder="البريد الإلكتروني"
      required
    >

    <input
      id="password"
      type="password"
      placeholder="كلمة المرور"
      required
    >

    <button type="submit">
      تسجيل الدخول
    </button>

  </form>

  <p id="message"></p>

</div>

<script type="module">

import { initializeApp }
from "https://www.gstatic.com/firebasejs/10.12.2/firebase-app.js";

import {
  getAuth,
  signInWithEmailAndPassword
}
from "https://www.gstatic.com/firebasejs/10.12.2/firebase-auth.js";

// Firebase Configuration
const firebaseConfig = {
// Import the functions you need from the SDKs you need
import { initializeApp } from "firebase/app";
import { getAnalytics } from "firebase/analytics";
// TODO: Add SDKs for Firebase products that you want to use
// https://firebase.google.com/docs/web/setup#available-libraries

// Your web app's Firebase configuration
// For Firebase JS SDK v7.20.0 and later, measurementId is optional
const firebaseConfig = {
  apiKey: "AIzaSyBy569z5FYYK9KO8ewlRnYuzwoqYEF8TRE",
  authDomain: "rasael-d9e34.firebaseapp.com",
  projectId: "rasael-d9e34",
  storageBucket: "rasael-d9e34.firebasestorage.app",
  messagingSenderId: "920571170441",
  appId: "1:920571170441:web:82f9d5c74b8d8396ae0058",
  measurementId: "G-LVS8L8MCWZ"
};

// Initialize Firebase
const app = initializeApp(firebaseConfig);
const analytics = getAnalytics(app);

};

// Initialize Firebase
const app = initializeApp(firebaseConfig);
const auth = getAuth(app);

// Login
const loginForm = document.getElementById("loginForm");

loginForm.addEventListener("submit", async (event) => {

  event.preventDefault();

  const email = document.getElementById("email").value.trim();
  const password = document.getElementById("password").value;
  const message = document.getElementById("message");

  message.textContent = "جاري تسجيل الدخول...";

  try {

    await signInWithEmailAndPassword(
      auth,
      email,
      password
    );

    message.textContent = "تم تسجيل الدخول بنجاح";

  } catch (error) {

    console.error(error);

    message.textContent =
      "فشل تسجيل الدخول: " + error.message;

  }

});

</script>

</body>
</html>
