# 📊 Telecom X - Análise de Evasão de Clientes

## 🎯 Objetivo
Este projeto implementa uma análise completa de churn (evasão) de clientes da Telecom X, utilizando técnicas de ETL (Extração, Transformação e Carga) e análise exploratória de dados para identificar fatores que levam à perda de clientes.

## 🚀 Como Executar

### 1. Instalação das Dependências
```bash
pip install -r requirements.txt
```

### 2. Executar o Notebook
```bash
jupyter notebook TelecomX_BR.ipynb
```

## 📁 Estrutura do Projeto

- **`TelecomX_BR.ipynb`** - Notebook principal com toda a análise
- **`TelecomX_Data.json`** - Dados brutos dos clientes
- **`TelecomX_dicionario.md`** - Dicionário de dados explicando cada variável
- **`requirements.txt`** - Dependências Python necessárias

## 🔍 O que a Análise Inclui

### 📌 **Extração**
- Importação e carregamento dos dados JSON
- Configuração das bibliotecas de visualização
- Verificação inicial da estrutura dos dados

### 🔧 **Transformação**
- Limpeza de dados (valores nulos, duplicatas)
- Conversão de tipos de dados
- Criação de variáveis derivadas
- Preparação para análise

### 📊 **Carga e Análise**
- **Análise da Variável Target (Churn)**
  - Distribuição geral de churn
  - Visualizações comparativas

- **Análise de Fatores Demográficos**
  - Gênero, Senior Citizen, Parceiro, Dependentes
  - Impacto no comportamento de churn

- **Análise de Serviços e Contratos**
  - Tipo de contrato, serviço de internet
  - Total de serviços contratados
  - Tempo de permanência (tenure)

- **Análise Financeira**
  - Cobranças mensais e totais
  - Métodos de pagamento
  - Fatura digital

- **Análise de Correlação**
  - Matriz de correlação entre variáveis numéricas
  - Identificação de fatores mais influentes

### 📄 **Relatório Final**
- Resumo executivo com insights principais
- Recomendações estratégicas
- Estatísticas detalhadas por segmento

## 🎨 Visualizações Incluídas

- Gráficos de barras e pizza para distribuição de churn
- Histogramas para análise de valores
- Heatmaps de correlação
- Gráficos comparativos por segmentos
- Análises multivariadas

## 💡 Insights Principais

A análise revela padrões importantes como:
- **Contratos mensais** têm maior taxa de churn
- **Senior Citizens** são mais propensos a sair
- **Clientes sem parceiro/dependentes** têm maior risco
- **Serviço de fibra óptica** apresenta desafios de retenção
- **Valores mensais** influenciam significativamente o churn

## 🚀 Próximos Passos

Após esta análise exploratória, a equipe pode:
1. Desenvolver modelos preditivos de churn
2. Implementar estratégias de retenção baseadas nos insights
3. Criar campanhas segmentadas por perfil de cliente
4. Monitorar KPIs de retenção em tempo real

## 📊 Tecnologias Utilizadas

- **Python** - Linguagem principal
- **Pandas** - Manipulação de dados
- **NumPy** - Computação numérica
- **Matplotlib** - Visualizações básicas
- **Seaborn** - Visualizações estatísticas avançadas
- **Jupyter Notebook** - Ambiente de desenvolvimento

## 👨‍💻 Autor

Desenvolvido como parte do projeto "Churn de Clientes" da Telecom X, demonstrando habilidades em análise de dados e ETL.

---

**⚠️ Nota:** Certifique-se de que todos os arquivos de dados estejam na mesma pasta do notebook antes de executar a análise. 