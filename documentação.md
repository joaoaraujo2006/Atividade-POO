# Atividade de Sala

**Nomes: João Pedro Gonçalves e Victor Garcia**
**Turma: T18**


## Código Antes

O código antigo implementava um teclado musical simples utilizando um buzzer e oito botões físicos. Cada botão estava conectado a um pino digital do esp, e ao ser pressionado, gerava um som com uma frequência específica correspondente a uma nota musical. 

No início do programa, todos os pinos dos botões eram configurados como entradas, e o pino do buzzer como saída. No loop principal, o código verificava continuamente o estado de cada botão por meio de leituras digitais (digitalRead). 

Quando um botão era pressionado, o programa chamava a função tone() para emitir o som da nota associada àquele pino por 100 milissegundos. Esse processo se repetia para cada botão, permitindo tocar diferentes notas individualmente. 

Mesmo que funcionasse, o código era bastante repetitivo, com várias instruções semelhantes e pouca flexibilidade e qualquer mudança criada como adicionar uma nova nota ou alterar a frequência de uma existente, exigia modificar diversas linhas manualmente.


``` c++
int nota1 = 2;
int nota2 = 3;
int nota3 = 4;
int nota4 = 5;
int nota5 = 6;
int nota6 = 7;
int nota7 = 8;
int nota8 = 9;

int buzzer = 10;

void setup()
{
 pinMode(nota1, INPUT);
 pinMode(nota2, INPUT);
 pinMode(nota3, INPUT);
 pinMode(nota4, INPUT);
 pinMode(nota5, INPUT);
 pinMode(nota6, INPUT);
 pinMode(nota7, INPUT);
 pinMode(nota8, INPUT);
 
 pinMode(buzzer, OUTPUT);
}

void loop()
{
 int v1 = digitalRead(nota1);
 int v2 = digitalRead(nota2);
 int v3 = digitalRead(nota3);
 int v4 = digitalRead(nota4);
 int v5 = digitalRead(nota5);
 int v6 = digitalRead(nota6);
 int v7 = digitalRead(nota7);
 int v8 = digitalRead(nota8);
  
  if(v1 == 1){
    tone(buzzer, 261, 100);
  }
  if(v2 == 1){
    tone(buzzer, 293, 100);
  }
  if(v3 == 1){
    tone(buzzer, 329, 100);
  }
  if(v4 == 1){
    tone(buzzer, 349, 100);
  }
  if(v5 == 1){
    tone(buzzer, 392, 100);
  }
  if(v6 == 1){
    tone(buzzer, 440, 100);
  }
  if(v7 == 1){
    tone(buzzer, 495, 100);
  }
  if(v8 == 1){
    tone(buzzer, 528, 100);
  }
  delay(10);
}
```

## Código Depois

Já o novo código reestrutura completamente o funcionamento do programa, aplicando o paradigma da programação orientada a objetos. Em vez de trabalhar com pinos e frequências de forma isolada, ele organiza o sistema em duas classes principais: Nota e TecladoMusical.

A classe Nota representa cada tecla do teclado, armazenando o pino de entrada e a frequência correspondente, além de oferecer métodos para verificar se a tecla foi pressionada e para acessar sua frequência. 

A classe TecladoMusical, por sua vez, gerencia um conjunto de notas e o pino do buzzer, sendo responsável por tocar o som quando alguma nota é pressionada. No setup(), cada nota é criada e adicionada ao teclado, e no loop(), basta uma única chamada à função tocar() para que todas as notas sejam verificadas automaticamente.

```c++

class Nota {
  private:
    int pino;
    int frequencia;

  public:
    Nota(int pinoEntrada, int freq) {
      pino = pinoEntrada;
      frequencia = freq;
      pinMode(pino, INPUT);
    }

    bool pressionada() {
      return digitalRead(pino) == HIGH;
    }

    int getFrequencia() {
      return frequencia;
    }
};

class TecladoMusical {
  private:
    Nota* notas[8];
    int buzzer;

  public:
    TecladoMusical(int pinoBuzzer) {
      buzzer = pinoBuzzer;
      pinMode(buzzer, OUTPUT);
    }

    void adicionarNota(int indice, Nota* nota) {
      if (indice >= 0 && indice < 8) {
        notas[indice] = nota;
      }
    }

    void tocar() {
      for (int i = 0; i < 8; i++) {
        if (notas[i]->pressionada()) {
          tone(buzzer, notas[i]->getFrequencia(), 100);
        }
      }
      delay(10);
    }
};

TecladoMusical teclado(10); 

Nota n1(2, 261);  
Nota n2(3, 293); 
Nota n3(4, 329);  
Nota n4(5, 349);  
Nota n5(6, 392);  
Nota n6(7, 440);  
Nota n7(8, 495); 
Nota n8(9, 528);  

void setup() {
  teclado.adicionarNota(0, &n1);
  teclado.adicionarNota(1, &n2);
  teclado.adicionarNota(2, &n3);
  teclado.adicionarNota(3, &n4);
  teclado.adicionarNota(4, &n5);
  teclado.adicionarNota(5, &n6);
  teclado.adicionarNota(6, &n7);
  teclado.adicionarNota(7, &n8);
}

void loop() {
  teclado.tocar();
}
```