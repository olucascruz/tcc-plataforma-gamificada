# Plataforma gamificada: apêndice do TCC

Material complementar do Trabalho de Conclusão de Curso sobre uma plataforma de avaliação gamificada com geração automática de questões de múltipla escolha. O repositório reúne as telas, os diagramas, os resultados da avaliação e os prompts citados no texto. O nome da organização foi omitido.

## Sumário

- [Telas do sistema](#telas-do-sistema)
- [Fluxo de telas](#fluxo-de-telas)
- [Arquitetura (modelo C4)](#arquitetura-modelo-c4)
- [Modelagem de dados](#modelagem-de-dados)
- [Resultados da avaliação](#resultados-da-avaliação)
- [Wireframes](#wireframes)
- [Prompts das pipelines](#prompts-das-pipelines)

## Telas do sistema

### Acesso

| Entrar | Escolher tipo de conta |
|---|---|
| ![Tela de entrada](imagens/fluxo_de_telas/entrar.png) | ![Escolha do tipo de conta](imagens/fluxo_de_telas/instrutor/ecolher_tipo_de_conta.png) |

### Instrutor

| Avaliações | Criar avaliação |
|---|---|
| ![Lista de avaliações](imagens/fluxo_de_telas/instrutor/avaliações_instrutor.png) | ![Criação de avaliação](imagens/fluxo_de_telas/instrutor/criar_simulado.png) |

| Prévia da avaliação |
|---|
| ![Prévia da avaliação](imagens/fluxo_de_telas/instrutor/previa_avaliação.png) |

### Trainee

| Entrar na turma | Avaliações disponíveis |
|---|---|
| ![Entrada na turma](imagens/fluxo_de_telas/trainee/entrar_turma.png) | ![Avaliações do trainee](imagens/fluxo_de_telas/trainee/avaliações_trainee.png) |

| Regras | Realização |
|---|---|
| ![Regras da avaliação](imagens/fluxo_de_telas/trainee/regras_avaliacao.png) | ![Realização da avaliação](imagens/fluxo_de_telas/trainee/realizar_avaliação.png) |

| Resultado |
|---|
| ![Resultado](imagens/fluxo_de_telas/trainee/resultado.png) |

## Fluxo de telas

### Instrutor

![Fluxo de telas do instrutor](imagens/fluxo_de_telas/fluxo_de_tela_instrutor.png)

### Trainee

![Fluxo de telas do trainee](imagens/fluxo_de_telas/fluxo_de_telas_trainee.png)

Fontes em TikZ (LaTeX): [instrutor](imagens/fluxo_de_telas/fluxo_instrutor.tex) e [trainee](imagens/fluxo_de_telas/fluxo_trainee.tex).

## Arquitetura (modelo C4)

### Nível 1: contexto

![C4 nível 1](imagens/cmodel/nivel1_cmodel_v2.png)

### Nível 2: contêineres

![C4 nível 2](imagens/cmodel/nivel2_cmodel_v2.png)

### Nível 3: componentes do backend

![C4 nível 3](imagens/cmodel/nivel3_cmodel_v2.png)

Os arquivos vetoriais e o script que os gera estão em [`imagens/cmodel/fontes_v2`](imagens/cmodel/fontes_v2).

## Modelagem de dados

### Banco da aplicação

![DER do sistema](imagens/der/db_sistema_gamificado_diagram.png)

### Banco de questões

![DER do banco de questões](imagens/der/db_banco_questoes_diagram.png)

## Resultados da avaliação

![Escala Likert](imagens/graficos_resultados/grafico_likert_completo.png)

![Categorização das respostas abertas](imagens/graficos_resultados/categorizacao_respostas_bertas.png)

![Nuvem de palavras](imagens/graficos_resultados/nuvem_de_palavras.png)

Respostas anonimizadas: [`dados/avaliacao_plataforma_anonimizada.csv`](dados/avaliacao_plataforma_anonimizada.csv)

## Wireframes

Protótipos iniciais; a interface final está em [Telas do sistema](#telas-do-sistema).

| Nº | Tela |
|---|---|
| 1 | [Login](imagens/wireframes/1_sso.png) |
| 2 | [Escolha do tipo de conta](imagens/wireframes/2_escolher_tipo_de_conta.png) |
| 3 | [Instrutor: simulados](imagens/wireframes/3_instrutor_simulados.png) |
| 4 | [Instrutor: configuração do simulado](imagens/wireframes/4_instrutor_simulado_config.png) |
| 5 | [Instrutor: criar simulado](imagens/wireframes/5_instrutor_simulados_criar_simulado.png) |
| 6 | [Instrutor: importar do SoftExpert](imagens/wireframes/6_instrutor_Simulados_Importar_SoftExpert.png) |
| 7 | [Instrutor: turmas](imagens/wireframes/7_instrutor_turmas.png) |
| 8 | [Instrutor: instrutores](imagens/wireframes/8_instrutor_instrutores.png) |
| 9 | [Instrutor: gestão](imagens/wireframes/9_instrutor_gestao.png) |
| 10 | [Trainee: início](imagens/wireframes/10_trainee_inicio.png) |
| 11 | [Trainee: jogo](imagens/wireframes/11_trainee_game.png) |
| 12 | [Trainee: resultado](imagens/wireframes/12_trainee_ver_resultado.png) |
| 13 | [Trainee: ranking](imagens/wireframes/13_trainee_ranking.png) |
| 14 | [Trainee: conquistas](imagens/wireframes/14_trainee_conquistas.png) |

## Prompts das pipelines

| Pipeline | Abordagem | Prompts |
|---|---|---|
| P1 | Regras e modelo T5 | [`prompts/p1`](prompts/p1) |
| P2 | Cadeia de LLMs (Claude) | [`prompts/p2`](prompts/p2) |
| P3 | Modelos abertos locais | [`prompts/p3`](prompts/p3) |

A descrição de cada etapa e os modelos usados estão em [`prompts/README.md`](prompts/README.md).
