<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <title>Gerador de Código Aleatório</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #0f172a;
      color: #fff;
      text-align: center;
      padding: 50px;
    }

    .box {
      background: #1e293b;
      padding: 30px;
      border-radius: 15px;
      display: inline-block;
      box-shadow: 0 0 20px rgba(0,0,0,0.5);
    }

    button {
      padding: 10px 20px;
      border: none;
      border-radius: 8px;
      background: #38bdf8;
      color: #000;
      font-weight: bold;
      cursor: pointer;
      margin-top: 20px;
    }

    button:hover {
      background: #0ea5e9;
    }

    #codigo {
      font-size: 24px;
      margin-top: 20px;
      color: #22c55e;
      word-break: break-all;
    }
  </style>
</head>
<body>

  <div class="box">
    <h1>Gerador de Código</h1>
    <button onclick="gerarCodigo()">Gerar Código</button>
    <div id="codigo">---</div>
  </div>

  <script>
    function gerarCodigo() {
      const caracteres = "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789";
      let codigo = "";

      for (let i = 0; i < 12; i++) {
        codigo += caracteres.charAt(Math.floor(Math.random() * caracteres.length));
      }

      document.getElementById("codigo").innerText = codigo;
    }
  </script>

</body>
</html>
