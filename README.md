<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Exercícios de Lógica</title>
    <style>
        body { font-family: sans-serif; background: #f4f4f9; padding: 20px; }
        .container { max-width: 600px; margin: auto; }
        .card { background: white; padding: 15px; margin-bottom: 20px; border-radius: 8px; box-shadow: 0 2px 5px rgba(0,0,0,0.1); }
        h2 { font-size: 1.1rem; color: #333; }
        input { padding: 8px; margin: 5px 0; width: 80%; border: 1px solid #ccc; border-radius: 4px; }
        button { padding: 8px 15px; background: #28a745; color: white; border: none; cursor: pointer; border-radius: 4px; }
        button:hover { background: #218838; }
        .result { margin-top: 10px; font-weight: bold; color: #0056b3; }
    </style>
</head>
<body>

<div class="container">
    <h1>Lista de Exercícios</h1>

    <!-- Ex 1: Par ou Ímpar -->
    <div class="card">
        <h2>1. Par ou Ímpar</h2>
        <input type="number" id="numParImpar" placeholder="Digite um número">
        <button onclick="verificarParImpar()">Verificar</button>
        <div id="resParImpar" class="result"></div>
    </div>

    <!-- Ex 2: Multa de Velocidade -->
    <div class="card">
        <h2>2. Radar de Velocidade</h2>
        <input type="number" id="velPermitida" placeholder="Velocidade Permitida">
        <input type="number" id="velCondutor" placeholder="Velocidade do Condutor">
        <button onclick="verificarMulta()">Verificar Multa</button>
        <div id="resMulta" class="result"></div>
    </div>

    <!-- Ex 3: Triângulos -->
    <div class="card">
        <h2>3. Verificador de Triângulo</h2>
        <input type="number" id="ladoA" placeholder="Lado A">
        <input type="number" id="ladoB" placeholder="Lado B">
        <input type="number" id="ladoC" placeholder="Lado C">
        <button onclick="verificarTriangulo()">Analisar</button>
        <div id="resTriangulo" class="result"></div>
    </div>

    <!-- Ex 4: Maior de Três -->
    <div class="card">
        <h2>4. Qual o Maior?</h2>
        <input type="number" id="n1" placeholder="Número 1">
        <input type="number" id="n2" placeholder="Número 2">
        <input type="number" id="n3" placeholder="Número 3">
        <button onclick="verificarMaior()">Verificar</button>
        <div id="resMaior" class="result"></div>
    </div>

    <!-- Ex 5: Notas -->
    <div class="card">
        <h2>5. Situação do Aluno</h2>
        <input type="number" id="nota" placeholder="Digite a nota (0-10)" step="0.1">
        <button onclick="verificarNota()">Resultado</button>
        <div id="resNota" class="result"></div>
    </div>
</div>

<script>
    function verificarParImpar() {
        const n = document.getElementById('numParImpar').value;
        const res = document.getElementById('resParImpar');
        if(n === "") return;
        res.innerHTML = n % 2 === 0 ? "É Par" : "É Ímpar";
    }

    function verificarMulta() {
        const permitida = Number(document.getElementById('velPermitida').value);
        const condutor = Number(document.getElementById('velCondutor').value);
        const res = document.getElementById('resMulta');
        
        if (condutor <= permitida) res.innerHTML = "Sem Multa";
        else if (condutor <= permitida * 1.2) res.innerHTML = "Multa Leve";
        else res.innerHTML = "Multa Grave";
    }

    function verificarTriangulo() {
        const a = Number(document.getElementById('ladoA').value);
        const b = Number(document.getElementById('ladoB').value);
        const c = Number(document.getElementById('ladoC').value);
        const res = document.getElementById('resTriangulo');

        if (a < b + c && b < a + c && c < a + b) {
            let tipo = "";
            if (a === b && b === c) tipo = "Equilátero";
            else if (a === b || a === c || b === c) tipo = "Isósceles";
            else tipo = "Escaleno";
            res.innerHTML = `Forma um Triângulo ${tipo}`;
        } else {
            res.innerHTML = "Não podem formar um triângulo";
        }
    }

    function verificarMaior() {
        const n1 = Number(document.getElementById('n1').value);
        const n2 = Number(document.getElementById('n2').value);
        const n3 = Number(document.getElementById('n3').value);
        const res = document.getElementById('resMaior');
        res.innerHTML = "O maior é: " + Math.max(n1, n2, n3);
    }

    function verificarNota() {
        const nota = Number(document.getElementById('nota').value);
        const res = document.getElementById('resNota');
        if (nota >= 6) res.innerHTML = "Aprovado";
        else if (nota >= 4) res.innerHTML = "Recuperação";
        else res.innerHTML = "Reprovado";
    }
</script>
</body>
</html>
