# Como personalizar a regra de Split

Aqui você encontra instruções de como personalizar o nó de split encaminhado ao PagBank.

## Estrutura esperada pelo PagBank

Para o endpoint /orders deve ser criado o nó splits:

```json
    "splits": {
        "method": "FIXED",
        "receivers": [
          {
            "account": {
              "id": "ACCO_A54FD6CD-E43F-4783-A7F4-XXXXXXXXX"
            },
            "amount": {
              "value": 1844
            }
          },
          {
            "account": {
              "id": "ACCO_B1BB0AD0-A8DE-441C-8007-XXXXXXXXX"
            },
            "amount": {
              "value": 3600
            }
          }
        ]
    }
```

### Explicação

Method -> Prevê o valor fixo ou percentual.

Receivers -> é o nó de array com os vendedores da transação. Importante o somatório de todos os valores declarados tem que corresponder a 100% do valor que o cliente paga.

## Personalizando o recebedor e os valores

As regras de calculo e sub sellers são realizadas no Helper do módulo app/code/O2TI/WebkulPagBank/Helper/Data.php seguindo o padrão da Webkul. Você pode personaliza-las por ali.