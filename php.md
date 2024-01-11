Welcome to the este wiki!
<?php

// Definição da pasta onde o ficheiro será guardado
$pasta = "uploads";

// Definição do tamanho máximo do ficheiro a ser carregado
$tamanho_maximo = 5000000; // 5 MB

// Obtenção do nome do ficheiro
$nome_ficheiro = $_FILES["ficheiro"]["name"];

// Obtenção do tamanho do ficheiro
$tamanho_ficheiro = $_FILES["ficheiro"]["size"];

// Validação do tamanho do ficheiro
if ($tamanho_ficheiro > $tamanho_maximo) {
    echo "O ficheiro é demasiado grande. O tamanho máximo permitido é de $tamanho_maximo bytes.";
    exit;
}

// Validação da extensão do ficheiro
$extensao = pathinfo($nome_ficheiro, PATHINFO_EXTENSION);
$extensoes_permitidas = ["jpg", "png", "gif"];
if (!in_array($extensao, $extensoes_permitidas)) {
    echo "A extensão do ficheiro não é permitida. As extensões permitidas são: " . implode(", ", $extensoes_permitidas);
    exit;
}

// Mover o ficheiro para a pasta de destino
move_uploaded_file($_FILES["ficheiro"]["tmp_name"], "$pasta/$nome_ficheiro");

// Mensagem de sucesso
echo "O ficheiro foi guardado com sucesso!";

?>