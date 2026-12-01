# P17 · Revisão final de formatação e da apresentação

| Campo | Valor |
|---|---|
| Data | 30/11/2026 |
| Sprint | S4 |
| Item(ns) do backlog | T-13, T-14, T-17 |
| Autor do prompt | Rafael |
| Ferramenta / modelo | Claude Code (Claude Opus 5.5) |

## Prompts enviados

```text
revise a formatação do trabalho que estou te passando e confira se precisamos alterar algo.
Aproveite e revise também a apresentação que você montou pra gente e veja se está coerente
com o texto. Quero que você deixe a versão final em docx para eu subir no drive
```

Durante o trabalho:

```text
de onde você tirou os 54% de reprovação na disciplina introdutória de sistemas de informação
segundo vieira, que cita na apresentação?
```

Depois da primeira entrega (com o PDF do artigo de Goulart anexado):

```text
Sobre seção 2.3: não entendi qual o problema de estar dizendo que é feita em pygame. Não fizemos?
3.1 : o que você sugere que façamos?
Sobre goulart: Referencia do goulart no pdf. Veja se é válido mantermos
Pode retirar a afirmação sobre a evasão maior no noturno
```

## Ponto de partida

- **PDF enviado:** `TCC_Arielce_Rafael_final_a_revisar.pdf`, com 39 páginas, exportado do Google Doc
  "TCC_Arielce_Rafael_discussao".
- **Base das correções:** uma exportação em .docx desse mesmo Google Doc. Assim as alterações da
  equipe ficaram preservadas, como os Agradecimentos e o parágrafo sobre o uso de IA.
- **Arquivo gerado:** `TCC_Arielce_Rafael_final.docx`, na pasta do TCC e fora do git, com 40
  páginas.

## Problemas de formatação encontrados e corrigidos

| Problema no PDF | Correção (norma) |
|---|---|
| **Nenhuma página numerada.** | Número no canto superior direito, a 2 cm da borda, a partir da Introdução. A contagem começa na folha de rosto e a capa não conta (NBR 14724). A Introdução fica na página 9. |
| O "2026" da capa caía na página 2, e a folha de rosto vinha logo em seguida, sem quebra. | Capa e folha de rosto refeitas com espaçamento fixo. Cada uma cabe na sua página, separadas por quebra de seção. |
| Folha de aprovação ausente. | Página inserida depois da folha de rosto, com autores, título, natureza, "Aprovado em" e três linhas de assinatura. O orientador já está preenchido; os outros dois membros ficam como **[nome do membro da banca]** e **[Instituição]**. |
| Títulos e capa em 14 e 16 pt. | Tudo em 12 pt (NBR 14724), em negrito. |
| Capítulos como "1. INTRODUÇÃO", com ponto, diferente do Sumário. | "1 INTRODUÇÃO", sem ponto (NBR 6024), alinhado à esquerda e separado do texto por um espaço de 1,5. O número foi digitado no título, porque o Google Docs ignora o espaço depois do número de lista. |
| "1.1 OBJETIVOS" em maiúsculas; 1.1.1 e 1.1.2 com o mesmo destaque das seções secundárias. | Secundárias em negrito ("1.1 Objetivos"); terciárias em negrito e itálico. O Sumário repete o destaque (NBR 6027). |
| Espaço entre parágrafos variando (0, 8, 11 ou 12 pt antes e depois) e linhas em branco soltas. | Corpo do texto padronizado: espaçamento 1,5, sem espaço extra entre parágrafos, recuo de 1,25 cm na primeira linha e texto justificado. Linhas em branco removidas. |
| Agradecimentos em espaço simples e sem recuo. | Mesmo padrão do corpo do texto. |
| Referências justificadas, autores em negrito, links azuis sublinhados e lista fora da ordem alfabética. | Alinhadas à esquerda, espaço simples, uma linha em branco entre elas e ordem alfabética (NBR 6023). Apenas o título em destaque (itálico). URLs como texto simples. |
| Seções primárias dependendo de linhas em branco para começar em página nova. | Quebra de página antes de cada capítulo, das Referências e do Apêndice. Legenda e figura ficam presas na mesma página. |

## Correções de texto (itens da revisão P14)

- **Citações no fim da frase:** passaram para o formato "(AUTOR et al., ano)": 2.2 (duas vezes),
  2.3 (Stephan, Goulart e Haas). Item 4.4.
- **Referências:**
  - URLs reais em Rebouças e Stephan; "In:" acrescentado em Rebouças; "Anais [...]" em Fukao. Itens 4.3 e 4.8.
  - Incluídas PYTHON SOFTWARE FOUNDATION e PYGAME COMMUNITY. Item 4.1.
- **Concordância e regência:**
  - "como dizem/apontam Prim e Fávero" (4.7) e "os componentes curriculares" (5.2);
  - "nas quais os requisitos" (5.5) e "conforme evidenciam Rebouças et al." (5.4);
  - "Figuras 15a e 15b" (5.7) e espaços duplos (5.1).
- **Coerência:**
  - "ao longo do curso" (3.7);
  - metodologia no passado: "foi feito", "organizou-se", "garantiu" (3.8);
  - 1º parágrafo dos Resultados na voz impessoal (3.10 e 5.6);
  - "concentrando-se nos três primeiros semestres" (5.3).
- **Padronização:**
  - **Itálico:** estrangeirismos (*web*, *site*, *software*, *framework*, *Sprint*, *backlog*,
    *prompts*, *canvas*, *Q-table*, *et al.*) em itálico. Nomes de algoritmos e tecnologias
    (Backtracking, Dijkstra, Q-Learning, WebAssembly, Scrum) sem itálico, como já estava na
    maior parte do texto. Item 5.8.
  - **Minúsculas:** "inteligência artificial" e "aprendizado por reforço" em minúsculas quando
    são substantivo comum. Continua "Inteligência Artificial" quando é nome de disciplina. Item 5.9.
  - **Tabela Q:** "tabela Q (*Q-table*)" definida uma vez. Item 5.10.
  - **Espaço no título:** removido o espaço no fim de "RESULTADOS E DISCUSSÃO". Item 5.11.
- **Folha de rosto:** "Orientador: Prof. **Dr.** Matheus Eloy Franco", igual aos Agradecimentos.

## Conferência dos 54% (Vieira et al., 2015)

O número vinha do próprio texto do TCC (2.1, 2º parágrafo), e a apresentação o repetia. No artigo
original, *Cadernos UniFOA*, n. 27, p. 5-15, 2015, a conferência mostrou o seguinte:

- **Primeiro autor:** é **LIMA JUNIOR**. É o que o próprio artigo indica em "Como você deve
  citar?": LIMA JUNIOR, José Augusto Teixeira; VIEIRA, Carlos Eduardo Costa; VIEIRA, Priscila de
  Paula. A página da revista lista Vieira primeiro, o que explica a confusão. Todas as citações
  passaram a **Lima Junior et al. (2015)**, e a referência ganhou as páginas.
- **Os 54%:** estão na Figura 4 do artigo (p. 11). Medem a **reprovação consolidada**, direta ou
  após o exame final, dos alunos que cursaram a AL1 até o fim, no triênio 2010–2012. O abandono é
  outro dado: 152 dos 663 matriculados, ou 23%. O TCC dizia "reprovação e abandono [...] 54% dos
  alunos matriculados", e isso foi reescrito:

  > Esse impacto é mensurável: ainda segundo Lima Junior et al. (2015), na disciplina introdutória
  > de algoritmos de um curso de Sistemas de Informação, 54% dos alunos que a cursaram até o fim
  > foram reprovados no triênio de 2010 a 2012, e outros 23% dos matriculados a abandonaram.

- **Percentuais da 2.2:** conferem. Raciocínio lógico 31%, abstração 28%, leitura 24% e
  matemática 17%; matrizes 34%, vetores 23% e estruturas de repetição 13%. Nessa última pergunta,
  cada aluno podia marcar mais de uma opção.
- **O artigo não trata de recursão nem de cursos noturnos.** Isso confirma os itens 3.2 e 4.5 da
  revisão, que continuam abertos.

## Apresentação

Link: <https://claude.ai/artifact/AzhAywXqSsKHjGk7bV9aPD>. Ela passou a ter 24 slides.

- **Slide 3 (contexto):** "54% de reprovação entre os alunos que cursaram até o fim a disciplina
  introdutória de algoritmos (2010 a 2012); outros 23% dos matriculados a abandonaram", citando
  Lima Junior et al. (2015). A edição que a equipe já tinha feito no título do cartão ("de
  reprovação") foi mantida.
- **Slides 4 e 7:** fonte trocada para Lima Junior et al. (2015). No slide 4 também há a nota de
  que a pergunta sobre conteúdos aceitava mais de uma resposta.
- **Slide 5 (questão):** "inteligência artificial" em minúsculas, como no texto.
- **Novo slide 22 (Conclusão):** resposta à questão de pesquisa. Mostra o que cada algoritmo torna
  visível, os objetivos atendidos e o nível de alteração de Naps et al. (2003). Tudo vem da
  Conclusão do texto.
- **Roteiro:** a parte 06 passou a se chamar "Discussão e conclusão".
- **Capa e encerramento:** "Prof. Dr." no orientador. A nota da capa que dizia que faltavam
  Resumo, Abstract e Conclusão foi removida.
- **Já estavam coerentes com o texto:** os demais slides (metodologia, algoritmos, Scrum,
  arquitetura, resultados e discussão).

## Como as páginas foram medidas

O processo foi o mesmo do P15:

1. O .docx foi enviado ao Drive como cópia temporária e convertido para Google Docs.
2. Essa cópia foi exportada em PDF.
3. No PDF, foram lidos o número impresso no cabeçalho, a posição de cada título e a de cada
   legenda.

Sumário e Lista de Figuras conferem com a medição. As páginas ficaram iguais às anteriores,
porque a folha de aprovação compensou a capa ter deixado de contar.

As duas cópias temporárias do Drive estão na lixeira.

## Segunda rodada: ajustes pedidos pela equipe

- **Goulart et al. (2019):** o PDF enviado é o artigo "Avaliação Sistemática de Eficácia na
  Aprendizagem de Algoritmos com o uso do TuPy Online", publicado nos anais do 27º Workshop sobre
  Educação em Computação (WEI 2019, Belém), p. 218-232, DOI 10.5753/wei.2019.6631.
  - **A citação é válida.** O TuPy visualiza a execução de algoritmos e as estruturas de dados.
    Com grupos de controle, o artigo mediu ganho de aprendizagem com significância estatística em
    três das quatro disciplinas avaliadas; em AED1 não houve melhora significativa.
  - **Referência:** incluída nas Referências.
- **Noturno:** a frase sobre evasão maior nos cursos noturnos foi retirada da 2.1.
- **Recursão (3.1):** a frase atribuía a Lima Junior, Vieira e Vieira (2015) uma dificuldade com
  recursão que o artigo não menciona. Ela foi reescrita para citar só o que o artigo diz:

  > Por depender diretamente do conceito de recursão e pilha de chamadas, esse algoritmo foi
  > escolhido por exigir um alto nível de abstração, capacidade apontada por Lima Junior, Vieira e
  > Vieira (2015) como a segunda maior dificuldade relatada pelos alunos de algoritmos (28%),
  > atrás apenas do raciocínio lógico.

- **Três autores:** pela NBR 10520:2023, *et al.* só vale a partir de quatro autores. Passaram a
  citar os três sobrenomes: Lima Junior, Vieira e Vieira (2015); Stephan, Oliveira e Renhe (2020);
  Goulart, Oliveira e Pinto (2019). A mudança foi feita no texto e nos slides 3, 4 e 7.
- **Pygame (objetivo 2 e 2.3):** a equipe aprovou a correção ("Sim, ajuste"). O Pygame só
  desenha o labirinto; a geração e os algoritmos são Python puro, e os controles são em HTML, CSS
  e JavaScript, como mostram os Resultados e a Figura 1.
  - **Objetivo 2:** "**Projetar** a interface da plataforma e a mecânica de geração e resolução
    de labirintos, com o labirinto desenhado pela biblioteca Pygame;".
  - **2.3, 3º parágrafo:** começa com "Para desenhar o labirinto e a execução dos algoritmos,
    optou-se pela biblioteca Pygame [...]" e termina com "Os demais elementos da interface, como
    os controles, os parâmetros e as métricas, foram construídos com as tecnologias nativas do
    navegador: HTML, CSS e JavaScript."
  - **2.3, 4º parágrafo:** ganhou a frase "A conversão da aplicação em Python, com o Pygame, para
    WebAssembly é feita pela ferramenta pygbag."
  - **Slide 6 (objetivos):** "a interface e a geração e resolução de labirintos, desenhados com
    Pygame".
- **Páginas remedidas:** 2.2 e 2.3 subiram para as páginas 11 e 12. As demais não mudaram, e o
  ajuste do Pygame não alterou nenhuma página.

## Atenção, para a equipe

- **Folha de aprovação:** preencher os dois membros da banca e a data.
- **Ainda em aberto na revisão:**
  - **4.5 e 4.6:** afirmações sem fonte ("Pesquisas empíricas revelam...", motivos de quem
    evadiu) e as aspas em "divisor de águas".
  - **4.8:** PRIM continua sem volume e número.
  - **1.6 a 1.8, 1.10, 3.3 a 3.6 e 3.9:** decisões de conteúdo da equipe.
- **Espaçamento entre parágrafos:** ficou em zero, com recuo de primeira linha. Se a equipe
  preferir um espaço entre parágrafos, basta aplicar um valor único a todo o corpo do texto.
- **Se o texto mudar:** no Google Docs, o Sumário se atualiza pelo botão *Atualizar*, mas a
  formatação das entradas (negrito e itálico) pode voltar ao padrão. A Lista de Figuras é
  conferida à mão.

## Revisão da equipe
- Aceito:
- Alterado:
- Rejeitado:

## Evidências
- `TCC_Arielce_Rafael_final.docx` (pasta do TCC, fora do git)
- [12-revisao-pre-banca.md](../12-revisao-pre-banca.md): itens marcados "✅ P17" e o novo 4.9
- Apresentação: <https://claude.ai/artifact/AzhAywXqSsKHjGk7bV9aPD>
