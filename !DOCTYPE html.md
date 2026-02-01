<!DOCTYPE html>  
<html lang="en">  
<head>  
  <meta charset="UTF-8">  
  <meta name="viewport" content="width=device-width, initial-scale=1.0">  
  <title>Be My Valentine</title>  
  <style>  
    body {  
      font-family: 'Arial', sans-serif;  
      text-align: center;  
      background: pink;  
      color: white;  
      padding-top: 50px;  
    }  
  
    h1 {  
      font-size: 2.5em;  
      margin-bottom: 40px;  
      text-shadow: 2px 2px red;  
    }  
  
    .yes-button, .no-button {  
      padding: 15px 30px;  
      font-size: 20px;  
      margin: 15px;  
      border: none;  
      border-radius: 10px;  
      cursor: pointer;  
      transition: all 0.3s ease;  
    }  
  
    .yes-button { background-color: #e91e63; color: white; }  
    .no-button { background-color: #f44336; color: white; }  
  
    .no-button:hover {  
      transform: translateX(50px) rotate(-10deg);  
    }  
  </style>  
</head>  
<body>  
  <h1>💖 Will You Be My Valentine? 💖</h1>  
  
  <button class="yes-button" onclick="handleYesClick()">Yes 💌</button>  
  <button class="no-button" onclick="handleNoClick()">No 😢</button>  
  
  <script>  
    let messageIndex = 0;  
    const messages = [  
      "Oh come on 😢",  
      "Really? 😔",  
      "Don't be shy! 😘",  
      "Last chance! ❤️"  
    ];  
  
    function handleNoClick() {  
      const noButton = document.querySelector('.no-button');  
      const yesButton = document.querySelector('.yes-button');  
  
      // Change No button text  
      noButton.textContent = messages[messageIndex];  
      messageIndex = (messageIndex + 1) % messages.length;  
  
      // Make Yes button grow  
      const currentSize = parseFloat(  
        window.getComputedStyle(yesButton).fontSize  
      );  
      yesButton.style.fontSize = `${currentSize * 1.2}px`;  
    }  
  
    function handleYesClick() {  
      alert("Yay! 💖 You made my day! 🥰");  
      window.location.href = "https://pr67473-hash.github.io/valentine/special.html";   
      // optional: create a fun special page or keep the same page  
    }  
  </script>  
</body>  
</html>  
- [ ]   
