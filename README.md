# Lista Nomes

Página simples de pesquisa e listagem de nomes, feita com HTML, CSS e JavaScript puros como exercício de manipulação do DOM.

## Funcionalidades

- **Carregar**: exibe todos os nomes de uma lista fixa definida no código
- **Pesquisar**: busca um nome digitado (sem diferenciar maiúsculas de minúsculas e ignorando espaços nas pontas) e mostra o resultado, ou "Nome não encontrado"

A lista de nomes é um array em `js/script.js`; não há backend nem persistência.

## Estrutura

```text
.
├── index.html
├── css/style.css
└── js/script.js
```

## Como executar

Não há dependências nem etapa de build. Abra `index.html` no navegador ou sirva a pasta:

```bash
python3 -m http.server 8000
```

Depois acesse `http://localhost:8000`.

## Tecnologias

HTML5, CSS3 e JavaScript.
