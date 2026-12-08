# Fliperama em C++ (MeuApp v4.0)

## O que é
O Fliperama é um programa para cadastrar jogadores, ver quem está cadastrado e jogar adivinhe o número. Ele começou em C e agora foi atualizado para C++.

## Como compilar e rodar
g++ -Wall fliperama.cpp -o fliperama
./fliperama

## Arquivos
- fliperama.cpp: contém todo o código do programa.
- jogadores.csv: guarda os apelidos e a quantidade de partidas de cada jogador.

## C x C++: o que mudou

| O que | No fliperama.c (linha) | No fliperama.cpp (linha) |
|---|---|---|
| Guardar jogador | strcpy(apelidos[qtd], novo) (l. 81) | apelidos.push_back(novo) (l. 103) |
| Comparar apelidos | strcmp(...) == 0 (l. 51) | apelidos[i] == procurado (l. 48) |
| Cadastrar jogador | int cadastrar(..., int qtd) (l. 62) | void cadastrar(vector<string> &apelidos, vector<int> &partidas) (l. 94) |

## O que o C++ decidiu por mim
Em C eu precisava controlar o espaço dos jogadores. Em C++, o vector aumenta sozinho quando novos jogadores são cadastrados.

## Autoavaliação


1. Espero [B]. Compila sem erros e tem estrutura organizada. O .gitignore e os commits precisam ser conferidos.

2. Espero [B]. O if que verifica se o apelido já existe está na linha 98.

3. Espero [B]. A soma da partida está na linha 150.

4. Espero [B]. A função salvar está na linha 53 e carregar na linha 62. O CSV guarda os jogadores cadastrados.

5. Espero [B]. README com a tabela de 3 linhas.
