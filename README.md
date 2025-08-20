Visão geral

Arquitetura orientada a eventos para um e-commerce didático com API Gateway (Kong), serviços em Laravel, Node.js e Hyperf (Nano), integrados via RabbitMQ.

Objetivos didáticos
	•	Mostrar separação entre camada síncrona (HTTP via Kong) e assíncrona (eventos no RabbitMQ).
	•	Demonstrar coreografias de eventos entre serviços heterogêneos.
	•	Exercitar padrões: Exchange/Queue/Binding, routing keys, DLQ, retry, idempotência, outbox, tracing.

⸻

Componentes
	•	Kong API Gateway: roteia HTTP público para serviços; autenticação, rate limit, observabilidade.
	•	Service Auth+Users (Laravel): cadastro/login; emite user.created e fornece API para perfil.
	•	Service Catalog (Node.js): produtos/estoque; consome order.created, emite stock.reserved, stock.rejected.
	•	Service Orders (Hyperf Nano): orquestra pedido; recebe HTTP POST /orders, publica order.created, escuta reserva de estoque e pagamento.
	•	Service Payments (Laravel): simula cobrança; consome order.created, emite payment.authorized|declined.
	•	Service Notifications (Node.js): envia e-mail/webhook; consome order.confirmed|cancelled.
	•	RabbitMQ: broker AMQP.
	•	DBs por serviço: Postgres para Laravel/Hyperf, Mongo/Redis opcionais no Node.
	•	Observabilidade: Prometheus + Grafana + Loki + Tempo (ou OpenTelemetry Collector + Jaeger).

⸻

Topologia RabbitMQ

Exchanges
	•	ecom.events (topic, durável): eventos de domínio.
	•	ecom.commands (direct, durável): comandos explícitos entre serviços, se necessário.
	•	ecom.dlx (direct): Dead-letter exchange.

Filas e bindings (exemplos)
	•	orders.svc  bind -> ecom.events with stock.reserved, stock.rejected, payment.*
	•	catalog.svc bind -> ecom.events with order.created
	•	payments.svc bind -> ecom.events with order.created
	•	notifications.svc bind -> ecom.events with order.confirmed, order.cancelled

Cada fila com DLQ e retry:
	•	Fila principal: *.svc
	•	Fila de retry: *.retry com TTL 15000 ms, DLX=ecom.dlx, DLK=retry
	•	Fila DLQ: *.dlq

⸻

Fluxos principais

1) Checkout
	1.	Cliente chama POST /orders no Kong.
	2.	Kong roteia para Orders (Hyperf). Orders persiste pedido em pending e publica order.created.
	3.	Catalog consome order.created, tenta reservar estoque e publica stock.reserved ou stock.rejected.
	4.	Payments consome order.created, processa e publica payment.authorized ou payment.declined.
	5.	Orders aguarda ambos resultados (saga coreografada):
	•	Se stock.reserved e payment.authorized -> atualiza pedido confirmed, publica order.confirmed.
	•	Caso contrário -> publica comandos compensatórios (ex.: stock.release) e publica order.cancelled.
	6.	Notifications consome e envia e-mail/webhook.

2) Atualização de cadastro
	•	Laravel Users cria usuário e publica user.created.
	•	Orders/Catalog podem criar projeções locais (read models) por necessidade.

⸻

Contratos de evento (JSON Schema)

order.created

{
  "event": "order.created",
  "version": 1,
  "id": "uuid",
  "timestamp": "2025-08-20T00:00:00Z",
  "data": {
    "orderId": "uuid",
    "userId": "uuid",
    "items": [{"sku": "SKU-123", "qty": 2, "unitPrice": 49.9}],
    "total": 99.8,
    "currency": "BRL"
  },
  "meta": {"traceId": "uuid", "source": "orders"}
}

stock.reserved

{
  "event": "stock.reserved",
  "version": 1,
  "id": "uuid",
  "timestamp": "...",
  "data": {"orderId": "uuid", "reservations": [{"sku": "SKU-123", "qty": 2}]},
  "meta": {"traceId": "uuid", "source": "catalog"}
}

payment.authorized

{
  "event": "payment.authorized",
  "version": 1,
  "id": "uuid",
  "timestamp": "...",
  "data": {"orderId": "uuid", "paymentId": "uuid", "amount": 99.8, "method": "credit"},
  "meta": {"traceId": "uuid", "source": "payments"}
}


⸻

Regras de roteamento (routing keys)
	•	order.created
	•	stock.reserved
	•	stock.rejected
	•	payment.authorized
	•	payment.declined
	•	order.confirmed
	•	order.cancelled
	•	user.created

Todas publicadas na exchange ecom.events.

⸻

Padrões técnicos
	•	Outbox Pattern: cada serviço grava evento numa tabela outbox na mesma transação do agregado; publisher assíncrono entrega ao RabbitMQ.
	•	Idempotência: usar event.id e tabela inbox_processed por serviço.
	•	Retries: N=3 com backoff via filas *.retry (TTL crescente).
	•	DLQ: analisar e reprocessar manualmente via UI do RabbitMQ.
	•	Tracing: propagar traceId nos headers AMQP; usar OpenTelemetry SDK em todos os serviços.

⸻

Kong (declaração DB-less)

kong.yaml

_format_version: "3.0"
_transform: true
services:
  - name: orders
    url: http://orders:9501
    routes:
      - name: orders-api
        paths: ["/orders"]
        methods: ["POST","GET"]
  - name: users
    url: http://users-laravel:8000
    routes:
      - name: users-api
        paths: ["/users"]
  - name: catalog
    url: http://catalog-node:3000
    routes:
      - name: catalog-api
        paths: ["/catalog"]
plugins:
  - name: rate-limiting
    config:
      minute: 120
  - name: request-transformer
    config:
      add:
        headers:
          - x-trace-id:$(uuid)

Subir Kong com:

KONG_DATABASE=off
KONG_DECLARATIVE_CONFIG=/etc/kong/kong.yaml


⸻

Docker Compose (esqueleto)

version: "3.9"
services:
  kong:
    image: kong:3
    environment:
      KONG_DATABASE: "off"
      KONG_DECLARATIVE_CONFIG: /etc/kong/kong.yaml
      KONG_PROXY_LISTEN: 0.0.0.0:8000
    volumes:
      - ./infra/kong/kong.yaml:/etc/kong/kong.yaml:ro
    ports:
      - "8000:8000"

  rabbitmq:
    image: rabbitmq:3.13-management
    ports:
      - "5672:5672"
      - "15672:15672"

  users-laravel:
    build: ./services/users-laravel
    environment:
      DB_HOST: users-db
      RABBITMQ_HOST: rabbitmq
    depends_on: [users-db, rabbitmq]

  users-db:
    image: postgres:16
    environment:
      POSTGRES_PASSWORD: pass
      POSTGRES_DB: users
    ports: ["5433:5432"]

  catalog-node:
    build: ./services/catalog-node
    environment:
      RABBITMQ_HOST: rabbitmq
      DB_URL: mongodb://catalog-db:27017/catalog
    depends_on: [catalog-db, rabbitmq]

  catalog-db:
    image: mongo:7

  orders-hyperf:
    build: ./services/orders-hyperf
    environment:
      DB_HOST: orders-db
      RABBITMQ_HOST: rabbitmq
    depends_on: [orders-db, rabbitmq]

  orders-db:
    image: postgres:16
    environment:
      POSTGRES_PASSWORD: pass
      POSTGRES_DB: orders

  payments-laravel:
    build: ./services/payments-laravel
    environment:
      DB_HOST: payments-db
      RABBITMQ_HOST: rabbitmq
    depends_on: [payments-db, rabbitmq]

  payments-db:
    image: postgres:16
    environment:
      POSTGRES_PASSWORD: pass
      POSTGRES_DB: payments

  notifications-node:
    build: ./services/notifications-node
    environment:
      RABBITMQ_HOST: rabbitmq
    depends_on: [rabbitmq]


⸻

Provisionamento do RabbitMQ (exemplo)

infra/rabbit/init.sh

rabbitmqadmin declare exchange name=ecom.events type=topic durable=true
rabbitmqadmin declare exchange name=ecom.dlx type=direct durable=true

for s in orders catalog payments notifications; do
  rabbitmqadmin declare queue name=$s.svc durable=true arguments='{"x-dead-letter-exchange":"ecom.dlx","x-dead-letter-routing-key":"'$s'.retry"}'
  rabbitmqadmin declare queue name=$s.retry durable=true arguments='{"x-message-ttl":15000,"x-dead-letter-exchange":"ecom.events"}'
  rabbitmqadmin declare queue name=$s.dlq durable=true
  rabbitmqadmin declare binding source=ecom.events destination_type=queue destination=$s.svc routing_key="#"
  rabbitmqadmin declare binding source=ecom.dlx destination_type=queue destination=$s.dlq routing_key=$s.retry
 done

rabbitmqadmin delete binding source=ecom.events destination_type=queue destination=orders.svc properties_key="%23"
rabbitmqadmin declare binding source=ecom.events destination_type=queue destination=orders.svc routing_key="stock.*"
rabbitmqadmin declare binding source=ecom.events destination_type=queue destination=orders.svc routing_key="payment.*"
rabbitmqadmin delete binding source=ecom.events destination_type=queue destination=catalog.svc properties_key="%23"
rabbitmqadmin declare binding source=ecom.events destination_type=queue destination=catalog.svc routing_key="order.created"
rabbitmqadmin delete binding source=ecom.events destination_type=queue destination=payments.svc properties_key="%23"
rabbitmqadmin declare binding source=ecom.events destination_type=queue destination=payments.svc routing_key="order.created"
rabbitmqadmin delete binding source=ecom.events destination_type=queue destination=notifications.svc properties_key="%23"
rabbitmqadmin declare binding source=ecom.events destination_type=queue destination=notifications.svc routing_key="order.confirmed"
rabbitmqadmin declare binding source=ecom.events destination_type=queue destination=notifications.svc routing_key="order.cancelled"


⸻

Endpoints expostos via Kong
	•	POST /orders → cria pedido (Hyperf)
	•	GET /orders/{id} → consulta status (Hyperf)
	•	POST /users → cria usuário (Laravel)
	•	GET /catalog/products → lista produtos (Node)

⸻

Publicação e Consumo: exemplos mínimos

Laravel (Publisher/Consumer)

config/queue.php

'connections' => [
  'rabbitmq' => [
    'driver' => 'rabbitmq',
    'host' => env('RABBITMQ_HOST','rabbitmq'),
    'queue' => 'users.svc'
  ]
]

Publisher

$data = [...];
$payload = [
  'event' => 'user.created',
  'version' => 1,
  'id' => (string) Str::uuid(),
  'timestamp' => now()->toISOString(),
  'data' => $data,
  'meta' => ['traceId' => (string) Str::uuid(), 'source' => 'users']
];
app('amqp')->publish('ecom.events', 'user.created', json_encode($payload));

Consumer (Jobs)

class OnOrderCreated implements ShouldQueue {
  public function handle($msg) {
    $e = json_decode($msg->body, true);
  }
}

Node.js (amqplib)

const amqplib = require('amqplib');
(async () => {
  const conn = await amqplib.connect('amqp://rabbitmq');
  const ch = await conn.createChannel();
  await ch.assertExchange('ecom.events','topic',{durable:true});
  const q = await ch.assertQueue('catalog.svc',{durable:true});
  await ch.bindQueue(q.queue,'ecom.events','order.created');
  ch.consume(q.queue, msg => {
    const e = JSON.parse(msg.content.toString());
    ch.ack(msg);
  });
})();

Hyperf Nano (Orders)

routes.php

use Hyperf\HttpServer\Router\Router;
Router::post('/orders', 'App\\Controller\\OrderController@create');

OrderController.php

public function create(RequestInterface $request) {
  $order = $this->repo->createPending($request->all());
  $event = [
    'event' => 'order.created',
    'version' => 1,
    'id' => Uuid::uuid4()->toString(),
    'timestamp' => Carbon::now()->toISOString(),
    'data' => [...],
    'meta' => ['traceId' => Context::get('traceId'), 'source' => 'orders']
  ];
  $this->publisher->publish('ecom.events','order.created', json_encode($event));
  return ['orderId' => $order->id, 'status' => 'pending'];
}


⸻

Observabilidade
	•	Logs: JSON estruturado com traceId, event, orderId.
	•	Metrics: contadores por tipo de evento, latência de processamento, taxa de erro, tamanho de fila.
	•	Tracing: spans para HTTP no Kong → serviço → publish/consume AMQP.

⸻

Testes de ponta a ponta (roteiro rápido)
	1.	POST /users cria usuário → verificar evento user.created nos consumidores.
	2.	Seed de produtos no Catalog.
	3.	POST /orders com itens válidos → aguardar order.confirmed.
	4.	Testar falhas: sem estoque ou pagamento negado → order.cancelled e comandos compensatórios.
	5.	Simular consumidor caído → mensagens vão para retry e DLQ.

⸻

Evoluções possíveis
	•	API de Query separada (CQRS) compondo projeções.
	•	WebSocket/SSE para status em tempo real.
	•	Choreography → Orchestration: mover lógica da saga para um Orchestrator, se desejar contrastar padrões.

⸻

Diagrama (Mermaid)

flowchart LR
  Client-->Kong
  Kong-->Orders[Orders Hyperf]
  Kong-->Users[Users Laravel]
  Kong-->CatalogAPI[Catalog Node API]

  Orders-- publish order.created -->Exchange[(ecom.events)]
  Catalog-- consume order.created -->Exchange
  Payments-- consume order.created -->Exchange

  Catalog-- publish stock.reserved/rejected -->Exchange
  Payments-- publish payment.authorized/declined -->Exchange

  Orders-- consume stock/payment -->Exchange
  Orders-- publish order.confirmed/cancelled -->Exchange

  Notifications-- consume order.* -->Exchange


⸻

Estrutura de pastas do repo

/infra
  /kong/kong.yaml
  /rabbit/init.sh
/services
  /users-laravel
  /payments-laravel
  /catalog-node
  /orders-hyperf
/docker-compose.yml
/README.md


⸻

Próximos passos práticos
	•	Inicializar monorepo e docker compose up -d com Kong+RabbitMQ.
	•	Subir orders-hyperf com endpoint POST /orders e publisher AMQP.
	•	Implementar catalog-node e payments-laravel como consumidores do order.created.
	•	Fechar a saga no orders-hyperf e emitir order.confirmed/cancelled.
	•	Ligar notifications-node e validar fluxo fim-a-fim.
