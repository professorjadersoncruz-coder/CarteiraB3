# CarteiraB3 — Gestão e Análise de Investimentos

## 1. Proposta

O **CarteiraB3** é uma aplicação Web destinada à gestão e análise de investimentos pessoais em ações e fundos imobiliários negociados na B3.

A aplicação permitirá que o usuário registre suas operações de compra e venda de ativos e, a partir dessas informações, acompanhe de forma organizada a composição, a evolução e o desempenho de sua carteira.

Além do registro das operações, o sistema disponibilizará relatórios e indicadores calculados a partir dos dados registrados, permitindo identificar situações que possam merecer uma análise mais detalhada pelo investidor.

A aplicação terá como foco a **organização e análise das informações financeiras do próprio usuário**, não tendo como objetivo substituir uma análise profissional ou fornecer recomendações personalizadas de investimento.

---

## 2. Problema

Investidores que realizam operações de compra e venda de ações e fundos imobiliários podem acumular uma quantidade significativa de informações ao longo do tempo.

Com o aumento da quantidade de operações, torna-se mais difícil acompanhar:

- quais ativos fazem parte da carteira;
- quantidade atual de cada ativo;
- preço médio de aquisição;
- valor investido;
- distribuição da carteira;
- histórico de operações;
- resultados obtidos nas operações;
- evolução das posições.

Essas informações podem acabar distribuídas entre planilhas, documentos e diferentes sistemas, dificultando uma visão consolidada da situação financeira do investidor.

O CarteiraB3 pretende centralizar essas informações em uma única aplicação, permitindo que as operações registradas sejam utilizadas para gerar uma visão consolidada da carteira.

---

## 3. Público-alvo

O público-alvo são pessoas físicas que investem ou desejam acompanhar seus investimentos em:

- ações negociadas na B3;
- fundos imobiliários negociados na B3.

A aplicação será especialmente útil para investidores que realizam operações periodicamente e desejam manter um histórico organizado de suas movimentações e acompanhar a evolução da própria carteira.

---

## 4. Objetivo

### 4.1 Objetivo principal

Desenvolver uma aplicação Web que permita ao usuário registrar suas operações de compra e venda de ações e fundos imobiliários e, a partir desses registros, acompanhar de forma organizada a composição, a evolução e o desempenho de sua carteira de investimentos.

### 4.2 Objetivos secundários

A aplicação deverá:

- manter o histórico das operações realizadas;
- calcular informações consolidadas sobre as posições do usuário;
- apresentar indicadores relacionados à carteira;
- disponibilizar relatórios para facilitar a análise das informações;
- identificar situações ou indicadores que possam ser relevantes para uma análise posterior do investidor.

---

## 5. Funcionalidades

A aplicação deverá possuir inicialmente as seguintes funcionalidades:

### 5.1 Cadastro e consulta de ativos

Manter informações dos ativos utilizados nas operações.

Cada ativo deverá possuir inicialmente:

- código de negociação (ticker);
- nome;
- tipo do ativo;
- situação de cadastro.

Os tipos inicialmente considerados serão:

- ação;
- fundo imobiliário.

### 5.2 Registro de operações

Permitir o registro de operações realizadas pelo usuário.

Uma operação deverá possuir, inicialmente:

- ativo;
- tipo da operação;
- data;
- quantidade;
- preço unitário;
- valor total.

Os tipos de operação inicialmente previstos serão:

- compra;
- venda.

### 5.3 Consulta do histórico de operações

Permitir consultar as operações já registradas.

A consulta deverá apresentar informações como:

- data;
- ativo;
- tipo da operação;
- quantidade;
- preço unitário;
- valor total.

### 5.4 Consolidação da carteira

Calcular a posição atual do usuário em cada ativo a partir das operações registradas.

Para cada posição deverão ser apresentadas informações como:

- ativo;
- quantidade atual;
- preço médio;
- valor investido;
- participação na carteira.

### 5.5 Dashboard

Disponibilizar uma visão geral da carteira contendo informações como:

- quantidade de ativos;
- valor total da carteira;
- principais posições;
- distribuição dos investimentos;
- indicadores relevantes.

### 5.6 Relatórios e indicadores

Disponibilizar relatórios baseados nos dados registrados pelo usuário.

Entre os relatórios previstos estão:

- composição da carteira;
- distribuição por tipo de ativo;
- histórico de operações;
- evolução das posições;
- resultados das operações;
- indicadores de concentração.

### 5.7 Identificação de situações relevantes

A aplicação poderá identificar situações que mereçam atenção do usuário, como:

- concentração elevada em determinado ativo;
- concentração elevada em determinado tipo de ativo;
- alterações relevantes na composição da carteira;
- outras situações identificadas a partir dos indicadores implementados.

Essas informações serão apresentadas como **indicadores ou alertas para análise**, e não como recomendações automáticas de compra ou venda.

---

## 6. Entidades e conceitos do domínio

### 6.1 Usuário

Pessoa que utiliza a aplicação para registrar e acompanhar sua carteira.

Um usuário poderá possuir diversas operações e posições.

### 6.2 Ativo

Instrumento financeiro negociado na B3 que poderá fazer parte da carteira.

No escopo inicial:

- ações;
- fundos imobiliários.

### 6.3 Operação

Movimentação realizada pelo usuário envolvendo determinado ativo.

Pode representar uma:

- compra;
- venda.

### 6.4 Posição

Situação consolidada de determinado ativo na carteira do usuário.

A posição será derivada das operações realizadas.

### 6.5 Carteira

Conjunto de posições pertencentes a um usuário.

A carteira será formada pela consolidação das operações registradas.

---

## 7. Interfaces previstas

### 7.1 Dashboard

Tela principal da aplicação após o acesso do usuário.

Apresentará:

- valor da carteira;
- quantidade de ativos;
- principais posições;
- distribuição;
- indicadores.

### 7.2 Histórico de operações

Tela destinada à consulta das operações.

Deverá permitir:

- consulta;
- filtragem;
- visualização;
- edição;
- exclusão.

### 7.3 Cadastro de operação

Tela destinada ao registro de uma nova operação.

Campos previstos:

- ativo;
- tipo;
- data;
- quantidade;
- preço unitário.

### 7.4 Carteira

Tela destinada à visualização das posições atuais.

Deverá apresentar:

- ativo;
- quantidade;
- preço médio;
- valor investido;
- participação.

### 7.5 Relatórios

Tela destinada à apresentação de análises consolidadas, podendo utilizar tabelas, gráficos e indicadores.

---

## 8. Operações previstas

As principais operações da aplicação serão:

1. Cadastrar uma operação de compra.
2. Cadastrar uma operação de venda.
3. Consultar operações.
4. Editar uma operação.
5. Excluir uma operação.
6. Consultar a posição de um ativo.
7. Consultar a composição da carteira.

A inclusão, alteração ou exclusão de uma operação deverá refletir na consolidação das posições correspondentes.

---

## 9. Tecnologias pretendidas

### 9.1 Cliente

Tecnologias inicialmente previstas:

- HTML5;
- CSS3;
- JavaScript;
- React.

A escolha poderá ser alterada durante o desenvolvimento.

### 9.2 Servidor

Tecnologias inicialmente previstas:

- Node.js;
- Express;
- JavaScript ou TypeScript;
- API REST;
- JSON.

### 9.3 Persistência

Será utilizado um banco de dados para armazenamento persistente das informações.

A princípio será utilizado um **banco de dados relacional**, cuja tecnologia específica será definida durante a implementação.

A escolha deverá considerar principalmente os relacionamentos entre:

- usuários;
- ativos;
- operações;
- posições.

---

## 10. Diagrama inicial

```text
┌──────────────────────┐
│       USUÁRIO        │
│                      │
│  Consulta carteira   │
│  Registra operações  │
│  Consulta relatórios │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│    FRONT-END WEB     │
│                      │
│ Dashboard            │
│ Operações            │
│ Carteira             │
│ Relatórios           │
└──────────┬───────────┘
           │
           │ HTTP / JSON
           ▼
┌──────────────────────┐
│       API REST       │
│                      │
│ Usuários             │
│ Ativos               │
│ Operações            │
│ Carteiras            │
│ Relatórios           │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│   REGRAS DE NEGÓCIO  │
│                      │
│ Consolidação         │
│ Preço médio          │
│ Posições             │
│ Indicadores          │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│     BANCO DE DADOS   │
│                      │
│ Usuários             │
│ Ativos               │
│ Operações            │
└──────────────────────┘
```

O diagrama representa a visão inicial da solução. A arquitetura poderá ser refinada durante as etapas posteriores.

---

## 11. Escopo inicial

### Dentro do escopo

- cadastro e identificação de ativos;
- registro de compras;
- registro de vendas;
- consulta de operações;
- edição de operações;
- exclusão de operações;
- consolidação de posições;
- cálculo de informações básicas da carteira;
- visualização da carteira;
- dashboard;
- relatórios básicos;
- indicadores de composição;
- indicadores de concentração.

### Fora do escopo inicial

- execução de ordens reais na bolsa;
- integração para envio de ordens à B3;
- movimentação de dinheiro;
- integração bancária;
- recomendações automáticas de compra ou venda;
- execução automática de estratégias;
- negociação automatizada;
- acompanhamento obrigatório em tempo real;
- integração obrigatória com uma corretora;
- declaração automática de imposto de renda;
- suporte inicial a todos os tipos de ativos financeiros.

Essas funcionalidades poderão ser consideradas futuramente, mas não fazem parte do escopo inicial.

---

## 12. Premissas e limitações

O sistema será inicialmente orientado às informações fornecidas pelo próprio usuário.

As operações deverão ser cadastradas pelo usuário ou posteriormente obtidas de uma fonte de dados definida durante a implementação.

A aplicação não executará operações financeiras reais.

Os indicadores apresentados serão instrumentos de organização e análise das informações da carteira, não constituindo recomendações personalizadas de investimento.

A disponibilidade de informações externas, como cotações e dados cadastrais dos ativos, poderá depender de uma fonte de dados ou API que será definida posteriormente.

---

## 13. Evolução prevista

O projeto será desenvolvido de forma incremental.

A evolução prevista é:

1. estruturação das interfaces com HTML semântico;
2. estilização e responsividade com CSS;
3. implementação de interatividade com JavaScript;
4. modularização e comunicação assíncrona;
5. implementação da API REST;
6. persistência em banco de dados;
7. organização arquitetural;
8. implementação do front-end com framework moderno;
9. integração completa entre front-end, API e banco;
10. revisão, documentação, testes e preparação da versão final.

O objetivo é que cada etapa acrescente uma capacidade relevante ao mesmo sistema.

---

## 14. Limitações conhecidas

Nesta versão inicial ainda não estão definidas:

- a tecnologia específica do banco de dados;
- a fonte externa para dados de ativos;
- a estratégia de obtenção de cotações;
- a fórmula definitiva de todos os indicadores;
- os mecanismos de autenticação;
- a arquitetura final do servidor.

Essas decisões serão refinadas durante o desenvolvimento.

---

## 15. Critérios de sucesso da proposta

A proposta será considerada bem-sucedida se permitir desenvolver uma aplicação Web funcional capaz de:

- registrar operações;
- consolidar posições;
- apresentar a carteira;
- gerar relatórios;
- apresentar indicadores;
- evoluir progressivamente conforme os conteúdos da disciplina;
- manter separação adequada entre interface, servidor, regras de negócio e persistência.