Welcome to the Talvez- wiki!
<!DOCTYPE html>
<html lang="pt">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Página Pessoal</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 0;
            background-color: #f4f4f4;
            color: #333;
        }
        header {
            background-color: #4CAF50;
            color: white;
            padding: 1rem 0;
            text-align: center;
        }
        nav ul {
            list-style: none;
            padding: 0;
        }
        nav ul li {
            display: inline;
            margin: 0 10px;
        }
        nav ul li a {
            color: white;
            text-decoration: none;
        }
        .container {
            padding: 2rem;
        }
        .bio {
            margin-bottom: 2rem;
        }
        .gallery img {
            width: 30%;
            margin: 1%;
        }
        .social-links a {
            margin: 0 10px;
            text-decoration: none;
            color: #4CAF50;
        }
        .contact-form {
            background: white;
            padding: 2rem;
            border-radius: 5px;
            box-shadow: 0 0 10px rgba(0, 0, 0, 0.1);
        }
        .contact-form label {
            display: block;
            margin-bottom: .5rem;
        }
        .contact-form input, .contact-form textarea {
            width: 100%;
            padding: .5rem;
            margin-bottom: 1rem;
            border: 1px solid #ccc;
            border-radius: 5px;
        }
        .contact-form button {
            background-color: #4CAF50;
            color: white;
            border: none;
            padding: 1rem;
            border-radius: 5px;
            cursor: pointer;
        }
    </style>
</head>
<body>
    <header>
        <h1>Bem-vindo à Minha Página Pessoal</h1>
        <nav>
            <ul>
                <li><a href="#bio">Biografia</a></li>
                <li><a href="#gallery">Galeria</a></li>
                <li><a href="#contact">Contato</a></li>
            </ul>
        </nav>
    </header>
    <div class="container">
        <section id="bio" class="bio">
            <h2>Biografia</h2>
            <p>Olá! Eu sou [Seu Nome], um [Sua Profissão] apaixonado por [Seu Interesse]. Tenho [X] anos de experiência em [Seu Campo] e adoro [Hobbies ou Interesses].</p>
        </section>
        <section id="gallery" class="gallery">
            <h2>Galeria</h2>
            <img src="foto1.jpg" alt="Foto 1">
            <img src="foto2.jpg" alt="Foto 2">
            <img src="foto3.jpg" alt="Foto 3">
        </section>
        <section class="social-links">
            <h2>Redes Sociais</h2>
            <a href="https://www.facebook.com/seuusuario" target="_blank">Facebook</a>
            <a href="https://www.twitter.com/seuusuario" target="_blank">Twitter</a>
            <a href="https://www.linkedin.com/in/seuusuario" target="_blank">LinkedIn</a>
        </section>
        <section id="contact" class="contact-form">
            <h2>Contato</h2>
            <form>
                <label for="name">Nome</label>
                <input type="text" id="name" name="name" required>
                <label for="email">Email</label>
                <input type="email" id="email" name="email" required>
                <label for="message">Mensagem</label>
                <textarea id="message" name="message" rows="5" required></textarea>
                <button type="submit">Enviar</button>
            </form>
        </section>
    </div>
</body>
</html>
