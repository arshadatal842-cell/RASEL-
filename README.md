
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
  font-family: Tahoma, Arial, sans-serif;
  background: #10251e;
  color: white;
}

header {
  background: #183c2e;
  padding: 22px;
  text-align: center;
  border-bottom: 2px solid #c6a45b;
}

header h1 {
  color: #e5c477;
  margin: 0;
  font-size: 32px;
}

header p {
  color: #d6e4dc;
}

.container {
  max-width: 500px;
  margin: 35px auto;
  padding: 22px;
}

.card {
  background: #1b382d;
  border: 1px solid #456c56;
  border-radius: 15px;
  padding: 22px;
  box-shadow: 0 5px 20px #0005;
}

h2 {
  text-align: center;
  color: #e5c477;
}

input, textarea {
  display: block;
  width: 100%;
  padding: 13px;
  margin: 12px 0;
  border: 1px solid #668575;
  border-radius: 8px;
  background: #10251e;
  color: white;
  font-size: 16px;
}

button {
  width: 100%;
  padding: 13px;
  margin-top: 10px;
  border: none;
  border-radius: 8px;
  background: #c6a45b;
  color: #10251e;
  font-weight: bold;
  font-size: 16px;
  cursor: pointer;
}

button:hover {
  background: #e5c477;
}

.secondary {
  background: #315b46;
  color: white;
}

.hidden {
  display: none;
}

#status {
  text-align: center;
  color: #e5c477;
  margin-top: 15px;
}

.message {
  background: #294a3b;
  border-radius: 8px;
  padding: 12px;
  margin: 10px 0;
  overflow-wrap: anywhere;
}

footer {
  text-align: center;
  color: #a9bdb1;
  padding: 25px;
}
</style>
</head>

<body>

<header>
  <h1>رسائل</h1>
  <p>منصة التواصل والمراسلة RASAEL</p>
</header>

<div class="container">

  <section class="card" id="auth">
    <h2>مرحباً بك في رسائل</h2>

    <input id="email" type="email"
      placeholder="البريد الإلكتروني">

    <input id="password" type="password"
      placeholder="كلمة المرور">

    <button id="registerBtn">إنشاء حساب جديد</button>

    <button id="loginBtn" class="secondary">
      تسجيل الدخول
    </button>

    <p id="status"></p>
  </section>

  <section class="card hidden" id="app">
    <h2>حسابك الشخصي</h2>
    <p id="welcome"></p>

    <h3>إرسال رسالة جديدة</h3>

    <input id="recipient" type="email"
      placeholder="بريد المستلم الإلكتروني">

    <textarea id="messageText"
      placeholder="اكتب رسالتك هنا"></textarea>

    <button id="sendBtn">إرسال الرسالة</button>

    <h3>الرسائل الواردة</h3>
    <div id="inbox">جاري تحميل الرسائل...</div>

    <button id="logoutBtn" class="secondary">
      تسجيل الخروج
    </button>

    <p id="appStatus"></p>
  </section>

</div>

<footer>
  RASAEL © 2026
</footer>

<script type="module">
import { initializeApp }
from "https://www.gstatic.com/firebasejs/10.14.1/firebase-app.js";

import {
  getAuth,
  createUserWithEmailAndPassword,
  signInWithEmailAndPassword,
  onAuthStateChanged,
  signOut
} from "https://www.gstatic.com/firebasejs/10.14.1/firebase-auth.js";

import {
  getFirestore,
  collection,
  addDoc,
  query,
  where,
  onSnapshot,
  serverTimestamp
} from "https://www.gstatic.com/firebasejs/10.14.1/firebase-firestore.js";

// ضع معلومات Firebase الخاصة بمشروعك هنا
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

const firebaseApp = initializeApp(firebaseConfig);
const auth = getAuth(firebaseApp);
const db = getFirestore(firebaseApp);

const $ = id => document.getElementById(id);

function status(message) {
  $("status").textContent = message;
}

function appStatus(message) {
  $("appStatus").textContent = message;
}

// إنشاء حساب
$("registerBtn").addEventListener("click", async () => {
  const email = $("email").value.trim();
  const password = $("password").value;

  if (!email || password.length < 6) {
    status("أدخل البريد الإلكتروني وكلمة مرور من 6 أحرف على الأقل");
    return;
  }

  try {
    await createUserWithEmailAndPassword(auth, email, password);
    status("تم إنشاء الحساب بنجاح");
  } catch (error) {
    status("خطأ: " + error.message);
  }
});

// تسجيل الدخول
$("loginBtn").addEventListener("click", async () => {
  const email = $("email").value.trim();
  const password = $("password").value;

  try {
    await signInWithEmailAndPassword(auth, email, password);
  } catch (error) {
    status("خطأ في تسجيل الدخول: " + error.message);
  }
});

// مراقبة حالة الحساب
let stopInbox = null;

onAuthStateChanged(auth, user => {
  if (stopInbox) {
    stopInbox();
    stopInbox = null;
  }

  if (user) {
    $("auth").classList.add("hidden");
    $("app").classList.remove("hidden");
    $("welcome").textContent = "مرحباً: " + user.email;

    loadInbox(user);
  } else {
    $("auth").classList.remove("hidden");
    $("app").classList.add("hidden");
  }
});

// تحميل الرسائل الواردة
function loadInbox(user) {
  const q = query(
    collection(db, "messages"),
    where("to", "==", user.email.toLowerCase())
  );

  stopInbox = onSnapshot(q, snapshot => {
    $("inbox").innerHTML = "";

    if (snapshot.empty) {
      $("inbox").textContent = "لا توجد رسائل حتى الآن";
      return;
    }

    snapshot.forEach(doc => {
      const data = doc.data();

      const item = document.createElement("div");
      item.className = "message";

      const sender = document.createElement("strong");
      sender.textContent = "من: " + data.from;

      const content = document.createElement("p");
      content.textContent = data.text;

      item.appendChild(sender);
      item.appendChild(content);

      $("inbox").appendChild(item);
    });
  }, error => {
    $("inbox").textContent = "تعذر تحميل الرسائل: " + error.message;
  });
}

// إرسال رسالة
$("sendBtn").addEventListener("click", async () => {
  const user = auth.currentUser;
  const recipient = $("recipient").value.trim().toLowerCase();
  const message = $("messageText").value.trim();

  if (!user) return;

  if (!recipient || !message) {
    appStatus("أدخل بريد المستلم ونص الرسالة");
    return;
  }

  try {
    await addDoc(collection(db, "messages"), {
      from: user.email.toLowerCase(),
      to: recipient,
      text: message,
      createdAt: serverTimestamp()
    });

    $("messageText").value = "";
    appStatus("تم إرسال الرسالة بنجاح");
  } catch (error) {
    appStatus("تعذر الإرسال: " + error.message);
  }
});

// تسجيل الخروج
$("logoutBtn").addEventListener("click", async () => {
  try {
    await signOut(auth);
    status("تم تسجيل الخروج");
  } catch (error) {
    appStatus(error.message);
  }
});
</script>

</body>
</html>
