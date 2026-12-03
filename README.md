# 📝 Cenários BDD em Gherkin – EBAC-SHOP

Cenários de teste escritos em **Gherkin**, seguindo a abordagem **BDD (Behavior-Driven Development)**, a partir de histórias de usuário e critérios de aceitação de uma loja virtual de teste. Projeto desenvolvido durante a minha formação em **Qualidade de Software (QA) pela EBAC**.

## 📂 Funcionalidades

| Arquivo | Funcionalidade | O que é testado |
|---|---|---|
| `configurar_produto.feature` | Configurar produto | Seleção obrigatória de cor, tamanho e quantidade, limite de 10 produtos por venda e botão "Limpar" |
| `login.feature` | Login na plataforma | Login com dados válidos e com e-mail ou senha inválidos |
| `checkout.feature` | Tela de cadastro – Checkout | Cadastro com campos obrigatórios, e-mail em formato inválido e campos vazios |

## 🧪 Técnicas aplicadas

- **BDD com Gherkin em português** (Funcionalidade, Contexto, Cenário, Dado / Quando / Então)
- **Esquema do Cenário com Exemplos**, para testar vários dados com o mesmo cenário
- **Análise de valor limite**: quantidade de produtos testada com 0, 1, 9, 10 e 11
- **Partição de equivalência**: diferentes formatos de e-mail inválido
- **Um erro por cenário**: nos fluxos alternativos, apenas um dado inválido por vez
- Cobertura de **todos os critérios de aceitação** das histórias de usuário

## 💡 Exemplo

```gherkin
Esquema do Cenário: Validar o limite de quantidade por venda
  Quando seleciono o tamanho "M"
  E seleciono a cor "Blue"
  E informo a quantidade <quantidade>
  E clico em "Comprar"
  Então <resultado>

  Exemplos:
    | quantidade | resultado                                                                  |
    | 0          | deve ser exibida uma mensagem informando que a quantidade é inválida       |
    | 1          | o produto deve ser adicionado ao carrinho                                  |
    | 10         | o produto deve ser adicionado ao carrinho                                  |
    | 11         | deve ser exibida uma mensagem informando o limite de 10 produtos por venda |
```

---

👩‍💻 **Laís Fernanda** · QA em formação pela EBAC
