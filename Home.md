# Índice

1. [Instalação](../wiki/01---Instalação)
2. [Configuração](../wiki/02---Configuração)
3. [Dúvidas Comuns](../wiki/03-%E2%80%90-D%C3%BAvidas-Comuns)

# 🇧🇷 Webkul e PagBank - Split
Módulo para customizar os valores enviados para split do módulo pagbank/split-magento com dados obtidos do Webkul Marketplace.

> __Warning__ Antes de subir em produção é necessário homologação. Entre em contato com pagbank@o2ti.com para inicio do processo.

## Características

Esse módulo tem estrita dependência de:
- [pagseguro/payment-magento](https://github.com/pagseguro/payment-magento)
- [pagseguro/split-magento](https://github.com/pagseguro/split-magento)
- [WebKul Marketplace](https://store.webkul.com/magento2-multi-vendor-marketplace.html)

### Definição da conta PagBank no frontend da loja

Uma nova página é criada no perfil dos vendedores, onde o vendedor pode vincular sua conta PagBank.

### Cálculo de comissão

Conforme você configura o Split no módulo Webkul, o valor é repassado para a conta PagBank do seu vendedor.

### Repasse de Frete

Caso utilize o módulo de frete [Frenet da Webkul](https://store.webkul.com/Magento2-Marketplace-Frenet-Shipping.html), o valor calculado para cada vendedor será repassado.