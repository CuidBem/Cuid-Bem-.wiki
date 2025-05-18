* 
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Cuid'Bem - Conectando Cuidadores e Famílias</title>
  <style>
    body {
      margin: 0;
      font-family: "Segoe UI", sans-serif;
      background-color: #f2fef4;
      color: #333;
    }

    header {
      background-color: #2e7d32;
      color: white;
      text-align: center;
      padding: 20px;
    }

    header img {
      max-height: 60px;
    }

    .hero {
      display: flex;
      flex-direction: column;
      align-items: center;
      text-align: center;
      padding: 40px 20px;
      background: linear-gradient(to bottom, #a5d6a7, #f2fef4);
    }

    .hero h1 {
      font-size: 2em;
      color: #2e7d32;
      margin-bottom: 10px;
    }

    .hero p {
      font-size: 1.1em;
      max-width: 600px;
    }

    .btn {
      background-color: #2e7d32;
      color: white;
      padding: 12px 24px;
      margin: 20px 10px;
      border: none;
      border-radius: 25px;
      cursor: pointer;
      font-size: 1em;
      transition: background 0.3s ease;
    }

    .btn:hover {
      background-color: #1b5e20;
    }

    .buttons {
      margin-top: 30px;
    }

    footer {
      background-color: #e8f5e9;
      text-align: center;
      padding: 20px;
      font-size: 0.9em;
      color: #555;
    }
  </style>
</head>
<body>
  <header>
    <img src="logo-cuidbem.png" alt="Logo Cuid'Bem" />
  </header>

  <section class="hero">
    <h1>Cuidar é um ato de amor 💚</h1>
    <p>O Cuid'Bem conecta famílias a cuidadores dedicados, prontos para oferecer o melhor cuidado aos idosos com respeito, carinho e profissionalismo.</p>
    
    <div class="buttons">
      <button class="btn" onclick="alert('Cadastro do Cliente')">Sou Cliente</button>
      <button class="btn" onclick="alert('Cadastro do Cuidador')">Sou Cuidador</button>
    </div>
  </section>

  <footer>
    &copy; 2025 Cuid'Bem. Todos os direitos reservados.
  </footer>
</body>
</html>
