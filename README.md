# Previsão de Aluguel de Bicicletas com Azure Machine Learning (AutoML)

Projeto prático desenvolvido durante o bootcamp da **DIO** baseado no laboratório oficial da Microsoft (*AI-900: Automated Machine Learning*).

## Relatório Completo com Evidências
Todas as etapas executadas no Azure Machine Learning Studio, métricas de avaliação e testes em tempo real estão documentados com capturas de tela no arquivo **`RentalBikes_Lab_Azure.pdf`** anexo neste repositório.

## Resumo do Projeto
* **Objetivo:** Prever a demanda diária de aluguéis de bicicletas (`rentals`) com base em dados históricos climáticos e sazonais (`Aluguel_de_bicicletas`).
* **Tarefa:** Regressão (Automated ML)
* **Melhor Algoritmo:** `VotingEnsemble`
* **Desempenho:**
  * **NRMSE:** `0.08534` (~8,5% de erro normalizado)
  * **R² Score:** `0.807` (80,7% de variância explicada)
  * **Correlação de Spearman:** `0.934`
* **Implantação e Teste:** Modelo publicado em um *Managed Online Endpoint* (`deskml-tyrnb`) e validado via requisição JSON em tempo real, retornando a previsão de **`346.55`** (~347 bicicletas alugadas).
* **Governança e FinOps:** Ajuste de cotas de vCPU, registro de fornecedores de recursos (`Microsoft.PolicyInsights` e `Microsoft.Cdn`) e exclusão do endpoint após os testes.
