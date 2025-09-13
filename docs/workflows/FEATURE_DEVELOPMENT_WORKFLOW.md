# SkillForge Feature Development Workflow

## Overview
This document outlines the complete workflow for developing features in the SkillForge platform, from initial requirements to production deployment.

## Feature Development Lifecycle

```mermaid
graph LR
    A[Requirements] --> B[Design]
    B --> C[Development]
    C --> D[Testing]
    D --> E[Code Review]
    E --> F[Staging]
    F --> G[Production]
    G --> H[Monitoring]
```

## Phase 1: Requirements Analysis (Day 1-2)

### 1.1 Feature Request Intake
```yaml
Feature Request Template:
  title: "User Story Title"
  description: "As a [user type], I want [feature] so that [benefit]"
  acceptance_criteria:
    - Criterion 1
    - Criterion 2
  priority: P0 | P1 | P2 | P3
  estimated_effort: S | M | L | XL
  dependencies:
    - Other features
    - External services
  risks:
    - Technical risks
    - Business risks
```

### 1.2 Technical Analysis
```markdown
# Technical Analysis Document

## Feature: [Feature Name]

### Current State
- Existing functionality
- Related components
- Database tables affected

### Proposed Changes
- New components needed
- API endpoints required
- Database modifications
- Third-party integrations

### Technical Approach
- Architecture decisions
- Technology choices
- Algorithm selection

### Performance Impact
- Expected load increase
- Database query impact
- Memory/CPU requirements

### Security Considerations
- Authentication requirements
- Authorization rules
- Data privacy concerns
```

### 1.3 Acceptance Criteria Refinement
```gherkin
Feature: User Authentication with 2FA

  Scenario: Enable Two-Factor Authentication
    Given I am a logged-in user
    When I navigate to security settings
    And I click "Enable 2FA"
    Then I should see a QR code
    And I should receive backup codes
    
  Scenario: Login with 2FA
    Given I have 2FA enabled
    When I enter valid credentials
    Then I should be prompted for 2FA code
    And I should be able to use backup code
```

## Phase 2: Design & Architecture (Day 2-3)

### 2.1 System Design
```typescript
// API Design
interface AuthenticationAPI {
  // Enable 2FA
  POST /api/auth/2fa/enable
  Request: { password: string }
  Response: { 
    qrCode: string, 
    backupCodes: string[],
    secret: string 
  }

  // Verify 2FA
  POST /api/auth/2fa/verify
  Request: { code: string }
  Response: { verified: boolean }

  // Login with 2FA
  POST /api/auth/login
  Request: { 
    email: string, 
    password: string,
    twoFactorCode?: string 
  }
  Response: { 
    token?: string,
    requiresTwoFactor?: boolean 
  }
}
```

### 2.2 Database Design
```sql
-- Database schema changes
ALTER TABLE users ADD COLUMN two_factor_enabled BOOLEAN DEFAULT FALSE;
ALTER TABLE users ADD COLUMN two_factor_secret VARCHAR(255);

CREATE TABLE backup_codes (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  code VARCHAR(20) NOT NULL,
  used BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_backup_codes_user_id ON backup_codes(user_id);
```

### 2.3 UI/UX Design
```yaml
Design Deliverables:
  wireframes:
    - Settings page with 2FA toggle
    - QR code display modal
    - Backup codes display
    - 2FA input during login
  
  user_flows:
    - Enable 2FA flow
    - Login with 2FA flow
    - Disable 2FA flow
    - Recovery flow
  
  design_tokens:
    - Success/error states
    - Loading states
    - Form validations
```

## Phase 3: Development (Day 4-8)

### 3.1 Development Setup
```bash
# Create feature branch
git checkout develop
git pull origin develop
git checkout -b feature/SF-123-two-factor-auth

# Set up development environment
cp .env.example .env
npm install
docker-compose up -d
npm run migrate:latest
```

### 3.2 Backend Development Workflow
```typescript
// Step 1: Create database migrations
// migrations/20240115_add_two_factor_auth.ts
export async function up(knex: Knex): Promise<void> {
  await knex.schema.alterTable('users', (table) => {
    table.boolean('two_factor_enabled').defaultTo(false);
    table.string('two_factor_secret', 255);
  });

  await knex.schema.createTable('backup_codes', (table) => {
    table.uuid('id').primary().defaultTo(knex.raw('gen_random_uuid()'));
    table.uuid('user_id').references('id').inTable('users').onDelete('CASCADE');
    table.string('code', 20).notNullable();
    table.boolean('used').defaultTo(false);
    table.timestamp('created_at').defaultTo(knex.fn.now());
    table.index('user_id');
  });
}

// Step 2: Implement service layer
// services/twoFactorAuthService.ts
import speakeasy from 'speakeasy';
import QRCode from 'qrcode';

export class TwoFactorAuthService {
  async enableTwoFactor(userId: string): Promise<EnableTwoFactorResult> {
    // Generate secret
    const secret = speakeasy.generateSecret({
      name: `SkillForge (${user.email})`,
      issuer: 'SkillForge',
    });

    // Generate QR code
    const qrCode = await QRCode.toDataURL(secret.otpauth_url);

    // Generate backup codes
    const backupCodes = this.generateBackupCodes(10);

    // Save to database
    await this.userRepo.update(userId, {
      two_factor_secret: secret.base32,
    });

    await this.backupCodeRepo.createMany(
      backupCodes.map(code => ({
        user_id: userId,
        code: this.hashCode(code),
      }))
    );

    return { qrCode, backupCodes, secret: secret.base32 };
  }

  async verifyToken(userId: string, token: string): Promise<boolean> {
    const user = await this.userRepo.findById(userId);
    
    return speakeasy.totp.verify({
      secret: user.two_factor_secret,
      encoding: 'base32',
      token,
      window: 2, // Allow 2 time steps tolerance
    });
  }

  private generateBackupCodes(count: number): string[] {
    return Array.from({ length: count }, () => 
      crypto.randomBytes(4).toString('hex').toUpperCase()
    );
  }
}

// Step 3: Implement controllers
// controllers/authController.ts
export class AuthController {
  async enableTwoFactor(req: Request, res: Response): Promise<void> {
    try {
      // Verify password
      const isValid = await this.authService.verifyPassword(
        req.user.id,
        req.body.password
      );

      if (!isValid) {
        throw new UnauthorizedException('Invalid password');
      }

      // Enable 2FA
      const result = await this.twoFactorService.enableTwoFactor(req.user.id);

      res.json({
        success: true,
        data: result,
      });
    } catch (error) {
      next(error);
    }
  }

  async login(req: Request, res: Response): Promise<void> {
    const { email, password, twoFactorCode } = req.body;

    // Verify credentials
    const user = await this.authService.verifyCredentials(email, password);

    if (!user) {
      throw new UnauthorizedException('Invalid credentials');
    }

    // Check if 2FA is enabled
    if (user.two_factor_enabled) {
      if (!twoFactorCode) {
        return res.json({
          requiresTwoFactor: true,
        });
      }

      const isValidCode = await this.twoFactorService.verifyToken(
        user.id,
        twoFactorCode
      );

      if (!isValidCode) {
        throw new UnauthorizedException('Invalid 2FA code');
      }
    }

    // Generate JWT
    const token = this.authService.generateToken(user);

    res.json({
      success: true,
      token,
      user: this.userSerializer.serialize(user),
    });
  }
}
```

### 3.3 Frontend Development Workflow
```typescript
// Step 1: Create Redux slice
// store/slices/authSlice.ts
export const authSlice = createSlice({
  name: 'auth',
  initialState: {
    twoFactorRequired: false,
    twoFactorEnabled: false,
    qrCode: null,
    backupCodes: [],
  },
  reducers: {
    setTwoFactorRequired: (state, action) => {
      state.twoFactorRequired = action.payload;
    },
    setTwoFactorData: (state, action) => {
      state.qrCode = action.payload.qrCode;
      state.backupCodes = action.payload.backupCodes;
    },
  },
});

// Step 2: Create React components
// components/TwoFactorSetup.tsx
export const TwoFactorSetup: React.FC = () => {
  const [password, setPassword] = useState('');
  const [qrCode, setQrCode] = useState<string | null>(null);
  const [backupCodes, setBackupCodes] = useState<string[]>([]);
  const [verificationCode, setVerificationCode] = useState('');

  const handleEnable = async () => {
    try {
      const response = await api.post('/auth/2fa/enable', { password });
      setQrCode(response.data.qrCode);
      setBackupCodes(response.data.backupCodes);
    } catch (error) {
      toast.error('Failed to enable 2FA');
    }
  };

  const handleVerify = async () => {
    try {
      await api.post('/auth/2fa/verify', { code: verificationCode });
      toast.success('2FA enabled successfully');
      router.push('/dashboard');
    } catch (error) {
      toast.error('Invalid verification code');
    }
  };

  return (
    <div className="two-factor-setup">
      {!qrCode ? (
        <PasswordConfirmation onConfirm={handleEnable} />
      ) : (
        <>
          <QRCodeDisplay qrCode={qrCode} />
          <BackupCodesDisplay codes={backupCodes} />
          <VerificationInput 
            value={verificationCode}
            onChange={setVerificationCode}
            onVerify={handleVerify}
          />
        </>
      )}
    </div>
  );
};

// Step 3: Update login flow
// components/LoginForm.tsx
export const LoginForm: React.FC = () => {
  const [credentials, setCredentials] = useState({ email: '', password: '' });
  const [twoFactorCode, setTwoFactorCode] = useState('');
  const [requiresTwoFactor, setRequiresTwoFactor] = useState(false);

  const handleSubmit = async (e: FormEvent) => {
    e.preventDefault();

    try {
      const response = await api.post('/auth/login', {
        ...credentials,
        ...(requiresTwoFactor && { twoFactorCode }),
      });

      if (response.data.requiresTwoFactor) {
        setRequiresTwoFactor(true);
      } else {
        localStorage.setItem('token', response.data.token);
        router.push('/dashboard');
      }
    } catch (error) {
      toast.error('Login failed');
    }
  };

  return (
    <form onSubmit={handleSubmit}>
      <EmailInput value={credentials.email} onChange={...} />
      <PasswordInput value={credentials.password} onChange={...} />
      
      {requiresTwoFactor && (
        <TwoFactorInput 
          value={twoFactorCode}
          onChange={setTwoFactorCode}
        />
      )}
      
      <Button type="submit">
        {requiresTwoFactor ? 'Verify' : 'Login'}
      </Button>
    </form>
  );
};
```

### 3.4 Progressive Web App (PWA) Implementation
```typescript
// Service Worker Registration
// public/service-worker.js
self.addEventListener('install', (event) => {
  event.waitUntil(
    caches.open('skillforge-v1').then((cache) => {
      return cache.addAll([
        '/',
        '/static/css/main.css',
        '/static/js/main.js',
        '/offline.html',
      ]);
    })
  );
});

self.addEventListener('fetch', (event) => {
  event.respondWith(
    caches.match(event.request).then((response) => {
      return response || fetch(event.request);
    })
  );
});

// PWA Manifest
// public/manifest.json
{
  "name": "SkillForge Learning Platform",
  "short_name": "SkillForge",
  "description": "AI-powered learning platform",
  "start_url": "/",
  "display": "standalone",
  "theme_color": "#4F46E5",
  "background_color": "#ffffff",
  "icons": [
    {
      "src": "/icon-192.png",
      "sizes": "192x192",
      "type": "image/png"
    },
    {
      "src": "/icon-512.png",
      "sizes": "512x512",
      "type": "image/png"
    }
  ]
}
```

## Phase 4: Testing (Day 7-9)

### 4.1 Unit Testing
```typescript
// tests/services/twoFactorAuthService.test.ts
describe('TwoFactorAuthService', () => {
  let service: TwoFactorAuthService;
  let mockUserRepo: jest.Mocked<UserRepository>;

  beforeEach(() => {
    mockUserRepo = createMockRepository();
    service = new TwoFactorAuthService(mockUserRepo);
  });

  describe('enableTwoFactor', () => {
    it('should generate secret and backup codes', async () => {
      const userId = 'test-user-id';
      const result = await service.enableTwoFactor(userId);

      expect(result.qrCode).toBeDefined();
      expect(result.backupCodes).toHaveLength(10);
      expect(result.secret).toMatch(/^[A-Z2-7]+=*$/);
    });

    it('should save secret to database', async () => {
      const userId = 'test-user-id';
      await service.enableTwoFactor(userId);

      expect(mockUserRepo.update).toHaveBeenCalledWith(
        userId,
        expect.objectContaining({
          two_factor_secret: expect.any(String),
        })
      );
    });
  });

  describe('verifyToken', () => {
    it('should accept valid token', async () => {
      const secret = 'JBSWY3DPEHPK3PXP';
      const token = speakeasy.totp({
        secret,
        encoding: 'base32',
      });

      mockUserRepo.findById.mockResolvedValue({
        two_factor_secret: secret,
      });

      const result = await service.verifyToken('user-id', token);
      expect(result).toBe(true);
    });

    it('should reject invalid token', async () => {
      mockUserRepo.findById.mockResolvedValue({
        two_factor_secret: 'JBSWY3DPEHPK3PXP',
      });

      const result = await service.verifyToken('user-id', '000000');
      expect(result).toBe(false);
    });
  });
});
```

### 4.2 Integration Testing
```typescript
// tests/integration/auth.test.ts
describe('Authentication Flow', () => {
  let app: Application;
  let testUser: User;

  beforeAll(async () => {
    app = await createTestApp();
    testUser = await createTestUser();
  });

  describe('POST /api/auth/2fa/enable', () => {
    it('should enable 2FA with valid password', async () => {
      const response = await request(app)
        .post('/api/auth/2fa/enable')
        .set('Authorization', `Bearer ${testUser.token}`)
        .send({ password: 'testPassword123' });

      expect(response.status).toBe(200);
      expect(response.body.data).toHaveProperty('qrCode');
      expect(response.body.data).toHaveProperty('backupCodes');
      expect(response.body.data.backupCodes).toHaveLength(10);
    });

    it('should reject invalid password', async () => {
      const response = await request(app)
        .post('/api/auth/2fa/enable')
        .set('Authorization', `Bearer ${testUser.token}`)
        .send({ password: 'wrongPassword' });

      expect(response.status).toBe(401);
      expect(response.body.error).toBe('Invalid password');
    });
  });

  describe('POST /api/auth/login with 2FA', () => {
    beforeEach(async () => {
      await enableTwoFactorForUser(testUser);
    });

    it('should require 2FA code', async () => {
      const response = await request(app)
        .post('/api/auth/login')
        .send({
          email: testUser.email,
          password: 'testPassword123',
        });

      expect(response.status).toBe(200);
      expect(response.body.requiresTwoFactor).toBe(true);
      expect(response.body.token).toBeUndefined();
    });

    it('should login with valid 2FA code', async () => {
      const validCode = generateValidTOTP(testUser.secret);

      const response = await request(app)
        .post('/api/auth/login')
        .send({
          email: testUser.email,
          password: 'testPassword123',
          twoFactorCode: validCode,
        });

      expect(response.status).toBe(200);
      expect(response.body.token).toBeDefined();
      expect(response.body.requiresTwoFactor).toBeUndefined();
    });
  });
});
```

### 4.3 End-to-End Testing
```typescript
// tests/e2e/twoFactorAuth.spec.ts
import { test, expect } from '@playwright/test';

test.describe('Two-Factor Authentication', () => {
  test('should enable 2FA successfully', async ({ page }) => {
    // Login
    await page.goto('/login');
    await page.fill('[data-testid="email"]', 'test@example.com');
    await page.fill('[data-testid="password"]', 'password123');
    await page.click('[data-testid="login-button"]');

    // Navigate to security settings
    await page.goto('/settings/security');
    await page.click('[data-testid="enable-2fa"]');

    // Confirm password
    await page.fill('[data-testid="confirm-password"]', 'password123');
    await page.click('[data-testid="confirm-button"]');

    // Verify QR code is displayed
    await expect(page.locator('[data-testid="qr-code"]')).toBeVisible();

    // Verify backup codes are displayed
    const backupCodes = await page.locator('[data-testid="backup-code"]').count();
    expect(backupCodes).toBe(10);

    // Enter verification code (mock for testing)
    await page.fill('[data-testid="verification-code"]', '123456');
    await page.click('[data-testid="verify-button"]');

    // Verify success message
    await expect(page.locator('[data-testid="success-message"]')).toContainText(
      '2FA enabled successfully'
    );
  });

  test('should login with 2FA', async ({ page }) => {
    // Initial login
    await page.goto('/login');
    await page.fill('[data-testid="email"]', '2fa@example.com');
    await page.fill('[data-testid="password"]', 'password123');
    await page.click('[data-testid="login-button"]');

    // Should show 2FA input
    await expect(page.locator('[data-testid="2fa-input"]')).toBeVisible();

    // Enter 2FA code
    await page.fill('[data-testid="2fa-input"]', '123456');
    await page.click('[data-testid="verify-button"]');

    // Should redirect to dashboard
    await expect(page).toHaveURL('/dashboard');
  });
});
```

### 4.4 Performance Testing
```javascript
// tests/performance/auth.js
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  stages: [
    { duration: '2m', target: 100 }, // Ramp up
    { duration: '5m', target: 100 }, // Stay at 100 users
    { duration: '2m', target: 0 },   // Ramp down
  ],
  thresholds: {
    http_req_duration: ['p(95)<500'], // 95% of requests under 500ms
    http_req_failed: ['rate<0.01'],   // Error rate under 1%
  },
};

export default function () {
  // Test login with 2FA
  const loginRes = http.post(
    'https://api.skillforge.io/auth/login',
    JSON.stringify({
      email: 'test@example.com',
      password: 'password123',
      twoFactorCode: '123456',
    }),
    { headers: { 'Content-Type': 'application/json' } }
  );

  check(loginRes, {
    'login successful': (r) => r.status === 200,
    'token received': (r) => r.json('token') !== undefined,
  });

  sleep(1);
}
```

## Phase 5: Code Review (Day 9-10)

### 5.1 Pre-Review Checklist
```markdown
## Code Review Checklist

### Self-Review
- [ ] Code compiles without warnings
- [ ] All tests pass locally
- [ ] Code follows style guidelines
- [ ] No console.logs or debug code
- [ ] Documentation updated
- [ ] Database migrations tested
- [ ] API documentation updated
- [ ] Security considerations addressed

### Functionality
- [ ] Feature works as expected
- [ ] Edge cases handled
- [ ] Error messages are user-friendly
- [ ] Performance acceptable
- [ ] Backward compatibility maintained

### Code Quality
- [ ] DRY principle followed
- [ ] SOLID principles applied
- [ ] No code duplication
- [ ] Proper error handling
- [ ] Appropriate logging added
```

### 5.2 Pull Request Template
```markdown
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

## Changes Made
- Added 2FA service implementation
- Updated authentication flow
- Added database migrations
- Created UI components for 2FA setup

## Testing
- [ ] Unit tests added/updated
- [ ] Integration tests added/updated
- [ ] E2E tests added/updated
- [ ] Manual testing completed

## Screenshots
[Add screenshots if UI changes]

## Checklist
- [ ] My code follows the style guidelines
- [ ] I have performed a self-review
- [ ] I have commented my code where necessary
- [ ] I have updated the documentation
- [ ] My changes generate no new warnings
- [ ] I have added tests that prove my fix/feature works
- [ ] New and existing unit tests pass locally
- [ ] Any dependent changes have been merged

## Related Issues
Closes #123
```

### 5.3 Review Process
```yaml
Review Stages:
  1. Automated Checks:
    - CI/CD pipeline passes
    - Code coverage meets threshold
    - Linting passes
    - Security scan passes

  2. Peer Review:
    - Assigned to 2 reviewers
    - Architecture review if needed
    - Security review if sensitive

  3. Review Feedback:
    - Comments addressed
    - Discussions resolved
    - Re-review if significant changes

  4. Approval:
    - Minimum 2 approvals required
    - No unresolved comments
    - All checks passing
```

## Phase 6: Deployment (Day 10-11)

### 6.1 Staging Deployment
```bash
# Deploy to staging
git checkout develop
git merge feature/SF-123-two-factor-auth
git push origin develop

# Automated deployment triggered
# Monitor deployment
kubectl logs -f deployment/skillforge-staging -n staging

# Run smoke tests
npm run test:staging

# Verify functionality
curl https://staging.skillforge.io/health
```

### 6.2 Production Deployment
```yaml
# deployment/production.yaml
Deployment Checklist:
  - [ ] Staging tests passed
  - [ ] Performance benchmarks met
  - [ ] Security scan completed
  - [ ] Database migrations reviewed
  - [ ] Rollback plan prepared
  - [ ] Monitoring alerts configured
  - [ ] Documentation published
  - [ ] Customer communication sent

Deployment Steps:
  1. Create release branch
  2. Tag release version
  3. Deploy to canary (5% traffic)
  4. Monitor metrics for 30 minutes
  5. Deploy to 25% traffic
  6. Monitor for 1 hour
  7. Deploy to 100% traffic
  8. Post-deployment verification
```

### 6.3 Rollback Plan
```bash
#!/bin/bash
# rollback.sh

PREVIOUS_VERSION=$1

echo "Rolling back to version: $PREVIOUS_VERSION"

# Rollback Kubernetes deployment
kubectl set image deployment/skillforge-app \
  app=skillforge/app:$PREVIOUS_VERSION \
  -n production

# Wait for rollout
kubectl rollout status deployment/skillforge-app -n production

# Rollback database if needed
npm run migrate:rollback

# Clear cache
redis-cli FLUSHALL

# Verify rollback
./scripts/health-check.sh

echo "Rollback completed"
```

## Phase 7: Monitoring & Optimization (Ongoing)

### 7.1 Monitoring Setup
```typescript
// monitoring/metrics.ts
export const twoFactorMetrics = {
  // Track 2FA adoption
  twoFactorEnabled: new Counter({
    name: 'two_factor_enabled_total',
    help: 'Total number of users who enabled 2FA',
  }),

  // Track 2FA usage
  twoFactorLogins: new Counter({
    name: 'two_factor_login_attempts',
    help: 'Number of login attempts with 2FA',
    labelNames: ['status'], // success, failure
  }),

  // Track backup code usage
  backupCodeUsage: new Counter({
    name: 'backup_code_usage_total',
    help: 'Number of times backup codes were used',
  }),

  // Performance metrics
  twoFactorVerificationTime: new Histogram({
    name: 'two_factor_verification_duration_seconds',
    help: 'Time taken to verify 2FA code',
    buckets: [0.1, 0.5, 1, 2, 5],
  }),
};
```

### 7.2 Feature Flags
```typescript
// featureFlags.ts
export const features = {
  twoFactorAuth: {
    enabled: process.env.FEATURE_2FA_ENABLED === 'true',
    rolloutPercentage: parseInt(process.env.FEATURE_2FA_ROLLOUT || '100'),
    
    isEnabledForUser: (userId: string): boolean => {
      if (!features.twoFactorAuth.enabled) return false;
      
      // Gradual rollout based on user ID hash
      const hash = createHash('md5').update(userId).digest('hex');
      const bucket = parseInt(hash.substring(0, 8), 16) % 100;
      
      return bucket < features.twoFactorAuth.rolloutPercentage;
    },
  },
};
```

## Continuous Improvement

### Feedback Collection
```yaml
Feedback Channels:
  - User surveys
  - Support tickets
  - Analytics data
  - Performance metrics
  - Error tracking

Iteration Process:
  - Weekly metrics review
  - Monthly feature retrospective
  - Quarterly roadmap adjustment
```

### Documentation Updates
```markdown
Documentation to Update:
- [ ] API documentation
- [ ] User guides
- [ ] Admin documentation
- [ ] Security documentation
- [ ] Troubleshooting guides
- [ ] Release notes
```

## Best Practices Summary

### Do's
- ✅ Follow TDD approach
- ✅ Write comprehensive tests
- ✅ Document all decisions
- ✅ Implement proper error handling
- ✅ Use feature flags for rollout
- ✅ Monitor performance impact
- ✅ Conduct security review
- ✅ Plan rollback strategy

### Don'ts
- ❌ Skip code reviews
- ❌ Deploy without testing
- ❌ Ignore performance impact
- ❌ Hardcode secrets
- ❌ Skip documentation
- ❌ Ignore backward compatibility
- ❌ Deploy on Fridays
- ❌ Skip monitoring setup