# Marcos-e-Gabrielly.-
Nossos momentos ❤️
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <title>Para Você ❤️</title>
  <style>
    body {
      margin: 0;
      font-family: "Arial", sans-serif;
      background: linear-gradient(to bottom, #ffdde1, #ee9ca7);
      text-align: center;
      color: #fff;
      overflow-x: hidden;
    }

    header {
      padding: 40px 20px;
    }

    header h1 {
      font-size: 2.5em;
      animation: fadeIn 3s ease-in-out;
    }

    .music-button {
      background: #fff;
      color: #d63384;
      border: none;
      padding: 12px 20px;
      font-size: 1.2em;
      font-weight: bold;
      border-radius: 25px;
      cursor: pointer;
      margin: 15px auto;
      box-shadow: 0 4px 10px rgba(0,0,0,0.3);
      transition: transform 0.2s;
    }

    .music-button:hover {
      transform: scale(1.05);
    }

    .gallery {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 15px;
      margin: 20px;
    }

    .gallery img {
      width: 250px;
      height: auto;
      border-radius: 15px;
      box-shadow: 0 4px 10px rgba(0,0,0,0.3);
      transition: transform 0.3s;
    }

    .gallery img:hover {
      transform: scale(1.05);
    }

    .text-section {
      margin: 40px auto;
      max-width: 700px;
      padding: 20px;
      background: rgba(255,255,255,0.15);
      border-radius: 15px;
      box-shadow: 0 4px 15px rgba(0,0,0,0.2);
    }

    .text-section p {
      font-size: 1.2em;
      line-height: 1.5em;
    }

    footer {
      margin-top: 30px;
      padding: 20px;
      font-size: 0.9em;
      opacity: 0.8;
    }

    /* Animação */
    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(-20px); }
      to { opacity: 1; transform: translateY(0); }
    }
  </style>
</head>
<body>
  <header>
    <h1>💖 Para o Amor da Minha Vida 💖</h1>
    <button class="music-button" onclick="playMusic()">🎵 Tocar música</button>
  </header>

  <!-- Música -->
  <audio id="bg-music" loop>
    <source src="musica.mp3" type="audio/mpeg">
    Seu navegador não suporta áudio.
  </audio>

  <!-- Galeria de fotos -->
  <section class="gallery">
    <img src="foto1.jpg" alt="Nós dois">
    <img src="foto2.jpg" alt="Momentos especiais">
    <img src="foto3.jpg" alt="Amor verdadeiro">
    <img src="foto4.jpg" alt="Foto especial">
    <img src="foto5.jpg" alt="Nossa história">
    <img src="foto6.jpg" alt="Carinho">
    <img src="foto7.jpg" alt="Felicidade">
  </section>

  <!-- Texto -->
  <section class="text-section">
    <p>
      Desde que você entrou na minha vida, tudo ficou mais bonito.  
      Cada momento ao seu lado é único e especial.  
      Este site é apenas um pequeno presente para mostrar o quanto eu te amo. 💕  
    </p>
  </section>

  <footer>
    <p>Feito com amor por você 💌</p>
  </footer>

  <script>
    function playMusic() {
      const music = document.getElementById('bg-music');
      music.play();
    }
  </script>
</body>
</html>
