Para este laboratório da DIO sobre AWS SageMaker Canvas, organizei todo o conteúdo com foco em MLOps No-Code, evidenciando a agilidade analítica e o valor prático que a ferramenta entrega ao longo do ciclo de Machine Learning.

🚀 Previsão de Estoque Inteligente com AWS SageMaker Canvas

Este repositório reúne a documentação e os artefatos de um projeto de Machine Learning No-Code para previsão de estoque, desenvolvido durante o bootcamp da Digital Innovation One (DIO).
O principal objetivo é mostrar, de forma prática, como a inteligência artificial pode ser aplicada para otimizar a cadeia de suprimentos, combinando baixo esforço de codificação com alto rigor analítico.

🛠️ Tech Stack & Arquitetura

Plataforma: Amazon SageMaker Canvas

Dados: Dataset com 500 registros (Séries Temporais)

Abordagem: Time-Series Forecasting (No-Code ML)

Governança: AWS IAM & Amazon S3

📋 Fluxo do Projeto (Step-by-Step)

Seguindo o framework proposto no repositório original, o desenvolvimento do projeto ocorreu conforme as etapas abaixo:

Selecionar Dataset de Origem
Upload do arquivo dataset-500-curso-sagemaker-canvas-dio.csv no SageMaker Canvas.

Análise Exploratória Inicial
Identificação das colunas ID_PRODUTO, DIA, FLAG_PROMOCAO e da variável alvo QUANTIDADE_ESTOQUE.

Construção e Treinamento do Modelo

Seleção do tipo de modelo: Time Series Forecasting

Parametrização:

ID da Série: ID_PRODUTO

Timestamp: DIA

Target: QUANTIDADE_ESTOQUE

Engine: Standard Build, priorizando maior precisão estatística nas métricas de erro.

Análise do Modelo
Após o treinamento, o modelo foi avaliado com métricas amplamente utilizadas como benchmarks de mercado:

Avg. wQL (Weighted Quantile Loss): Avaliação da precisão da distribuição das previsões.

MAPE / RMSE: Medição do desvio das previsões em relação ao estoque real.

Impacto de Variáveis: Análise da influência da FLAG_PROMOCAO nos picos de demanda.

Previsões

Single Prediction: Análise pontual de SKUs específicos para os próximos 5 dias.

Batch Prediction: Geração de previsões em massa para todo o portfólio de produtos.

Exportação dos Resultados
Os resultados foram exportados para posterior análise em ferramentas de BI, como Power BI e Amazon QuickSight.

💡 Insights e Conclusões Técnicas

Como especialista em dados, os principais aprendizados extraídos deste laboratório foram:

Agilidade de Negócio: O SageMaker Canvas reduz significativamente o Time-to-Market para provas de conceito (PoCs).

Qualidade dos Dados (GIGO): Mesmo em uma abordagem No-Code, a qualidade do modelo depende diretamente de um pipeline de ETL bem estruturado, como aqueles construídos com PySpark.

Ajuste de Promocionais: O modelo identificou corretamente que produtos em promoção exigem um estoque de segurança aproximadamente 20% maior.

👤 Autor

Edson G Chaves

Data Engineer com mais de 20 anos de sólida experiência em Tecnologia da Informação.

Mestre em Administração de Empresas (MUST University) | MBA em Big Data e Data Science (FIAP).

Responsável por soluções de dados no Itaú e entusiasta de IA e LLMOps.

📄 Licença

Este projeto está sob a licença MIT.
Consulte o arquivo LICENSE para mais detalhes.
