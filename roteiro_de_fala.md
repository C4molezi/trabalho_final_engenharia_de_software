# Roteiro de Fala — Apresentação de Engenharia de Software (8 Minutos)

**Projeto:** Previsão de Absenteísmo no Restaurante Universitário da UFSM  
**Apresentador:** Gabriel Augusto Camolezi  

---

## Slide 1 — Capa (`0:00 – 0:15` • 15 s)
> **Fala:**  
> "Olá, professor e colegas. Sou o Gabriel Camolezi e vou apresentar a Engenharia de Software aplicada ao meu projeto de PI I: a **Previsão de Absenteísmo no RU da UFSM**, por Regressão Linear Múltipla com médias móveis e sazonalidade semanal."

*Dica:* Passe rápido para o Slide 2.

---

## Slide 2 — Visão Geral: Problema, Usuários e Escopo (`0:15 – 1:00` • 45 s)
> **Fala:**  
> "No RU do Campus I, **35,8% dos agendamentos viram faltas** — cerca de **2.447 refeições desperdiçadas por dia**. O objetivo desta v1 é prever essas faltas e superar um *baseline* sazonal usando apenas dados agregados diários, sem dados pessoais. Os usuários diretos são o **Analista de Dados**, que executa o script CSV, e a **Gestão do RU**, que planeja a produção. Ficam fora da v1: acesso direto ao banco, persistência do modelo, variáveis climáticas e outros campi."

*Dica:* Aponte para os KPIs no topo e para o quadro amarelo de escopo.

---

## Slide 3 — Requisitos, História Principal e Casos de Uso (`1:00 – 2:10` • 1 min 10 s)
> **Fala:**  
> "Definimos 5 requisitos funcionais e 3 não funcionais conferíveis — como rodar em até 5 segundos (`RNF-01`) e ter no máximo 11 parâmetros interpretáveis (`RNF-02`). Nosso fio condutor até os testes é o **`RF-02`**, ligado à **História H2**: treinar nos 80% iniciais e prever os 20% finais com valores inteiros e não negativos. No **Diagrama de Casos de Uso**, o Analista dispara `UC01 – Prever Faltas`, que inclui carregar, treinar e avaliar, enquanto `Emitir aviso` estende o carregamento quando há divergência em `FALTAS`."

*Dica:* Acompanhe o destaque azul (`RF-02` $\rightarrow$ `H2` $\rightarrow$ `UC01`).

---

## Slide 4 — Processo Scrum, Backlog e Sprint 1 (`2:10 – 2:50` • 40 s)
> **Fala:**  
> "Escolhemos **Scrum com sprints de duas semanas** para evoluir o modelo de forma incremental com feedback rápido do docente e da gestão do RU. Estruturamos **18 itens em 6 sprints**: na Sprint 1 focamos saneamento e partição 80/20; na Sprint 2 entra o `RF-02`; e nas seguintes, avaliação, exportação, CLI e *Strategy*. A meta da Sprint 1 valida os **1.034 registros válidos** (827 treino e 207 teste) com `pytest`, e nossa **Definição de Pronto** exige revisão no Git, `flake8` limpo e mensagens de erro idênticas aos testes."

*Dica:* Destaque as Sprints 1–2 e o quadro verde de DoD.

---

## Slide 5 — Diagrama de Classes (`2:50 – 3:40` • 50 s)
> **Fala:**  
> "No **Diagrama de Classes**, `BaseDados` recebe `RegistroDiario`, faz o saneamento e tem composição `1 para 2` com `Particao` (treino e teste). Seguindo o fio do `RF-02`, cada `Particao` treina exatamente um `ModeloRegressao` (`1 para 1`), que gera objetos `Previsao` assim como o `Baseline`. Por fim, `Relatorio` compõe exatamente duas instâncias de `Metricas` (`1 para 2`), tornando obrigatória a comparação entre os dois modelos."

*Dica:* Percorra o diagrama da esquerda para a direita.

---

## Slide 6 — Diagramas de Comportamento: Sequência e Estados (`3:40 – 4:30` • 50 s)
> **Fala:**  
> "No **Diagrama de Sequência** à esquerda, o Analista aciona `main()`, que carrega o CSV via `view`, treina o `modelo` com os 80% iniciais (`RF-02`), gera previsões e métricas nos 20% finais e devolve o relatório. No **Diagrama de Estados** à direita, os dados avançam de *Carregados* até *Relatório exibido*, mas qualquer exceção — como coluna ausente ou treino vazio — desvia diretamente para o estado **Erro**, encerrando com código diferente de zero, coerente com o fluxo alternativo do `UC01`."

*Dica:* Aponte para a caixa vermelha **Erro** no diagrama da direita.

---

## Slide 7 — Arquitetura em 3 Camadas e Decisão em 4 Linhas (`4:30 – 5:30` • 1 min 00 s)
> **Fala:**  
> "Organizamos o sistema em **3 camadas** locais: **Apresentação** (CLI e relatório), **Regras de Sistema** (saneamento e treino do `RF-02`) e **Dados** (CSV da *view* e métricas). Assim, mudar a interface ou conectar direto ao banco afeta apenas uma camada. Na **Decisão em 4 linhas**: adotamos **funções procedurais** na v1 (**motivo**: escopo único e enxuto, já atendido por `pandas` e `scikit-learn`); **descartamos** hierarquias de classes agora por complexidade prematura; e a **consequência** é código legível hoje, mas difícil de expandir em `main()`."

*Dica:* Use a 4ª linha ("Consequência") como gancho direto para o Slide 8.

---

## Slide 8 — Padrão de Projeto: Strategy (`5:30 – 6:20` • 50 s)
> **Fala:**  
> "Para resolver essa expansão, escolhemos o padrão **Strategy**, evitando encher `main()` de `if/elif` ao adicionar Ridge, Random Forest ou variáveis climáticas. Aqui, `ServicoPrevisao` depende apenas da interface abstrata `ModeloPrevisao` (`treinar` e `prever`), implementada pela regressão e pelo *baseline*. **Fica mais fácil** plugar e comparar *N* modelos sem alterar o fluxo; **fica mais caro** pela indireção inicial para dois modelos e pela necessidade de testes de contrato."

*Dica:* Aponte para `<<abstract>> ModeloPrevisao` e as duas subclasses.

---

## Slide 9 — Casos de Teste, Resultados e Rastreabilidade (`6:20 – 7:30` • 1 min 10 s)
> **Fala:**  
> "Aqui no Slide 9 reunimos a validação prática e o fechamento do projeto em três blocos.No topo, temos o teste de aceitação com os dados reais do RU (CA01): usando 827 dias para treino e 207 para teste, a regressão teve um erro médio de 336 faltas (WAPE de 12,87%) e explicou 86,5% dos dados ($R^2$ de 0,865) — menos da metade do erro do baseline, que errou 780 faltas em média.No meio, a tabela mostra nossos 5 casos de teste: o CT01 valida o caminho normal completo; o CT02 testa um arquivo inválido faltando colunas, onde o sistema para com erro; o CT03 garante a limpeza de linhas com NULL e a ordenação das datas; o CT04 mostra que, se o número de faltas divergir da conta, o sistema apenas emite um aviso e continua rodando; e o CT05 testa os valores-limite da previsão, como -0.1, 0.0 e números quebrados, garantindo que a saída seja sempre inteira e nunca negativa.Por fim, na tabela de baixo, a Matriz de Rastreabilidade amarra o projeto de ponta a ponta — com destaque na linha azul para o nosso fio condutor RF-02, ligando requisito, história, casos de uso, classes e testes"

---

## Slide 10 — Fechamento e Agradecimento (`7:30 – 8:00` • 30 s)
> **Fala:**  
> "Como aprendizado principal, ficou claro que um modelo preditivo só gera valor operacional quando cercado de validação de dados, tratamento de erros e testes de limite. Os próximos passos são automatizar `CT02–CT04` em `pytest`, entregar exportação CSV (`RF-04`) e CLI (`RF-05`), refatorar para *Strategy* e incluir chuva (INMET) e calendário acadêmico. Muito obrigado pela atenção, fico à disposição para perguntas!"

---

## Cola Rápida para os 4 Minutos de Arguição (Critério C10)

- **Divergência em `FALTAS` vs. coluna ausente:** Coluna ausente (`CT02`) impede o cálculo e interrompe via `ValueError` (estado **Erro**, código $\neq 0$). Divergência em `FALTAS` (`CT04`) apenas emite `AVISO` em `stderr` (`UC05`) e conclui normalmente (código `0`).
- **Por que não usou *Strategy* já na v1?** Pela decisão em 4 linhas: na v1 há apenas dois modelos fixos em execução única, então criar classes agora seria complexidade prematura; o *Strategy* entra na Sprint 6 (`PB17`) junto dos novos algoritmos.
- **Por que Scrum e não Kanban?** Pelas entregas incrementais bem definidas e pontos fixos de inspeção com o docente e a gestão do RU a cada duas semanas.
- **"E se o gestor pedir acesso pelo celular ou conexão direta ao banco?"** Graças às 3 camadas, acesso mobile altera só **Apresentação** e conexão direta ao banco altera só **Dados**, preservando intacta a camada de **Regras de Sistema**.