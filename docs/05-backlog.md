# 05 · Product Backlog

Prioridade **MoSCoW**: Must (obrigatório) · Should (importante) · Could (desejável) · Won't (fora do escopo agora).
Status: ✅ pronto · 🔄 em andamento · ⏳ a fazer · ✂️ cortado.

## Épico E1 · Fundação e motor do labirinto
| ID | História de usuário | Prior. | Sprint | Status |
|---|---|---|---|---|
| US-01 | Como aluno, quero ver um labirinto gerado automaticamente para começar sem configurar nada | Must | S0 | ✅ |
| US-02 | Como aluno, quero alterar tamanho, aberturas, lama e semente e ver o labirinto mudar na hora | Must | S0 | ✅ |
| US-03 | Como aluno, quero desenhar paredes e lama e mover início e objetivo com o mouse para testar hipóteses | Must | S0 | ✅ |
| US-04 | Como aluno, quero executar, pausar, avançar um passo e mudar a velocidade para acompanhar no meu ritmo | Must | S0 | ✅ |
| US-05 | Como aluno, quero métricas e legenda para interpretar o que vejo | Must | S0 | ✅ |

## Épico E2 · Plataforma web
| ID | História de usuário | Prior. | Sprint | Status |
|---|---|---|---|---|
| US-06 | Como aluno, quero abrir a plataforma por um link, sem instalar nada | Must | S0 | ✅ [link público](https://raffasrabelo.github.io/labirinto-playground/) |
| US-07 | Como equipe, queremos publicar automaticamente a cada sprint para os stakeholders testarem | Should | S0 | ✅ GitHub Actions + Pages (P02) |
| US-08 | Como equipe, queremos medir o FPS no navegador e ajustar os limites de tamanho | Must | S0 | ✅ 61×61 cabe em 60 fps (P01) |

## Épico E3 · Dijkstra
| ID | História de usuário | Prior. | Sprint | Status |
|---|---|---|---|---|
| US-09 | Como aluno, quero ver a distância acumulada em cada célula | Should | S0 | ✅ |
| US-10 | Como aluno, quero ver o pseudocódigo com a linha atual destacada | Should | S1 | ⏳ |
| US-11 | Como aluno, quero ver o conteúdo da fila de prioridade (próximas células e distâncias) | Should | S1 | ⏳ |

## Épico E4 · Backtracking
| ID | História de usuário | Prior. | Sprint | Status |
|---|---|---|---|---|
| US-12 | Como aluno, quero ver a pilha de chamadas recursivas crescendo e encolhendo | Must | S2 | ⏳ |
| US-13 | Como aluno, quero escolher a ordem de exploração dos vizinhos e ver o resultado mudar | Could | S2 | ⏳ |
| US-14 | Como aluno, quero um modo exaustivo (todas as soluções) em grades pequenas para entender a explosão combinatória | Could | S2 | ⏳ |
| US-15 | Como aluno, quero ver o pseudocódigo recursivo com a linha atual destacada | Should | S2 | ⏳ |

## Épico E5 · Q-Learning
| ID | História de usuário | Prior. | Sprint | Status |
|---|---|---|---|---|
| US-16 | Como aluno, quero treinar um agente ajustando α, γ, ε e nº de episódios | Must | S3 | ✅ v0.3 (P04) |
| US-17 | Como aluno, quero configurar as recompensas (objetivo, passo, lama, parede) | Should | S3 | ✅ objetivo e parede configuráveis; passo e lama seguem o custo das células |
| US-18 | Como aluno, quero ver um mapa de calor do valor aprendido e setas da política | Must | S3 | ✅ |
| US-19 | Como aluno, quero ver a curva de recompensa por episódio | Should | S3 | ✅ com média móvel |
| US-20 | Como aluno, quero assistir ao agente treinado percorrer o labirinto | Must | S3 | ✅ percurso pela política aprendida ao fim do treino |
| US-26 | Como professor, quero um roteiro de aula com experimentos verificados | Should | S3 | ✅ [09-roteiro-aula-qlearning.md](09-roteiro-aula-qlearning.md) |
| US-27 | Como professor, quero ver os valores da tabela Q de cada estado (sugestão do orientador após a aula) | Should | S3 | ✅ v0.3.1: valores no labirinto + inspetor (P05) |
| US-28 | Como aluno, quero ver o labirinto o tempo todo enquanto ajusto os parâmetros | Should | S3 | ✅ v0.3.2: layout de aplicativo (P06) |
| US-29 | Como professor, quero escolher qual valor calculado (V(s), Q de cada ação, visitas) o labirinto mostra em todas as células (sugestão do orientador) | Should | S4 | ✅ v0.4 (P07) |

## Épico E6 · Validação e acabamento
| ID | História de usuário | Prior. | Sprint | Status |
|---|---|---|---|---|
| US-21 | Como aluno de primeiro acesso, quero um tutorial curto | Could | S4 | ⏳ |
| US-22 | Como aluno, quero comparar dois algoritmos no mesmo labirinto, lado a lado | Could | S4 | ⏳ |
| US-23 | Como pesquisadores, queremos aplicar um roteiro de uso + questionário com alunos | Should | S4 | ⏳ |
| US-24 | Como equipe, queremos revisar a acessibilidade de cores (daltonismo/contraste) | Should | S4 | ⏳ |
| US-25 | Como equipe, queremos a v1.0 congelada, vídeo de demonstração e slides | Must | S5 | ⏳ |

## Itens técnicos (dívida/infra)
| ID | Item | Sprint | Status |
|---|---|---|---|
| T-01 | Arquitetura de geradores de eventos + testes automatizados | S0 | ✅ |
| T-02 | Repositório GitHub + tags por sprint | S0 | ✅ [repositório](https://github.com/raffasrabelo/labirinto-playground); tag `sprint-0` após a Review |
| T-04 | Atualizar as ações do workflow (avisos de Node.js 20 descontinuado) | S1 | ⏳ |
| T-05 | Interface híbrida: controles em HTML/CSS/JS, labirinto em Pygame, ponte JSON (ADR-02, P03) | S0 | ✅ |
| T-06 | Capturas de tela da v0.2 em alta resolução para o TCC e o README | S0 | ✅ 4 capturas + comparativo (docs/img) |
| T-07 | Seção de discussão do TCC comparando com a literatura (sugestão do orientador) | S4 | ✅ [10-discussao-resultados.md](10-discussao-resultados.md) e .docx (P07) |
| T-08 | Inserir as figuras da v0.3–v0.4 no TCC, com legenda, fonte e Lista de Figuras | S4 | ✅ Figuras 9–18 (P08) |
| T-09 | Adequar a seção 3.1 (classificação da pesquisa e estudo de caso) com Gil (2002) e Ventura (2007) | S4 | ✅ (P10) |
| T-10 | Trocar as figuras do TCC por capturas da versão atual (v0.4.1) | S4 | ✅ Figuras 2–13 (P12) |
| T-11 | Manual de uso da aplicação, por algoritmo (Apêndice A do TCC) | S4 | ✅ [11-manual-de-uso.md](11-manual-de-uso.md) (P12) |
| T-12 | Trocar a Figura 1 do TCC (ciclo do Scrum) pelo diagrama de módulos da aplicação (comentário do orientador) | S4 | ✅ [modulos-da-aplicacao.svg](img/modulos-da-aplicacao.svg) (P13) |
| T-13 | Revisar o texto do TCC (contradições, gramática, estrutura, índices) | S4 | 🔄 lista de correções em [12-revisao-pre-banca.md](12-revisao-pre-banca.md) (P14); correções com a equipe |
| T-14 | Apresentação preliminar para a pré-banca | S4 | ✅ 23 slides (P14) |
| T-15 | Sumário completo e Lista de Figuras com páginas | S4 | ✅ P15; remedido no P16 |
| T-16 | Conclusão, Resumo e Abstract | S4 | ✅ P16; revisão da equipe e do orientador |
| T-17 | Revisão final de formatação (ABNT) e da apresentação | S4 | ✅ P17; `TCC_Arielce_Rafael_final.docx` |
| T-18 | Roteiro da defesa (20 min, dividido entre os autores) e perguntas da banca | S4 | ✅ P18; 23 slides após o P19 |
| T-19 | Marca do IFSULDEMINAS (Campus Machado) no cabeçalho e no rodapé do site, com autores e orientador | S4 | ✅ P21 |
| T-20 | Apresentação refeita no modelo enviado pelo orientador (Canva) | S4 | ✅ P22; 26 slides |
| T-03 | Redesenhar só as células alteradas (se o FPS web for baixo) | S1 | ⏳ |

## Defeitos
| ID | Defeito | Sprint | Status |
|---|---|---|---|
| BUG-01 | Clicar em um interruptor ("Mostrar setas da política", "Mostrar distâncias") rolava a página e cortava a tela ao meio no modo aplicativo | S4 | ✅ v0.4.1 (P08) |
