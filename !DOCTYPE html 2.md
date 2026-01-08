<!DOCTYPE html>  
<html lang="en">  
<head>  
  <meta charset="UTF-8">  
  <title>Big Majestic One Arda - MEME EDITION</title>  
  <style>  
    body {  
      margin: 0;  
      background: black;  
      color: gold;  
      font-family: Impact, Arial, sans-serif;  
      display: flex;  
      flex-wrap: wrap;  
      justify-content: center;  
    }  
  
    .text {  
      width: 300px;  
      height: 150px;  
      display: flex;  
      align-items: center;  
      justify-content: center;  
      font-size: 24px;  
      text-align: center;  
      border: 2px solid gold;  
      margin: 5px;  
      background: #111;  
    }  
  
    .meme {  
      width: 300px;  
      height: 150px;  
      margin: 5px;  
      object-fit: cover;  
      border: 2px solid gold;  
    }  
  
    @keyframes glow {  
      0% { text-shadow: 0 0 5px gold; }  
      50% { text-shadow: 0 0 15px orange, 0 0 30px gold; }  
      100% { text-shadow: 0 0 5px gold; }  
    }  
  
    .text {  
      animation: glow 2s infinite alternate;  
    }  
  </style>  
</head>  
<body>  
  
<script>  
  const memes = [  
    "https://i.imgflip.com/4/3vzej.jpg",  
    "https://i.imgflip.com/30b1gx.jpg",  
    "https://i.imgflip.com/1otk96.jpg",  
    "https://i.imgflip.com/26am.jpg",  
    "https://i.imgflip.com/1bij.jpg"  
  ];  
  
  // repeat text blocks  
  for (let i = 0; i < 20; i++) {  
    document.write('<div class="text">BIG MAJESTIC ONE ARDA</div>');  
  }  
  
  // add meme images  
  for (let i = 0; i < 20; i++) {  
    const memeUrl = memes[Math.floor(Math.random() * memes.length)];  
    document.write('<img class="meme" src="' + memeUrl + '" />');  
  }  
</script>  
  
</body>  
</html>  
