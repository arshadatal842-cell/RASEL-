<!DOCTYPE html>
<html lang="ps" dir="rtl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>RASEL - رسائل</title>
  <style>
    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background: #eef2f7;
      color: #172033;
    }
    header {
      background: #173b67;
      color: white;
      padding: 20px;
      text-align: center;
      font-size: 25px;
      font-weight: bold;
    }
    .container {
      max-width: 600px;
      margin: 25px auto;
      padding: 15px;
    }
    .card {
      background: white;
      padding: 22px;
      border-radius: 15px;
      box-shadow: 0 4px 15px #0001;
      margin-bottom: 18px;
    }
    h2 { text-align: center; color: #173b67; }
    input, textarea, button {
      width: 100%;
      padding: 13px;
      margin: 8px 0;
      border-radius: 8px;
      font-size: 16px;
    }
    input, textarea { border: 1px solid #ccd4df; }
    textarea { min-height: 110px; resize: vertical; }
    button {
      border: 0;
      background: #1769aa;
      color: white;
      cursor: pointer;
    }
    button:disabled { opacity: .6; cursor: wait; }
    .secondary { background: #526579; }
    .hidden { display: none; }
    .message {
      background: #f0f5fa;
      padding: 12px;
      border-radius: 9px;
      margin: 10px 0;
      overflow-wrap: anywhere;
    }
    #status, #appStatus, #startupError {
      text-align: center;
      color: #b42318;
      overflow-wrap: anywhere;
    }
    #startupError { padding: 10px; }
  </style>
</head>
<body>
  <header>رسائل RASEL</header>

  <div class="container">
    <p id="startupError" role="alert"></p>

    <section id="auth" class="card">
      <h2>حساب ته ننوتل</h2>
      <input id="email" type="email" autocomplete="email" placeholder="برېښنالیک">
      <input id="password" type="password" autocomplete="current-password" placeholder="پټ نوم">
      <button id="registerBtn" type="button">نوی حساب جوړول</button>
      <button id="loginBtn" type="button">تسجيل الدخول</button>
      <p id="status" role="status"></p>
    </section>

    <section id="app" class="hidden">
      <div class="card">
        <h2 id="welcome">ښه راغلاست</h2>
        <input id="recipient" type="email" placeholder="د ترلاسه کوونکي برېښنالیک">
        <textarea id="messageText" maxlength="4000" placeholder="خپل پیغام ولیکئ"></textarea>
        <button id="sendBtn" type="button">پیغام لېږل</button>
        <p id="appStatus" role="status"></p>
      </div>

      <div class="card">
        <h2>ترلاسه شوي پیغامونه</h2>
        <div id="inbox">پیغامونه لوډ کېږي...</div>
      </div>

      <button id="logoutBtn" class="secondary" type="button">وتل</button>
    </section>
  </div>

  <script type="module">
    import { initializeApp } from "https://www.gstatic.com/firebasejs/10.14.1/firebase-app.js";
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

    /*
      IMPORTANT:
      Replace the placeholder values below with the exact values from
      Firebase Console > Project settings > Your apps > SDK setup > Config.
      Do not add import statements inside this object.
    */
   const firebaseConfig = {
  apiKey: "AIzaSyBy569z5FYYK9KO8ewlRnYuzwoqYEF8TRE",
  authDomain: "rasael-d9e34.firebaseapp.com",
  projectId: "rasael-d9e34",
  storageBucket: "rasael-d9e34.firebasestorage.app",
  messagingSenderId: "920571170441",
  appId: "1:920571170441:web:82f9d5c74b8d8396ae0058"
};


    const $ = (id) => document.getElementById(id);
    const showStartupError = (message) => {
      $("startupError").textContent = message;
    };

    let auth;
    let db;
    let unsubscribeMessages = null;
    let busy = false;

    function setBusy(value) {
      busy = value;
      ["registerBtn", "loginBtn", "sendBtn", "logoutBtn"].forEach((id) => {
        const button = $(id);
        if (button) button.disabled = value;
      });
    }

    function readableError(error) {
      const code = error?.code || "";
      const messages = {
        "auth/email-already-in-use": "دا برېښنالیک مخکې حساب لري. Login وکاروئ.",
        "auth/invalid-email": "برېښنالیک سم نه دی.",
        "auth/weak-password": "پټ نوم ډېر لنډ دی. لږ تر لږه ۶ توري وکاروئ.",
        "auth/invalid-credential": "برېښنالیک یا پټ نوم ناسم دی.",
        "auth/user-not-found": "دا حساب ونه موندل شو.",
        "auth/wrong-password": "پټ نوم ناسم دی.",
        "auth/too-many-requests": "ډېرې هڅې شوې دي. لږ وروسته بیا هڅه وکړئ.",
        "permission-denied": "د Firestore اجازه نشته. د Firebase Rules برخه باید برابره شي.",
        "unavailable": "له Firebase سره اړیکه نشته. انټرنېټ وګورئ."
      };
      return messages[code] || error?.message || "ناپېژندل شوې تېروتنه رامنځته شوه.";
    }

    function normalizeEmail(value) {
      return value.trim().toLowerCase();
    }

    try {
      const requiredConfig = [
        firebaseConfig.apiKey,
        firebaseConfig.authDomain,
        firebaseConfig.projectId,
        firebaseConfig.storageBucket,
        firebaseConfig.messagingSenderId,
        firebaseConfig.appId
      ];

      if (requiredConfig.some((value) => !value || value.startsWith("PASTE_"))) {
        throw new Error("د Firebase Config ځینې ارزښتونه لا نه دي ځای پر ځای شوي.");
      }

      const firebaseApp = initializeApp(firebaseConfig);
      auth = getAuth(firebaseApp);
      db = getFirestore(firebaseApp);
    } catch (error) {
      showStartupError("د پروګرام د پیل ستونزه: " + readableError(error));
      throw error;
    }

    $("registerBtn").addEventListener("click", async () => {
      if (busy) return;
      const email = normalizeEmail($("email").value);
      const password = $("password").value;
      $("status").textContent = "";

      if (!email || !password) {
        $("status").textContent = "برېښنالیک او پټ نوم ولیکئ.";
        return;
      }

      setBusy(true);
      try {
        await createUserWithEmailAndPassword(auth, email, password);
        $("status").textContent = "حساب جوړ شو.";
      } catch (error) {
        $("status").textContent = readableError(error);
      } finally {
        setBusy(false);
      }
    });

    $("loginBtn").addEventListener("click", async () => {
      if (busy) return;
      const email = normalizeEmail($("email").value);
      const password = $("password").value;
      $("status").textContent = "";

      if (!email || !password) {
        $("status").textContent = "برېښنالیک او پټ نوم ولیکئ.";
        return;
      }

      setBusy(true);
      try {
        await signInWithEmailAndPassword(auth, email, password);
        $("status").textContent = "";
      } catch (error) {
        $("status").textContent = readableError(error);
      } finally {
        setBusy(false);
      }
    });

    function loadMessages(user) {
      if (unsubscribeMessages) {
        unsubscribeMessages();
        unsubscribeMessages = null;
      }

      $("inbox").textContent = "پیغامونه لوډ کېږي...";
      $("appStatus").textContent = "";

      const inboxQuery = query(
        collection(db, "messages"),
        where("to", "==", normalizeEmail(user.email))
      );

      unsubscribeMessages = onSnapshot(
        inboxQuery,
        (snapshot) => {
          $("inbox").replaceChildren();

          if (snapshot.empty) {
            $("inbox").textContent = "تر اوسه پیغام نشته.";
            return;
          }

          snapshot.forEach((messageDoc) => {
            const data = messageDoc.data();
            const wrapper = document.createElement("div");
            wrapper.className = "message";

            const sender = document.createElement("strong");
            sender.textContent = "لېږونکی: " + (data.from || "ناڅرګند");

            const content = document.createElement("p");
            content.textContent = data.text || "";

            wrapper.append(sender, content);
            $("inbox").appendChild(wrapper);
          });
        },
        (error) => {
          $("appStatus").textContent = readableError(error);
        }
      );
    }

    onAuthStateChanged(auth, (user) => {
      if (user) {
        $("auth").classList.add("hidden");
        $("app").classList.remove("hidden");
        $("welcome").textContent = "ښه راغلاست: " + user.email;
        loadMessages(user);
      } else {
        $("auth").classList.remove("hidden");
        $("app").classList.add("hidden");
        $("inbox").textContent = "";
        if (unsubscribeMessages) {
          unsubscribeMessages();
          unsubscribeMessages = null;
        }
      }
    });

    $("sendBtn").addEventListener("click", async () => {
      if (busy) return;

      const currentUser = auth.currentUser;
      const to = normalizeEmail($("recipient").value);
      const message = $("messageText").value.trim();

      if (!currentUser) {
        $("appStatus").textContent = "لومړی خپل حساب ته ننوځئ.";
        return;
      }
      if (!to || !message) {
        $("appStatus").textContent = "د ترلاسه کوونکي برېښنالیک او پیغام ولیکئ.";
        return;
      }
      if (message.length > 4000) {
        $("appStatus").textContent = "پیغام باید تر ۴۰۰۰ تورو زیات نه وي.";
        return;
      }

      setBusy(true);
      $("appStatus").textContent = "پیغام لېږل کېږي...";
      try {
        await addDoc(collection(db, "messages"), {
          from: normalizeEmail(currentUser.email),
          to,
          text: message,
          createdAt: serverTimestamp()
        });

        $("messageText").value = "";
        $("recipient").value = "";
        $("appStatus").textContent = "پیغام ولېږل شو.";
        } catch (error) {
        $("appStatus").textContent = readableError(error);
      } finally {
        setBusy(false);
      }
    });

    $("logoutBtn").addEventListener("click", async () => {
      if (busy) return;
      setBusy(true);
      try {
        if (unsubscribeMessages) {
          unsubscribeMessages();
          unsubscribeMessages = null;
        }
        await signOut(auth);
      } catch (error) {
        $("appStatus").textContent = readableError(error);
      } finally {
        setBusy(false);
      }
    });
  </script>
</body>
</html>
