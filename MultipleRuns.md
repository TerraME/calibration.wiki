2.2.2. Multiple Runs Type.

O tipo Multiple Runs possui diversas estratégias de execução de modelos e possibilita que o modelador compare os resultados de cada um dos testes para analisar o comportamento do modelo em diversos cenários diferentes. Um exemplo do tipo SaMDE pode ser visto abaixo (escrito na linguagem Lua):

Figura 2 – Exemplo do tipo Multiple Runs.

Este tipo possui os seguintes parâmetros:

model: o modelo a ser calibrado;

parameters: os parâmetros do modelo que serão testados. No exemplo acima são as variáveis water e rain, juntamente com o conjunto de valores que cada um deles pode assumir, definidos no exemplo pelo mínimo, máximo e step de cada uma das variáveis;

strategy: Define a estratégia a ser utilizado para as simulações do modelo:

o factorial: Testa todas as possíveis combinações de um parâmetro executando uma simulação para cada uma delas.

o repeat: Roda o modelo com os mesmos parâmetros repetidamente pela quantidade de vezes definida no parâmetro quantity.

o selected: Executa o modelo uma vez com cada uma das tabelas com possíveis combinações de parâmetros, que estiverem no parâmetro parameters.

o sample: Executa o modelo repetidamente, cada uma com parâmetros aleatórios dentro das combinações de parâmetros permitidas, pela quantidade de vezes definida pelo parâmetro quantity.

quantity: Parâmetro usado pelas estratégias repeated e sample que define a quantidade de vezes que o modelo vai ser executado.

output(model): Função que recebe um modelo definido e testado, que é executada, após cada uma das simulações, útil caso o modelador queira guardar o resultado das múltiplas simulações em um arquivo ou comparar cada um deles.

Funções Adicionais: O tipo também suporta, que outras funções adicionais, que assim como a output ( ) serão executadas após cada uma das simulações recebendo o modelo testado como parâmetro, sejam criadas e passadas como parâmetros para o tipo.

O tipo Multiple Runs retorna uma tabela contendo os nomes de cada simulação e os parâmetros escolhidos para cada uma delas.