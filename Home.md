Welcome to the pagina-simples wiki!
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Página HTML Simples</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            line-height: 1.6;
            margin: 0;
            padding: 0;
            background-color: #f4f4f9;
        }
        header {
            background: #35424a;
            color: #ffffff;
            padding: 10px 20px;
            text-align: center;
        }
        nav {
            text-align: center;
            margin: 10px 0;
        }
        nav a {
            color: #35424a;
            text-decoration: none;
            margin: 0 15px;
        }
        nav a:hover {
            text-decoration: underline;
        }
        main {
            padding: 20px;
            text-align: center;
        }
        footer {
            background: #35424a;
            color: #ffffff;
            text-align: center;
            padding: 10px 0;
            position: fixed;
            bottom: 0;
            width: 100%;
        }
    </style>
</head>
<body>

    <header>
        <h1>Bem-vindo à Minha Página</h1>
    </header>

    <nav>
        <a href="#inicio">Início</a>
        <a href="#sobre">Sobre</a>
        <a href="#contato">Contato</a>
    </nav>

    <main>
        <h2>Início</h2>
        <p>Esta é uma página HTML simples criada para fins de demonstração.</p>
        <p>Você pode editar este arquivo e personalizá-lo como preferir.</p>

        <section id="sobre">
            <h2>Sobre</h2>
            <p>Este é um exemplo de seção "Sobre" onde você pode colocar informações adicionais.</p>
        </section>

        <section id="contato">
            <h2>Contato</h2>
            <p>Envie um e-mail para <a href="mailto:exemplo@dominio.com">exemplo@dominio.com</a> para entrar em contato.</p>
        </section>
    </main>

    <footer>
        <p>&copy; 2025 Minha Página Simples. Todos os direitos reservados.</p>
    </footer>

</body>
</html>
