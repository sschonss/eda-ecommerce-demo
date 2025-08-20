# 🛒 Event-Driven E-commerce

Arquitetura orientada a eventos para um e-commerce didático com **API Gateway (Kong)**, serviços em **Laravel**, **Node.js** e **Hyperf (Nano)**, integrados via **RabbitMQ**.

---

## 🎯 Objetivos didáticos
- Mostrar separação entre camada **síncrona (HTTP via Kong)** e **assíncrona (eventos no RabbitMQ)**.  
- Demonstrar **coreografias de eventos** entre serviços heterogêneos.  
- Exercitar padrões: **Exchange/Queue/Binding, routing keys, DLQ, retry, idempotência, outbox, tracing**.  

---

## 🧩 Componentes
- **Kong API Gateway**: roteia HTTP público para serviços; autenticação, rate limit, observabilidade.  
- **Service Auth+Users (Laravel)**: cadastro/login; emite `user.created` e fornece API para perfil.  
- **Service Catalog (Node.js)**: produtos/estoque; consome `order.created`, emite `stock.reserved`, `stock.rejected`.  
- **Service Orders (Hyperf Nano)**: orquestra pedido; recebe `POST /orders`, publica `order.created`, escuta reserva de estoque e pagamento.  
- **Service Payments (Laravel)**: simula cobrança; consome `order.created`, emite `payment.authorized | declined`.  
- **Service Notifications (Node.js)**: envia e-mail/webhook; consome `order.confirmed | cancelled`.  
- **RabbitMQ**: broker AMQP.  
- **DBs por serviço**: Postgres para Laravel/Hyperf, Mongo/Redis opcionais no Node.  
- **Observabilidade**: Prometheus + Grafana + Loki + Tempo (ou OpenTelemetry Collector + Jaeger).  

---

## 📨 Topologia RabbitMQ

### Exchanges
- `ecom.events` (topic, durável): eventos de domínio.  
- `ecom.commands` (direct, durável): comandos explícitos entre serviços, se necessário.  
- `ecom.dlx` (direct): Dead-letter exchange.  

### Filas e bindings (exemplos)
- `orders.svc` ⟶ `ecom.events` (`stock.reserved`, `stock.rejected`, `payment.*`)  
- `catalog.svc` ⟶ `ecom.events` (`order.created`)  
- `payments.svc` ⟶ `ecom.events` (`order.created`)  
- `notifications.svc` ⟶ `ecom.events` (`order.confirmed`, `order.cancelled`)  

### Retry e DLQ
- `*.svc` → fila principal  
- `*.retry` → TTL 15s, DLX=`ecom.dlx`  
- `*.dlq` → análise manual  

---

## 🔄 Fluxos principais

### 1) Checkout
1. Cliente chama `POST /orders` no Kong.  
2. Orders persiste em *pending* e publica `order.created`.  
3. Catalog consome, tenta reservar estoque e publica `stock.reserved` ou `stock.rejected`.  
4. Payments consome `order.created`, simula cobrança e publica `payment.authorized` ou `payment.declined`.  
5. Orders aguarda ambos: estoque + pagamento.  
   - Se sucesso → atualiza para *confirmed*, publica `order.confirmed`.  
   - Se falha → atualiza para *cancelled*, publica `order.cancelled`.  
6. Notifications consome e envia e-mail ao usuário.  

### 2) Registro de usuário
1. Cliente chama `POST /users` no Kong.  
2. Auth persiste e emite `user.created`.  
3. Notifications consome e dispara boas-vindas.  

---

## ⚙️ Execução local (Docker Compose)
```bash
docker-compose up -d
```

Serviços esperados:
- `http://localhost:8000` → Kong Admin API  
- `http://localhost:8080` → Kong Gateway Proxy  
- `http://localhost:15672` → RabbitMQ Management (guest/guest)  

---

## 📂 Estrutura inicial
```
event-driven-ecommerce/
├── kong/
│   └── kong.yaml
├── services/
│   ├── auth-laravel/
│   ├── catalog-node/
│   ├── orders-hyperf/
│   ├── payments-laravel/
│   └── notifications-node/
├── docker-compose.yml
└── README.md
```

---

## 📈 Extensões didáticas
- Implementar **Outbox Pattern** em Orders para consistência.  
- Usar **tracing distribuído** (OpenTelemetry).  
- Testar **falhas intencionais** (Chaos Engineering).  
- Adicionar **event replay** para analytics.  

---

## 👨‍💻 Autor
Luiz Schons – [GitHub](https://github.com/sschonss) · [Medium](https://medium.com/@schonsluuiz) · [DevPR](https://devparana.org)
