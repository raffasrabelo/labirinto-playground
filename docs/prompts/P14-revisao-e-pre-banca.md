# P14 · Revisão do texto e apresentação da pré-banca

| Campo | Valor |
|---|---|
| Data | 30/11/2026 |
| Sprint | S4 |
| Item(ns) do backlog | T-13 (revisão), T-14 (apresentação) |
| Autor do prompt | Rafael |
| Ferramenta / modelo | Claude Code (Claude Opus 5.5) |

## Prompt enviado

```text
Vamos fazer uma revisão sobre o que já escrevemos até agora buscando pontos para corrigirmos
contradições, gramática, sintaxe, estrutura e páginas dos índices. Me ajude montando uma
apresentação preliminar para fazermos uma pré-banca. Alguns detalhes:

TCC Anotações- Não colocar no slide o que não está no texto
- Eixo teórico: principais autores que citam assuntos que vamos trabalhar na pesquisa
- Trazer estrutura da apresentação no início (o que será apresentado)
```

## Parte 1 · Revisão do texto

- **Arquivo revisado:** `TCC_Arielce_Rafael_modulos.docx`. No Drive não havia versão mais
  recente.
- **Resultado:** [12 · Revisão para a pré-banca](../12-revisao-pre-banca.md), com 43 itens em 5
  grupos (estrutura, índices, coerência, citações e referências, gramática), cada um com local,
  problema e correção sugerida.
- **Principais achados:**
  - **Faltam elementos:** Sumário vazio, Conclusão, Resumo e Abstract vazios, e folha de
    aprovação ausente. Há também um título vazio antes das Referências.
  - **Contradição principal:** o objetivo específico 2 e a seção 2.3 dizem que a interface é
    feita em Pygame. Os Resultados e a Figura 1 mostram que a interface é HTML/CSS/JS e que o
    Pygame só desenha o labirinto.
  - **Referências:** três obras citadas sem referência (Goulart et al., 2019; Python Software
    Foundation, 2026; Pygame Community, 2026). A lista está fora da ordem alfabética, e duas
    entradas trazem o título do link no lugar da URL.
  - **Lacuna de conteúdo:** o Referencial teórico não trata dos algoritmos, embora a 3.1
    prometa esse levantamento. Os autores de visualização só aparecem na Discussão.
- **Correções no .docx:** nenhuma foi aplicada. A lista é para a equipe decidir e corrigir.
- **Páginas dos índices:** não puderam ser calculadas, porque não há Word instalado aqui. O
  documento orienta a gerar o Sumário automático e preencher a Lista de Figuras por último.

## Parte 2 · Apresentação da pré-banca

- **Link:** <https://claude.ai/artifact/AzhAywXqSsKHjGk7bV9aPD>. Está privado; para outras
  pessoas abrirem, é preciso compartilhar pelo menu *Share*. Exporta para PowerPoint e PDF.
- **23 slides em seis partes:**
  - **Estrutura da apresentação:** no slide 2, como pedido.
  - **01 Contexto e problema:** evasão e dificuldades, com os dados de Vieira et al. (2015) em
    gráfico.
  - **02 Questão de pesquisa e objetivos.**
  - **03 Eixo teórico:** dois slides com os autores do texto, agrupados por assunto:
    - evasão e ensino;
    - jogos e Python;
    - visualização;
    - ferramentas correlatas;
    - tecnologias;
    - método.
  - **04 Metodologia:** classificação da pesquisa, algoritmos, Scrum e arquitetura (Figura 1).
  - **05 Resultados:** evolução das versões, interface, Dijkstra e Backtracking, Q-Learning e
    o seletor "Visualizar no labirinto".
  - **06 Discussão:** taxonomia de Naps, dados dos dez labirintos, trabalhos correlatos,
    corretude do Q-Learning, limitações e trabalho futuro.
- **Regra "só o que está no texto":** cada número, autor e afirmação dos slides foi tirado do
  .docx. As notas do apresentador indicam a seção de origem de cada slide.
- **O que ficou de fora:** como a Conclusão ainda não existe, a apresentação termina nas
  limitações e no trabalho futuro da seção 4.1, sem slide de conclusões.
- **Verificação:** os slides foram renderizados e conferidos. Na conferência foram corrigidos
  quatro problemas:
  - a figura da arquitetura passava do rodapé;
  - o texto ao lado do celular ficou espremido;
  - "γ" virava "Γ" nos rótulos em maiúsculas;
  - as barras do slide 4 usavam escalas diferentes em cada gráfico.

## Revisão da equipe
- Aceito:
- Alterado:
- Rejeitado:

## Evidências
- [12-revisao-pre-banca.md](../12-revisao-pre-banca.md)
- Apresentação: <https://claude.ai/artifact/AzhAywXqSsKHjGk7bV9aPD>
