# Sistema de Cadastro de Produtos

## Código Java

[Abrir a classe principal](https://github.com/helenamamede05-prog/Sistema_Cadastro_Produtos/blob/main/src/test/ProdutoTest01.java)

### Classes do projeto

| Arquivo |
| --- |
| [Produto.java](https://github.com/helenamamede05-prog/Sistema_Cadastro_Produtos/blob/main/src/dominio/Produto.java) |

### Programas e testes

| Arquivo |
| --- |
| [ProdutoTest01.java](https://github.com/helenamamede05-prog/Sistema_Cadastro_Produtos/blob/main/src/test/ProdutoTest01.java) |

## Como executar

Abra o repositório no IntelliJ IDEA, marque `src` como pasta de código-fonte, selecione o JDK 17 ou superior e execute o `main` de [ProdutoTest01.java](https://github.com/helenamamede05-prog/Sistema_Cadastro_Produtos/blob/main/src/test/ProdutoTest01.java).

O exemplo cadastra Teclado e Mouse, exibe estoques de R$ 750,00 e R$ 800,00, testa entradas inválidas e adiciona três teclados ao estoque.

O acesso a `preco` de fora da classe gera erro de compilação porque o atributo é privado. Os métodos públicos permitem consultar e alterar o valor com validação. O teste demonstra esse acesso direto em uma linha comentada para manter o projeto compilável.
