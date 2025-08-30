# My-first
This is my first depository and in this repository I show show how I become start

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Open Something</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: 'Segoe UI', sans-serif;
      background: linear-gradient(135deg, #1e3c72, #2a5298);
      background-attachment: fixed;
      color: #fff;
      display: flex;
      flex-direction: column;
      align-items: center;
      padding: 50px 20px;
      min-height: 100vh;
      position: relative;
      overflow: hidden;
    }

    /* subtle background pattern with circles */
    body::before {
      content: "";
      position: absolute;
      top: 0; left: 0;
      width: 100%; height: 100%;
      background-image: radial-gradient(rgba(255,255,255,0.05) 1px, transparent 1px);
      background-size: 40px 40px;
      z-index: 0;
    }

    h1 {
      font-size: 2.5rem;
      font-weight: bold;
      margin-bottom: 40px;
      text-align: center;
      color: #f1f1f1;
      z-index: 1;
      text-shadow: 2px 2px 10px rgba(0,0,0,0.4);
    }

    .link-button {
      position: relative;
      display: inline-block;
      width: 80%;
      max-width: 320px;
      text-align: center;
      background: linear-gradient(90deg, #007bff, #0056b3);
      color: #fff;
      text-decoration: none;
      padding: 14px 24px;
      margin: 14px 0;
      border: 2px solid transparent;
      border-radius: 14px;
      font-size: 1.1rem;
      font-weight: 500;
      transition: all 0.3s ease;
      box-shadow: 0 6px 15px rgba(0, 0, 0, 0.2);
      z-index: 1;
      overflow: hidden;
    }

    .link-button:hover {
      background: #fff;
      color: #0056b3;
      border-color: #007bff;
      transform: translateY(-3px) scale(1.05);
      box-shadow: 0 8px 20px rgba(0,0,0,0.25);
    }

    .link-button:active {
      transform: scale(0.95);
      background: #0056b3;
      color: #fff;
    }
  </style>
</head>
<body>

  <h1>🌐 Open Something</h1>

  <a class="link-button" href="https://www.google.com" target="_blank">Google</a>
  <a class="link-button" href="https://www.facebook.com" target="_blank">Facebook 📚</a>
  <a class="link-button" href="https://www.linkedin.com" target="_blank">LinkedIn 🖇️</a>
  <a class="link-button" href="https://www.instagram.com" target="_blank">Instagram 📸</a>

</body>
</html>