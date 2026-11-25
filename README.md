# Previsão de Absenteísmo no Restaurante Universitário da UFSM

## O que é
No Restaurante Universitário (RU) do Campus I da UFSM, em média 35,8% dos agendamentos diários não se convertem em refeições servidas (cerca de 2.447 faltas por dia), gerando sobreprodução, desperdício de alimentos e custos operacionais desnecessários. Este sistema especifica e avalia um modelo de Regressão Linear Múltipla com médias móveis (7, 30 e 90 dias) e sazonalidade semanal para prever o volume diário de faltas e compará-lo a um baseline sazonal, apoiando o planejamento da produção de refeições. Todos os dados utilizados são agregados diários, sem exposição de dados pessoais (LGPD).

Quem usa: **Analista de Dados** (usuário direto, responsável por exportar a *view* em CSV, executar o script e interpretar os resultados) e **Equipe de Gestão e Produção do RU – Campus I** (consome as métricas e previsões para ajustar a produção). Outros interessados incluem a Administração do Banco de Dados (fornece a *view*), a Assistência Estudantil/Administração da UFSM, o docente coautor (revisor metodológico) e os comensais (beneficiários).

## Como usar
1. Obtenha junto à Administração do Banco de Dados o arquivo CSV exportado da *view* do RU contendo as 8 colunas obrigatórias (`DATA`, `TOTAL_AGENDAMENTOS`, `TOTAL_REFEICAO`, `FALTAS`, `DIA_SEMANA`, `MEDIA_MOVEL_7_DIAS`, `MEDIA_MOVEL_30_DIAS` e `MEDIA_MOVEL_90_DIAS`).
2. Execute o script pela linha de comando informando o caminho do arquivo CSV; o sistema valida o esquema, remove registros incompletos, ordena cronologicamente e avisa em `stderr` caso haja divergência no cálculo de `FALTAS`.
3. Aguarde o treinamento automático da Regressão Linear Múltipla e do Baseline (média histórica por dia da semana) usando a partição cronológica 80% treino / 20% teste.
4. Analise no terminal o comparativo das métricas de erro (MAE, RMSE, $R^2$ e WAPE) e a tabela de faltas reais versus estimadas (inteiras e não negativas) e repasse as estimativas à gestão do RU para apoiar o planejamento diário.

## Como rodar
O projeto possui especificação completa em Engenharia de Software e um script procedural de linha de comando (`modelo_faltas_ru.py`) oriundo do Projeto Integrador I, que requer **Python $\ge 3.10$** e até 3 dependências principais (`numpy`, `pandas` e `scikit-learn`).

Para executar o pipeline a partir de um ambiente com as dependências instaladas:

```bash
pip install numpy pandas scikit-learn
python3 vw_faltas_diarias_ru_campus_i.csv modelo_faltas_ru.py
```

> **Observação de escopo atual:** A versão atual lê o CSV localmente, retreina os modelos a cada execução e exibe métricas e previsões no terminal (sem acesso direto ao banco e sem persistência do modelo). Os requisitos de exportação em CSV (`RF-04`), parametrização por linha de comando (`RF-05`), a refatoração para o padrão *Strategy* (`PB17`) e a suíte de testes automatizados com `pytest` (`PB07` – cenários `CT02` a `CT04`) estão especificados e planejados no backlog do produto, ainda sem implementação concluída neste repositório.

## Onde está cada parte
- `documento-final.pdf`: documento completo do projeto com visão geral, requisitos (RF e RNF), histórias de usuário, casos de uso, processo Scrum e backlog, diagramas UML, arquitetura em 3 camadas, decisão arquitetural, padrão Strategy, casos de teste e matriz de rastreabilidade.
- `apresentacao.pdf`: slides da apresentação do projeto (10 slides, cobrindo do problema aos casos de teste e próximos passos).
- `diagramas/`: imagens dos diagramas elaborados no projeto (Casos de Uso, Classes, Sequência, Estados, Arquitetura em 3 Camadas e Padrão Strategy).

> Todos os arquivos podem ser acessados pelo repositório no GitHub

## Uso de IA
Durante a elaboração do trabalho foram utilizadas ferramentas de IA generativa como apoio, com revisão integral e decisões técnicas sob responsabilidade do autor:

| Ferramenta | Para que foi usada | O que foi conferido ou alterado |
| :--- | :--- | :--- |
| **Gemini** | Tirar dúvidas sobre LaTeX, estruturar o `README.md`, elaborar os slides da apresentação e o roteiro de fala. | Revisão completa dos textos, adaptação das informações ao template oficial do `README.md` e conferência de todos os números, diagramas e requisitos em relação ao `documento-final.pdf`. |
| **Gemini Notebook** | Esclarecer dúvidas conceituais e práticas de Engenharia de Software. | Validação de todo o conteúdo teórico com os materiais e slides de Engenharia de Software disponibilizados no Moodle da disciplina. |
| **Prism** | Identificar e corrigir erros de sintaxe e formatação em LaTeX no documento final. | Conferência manual da compilação e da formatação de todas as tabelas e quadros no PDF final. |