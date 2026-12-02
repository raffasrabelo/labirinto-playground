# Registro de Prompts

Esta pasta documenta o uso de IA generativa no desenvolvimento, para que ele possa ser
**citado no TCC** (Metodologia e Apêndice) e auditado pelos stakeholders.

## Como funciona

1. Antes de pedir algo à IA, copie o prompt correspondente do [catálogo](catalogo.md) (C01, C02...)
   (ou escreva um novo usando o [modelo](_modelo-prompt.md)).
2. Depois da resposta, crie um arquivo `PXX-titulo-curto.md` (ex.: `P01-build-web.md`) com o
   registro preenchido: o que foi pedido, o que foi gerado, **o que a equipe mudou** e onde o
   resultado foi parar (arquivos e commit).
3. Atualize a tabela de índice abaixo.

> A conversa de **planejamento inicial do projeto não entra neste registro** (decisão da equipe).
> O registro começa no P01.

## Estrutura padrão de um prompt

Todo prompt segue seis blocos. Assim ele fica reproduzível e fácil de citar:

| Bloco | Pergunta que responde |
|---|---|
| **Papel** | Que tipo de especialista a IA deve ser? |
| **Contexto** | Em que ponto o projeto está? Que arquivos importam? |
| **Tarefa** | O que exatamente deve ser feito nesta interação? |
| **Restrições** | O que não pode mudar? Que tecnologias usar ou evitar? |
| **Critérios de aceite** | Como saberemos que ficou pronto? |
| **Formato da saída** | Código, documento, lista, diagrama? |

## Índice de prompts executados

| ID | Data | Sprint | Item do backlog | Título | Autor |
|---|---|---|---|---|---|
| [P01](P01-build-web.md) | 27/10/2026 | S0 | US-06, US-08 | Build web com pygbag | Rafael |
| [P02](P02-github-pages.md) | 27/10/2026 | S0 | US-06, US-07, T-02 | Repositório e publicação no GitHub Pages | Rafael |
| [P03](P03-interface-hibrida.md) | 27/10/2026 | S0 | T-05, RNF08 | Interface híbrida: HTML/CSS + labirinto em Pygame | Rafael |
| [P04](P04-q-learning.md) | 11/11/2026 | S3 | US-16 a US-20, US-26 | Implementação do Q-Learning (v0.3) e roteiro de aula | Rafael |
| [P05](P05-valores-tabela-q.md) | 18/11/2026 | S3 | US-27 | Valores da tabela Q no labirinto e inspetor (sugestão do orientador) | Rafael |
| [P06](P06-layout-aplicativo.md) | 18/11/2026 | S3 | US-28, RNF08 | Layout de aplicativo: labirinto sempre visível | Rafael |
| [P07](P07-visualizar-valores.md) | 27/11/2026 | S4 | US-29, T-07 | Seletor "Visualizar no labirinto" e discussão do TCC (sugestões do orientador) | Rafael |
| [P08](P08-correcao-interruptor-figuras.md) | 27/11/2026 | S4 | BUG-01, T-08 | Correção do interruptor (v0.4.1) e figuras da v0.3–v0.4 no TCC | Rafael |
| [P09](P09-remocao-referencias.md) | 27/11/2026 | S4 | T-07 | Remoção de duas referências da discussão do TCC | Rafael |
| [P10](P10-metodologia-estudo-de-caso.md) | 27/11/2026 | S4 | T-09 | Seção 3.1: classificação da pesquisa e estudo de caso | Rafael |
| [P11](P11-tamanhos-e-classificacao.md) | 27/11/2026 | S4 | T-07, T-09 | Tamanhos de labirinto na discussão e coerência da seção 3.1 | Rafael |
| [P12](P12-figuras-atuais-e-manual.md) | 27/11/2026 | S4 | T-10, T-11 | Figuras só da versão atual e manual de uso (Apêndice A) | Rafael |
| [P13](P13-diagrama-de-modulos.md) | 27/11/2026 | S4 | T-12 | Diagrama de módulos no lugar da Figura 1 (comentário do orientador) | Rafael |
| [P14](P14-revisao-e-pre-banca.md) | 30/11/2026 | S4 | T-13, T-14 | Revisão do texto e apresentação da pré-banca | Rafael |
| [P15](P15-sumario-e-lista-de-figuras.md) | 30/11/2026 | S4 | T-13, T-15 | Sumário completo e Lista de Figuras com páginas | Rafael |
| [P16](P16-conclusao-resumo-abstract.md) | 30/11/2026 | S4 | T-13, T-16 | Conclusão, Resumo e Abstract | Rafael |
| [P17](P17-revisao-final-formatacao.md) | 30/11/2026 | S4 | T-13, T-14, T-17 | Revisão final de formatação, conferência de Lima Junior et al. (2015) e ajuste da apresentação | Rafael |
| [P18](P18-roteiro-da-defesa.md) | 30/11/2026 | S4 | T-18 | Roteiro da defesa dividido entre os dois e perguntas prováveis da banca | Rafael |
| [P19](P19-sem-versoes-da-aplicacao.md) | 30/11/2026 | S4 | T-17, T-18 | Retirada das versões da aplicação do texto, da apresentação e do roteiro | Rafael |
| [P20](P20-citacoes-e-destaque-nas-referencias.md) | 01/12/2026 | S4 | T-17 | Citações em maiúsculas e minúsculas (NBR 10520:2023) e títulos das referências em negrito | Rafael |
| [P21](P21-marca-ifsuldeminas-no-site.md) | 02/12/2026 | S4 | T-19 | Marca do IFSULDEMINAS no cabeçalho e no rodapé do site, com autores e orientador | Rafael |
| [P22](P22-apresentacao-no-modelo-do-orientador.md) | 02/12/2026 | S4 | T-18, T-20 | Apresentação refeita no modelo do orientador e roteiro da defesa renumerado | Rafael |

## Sugestão de texto para o TCC (Metodologia)

> "Durante o desenvolvimento, utilizou-se um assistente de IA generativa (Claude Code,
> Anthropic) como apoio à programação e à documentação. As interações foram estruturadas
> em prompts padronizados (papel, contexto, tarefa, restrições, critérios de aceite e formato
> de saída) e registradas integralmente no Apêndice X, junto com as alterações feitas pelos
> autores. Todo código gerado foi revisado, testado por meio de testes automatizados e
> validado nas Sprint Reviews, sendo a responsabilidade pelo conteúdo final dos autores."

*(Confirmar com o orientador se a instituição tem regras específicas sobre a declaração de uso de IA.)*
