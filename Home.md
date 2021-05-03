# PACMAN com Agentes BFS e DFS

## Estados Válidos do Jogo
```
Ambiente = [ 
            ["█","█","█","█","█","█","█","█","█","█","█","█"],
            ["█"," "," "," "," "," "," "," "," "," ",".","█"],
            ["█"," ","█"," ","█","█","█"," ","█","█"," ","█"],
            ["█"," ","█"," ","█","█","█"," ","█","█"," ","█"],
            ["█"," "," "," "," "," "," "," "," "," "," ","█"],
            ["█"," ","█"," ","█","█","█"," ","█"," ","█","█"],
            ["█"," ","█"," ","█","█","█"," ","█"," ","█","█"],
            ["█"," ","█"," ","█","█","█"," ","█"," ","█","█"],
            ["█"," "," "," "," ","C"," "," "," "," ","█","█"],
            ["█","█","█","█","█","█","█","█","█","█","█","█"],
        ]

C = [8][5] , posição inicial do "Pacman" jogador

Ações = Mover(input(str)) , onde os comandos aceitos no input 
são : "a","d", "w", "s"

Movimentação(modificação no ambiente) -> P
     1. Mover("a") -> Troca o agente de posição para Ambiente[i][j-1] , sendo 
o i e j os indices da lista e sublista "Ambiente"
     2. Mover("d") -> Troca o agente de posição para Ambiente[i][j+1] , sendo 
o i e j os indices da lista e sublista "Ambiente"
     3. Mover("w") -> Troca o agente de posição para Ambiente[i-1][j] , sendo 
o i e j os indices da lista e sublista "Ambiente"
     4. Mover("s") -> Troca o agente de posição para Ambiente[i+1][j] , sendo 
o i e j os indices da lista e sublista "Ambiente"

Resultado da Ação / Estados intermediários
   1. Mover("a") = Posição do jogador C = [8][5] , ira trocar para C = [8][4] 
se não houver "█" e a posição anterior ficará com o " " novamente
   2. Mover("d") = Posição do jogador C = [8][6] , ira trocar para C = [8][4] 
se não houver "█" e a posição anterior ficará com o " " novamente
   3. Mover("w") = Posição do jogador C = [7][5] , ira trocar para C = [8][4] 
se não houver "█" e a posição anterior ficará com o " " novamente
   4. Mover("s") = Posição do jogador C = [9][5] , ira trocar para C = [8][4] 
se não houver "█" e a posição anterior ficará com o " " novamente
```


### Teste de Objetivo 
Humano , BFS, DFS -> "C" chegou ao ponto "."

### Custo 
custo = numero de jogadas/comandos no input 
    