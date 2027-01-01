# Programação para Juristas (2020)

Repositório com os materiais de apoio (apresentações em PDF e exemplos/exercícios em Python 3) da disciplina **Programação para Juristas**, ministrada pelo Prof. Matheus Silva ([profmatheus.com](https://profmatheus.com)) na Faculdade de Direito da Universidade NOVA de Lisboa (FDUNL) no segundo semestre de 2020.

> **Acervo didático.** Este repositório preserva as apresentações e os exercícios em Python da disciplina Programação para Juristas, ministrada em 2020 na Faculdade de Direito da Universidade NOVA de Lisboa. O índice abaixo dá acesso aos materiais por aula.

---

## 🎯 Objetivos do curso

- Apresentar fundamentos de computação, arquitetura básica de computadores e funcionamento de software para estudantes e profissionais do Direito.
- Desmistificar algoritmos e relacionar o raciocínio lógico da programação à aplicação de normas jurídicas (como exemplos práticos baseados na Lei n.º 58/2019 — Lei de Proteção de Dados / RGPD).
- Desenvolver autonomia para criar pequenos programas em **Python 3** voltados à resolução de problemas práticos e automatização de tarefas.

---

## 📂 Estrutura do repositório

Os arquivos estão organizados cronologicamente por data de aula (`AAAA-MM-DD`):

| Pasta | Slides | Scripts Python | Principais temas abordados |
| :--- | :---: | :---: | :--- |
| [`2020-09-14/`](2020-09-14/) | [2020-09-14.pdf](2020-09-14/2020-09-14.pdf) | — | Apresentação do curso, pré-requisitos, motivação e relação entre Direito e programação (Lei n.º 58/2019 / RGPD). |
| [`2020-09-16/`](2020-09-16/) | [2020-09-16.pdf](2020-09-16/2020-09-16.pdf) | — | Arquitetura básica de computadores, instalação do Python (local e PythonAnywhere), terminal, operadores, precedência, variáveis e constantes. |
| [`2020-09-17/`](2020-09-17/) | [2020-09-17.pdf](2020-09-17/2020-09-17.pdf) | — | Elementos básicos do Python, palavras reservadas, execução de arquivos `.py` e passos de um algoritmo (sequenciais, condicionais, repetitivos e funções). |
| [`2020-09-21/`](2020-09-21/) | [2020-09-21.pdf](2020-09-21/2020-09-21.pdf) | 5 arquivos | Depuração (*debug*), tipos de erros (sintaxe, lógica e semântica), operadores aritméticos (`**`, `%`, `//`) e operações com *strings* (`+`, `*`). |
| [`2020-09-23/`](2020-09-23/) | [2020-09-23.pdf](2020-09-23/2020-09-23.pdf) | — | Valores e tipos de dados (`int`, `float`, `str`, `boolean`), funções `type()` e `len()`, e indexação de *strings*. |
| [`2020-09-24/`](2020-09-24/) | [2020-09-24.pdf](2020-09-24/2020-09-24.pdf) | 2 arquivos | Revisão e exercícios práticos sobre tipos de valores, cálculos percentuais, `len()` e acesso por índice em *strings*. |
| [`2020-09-28/`](2020-09-28/) | [2020-09-28.pdf](2020-09-28/2020-09-28.pdf) | 5 arquivos | Índices e fatiamento (*slicing*) de *strings*, composição com marcadores (`%d`, `%s`, `%f`) e entrada de dados com `input()`. |
| [`2020-09-30/`](2020-09-30/) | [2020-09-30.pdf](2020-09-30/2020-09-30.pdf) | 7 arquivos | Fatiamento de *strings*, entrada de dados (`input()`), conversão de tipos (`int()`, `float()`) e resolução de exercícios dos slides. |
| [`2020-10-01/`](2020-10-01/) | [2020-10-01.pdf](2020-10-01/2020-10-01.pdf) | 10 arquivos | Conversão implícita e explícita entre tipos (`int()`, `float()`, `str()`), comentários (`#` e `"""..."""`) e lista de exercícios práticos. |
| [`2020-10-07/`](2020-10-07/) | [2020-10-07.pdf](2020-10-07/2020-10-07.pdf) | 12 arquivos | Execução condicional (`if`, `else`, `elif`), operadores relacionais e exercícios (multa de velocidade, empréstimo bancário, tarifa de energia, etc.). |
| [`2020-10-08/`](2020-10-08/) | [2020-10-08.pdf](2020-10-08/2020-10-08.pdf) | 7 arquivos | Uso de `else`, estruturas condicionais aninhadas e simplificação com `elif`. |
| [`2020-10-12/`](2020-10-12/) | — | 31 arquivos | Estruturas de repetição com `while`, controle de fluxo (`break`, `continue`), acumuladores, tabuadas, palíndromos e tratamento de erros (`try`/`except`). |
| [`2020-10-22/`](2020-10-22/) | — | 8 arquivos | Definição e uso de funções (`def`, parâmetros, argumentos e `return`), laços `for` com `range()` e validação de entradas com `try`/`except`. |
| [`2020-10-26/`](2020-10-26/) | — | 12 arquivos | Exercícios práticos e atividades de revisão/avaliação envolvendo funções, cálculo de IRS, urna eletrónica, notas de turma e validação de dados. |

---

## 🧠 Tópicos de Python abordados

- **Fundamentos:** REPL/terminal, scripts `.py`, variáveis, constantes e convenções de nomenclatura.
- **Tipos e Operações:** `int`, `float`, `str`, `bool`, operadores aritméticos (`+`, `-`, `*`, `/`, `//`, `%`, `**`), precedência e conversão entre tipos.
- **Manipulação de *Strings*:** `len()`, indexação (`s[i]`), fatiamento (`s[inicio:fim]`) e formatação por composição (`%d`, `%s`, `%f`).
- **Entrada/Saída e Depuração:** `input()`, `print()`, comentários e identificação de erros de sintaxe, lógica e semântica.
- **Controle de Fluxo:** condicionais (`if`, `elif`, `else`), laços (`while`, `for` + `range()`), `break`, `continue` e tratamento de exceções (`try`/`except`).
- **Modularização:** criação de funções com `def` e retorno de valores com `return`.

---

## ▶️ Como executar os scripts

### Requisitos

- **Python 3** instalado localmente ([python.org/downloads](https://www.python.org/downloads)) ou uso de um ambiente online como o [PythonAnywhere](https://www.pythonanywhere.com).

### Passo a passo

1. Clone este repositório:

   ```bash
   git clone https://github.com/profmatheuspassos/prog-jur-2020.git
   cd prog-jur-2020
   ```

2. Execute qualquer script passando o caminho do arquivo para o interpretador Python 3:

   ```bash
   # macOS / Linux
   python3 2020-10-07/ex-03.py

   # Windows
   py 2020-10-07/ex-03.py
   ```

---

## 👨‍🏫 Autor

**Prof. Matheus Silva** — [profmatheus.com](https://profmatheus.com)

## 📄 Licença

Este projeto está licenciado sob a **GNU General Public License v3.0 (GPL-3.0)** — consulte o arquivo [LICENSE](LICENSE) para mais detalhes.
