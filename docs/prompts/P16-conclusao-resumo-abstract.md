# P16 · Conclusão, Resumo e Abstract

| Campo | Valor |
|---|---|
| Data | 30/11/2026 |
| Sprint | S4 |
| Item(ns) do backlog | T-13 (revisão: itens 1.2 e 1.3), T-16 |
| Autor do prompt | Rafael |
| Ferramenta / modelo | Claude Code (Claude Opus 5.5) |

## Prompt enviado

```text
Faça a conclusão e resumo/abstract
```

## O que foi feito

- **Arquivo gerado:** `TCC_Arielce_Rafael_conclusao.docx`, feito a partir de
  `TCC_Arielce_Rafael_modulos.docx`. Recebeu também todas as mudanças do
  [P15](P15-sumario-e-lista-de-figuras.md) (títulos, Sumário e Lista de Figuras). Passou na
  validação do esquema OOXML e fica fora do git.
- **Só o que está no texto:** cada afirmação vem de uma seção já escrita. A Conclusão não traz
  dado novo nem citação nova; só retoma Naps et al. (2003), da seção 4.1.

| Trecho | De onde vem |
|---|---|
| Evasão e dificuldades de abstração | Introdução, 2.1 e 2.2 |
| Objetivo geral e questão de pesquisa | 1.1.1 e fim da Introdução |
| Pesquisa aplicada, exploratória, bibliográfica e estudo de caso, *Scrum* com validação do orientador | 3.1 |
| Pygame só no labirinto e interface em HTML/CSS/JS | Resultados (1º e 2º parágrafos) e Figura 1 |
| Funções que emitem um evento a cada passo | 3.1, parágrafo da Figura 1 |
| Dez labirintos de 21 × 21 (Dijkstra × *Backtracking*) | 4.1, 1º parágrafo |
| γ = 0,99 (16 de 16), γ = 0,95 (0 de 8) e 31 × 31 com 200 episódios | 4.1, 3º parágrafo |
| Pilha de recursão, fila de prioridade, valores Q, V(s) e visitas | Resultados, Figuras 2 a 13 |
| Nível de alteração (Naps et al., 2003) | 4.1, 1º parágrafo |
| Exibição dos valores no labirinto, sugerida pelo orientador | Resultados, parágrafo da Figura 9 |
| Manual com sugestões de atividade | Apêndice A |
| Sem avaliação com estudantes; trabalho futuro | 4.1, 4º parágrafo |

## Resumo (307 palavras; a NBR 6028 pede de 150 a 500 em TCC)

A evasão nos cursos da área de tecnologia concentra-se nos primeiros semestres e está associada
às reprovações nas disciplinas introdutórias de algoritmos, nas quais os estudantes relatam
dificuldades de raciocínio lógico e de abstração. Diante desse cenário, este trabalho teve como
objetivo desenvolver uma plataforma web educacional interativa, estruturada em Python e baseada
na resolução gráfica de labirintos, para apoiar a aprendizagem e a visualização de algoritmos de
busca, otimização e inteligência artificial. Trata-se de uma pesquisa aplicada e exploratória,
conduzida por meio de pesquisa bibliográfica e de estudo de caso, com o desenvolvimento
organizado em Sprints do framework Scrum e validado com o orientador ao final de cada ciclo. O
resultado é o Labirinto Playground, que executa o Backtracking, o Dijkstra e o Q-Learning sobre
o mesmo labirinto, passo a passo, diretamente no navegador, por meio de WebAssembly, sem
necessidade de instalação. A interface, escrita em HTML, CSS e JavaScript, reúne os controles e
as métricas, enquanto o Pygame desenha o labirinto; o estudante pode alterar o labirinto, a
proporção de lama e os parâmetros de cada algoritmo e observar imediatamente as consequências.
Em dez labirintos de 21 × 21 células, o Dijkstra encontrou sempre o caminho de menor custo,
enquanto o Backtracking expandiu menos células, mas produziu caminhos em média mais caros. No
Q-Learning, a política aprendida foi conferida com o caminho ótimo do Dijkstra: com fator de
desconto de 0,99, o agente encontrou o caminho de menor custo em todos os 16 labirintos
testados; com 0,95, não aprendeu o caminho, comportamento que se tornou um experimento didático
sobre esse parâmetro. Conclui-se que a plataforma reproduz fielmente o comportamento dos três
algoritmos e torna visíveis conceitos abstratos, como a pilha de recursão, a fila de prioridade
e os valores aprendidos pelo agente; seu efeito sobre a aprendizagem, entretanto, ainda precisa
ser avaliado com estudantes ingressantes.

**Palavras-chave:** Ensino de algoritmos; Visualização de algoritmos; Aprendizado por reforço; Labirinto; WebAssembly.

## Abstract (285 palavras)

Dropout in technology programs is concentrated in the first semesters and is associated with
failure in introductory algorithm courses, in which students report difficulties with logical
reasoning and abstraction. In this context, this work aimed to develop an interactive
educational web platform, built in Python and based on the graphical solving of mazes, to
support the learning and visualization of search, optimization and artificial intelligence
algorithms. This is applied and exploratory research, conducted through bibliographic research
and a case study, with development organized in Sprints of the Scrum framework and validated
with the advisor at the end of each cycle. The result is Labirinto Playground, which runs
Backtracking, Dijkstra and Q-Learning on the same maze, step by step, directly in the browser
through WebAssembly, with no installation required. The interface, written in HTML, CSS and
JavaScript, holds the controls and metrics, while Pygame draws the maze; students can change the
maze, the proportion of mud and the parameters of each algorithm and immediately observe the
consequences. In ten 21 × 21 mazes, Dijkstra always found the lowest-cost path, while
Backtracking expanded fewer cells but produced paths that were more expensive on average. For
Q-Learning, the learned policy was checked against Dijkstra's optimal path: with a discount
factor of 0.99, the agent found the lowest-cost path in all 16 mazes tested; with 0.95, it did
not learn the path, a behavior that became a teaching experiment on this parameter. It is
concluded that the platform faithfully reproduces the behavior of the three algorithms and makes
abstract concepts visible, such as the recursion stack, the priority queue and the values
learned by the agent; its effect on learning, however, still needs to be evaluated with first-
year students.

**Keywords:** Algorithm teaching; Algorithm visualization; Reinforcement learning; Maze; WebAssembly.

## 5 Conclusão (645 palavras, cinco parágrafos)

| § | Conteúdo |
|---|---|
| 1 | Problema, objetivo e o que foi entregue |
| 2 | Cada objetivo específico, na ordem da seção 1.1.2 |
| 3 | Resposta à questão de pesquisa |
| 4 | Processo (*Sprints* e validações) |
| 5 | Limitações e trabalho futuro |

**§1.** Este trabalho partiu da constatação de que a evasão nos cursos de tecnologia está fortemente
associada às reprovações nas disciplinas iniciais de algoritmos, nas quais o alto nível de
abstração exigido figura entre as principais dificuldades relatadas pelos estudantes. Com o
objetivo de apoiar a aprendizagem desses conteúdos, foi desenvolvido o Labirinto Playground, uma
plataforma web educacional que executa o Backtracking, o Dijkstra e o Q-Learning sobre
labirintos em grade e mostra, passo a passo, o que cada algoritmo faz. A plataforma está
disponível publicamente, pode ser usada no navegador do computador ou do celular, sem
instalação, e é acompanhada de um manual de uso (Apêndice A) com sugestões de atividades para
cada algoritmo.

**§2.** Os objetivos específicos foram atendidos. O levantamento bibliográfico, apresentado no capítulo
2, reuniu as evidências sobre a evasão e sobre as dificuldades no ensino de algoritmos que
fundamentaram a proposta. A interface e a mecânica de geração dos labirintos foram construídas
inicialmente apenas com o Pygame; como o resultado não atendia a um site educacional, a
interface foi reformulada, e o Pygame passou a desenhar somente o labirinto, enquanto os
controles e as métricas foram reconstruídos em HTML, CSS e JavaScript. Os três algoritmos foram
implementados como funções que emitem um evento a cada passo, o que permite pausar a execução,
avançar passo a passo e ajustar a velocidade sem alterar o próprio algoritmo. A adaptação para a
web, por meio de WebAssembly, permitiu executar o código em Python diretamente no navegador. Por
fim, a validação mostrou que os algoritmos respondem corretamente aos obstáculos e aos custos do
labirinto: o Dijkstra encontrou sempre o caminho de menor custo, e, com fator de desconto γ =
0,99, a política aprendida pelo Q-Learning coincidiu com esse caminho em todos os labirintos de
11 × 11 e 21 × 21 testados.

**§3.** Quanto à questão de pesquisa, os resultados indicam que um ambiente baseado em labirintos
contribui para reduzir as dificuldades de abstração ao tornar visível o que, em um terminal de
texto, permanece abstrato. No Backtracking, o estudante acompanha os retrocessos e o crescimento
da pilha de recursão; no Dijkstra, a fila de prioridade e a distância acumulada em cada célula;
no Q-Learning, a propagação do valor aprendido a partir do objetivo, as setas da política e os
valores Q de cada estado. Além disso, por permitir que o estudante altere o labirinto, a
semente, a proporção de lama e os parâmetros de cada algoritmo, a plataforma situa-se no nível
de alteração da taxonomia de engajamento de Naps et al. (2003). As próprias medições ilustram o
tipo de descoberta que esse engajamento favorece: a relação entre o esforço de busca do
Backtracking e a garantia de menor custo do Dijkstra, a diferença entre o caminho com menos
passos e o de menor custo quando há lama, e o efeito do fator de desconto sobre o aprendizado do
agente.

**§4.** O desenvolvimento iterativo, com validações junto ao orientador ao fim de cada Sprint, mostrou-
se adequado a uma ferramenta cujos requisitos evoluíram com o uso. Foi assim que surgiram a
reformulação da interface e a exibição, no próprio labirinto, dos valores calculados pelo
Q-Learning, sugerida pelo orientador.

**§5.** A principal limitação deste trabalho é que o efeito da plataforma sobre a aprendizagem ainda não
foi medido com estudantes: os resultados demonstram que a ferramenta reproduz fielmente o
comportamento dos três algoritmos, mas não que reduza, por si só, as dificuldades de abstração.
Além disso, nas grades maiores, o Q-Learning exige mais episódios de treinamento do que os 200
definidos por padrão para aprender o caminho de menor custo. Como trabalho futuro, propõe-se
avaliar a plataforma com estudantes ingressantes, por meio de atividades guiadas e de
questionário, de modo a verificar se o engajamento proporcionado pela manipulação dos labirintos
se traduz em ganho de aprendizagem e, em última instância, contribui para a permanência desses
estudantes nos cursos de tecnologia.

## Formatação

- **Resumo e Abstract:**
  - parágrafo único, justificado, espaçamento 1,5;
  - palavras-chave em negrito, separadas por ponto e vírgula e terminadas em ponto
    (NBR 6028);
  - estrangeirismos em itálico no Resumo.
- **Páginas novas:** "ABSTRACT" e "LISTA DE FIGURAS" passaram a começar em página nova. Antes
  dependiam de linhas em branco, que o texto novo empurraria para a página seguinte.
- **Conclusão:** mesmo parágrafo do corpo do texto, com recuo de primeira linha e espaçamento
  1,5. As linhas vazias do capítulo foram removidas.

## Páginas remedidas

- **Como:** pelo mesmo processo do P15. O .docx foi convertido numa cópia temporária no Google
  Drive e exportado em PDF, e as páginas foram lidas e conferidas numa segunda exportação. As
  duas cópias foram para a lixeira.
- **Resultado:** a Conclusão ocupa as páginas 29 e 30. O que mudou:

  | Entrada | Pág. |
  |---|---|
  | REFERÊNCIAS | 30 → 31 |
  | APÊNDICE A | 32 → 33 |
  | Figura 14 | 33 → 34 |
  | Figura 15 | 34 → 35 |

- **Pré-textuais:** o Resumo e o Abstract cabem numa página cada, e o resto não mudou.

Capturas: [Resumo](../img/tcc-resumo.png) · [Conclusão](../img/tcc-conclusao.png).

## Para a equipe conferir

- **Palavras-chave:** são uma sugestão, e o orientador pode preferir termos de um vocabulário
  controlado.
- **Itálico:** a Conclusão italiza *Backtracking*, *Q-Learning*, *Sprint*, *web*, *site* e
  *WebAssembly*, mas não Dijkstra, que é nome próprio. O resto do texto ainda é inconsistente
  (revisão, item 5.8).
- **Contradição a resolver:** o 2º objetivo específico ainda diz "utilizando a biblioteca
  Pygame" (revisão, item 3.1). A Conclusão conta a mudança de forma honesta: a interface
  começou só em Pygame e foi reformulada. Se o objetivo for reescrito, conferir se o 2º
  parágrafo da Conclusão continua coerente.
- **Mudança de páginas:** a folha de aprovação ainda falta e vai deslocar todas as páginas em
  uma.
  - Sumário: no Google Docs, clique no sumário e em *Atualizar*.
  - Lista de Figuras: os números precisam ser somados à mão.

## Revisão da equipe
- Aceito:
- Alterado:
- Rejeitado:

## Evidências
- `TCC_Arielce_Rafael_conclusao.docx` (pasta do TCC, fora do git)
- [12-revisao-pre-banca.md](../12-revisao-pre-banca.md): itens 1.2 e 1.3 marcados
