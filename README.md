<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Autorizando Sincronizador...</title>
    <script>
        // 1. Atrapa el código que envía Mercado Libre en la URL
        const params = new URLSearchParams(window.location.search);
        const code = params.get('code');
        
        if (code) {
            // 2. Redirige automáticamente al script local de Python de tu cliente
            window.location.href = "http://localhost:8000/?code=" + code;
        } else {
            document.write("<h3 style='color:red;'>Error: Mercado Libre no envió el código.</h3>");
        }
    </script>
</head>
<body style="font-family: Arial; text-align: center; margin-top: 50px;">
    <h2>🔄 Conectando con tu aplicación...</h2>
    <p>Por favor esperá un segundo, serás redirigido automáticamente.</p>
</body>
</html>
