# P15 · Sumário completo e Lista de Figuras com páginas

| Campo | Valor |
|---|---|
| Data | 30/11/2026 |
| Sprint | S4 |
| Item(ns) do backlog | T-13 (revisão: itens 1.4, 1.9, 2.1 e 2.2), T-15 |
| Autor do prompt | Rafael |
| Ferramenta / modelo | Claude Code (Claude Opus 5.5) |

## Prompt enviado

```text
Faça o sumário completo e arrume o sumário das imagens também
```

## O que foi feito

- **Arquivo gerado:** `TCC_Arielce_Rafael_sumario.docx`, feito a partir de
  `TCC_Arielce_Rafael_modulos.docx`. Passou na validação do esquema OOXML. Como os outros .docx,
  fica fora do git.

### Títulos (pré-requisito do Sumário)

- **Estilos de título:**
  - 1.1, 2.1, 2.2, 2.3, 3.1 e 4.1 passaram a usar *Título 2*;
  - 1.1.1 e 1.1.2 passaram a usar *Título 3*;
  - a aparência no texto não mudou: negrito, 12 pt, alinhado à margem.
- **Título vazio:** o título de nível 1 vazio entre a Conclusão e as Referências foi apagado
  (revisão 1.4).
- **Títulos sem número:** REFERÊNCIAS ficou sem indicativo numérico e centralizado; antes
  saía como "6.". O APÊNDICE A virou título de nível 1, sem número.
- **Indicativo sem ponto:** "1. INTRODUÇÃO" passou a "1 INTRODUÇÃO" (NBR 6024), como já era
  nas seções "2.1".
- **Página nova:** "2 REFERENCIAL TEÓRICO" e "4 RESULTADOS E DISCUSSÃO" começavam no meio da
  página; o "2" ficava sozinho no pé da página 10. Agora começam em página nova, como os
  demais capítulos (NBR 14724).

### Sumário

- **Campo de sumário automático** (níveis 1 a 3, com links), com 15 entradas de
  1 INTRODUÇÃO até o APÊNDICE A.
- **Entradas e páginas:**

  | Entrada | Pág. |
  |---|---|
  | 1 INTRODUÇÃO | 9 |
  | 1.1 OBJETIVOS | 10 |
  | 1.1.1 Objetivo Geral | 10 |
  | 1.1.2 Objetivos Específicos | 10 |
  | 2 REFERENCIAL TEÓRICO | 11 |
  | 2.1 A Evasão nos Cursos da Área de Tecnologia e Computação | 11 |
  | 2.2 Fatores Críticos e o Impacto do Ensino de Algoritmos e Programação | 12 |
  | 2.3 Tecnologias para o Desenvolvimento do Ambiente Virtual | 13 |
  | 3 MATERIAIS E MÉTODOS | 14 |
  | 3.1 Metodologia Adotada | 14 |
  | 4 RESULTADOS E DISCUSSÃO | 18 |
  | 4.1 Discussão | 27 |
  | 5 CONCLUSÃO | 29 |
  | REFERÊNCIAS | 30 |
  | APÊNDICE A – MANUAL DE USO DO LABIRINTO PLAYGROUND | 32 |

### Lista de Figuras

- **Números de página:** os 15 "XX" foram trocados pela página de cada figura:

  | Figura | Pág. |
  |---|---|
  | 1 | 17 |
  | 2 e 3 | 19 |
  | 4 | 20 |
  | 5 | 21 |
  | 6 | 22 |
  | 7 e 8 | 23 |
  | 9 | 24 |
  | 10 e 11 | 25 |
  | 12 e 13 | 26 |
  | 14 | 33 |
  | 15 | 34 |

- **Formato de tabela:** a lista virou uma tabela sem bordas, com a legenda numa coluna e a
  página na outra. No Google Docs, a tabulação à direita não passa do recuo do parágrafo;
  quando a legenda enchia a última linha, o número caía sozinho na linha de baixo
  (Figuras 6 e 14). Na tabela, o número fica sempre alinhado à direita.

### Como as páginas foram medidas

A equipe edita no Google Docs, e não há Word nem LibreOffice nesta máquina. O processo foi:

1. o .docx foi enviado ao Google Drive como cópia temporária, convertida para Google Docs;
2. a cópia foi exportada em PDF;
3. o número impresso no cabeçalho de cada página foi lido junto com a posição de cada título e
   de cada legenda.

Os números vieram da segunda medição, feita depois das quebras de página nos capítulos 2 e 4.
Uma terceira exportação, já com os números preenchidos, conferiu que todos batem. As quatro
cópias temporárias foram para a lixeira do Drive.

Capturas da conferência: [Sumário](../img/tcc-sumario.png) ·
[Lista de Figuras](../img/tcc-lista-de-figuras.png).

## Atenção

- **Páginas mudam:** os números valem para o texto atual. A folha de aprovação, o Resumo, o
  Abstract e a Conclusão ainda vão entrar e devem deslocar as páginas.
  - Sumário: no Google Docs, clique no sumário e em *Atualizar*; no Word, *Atualizar campo*.
  - Lista de Figuras: os números são digitados e precisam ser conferidos à mão.
- **Linhas pontilhadas:** o Google Docs não desenha as linhas pontilhadas entre o título e a
  página. No Word elas aparecem no Sumário. A NBR 6027 não as exige.
- **Contagem de páginas:** pela NBR 14724, a contagem começa na folha de rosto, e a capa não
  conta. O documento conta desde a capa: a Introdução sai como página 9, mas pela norma seria
  8. Não foi alterado, porque segue o modelo usado pela equipe. Vale confirmar com o
  orientador.
- **Capa:** na paginação do Google Docs, o "2026" da capa passa para o alto da página 2, junto
  da folha de rosto. A capa precisa de menos linhas em branco.

## Revisão da equipe
- Aceito:
- Alterado:
- Rejeitado:

## Evidências
- `TCC_Arielce_Rafael_sumario.docx` (pasta do TCC, fora do git)
- [12-revisao-pre-banca.md](../12-revisao-pre-banca.md): itens 1.4, 1.9, 2.1 e 2.2 atualizados
