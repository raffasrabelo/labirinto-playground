# P19 · Retirada das versões da aplicação do texto, da apresentação e do roteiro

| Campo | Valor |
|---|---|
| Data | 30/11/2026 |
| Sprint | S4 |
| Item(ns) do backlog | T-17, T-18 |
| Autor do prompt | Rafael |
| Ferramenta / modelo | Claude Code (Claude Opus 5.5) |

## Prompt enviado

```text
queremos tirar todas as citações sobre as versões da aplicação, do texto e da apresentação.
Portanto, tire a parte de evolução pra gente e atualize o documento pra gente. Estou te enviando
a versão final em pdf
```

## Ponto de partida

- **PDF da equipe:** `TCC_Arielce_Rafael.docx.pdf`.
- **Única diferença em relação ao `TCC_Arielce_Rafael_final.docx` do P17:** a banca preenchida na
  folha de aprovação.
- **Banca incorporada:** Prof. Dr. Emerson Assis de Carvalho e Prof. Dr. Matheus Guedes Vilas Boas,
  ambos do IFSULDEMINAS, Campus Machado. No PDF estava "Prof. Dr" sem ponto; o ponto foi
  acrescentado.

## Texto do TCC (`TCC_Arielce_Rafael_final.docx`, atualizado)

| Onde | Antes | Depois |
|---|---|---|
| Legendas das Figuras 2 a 13 e Lista de Figuras | "Figura 2 – Versão 0.4.1: algoritmo de Dijkstra..." | "Figura 2 – Algoritmo de Dijkstra..." |
| Figura 14 e Lista de Figuras | "Interface do Labirinto Playground (versão 0.4.1) com as áreas..." | "Interface do Labirinto Playground com as áreas..." |
| Resultados, 2º parágrafo | "reformulada na versão 0.2", mais a lista das versões 0.3 a 0.4.1 e "a versão atual (0.4.1)" | "a interface foi reformulada: [...]. A plataforma, apresentada nas figuras desta seção, está disponível publicamente em [...]". A lista de versões saiu. |
| Resultados, 2º parágrafo | "a partir do qual cada nova versão é testada e publicada automaticamente" | "a partir do qual a plataforma é testada e publicada automaticamente" |
| Resultados, parágrafo do Q-Learning | "O Q-Learning, incorporado na versão 0.3, é apresentado..." | "O Q-Learning é apresentado..." |
| 3.1, parágrafo do estudo de caso | "o backlog do produto, as versões publicadas e os prompts documentados" | "o backlog do produto, o histórico de publicações da plataforma e os prompts documentados" |
| Apêndice A, 1º parágrafo | "o uso da versão 0.4.1 do Labirinto Playground" | "o uso do Labirinto Playground" |

- **Conferência:** não sobrou nenhum número de versão no texto. A palavra "conversão", na 2.3, não
  é menção a versão.
- **Páginas:** remedidas no Google Docs, sem nenhuma mudança. A cópia temporária foi para a
  lixeira.

## Apresentação

Link: <https://claude.ai/artifact/AzhAywXqSsKHjGk7bV9aPD>. Passou a ter **23 slides**.

- **Slide "Uma versão por Sprint":** removido. A seção de Resultados agora começa no slide da
  interface. O endereço do site e do código continua no slide de encerramento.
- **Roteiro (slide 2):** a parte 05 passou de "Evolução da plataforma e execução dos três
  algoritmos" para "A plataforma e a execução dos três algoritmos".
- **Metodologia:** "versões publicadas" passou a "histórico de publicações da plataforma", como no
  texto.
- **Nota do slide do Scrum:** "o orientador validou o que foi entregue", no lugar de "validou a
  versão".

## Roteiro da defesa

Link: <https://claude.ai/artifact/WZGEHNxf3L5nAoMdB86CXv>.

- **Linha da Evolução:** removida. Os slides seguintes foram renumerados.
- **Tempos novos:**

  | Bloco | Quem | Slides | Tempo |
  |---|---|---|---|
  | 1 | Arielce | 1 a 11 | 7 min 30 s |
  | 2 | Rafael | 12 a 20 | 7 min 30 s |
  | 3 | Arielce | 21 a 23 | 2 min 15 s |
  | Total | | 23 slides | 17 min 15 s (folga de 2 min 45 s) |

- **Passagem do bloco 1:** dizia "chegamos à versão 0.4.1" e agora diz "chegamos à plataforma".
- **Marco de tempo:** o fim do bloco 2 passou a ser aos 15 min.
- **Slides a encurtar se houver atraso:** passaram a ser o 18 e o 19.

## Revisão da equipe
- Aceito:
- Alterado:
- Rejeitado:

## Evidências
- `TCC_Arielce_Rafael_final.docx` (pasta do TCC, fora do git)
- Apresentação: <https://claude.ai/artifact/AzhAywXqSsKHjGk7bV9aPD>
- Roteiro: <https://claude.ai/artifact/WZGEHNxf3L5nAoMdB86CXv>
