# Basic Operators for Graph Genetic Algorithm
These operators were adapted from the [SynFormer codebase](https://github.com/wenhao-gao/synformer/tree/main). Please cite accordingly. 

## Dependencies 
* Numpy
* RDKit

## Installation 
After activating any environment with numpy and rdkit installed, run 
`pip install -e .`

## Usage 
Here is an example script: 
```
from GraphGA.crossover import crossover
from GraphGA.mutate import mutate
from rdkit import Chem

parent_a = Chem.MolFromSmiles(' ... ')
parent_b = Chem.MolFromSmiles(' ... ')

new_child = crossover(parent_a, parent_b)
another_new_child = mutate(new_child, mutation_rate=1)

print(f'Children: {Chem.MolToSmiles(new_child)}, {Chem.MolToSmiles(another_new_child)}')
```