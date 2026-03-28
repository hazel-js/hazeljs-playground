# HazelJS Playground

A comprehensive example application showcasing all HazelJS packages and features for building AI-native backend systems with TypeScript.

## 🚀 Features

### Core Framework Features
- **Decorator-based API** - Clean and intuitive API using TypeScript decorators
- **Advanced Dependency Injection** - Singleton, Transient, and Request scopes
- **Request Validation** - Automatic request validation using class-validator
- **OpenAPI/Swagger** - Automatic API documentation generation
- **Middleware Support** - Global and route-specific middleware
- **Interceptor Support** - AOP-style interceptors for cross-cutting concerns
- **Type Safety** - Full TypeScript support with type inference

### AI-Native Features
- **AI Providers** - OpenAI, Ollama integration with token tracking
- **Agent Runtime** - Production-ready AI agents with state management
- **RAG (Retrieval-Augmented Generation)** - Vector search and document indexing
- **Memory Management** - Conversation memory and context management
- **Guardrails** - Input validation and safety controls

### Enterprise Features
- **Authentication & Authorization** - JWT-based auth with role-based access
- **Caching** - Multi-strategy caching (memory, Redis)
- **Queue System** - BullMQ integration for background jobs
- **Database Integration** - Prisma ORM with PostgreSQL
- **Microservices** - Service discovery, API gateway, circuit breakers
- **Event Streaming** - Kafka integration for event-driven architectures

### Observability & Operations
- **Health Checks** - Liveness, readiness, and startup probes
- **Metrics & Monitoring** - Built-in metrics collection
- **Logging** - Structured logging with multiple levels
- **Inspector** - Development-time metadata explorer

## 📦 HazelJS Packages Demonstrated

This playground showcases all major HazelJS packages:

- `@hazeljs/core` - Core framework with decorators and DI
- `@hazeljs/agent` - AI agent runtime and orchestration
- `@hazeljs/ai` - AI provider abstractions and token management
- `@hazeljs/auth` - Authentication and authorization
- `@hazeljs/cache` - Multi-strategy caching
- `@hazeljs/config` - Type-safe configuration management
- `@hazeljs/inspector` - Development tools and metadata explorer
- `@hazeljs/discovery` - Service discovery for microservices
- `@hazeljs/flow` - Workflow engine for complex processes
- `@hazeljs/memory` - Conversation memory and context
- `@hazeljs/ml` - Machine learning model decorators
- `@hazeljs/kafka` - Event streaming with Kafka
- `@hazeljs/ops-agent` - Operations and monitoring agents
- `@hazeljs/pdf-to-audio` - Document processing pipeline
- `@hazeljs/prisma` - Database integration
- `@hazeljs/queue` - Background job processing
- `@hazeljs/rag` - Retrieval-augmented generation
- `@hazeljs/serverless` - Serverless deployment patterns
- `@hazeljs/swagger` - API documentation
- `@hazeljs/websocket` - Real-time communication
- `@hazeljs/resilience` - Circuit breakers and retry patterns
- `@hazeljs/gateway` - API gateway patterns
- `@hazeljs/cron` - Scheduled task management

## 🛠 Installation & Setup

### Prerequisites
- Node.js 18+
- Docker & Docker Compose (for Redis and PostgreSQL)

### Quick Start

1. **Clone and install dependencies:**
```bash
git clone https://github.com/hazel-js/hazeljs-playground.git
cd hazeljs-playground
npm install
```

2. **Start infrastructure services:**
```bash
docker-compose up -d
```

3. **Generate Prisma client:**
```bash
npx prisma generate
```

4. **Run the development server:**
```bash
npm run dev
```

The application will start on http://localhost:3000 with the following endpoints:
- **API Documentation**: http://localhost:3000/docs
- **Health Checks**: http://localhost:3000/health, http://localhost:3000/ready
- **Inspector**: http://localhost:3000/__hazel (development only)

### Environment Configuration

Copy `.env.example` to `.env` and configure:

```bash
# Core Configuration
PORT=3000
NODE_ENV=development
LOG_LEVEL=info

# Database
DATABASE_URL="postgresql://hazeljs:hazeljs123@localhost:5432/hazeljs"

# AI Providers
OPENAI_API_KEY=your_openai_api_key

# Redis (for caching and queues)
REDIS_HOST=localhost
REDIS_PORT=6379
```

## 🏗 Project Structure

```
hazeljs-playground/
├── src/
│   ├── app.module.ts              # Root application module
│   ├── index.ts                   # Application entry point
│   │
│   ├── agent/                     # AI Agent examples
│   │   ├── knowledge-base-agent.module.ts
│   │   └── knowledge-base-agent.service.ts
│   │
│   ├── ai/                        # AI provider integration
│   │   ├── ai.module.ts
│   │   ├── ai.service.ts
│   │   └── ai.controller.ts
│   │
│   ├── ai-enhanced/               # Enhanced AI features
│   │   └── ai-enhanced.service.ts
│   │
│   ├── auth/                      # Authentication & authorization
│   │   ├── auth.module.ts
│   │   ├── auth.service.ts
│   │   ├── auth.controller.ts
│   │   └── jwt.strategy.ts
│   │
│   ├── cache/                     # Caching examples
│   │   ├── cache-example.module.ts
│   │   ├── cache.controller.ts
│   │   └── cache.service.ts
│   │
│   ├── cron/                      # Scheduled tasks
│   │   ├── cron.module.ts
│   │   └── cron.service.ts
│   │
│   ├── demo/                      # Framework feature demos
│   │   ├── demo.module.ts
│   │   ├── demo.controller.ts
│   │   └── demo.service.ts
│   │
│   ├── flow/                      # Workflow engine
│   │   ├── flow-in-memory.example.ts
│   │   ├── flow-with-prisma.example.ts
│   │   └── flow-runtime-client.example.ts
│   │
│   ├── kafka/                     # Event streaming
│   │   ├── index.ts
│   │   └── stream-only.example.ts
│   │
│   ├── memory/                    # Memory management
│   │   ├── basic-memory-example.ts
│   │   ├── rag-with-memory-example.ts
│   │   ├── chatbot-with-memory-example.ts
│   │   └── shared-memory-rag-agent.example.ts
│   │
│   ├── microservices/             # Microservices patterns
│   │   ├── demo.ts
│   │   ├── user-service.ts
│   │   ├── order-service.ts
│   │   ├── api-gateway.ts
│   │   └── redis-example/
│   │
│   ├── ml/                        # Machine learning
│   │   └── ml-decorators.example.ts
│   │
│   ├── ops/                       # Operations & monitoring
│   │   └── ops-agent-example.ts
│   │
│   ├── rag/                       # RAG (Retrieval-Augmented Generation)
│   │   ├── simple-rag-example.ts
│   │   ├── rag.module.ts
│   │   ├── rag.service.ts
│   │   └── rag.controller.ts
│   │
│   ├── realtime/                  # Real-time features
│   │   └── websocket/
│   │
│   ├── serverless/                # Serverless patterns
│   │   ├── serverless.module.ts
│   │   └── serverless.controller.ts
│   │
│   └── user/                      # User management
│       ├── user.module.ts
│       ├── user.service.ts
│       └── user.controller.ts
│
├── prisma/
│   ├── schema.prisma              # Database schema
│   └── migrations/                # Database migrations
│
├── docker-compose.yml            # Infrastructure services
├── package.json
└── README.md
```

## 🚀 Available Scripts & Examples

### Core Application
```bash
npm run dev          # Start development server
npm run build        # Build for production
npm run start        # Run production build
npm test             # Run tests
npm run lint         # ESLint
```

### Feature Examples

#### AI & Machine Learning
```bash
npm run ml:decorators    # ML model decorators example
npm run ops:agent        # Operations agent example
```

#### Memory & RAG
```bash
npm run rag:simple       # Simple RAG example
npm run memory:basic     # Basic memory management
npm run memory:rag       # RAG with memory
npm run memory:chatbot   # Chatbot with memory
npm run memory:shared    # Shared memory RAG agent
```

#### Workflow Engine
```bash
npm run flow:in-memory     # Flow with in-memory storage
npm run flow:with-prisma   # Flow with Prisma persistence
npm run flow:runtime       # Start flow runtime service
npm run flow:runtime:client # Flow runtime client example
```

#### Microservices
```bash
npm run microservices:demo        # Microservices demo
npm run microservices:user         # User service (port 3001)
npm run microservices:order        # Order service (port 3002)
npm run microservices:gateway      # API gateway (port 3003)
npm run microservices:redis-user   # User service with Redis
npm run microservices:redis-order  # Order service with Redis
```

#### Event Streaming
```bash
npm run kafka            # Kafka integration example
npm run kafka:streams   # Kafka streams only
```

## 🎯 Key Features Demonstrated

### AI-Native Backend Patterns

#### 1. AI Provider Integration
```typescript
// Multiple AI providers with unified interface
const aiService = new AIService();
const response = await aiService.generateText({
  prompt: "Hello, world!",
  provider: "openai", // or "ollama"
  model: "gpt-4"
});
```

#### 2. Agent Runtime
```typescript
// Production-ready AI agents
@Agent({ name: 'support-triage' })
export class SupportTriageAgent {
  @Tool({ name: 'get-customer-context' })
  async getCustomerContext({ customerId }: { customerId: string }) {
    return this.customerService.getContext(customerId);
  }
}
```

#### 3. RAG with Memory
```typescript
// Retrieval-augmented generation with conversation memory
const response = await ragService.ask(question, {
  topK: 3,
  memoryId: conversationId,
  includeHistory: true
});
```

### Enterprise Patterns

#### 1. Microservices with Gateway
```bash
# Start multiple services
npm run microservices:user &    # Port 3001
npm run microservices:order &   # Port 3002
npm run microservices:gateway   # Port 3003
```

#### 2. Caching Strategies
```typescript
// Multi-strategy caching
@Cacheable({ key: 'user:{id}', ttl: 3600 })
async getUser(id: string) {
  return this.database.findUser(id);
}
```

#### 3. Event-Driven Architecture
```typescript
// Kafka event streaming
@KafkaEvent({ topic: 'user-events' })
async handleUserEvent(event: UserEvent) {
  await this.processUserEvent(event);
}
```

### Observability & Monitoring

#### Health Checks
- `/health` - Liveness probe
- `/ready` - Readiness probe  
- `/startup` - Startup probe

#### Metrics & Monitoring
- Built-in metrics collection
- Agent performance tracking
- Token usage monitoring

#### Development Tools
- `/__hazel` - Inspector (dev only)
- `/docs` - Swagger documentation
- Structured logging with multiple levels

## 🔧 Configuration

### Environment Variables

Key environment variables (see `.env.example`):

```bash
# Application
PORT=3000
NODE_ENV=development
LOG_LEVEL=info

# Database
DATABASE_URL="postgresql://hazeljs:hazeljs123@localhost:5432/hazeljs"

# AI Providers
OPENAI_API_KEY=your_openai_api_key
OLLAMA_BASE_URL=http://localhost:11434

# Infrastructure
REDIS_HOST=localhost
REDIS_PORT=6379

# Gateway Configuration
GATEWAY_PORT=3003
GATEWAY_DISCOVERY_BACKEND=memory
```

### Docker Services

The playground includes Docker Compose configuration for:

- **PostgreSQL** (port 5432) - Primary database
- **Redis** (port 6379) - Caching and queues

```bash
docker-compose up -d    # Start all services
docker-compose down    # Stop all services
docker-compose logs -f # View logs
```

## 🧪 Testing

```bash
npm test                # Run all tests
npm run test:ci        # Run tests with coverage
npm run lint           # Run ESLint
npm run format         # Format code with Prettier
```

## 📚 Learn More

- **[HazelJS Documentation](https://docs.hazeljs.com)** - Official documentation
- **[HazelJS Book](https://hazeljs.com/book)** - Complete guide to AI-native backend development
- **[GitHub Repository](https://github.com/hazel-js/hazeljs)** - Source code and issues

## 🤝 Contributing

Contributions are welcome! Please read our [Contributing Guide](CONTRIBUTING.md) and submit pull requests.

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

**Built with ❤️ using HazelJS - The AI-Native Backend Framework**cuments')
export class DocumentController {
  constructor(private ragService: RAGService) {}

  @Post()
  @AutoEmbed()
  async uploadDocument(@Body() doc: { title: string; content: string }) {
    // Document automatically chunked and embedded
    const ids = await this.ragService.index({
      content: `${doc.title}\n\n${doc.content}`,
      metadata: { title: doc.title, type: 'document' },
    });
    return { success: true, ids };
  }

  @Get('/search')
  @SemanticSearch()
  async search(@Query('q') query: string) {
    const results = await this.ragService.search(query, {
      topK: 5,
      minScore: 0.7,
      includeMetadata: true,
    });
    return { query, results };
  }
}
```

**RAG Features:**
- Semantic search with vector embeddings
- Hybrid search (vector + keyword)
- Multi-query retrieval
- Contextual compression
- Self-query with metadata filtering
- Time-weighted retrieval
- Automatic document chunking
- Multiple embedding models support

See `src/rag/` for complete examples.

### AI Integration

HazelJS provides seamless AI integration with popular providers:

```typescript
import { AITask } from '@hazeljs/ai';

@Injectable()
export class ContentService {
  @AITask({
    name: 'summarize',
    prompt: 'Summarize the following text: {{text}}',
    provider: 'openai',
    model: 'gpt-4',
    outputType: 'string'
  })
  async summarize(text: string): Promise<string> {
    // AI-powered summarization
  }
}
```

### Microservices

Built-in service discovery and communication:

```typescript
import { ServiceRegistry, InjectServiceClient } from '@hazeljs/discovery';

@ServiceRegistry({
  name: 'user-service',
  port: 3000,
  healthCheckPath: '/health',
})
export class AppModule {}

@Injectable()
export class OrderService {
  constructor(
    @InjectServiceClient('user-service') 
    private userClient: ServiceClient
  ) {}
  
  async getUser(id: string) {
    return this.userClient.get(`/users/${id}`);
  }
}
```

### Real-time Features

WebSocket and Server-Sent Events support:

```typescript
import { WebSocketGateway, SubscribeMessage } from '@hazeljs/websocket';

@WebSocketGateway()
export class ChatGateway {
  @SubscribeMessage('message')
  handleMessage(client: Socket, payload: any) {
    return { event: 'message', data: payload };
  }
}
```

## Testing

```typescript
import { Test } from '@hazeljs/core';

describe('UserController', () => {
  let controller: UserController;

  beforeEach(async () => {
    const module = await Test.createTestingModule({
      controllers: [UserController],
      providers: [UserService]
    }).compile();

    controller = module.get(UserController);
  });

  it('should be defined', () => {
    expect(controller).toBeDefined();
  });
});
```

## License

Apache 2.0 