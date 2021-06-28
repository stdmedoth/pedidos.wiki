## Estrutura do Projeto

A estrutura do projeto foi criada utilizando módulos como pastas, 
de forma que fique fácil e organizado o entendimento sobre o funcionamento do código.
Foi utilizado o modelo


* Modulos -> src/Modulo.dir/
* ações  -> src/Modulo.dir/ação.c
* campos  -> src/Modulo.dir/campos/campo.c

**Exemplo:**

### Cotações de Preços para fornecedores

> Janela Principal:
* src/Compras/cotacoes/cotacoes.c

> Ações principais da janela:
* src/Compras/cotacoes/alterar.c
* src/Compras/cotacoes/concluir.c
* src/Compras/cotacoes/excluir.c
* src/Compras/cotacoes/cancelar.c

> Campos contidos na janela
* src/Compras/cotacoes/campos/*.c

Praticamente todo o projeto foi feito seguindo as regras acima, então não há tanta dificuldade a respeito desse requisito. 
