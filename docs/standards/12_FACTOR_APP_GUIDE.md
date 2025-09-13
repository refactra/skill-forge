# 12-Factor App Implementation Guide for SkillForge

## Introduction
This guide provides specific implementation details for applying the 12-Factor App methodology to the SkillForge platform, ensuring cloud-native, scalable, and maintainable architecture.

## Factor 1: Codebase
**Principle**: One codebase tracked in revision control, many deploys

### Implementation
```yaml
Repository Structure:
  Repository: github.com/skillforge/platform
  Type: Monorepo with clear service boundaries
  
  Structure:
    /apps
      /web          # React web application
      /mobile       # React Native mobile app
      /admin        # Admin dashboard
    
    /services
      /auth         # Authentication service
      /learning     # Learning platform service
      /payment      # Payment processing service
      /ai           # AI/ML service
      /notification # Notification service
    
    /packages
      /shared-types # TypeScript type definitions
      /ui-kit       # Shared UI components
      /utils        # Common utilities
      /config       # Shared configurations

Deployment Environments:
  - development: Auto-deploy from develop branch
  - staging: Deploy from release/* branches
  - production: Deploy from main branch with tags
```

### Git Strategy
```bash
# Branch naming convention
main              # Production-ready code
develop           # Integration branch
feature/SF-XXX    # Feature branches
bugfix/SF-XXX     # Bug fix branches
hotfix/SF-XXX     # Emergency fixes
release/v1.X.X    # Release candidates

# Commit message format
feat(auth): implement OAuth 2.0 integration
fix(payment): resolve Stripe webhook timeout
docs(api): update authentication endpoints
```

## Factor 2: Dependencies
**Principle**: Explicitly declare and isolate dependencies

### Implementation

#### Node.js Services
```json
// package.json
{
  "name": "@skillforge/auth-service",
  "version": "1.0.0",
  "engines": {
    "node": "18.17.0",
    "npm": "9.6.7"
  },
  "dependencies": {
    "express": "4.18.2",
    "jsonwebtoken": "9.0.2",
    "bcrypt": "5.1.1",
    "pg": "8.11.3"
  },
  "devDependencies": {
    "@types/node": "20.5.0",
    "typescript": "5.2.2",
    "jest": "29.6.4"
  }
}
```

#### Python AI Service
```python
# requirements.txt
fastapi==0.104.1
tensorflow==2.14.0
numpy==1.24.3
pandas==2.1.3
scikit-learn==1.3.2
redis==5.0.1

# requirements-dev.txt
pytest==7.4.3
black==23.11.0
mypy==1.7.1
```

#### Docker Containerization
```dockerfile
# Dockerfile for Node.js service
FROM node:18.17.0-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production

FROM node:18.17.0-alpine
WORKDIR /app
COPY --from=builder /app/node_modules ./node_modules
COPY . .
USER node
EXPOSE 3000
CMD ["node", "dist/index.js"]
```

## Factor 3: Config
**Principle**: Store config in the environment

### Implementation

#### Environment Variables Structure
```bash
# .env.example (never commit actual .env)
# Database
DATABASE_URL=postgresql://user:pass@localhost:5432/skillforge
DATABASE_POOL_SIZE=20

# Redis
REDIS_URL=redis://localhost:6379
REDIS_TTL=3600

# Authentication
JWT_SECRET=your-secret-key-here
JWT_EXPIRY=15m
REFRESH_TOKEN_EXPIRY=7d

# Stripe
STRIPE_SECRET_KEY=sk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...
STRIPE_PRICE_ID_BASIC=price_...
STRIPE_PRICE_ID_PRO=price_...

# AWS
AWS_REGION=us-east-1
AWS_ACCESS_KEY_ID=AKIA...
AWS_SECRET_ACCESS_KEY=...
S3_BUCKET_NAME=skillforge-content

# AI Services
OPENAI_API_KEY=sk-...
ML_MODEL_ENDPOINT=https://ml.skillforge.io

# Feature Flags
FEATURE_AI_TUTOR=enabled
FEATURE_SOCIAL_LEARNING=enabled
FEATURE_GAMIFICATION=enabled
```

#### Configuration Management
```typescript
// config/index.ts
import dotenv from 'dotenv';
import { z } from 'zod';

// Load environment variables
dotenv.config();

// Define schema for validation
const ConfigSchema = z.object({
  database: z.object({
    url: z.string().url(),
    poolSize: z.number().int().positive().default(20),
  }),
  redis: z.object({
    url: z.string().url(),
    ttl: z.number().int().positive().default(3600),
  }),
  auth: z.object({
    jwtSecret: z.string().min(32),
    jwtExpiry: z.string().default('15m'),
    refreshTokenExpiry: z.string().default('7d'),
  }),
  stripe: z.object({
    secretKey: z.string().startsWith('sk_'),
    webhookSecret: z.string().startsWith('whsec_'),
  }),
  features: z.object({
    aiTutor: z.boolean().default(false),
    socialLearning: z.boolean().default(true),
    gamification: z.boolean().default(true),
  }),
});

// Parse and validate configuration
export const config = ConfigSchema.parse({
  database: {
    url: process.env.DATABASE_URL,
    poolSize: parseInt(process.env.DATABASE_POOL_SIZE || '20'),
  },
  redis: {
    url: process.env.REDIS_URL,
    ttl: parseInt(process.env.REDIS_TTL || '3600'),
  },
  auth: {
    jwtSecret: process.env.JWT_SECRET,
    jwtExpiry: process.env.JWT_EXPIRY,
    refreshTokenExpiry: process.env.REFRESH_TOKEN_EXPIRY,
  },
  stripe: {
    secretKey: process.env.STRIPE_SECRET_KEY,
    webhookSecret: process.env.STRIPE_WEBHOOK_SECRET,
  },
  features: {
    aiTutor: process.env.FEATURE_AI_TUTOR === 'enabled',
    socialLearning: process.env.FEATURE_SOCIAL_LEARNING === 'enabled',
    gamification: process.env.FEATURE_GAMIFICATION === 'enabled',
  },
});
```

## Factor 4: Backing Services
**Principle**: Treat backing services as attached resources

### Implementation

#### Service Abstraction Layer
```typescript
// services/database.ts
import { Pool } from 'pg';
import { config } from '../config';

export interface DatabaseService {
  query<T>(sql: string, params?: any[]): Promise<T[]>;
  transaction<T>(callback: (client: any) => Promise<T>): Promise<T>;
}

export class PostgresService implements DatabaseService {
  private pool: Pool;

  constructor(connectionUrl: string = config.database.url) {
    this.pool = new Pool({
      connectionString: connectionUrl,
      max: config.database.poolSize,
    });
  }

  async query<T>(sql: string, params?: any[]): Promise<T[]> {
    const result = await this.pool.query(sql, params);
    return result.rows;
  }

  async transaction<T>(callback: (client: any) => Promise<T>): Promise<T> {
    const client = await this.pool.connect();
    try {
      await client.query('BEGIN');
      const result = await callback(client);
      await client.query('COMMIT');
      return result;
    } catch (error) {
      await client.query('ROLLBACK');
      throw error;
    } finally {
      client.release();
    }
  }
}

// services/cache.ts
import Redis from 'ioredis';
import { config } from '../config';

export interface CacheService {
  get<T>(key: string): Promise<T | null>;
  set<T>(key: string, value: T, ttl?: number): Promise<void>;
  del(key: string): Promise<void>;
}

export class RedisService implements CacheService {
  private client: Redis;

  constructor(url: string = config.redis.url) {
    this.client = new Redis(url);
  }

  async get<T>(key: string): Promise<T | null> {
    const value = await this.client.get(key);
    return value ? JSON.parse(value) : null;
  }

  async set<T>(key: string, value: T, ttl: number = config.redis.ttl): Promise<void> {
    await this.client.setex(key, ttl, JSON.stringify(value));
  }

  async del(key: string): Promise<void> {
    await this.client.del(key);
  }
}
```

## Factor 5: Build, Release, Run
**Principle**: Strictly separate build and run stages

### Implementation

#### CI/CD Pipeline
```yaml
# .github/workflows/deploy.yml
name: Deploy Pipeline

on:
  push:
    branches: [main, develop]
    tags: ['v*']

jobs:
  # BUILD STAGE
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18.17.0'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Run tests
        run: npm test
      
      - name: Build application
        run: npm run build
      
      - name: Build Docker image
        run: |
          docker build -t skillforge/app:${{ github.sha }} .
          docker tag skillforge/app:${{ github.sha }} skillforge/app:latest
      
      - name: Push to registry
        run: |
          echo ${{ secrets.DOCKER_PASSWORD }} | docker login -u ${{ secrets.DOCKER_USERNAME }} --password-stdin
          docker push skillforge/app:${{ github.sha }}
          docker push skillforge/app:latest

  # RELEASE STAGE
  release:
    needs: build
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    steps:
      - name: Create release manifest
        run: |
          cat > release.yaml <<EOF
          apiVersion: v1
          kind: ConfigMap
          metadata:
            name: app-config-${{ github.sha }}
          data:
            DATABASE_URL: ${{ secrets.PROD_DATABASE_URL }}
            REDIS_URL: ${{ secrets.PROD_REDIS_URL }}
          ---
          apiVersion: apps/v1
          kind: Deployment
          metadata:
            name: skillforge-app
          spec:
            template:
              spec:
                containers:
                - name: app
                  image: skillforge/app:${{ github.sha }}
                  envFrom:
                  - configMapRef:
                      name: app-config-${{ github.sha }}
          EOF
      
      - name: Apply release
        run: |
          kubectl apply -f release.yaml

  # RUN STAGE
  run:
    needs: release
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to Kubernetes
        run: |
          kubectl set image deployment/skillforge-app app=skillforge/app:${{ github.sha }}
          kubectl rollout status deployment/skillforge-app
      
      - name: Run smoke tests
        run: |
          npm run test:smoke
      
      - name: Monitor deployment
        run: |
          kubectl logs -f deployment/skillforge-app --tail=100
```

## Factor 6: Processes
**Principle**: Execute the app as one or more stateless processes

### Implementation

#### Stateless Service Design
```typescript
// ❌ BAD: Storing state in process memory
class SessionManager {
  private sessions = new Map<string, Session>();
  
  createSession(userId: string): string {
    const sessionId = generateId();
    this.sessions.set(sessionId, { userId, createdAt: Date.now() });
    return sessionId; // This will be lost if process restarts!
  }
}

// ✅ GOOD: Using external store for state
class SessionManager {
  constructor(private redis: RedisService) {}
  
  async createSession(userId: string): Promise<string> {
    const sessionId = generateId();
    await this.redis.set(`session:${sessionId}`, {
      userId,
      createdAt: Date.now(),
    }, 3600);
    return sessionId;
  }
}

// File uploads to S3, not local filesystem
class FileUploadService {
  async uploadFile(file: Express.Multer.File): Promise<string> {
    const key = `uploads/${Date.now()}-${file.originalname}`;
    
    await s3.putObject({
      Bucket: config.aws.s3Bucket,
      Key: key,
      Body: file.buffer,
      ContentType: file.mimetype,
    }).promise();
    
    return `https://${config.aws.s3Bucket}.s3.amazonaws.com/${key}`;
  }
}
```

## Factor 7: Port Binding
**Principle**: Export services via port binding

### Implementation

```typescript
// server.ts
import express from 'express';
import { config } from './config';

const app = express();
const PORT = process.env.PORT || 3000;

// Middleware setup
app.use(express.json());
app.use(express.urlencoded({ extended: true }));

// Health check endpoint
app.get('/health', (req, res) => {
  res.json({
    status: 'healthy',
    timestamp: new Date().toISOString(),
    uptime: process.uptime(),
  });
});

// Graceful shutdown
const server = app.listen(PORT, '0.0.0.0', () => {
  console.log(`Service running on port ${PORT}`);
});

process.on('SIGTERM', () => {
  console.log('SIGTERM received, closing server gracefully');
  server.close(() => {
    console.log('Server closed');
    process.exit(0);
  });
});
```

## Factor 8: Concurrency
**Principle**: Scale out via the process model

### Implementation

#### Process Types Definition
```yaml
# Procfile
web: node dist/server.js
worker: node dist/worker.js
scheduler: node dist/scheduler.js
websocket: node dist/websocket.js
```

#### Kubernetes Horizontal Pod Autoscaling
```yaml
# k8s/hpa.yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: skillforge-web
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: skillforge-web
  minReplicas: 3
  maxReplicas: 20
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
  behavior:
    scaleUp:
      stabilizationWindowSeconds: 60
      policies:
      - type: Percent
        value: 100
        periodSeconds: 60
    scaleDown:
      stabilizationWindowSeconds: 300
      policies:
      - type: Percent
        value: 10
        periodSeconds: 60
```

#### Worker Process Management
```typescript
// worker.ts
import Bull from 'bull';
import { config } from './config';

// Create separate queues for different work types
const emailQueue = new Bull('email', config.redis.url);
const videoQueue = new Bull('video-processing', config.redis.url);
const analyticsQueue = new Bull('analytics', config.redis.url);

// Email worker
emailQueue.process(10, async (job) => {
  const { to, subject, template, data } = job.data;
  await sendEmail(to, subject, template, data);
});

// Video processing worker
videoQueue.process(2, async (job) => {
  const { videoId, format } = job.data;
  await processVideo(videoId, format);
});

// Analytics worker
analyticsQueue.process(5, async (job) => {
  const { eventType, userId, metadata } = job.data;
  await processAnalytics(eventType, userId, metadata);
});
```

## Factor 9: Disposability
**Principle**: Maximize robustness with fast startup and graceful shutdown

### Implementation

#### Graceful Shutdown Handler
```typescript
// shutdown.ts
export class GracefulShutdown {
  private shutdownCallbacks: Array<() => Promise<void>> = [];
  private isShuttingDown = false;

  register(callback: () => Promise<void>): void {
    this.shutdownCallbacks.push(callback);
  }

  async shutdown(): Promise<void> {
    if (this.isShuttingDown) return;
    this.isShuttingDown = true;

    console.log('Starting graceful shutdown...');

    // Stop accepting new requests
    server.close();

    // Wait for ongoing requests to complete (max 30 seconds)
    await this.waitForRequests(30000);

    // Execute shutdown callbacks
    await Promise.all(
      this.shutdownCallbacks.map(callback => 
        callback().catch(err => console.error('Shutdown error:', err))
      )
    );

    console.log('Graceful shutdown complete');
    process.exit(0);
  }

  private async waitForRequests(timeout: number): Promise<void> {
    return new Promise((resolve) => {
      const start = Date.now();
      const interval = setInterval(() => {
        if (Date.now() - start > timeout || activeRequests === 0) {
          clearInterval(interval);
          resolve();
        }
      }, 100);
    });
  }
}

// Usage
const shutdown = new GracefulShutdown();

// Register cleanup tasks
shutdown.register(async () => {
  await database.close();
});

shutdown.register(async () => {
  await redis.quit();
});

shutdown.register(async () => {
  await messageQueue.close();
});

// Handle shutdown signals
process.on('SIGTERM', () => shutdown.shutdown());
process.on('SIGINT', () => shutdown.shutdown());
```

## Factor 10: Dev/Prod Parity
**Principle**: Keep development, staging, and production as similar as possible

### Implementation

#### Docker Compose for Local Development
```yaml
# docker-compose.yml
version: '3.8'

services:
  postgres:
    image: postgres:15-alpine
    environment:
      POSTGRES_DB: skillforge_dev
      POSTGRES_USER: developer
      POSTGRES_PASSWORD: localpass
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"

  app:
    build: .
    environment:
      DATABASE_URL: postgresql://developer:localpass@postgres:5432/skillforge_dev
      REDIS_URL: redis://redis:6379
      NODE_ENV: development
    ports:
      - "3000:3000"
    depends_on:
      - postgres
      - redis
    volumes:
      - .:/app
      - /app/node_modules

volumes:
  postgres_data:
```

#### Environment Configuration
```typescript
// config/environments.ts
export const environments = {
  development: {
    database: {
      host: 'localhost',
      ssl: false,
    },
    logging: {
      level: 'debug',
      pretty: true,
    },
    cors: {
      origin: ['http://localhost:3000'],
    },
  },
  staging: {
    database: {
      host: process.env.DATABASE_HOST,
      ssl: true,
    },
    logging: {
      level: 'info',
      pretty: false,
    },
    cors: {
      origin: ['https://staging.skillforge.io'],
    },
  },
  production: {
    database: {
      host: process.env.DATABASE_HOST,
      ssl: true,
    },
    logging: {
      level: 'error',
      pretty: false,
    },
    cors: {
      origin: ['https://skillforge.io'],
    },
  },
};
```

## Factor 11: Logs
**Principle**: Treat logs as event streams

### Implementation

#### Structured Logging
```typescript
// logger.ts
import winston from 'winston';
import { config } from './config';

const format = winston.format.combine(
  winston.format.timestamp(),
  winston.format.errors({ stack: true }),
  winston.format.json(),
);

export const logger = winston.createLogger({
  level: config.logging.level,
  format,
  defaultMeta: {
    service: 'skillforge',
    environment: config.environment,
    version: process.env.APP_VERSION,
  },
  transports: [
    new winston.transports.Console({
      format: config.isDevelopment
        ? winston.format.combine(
            winston.format.colorize(),
            winston.format.simple(),
          )
        : format,
    }),
  ],
});

// Usage examples
logger.info('Server started', {
  port: 3000,
  environment: config.environment,
});

logger.error('Database connection failed', {
  error: err.message,
  stack: err.stack,
  attemptNumber: retryCount,
});

// Request logging middleware
export const requestLogger = (req: Request, res: Response, next: NextFunction) => {
  const start = Date.now();
  
  res.on('finish', () => {
    logger.info('HTTP Request', {
      method: req.method,
      url: req.url,
      statusCode: res.statusCode,
      duration: Date.now() - start,
      ip: req.ip,
      userAgent: req.headers['user-agent'],
      userId: req.user?.id,
    });
  });
  
  next();
};
```

#### Log Aggregation Setup
```yaml
# k8s/fluentd-config.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: fluentd-config
data:
  fluent.conf: |
    <source>
      @type tail
      path /var/log/containers/*.log
      pos_file /var/log/fluentd-containers.log.pos
      tag kubernetes.*
      <parse>
        @type json
        time_format %Y-%m-%dT%H:%M:%S.%NZ
      </parse>
    </source>
    
    <filter kubernetes.**>
      @type kubernetes_metadata
    </filter>
    
    <match **>
      @type elasticsearch
      host elasticsearch.elastic.svc.cluster.local
      port 9200
      logstash_format true
      logstash_prefix skillforge
      <buffer>
        @type file
        path /var/log/fluentd-buffers/kubernetes.system.buffer
        flush_mode interval
        flush_interval 5s
      </buffer>
    </match>
```

## Factor 12: Admin Processes
**Principle**: Run admin/management tasks as one-off processes

### Implementation

#### Database Migrations
```typescript
// scripts/migrate.ts
import { Knex } from 'knex';
import { config } from '../config';

const knex = Knex({
  client: 'pg',
  connection: config.database.url,
});

async function runMigrations() {
  try {
    console.log('Running migrations...');
    const [batch, migrations] = await knex.migrate.latest();
    
    if (migrations.length === 0) {
      console.log('Already up to date');
    } else {
      console.log(`Batch ${batch} run: ${migrations.length} migrations`);
      migrations.forEach(migration => console.log(`  - ${migration}`));
    }
  } catch (error) {
    console.error('Migration failed:', error);
    process.exit(1);
  } finally {
    await knex.destroy();
  }
}

// Run if called directly
if (require.main === module) {
  runMigrations();
}
```

#### Admin Task Runner
```typescript
// scripts/admin-tasks.ts
import { Command } from 'commander';
import { database } from '../services/database';

const program = new Command();

program
  .name('admin')
  .description('SkillForge admin tasks');

program
  .command('create-admin')
  .description('Create an admin user')
  .requiredOption('-e, --email <email>', 'Admin email')
  .requiredOption('-p, --password <password>', 'Admin password')
  .action(async (options) => {
    const hashedPassword = await bcrypt.hash(options.password, 10);
    await database.query(
      'INSERT INTO users (email, password, role) VALUES ($1, $2, $3)',
      [options.email, hashedPassword, 'admin']
    );
    console.log(`Admin user created: ${options.email}`);
  });

program
  .command('reset-user-progress')
  .description('Reset progress for a user')
  .requiredOption('-u, --user-id <userId>', 'User ID')
  .action(async (options) => {
    await database.query(
      'DELETE FROM user_progress WHERE user_id = $1',
      [options.userId]
    );
    console.log(`Progress reset for user: ${options.userId}`);
  });

program
  .command('generate-report')
  .description('Generate usage report')
  .option('-d, --days <days>', 'Number of days', '30')
  .action(async (options) => {
    const report = await generateUsageReport(parseInt(options.days));
    console.log(JSON.stringify(report, null, 2));
  });

program.parse();
```

#### Kubernetes Job for One-off Tasks
```yaml
# k8s/migration-job.yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: database-migration
spec:
  template:
    spec:
      containers:
      - name: migration
        image: skillforge/app:latest
        command: ["npm", "run", "migrate:latest"]
        env:
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: database-secret
              key: url
      restartPolicy: Never
  backoffLimit: 3
```

## Monitoring and Observability

### Health Checks
```typescript
// health.ts
export const healthCheck = async (req: Request, res: Response) => {
  const checks = {
    database: 'unhealthy',
    redis: 'unhealthy',
    storage: 'unhealthy',
  };

  // Check database
  try {
    await database.query('SELECT 1');
    checks.database = 'healthy';
  } catch (error) {
    logger.error('Database health check failed', { error });
  }

  // Check Redis
  try {
    await redis.ping();
    checks.redis = 'healthy';
  } catch (error) {
    logger.error('Redis health check failed', { error });
  }

  // Check S3
  try {
    await s3.headBucket({ Bucket: config.aws.s3Bucket }).promise();
    checks.storage = 'healthy';
  } catch (error) {
    logger.error('S3 health check failed', { error });
  }

  const allHealthy = Object.values(checks).every(status => status === 'healthy');
  
  res.status(allHealthy ? 200 : 503).json({
    status: allHealthy ? 'healthy' : 'degraded',
    checks,
    timestamp: new Date().toISOString(),
    uptime: process.uptime(),
  });
};
```

## Security Considerations

### Environment Variable Security
```bash
# Use secrets management
kubectl create secret generic app-secrets \
  --from-literal=jwt-secret=$(openssl rand -base64 32) \
  --from-literal=database-password=$(openssl rand -base64 32)

# Reference in deployment
apiVersion: apps/v1
kind: Deployment
spec:
  template:
    spec:
      containers:
      - name: app
        env:
        - name: JWT_SECRET
          valueFrom:
            secretKeyRef:
              name: app-secrets
              key: jwt-secret
```

## Performance Optimization

### Connection Pooling
```typescript
// Optimized database connection pool
const pool = new Pool({
  connectionString: config.database.url,
  max: 20,                    // Maximum connections
  idleTimeoutMillis: 30000,   // Close idle connections
  connectionTimeoutMillis: 2000, // Connection timeout
});
```

## Conclusion

This implementation guide ensures SkillForge follows all 12-Factor App principles, resulting in:
- **Scalability**: Easy horizontal scaling
- **Maintainability**: Clear separation of concerns
- **Portability**: Runs anywhere with Docker
- **Reliability**: Graceful degradation and recovery
- **Observability**: Comprehensive logging and monitoring

Each factor has been implemented with specific code examples and configurations relevant to the SkillForge platform, ensuring best practices are followed throughout the development lifecycle.