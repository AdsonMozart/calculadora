# Calculadora :abacus:

Calculadora web com histórico de operações persistido no navegador, desenvolvida para praticar React, Hooks e Tailwind CSS em um único arquivo HTML.

## Decisoes Tecnicas :computer:

- Escolhi React com Hooks para gerenciar estado, ciclo de vida e compartilhamento de dados de forma simples e declarativa.
- Mantive o projeto em um unico arquivo `calculadora.html`, carregando as bibliotecas por CDN, sem build, Node ou instalacao de dependencias.
- Usei Context API para compartilhar o historico entre a calculadora e o painel de historico, evitando repassar props entre componentes.
- Isolei a logica da calculadora em um Hook customizado (`useCalculator`), separando regra de negocio da interface.
- Criei componentes reutilizaveis com variantes (`Text`, `Button`, `Card`), mantendo o visual consistente.
- Persisti o historico no `localStorage`, para que as operacoes continuem disponiveis ao recarregar a pagina.
- Estilizei tudo com Tailwind CSS v4 e design tokens definidos em `@theme` (cores, sombras, gradientes e fonte).
- Adicionei detalhes de interface: efeito hover 3D nos cards, fundo de grade animado em CSS puro e som ao passar o mouse nos botoes via Web Audio API.

---

## Stack :books:

- Frontend: React 18, Babel Standalone (JSX no navegador).
- Estilo: Tailwind CSS v4 (CDN), CSS puro (animacoes e mascaras).
- Fonte: Rubik (Google Fonts).
- Armazenamento: `localStorage`.
- Execucao: HTML estatico, sem build.

## React Hooks e Conceitos :hammer_and_wrench:

- `useState`: operacao atual, resultado e historico.
- `useEffect`: carrega o historico salvo do `localStorage` na montagem do componente.
- `useContext` e `createContext`: compartilham o historico entre componentes.
- Custom Hook: `useCalculator`.
- Componentes funcionais, composicao com `children` e props com `...spread`.
- Renderizacao condicional e listas com `map` e `key`.
- Eventos de mouse (`onMouseMove`, `onMouseLeave`, `onMouseEnter`).

## Principais Funcionalidades :computer_mouse:

- Operacoes de soma, subtracao, multiplicacao e divisao.
- Suporte a numeros decimais com virgula.
- Botoes `C` (limpar tudo) e `CE` (apagar o ultimo caractere).
- Continuacao de calculo a partir do ultimo resultado.
- Historico dinamico de operacoes e resultados.
- Historico persistido no `localStorage`.
- Cards com efeito hover 3D.
- Fundo animado em grade.
- Som de botao ao passar o mouse.

## Como Rodar Localmente :clipboard:

Nao ha instalacao. Basta abrir o arquivo no navegador:

```powershell
start calculadora.html
```

Ou use a extensao Live Server no VS Code. E necessario ter conexao com a internet para carregar as bibliotecas por CDN.

## Estrutura :file_folder:

```text
calculadora/
├── calculadora.html   # HTML, estilos e componentes React
└── README.md
```

## Limitacoes Conhecidas :warning:

- O calculo usa `eval`, adequado apenas para fins de estudo.
- React e Babel sao carregados no navegador, o que nao e recomendado para producao.
- O som so toca depois da primeira interacao do usuario com a pagina, por regra de autoplay dos navegadores.

---
Desenvolvido por **Adson Mozart Santos Paixão** :black_nib:
