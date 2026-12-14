# Segmentação de Hemorragia Intracraniana em TC: U-Net versus limiar de Hounsfield

Projeto final da disciplina **Tópico Especial em Computação Gráfica (2026.2)**, PPG em Engenharia Elétrica, Universidade Federal do Recôncavo da Bahia (UFRB).

**Autoras:** Joana O. Silva e Nataly B. Pereira
**Professor:** José Valentim dos Santos Filho

## Pergunta

Quanto uma U-Net acrescenta a um simples limiar de densidade em Unidades de Hounsfield (HU) na segmentação de hemorragia intracraniana em tomografia computadorizada sem contraste, quando ambos são avaliados por exame sob o mesmo protocolo?

## Resultados principais

Conjunto de teste: 39 volumes. Dice calculado por exame.

| Método | Dice | Sensibilidade | Precisão |
|---|---|---|---|
| U-Net + DenseNet-121 (média ± dp, 3 sementes) | 0,572 ± 0,030 | 0,617 ± 0,021 | 0,567 ± 0,050 |
| Limiar de HU (55 HU) (média ± dp entre volumes) | 0,170 ± 0,161 | — | — |

Dice da U-Net por tamanho de lesão (tercis de voxels):

| Lesão | Dice |
|---|---|
| Pequena (até 14.002 voxels) | 0,337 ± 0,020 |
| Média (14.002 a 32.244) | 0,639 ± 0,045 |
| Grande (acima de 32.244) | 0,739 ± 0,029 |

## Conjunto de dados

Utilizamos o **BHSD** (*Brain Hemorrhage Segmentation Dataset*), com 192 exames de TC e máscaras por pixel para cinco subtipos de hemorragia. Neste trabalho, os subtipos foram agrupados em uma única classe (tarefa binária).

- Repositório oficial: https://github.com/White65534/BHSD
- Versão usada (Kaggle): `hoangxuanviet/multiclass-brain-hemorrhage-segmentation`, pasta `label_192`

**Licença dos dados:** o BHSD é distribuído sob licença não comercial e sem derivações (NC-ND). Os dados **não** estão incluídos neste repositório; cada usuário deve baixá-los diretamente da fonte.

## Estrutura do repositório

```
.
├── notebook.ipynb        # pipeline completo (Colab)
├── split_volumes.csv     # divisão treino/validação/teste por volume
├── config.json           # configuração dos experimentos
├── requirements.txt      # versões das bibliotecas
└── README.md
```

## Como executar

1. Abra `notebook.ipynb` no Google Colab e ative a GPU em *Ambiente de execução → Alterar tipo de ambiente de execução*.
2. Configure suas credenciais do Kaggle (`kaggle.json`) para baixar o conjunto.
3. Execute as seções na ordem:
   1. **Dados:** download, auditoria (R1), divisão (R2), janelamento e balanceamento
   2. **Funções utilitárias:** métricas e gráficos
   3. **Treino e validação:** U-Net com três sementes
   4. **Linha de base:** limiar de HU ajustado na validação
   5. **Resultados:** avaliação no conjunto de teste
   6. **Análise de erros:** matriz de confusão, Dice por tamanho de lesão e exemplos
   7. **Reprodutibilidade:** gera `config.json` e `requirements.txt`

O treino completo leva cerca de 3 horas numa GPU T4 (aproximadamente 1 hora por semente).

## Configuração

| Item | Valor |
|---|---|
| Arquitetura | U-Net (Segmentation Models PyTorch) com codificador DenseNet-121, treinada do zero |
| Entrada | 512 × 512, janela cerebral (WC 40, WW 80) replicada em 3 canais |
| Perda | Entropia cruzada + Dice (classe hemorragia) |
| Otimizador | Adam, taxa inicial 10⁻⁴, ReduceLROnPlateau (fator 0,5, paciência 5) |
| Épocas | Máximo de 50, interrupção antecipada com paciência 10 |
| Lote | 4, precisão mista (AMP) |
| Divisão | 130 / 23 / 39 volumes (treino / validação / teste), estratificada pelo subtipo mais raro |
| Sementes | 42 para divisão e balanceamento; 42, 43 e 44 para treino |
| Linha de base | Pixels entre 55 e 90 HU (janela subdural) + abertura morfológica 3 × 3 |

## Ambiente

- Google Colab, GPU NVIDIA Tesla T4
- Python 3.12
- PyTorch 2.14.1
- Segmentation Models PyTorch 0.6.0
- Albumentations 2.0.8

As versões completas estão em `requirements.txt`. Mesmo com sementes fixas, algumas operações em GPU não são reprodutíveis bit a bit, então pequenas variações podem ocorrer.

## Limitações

- A divisão é por exame, não por paciente, porque o BHSD não identifica os pacientes.
- A tarefa é binária: os cinco subtipos não são distinguidos.
- Não há exames normais no conjunto nem validação externa.
- O modelo é 2D, processa um corte por vez e usa uma única janela de entrada.

## Uso de inteligência artificial

Assistentes de IA foram usados como apoio na busca de literatura, na revisão do código e na revisão do texto. Todos os resultados foram obtidos pelas autoras a partir da execução deste notebook.
