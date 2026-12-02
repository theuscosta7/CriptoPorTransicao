# Criptografia por Transposição de Colunas

Aplicação web (React + Vite + Tailwind CSS) que implementa a cifra de transposição por colunas — **Grupo 1** da disciplina de Criptografia em Sistemas Computacionais.

## Como funciona

1. O texto é distribuído em linhas, da esquerda para a direita, com `C` colunas por linha (a última linha pode ficar incompleta).
2. A **chave** é uma permutação de `1..C` que indica a **ordem de leitura** das colunas (não a ordem de preenchimento).
3. Cada coluna é lida de cima para baixo, na ordem da chave, e os caracteres são concatenados **sem separadores e sem padding**.

### Exemplo

Texto `ABCDEFGHIJ`, `C = 4`, chave `3,1,4,2`:

```
A B C D
E F G H
I J
```

Coluna 3 = `CG`, coluna 1 = `AEI`, coluna 4 = `DH`, coluna 2 = `BFJ` → **`CGAEIDHBFJ`**

## Validações

- `C` deve ser um inteiro positivo.
- A chave deve ter exatamente `C` números, distintos e entre `1` e `C`, separados por vírgula.
- Erros são exibidos de forma explícita na interface.
- O texto original é preservado literalmente (espaços, acentos, maiúsculas/minúsculas e Unicode); nenhum `trim` é aplicado.

## Interface

- Entradas: texto original, número de colunas e chave.
- Saída: texto cifrado, chave utilizada, botão de copiar e visualização da grade (com `␣` para espaço e `∅` para célula vazia).
- Atalhos com casos de teste pré-carregados.

## Estrutura

```
src/
├── App.jsx                       # Interface
├── utils/transpositionCipher.js  # Lógica: validarParametros e cifrarTransposicao
├── main.jsx
└── index.css
```

## Executando

Requer Node.js.

```bash
npm install
npm run dev      # servidor de desenvolvimento
npm run build    # build de produção
npm run preview  # pré-visualiza o build
npm run lint     # oxlint
```

## Tecnologias

React 19, Vite, Tailwind CSS 4, Oxlint.
