# SQA Automation Backend - Comprehensive Workflow Guide

## System Overview
This is a comprehensive test automation platform backend that manages organizations, projects, test cases, test suites, and their execution with notification capabilities.

## Architecture Layers

### 1. **Entry Points**
- **Client Applications**: Web/mobile frontends, API consumers
- **Cron Scheduler**: Automated task execution
- **Authentication Layer**: Dual authentication (user-based and API key-based)

### 2. **Authentication & Authorization Flow**

#### User Authentication Flow:
```
Client Request → auth.js → User Verification → Role-based Access Control → API Routes
```

#### API Key Authentication Flow:
```
External API Call → apiKeyAuth.js → API Key Validation → Direct Access to Web Services
```

### 3. **Core Business Modules**

#### **Organisation Management**
- **Purpose**: Multi-tenant organization structure
- **Flow**: Organisation → Projects → Test Suites → Test Cases
- **Features**: Organization-level settings, user management, project isolation

#### **Project Management**
- **Purpose**: Container for test automation projects
- **Components**: 
  - Project basic info and metadata
  - Project-specific settings and configurations
  - User access control at project level

#### **Test Case Management**
- **Purpose**: Individual test case definition and management
- **Features**: Test step definitions, expected results, test data management
- **Integration**: Links with vault for sensitive data storage

#### **Test Suite Management**
- **Purpose**: Grouping and organizing test cases
- **Features**: Suite-level configuration, batch execution settings
- **Execution**: Triggers execution of multiple test cases

#### **Execution Engine**
- **Purpose**: Core test execution orchestration
- **Components**:
  - **Execution Module**: Real-time test execution
  - **Execution Request**: Queue and manage execution requests
  - **Execution History**: Track and store execution results
- **Flow**: Request → Queue → Execute → Store Results → Notify

#### **Vault System**
- **Purpose**: Secure storage for sensitive test data
- **Features**: Encrypted storage, access control, data mapping
- **Integration**: Connected to test cases via connector_vault_map

### 4. **Supporting Systems**

#### **Notification System**
- **Components**:
  - **Notification Module**: Core notification logic
  - **Notification Types**: Email, SMS, webhook configurations
  - **Notification Audit**: Track delivery and status
- **Triggers**: Test completion, failures, scheduled reports

#### **User & Role Management**
- **User Module**: User profiles, authentication credentials
- **Role Module**: Permission-based access control
- **Auth Profile**: Extended user authentication data

#### **Report System**
- **Report Config**: Customizable report templates
- **Integration**: PDF generation, email delivery, S3 storage

### 5. **Background Processing**

#### **Cron Jobs (SQACronJobs.js)**
- Scheduled test executions
- Cleanup operations
- Report generation
- System maintenance tasks

#### **Job Tasks (jobTasks.js)**
- Queue management
- Batch processing
- Resource allocation

#### **SQA Alerts (sqaAlerts.js)**
- Real-time alerting
- Failure notifications
- System health monitoring

### 6. **Utility Services**

#### **Core Utilities**:
- **Mailer**: Email service integration
- **PDF Generator**: Report and document generation
- **S3 Uploader**: File storage and management
- **Logger**: Comprehensive logging system
- **Token Helper**: JWT and session management
- **Password Helper**: Encryption and security
- **Date Utils**: Date/time operations
- **File Helper**: File operations and validation
- **Notification Helper**: Notification formatting and delivery
- **Report Helper**: Report data aggregation and formatting

## Data Flow Patterns

### 1. **Test Execution Workflow**
```
User/Scheduler → Execution Request → Queue → 
Execution Engine → Test Case Retrieval → 
Vault Data Access → Test Execution → 
Result Storage → Notification Trigger → 
Report Generation
```

### 2. **User Management Workflow**
```
Registration → Authentication → Role Assignment → 
Organization Mapping → Project Access → 
Permission Validation → Resource Access
```

### 3. **Project Setup Workflow**
```
Organization Selection → Project Creation → 
Settings Configuration → User Assignment → 
Test Case Import/Creation → Test Suite Organization → 
Vault Configuration → Execution Setup
```

### 4. **Notification Workflow**
```
Event Trigger → Notification Module → 
Type Determination → Template Processing → 
Delivery Attempt → Audit Logging → 
Retry Logic (if failed)
```

## API Structure

### **Route Categories**:
- **connector.routes.js**: External system integrations
- **execution.routes.js**: Test execution management
- **organisation.routes.js**: Organization CRUD operations
- **project.routes.js**: Project management
- **test_case.routes.js**: Individual test case operations
- **test_suite.routes.js**: Test suite management
- **user.routes.js**: User account management
- **vault.routes.js**: Secure data management
- **notification.routes.js**: Notification configuration

### **Web Services Layer**:
Provides additional business logic and external API endpoints for:
- Connector management
- Execution orchestration
- Organization operations
- Test case/suite operations
- Vault operations

## Database Design Patterns

### **Module Structure**:
Each module follows the repository pattern:
- **Controllers**: Handle HTTP requests and responses
- **Models**: Define data structures and validation
- **Repositories**: Database access layer and queries

### **Key Entities**:
- Users and authentication data
- Organizations and projects
- Test cases and test suites
- Execution data and history
- Vault and secure storage
- Notifications and audit trails
- System configuration and settings

## Security Considerations

### **Authentication Layers**:
- User session-based authentication
- API key authentication for external services
- Role-based access control
- Organization-level data isolation

### **Data Protection**:
- Vault system for sensitive data
- Password encryption utilities
- Secure token management
- Audit logging for sensitive operations

## Scalability Features

### **Background Processing**:
- Cron-based scheduling
- Queue management for executions
- Asynchronous notification delivery

### **External Integrations**:
- S3 for file storage scalability
- Email service integration
- PDF generation services
- Logging infrastructure

## Monitoring & Maintenance

### **System Health**:
- Comprehensive logging system
- Alert mechanisms
- Execution history tracking
- Notification audit trails

### **Data Management**:
- Report generation and archival
- File management utilities
- Database maintenance tasks
- Cleanup operations

This architecture provides a robust, scalable test automation platform with comprehensive user management, secure data handling, and extensive notification capabilities.