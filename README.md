# Pokémon Platinum — Guia & Detonado

Documentação interativa construída com [Mintlify](https://mintlify.com) para servir como um guia completo de **Pokémon Platinum (Nintendo DS)** em PT-BR.

O projeto traz um detonado de campanha capítulo a capítulo, páginas de chefes/Liga Pokémon, pós-jogo, lendários e referências rápidas (TMs/HMs, evoluções e itens).

## Visão geral

- **Idioma:** Português (PT-BR)
- **Plataforma:** Mintlify (`docs.json` v2, tema `mint`)
- **Foco:** consulta rápida durante a jogatina + leitura guiada por progresso
- **Visual:** flat design com paleta pastel e navegação por marcos

## Estrutura do conteúdo

A navegação está organizada em grupos no `docs.json`:

- **Comece aqui**
  - `index.mdx` — visão geral, rastreador da campanha e atalhos
  - `mecanicas-e-iniciais.mdx` — iniciais, equipe e utilitários
- **Campanha principal** (`campanha/`)
  - Capítulos 1–8, do início em *Twinleaf Town* até a *Pokémon League*
- **Chefes e Liga Pokémon** (`chefes/`)
  - Líderes de ginásio, Team Galactic e Elite Four/Cynthia
- **Pós-jogo** (`pos-jogo/`)
  - Battle Frontier, Stark Mountain e Pokémon lendários
- **Referência rápida** (`referencia/`)
  - TMs/HMs, evoluções especiais e itens-chave/dicas

## UX e navegação

O projeto foi ajustado para funcionar bem como site publicado (estático):

- **Rastreador de progresso na home:** tabela com marcos e links para o capítulo certo.
- **Barra de progresso por capítulo:** indica em que ponto da campanha o leitor está.
- **Checkpoint ao final de cada capítulo:** resume o marco concluído e aponta o próximo passo.
- **Tabelas e blocos padronizados:** melhor alinhamento, leitura e consistência visual.
- **Imagens/sprites:** uso de sprites/artwork públicos da PokéAPI para reforço visual.

> Observação: checkboxes de Markdown não são interativos após a publicação no Mintlify. Por isso, o progresso foi implementado como rastreador visual/navegacional.

## Convenções de conteúdo

- Texto explicativo em **PT-BR**.
- Nomes oficiais mantidos em **inglês** para:
  - golpes (ex.: *Earthquake*, *Ice Beam*)
  - itens/TMs/HMs (ex.: *Super Repel*, *TM26 Earthquake*)
  - habilidades e naturezas (ex.: *Intimidate*, *Adamant*)
  - locais/regiões (ex.: *Twinleaf Town*, *Distortion World*)
- Páginas em `.mdx` com componentes Mintlify (`Card`, `Columns`, `Steps`, `Tabs`, `Accordion`, `Note`, `Warning`, `Check`).

## Desenvolvimento local

### Pré-requisito

- Node.js/npm
- Mintlify CLI (global ou via `npx`)

Instalação global (opcional):

```bash
npm i -g mint
```

### Rodar o preview

Na raiz do projeto (onde está o `docs.json`):

```bash
mint dev
```

Ou sem instalação global:

```bash
npx mint@latest dev
```

Preview local padrão: `http://localhost:3000` (ou a porta exibida no terminal).

## Validação

Antes de publicar/abrir PR, valide conteúdo e links:

```bash
npx mint@latest validate
npx mint@latest broken-links
```

## Estrutura do repositório

```text
.
├── docs.json
├── index.mdx
├── mecanicas-e-iniciais.mdx
├── campanha/
├── chefes/
├── pos-jogo/
├── referencia/
├── logo/
└── favicon.svg
```

## Publicação

Com o repositório conectado ao dashboard da Mintlify, alterações enviadas para a branch configurada são publicadas automaticamente.

## Aviso

Projeto de fã, sem afiliação com Nintendo, Game Freak ou The Pokémon Company.  
Pokémon e nomes relacionados são marcas de seus respectivos proprietários.
