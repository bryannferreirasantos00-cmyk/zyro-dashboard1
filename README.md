
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>ZYRO BOT | Dashboard</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      min-height: 100vh;
      background: #070d19;
      color: white;
      font-family: Arial, sans-serif;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 20px;
    }
    .login {
      width: 100%;
      max-width: 410px;
      background: #101b2d;
      border: 1px solid #1c3b60;
      border-radius: 18px;
      padding: 35px;
      box-shadow: 0 0 40px #0878ff20;
    }
    .logo {
      text-align: center;
      font-size: 30px;
      font-weight: bold;
      color: #48a5ff;
      margin-bottom: 10px;
    }
    .subtitle {
      text-align: center;
      color: #91a8c5;
      margin-bottom: 30px;
    }
    label { display: block; margin: 17px 0 8px; }
    input {
      width: 100%;
      padding: 14px;
      background: #091323;
      border: 1px solid #294568;
      border-radius: 9px;
      color: white;
      outline: none;
    }
    input:focus { border-color: #399cff; }
    button {
      width: 100%;
      padding: 14px;
      margin-top: 25px;
      background: #1685f8;
      border: 0;
      border-radius: 9px;
      color: white;
      font-weight: bold;
      cursor: pointer;
    }
    button:hover { background: #0869d0; }
    .footer {
      color: #7187a4;
      text-align: center;
      margin-top: 22px;
      font-size: 12px;
    }
  </style>
</head>
<body>
  <div class="login">
    <div class="logo">ZYRO BOT</div>
    <p class="subtitle">Painel de controle oficial</p>

    <form id="loginForm">
      <label for="email">E-mail</label>
      <input id="email" type="email" placeholder="Seu e-mail" required>

      <label for="password">Senha</label>
      <input id="password" type="password" placeholder="Sua senha" required>

      <button type="submit">ENTRAR NO PAINEL</button>
    </form>

    <p class="footer">ZYRO BOT © 2026 · Todos os direitos reservados</p>
  </div>

  <script>
    document.getElementById("loginForm").addEventListener("submit", function(e) {
      e.preventDefault();
      alert("A tela está pronta! O sistema de login será conectado na próxima etapa.");
    });
  </script>
</body>
</html>
