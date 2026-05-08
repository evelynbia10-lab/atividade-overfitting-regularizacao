# Atividade Prática — Overfitting, Underfitting e Regularização

## Objetivo

Este projeto tem como objetivo analisar o comportamento de modelos de Deep Learning em diferentes cenários:

- Underfitting;
- Overfitting;
- Regularização com Dropout;
- Uso de EarlyStopping;
- Comparação das curvas de aprendizado.

## Dataset utilizado

Foi utilizado o dataset Fashion MNIST, composto por imagens em escala de cinza de roupas e acessórios.

## Estrutura do projeto

```text
encontro12/
├── atividade_overfitting.ipynb
├── requirements.txt
└── README.md
```

## Como executar

1. Crie o ambiente virtual:

```bash
python -m venv venv
```

2. Ative o ambiente virtual.

No Windows:

```bash
venv\Scripts\activate
```

No Mac/Linux:

```bash
source venv/bin/activate
```

3. Instale as dependências:

```bash
pip install -r requirements.txt
```

4. Abra o arquivo `atividade_overfitting.ipynb` no VS Code ou Jupyter Notebook.

5. Execute as células em ordem.

## Bibliotecas utilizadas

- TensorFlow/Keras: criação e treinamento dos modelos;
- Matplotlib: geração dos gráficos;
- NumPy: operações matemáticas e manipulação de dados.

## Observação

O número exato da época em que o EarlyStopping interrompe o treinamento pode variar de acordo com a execução.
