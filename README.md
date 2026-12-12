# Ordenação Topológica — Algoritmo de Kahn

* **Estudante:** José Rômulo de Oliveira Silva
* **Matrícula:** 20250113888
* **Disciplina:** Estrutura de Dados I (2026.2) — Prof. Daniel Faustino Lacerda de Souza
* **Algoritmo escolhido:** Algoritmo 7 — Ordenação topológica (algoritmo de Kahn)
* **Link do vídeo:** https://youtu.be/uV4ZMXZdMds?si=gppaMan17Ohbc3n3

## Organização do projeto

O projeto foi implementado em C (padrão C11), utilizando apenas a biblioteca padrão, e estruturado como Tipo Abstrato de Dados (TAD) com tipo opaco e listas encadeadas de adjacência. Os códigos do repositório `exemplosed1` da disciplina (estruturas de grafo, listas e filas) foram utilizados como exemplo e referência de organização das estruturas base, enquanto o algoritmo escolhido (ordenação topológica com o algoritmo de Kahn) foi implementado inteiramente pelo estudante.

* `digrafo.h` — interface pública do TAD `Digrafo`, enum de status e assinaturas das funções.
* `digrafo.c` — implementação interna do dígrafo e da função principal `digrafo_ordenar_kahn` (algoritmo de Kahn com vetor de graus de entrada e fila linear).
* `main.c` — leitura do grafo pela entrada padrão (`stdin`), exibição das listas de adjacência e impressão do resultado.

## Como compilar

**No Linux:**
```bash
gcc -Wall -Wextra -std=c11 digrafo.c main.c -o kahn
```

**No Windows (MinGW/GCC):**
```powershell
gcc -Wall -Wextra -std=c11 digrafo.c main.c -o kahn.exe
```

## Como executar

**No Linux:**
* Digitando a entrada manualmente no terminal:
  ```bash
  ./kahn
  ```
* Redirecionando a entrada a partir de um arquivo de texto:
  ```bash
  ./kahn < entrada.txt
  ```

**No Windows:**
* Digitando a entrada manualmente (PowerShell ou CMD):
  ```powershell
  .\kahn.exe
  ```
* Redirecionando um arquivo de texto no PowerShell:
  ```powershell
  Get-Content entrada.txt | .\kahn.exe
  ```
* Redirecionando um arquivo de texto no Prompt de Comando (CMD):
  ```cmd
  kahn.exe < entrada.txt
  ```

## Formato da entrada

O programa lê os dados pela entrada padrão (`stdin`) e exibe mensagens orientando o preenchimento quando executado de forma interativa:

1. Na primeira linha, informe dois inteiros `V` e `E` separados por espaço: a quantidade de vértices (numerados de `0` a `V - 1`) e a quantidade de arestas direcionadas.
2. Nas `E` linhas seguintes, informe dois inteiros `origem destino` em cada linha, representando uma aresta direcionada `origem -> destino` (ou seja, `origem` deve vir antes de `destino`).

## Exemplos de entrada e saída esperada

*(Observação: durante a execução, o programa exibe primeiro as mensagens solicitando `V`, `E` e cada aresta, seguidas pelas listas de adjacência e pelo resultado abaixo.)*

### Exemplo 1 — Grafo direcionado acíclico (DAG)

**Entrada:**
```text
5 5
0 1
1 2
1 3
2 4
3 4
```

**Saída esperada:**
```text
Listas de adjacencia (5 vertices, 5 arestas):
  0 -> 1
  1 -> 2 3
  2 -> 4
  3 -> 4
  4 -> (nenhum)

Ordenacao topologica: 0 1 2 3 4
```

### Exemplo 2 — Grafo com ciclo direcionado

**Entrada:**
```text
5 6
0 1
1 2
2 3
3 2
2 4
3 4
```

**Saída esperada:**
```text
Listas de adjacencia (5 vertices, 6 arestas):
  0 -> 1
  1 -> 2
  2 -> 3 4
  3 -> 2 4
  4 -> (nenhum)

Ciclo detectado: o grafo nao possui ordenacao topologica.
```

## Complexidade

* **Tempo:** $O(V + E)$ no caso geral ($\Theta(1)$ para grafo vazio, $\Theta(V)$ para grafo sem arestas e $\Theta(V + E)$ — chegando a $\Theta(V^2)$ em um DAG completo).
* **Espaço auxiliar:** $\Theta(V)$ para os vetores `graus_entrada`, `fila` e `resultado` ($\Theta(1)$ no grafo vazio).

## Observação sobre a gravação do vídeo e o ambiente de execução

Durante a preparação da apresentação, enfrentei problemas técnicos no meu notebook pessoal (que utiliza Linux) tanto para gravar a tela quanto com o microfone, o que acabou atrapalhando um pouco no início do vídeo. Por causa disso, precisei rodar os testes e concluir a demonstração em uma máquina da faculdade com sistema operacional Windows.

Por esse motivo, na hora da execução no vídeo aparece o comando `.\kahn.exe`, já que a extensão `.exe` é o padrão de executáveis no Windows. Como normalmente desenvolvo e compilo no Linux, no meu ambiente não é necessário colocar `.exe` no final do arquivo gerado — basta compilar com `-o kahn` e executar com `./kahn`.

## Referências

* SOUZA, Daniel Faustino Lacerda de. *Repositório `exemplosed1`* — exemplos de estruturas de dados em C (grafo, listas, pilhas, filas) da disciplina Estrutura de Dados I (utilizado como exemplo e referência para as estruturas base e organização em TAD). Link: https://github.com/Ensino-UFPB/exemplosed1
* SEDGEWICK, R.; WAYNE, K. *Algorithms*. 4ª ed., seção 4.2.
* CP-Algorithms. *Topological sorting*.
* KAHN, A. B. *Topological sorting of large networks*. Communications of the ACM, v. 5, n. 11, p. 558–562, 1962.
