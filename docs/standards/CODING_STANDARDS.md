# SkillForge Coding Standards & Best Practices

## 12-Factor App Implementation

### 1. Codebase
- **One codebase tracked in Git, many deploys**
- Monorepo structure with clear service boundaries
- Environment-specific configs never in codebase
```
skillforge/
├── services/
│   ├── auth-service/
│   ├── learning-service/
│   ├── payment-service/
│   └── ai-service/
├── packages/
│   ├── shared-types/
│   ├── common-utils/
│   └── ui-components/
└── apps/
    ├── web/
    └── admin/
```

### 2. Dependencies
- **Explicitly declare and isolate dependencies**
- Never rely on system-wide packages
- Use package.json/requirements.txt for all dependencies
- Lock files mandatory (package-lock.json, yarn.lock, Pipfile.lock)
```json
{
  "engines": {
    "node": ">=18.0.0",
    "npm": ">=9.0.0"
  }
}
```

### 3. Config
- **Store config in environment variables**
- Use .env files for local development (never commit)
- Environment-specific configs in deployment platform
```typescript
// config/index.ts
export const config = {
  database: {
    host: process.env.DB_HOST || 'localhost',
    port: parseInt(process.env.DB_PORT || '5432'),
    name: process.env.DB_NAME || 'skillforge_dev',
    user: process.env.DB_USER,
    password: process.env.DB_PASSWORD,
  },
  redis: {
    url: process.env.REDIS_URL || 'redis://localhost:6379',
  },
  stripe: {
    secretKey: process.env.STRIPE_SECRET_KEY,
    webhookSecret: process.env.STRIPE_WEBHOOK_SECRET,
  },
};
```

### 4. Backing Services
- **Treat backing services as attached resources**
- No code changes needed to switch databases or services
- Connection strings in environment variables
```typescript
// services/database.ts
export const createDatabaseConnection = async () => {
  return await createConnection({
    type: 'postgres',
    url: process.env.DATABASE_URL,
    entities: [__dirname + '/entities/*.ts'],
    synchronize: false, // Never in production
  });
};
```

### 5. Build, Release, Run
- **Strictly separate build and run stages**
- Build: Convert code into executable bundle
- Release: Combine build with config
- Run: Launch processes from release
```yaml
# .github/workflows/deploy.yml
build:
  - npm ci
  - npm run build
  - docker build -t skillforge:$SHA .
release:
  - docker tag skillforge:$SHA skillforge:latest
  - kubectl set image deployment/api api=skillforge:$SHA
run:
  - kubectl rollout status deployment/api
```

### 6. Processes
- **Execute app as stateless processes**
- No sticky sessions, store session data in Redis
- File uploads go to S3, not local filesystem
```typescript
// Wrong
app.use(session({
  store: new FileStore(), // Don't use file-based sessions
}));

// Correct
app.use(session({
  store: new RedisStore({ client: redisClient }),
  secret: process.env.SESSION_SECRET,
}));
```

### 7. Port Binding
- **Export services via port binding**
- Self-contained services with embedded servers
```typescript
const PORT = process.env.PORT || 3000;
app.listen(PORT, () => {
  console.log(`Service running on port ${PORT}`);
});
```

### 8. Concurrency
- **Scale out via process model**
- Handle different workloads with different process types
```yaml
# Procfile
web: node dist/server.js
worker: node dist/worker.js
scheduler: node dist/scheduler.js
```

### 9. Disposability
- **Maximize robustness with fast startup and graceful shutdown**
- Handle SIGTERM gracefully
```typescript
process.on('SIGTERM', async () => {
  console.log('SIGTERM received, shutting down gracefully');
  await server.close();
  await database.close();
  await redis.quit();
  process.exit(0);
});
```

### 10. Dev/Prod Parity
- **Keep development, staging, and production similar**
- Same backing services across environments
- Same dependency versions
- Deploy frequently (daily)

### 11. Logs
- **Treat logs as event streams**
- Write to stdout/stderr, never to files
```typescript
// Use structured logging
import winston from 'winston';

export const logger = winston.createLogger({
  format: winston.format.json(),
  transports: [new winston.transports.Console()],
});

logger.info('User logged in', { userId, timestamp: Date.now() });
```

### 12. Admin Processes
- **Run admin tasks as one-off processes**
- Database migrations, console commands, one-time scripts
```bash
# Run migrations
npm run migrate:latest

# Seed database
npm run seed:run

# Console access
npm run console
```

## TypeScript/JavaScript Standards

### General Rules
```typescript
// Use TypeScript strict mode
{
  "compilerOptions": {
    "strict": true,
    "noImplicitAny": true,
    "strictNullChecks": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true
  }
}
```

### Naming Conventions
```typescript
// Classes: PascalCase
class UserService {}

// Interfaces: PascalCase with 'I' prefix
interface IUserData {}

// Types: PascalCase
type UserRole = 'admin' | 'user';

// Functions/Methods: camelCase
function calculateProgress() {}

// Constants: UPPER_SNAKE_CASE
const MAX_RETRY_ATTEMPTS = 3;

// Files: kebab-case
// user-service.ts, payment-controller.ts
```

### Code Organization
```typescript
// Service pattern
export class UserService {
  constructor(
    private readonly userRepo: UserRepository,
    private readonly cacheService: CacheService,
  ) {}

  async findById(id: string): Promise<User> {
    // Check cache first
    const cached = await this.cacheService.get(`user:${id}`);
    if (cached) return cached;

    // Fetch from database
    const user = await this.userRepo.findById(id);
    if (!user) {
      throw new NotFoundException('User not found');
    }

    // Cache for future
    await this.cacheService.set(`user:${id}`, user, 3600);
    return user;
  }
}
```

### Error Handling
```typescript
// Custom error classes
export class ApplicationError extends Error {
  constructor(
    message: string,
    public statusCode: number = 500,
    public code: string = 'INTERNAL_ERROR',
  ) {
    super(message);
    this.name = this.constructor.name;
  }
}

// Global error handler
export const errorHandler = (err: Error, req: Request, res: Response) => {
  if (err instanceof ApplicationError) {
    return res.status(err.statusCode).json({
      error: {
        code: err.code,
        message: err.message,
      },
    });
  }
  
  // Log unexpected errors
  logger.error('Unexpected error', { error: err, request: req.url });
  
  return res.status(500).json({
    error: {
      code: 'INTERNAL_ERROR',
      message: 'An unexpected error occurred',
    },
  });
};
```

### Testing Standards
```typescript
// Test file naming: *.spec.ts or *.test.ts
// Test structure: Arrange-Act-Assert

describe('UserService', () => {
  let userService: UserService;
  let mockUserRepo: jest.Mocked<UserRepository>;

  beforeEach(() => {
    mockUserRepo = createMock<UserRepository>();
    userService = new UserService(mockUserRepo);
  });

  describe('findById', () => {
    it('should return user when found', async () => {
      // Arrange
      const userId = 'test-id';
      const expectedUser = { id: userId, name: 'Test User' };
      mockUserRepo.findById.mockResolvedValue(expectedUser);

      // Act
      const result = await userService.findById(userId);

      // Assert
      expect(result).toEqual(expectedUser);
      expect(mockUserRepo.findById).toHaveBeenCalledWith(userId);
    });

    it('should throw NotFoundException when user not found', async () => {
      // Arrange
      mockUserRepo.findById.mockResolvedValue(null);

      // Act & Assert
      await expect(userService.findById('invalid')).rejects.toThrow(
        NotFoundException,
      );
    });
  });
});
```

## React Standards

### Component Structure
```typescript
// Functional components with TypeScript
interface UserProfileProps {
  userId: string;
  onUpdate?: (user: User) => void;
}

export const UserProfile: React.FC<UserProfileProps> = ({ 
  userId, 
  onUpdate 
}) => {
  const [user, setUser] = useState<User | null>(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    fetchUser(userId).then(setUser).finally(() => setLoading(false));
  }, [userId]);

  if (loading) return <LoadingSpinner />;
  if (!user) return <ErrorMessage message="User not found" />;

  return (
    <div className="user-profile">
      <h2>{user.name}</h2>
      {/* Component content */}
    </div>
  );
};
```

### Custom Hooks
```typescript
// Prefix with 'use'
export const useAuth = () => {
  const [user, setUser] = useState<User | null>(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    const unsubscribe = auth.onAuthStateChanged((user) => {
      setUser(user);
      setLoading(false);
    });

    return unsubscribe;
  }, []);

  return { user, loading, isAuthenticated: !!user };
};
```

## Python Standards (AI/ML Services)

### Code Style
```python
# Follow PEP 8
# Use type hints
from typing import List, Optional, Dict
import numpy as np
from dataclasses import dataclass

@dataclass
class PredictionResult:
    """Result of ML model prediction."""
    confidence: float
    prediction: str
    metadata: Dict[str, any]

class PersonalizationEngine:
    """AI-powered personalization engine."""
    
    def __init__(self, model_path: str) -> None:
        self.model = self._load_model(model_path)
        self.preprocessor = DataPreprocessor()
    
    def predict(
        self, 
        user_data: np.ndarray, 
        threshold: float = 0.7
    ) -> PredictionResult:
        """
        Generate personalized predictions.
        
        Args:
            user_data: User feature vector
            threshold: Confidence threshold
            
        Returns:
            PredictionResult with confidence and prediction
        """
        processed_data = self.preprocessor.transform(user_data)
        raw_prediction = self.model.predict(processed_data)
        
        return PredictionResult(
            confidence=float(raw_prediction.max()),
            prediction=self._decode_prediction(raw_prediction),
            metadata={'threshold': threshold}
        )
```

## Database Standards

### Schema Design
```sql
-- Use UUID for primary keys
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

-- Naming: snake_case for tables and columns
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    email VARCHAR(255) UNIQUE NOT NULL,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Always include audit columns
CREATE TABLE courses (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    title VARCHAR(500) NOT NULL,
    -- Audit columns
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW(),
    created_by UUID REFERENCES users(id),
    updated_by UUID REFERENCES users(id)
);

-- Use proper indexes
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_courses_created_at ON courses(created_at DESC);
```

### Migration Standards
```javascript
// migrations/001_create_users_table.js
exports.up = async (knex) => {
  await knex.schema.createTable('users', (table) => {
    table.uuid('id').primary().defaultTo(knex.raw('uuid_generate_v4()'));
    table.string('email', 255).unique().notNullable();
    table.timestamps(true, true);
  });
};

exports.down = async (knex) => {
  await knex.schema.dropTable('users');
};
```

## API Standards

### RESTful Design
```typescript
// Use proper HTTP methods and status codes
router.get('/users/:id', async (req, res) => {
  const user = await userService.findById(req.params.id);
  res.status(200).json({ data: user });
});

router.post('/users', async (req, res) => {
  const user = await userService.create(req.body);
  res.status(201).json({ data: user });
});

router.put('/users/:id', async (req, res) => {
  const user = await userService.update(req.params.id, req.body);
  res.status(200).json({ data: user });
});

router.delete('/users/:id', async (req, res) => {
  await userService.delete(req.params.id);
  res.status(204).send();
});
```

### API Response Format
```typescript
// Success response
{
  "data": {
    "id": "uuid",
    "name": "John Doe"
  },
  "meta": {
    "timestamp": "2024-01-15T10:00:00Z"
  }
}

// Error response
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid email format",
    "details": [
      {
        "field": "email",
        "message": "Must be a valid email address"
      }
    ]
  }
}

// Pagination
{
  "data": [...],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 100,
    "totalPages": 5
  }
}
```

## Security Standards

### Authentication & Authorization
```typescript
// JWT middleware
export const authenticate = async (req: Request, res: Response, next: NextFunction) => {
  const token = req.headers.authorization?.replace('Bearer ', '');
  
  if (!token) {
    return res.status(401).json({ error: 'Authentication required' });
  }

  try {
    const decoded = jwt.verify(token, process.env.JWT_SECRET!);
    req.user = decoded;
    next();
  } catch (error) {
    return res.status(401).json({ error: 'Invalid token' });
  }
};

// Role-based access control
export const authorize = (...roles: string[]) => {
  return (req: Request, res: Response, next: NextFunction) => {
    if (!roles.includes(req.user.role)) {
      return res.status(403).json({ error: 'Insufficient permissions' });
    }
    next();
  };
};
```

### Input Validation
```typescript
// Use validation library (e.g., Joi, Yup)
import * as Joi from 'joi';

const userSchema = Joi.object({
  email: Joi.string().email().required(),
  password: Joi.string().min(8).required(),
  firstName: Joi.string().max(100).required(),
  lastName: Joi.string().max(100).required(),
});

export const validateUser = (req: Request, res: Response, next: NextFunction) => {
  const { error } = userSchema.validate(req.body);
  
  if (error) {
    return res.status(400).json({
      error: {
        code: 'VALIDATION_ERROR',
        details: error.details,
      },
    });
  }
  
  next();
};
```

## Performance Standards

### Caching Strategy
```typescript
// Redis caching pattern
export class CacheService {
  private redis: Redis;

  async get<T>(key: string): Promise<T | null> {
    const cached = await this.redis.get(key);
    return cached ? JSON.parse(cached) : null;
  }

  async set<T>(key: string, value: T, ttl: number = 3600): Promise<void> {
    await this.redis.setex(key, ttl, JSON.stringify(value));
  }

  async invalidate(pattern: string): Promise<void> {
    const keys = await this.redis.keys(pattern);
    if (keys.length) {
      await this.redis.del(...keys);
    }
  }
}
```

### Query Optimization
```typescript
// Use query builders and avoid N+1 problems
const getUsersWithCourses = async () => {
  return await db('users')
    .leftJoin('enrollments', 'users.id', 'enrollments.user_id')
    .leftJoin('courses', 'enrollments.course_id', 'courses.id')
    .select(
      'users.id',
      'users.name',
      db.raw('ARRAY_AGG(courses.title) as courses')
    )
    .groupBy('users.id');
};
```

## Code Review Checklist

### Before Submitting PR
- [ ] Code follows style guidelines
- [ ] Self-review performed
- [ ] Tests added/updated
- [ ] Documentation updated
- [ ] No console.logs or debug code
- [ ] No hardcoded values
- [ ] Error handling implemented
- [ ] Security considerations addressed
- [ ] Performance impact considered
- [ ] Backward compatibility maintained

### Review Focus Areas
1. **Correctness**: Does it solve the problem?
2. **Performance**: Is it efficient?
3. **Security**: Are there vulnerabilities?
4. **Readability**: Is it easy to understand?
5. **Testability**: Can it be tested easily?
6. **Maintainability**: Will it be easy to modify?

## Git Commit Standards

### Commit Message Format
```
<type>(<scope>): <subject>

<body>

<footer>
```

### Types
- **feat**: New feature
- **fix**: Bug fix
- **docs**: Documentation changes
- **style**: Code style changes
- **refactor**: Code refactoring
- **test**: Test additions/changes
- **chore**: Build/tool changes

### Examples
```bash
feat(auth): add two-factor authentication

Implemented TOTP-based 2FA with backup codes.
Users can enable 2FA from account settings.

Closes #123

fix(payment): handle Stripe webhook failures

Added retry logic and error handling for failed webhooks.
Prevents lost payment confirmations.

Fixes #456
```