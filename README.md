<!DOCTYPE html>
<html lang="pt-br">

<head>
    <meta charset="UTF-8">
    <title>ParadiseTur</title>

    <link rel="stylesheet" href="style.css">
</head>

<body>


    <header>

        <h1>ParadiseTur</h1>

        <input type="text" placeholder="Pesquisar viagens">

        <nav>
            <a href="">Início</a>                              
            <a href="">Viagens</a>
            <a href="">Contato</a>
        </nav>

    </header>


    <section class="banner">

        <h2>Viaje pelo mundo</h2>

        <p>Escolha seu próximo destino.</p>

    </section>

   




    <section class="cards">

        <div class="card">

            <img src="https://images.unsplash.com/photo-1507525428034-b723cf961d3e">

            <h3>Maldivas</h3>

            <p>R$ 8.500</p>

            <button>Entrar em contato</button>

        </div>

        <div class="card">

            <img src="https://images.unsplash.com/photo-1499856871958-5b9627545d1a">

            <h3>Caribe</h3>

            <p>R$ 6.800</p>

            <button>Entrar em contato</button>

        </div>

        <div class="card">

            <img src="https://images.unsplash.com/photo-1506744038136-46273834b3fb">

            <h3>Ilhas</h3>

            <p>R$ 7.200</p>

            <button>Entrar em contato</button>

        </div>

        <div class="card">

            <img src="https://images.unsplash.com/photo-1519046904884-53103b34b206">

            <h3>Havaí</h3>

            <p>R$ 9.100</p>

            <button>Entrar em contato</button>

        </div>

        <div class="card">

            <img src="https://images.unsplash.com/photo-1473116763249-2faaef81ccda">

            <h3>Bali</h3>

            <p>R$ 8.200</p>

            <button>Entrar em contato</button>

        </div>

        <div class="card">

            <img src="https://images.unsplash.com/photo-1500375592092-40eb2168fd21">

            <h3>Bahamas</h3>

            <p>R$ 7.900</p>

            <button>Entrar em contato</button>

        </div>

    </section>
    

    <section class="contato-lateral">

        <h2>Contato</h2>

        <p>Email: paradisetur@gmail.com</p>

        <p>Telefone: (31) 99999-9999</p>

        <button>Falar Agora</button>

    </section>

    <footer>

        <h2>ParadiseTur</h2>

        <p>Transformando sonhos em viagens inesquecíveis.</p>

        <p>Email: paradisetur@gmail.com</p>

        <p>Instagram: @paradisetur</p>

    </footer>

</body>

</html>






body{
    margin: 0;
    font-family: Arial;
    background-color: #f2f2f2;
}


header{
    background-color: white;

    display: flex;

    justify-content: space-between;

    align-items: center;

    padding: 20px;
}

header h1{
    color: blue;
}

nav a{
    text-decoration: none;

    margin-left: 15px;

    color: black;
}


header input{
    padding: 10px;

    width: 250px;

    border-radius: 5px;

    border: 1px solid gray;
}


.banner{
    background-image: url("https://images.unsplash.com/photo-1501785888041-af3ef285b470");

    background-size: cover;

    background-position: center;

    height: 300px;

    display: flex;

    flex-direction: column;

    justify-content: center;

    align-items: center;

    color: white;

    text-align: center;
}

.banner h2{
    font-size: 45px;

    font-family: Georgia;

    margin-bottom: 10px;
}

.banner p{
    font-size: 20px;
}



.cards{
    display: grid;

    grid-template-columns: repeat(3, 250px);

    justify-content: center;

    gap: 30px;

    padding: 40px;
}

.card{
    background-color: white;

    padding: 10px;

    border-radius: 10px;

    text-align: center;

    box-shadow: 0px 2px 5px lightgray;
}

.card img{
    width: 100%;

    height: 150px;

    object-fit: cover;

    border-radius: 10px;
}

.card button{
    background-color: blue;

    color: white;

    border: none;

    padding: 10px;

    border-radius: 5px;

    width: 100%;
}



.contato-lateral{
    position: fixed;

    right: 20px;

    bottom: 20px;

    background-color: white;

    padding: 20px;

    border-radius: 10px;

    box-shadow: 0px 2px 10px lightgray;

    width: 220px;
}

.contato-lateral button{
    background-color: blue;

    color: white;

    border: none;

    padding: 10px;

    border-radius: 5px;

    width: 100%;
}



footer{
    background-color: #222;

    color: white;

    text-align: center;

    padding: 30px;

    margin-top: 20px;
}
