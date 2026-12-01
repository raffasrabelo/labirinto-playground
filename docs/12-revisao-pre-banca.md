# 12 · Revisão do texto para a pré-banca (30/11/2026)

Revisão do arquivo `TCC_Arielce_Rafael_modulos.docx`, a versão mais recente: no Drive não há
versão posterior. Cada item diz **onde** está o problema, **o que** está errado e **como
corrigir**. Os trechos citados vêm do próprio texto.

**Prioridade:**
- 🔴 a banca certamente vai apontar, ou contraria a ABNT;
- 🟡 incoerência ou lacuna de conteúdo;
- ⚪ forma e estilo.

---

## 1. Estrutura e elementos obrigatórios (NBR 14724)

| # | Prioridade | Onde | Problema | Como corrigir |
|---|---|---|---|---|
| 1.1 | 🟡 (página inserida com campos a preencher, P17) | Pré-textuais | **Folha de aprovação ausente.** Depois da folha de rosto vem direto "AGRADECIMENTOS". | Inserir a folha de aprovação (autores, título, natureza, data e nomes da banca com linhas de assinatura) logo após a folha de rosto. |
| 1.2 | ✅ P16 | Resumo e Abstract | Estão vazios, assim como as palavras-chave. | Escrever **por último**, depois da conclusão: de 150 a 500 palavras, em parágrafo único, com objetivo, método, resultados e conclusão, mais 3 a 5 palavras-chave. Abstract e keywords são a tradução. |
| 1.3 | ✅ P16 | 5 CONCLUSÃO | Vazia. | Responder à questão de pesquisa da Introdução, retomar cada objetivo específico e dizer se foi atingido, e repetir a limitação (sem avaliação com estudantes) e o trabalho futuro da seção 4.1. |
| 1.4 | ✅ P15 | Entre a Conclusão e as Referências | Há um **título de nível 1 vazio** depois de uma quebra de página. Ele vai aparecer como linha em branco, numerada, no Sumário. | Apagar o parágrafo vazio com estilo de título. |
| 1.5 | ✅ equipe | Agradecimentos | Vazio (elemento opcional). | Escrever ou remover a página. |
| 1.6 | 🟡 | Capítulo 3 | Tem uma única subseção (3.1). O parágrafo sobre os módulos e a Figura 1, no fim da 3.1, já não é metodologia. | Criar a **3.2 Arquitetura da plataforma**, começando no parágrafo "A plataforma resultante desse processo...". |
| 1.7 | 🟡 | Capítulo 2 | O texto promete um levantamento sobre "os conceitos matemáticos por trás da inteligência artificial" (3.1, 6º parágrafo), mas o Referencial não tem nenhuma seção sobre os algoritmos. Backtracking, Dijkstra e Q-Learning só são descritos na 3.1, sem citação. | Criar a **2.4 Algoritmos de busca e aprendizado por reforço**, com autores clássicos de cada algoritmo, ou retirar a promessa da 3.1. |
| 1.8 | 🟡 | Capítulo 2 × 4.1 | Os autores de visualização e de ferramentas correlatas aparecem pela primeira vez na Discussão: Wiley, Naps, Halim, Lourenço, Smilkov e Jueng. | Apresentá-los no Referencial (por exemplo, numa 2.5 Visualização de algoritmos e trabalhos correlatos) e deixar para a 4.1 só a comparação. |
| 1.9 | ✅ P17 | Títulos das seções | "1.1 OBJETIVOS" está em maiúsculas, mas "2.1 A Evasão...", "3.1 Metodologia Adotada" e "4.1 Discussão" não. Além disso, 2.1, 2.2, 2.3, 3.1 e 4.1 estão sem estilo de título, como parágrafos normais em negrito. | Padronizar as seções secundárias com o mesmo estilo de título que a 1.1 usa, com a mesma caixa (alta ou só as iniciais). Isso também é necessário para o Sumário automático (item 2.1). |
| 1.10 | ⚪ | Título do trabalho | Termina em "... E IA". | Usar "INTELIGÊNCIA ARTIFICIAL" por extenso; sigla em título costuma ser apontada. |

## 2. Índices

| # | Prioridade | Onde | Problema | Como corrigir |
|---|---|---|---|---|
| 2.1 | ✅ P15 | SUMÁRIO | **Está vazio**: tem só o título e linhas em branco. | Depois de aplicar estilo de título a todas as seções (item 1.9), inserir o sumário automático no Word (*Referências → Sumário → Sumário personalizado*, níveis 1 a 3). Ele deve listar de 1 INTRODUÇÃO até o APÊNDICE A, incluindo REFERÊNCIAS. Elementos pré-textuais não entram. |
| 2.2 | ✅ P15 | LISTA DE FIGURAS | As 15 entradas terminam em "XX", sem número de página. Os títulos conferem com as legendas: nenhuma diferença. | Preencher as páginas no editor. A página é a da legenda da figura. |
| 2.3 | ⚪ | Lista de Figuras | Lista feita à mão: qualquer mudança de página exige refazer. | Opcional: transformar as legendas em legendas do Word (*Inserir legenda*) e gerar *Inserir índice de ilustrações*. |
| 2.4 | ⚪ | Listas opcionais | O texto usa várias siglas: IA, IDE, SDL, JSON, HTML, CSS, IFSULDEMINAS. | Opcional: criar uma Lista de abreviaturas e siglas, entre a Lista de Figuras e o Sumário. |

> **Atualização (P15):** os itens 1.4, 2.1 e 2.2 foram feitos em
> `TCC_Arielce_Rafael_sumario.docx`, e a 1.9 em parte: os estilos de título foram aplicados,
> mas a padronização das maiúsculas continua com a equipe. As páginas foram medidas na
> paginação do Google Docs. Qualquer mudança de página depois disso (folha de aprovação,
> Resumo, Conclusão) exige refazer os números. Veja
> [P15](prompts/P15-sumario-e-lista-de-figuras.md).
>
> **Atualização (P16):** Conclusão, Resumo e Abstract escritos em
> `TCC_Arielce_Rafael_conclusao.docx` (itens 1.2 e 1.3), com Sumário e Lista de Figuras
> remedidos. Veja [P16](prompts/P16-conclusao-resumo-abstract.md).
>
> **Atualização (P17):** revisão de formatação e correções aplicadas em `TCC_Arielce_Rafael_final.docx`, feito a partir da versão da equipe no Google Docs: paginação, folha de aprovação, capa, títulos, espaçamento, referências e os itens marcados "✅ P17". Sumário e Lista de Figuras remedidos. Veja [P17](prompts/P17-revisao-final-formatacao.md).

## 3. Contradições e coerência

| # | Prioridade | Onde | Problema | Como corrigir |
|---|---|---|---|---|
| 3.1 | ✅ P17 | 1.1.2 (2º objetivo) e 2.3 (3º parágrafo) × Resultados e Figura 1 | O objetivo diz "Projetar a interface gráfica [...] utilizando a biblioteca Pygame", e a 2.3 diz "Para a construção da interface gráfica [...] optou-se pela biblioteca Pygame". Os Resultados e a Figura 1 mostram o contrário: a interface é em HTML, CSS e JavaScript, e o Pygame desenha **só o labirinto** (versão 0.2). | Ajustar o objetivo, por exemplo: "Projetar a visualização dos labirintos com a biblioteca Pygame e a interface de controle da plataforma". Na 2.3, dizer que o Pygame desenha o labirinto e acrescentar HTML/CSS/JavaScript e o pygbag às tecnologias. |
| 3.2 | ✅ P17 (reescrito: a citação passou a sustentar só a abstração, 28%) | 3.1, parágrafo do Backtracking | "esse algoritmo foi escolhido por abordar um dos principais problemas de abstração apontados na literatura [...], como dito por Vieira et al. (2015)". Na 2.2, porém, Vieira et al. apontam matrizes, vetores e estruturas de repetição; **recursão não aparece**. | Citar uma fonte que trate da dificuldade com recursão ou reescrever: "por depender de recursão e pilha de chamadas, conceitos de alto nível de abstração". |
| 3.3 | 🟡 | 3.1, parágrafo do estudo de caso × Resultados | A metodologia diz que a análise qualitativa usa "as validações realizadas com o orientador ao final de cada Sprint" e as sugestões após "uma aula sobre Q-Learning". Os Resultados quase não trazem esses registros, só "Por sugestão do orientador". | Incluir nos Resultados um parágrafo ou quadro com o que cada Sprint Review apontou e o que mudou na plataforma. O material já existe no repositório: backlog, prompts P01–P13 e sprints. |
| 3.4 | 🟡 | 4.1, 3º parágrafo | O texto testa **γ = 0,99** (16 de 16 labirintos) e conclui que isso "motivou a adoção de γ = 0,995", sem dizer por que não 0,99. | Acrescentar o motivo registrado no projeto. Com 40% de lama e γ = 0,99, o agente chegou ao objetivo em só 1 dos últimos 20 episódios; com 0,995 o problema some. |
| 3.5 | 🟡 | 4.1, 1º parágrafo | Os números dos "dez labirintos de 21 × 21" (custos médios de 97,6 e 143,2; células expandidas, 175,6 e 113,3) aparecem só na Discussão. | Apresentar os dados numa tabela nos Resultados e deixar a 4.1 só interpretando. |
| 3.6 | 🟡 | Resultados, último parágrafo antes das Figuras 9–13 | Diz que o caso da Figura 13 (41 × 41) é "comportamento discutido na seção 4.1", mas a 4.1 só discute 31 × 31. | Mencionar 41 × 41 na 4.1 ou escrever "grades maiores exigem mais episódios (seção 4.1)". |
| 3.7 | ✅ P17 | 3.1, parágrafo da progressão dos algoritmos | "acompanhar a evolução natural do raciocínio computacional do aluno ao longo **da disciplina**". O parágrafo anterior fala de três disciplinas: Estrutura de Dados, Algoritmos e IA. | Trocar por "ao longo do curso". |
| 3.8 | ✅ P17 | 3.1, penúltimo parágrafo | "Essa abordagem metodológica **garantirá**": futuro, herança do projeto, num texto que já apresenta resultados. Vale também para "é feito um levantamento" e "organiza-se". | Passar a metodologia para o passado: "garantiu", "foi feito", "organizou-se". |
| 3.9 | 🟡 | Introdução e Resumo | O nome **Labirinto Playground** aparece pela primeira vez no meio da 3.1, sem apresentação. A inspiração no TensorFlow Playground só aparece na 4.1. | Apresentar o nome e a inspiração na Introdução, no parágrafo da proposta. |
| 3.10 | ✅ P17 | Resultados, 1º parágrafo | Está na 1ª pessoa ("tentamos", "Conseguimos chegar em um resultado não tão satisfatório"); o resto do texto é impessoal. | "Inicialmente, o ambiente foi desenvolvido apenas com Python e Pygame. O resultado não foi satisfatório para um site educacional: [...]". |

## 4. Citações e referências (NBR 10520 e NBR 6023)

| # | Prioridade | Onde | Problema | Como corrigir |
|---|---|---|---|---|
| 4.1 | ✅ P17 | 2.3 | **Citados no texto e ausentes das Referências:** Goulart et al. (2019), PYTHON SOFTWARE FOUNDATION (2026) e PYGAME COMMUNITY (2026). | Incluir as três referências completas. As duas de 2026 são sites: autor, título, ano, URL e data de acesso. |
| 4.2 | ✅ P17 | REFERÊNCIAS | **Fora da ordem alfabética.** PRIM, VIEIRA, FUKAO, REBOUÇAS e STEPHAN estão no início e só depois vêm GIL, HAAS etc. | Ordenar de A a Z: FUKAO, GIL, GOULART, HAAS, HALIM, JUENG, LOURENÇO, NAPS, PRIM, PYGAME, PYTHON, REBOUÇAS, SMILKOV, STEPHAN, VENTURA, VIEIRA, WILEY. |
| 4.3 | ✅ P17 | REBOUÇAS e STEPHAN | Em "Disponível em:" está o **título do link** ("(PDF) Aprendendo a Ensinar...", "O Uso de Jogos para Apoiar...") em vez do endereço. | Colocar a URL completa. Em REBOUÇAS, falta também "In:" antes do nome do evento. |
| 4.4 | ✅ P17 | 2.2 (dois parágrafos), 2.3 (dois parágrafos) | Citações soltas no fim da frase, separadas por vírgula: "(17%), Vieira et al. (2015) .", ", Stephan et al. (2020).", ", Goulart et al. (2019),", ", HAAS et al. (2017).". | Citação no fim da frase vai entre parênteses: "(Lima Junior; Vieira; Vieira, 2015).", "(Stephan; Oliveira; Renhe, 2020)", "(Goulart; Oliveira; Pinto, 2019)", "(Haas et al., 2017)". A caixa foi corrigida no P20 (item 4.11). |
| 4.5 | 🟡 (noturno retirado, P17; faltam os outros dois trechos) | 2.1 e 2.2 | Afirmações sem fonte: a evasão maior nos cursos noturnos (2.1, 1º parágrafo), "Pesquisas empíricas revelam..." (2.1, 2º parágrafo) e os motivos relatados por quem evadiu (2.2, 2º parágrafo). | Indicar o autor de cada uma. Provavelmente Prim e Fávero (2013) ou Fukao et al. (2023); conferir no original. |
| 4.6 | 🟡 | 2.1, 2º parágrafo | "um severo **"divisor de águas"**": as aspas indicam citação direta. | Se for citação, informar autor, ano e página; se não for, tirar as aspas. |
| 4.7 | ✅ P17 | 2.1, 1º parágrafo | "como **diz** Prim e Fávero (2013)". | "como **dizem** Prim e Fávero (2013)". |
| 4.8 | ⚪ ("Anais [...]" e páginas de LIMA JUNIOR ✅ P17; PRIM sem volume e número) | REFERÊNCIAS | Pequenas diferenças de padrão: "Anais..." (FUKAO) e "Anais [...]" (outros); PRIM sem volume e número; VIEIRA sem páginas. | Usar "Anais [...]" em todas; completar volume, número e páginas onde existirem. |
| 4.9 | ✅ P17 | 2.1, 2.2, 3.1, Introdução e REFERÊNCIAS | Conferido no artigo original: o 1º autor é **LIMA JUNIOR**, não VIEIRA (a página da revista lista Vieira primeiro, mas o próprio artigo indica LIMA JUNIOR; VIEIRA; VIEIRA). E os **54%** são só reprovação (direta ou após o exame final) dos alunos que cursaram a AL1 até o fim, no triênio 2010–2012 (Figura 4 do artigo); o abandono é outro dado, 23% dos 663 matriculados. O texto dizia "reprovação e abandono [...] 54% dos alunos matriculados". | Citar Lima Junior et al. (2015), com p. 5-15 na referência, e reescrever a frase com o que o artigo mede. Os demais percentuais (31/28/24/17 e 34/23/13) conferem. |
| 4.10 | ✅ P17 | Texto todo | Obras de **três** autores citadas com *et al.*: Lima Junior, Vieira e Vieira (2015), Stephan, Oliveira e Renhe (2020) e Goulart, Oliveira e Pinto (2019). A NBR 10520:2023 só admite *et al.* a partir de quatro autores. | Citar os três sobrenomes: "Lima Junior, Vieira e Vieira (2015)" e "(Lima Junior; Vieira; Vieira, 2015)". |
| 4.11 | ✅ P20 | 1, 2.2, 2.3, 3.1 e 4.1 | Autores entre parênteses em maiúsculas, como "(LIMA JUNIOR; VIEIRA; VIEIRA, 2015)" e "(GIL, 2002, p. 17)". A NBR 10520:2023 pede maiúsculas e minúsculas também dentro dos parênteses. | "(Lima Junior; Vieira; Vieira, 2015)", "(Gil, 2002, p. 17)", "(Python Software Foundation, 2026)" etc. Nas Referências, o sobrenome continua em maiúsculas (NBR 6023). |
| 4.12 | ✅ P20 | REFERÊNCIAS | O título de destaque de cada obra estava em itálico. A equipe padronizou o destaque em **negrito**. | Negrito no título do livro, no nome do periódico e no título dos anais (*Anais*, *Proceedings*); subtítulo sem destaque. |

## 5. Gramática, ortografia e estilo

| # | Onde | Trecho | Sugestão |
|---|---|---|---|
| 5.1 ✅ P17 | Introdução, 1º parágrafo | "na didática adotada.␣␣A dificuldade" e "novas abordagens de ensino.␣␣Este" | Espaço duplo: deixar um só. |
| 5.2 ✅ P17 | 2.1, 2º parágrafo | "as componentes curriculares" | "os componentes curriculares" (*componente* é masculino). |
| 5.3 ✅ P17 | 2.1, 1º parágrafo | "concentrando-se com maior frequência estritamente nos três primeiros semestres" | "Com maior frequência" e "estritamente" se contradizem: "concentrando-se nos três primeiros semestres letivos". |
| 5.4 ✅ P17 | 2.3, 2º parágrafo | "já é apontada na literatura como [...], evidenciado por Rebouças et al. (2010)" | "[...], conforme evidenciam Rebouças et al. (2010)". |
| 5.5 ✅ P17 | 3.1, parágrafo do Scrum | "plataformas visuais e interativas, **onde** os requisitos podem evoluir" | "onde" só para lugar: "**nas quais** os requisitos podem evoluir". |
| 5.6 ✅ P17 | Resultados, 1º parágrafo | "chegar **em** um resultado" | "chegar **a** um resultado" (já resolvido se aplicar o item 3.10). |
| 5.7 ✅ P17 | Apêndice A, A.2 (4) | "(Figura 15a e 15b)" | "(Figuras 15a e 15b)". |
| 5.8 ✅ P17 | Texto todo | Estrangeirismos ora em itálico, ora não: *Sprint*, *Product Backlog*, *Sprint Review*, *framework*, *backlog*, *prompts*, *canvas*, *Q-table*. | Padronizar todos em itálico. Nomes próprios de ferramentas (Python, Pygame, VisuAlgo, Labirinto Playground) ficam sem itálico. |
| 5.9 ✅ P17 | Texto todo | "Inteligência Artificial" e "inteligência artificial" alternam (objetivo geral e 3.1 em minúsculas). | Escolher uma forma, de preferência a minúscula, como substantivo comum, e usá-la em todo o texto. |
| 5.10 ✅ P17 | Texto todo | "tabela Q" e "Q-table" convivem. | Definir uma vez, "tabela Q (*Q-table*)", e depois usar só "tabela Q". |
| 5.11 ✅ P17 | Título do capítulo 4 | "RESULTADOS E DISCUSSÃO " | Tirar o espaço no fim, que aparece no Sumário automático. |

## Ordem sugerida de trabalho

1. Conteúdo: 3.1, 3.2 e 4.1 a 4.3 (contradições e referências que faltam).
2. Estrutura: 1.4, 1.6 a 1.9 (títulos, subseções e estilos).
3. Escrever a Conclusão (1.3) e, por fim, Resumo e Abstract (1.2).
4. Forma: seções 4 e 5.
5. Folha de aprovação (1.1), depois **Sumário e Lista de Figuras** (2.1 e 2.2) no editor.
