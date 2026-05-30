# Marketplace Challenge

## Objetivo

Construir um marketplace completo (tipo MercadoLivre, Shopee, AliExpress) com backend em **Java + Spring Boot** e frontend em **React + Vite**. O foco não é entregar funcionalidades simples, mas sim praticar decisões arquiteturais e técnicas de nível **Sênior**.

---

## Domínio do Problema

- **Vendedores** cadastram produtos com preço, estoque, variações (cor/tamanho), imagens e frete.
- **Compradores** navegam, buscam, filtram, adicionam ao carrinho e finalizam compras.
- **Pagamento** processado por providers externos (simular Stripe/PagSeguro).
- **Entrega** calculada por regras de frete (CEP, peso, dimensões, múltiplos pacotes).
- **Avaliações** e reputação de vendedores.
- **Catálogo** com milhões de produtos — busca precisa e rápida.

---

## Desafios Técnicos

### 0. Diagramas de arquitetura em Mermaid

Antes de iniciar a codificação, já realizar a criação de diagramas utilizando Mermaid.

### 1. Multilevel Caching (Redis + Local)

Produtos mais acessados devem servir de cache local (Caffeine) sem bater no Redis. Cache distribuído com Redis para consistência entre instâncias. Invalidação em cascata quando estoque ou preço muda. Proteção contra cache stampede no cálculo de frete e página de produto. Estratégias de cache-aside para leitura e write-through (ou write-behind) para atualizações de catálogo.

### 2. Search Engine (Elasticsearch / OpenSearch)

Produtos precisam ser indexados com análise de relevência (título, descrição, categoria, reputação do vendedor). Autocomplete com sugestões em tempo real. Filtros combinados (preço, avaliação, frete grátis, cor, marca) sem degradação de performance. Sinônimos e busca fonética para português. Facetas para navegação por categoria. Problema extra: como ranquear resultados quando um vendedor paga para aparecer primeiro?

### 3. Catálogo com Alta Concorrência (Estoque)

Dois compradores tentam comprar o último item ao mesmo tempo. Reserva de estoque expira se o carrinho não for finalizado. Estoque negativo não pode acontecer. Como você garante consistência sem sacrificar throughput? O que acontece quando 10 mil pessoas tentam comprar o mesmo tênis de edição limitada no lançamento?

### 4. Checkout Resiliente com Idempotência

Cada requisição de checkout deve ser idempotente para evitar duplicidade. O checkout precisa coordenar: reserva de estoque, cobrança no cartão, baixa no estoque, notificação ao vendedor. Se o pagamento falha depois de reservar o estoque, o que fazer? Se reserva o estoque mas o pagamento nunca confirma, o item fica preso? Simule falha do provider de pagamento e recuperação.

### 5. Rate Limiting e Proteção

Rate limiting por usuário, IP e rota com limites diferentes para endpoints críticos (checkout, login). Graceful degradation quando o limite é estourado. Como diferenciar um comprador legítimo fazendo várias abas de um bot fazendo scraping do catálogo? Como proteger a busca de ser usada para extrair seu banco de produtos inteiro?

### 6. Importação de Produtos em Lote

Vendedores querem importar 50 mil produtos por planilha CSV/XML. Precisa validar cada linha, reportar erros sem perder o lote inteiro, processar em background sem travar a aplicação, e notificar o vendedor quando terminar. E se o vendedor enviar o mesmo arquivo duas vezes? E se uma linha tiver preço inválido mas as outras estiverem corretas?

### 7. Cupons e Promoções com Regras Complexas

Cupom de 20% para a primeira compra, mas não acumula com frete grátis. Frete grátis acima de R$ 150. Cashback de 10% na forma de créditos que expiram em 30 dias. "Leve 3, pague 2" mas só em produtos da categoria "casa". Como modelar regras de desconto que mudam toda semana sem precisar deployar? Como garantir que um cupom não seja usado mais vezes do que o permitido?

### 8. Cálculo de Frete com Múltiplas Transportadoras

Regras de frete por CEP de origem/destino, peso, dimensões e volume para cada transportadora (Correios, JadLog, transportadora própria). Resultados cacheados por rota com TTL variável. Split shipping: itens de vendedores diferentes em pacotes separados. E se uma transportadora ficar indisponível? Como calcular frete em tempo real sem deixar a tela de checkout lenta?

### 9. Reputação e Moderação de Conteúdo

Comprador avalia vendedor com nota e texto. Vendedor responde avaliações. Avaliações suspeitas (mesmo comprador avaliando várias vezes o mesmo vendedor) precisam ser sinalizadas. Anúncios com palavras proibidas, imagens impróprias ou produtos falsificados precisam ser detectados antes de ir ao ar. Como balancear moderação automática com revisão manual? Como calcular reputação de vendedor novato sem avaliações?

### 10. Detecção de Fraude

Múltiplos pedidos no mesmo cartão em CEPs diferentes. Comprador que cria várias contas para usar o cupom de primeira compra várias vezes. Disputa fraudulenta: comprador recebe o produto mas alega que não recebeu. Device fingerprint, análise de comportamento, histórico de chargeback. Como sinalizar um pedido como suspeito sem bloquear compras legítimas? Quanto tempo você segura um pedido suspeito antes de cancelar ou liberar?

### 11. Anti-Scraping e Concorrência Predatória

Concorrentes rodam bots para baixar seu catálogo inteiro (preços, estoque, descrições). Como detectar padrão de robô? Rate limit por rota ajuda, mas e se o bot usar 10 mil IPs diferentes? Como servir conteúdo para crawlers legítimos (Google) sem abrir brecha para scrapers? O que fazer se um concorrente começar a precificar automaticamente 1 centavo abaixo de todos os seus anúncios?

### 12. De Duplicidade de Anúncios à Unificação de Catálogo

Vários vendedores anunciam o mesmo iPhone. Cada um com título, fotos e descrição diferente. Como detectar que são o mesmo produto? Como unificar em uma página só (estilo MercadoLivre) sem prejudicar o vendedor que investiu em fotos profissionais? Quem aparece primeiro? Como tratar variações de cor / capacidade que alguns vendedores oferecem e outros não?

### 13. Reconciliação Financeira e Split de Pagamento

Marketplace recebe o dinheiro, mas parte é do vendedor. Como repassar o valor correto descontando a comissão? Chargeback: o banco estorna a compra, mas o vendedor já recebeu. Como recuperar esse dinheiro? Vendedor quer saque diário, mas o prazo de mediação é de 7 dias. Como modelizar o ledger para saber exatamente quanto cada vendedor tem disponível, bloqueado e já sacado?

### 14. Black Friday e Escalabilidade

Em 5 minutos o tráfego sobe 20x. O banco de dados não aguenta tantas conexões. Cache não adianta se for a primeira vez que alguém acessa a página de oferta relâmpago. Como garantir que o site não caia? O que derrubar primeiro se precisar escolher? É aceitável mostrar estoque desatualizado por alguns segundos? E se o preço aparecer errado por causa de cache sujo?

### 15. Spec-Driven Development

Para aumentar a produtividade na codificação, irei utilizar spec-driven development para ter mais tempo para focar em arquitetura e construção do MVP.

---

## Stack Sugerida

| Camada         | Tecnologia                                          |
| -------------- | --------------------------------------------------- |
| Backend        | Java 21+, Spring Boot 3, Spring Data JPA            |
| Frontend       | React 18+ com Vite, TypeScript                      |
| Database       | PostgreSQL                                          |
| Cache          | Redis + Caffeine (L1/L2)                            |
| Search         | Elasticsearch / OpenSearch                          |
| Monitoramento  | Prometheus + Grafana, Jaeger/Tempo                  |
| Resiliência    | Resilience4j (Circuit Breaker, Retry, Rate Limiter) |
| Testes         | JUnit 5, Testcontainers, Gatling / k6               |

---

## Entregáveis

1. **Repositório** com código-fonte (backend + frontend).
2. **README** com instruções de setup, arquitetura e decisões.
3. **Docker Compose** para subir toda a stack localmente.
4. **Testes**: unitários, integração (com Testcontainers) e de stress.
5. **Documentação das decisões**: por que cada tech foi escolhida, trade-offs, o que faria diferente.