# Roteiro de Fala — Engenharia de Software (8 minutos)

**Projeto:** Previsão de Absenteísmo no Restaurante Universitário (RU) da UFSM  
**Apresentador:** Gabriel Camolezi

> Roteiro estimado para 8 minutos. Use as falas como guia, sem precisar decorar literalmente.

## Slide 1 — Capa (0:00–0:15 | 15 s)
“Olá, professor e colegas. Eu sou Gabriel Camolezi e vou apresentar a aplicação de Engenharia de Software ao nosso projeto: previsão de absenteísmo no Restaurante Universitário da UFSM.”

## Slide 2 — Problema, usuários e escopo (0:15–1:00 | 45 s)
“No RU do Campus I, uma parcela significativa dos agendamentos não se converte em refeições servidas, o que contribui para desperdício e custos. Nosso objetivo é prever o número diário de faltas, comparando o modelo com um baseline sazonal. A solução usa dados agregados, sem dados pessoais. O analista de dados executa o sistema e a gestão do RU usa os resultados para planejar a produção. Nesta primeira versão, não incluímos acesso direto ao banco, persistência do modelo, variáveis climáticas nem outros campi.”

## Slide 3 — Requisitos, história e casos de uso (1:00–2:10 | 1 min 10 s)
“Definimos requisitos funcionais e não funcionais verificáveis, como tempo de execução e limite de parâmetros interpretáveis. O requisito central é o RF-02, associado à história H2: treinar com os 80% iniciais da série e prever os 20% finais, produzindo valores inteiros e não negativos. No caso de uso UC01, o analista solicita a previsão, que reúne carregamento, treinamento e avaliação. O sistema também pode emitir um aviso quando identifica inconsistência nos dados.”

## Slide 4 — Scrum, backlog e Sprint 1 (2:10–2:50 | 40 s)
“Adotamos Scrum, com sprints de duas semanas, para desenvolver incrementalmente e obter feedback periódico. O backlog foi organizado em 18 itens distribuídos em seis sprints. A primeira prioriza saneamento e particionamento temporal; a segunda implementa a previsão; as próximas avançam em avaliação, exportação, interface de linha de comando e arquitetura Strategy. A Sprint 1 prevê validar os registros e a partição treino-teste com testes. Nossa definição de pronto inclui revisão no Git, lint sem problemas e comportamento de erro compatível com os testes.”

## Slide 5 — Diagrama de classes (2:50–3:40 | 50 s)
“O diagrama de classes representa os principais componentes e suas relações. A BaseDados recebe os registros diários, realiza o saneamento e organiza a partição de treino e teste. A partição utiliza o ModeloRegressao para treinar e gerar previsões, enquanto o Baseline fornece uma referência de comparação. O Relatorio reúne as métricas dos dois modelos, garantindo que a avaliação seja comparativa.”

## Slide 6 — Sequência e estados (3:40–4:30 | 50 s)
“No diagrama de sequência, o analista inicia a execução; o sistema carrega os dados, treina com a parte inicial da série, prevê o período de teste, calcula métricas e apresenta o relatório. O diagrama de estados mostra esse fluxo desde os dados carregados até o relatório. Se ocorrer uma falha — por exemplo, arquivo sem coluna obrigatória ou treino vazio — o sistema vai para o estado de erro e encerra com código diferente de zero.”

## Slide 7 — Arquitetura em camadas e decisão arquitetural (4:30–5:30 | 1 min)
“Organizamos a solução em três camadas: Apresentação, com interface e relatório; Regras de Sistema, com saneamento e treinamento; e Dados, com o CSV e as métricas. Essa separação permite mudar a interface ou a origem dos dados com menos impacto nas regras. Na decisão arquitetural, optamos por funções procedurais nesta versão porque o escopo é pequeno e as bibliotecas já atendem ao fluxo. Evitamos criar uma hierarquia de classes antes de ela ser necessária. A consequência é simplicidade agora, mas maior dificuldade para expandir o fluxo principal no futuro.”

## Slide 8 — Padrão Strategy (5:30–6:20 | 50 s)
“Para facilitar a expansão futura, propomos o padrão Strategy. O serviço de previsão dependeria de uma interface ModeloPrevisao, com operações de treinamento e previsão, e cada algoritmo implementaria essa interface. Assim, seria possível adicionar ou comparar modelos, como Ridge ou Random Forest, sem alterar o fluxo principal. A vantagem é reduzir acoplamento e facilitar extensões; o custo é a abstração inicial e a necessidade de testes de contrato.”

## Slide 9 — Testes, resultados e rastreabilidade (6:20–7:30 | 1 min 10 s)
“Este slide reúne validação, resultados e rastreabilidade. No teste de aceitação com dados reais, usamos 827 registros para treino e 207 para teste. A regressão apresentou WAPE de 12,87% e R² de 0,865, com erro médio inferior ao baseline sazonal. Os cinco casos de teste cobrem o fluxo normal, arquivo inválido, limpeza e ordenação, aviso de divergência na coluna de faltas e limites das previsões, que devem ser inteiras e não negativas. A matriz de rastreabilidade conecta requisitos, histórias, casos de uso, classes e testes, destacando o RF-02.”

## Slide 10 — Conclusão (7:30–8:00 | 30 s)
“Como principal aprendizado, um modelo preditivo precisa de validação de dados, tratamento de erros e testes de limites para ser útil na prática. Como próximos passos, pretendemos automatizar os testes, implementar exportação CSV e CLI, refatorar para Strategy e incorporar variáveis como chuva e calendário acadêmico. Obrigado pela atenção; fico à disposição para perguntas.”

---

## Apoio para a arguição

- **Coluna ausente versus divergência em FALTAS:** coluna ausente impede o processamento e gera erro; divergência no cálculo de faltas gera aviso, mas a execução pode continuar.
- **Por que Strategy não foi implementado na versão inicial?** Há poucos modelos e um fluxo simples. A abstração foi planejada para a expansão, evitando complexidade prematura.
- **Por que Scrum?** Entregas incrementais e pontos regulares de revisão e feedback.
- **Como suportar acesso mobile ou banco de dados?** A arquitetura em camadas permite concentrar mudanças na camada de Apresentação ou Dados, preservando as regras do sistema.
