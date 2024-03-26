<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Login</title>
<style>
    body {
        font-family: Arial, sans-serif;
        background-color: #f4f4f4;
    }
    .login-box {
        width: 300px;
        margin: 150px auto;
        padding: 20px;
        background: #fff;
        border-radius: 5px;
        box-shadow: 0 0 10px rgba(0,0,0,0.1);
    }
    .login-box h2 {
        text-align: center;
        margin-bottom: 20px;
    }
    .login-box input[type="text"],
    .login-box input[type="password"] {
        width: 100%;
        padding: 10px;
        margin-bottom: 15px;
        border: 1px solid #ccc;
        border-radius: 3px;
    }
    .login-box input[type="submit"] {
        width: 100%;
        padding: 10px;
        background: #007bff;
        border: none;
        border-radius: 3px;
        color: #fff;
        cursor: pointer;
    }
    .login-box input[type="submit"]:hover {
        background: #0056b3;
    }
</style>
</head>
<body>

<div class="login-box">
    <h2>Login</h2>
    <form id="loginForm">
        <input type="text" id="username" placeholder="Usuário" required>
        <input type="password" id="password" placeholder="Senha" required>
        <input type="submit" value="Entrar">
    </form>
</div>

<script>
    document.getElementById("loginForm").addEventListener("submit", function(event) {
        event.preventDefault(); // Prevent the form from submitting

        var username = document.getElementById("username").value;
        var password = document.getElementById("password").value;

        if (username === 'admin' && password === 'formetais12345') {
            window.location.href = "pagina-secreta.html";
        } else {
            alert("Usuário ou senha incorretos. Por favor, tente novamente.");
        }
    });
</script>

</body>
</html>