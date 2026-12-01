# Fliperama em Java (MeuApp v5.0)

## O que e
Programa de fliperama com dois jogos, cadastro e lista de jogadores. Os dados ficam salvos em um arquivo CSV e sao carregados quando o programa inicia.

## Como compilar e rodar
```bash
javac fliperama.java
java fliperama
```

## Arquivos
- Fliperama.java: contem o codigo dos jogos, cadastro, menu e salvamento dos jogadores.
- jogadores.csv: guarda o apelido e a quantidade de partidas de cada jogador.

## C++ x Java: o que mudou

| O que | No Fliperama.cpp (linha) | No Fliperama.java (linha) |
|---|---|---|
| guardar um jogador | `apelidos.push_back(novo)` (nao informado) | `jogadores.add(novo)` (l. 94) |
| comparar apelidos | `strcmp(...)` ou `==` (nao informado) | `.equals(procurado)` (l. 49) |
| a funcao que cadastra | `void cadastrar(... &apelidos, ...)` (nao informado) | `static void cadastrar(ArrayList<Jogador> jogadores)` (l. 91) |

## O que o Java decidiu por mim
Em Java, o ArrayList aumenta de tamanho automaticamente quando adicionamos jogadores. Tambem nao precisamos controlar manualmente a memoria dos objetos.

## Autoavaliacao

| Criterio | Conceito que espero | Onde se prova (arquivo e linha) |
|---|---|---|
| 1. Estrutura, compilacao e Git | A | Fliperama.java, classe principal e metodo main (l. 15 e 206) |
| 2. Cadastro: fichas e lista | A | Fliperama.java, classe Jogador e metodo cadastrar (l. 10 e 91) |
| 3. Jogos e partidas | A | Fliperama.java, metodos jogarAdivinha e

Usei IA, para indentificar as linhas no codigo para o readme.