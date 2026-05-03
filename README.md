#ExamRank03

# 🟢 filter — Guia por Etapas de Aprendizado

## 📌 Objetivo geral

Criar um programa que:

- Lê dados da entrada padrão (`stdin`)
- Aplica um filtro (condição)
- Escreve o resultado na saída padrão (`stdout`)

---

# 🧩 Etapa 1 — Entender entrada e saída

### 🎯 Objetivo

Perceber como ler e escrever sem usar funções proibidas.

### 📖 Conceito

- `read(0, buffer, size)` → lê do teclado/pipe
- `write(1, buffer, size)` → escreve no terminal

### 🧠 Essência

> O programa não sabe o tamanho do input → tens que ler em blocos

---

# 🧩 Etapa 2 — Loop de leitura

### 🎯 Objetivo

Ler continuamente até acabar o input.

### 📖 Conceito

- `read` retorna:
  - > 0 → bytes lidos
  - 0 → fim (EOF)
  - -1 → erro

### 🧠 Essência

> Continuar enquanto houver dados

---

# 🧩 Etapa 3 — Processar byte a byte

### 🎯 Objetivo

Analisar cada caractere individualmente.

### 📖 Conceito

- Percorrer buffer com `while`
- Trabalhar com `char`

### 🧠 Essência

> O filtro acontece em cada caractere (ou linha)

---

# 🧩 Etapa 4 — Aplicar o filtro

### 🎯 Objetivo

Definir a regra do exercício.

### 📖 Exemplos de filtro

- Mostrar apenas letras
- Remover espaços
- Converter minúsculas → maiúsculas
- Filtrar por um caractere específico

### 🧠 Essência

> `if (condição) → write`

---

# 🧩 Etapa 5 — Escrita controlada

### 🎯 Objetivo

Escrever apenas o que passou no filtro.

### 📖 Conceito

- `write` recebe:
  - fd (1)
  - endereço do char
  - número de bytes (geralmente 1)

### 🧠 Essência

> Só imprime o que interessa

---

# 🧩 Etapa 6 — Gestão de buffer

### 🎯 Objetivo

Evitar erros comuns ao usar `read`

### ⚠️ Problemas comuns

- Assumir que o buffer termina com `\0`
- Ignorar o número de bytes lidos
- Ler lixo de memória

### 🧠 Essência

> Usa sempre o retorno de `read`

---

# 🧩 Etapa 7 — Casos limite

### 🎯 Objetivo

Garantir robustez

### ⚠️ Casos importantes

- Input vazio
- Apenas caracteres inválidos
- Input muito grande
- Mistura de caracteres válidos/ inválidos

### 🧠 Essência

> O programa não deve falhar em nenhum input

---

# 🧩 Etapa 8 — Estrutura final esperada

### 🧠 Fluxo completo

1. Criar buffer
2. Loop com `read`
3. Iterar no buffer
4. Aplicar filtro (`if`)
5. Escrever resultado

---

# 🚀 Resumo Final

O exercício `filter` testa:

- IO de baixo nível (`read` / `write`)
- Loops com `while`
- Condições simples
- Manipulação de caracteres

### 🎯 Ideia-chave

> Ler → analisar → decidir → escrever

---

# 💭 Dica para o Exam

Começa sempre por:

1. Fazer o loop de `read`
2. Confirmar que estás a imprimir tudo
3. Depois aplica o filtro

👉 Primeiro faz funcionar, depois refina
