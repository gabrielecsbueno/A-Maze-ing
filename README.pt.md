<div align="center">

# 🧩 A-Maze-ing

### Gerador e visualizador de labirintos em Python que constrói proceduralmente um labirinto válido, codifica-o em hexadecimal e o renderiza no terminal

<br>

<img src="https://skillicons.dev/icons?i=python,bash" height="48" alt="Python e Bash">

![Python](https://img.shields.io/badge/python-3.10%2B-3776AB?style=flat-square&logo=python&logoColor=white)
![Módulo](https://img.shields.io/badge/m%C3%B3dulo-mazegen_1.0-brightgreen?style=flat-square)
![Algoritmos](https://img.shields.io/badge/algoritmos-backtracking_%C2%B7_BFS-blue?style=flat-square)
![Lint](https://img.shields.io/badge/lint-flake8_%C2%B7_mypy-A42E2B?style=flat-square)
![Plataforma](https://img.shields.io/badge/plataforma-Linux_%C2%B7_macOS-lightgrey?style=flat-square&logo=linux&logoColor=white)

[English](README.md) · **Português** · [Español](README.es.md)

</div>

---

## 📌 Descrição

### O que é o A-Maze-ing?

O A-Maze-ing é um gerador e visualizador de labirintos em Python. A partir de um
arquivo de configuração, ele gera proceduralmente um labirinto válido, escreve-o
em um arquivo de saída usando uma codificação hexadecimal de paredes e o renderiza
visualmente no terminal. O labirinto pode ser *perfeito*, o que significa que existe
exatamente um caminho entre a entrada e a saída.

### Visão geral do projeto

O projeto abrange várias áreas da ciência da computação:

- **Teoria dos grafos**: a geração do labirinto se baseia em algoritmos de árvore geradora.
- **Busca de caminhos**: o caminho mais curto entre a entrada e a saída é calculado com BFS.
- **Visualização**: o labirinto é exibido no terminal usando cores ANSI.
- **Reutilização de código**: a lógica de geração do labirinto pode ser empacotada como
  um módulo Python independente, instalável via pip (`mazegen-*`).
- **Easter egg do "42"**: um padrão visível de "42" é embutido em ~~quase~~ todo labirinto
  gerado, usando células completamente fechadas.

---

## 👥 A equipe

| Integrante | Função |
|---|---|
| gabde-so | Algoritmos de geração de labirintos imperfeitos, parser de configuração, visualização, padrão 42, jogo bônus |
| juasanta | Algoritmos de geração de labirintos perfeitos, busca de caminhos, formato do arquivo de saída, módulo reutilizável, animação de carregamento bônus |

---

## 🏗️ Estrutura do projeto

```bash
A-Maze-ing/
│
├── a_maze_ing.py              # Ponto de entrada principal (nome obrigatório pelo subject)
├── config.txt                 # Arquivo de configuração padrão
├── Makefile                   # install · run · debug · lint · build · clean
├── pyproject.toml             # Metadados de empacotamento (poetry-core)
│
├── mazegen/                   # Módulo reutilizável
│   ├── __init__.py
│   └── maze_generator.py      # MazeGenerator · geração · BFS · escritor de saída
│
├── utils/                     # Não faz parte do módulo reutilizável
│   ├── __init__.py
│   ├── config_parser.py       # Leitura e validação de KEY=VALUE
│   └── maze_visualizer.py     # Renderização no terminal (cores ANSI)
│
├── bonus/                     # Funcionalidades bônus
│   ├── __init__.py
│   └── user_solver.py         # Modo de jogo interativo (curses)
│
├── mazegen-1.0-py3-none-any.whl   # Pacote compilado (wheel)
├── mazegen-1.0.tar.gz             # Pacote compilado (distribuição de código-fonte)
│
├── README.md                  # English
├── README.es.md               # Español
└── README.pt.md               # Português
```

---

## 🚀 Instruções

### Usando o Makefile

```bash
# Instala as dependências
make install

# Executa com a configuração padrão
make run

# Executa em modo de depuração (pdb)
make debug

# Lint (flake8 + mypy)
make lint

# Lint opcional mais rigoroso
make lint-strict

# Compila o pacote usando o poetry
make build

# Limpa os caches
make clean
```

### Usando o script diretamente

```bash
python3 a_maze_ing.py config.txt
```

- `a_maze_ing.py` é o ponto de entrada principal (o nome é obrigatório pelo subject).
- `config.txt` é o caminho do seu arquivo de configuração (veja a seção abaixo).

### Usando o módulo independente

Instale a partir do pacote compilado:

```bash
pip install .whl-file
# ou
pip install .tar.gz-file
```

Exemplo básico de uso:

```python
from mazegen import MazeGenerator

# Instancia com parâmetros personalizados
gen = MazeGenerator(width=20, height=15, seed=42, perfect=True)
gen.generate()

# Acessa a grade do labirinto (lista de listas de objetos de célula)
grid = gen.get_grid         # acessa o valor hexadecimal de cada célula

# Acessa entrada / saída
entry = gen.entry        # (x, y)
exit_  = gen.exit        # (x, y)

# A saída do labirinto estará acessível no arquivo de saída informado durante a criação do objeto Maze.
```

Usando o terminal:

```bash
python3 -c "
from mazegen import MazeGenerator
m = MazeGenerator(10, 10, (0,0), (9,9), 'out.txt', perfect=False, seed='test')
m.generate()
solution=m._path_finding()

print(solution)
"
```

Compile o pacote a partir do código-fonte:

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install build
python3 -m build        # produz dist/mazegen-*.whl e dist/mazegen-*.tar.gz
```

---

## ⚙️ Estrutura do arquivo de configuração

O arquivo de configuração segue um formato simples `KEY=VALUE`. Linhas que começam
com `#` são tratadas como comentários e ignoradas.

```ini
# ─── Chaves obrigatórias ──────────────────────────────────────
WIDTH=10            # Número de colunas (células)
HEIGHT=10         # Número de linhas (células)
ENTRY=0,0           # Coordenadas da célula de entrada (x,y), indexadas em 0
EXIT=0,0         # Coordenadas da célula de saída (x,y), indexadas em 0
OUTPUT_FILE=maze.txt  # Caminho do arquivo de saída a ser escrito
PERFECT=True        # True → exatamente um caminho da entrada até a saída

# ─── Chaves opcionais ─────────────────────────────────────────
SEED=42             # semente inteira para reprodutibilidade (padrão: aleatória)
```

### Restrições

- `WIDTH` e `HEIGHT` devem ser inteiros positivos ≥ 3 (abaixo disso o padrão "42"
  não cabe e um aviso é exibido).
- `ENTRY` e `EXIT` devem ser células diferentes e dentro dos limites do labirinto.

> 💡 Um `config.txt` padrão é fornecido na raiz do repositório.

---

## 🧠 O algoritmo do labirinto

### 🔁 Backtracking (DFS recursivo / iterativo)

A **busca em profundidade randomizada** (também chamada de *recursive backtracker*)
funciona da seguinte forma:
1. Começa em uma célula aleatória e marca-a como visitada.
2. Escolhe um vizinho não visitado aleatório, abre uma passagem até ele e move-se para lá.
3. Se não houver vizinho não visitado, retrocede para a célula anterior.
4. Repete até que todas as células tenham sido visitadas.

Ele produz labirintos com corredores longos e sinuosos e poucos becos sem saída. Como se
pode notar, esse algoritmo é recursivo; no entanto, para evitar o limite de recursão do
Python, decidimos usar uma iteração com uma pilha, aumentando a eficiência na criação de
labirintos grandes.

### 🧭 Busca em largura (apenas para busca de caminhos)

A BFS **não** é usada na geração — ela é usada para calcular o **caminho válido mais
curto** da entrada até a saída depois que o labirinto foi construído. Ela explora as
células nível por nível, garantindo o número mínimo de passos, e reconstrói o caminho
como uma sequência de caracteres N / E / S / W.

### 🎯 Por que esses algoritmos?

Escolhemos o **backtracking como padrão** porque ele naturalmente evita áreas abertas de
3×3 (a restrição de largura de corredor do subject) e produz labirintos que parecem
desafiadores de resolver visualmente.

O algoritmo produz um *labirinto perfeito* (árvores geradoras), fazendo com que o caminho
da solução da BFS seja sempre único quando `PERFECT=True`.

---

## ♻️ A reutilização do A-Maze-ing

A lógica de geração do labirinto vive inteiramente em `mazegen/maze_generator.py` e é
distribuída como o pacote `mazegen` (veja *Usando o módulo independente* acima).

### ✅ O que é reutilizável

- `MazeGenerator` — instanciado com `width`, `height`, `seed`, `perfect`,
  `algorithm` (`"backtracking"`).
- `.generate()` — constrói o labirinto no próprio objeto.
- `.grid` — lista 2-D de máscaras de bits inteiras (N=bit0, E=bit1, S=bit2, W=bit3).
- `_path_finding()` — string de direções N/E/S/W (caminho mais curto).
- `.entry` / `.exit` — tuplas `(x, y)`.
- O escritor do arquivo de saída (`_create_output()`).

### ❌ O que *não* faz parte do módulo reutilizável

- O parser do arquivo de configuração (`config_parser.py`).
- A visualização no terminal (`maze_visualizer.py`).
- O programa principal (`a_maze_ing.py`)
- O jogo bônus que usa a biblioteca curses

O módulo não tem dependências externas além da biblioteca padrão do Python, então pode
ser instalado em qualquer ambiente Python 3.10+ sem conflitos.

---

## 🎁 Bônus

Para o A-maze-ing, consideramos muitas funcionalidades bônus e conseguimos implementar
algumas delas. Devido ao prazo curto, decidimos não seguir com opções como animações
extras ou algoritmos adicionais de geração de labirintos.

Aqui estão as funcionalidades bônus que incluímos no nosso projeto:

- **Animação de carregamento:** uma animação personalizada é exibida durante cada geração de labirinto.

- **Ajuste inteligente de entrada/saída:** se o usuário escolher um ponto de entrada ou saída que caia dentro de uma parede, o sistema move automaticamente esse ponto para o caminho aberto mais próximo.

- **Modo de jogo interativo:** os usuários podem realmente jogar o labirinto gerado! O movimento é controlado pelas teclas de seta do teclado (`UP`, `DOWN`, `LEFT`, `RIGHT`), e pressionar Q sai do jogo. Uma mensagem de sucesso é exibida quando o jogador alcança a saída. Essa janela interativa utiliza a biblioteca `curses`; como ela faz parte da biblioteca padrão do Python para UNIX, nenhuma dependência externa é necessária para rodar o jogo.

---

## 📅 Planejamento e desenvolvimento do projeto

### 👤 Funções

**gabde-so:**
- Geração do labirinto (lógica de labirinto imperfeito, lógica de validação)
- Parser de configuração
- Renderizador de terminal (ANSI)
- Posicionamento do padrão "42"
- Lógica do programa principal
- Jogo interativo bônus

**juasanta:**
- Geração do labirinto (backtracking)
- Escritor da saída hexadecimal
- Solucionador BFS
- Makefile
- README
- Empacotamento do módulo reutilizável

### 🗂️ A agenda originalmente planejada

#### Desenvolvedor A: o arquiteto do núcleo (lógica e dados)

- **Motor do labirinto:** projetar a classe `MazeGenerator` e as estruturas de dados que mantêm a grade.
- **Algoritmo de geração:** implementar a lógica para escavar o labirinto, garantindo a conectividade, tratando a flag `PERFECT` e escavando o padrão "42". Usar pelo menos dois algoritmos.
- **Solucionador (busca de caminhos):** escrever o algoritmo (como a BFS) para encontrar o caminho mais curto de `ENTRY` até `EXIT`.
- **Empacotamento:** cuidar do empacotamento Python moderno (criando o arquivo `mazegen-*` `.whl` ou `.tar.gz`).

#### Desenvolvedor B: o integrador (I/O, visuais e UI)

- **Configuração e parser:** construir o sistema para ler e validar o `config.txt` e extrair as chaves obrigatórias. [GABI]
- **Saída em arquivo:** traduzir o estado do labirinto para o formato hexadecimal exato, acrescentando a entrada/saída e a string de solução N/E/S/W.
- **Interface visual (MLX)** já que discutimos a MLX, construir a janela gráfica, desenhar o labirinto e mapear os key hooks (regenerar, alternar o caminho, trocar as cores).
- **Infraestrutura:** configurar o `Makefile` (regras de install, run, lint, etc.).

Como se pode ver, queríamos implementar mais bônus, mas por causa do tempo decidimos não
fazê-lo, e também não usamos a MLX, acabando por optar pelo ANSI.

---

## 📚 Recursos

### 📖 Bibliografia

- Jamis Buck, *Mazes for Programmers* (Pragmatic Bookshelf, 2015) — o livro de
  referência sobre algoritmos de geração de labirintos e suas propriedades.
- Sedgewick & Wayne, *Algorithms* (4ª ed.) — fundamentos de teoria dos grafos
  (árvores geradoras, BFS).

### 🔗 Links úteis

- https://weblog.jamisbuck.org/2011/2/7/maze-generation-algorithm-recap
  — comparação abrangente de algoritmos de labirinto, com animações, por Jamis Buck.
- https://en.wikipedia.org/wiki/Maze_generation_algorithm
  — visão geral das estratégias de geração na Wikipédia.
- https://www.geeksforgeeks.org/dsa/breadth-first-search-or-bfs-for-a-graph/
  — GeeksForGeeks: Breadth First Search ou BFS para um grafo
- https://en.wikipedia.org/wiki/Breadth-first_search
  — visão geral da busca em largura na Wikipédia
- https://en.wikipedia.org/wiki/Backtracking
  — visão geral do backtracking na Wikipédia
- https://docs.python.org/3/library/collections.html#collections.deque
  — deque do Python, usado na BFS.
- https://flake8.pycqa.org/en/latest/ — referência de linting do flake8.
- https://mypy.readthedocs.io/en/stable/ — referência de tipagem estática do mypy.
- https://packaging.python.org/en/latest/tutorials/packaging-projects/
  — guia oficial de empacotamento Python (usado para compilar a wheel do `mazegen`).
- https://docs.python.org/3/library/curses.html
  — documentação do Curses do Python

### 🤖 Como a IA foi usada

A assistência de IA foi usada das seguintes formas durante este projeto:

- **Estrutura do README**: ajudou a redigir e organizar este README com base nos requisitos do subject do projeto.
- **MYPY strict:** a IA nos ajudou a resolver os casos mais rigorosos que geravam erros do MYPY.
- **Tradução:** a IA ajudou a traduzir parte das informações para o inglês
- **Explicar conceitos complexos:** a IA foi usada para resumir lógicas de algoritmos complexas.

---

## 🤝 Colaborador

<div align="center">

| Colaborador | Contribuição |
|---|---|
| `juasanta` | Algoritmos de geração de labirintos perfeitos, busca de caminhos, formato do arquivo de saída, módulo reutilizável, animação de carregamento bônus |

</div>

---

<div align="center">

### ✨ Nota

Este projeto foi criado como parte do currículo da 42 por *gabde-so*, *juasanta*


![42](https://img.shields.io/badge/42-A--Maze--ing-000000?style=for-the-badge&logo=42&logoColor=white)

</div>
