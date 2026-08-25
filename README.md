# CarteiraB3

**Gestão e Análise de Investimentos**

Aplicação Web para gerenciamento e análise de uma carteira pessoal de ações e fundos imobiliários negociados na B3.

> **Status:** Projeto em desenvolvimento

---

## Sobre o projeto

O **CarteiraB3** tem como objetivo auxiliar investidores pessoa física a organizar e analisar suas operações de compra e venda de ações e fundos imobiliários.

A aplicação permitirá registrar as operações realizadas pelo usuário e utilizar esses dados para consolidar automaticamente as posições da carteira.

A partir das informações registradas, o sistema deverá apresentar:

- composição da carteira;
- posições atuais;
- histórico de operações;
- indicadores;
- relatórios;
- informações sobre concentração e distribuição dos investimentos.

O projeto será desenvolvido de forma incremental ao longo da disciplina **Tecnologia de Construção de Software I**.

---

## Problema

À medida que um investidor realiza operações de compra e venda, torna-se mais difícil manter uma visão consolidada de sua carteira.

Informações como quantidade atual de cada ativo, preço médio, valor investido, distribuição da carteira e histórico de operações podem ficar dispersas em planilhas ou diferentes sistemas.

O CarteiraB3 pretende centralizar essas informações e transformá-las em uma visão organizada da carteira do usuário.

---

## Objetivo

Permitir que o usuário registre suas operações de compra e venda de ações e fundos imobiliários e acompanhe, a partir delas, a composição, a evolução e o desempenho de sua carteira.

O sistema também deverá disponibilizar indicadores e relatórios que auxiliem o usuário na análise das próprias informações financeiras.

> O CarteiraB3 é uma ferramenta de organização e análise de informações. Seus indicadores não constituem recomendações personalizadas de investimento.

---

## Principais funcionalidades

### Operações

- Cadastro de compras;
- Cadastro de vendas;
- Consulta do histórico;
- Edição de operações;
- Exclusão de operações;
- Filtros de operações.

### Carteira

- Consolidação das posições;
- Cálculo de quantidade atual;
- Cálculo de preço médio;
- Valor investido;
- Distribuição da carteira;
- Participação dos ativos.

### Relatórios

- Composição da carteira;
- Distribuição por tipo de ativo;
- Histórico de operações;
- Evolução das posições;
- Resultados das operações;
- Indicadores de concentração.

### Indicadores

A aplicação poderá identificar situações relevantes, como:

- concentração elevada em determinado ativo;
- concentração elevada em determinado tipo de ativo;
- alterações relevantes na composição da carteira.

---

## Domínio

Os principais conceitos do sistema são:

```text
Usuário
   │
   └── possui
          │
          ▼
       Carteira
          │
          └── contém
                 │
                 ▼
              Posições
                 │
                 └── referenciam
                        │
                        ▼
                      Ativo

Usuário
   │
   └── registra
          │
          ▼
       Operações
          │
          └── referenciam
                 │
                 ▼
               Ativo
```

### Entidades principais

- **Usuário** — pessoa que utiliza o sistema.
- **Ativo** — ação ou fundo imobiliário.
- **Operação** — compra ou venda realizada pelo usuário.
- **Posição** — quantidade e informações consolidadas de um ativo.
- **Carteira** — conjunto de posições do usuário.

---

## Tecnologias

### Front-end

Tecnologias inicialmente previstas:

- HTML5;
- CSS3;
- JavaScript;
- React.

### Back-end

Tecnologias inicialmente previstas:

- Node.js;
- Express;
- JavaScript/TypeScript;
- API REST;
- JSON.

### Banco de dados

Será utilizado um banco de dados relacional.

A tecnologia específica será definida durante a implementação.

---

## Arquitetura inicial

A visão inicial da aplicação é:

```text
┌─────────────────────┐
│      Front-end      │
│                     │
│ React / HTML / CSS  │
└──────────┬──────────┘
           │
           │ HTTP / JSON
           ▼
┌─────────────────────┐
│       API REST      │
│                     │
│ Node.js / Express   │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│   Regras de negócio │
│                     │
│ Carteira            │
│ Operações           │
│ Indicadores         │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│    Banco de dados   │
└─────────────────────┘
```

A arquitetura será refinada conforme o projeto evoluir.

---

## Estrutura prevista do projeto

A estrutura poderá evoluir ao longo das etapas. Inicialmente, será adotada uma organização semelhante a:

```text
carteirab3/
│
├── docs/
│   ├── proposta.md
│   └── diagrama-inicial.*
│
├── client/
│
├── server/
│
├── README.md
│
└── .gitignore
```

A estrutura definitiva será definida conforme as tecnologias e decisões arquiteturais adotadas durante o desenvolvimento.

---

## Escopo inicial

### Incluído

- cadastro de ativos;
- registro de compras;
- registro de vendas;
- consulta de operações;
- edição de operações;
- exclusão de operações;
- consolidação de posições;
- visualização da carteira;
- dashboard;
- relatórios;
- indicadores de composição;
- indicadores de concentração.

### Não incluído inicialmente

- execução de ordens reais;
- integração para envio de ordens à B3;
- integração bancária;
- movimentação financeira;
- negociação automatizada;
- recomendações automáticas de investimento;
- declaração automática de imposto de renda;
- suporte inicial a todos os tipos de ativos financeiros.

---

## Desenvolvimento por etapas

O projeto será desenvolvido incrementalmente.

| Etapa | Objetivo |
|---|---|
| 01 | Proposta e especificação |
| 02 | Protótipo estrutural com HTML semântico |
| 03 | Interface responsiva com CSS |
| 04 | Interatividade com JavaScript |
| 05 | Modularização e comunicação assíncrona |
| 06 | API REST |
| 07 | Persistência e CRUD com banco de dados |
| 08 | Organização arquitetural |
| 09 | Aplicação com framework front-end |
| 10 | Qualidade, versionamento e release candidate |

Cada etapa deverá representar uma evolução do mesmo projeto.

---

## Versionamento

O projeto utilizará Git durante todo o desenvolvimento.

As versões das etapas serão identificadas preferencialmente por tags:

```text
etapa-01
etapa-02
etapa-03
etapa-04
etapa-05
etapa-06
etapa-07
etapa-08
etapa-09
etapa-10
final
```

---

## Documentação

A documentação do projeto será mantida no diretório:

```text
/docs
```

A documentação inicial inclui:

```text
/docs/proposta.md
```

Novos documentos serão adicionados conforme as etapas do projeto forem concluídas.

---

## Execução

As instruções de instalação e execução serão adicionadas e atualizadas conforme as tecnologias forem implementadas.

A versão inicial do projeto ainda não possui uma aplicação executável completa.

Quando o front-end e o back-end forem implementados, esta seção deverá conter:

1. pré-requisitos;
2. instalação das dependências;
3. configuração das variáveis de ambiente;
4. configuração do banco de dados;
5. inicialização do servidor;
6. inicialização do cliente;
7. instruções para utilização da aplicação.

---

## Testes

Os procedimentos e evidências de testes serão documentados conforme as funcionalidades forem implementadas.

A aplicação deverá evoluir para possuir mecanismos que permitam verificar principalmente:

- validação das operações;
- consolidação das posições;
- cálculos;
- operações da API;
- persistência;
- integração entre front-end e back-end.

---

## Decisões e limitações

Algumas decisões ainda serão tomadas durante o desenvolvimento, incluindo:

- tecnologia específica do banco de dados;
- fonte de dados externos;
- estratégia para obtenção de cotações;
- fórmula dos indicadores;
- mecanismo de autenticação;
- arquitetura definitiva do servidor.

Essas decisões deverão ser registradas na documentação do projeto conforme forem tomadas.

---

## Responsabilidade sobre as informações

O CarteiraB3 tem finalidade exclusivamente educacional e de organização e análise de informações financeiras fornecidas pelo usuário.

Os indicadores e relatórios apresentados pela aplicação não constituem recomendação personalizada de investimento, oferta de valores mobiliários ou orientação financeira profissional.

---

## Licença

A licença do projeto será definida posteriormente.