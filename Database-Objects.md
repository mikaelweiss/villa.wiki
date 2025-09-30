# Database Objects

## Overview
Villa is a web application for apartment property managers to track and manage damage reports from tenants, providing an improved experience for both managers and tenants.

## Core Entities

### User
- **id**: Unique identifier
- **email**: User's email address
- **password**: Hashed password
- **firstName**: User's first name
- **lastName**: User's last name
- **role**: Enum ('tenant', 'manager')
- **organizationId**: Foreign key to Organization (nullable - only for managers)
- **createdAt**: Timestamp of user creation
- **updatedAt**: Timestamp of last update

### Organization
- **id**: Unique identifier
- **name**: Organization name
- **createdAt**: Timestamp of creation
- **updatedAt**: Timestamp of last update

### Building
- **id**: Unique identifier
- **name**: Building name
- **address**: Building address
- **organizationId**: Foreign key to Organization
- **createdAt**: Timestamp of creation
- **updatedAt**: Timestamp of last update

### Unit
- **id**: Unique identifier
- **unitNumber**: Unit/apartment number
- **buildingId**: Foreign key to Building
- **createdAt**: Timestamp of creation
- **updatedAt**: Timestamp of last update

### UnitTenant
Junction table for tracking multiple tenants per unit and historical data.

- **userId**: Foreign key to User (tenant)
- **unitId**: Foreign key to Unit
- **moveInDate**: Date tenant moved in
- **moveOutDate**: Date tenant moved out (nullable - for tracking when tenant moves out)
- **isActive**: Boolean - to easily query current tenants

**Composite Primary Key**: (userId, unitId, moveInDate)

### Issue
Represents a damage report submitted by a tenant.

- **id**: Unique identifier
- **unitId**: Foreign key to Unit
- **submitterId**: Foreign key to User (the tenant who submitted)
- **title**: Brief title of the issue
- **description**: Detailed description
- **location**: Location within unit (string)
- **item**: What item has the issue (string)
- **severity**: Enum ('low', 'normal', 'high'), default: 'normal'
- **status**: Enum ('submitted', 'under_review', 'assigned', 'resolved', 'closed')
- **submittedAt**: Timestamp of submission
- **updatedAt**: Timestamp of last update
- **resolvedAt**: Timestamp when marked resolved (nullable)
- **closedAt**: Timestamp when closed (nullable)

**Issue Lifecycle**: Tenant submits → Manager reviews → Assigned to maintenance → Resolved → Closed

### Comment
Allows tenants and managers to add updates/comments to issues after submission.

- **id**: Unique identifier
- **issueId**: Foreign key to Issue
- **userId**: Foreign key to User (author - can be tenant or manager)
- **content**: Comment text
- **createdAt**: Timestamp of comment creation

### Picture
Stores images attached to damage reports.

- **id**: Unique identifier
- **issueId**: Foreign key to Issue
- **url**: URL or file path to the image
- **uploadedAt**: Timestamp of upload

## Relationships

- **Organization** has many **Buildings** (1:N)
- **Building** has many **Units** (1:N)
- **Unit** has many **Tenants** through **UnitTenant** (M:N)
- **User** (manager) belongs to one **Organization** (N:1)
- **Unit** has many **Issues** (1:N)
- **Issue** belongs to one **User** (submitter) (N:1)
- **Issue** has many **Comments** (1:N)
- **Issue** has many **Pictures** (1:N)
- **Comment** belongs to one **User** (author) (N:1)

## Key Features

- Managers can oversee multiple buildings within their organization
- Units support multiple tenants (roommates)
- Historical data is preserved (closed tickets, past tenants)
- Tenants can view status of their reports and add comments
- No financial tracking, damage responsibility attribution, or in-app messaging in initial version