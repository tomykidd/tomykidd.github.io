
 <!doctype html>
<html lang="es">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Autorizando Sincronizador...</title>
</head>
<body style="font-family: Arial, sans-serif; text-align: center; margin-top: 48px;">
  <h3>Conectando con tu aplicacion...</h3>
  <p>Por favor espera un segundo, seras redirigido automaticamente.</p>

  <script>
    const params = new URLSearchParams(window.location.search);
    const code = params.get("code");
    const state = params.get("state") || "";

    if (code) {
      const localUrl = new URL("http://localhost:8000/");
      localUrl.searchParams.set("code", code);
      if (state) {
        localUrl.searchParams.set("state", state);
      }
      window.location.href = localUrl.toString();
    } else {
      document.body.innerHTML = "<h3 style='color:red;'>Error: Mercado Libre no envio el codigo.</h3>";
    }
  </script>
</body>
</html>
