# Ponderada: um Transformer para o abM

**Nome:** Felipe Karpovas Lisak  
**RA:** A2025.1A.0104

## Organização do repositório

```text
.
├── abm.py                         # Dados, RNN/LSTM e treino fornecidos
├── modelo.py                      # Implementação do Transformer
├── analise.py                     # Funções de análise
├── ponderada.ipynb                # Notebook original executado
├── resultados.json                # Resultados da execução original
├── caderno.pdf                    # Caderno preenchido
├── requirements.txt               # Dependências
├── testes/                        # Testes das implementações
├── docs/
│   └── caderno.html               # Formulário original
├── experimentos/
│   ├── resultados_consolidados.json
│   ├── repeticoes/
│   │   ├── seed_0/                # Notebook executado e resultados
│   │   ├── seed_1/                # Notebook executado e resultados
│   │   └── seed_2/                # Notebook executado e resultados
│   └── complementares/            # Notebooks e JSON de entrada escalar e distância
├── .gitignore
└── README.md
```

Os módulos e as dependências são compartilhados a partir da raiz. Os testes são executados com `python -m pytest testes -q`.

## Um Transformer resolve o abM melhor que uma RNN?

Nos meus experimentos, o Transformer foi mais consistente que a RNN simples e teve maior acurácia média, principalmente nas sequências de 40 posições. Isso vale para as configurações e sementes testadas, sem demonstrar uma superioridade universal da arquitetura.

| Modelo | Parâmetros | Acurácias com 16 posições, repetições 0 / 1 / 2 | Média com 16 posições | Acurácias com 40 posições, repetições 0 / 1 / 2 | Média com 40 posições |
| --- | ---: | --- | ---: | --- | ---: |
| Transformer | 17.379 | 100% / 100% / 100% | 100,00% | 100% / 100% / 100% | 100,00% |
| RNN simples | 12.899 | 100% / 68,30% / 100% | 89,43% | 32,60% / 33,20% / 34,10% | 33,30% |
| LSTM | 16.019 | 99,90% / 100% / 100% | 99,97% | 67,00% / 67,35% / 92,30% | 75,55% |

Com 16 posições, a RNN simples também chegou a 100% em duas repetições, e a LSTM ficou muito próxima do Transformer. Com 40 posições, o Transformer manteve 100%, a RNN simples ficou perto do acaso de 33,33% e a LSTM teve desempenho intermediário, com variação entre sementes. Portanto, os números favorecem o Transformer nesta comparação, especialmente no comprimento longo, mas não sustentam dizer que uma RNN não consegue resolver o abM.

## O que os meus próprios números sustentam, e o que não sustentam?

**O que sustentam:** o Transformer apresentou maior estabilidade de acurácia entre as três inicializações nos testes usuais. Nenhuma sequência do teste de 16 posições apareceu idêntica no treino, então os 100% não se explicam apenas por memorizar as sequências completas presentes no treino. Entretanto, no experimento que restringe as posições do M durante o treinamento, a acurácia em posições novas ficou entre 32,65% e 37,40%. Isso mostra que resolver sequências novas da mesma distribuição não equivale a aprender uma regra que funciona em qualquer posição.

A média sem posição foi 45,35%, próxima dos 46,25% da regra da maioria. Esse resultado é compatível com explorar contagens dos símbolos, sem localizar a posição alvo. Na repetição 0, o Transformer completo acertou o novo símbolo em 100% das trocas do alvo, enquanto trocar o vizinho de controle mudou 0% das respostas. Isso fornece evidência de dependência do alvo, mas os mapas de atenção e esse teste isolado não identificam todo o mecanismo interno.

**O que não sustentam:** não provam que todo Transformer seja melhor que toda RNN, nem que RNNs sejam incapazes de resolver abM. Foram apenas três inicializações, uma matrícula, um gap e um alfabeto. Os modelos têm números diferentes de parâmetros e pontos de leitura diferentes: o Transformer responde no M, enquanto RNN e LSTM respondem no fim da sequência. Usar os mesmos dados, épocas e taxa de aprendizado não iguala capacidade, custo computacional ou esforço de ajuste.

Os modelos de 40 posições foram treinados do zero nesse comprimento. Por isso, seus resultados não demonstram que um modelo treinado com 16 posições generalize diretamente para 40. Para uma afirmação mais ampla, seriam necessárias mais sementes, outras variantes do problema e controle do orçamento de treinamento, com medidas de dispersão e incerteza. Os resultados individuais e a configuração de cada execução estão em `experimentos/resultados_consolidados.json`.

