# Análise de dados do iFood

---

### **Visão Geral do Projeto**

Este projeto tem como objetivo principal analisar a relação entre a categoria do restaurante e a avaliação do usuário, utilizando dados de restaurantes do iFood coletados em novembro de 2020 e fevereiro de 2021.

### **Tecnologias e Bibliotecas Utilizadas**

O projeto foi desenvolvido em **Python** e utilizou as seguintes bibliotecas:
* **pandas**: Para manipulação e análise de dados.
* **matplotlib** e **seaborn**: Para visualização de dados.
* **scipy** e **statsmodels**: Para a realização dos testes estatísticos.

---

### **Metodologia de Análise**

A análise seguiu um fluxo de trabalho estruturado, composto pelas seguintes etapas:

1.  **Carregamento e Concatenação de Dados**: Foram carregados dados de dois arquivos CSV de diferentes períodos e, posteriormente, unidos em um único *dataframe*.
2.  **Limpeza e Renomeação**: As colunas foram renomeadas para padronização e as colunas irrelevantes foram removidas, mantendo apenas as seguintes variáveis para a análise:
    * `categoria`
    * `taxa_entrega`
    * `tempo_entrega`
    * `distancia_km`
    * `nome_restaurante`
    * `faixa_preco`
    * `avaliacao`
3.  **Análise Estatística**: A etapa central da análise consistiu na aplicação de dois testes estatísticos para validar as hipóteses sobre a relação entre a categoria e a avaliação:
    * **Análise de Variância (ANOVA)**: Utilizada para determinar se a avaliação do usuário está fortemente conectada à categoria do restaurante, indicando se há diferenças estatisticamente significativas entre as médias de avaliação das diferentes categorias.
    * **Teste de Tukey**: Usado como um teste *post-hoc* para identificar quais categorias específicas apresentam as maiores diferenças de avaliação em comparações diretas, permitindo uma classificação robusta das categorias com base em seu desempenho.

### **Conclusão Principal**

A análise estatística demonstrou que a avaliação do usuário tem uma forte conexão com a categoria do restaurante. O **Teste de Tukey** permitiu identificar quais categorias se destacam de forma consistente, revelando aquelas com maior número de "vitórias estatisticamente significativas" em relação às demais.
