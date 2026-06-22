# N-Rainhas — Alocação de Servidores

## Estrutura

```
projeto/
├── board.py
├── brute_force.py
├── genetic.py
├── visualizer.py
└── main.py
```

## Responsabilidades

**`board.py`**
Representa o tabuleiro. Deve verificar se um estado é válido (sem conflitos) e calcular o fitness de um estado.

**`brute_force.py`**
Resolve o problema testando todas as configurações possíveis. Deve retornar a solução encontrada, o tempo gasto e quantos estados foram explorados.

**`genetic.py`**
Resolve o problema usando algoritmo genético com seleção, crossover e mutação. Deve retornar a solução encontrada, o tempo gasto e em quantas gerações chegou lá.

**`visualizer.py`**
Exibe o tabuleiro no terminal de forma visual.

**`main.py`**
Orquestra os experimentos rodando os dois algoritmos para diferentes tamanhos (4, 8, 12 e 16 servidores) e exibe uma tabela comparativa de métricas.