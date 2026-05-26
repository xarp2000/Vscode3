<!DOCTYPE html>
<html>
<head>
    <title>Site teste</title>
</head>
<body>
    <h1>Este é um cabeçalho!</h1>
    <p>Isso é apenas um parágrafo do texto</p>
    <h2>E isso é um cabeçalho um pouco menor!</h2>
             <ul>
                   <li>Este é um elemento de uma lista com marcadores (o primeiro).</li>
                   <li>E este é o segundo elemento.</li>
             </ul>
     <img src="https://media3.giphy.com/media/26BGGxgsEh42ABHFe/giphy.gif?cid=ecf05e47fewnmm2h6vijgpd1768vz8zxo441mpec89684gtw&rid=giphy.gif&ct=g" alt="Image 1">
     <h2>Agora, vamos falar sobre links!</h2>
    </body>
</html>

#Index.css

body {
    font-family: Arial,  sans-serif; /* Font family */
    font-size: 11px; /* O tamanho da fonte principal<p></p> tag  */
    background-color: #f0f0f0; /* A cor do plano de fundo da página */
    color: #333333; /* A cor do texto */ 
}
h1 {
    color: #599cff; /* A cor do cabeçalho */
    font-size: 24px; /* A cor da fonte do cabeçalho */
    font-family: Georgia, serif; /* A font usada no cabeçalho*/
}

@keyframes color-change {
    0% {
      color: blue;
    }
  
    50% {
      color: red;
    }
  
    100% {
      color: blue;
    }
}

h1 {
    animation: color-change 3s infinite;
}
