# Questões objetivas

**1)** Resposta: **A**
> `10%3=1` ✓, `6*2>10` ✓, `3+6<10` ✓ → resultado = `true`. Produto = 3×6×9×12×15 = 29160.

______

**2)** Resposta: **C**
> O `do-while` executa o bloco antes de checar a condição, podendo somar um elemento a mais que o `while`. Isso gera saídas diferentes entre as duas funções.

______

**3)** Resposta: **B**
> Descreve corretamente a estrutura completa: adulto (18–59) → menor de idade → melhor idade.

______

**4)** Resposta: **B**
> - Disp. 1 (300): ligado, resta 900
> - Disp. 2 (600): ligado, resta 300
> - Disp. 3 (500): bateria extra, resta 200
> - Disp. 4 e 5: sem energia → não ligados

______

**5)** Resposta: **B**
> `update()` é chamado a cada frame, atualizando lógica, movimentação e interações.

______

**6)** Resposta: **A**
> Matter.js simula física avançada: corpos rígidos, colisões complexas, gravidade e forças.

______

# Questões dissertativas

**7)**
```
Algoritmo ClassificarFrete
    Leia(valorCompra)

    Se valorCompra < 50 então:
        Escreva("Frete não disponível!")
    Senão Se valorCompra <= 199.99 então:
        Escreva("Frete com custo adicional!")
    Senão:
        Escreva("Frete grátis!")
    FimSe
Fim
```

```javascript
function classificarFrete(valor) {
    if (valor < 50) {
        console.log("Frete não disponível!");
    } else if (valor <= 199.99) {
        console.log("Frete com custo adicional!");
    } else {
        console.log("Frete grátis!");
    }
}

classificarFrete(30);   // Frete não disponível!
classificarFrete(150);  // Frete com custo adicional!
classificarFrete(250);  // Frete grátis!
```

______

**8)**
```
Classe Carro herda de Veiculo:
    Atributos: quilometragem, eficiencia

    Método Construtor(modelo, ano, quilometragem, eficiencia):
        Chamar Construtor de Veiculo(modelo, ano)
        self.quilometragem <- quilometragem
        self.eficiencia <- eficiencia

    Método CalcularConsumo():
        consumo <- quilometragem / eficiencia
        Escreva("Consumo do carro", self.modelo, ":", consumo, "litros")


Classe Moto herda de Veiculo:
    Atributos: quilometragem, eficiencia

    Método Construtor(modelo, ano, quilometragem, eficiencia):
        Chamar Construtor de Veiculo(modelo, ano)
        self.quilometragem <- quilometragem
        self.eficiencia <- eficiencia

    Método CalcularConsumo():
        consumo <- quilometragem / eficiencia
        Escreva("Consumo da moto", self.modelo, ":", consumo, "litros")
```

```javascript
class Veiculo {
    constructor(modelo, ano) {
        this.modelo = modelo;
        this.ano = ano;
    }
    calcularConsumo() {
        console.log("Consumo não definido.");
    }
}

class Carro extends Veiculo {
    constructor(modelo, ano, quilometragem, eficiencia) {
        super(modelo, ano);
        this.quilometragem = quilometragem;
        this.eficiencia = eficiencia;
    }
    calcularConsumo() {
        const consumo = (this.quilometragem / this.eficiencia).toFixed(2);
        console.log(`Carro ${this.modelo}: ${consumo} litros para ${this.quilometragem} km.`);
    }
}

class Moto extends Veiculo {
    constructor(modelo, ano, quilometragem, eficiencia) {
        super(modelo, ano);
        this.quilometragem = quilometragem;
        this.eficiencia = eficiencia;
    }
    calcularConsumo() {
        const consumo = (this.quilometragem / this.eficiencia).toFixed(2);
        console.log(`Moto ${this.modelo}: ${consumo} litros para ${this.quilometragem} km.`);
    }
}

const carro = new Carro("Civic", 2022, 500, 12);
carro.calcularConsumo(); // Carro Civic: 41.67 litros para 500 km.

const moto = new Moto("CB500", 2023, 300, 22);
moto.calcularConsumo(); // Moto CB500: 13.64 litros para 300 km.
```

______

**9)**
```
Algoritmo SimulacaoPouso
    velocidadeInicial <- 6000   // m/s
    desaceleracao     <- 200    // m/s²
    velocidadeSegura  <- 100    // m/s
    tempoMaximo       <- 30     // s
    velocidadeMinima  <- 50     // m/s

    tempo <- 0
    velocidade <- velocidadeInicial

    Enquanto velocidade > velocidadeSegura faça:
        tempo <- tempo + 1
        velocidade <- velocidadeInicial - desaceleracao * tempo

        Se tempo > tempoMaximo então:
            Escreva("Tempo máximo ultrapassado! Pouso abortado.")
            Parar
        FimSe

        Se velocidade < velocidadeMinima então:
            Escreva("Velocidade abaixo do mínimo! Pouso abortado.")
            Parar
        FimSe
    FimEnquanto

    Escreva("Pouso seguro em", tempo, "s com", velocidade, "m/s.")
Fim
```

```javascript
function simularPouso() {
    const velocidadeInicial = 6000;
    const desaceleracao = 200;
    const velocidadeSegura = 100;
    const tempoMaximo = 30;
    const velocidadeMinima = 50;

    let tempo = 0;
    let velocidade = velocidadeInicial;

    while (velocidade > velocidadeSegura) {
        tempo++;
        velocidade = velocidadeInicial - desaceleracao * tempo;

        if (tempo > tempoMaximo) {
            console.log("Tempo máximo ultrapassado! Pouso abortado.");
            return;
        }
        if (velocidade < velocidadeMinima) {
            console.log("Velocidade abaixo do mínimo! Pouso abortado.");
            return;
        }
    }

    console.log(`Pouso seguro em ${tempo}s com ${velocidade} m/s.`);
}

simularPouso();
```

______

**10)**
```
Função MultiplicarMatrizesInvestimento(matrizA, matrizB):
    Se colunasA ≠ linhasB então:
        Retornar "Dimensões incompatíveis."
    FimSe

    matrizResultado <- novaMatriz(linhasA, colunasB, 0)

    Para i de 0 até linhasA - 1 faça:
        Para j de 0 até colunasB - 1 faça:
            Para k de 0 até colunasA - 1 faça:
                matrizResultado[i][j] <- matrizResultado[i][j] + matrizA[i][k] * matrizB[k][j]

    Retornar matrizResultado
```

```javascript
function multiplicarMatrizes(A, B) {
    const linhasA = A.length, colunasA = A[0].length;
    const linhasB = B.length, colunasB = B[0].length;

    if (colunasA !== linhasB) return "Dimensões incompatíveis.";

    const resultado = Array.from({ length: linhasA }, () => new Array(colunasB).fill(0));

    for (let i = 0; i < linhasA; i++)
        for (let j = 0; j < colunasB; j++)
            for (let k = 0; k < colunasA; k++)
                resultado[i][j] += A[i][k] * B[k][j];

    return resultado;
}

const A = [[1000, 2000], [1500, 2500]];
const B = [[1.05, 0], [0, 1.08]];
console.log(multiplicarMatrizes(A, B));
// [[1050, 2160], [1575, 2700]]
```