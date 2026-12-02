# P21 · Marca do IFSULDEMINAS no cabeçalho e no rodapé do site

| Campo | Valor |
|---|---|
| Data | 02/12/2026 |
| Sprint | S4 |
| Item(ns) do backlog | T-19 |
| Autor do prompt | Rafael |
| Ferramenta / modelo | Claude Code (Claude Opus 5.5) |

## Prompt enviado

```text
quero aplicar a logo do IFSULDEMINAS tanto no cabeçalho quanto no rodapé do site. E, se for
adequado, os nomes dos desenvolvedores no rodapé

https://portal.mch.ifsuldeminas.edu.br/marca-ofi
```

## Decisões da equipe

- **Marca usada:** a versão horizontal colorida do Campus Machado ("Instituto Federal · Sul de
  Minas Gerais · Campus Machado"), baixada da página Marca Oficial do portal do campus.
- **Rodapé:** autores e orientador.
- **Versão no rodapé:** o "v0.4.1" saiu, como no TCC e na apresentação (P19).

## Regras do Manual de Aplicação da Marca IF (2015) seguidas

| Regra | Página | Como ficou no site |
|---|---|---|
| Símbolo com no mínimo 30 px de altura | 13 | 40 px no cabeçalho; 34 a 44 px no rodapé, conforme a tela |
| Área livre de 1 módulo x em volta da marca | 12 | x ≈ 20,5% da altura da arte (≈ 8 px com 40 px) |
| 3 módulos x entre a marca IF e outra marca | 18 | 28 px até a marca do projeto no cabeçalho; 32 px até o texto no rodapé |
| Em fundos coloridos, marca sobre base branca | 19 | cabeçalho e rodapé com fundo branco |
| Não alterar cores, proporções nem aplicar moldura | 17 | imagem oficial, só sem a borda transparente |

## O que mudou

- **`web/src/img/ifsuldeminas-campus-machado.png`:** a marca oficial (1275 × 352 px, 23 KB).
- **`tools/build_web.py`:** imagens de `web/src/img/` entram embutidas no HTML (data URI), porque o
  pygbag publica só o template e o pacote do app.
- **Cabeçalho:** marca IF à esquerda, com link para o portal do campus, separada da marca do projeto
  por um fio vertical.
  - Para a barra continuar em uma linha no computador, o subtítulo quebra em duas linhas e, entre
    1181 e 1499 px de largura, o ícone quadrado do projeto não aparece.
  - No celular, ficam a marca IF e o título.
- **Rodapé:** marca IF, mais duas linhas:
  - "Desenvolvido por Arielce José Pereira Junior e Rafael da Silva Rabelo · Orientação: Prof. Dr.
    Matheus Eloy Franco";
  - "Trabalho de Conclusão de Curso · Sistemas de Informação · IFSULDEMINAS, Campus Machado ·
    código-fonte".

## Conferência

- **Servidor local (pygbag):** cabeçalho e rodapé conferidos em 1280, 1366, 1440, 1536 e 1920 px
  de largura e no celular (375 px).
  - No computador, a página continua sem rolagem.
  - A barra superior tem a mesma altura de antes em todas as larguras (em 1280 px ela já ocupava
    duas linhas).
- **Erro 404 de `browserfs.min.js`:** já existia antes desta mudança.

## Revisão da equipe
- Aceito:
- Alterado:
- Rejeitado:

## Evidências
- Site: <https://raffasrabelo.github.io/labirinto-playground/> (após a publicação)
