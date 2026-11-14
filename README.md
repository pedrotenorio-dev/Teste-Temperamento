# 🧠 Os Quatro Temperamentos

Projeto Integrador da disciplina **Desenvolvimento Front-End para Web**.

Aplicação web interativa e responsiva que apresenta os quatro temperamentos clássicos — **Colérico, Sanguíneo, Melancólico e Fleumático** — e aplica um teste de 10 perguntas para mostrar com qual deles a pessoa mais se parece.

> ⚠️ O teste é **recreativo**. A teoria dos temperamentos é histórica e não é um diagnóstico nem uma avaliação psicológica científica.

---

## 🚀 Como executar

Abra o arquivo `index.html` em qualquer navegador (ou use a extensão **Live Server** do VS Code).

Não é preciso instalar nada: o projeto usa apenas HTML, CSS e JavaScript, sem bibliotecas.

---

## 📁 Estrutura

```
projeto-temperamentos/
├── index.html   # Estrutura da página (3 telas)
├── style.css    # Aparência e layout
├── script.js    # Validação, perguntas e cálculo do resultado
├── img/         # Uma imagem para cada temperamento (750 × 500 px)
│   ├── colerico.jpg
│   ├── sanguineo.jpg
│   ├── melancolico.jpg
│   └── fleumatico.jpg
└── README.md
```

---

## 🖥️ Como funciona

A página tem **três telas**. O JavaScript mostra uma e esconde as outras com `style.display`.

### 1. Tela inicial
- **4 cartões** dos temperamentos lado a lado, cada um com sua imagem (`<img>` no HTML).
- Formulário "Antes de começar" com **validação**:

| Campo | Regra | Mensagem de erro |
|-------|-------|------------------|
| Nome | Pelo menos 2 caracteres | "Digite um nome com pelo menos 2 letras." |
| Faixa etária | Escolher uma opção | "Selecione sua faixa etária." |
| Aceite | Caixa marcada | "Marque a caixa para continuar." |

- O nome é validado enquanto a pessoa digita (evento `input`); a faixa e o aceite, quando mudam (evento `change`).
- Campo com erro fica com a **borda vermelha** e a mensagem aparece logo abaixo.

### 2. Tela de perguntas
- **10 perguntas**, uma por vez, com 4 opções cada, e o texto "Pergunta X de 10".
- As opções de cada pergunta estão em **ordens diferentes**, para a posição não "entregar" o temperamento.
- Botões **Voltar** e **Próxima**; ao voltar, a resposta anterior continua marcada.
- **Validação:** não é possível avançar sem escolher uma opção.
- O botão "Voltar" fica escondido na primeira pergunta e o "Próxima" vira "Ver resultado" na última.

### 3. Tela de resultado
- Os 4 cartões de resultado (imagem, descrição, características, pontos fortes e pontos de atenção) estão escritos no HTML e começam escondidos. O JavaScript mostra **só o do temperamento da pessoa**.
- Em caso de **empate**, mostra todos os temperamentos empatados.
- **Gráfico de barras** com a porcentagem de cada temperamento (o JavaScript muda a largura de cada barra).
- Botão **Refazer o teste**.

---

## 🧮 Cálculo do resultado

1. Cada opção pertence a um temperamento.
2. Cada resposta soma **1 ponto** para o temperamento escolhido (usando `switch`).
3. Um laço `for...of` descobre a maior pontuação.
4. Os temperamentos com a maior pontuação são mostrados.
5. Porcentagem = `pontos ÷ 10 × 100`, arredondada com `Math.round`.

---

## 🧩 Recursos utilizados

### HTML
- Estrutura semântica: `header`, `main`, `section`, `article` e `footer`.
- Formulário com `form`, `fieldset`, `legend`, `label`, `input` (text, checkbox e radio) e `select`.
- Atributos `maxlength` e `placeholder` no campo de nome.
- Botões `type="button"`, controlados pelo JavaScript.
- Imagens `<img>` com texto alternativo (`alt`).

### CSS
- Arquivo externo ligado com `<link>`.
- Seletores de tipo, classe, id e descendente, e `:hover`.
- Medidas em `px` e `%`, cores em hexadecimal e `rgba`.
- `margin`, `padding`, `border`, `border-radius` e `box-shadow`.
- `display` (`none`, `block`, `inline`, `flex` e `grid`) para trocar de tela e montar o layout.
- **Grid** com `repeat(auto-fit, minmax(...))` e `grid-gap`, que deixa a página responsiva.
- **Flexbox** com `justify-content` e `align-items`.
- `transition` e `transform` nos efeitos ao passar o mouse.

### JavaScript
- Arquivo externo chamado no `<head>`, com `"use strict"`.
- `window.addEventListener("load", ...)` no início do arquivo.
- `querySelector`, `querySelectorAll`, `innerHTML` e `elemento.style.propriedade`.
- Eventos `click`, `input` e `change`.
- `let` e `const`, `if`, `else if`, `else` e `switch`.
- `for...of`, vetores, objetos e vetor de objetos.
- Leitura de `value` e `checked` para validar o formulário.
- Template strings `${}` e `Math.round`.
- Funções com e sem `return`.

---

## 👥 Divisão da apresentação

Cada pessoa explica um bloco de um arquivo. O início de cada bloco está marcado com um comentário `PESSOA 1` a `PESSOA 5`.

| Pessoa | Arquivo | Linhas | O que explica |
|--------|---------|--------|---------------|
| 1 | `index.html` | 1 a 89 | Cabeçalho do documento (`<head>`) e tela inicial: título, 4 cartões com imagens, aviso e formulário "Antes de começar" |
| 2 | `index.html` | 90 a 279 | Tela de perguntas, tela de resultado (4 cartões e gráfico) e rodapé |
| 3 | `style.css` | 1 a 397 | Todo o estilo: cores, cartões, Grid dos cartões, formulário, botões, perguntas, gráfico e cores de cada temperamento |
| 4 | `script.js` | 1 a 218 | Evento `load`, variáveis, troca de telas, ligação dos eventos, validação do formulário, vetor de perguntas e `mostrarPergunta()` |
| 5 | `script.js` | 219 a 318 | Botões Voltar/Próxima, validação da resposta, cálculo dos pontos com `switch`, resultado e "Refazer o teste" |

---

## 📱 Responsividade

Feita com Grid (`repeat(auto-fit, minmax(...))`), sem precisar de regras separadas para celular:

| Tela | Computador | Celular |
|------|------------|---------|
| Cartões da página inicial | 4 lado a lado | 1 por linha |
| Cartões do resultado (empate) | Lado a lado | Um embaixo do outro |

---

## 🛠️ Tecnologias

- HTML5
- CSS3
- JavaScript (ES6), sem bibliotecas
