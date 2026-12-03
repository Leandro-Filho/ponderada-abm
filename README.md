# Ponderada — um Transformer para o abM

**Nome:** Leandro Precaro Barankiewicz Filho
**Matrícula:** A2025.1A.0286
**Variante:** `gap = 3`, `k = 4` símbolos (`a, b, c, d`), comprimento 16 (semente derivada da matrícula: `509680`)

O problema **abM**: numa sequência de símbolos com um `M` em posição sorteada, a resposta é a letra que está `gap` posições antes do `M` (aqui, 3 posições antes).

## Como rodar os testes

```bash
pip install -r requirements.txt
python -m pytest testes -q
```

Resultado esperado: **`20 passed`**.

## Como reproduzir o experimento

1. Abra `ponderada.ipynb`.
2. Rode todas as células em ordem (*Run All*), **sem alterar os hiperparâmetros**.
3. O notebook grava `resultados.json` (já incluído, com o notebook executado).

## Estrutura

| arquivo | o que é |
|---|---|
| `modelo.py` | o Transformer: codificação de posição, atenção multi-cabeça e bloco do encoder |
| `analise.py` | ferramentas de análise: regra da maioria e teste de troca |
| `ponderada.ipynb` | notebook executado, com as saídas |
| `resultados.json` | os números do experimento (variante gap 3, k 4) |
| `caderno.pdf` | o caderno preenchido (substitui o relatório) |
| `abm.py`, `testes/` | starter (não alterados) |

## Nota sobre as seeds e os experimentos (transparência)

O notebook starter roda **uma seed por configuração** — a semente é derivada da matrícula
(`V["semente"] = 509680`) e cada experimento usa um offset fixo. Por isso, rodar o notebook de
novo com a mesma matrícula produz **sempre os mesmos números** (a própria primeira célula do
notebook diz isso).

Em respeito à instrução de **experimentos fixos / não alterar os hiperparâmetros**, o notebook
**não foi modificado**. Como consequência, em alguns quadros "No seu notebook" do caderno:

- os campos que pedem **"3 seeds"** (escala 0,1 na pág. 1; RNN e Transformer nas págs. 5) foram
  preenchidos com o **valor único** que o starter produz — os três são idênticos;
- o quadro de **"metade mais perto / mais longe do fim"** (pág. 5) foi preenchido a partir das
  **4 faixas de distância** que o starter reporta, e não de um corte em 2 metades;
- o experimento de **"entrada como número"** (pág. 6) **não existe** no starter, então esses
  campos ficam sem valor.


