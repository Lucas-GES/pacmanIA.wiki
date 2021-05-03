# Representação de cada ação
 ```
 Jogador(Humano, BFS, DFS)
 Ações(input()) -> input() = "a","d","w","s"
 Ações(input()) : Descreve como é feita a inserção de cada movimento possivel
 dentro do ambiente.
 Após a inserção do comando no input , ele é passado por funções que tem o papel
 de validar esse processo de execução.
 valida_movimento(Ações) -> Método que faz a avaliação do comando dado e se passar
 pelas condições ele é executado.
 atualizar_ambiente(Ações, valida_movimento) -> método que faz atualização do 
 ambiente após o comando passar pelas avaliações.