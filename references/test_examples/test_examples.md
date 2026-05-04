# Test Example Extraction Report

**Total Examples**: 27  
**High Value Examples** (confidence > 0.7): 0  
**Average Complexity**: 0.10  

## Examples by Category

- **instantiation**: 27

## Examples by Language

- **JavaScript**: 27

## Extracted Examples

### should get category spending breakdown successfully

**Category**: instantiation  
**Description**: Test: should get category spending breakdown successfully  
**Confidence**: 0.60  

```javascript
const now = new Date()
```

*Source: /app/data/所有对话/主对话/FinCopilot/backend/tests/tests/integration/analyticsUtils.test.js:124*

### should get category spending breakdown successfully

**Category**: instantiation  
**Description**: Test: should get category spending breakdown successfully  
**Confidence**: 0.60  

```javascript
const startDate = new Date(now.getFullYear()
```

*Source: /app/data/所有对话/主对话/FinCopilot/backend/tests/tests/integration/analyticsUtils.test.js:125*

### T

**Category**: instantiation  
**Description**: Test: T  
**Confidence**: 0.60  

```javascript
const endDate = new Date(now.getFullYear()
```

*Source: /app/data/所有对话/主对话/FinCopilot/backend/tests/tests/integration/analyticsUtils.test.js:126*

### should filter by account ID

**Category**: instantiation  
**Description**: Test: should filter by account ID  
**Confidence**: 0.60  

```javascript
const now = new Date()
```

*Source: /app/data/所有对话/主对话/FinCopilot/backend/tests/tests/integration/analyticsUtils.test.js:156*

### should filter by account ID

**Category**: instantiation  
**Description**: Test: should filter by account ID  
**Confidence**: 0.60  

```javascript
const startDate = new Date(now.getFullYear()
```

*Source: /app/data/所有对话/主对话/FinCopilot/backend/tests/tests/integration/analyticsUtils.test.js:157*

### T

**Category**: instantiation  
**Description**: Test: T  
**Confidence**: 0.60  

```javascript
const endDate = new Date(now.getFullYear()
```

*Source: /app/data/所有对话/主对话/FinCopilot/backend/tests/tests/integration/analyticsUtils.test.js:158*

### should get monthly report successfully

**Category**: instantiation  
**Description**: Test: should get monthly report successfully  
**Confidence**: 0.60  

```javascript
const now = new Date()
```

*Source: /app/data/所有对话/主对话/FinCopilot/backend/tests/tests/integration/analyticsUtils.test.js:200*

### should filter by account ID

**Category**: instantiation  
**Description**: Test: should filter by account ID  
**Confidence**: 0.60  

```javascript
const now = new Date()
```

*Source: /app/data/所有对话/主对话/FinCopilot/backend/tests/tests/integration/analyticsUtils.test.js:232*

### should respect custom date range

**Category**: instantiation  
**Description**: Test: should respect custom date range  
**Confidence**: 0.60  

```javascript
const now = new Date()
```

*Source: /app/data/所有对话/主对话/FinCopilot/backend/tests/tests/integration/analyticsUtils.test.js:341*

### should respect custom date range

**Category**: instantiation  
**Description**: Test: should respect custom date range  
**Confidence**: 0.60  

```javascript
const startDate = new Date(now.getFullYear()
```

*Source: /app/data/所有对话/主对话/FinCopilot/backend/tests/tests/integration/analyticsUtils.test.js:342*

### should handle date range validation

**Category**: instantiation  
**Description**: Test: should handle date range validation  
**Confidence**: 0.60  

```javascript
const startDate = new Date('2026-01-01')
```

*Source: /app/data/所有对话/主对话/FinCopilot/backend/tests/tests/unit/analyticsUtilsUnit.test.js:94*

### should handle date range validation

**Category**: instantiation  
**Description**: Test: should handle date range validation  
**Confidence**: 0.60  

```javascript
const endDate = new Date('2026-01-31')
```

*Source: /app/data/所有对话/主对话/FinCopilot/backend/tests/tests/unit/analyticsUtilsUnit.test.js:95*

### should detect invalid date range

**Category**: instantiation  
**Description**: Test: should detect invalid date range  
**Confidence**: 0.60  

```javascript
const startDate = new Date('2026-12-31')
```

*Source: /app/data/所有对话/主对话/FinCopilot/backend/tests/tests/unit/analyticsUtilsUnit.test.js:101*

### should detect invalid date range

**Category**: instantiation  
**Description**: Test: should detect invalid date range  
**Confidence**: 0.60  

```javascript
const endDate = new Date('2026-01-01')
```

*Source: /app/data/所有对话/主对话/FinCopilot/backend/tests/tests/unit/analyticsUtilsUnit.test.js:102*

### should create AppError with all properties

**Category**: instantiation  
**Description**: Test: should create AppError with all properties  
**Confidence**: 0.60  

```javascript
const error = new AppError('Test error', 500, 'TEST_ERROR', { detail: 'test' })
```

*Source: /app/data/所有对话/主对话/FinCopilot/backend/tests/tests/unit/customErrors.test.js:16*

### should have default errorCode

**Category**: instantiation  
**Description**: Test: should have default errorCode  
**Confidence**: 0.60  

```javascript
const error = new AppError('Test', 400)
```

*Source: /app/data/所有对话/主对话/FinCopilot/backend/tests/tests/unit/customErrors.test.js:28*

### should capture stack trace

**Category**: instantiation  
**Description**: Test: should capture stack trace  
**Confidence**: 0.60  

```javascript
const error = new AppError('Test', 500)
```

*Source: /app/data/所有对话/主对话/FinCopilot/backend/tests/tests/unit/customErrors.test.js:33*

### should create ValidationError with correct properties

**Category**: instantiation  
**Description**: Test: should create ValidationError with correct properties  
**Confidence**: 0.60  

```javascript
const error = new ValidationError('Invalid input', { field: 'email' })
```

*Source: /app/data/所有对话/主对话/FinCopilot/backend/tests/tests/unit/customErrors.test.js:41*

### should work without details

**Category**: instantiation  
**Description**: Test: should work without details  
**Confidence**: 0.60  

```javascript
const error = new ValidationError('Invalid data')
```

*Source: /app/data/所有对话/主对话/FinCopilot/backend/tests/tests/unit/customErrors.test.js:52*

### should create DatabaseError with correct properties

**Category**: instantiation  
**Description**: Test: should create DatabaseError with correct properties  
**Confidence**: 0.60  

```javascript
const error = new DatabaseError('Connection failed')
```

*Source: /app/data/所有对话/主对话/FinCopilot/backend/tests/tests/unit/customErrors.test.js:60*

### should create AuthenticationError with correct properties

**Category**: instantiation  
**Description**: Test: should create AuthenticationError with correct properties  
**Confidence**: 0.60  

```javascript
const error = new AuthenticationError('Invalid token')
```

*Source: /app/data/所有对话/主对话/FinCopilot/backend/tests/tests/unit/customErrors.test.js:72*

### should create AuthorizationError with correct properties

**Category**: instantiation  
**Description**: Test: should create AuthorizationError with correct properties  
**Confidence**: 0.60  

```javascript
const error = new AuthorizationError('Access denied')
```

*Source: /app/data/所有对话/主对话/FinCopilot/backend/tests/tests/unit/customErrors.test.js:84*

### should create NotFoundError with correct properties

**Category**: instantiation  
**Description**: Test: should create NotFoundError with correct properties  
**Confidence**: 0.60  

```javascript
const error = new NotFoundError('User not found')
```

*Source: /app/data/所有对话/主对话/FinCopilot/backend/tests/tests/unit/customErrors.test.js:96*

### should create ConflictError with correct properties

**Category**: instantiation  
**Description**: Test: should create ConflictError with correct properties  
**Confidence**: 0.60  

```javascript
const error = new ConflictError('Email already exists')
```

*Source: /app/data/所有对话/主对话/FinCopilot/backend/tests/tests/unit/customErrors.test.js:108*

### should accept Date objects

**Category**: instantiation  
**Description**: Test: should accept Date objects  
**Confidence**: 0.60  

```javascript
const start = new Date('2026-01-01')
```

*Source: /app/data/所有对话/主对话/FinCopilot/backend/tests/tests/unit/dateHelper.test.js:120*

### should accept Date objects

**Category**: instantiation  
**Description**: Test: should accept Date objects  
**Confidence**: 0.60  

```javascript
const end = new Date('2026-01-31')
```

*Source: /app/data/所有对话/主对话/FinCopilot/backend/tests/tests/unit/dateHelper.test.js:121*

### should validate Date object

**Category**: instantiation  
**Description**: Test: should validate Date object  
**Confidence**: 0.60  

```javascript
const date = new Date('2026-01-01')
```

*Source: /app/data/所有对话/主对话/FinCopilot/backend/tests/tests/unit/dateHelper.test.js:130*

