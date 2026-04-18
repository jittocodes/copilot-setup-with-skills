---
name: "api-design-reviewer"
description: "API Design Reviewer. REST conventions. Best practices. Breaking changes."
---

# API Design Reviewer

## Overview
Comprehensive analysis. Review API designs. Focus REST conventions, best practices, standards. Consistent, maintainable APIs.

## Capabilities
1. **Linting**: Resource naming (kebab-case), fields (camelCase). HTTP methods (GET, POST, PUT, PATCH, DELETE). URL structure consistency. Status code compliance. Error formats. Documentation coverage.
2. **Breaking Detection**: Removed/deprecated endpoints. Response shape changes. Field removal/rename. Type modification. Required field additions.
3. **Scoring**: Consistency (30%). Documentation (20%). Security (20%). Usability (15%). Performance (15%).

## REST Design
- **Resources**: `/api/v1/users`, `/api/v1/user-profiles`.
- **Nesting**: `/api/v1/users/123/orders`.
- **Filtering**: `/api/v1/users?status=active`.
- **Pagination**: Offset-based, Cursor-based, Page-based.
- **Error Response**: Standard error structure with code, message, details, requestId, timestamp.
- **Authentication**: Bearer Token, API Key, OAuth 2.0.
- **Rate Limiting**: `X-RateLimit-Limit`, `X-RateLimit-Remaining`.

## Manual Review Protocols
1. **API Design Linter (Manual)**:
   - **Naming**: kebab-case resources, camelCase fields.
   - **REST methods**: GET/POST/PUT/PATCH/DELETE usage check.
   - **Status codes**: 400, 401, 403, 404, 422, 500 compliance.
   - **Docs**: OpenAPI/Swagger completeness check.
2. **Breaking Detection (Manual)**:
   - Compare current vs previous spec.
   - **Detect**: Removed endpoints, renamed fields, changed types, new required fields.
   - **Impact**: Change requiring client-side update = BREAKING.
3. **Scorecard (Manual)**:
   - Grade A-F. Base on: Consistency (30%), Docs (20%), Security (20%), Usability (15%), Performance (15%).

## Backward Compatibility
- **Safe**: Add optional field, add response field, add endpoint, make required optional.
- **Breaking**: Remove response field, make optional required, change field type, remove endpoint, change URL structure, modify error format.

## OpenAPI/Swagger
- **Required**: Title, description, version. Servers base URLs. Path definitions. Parameter definitions. Schema definitions. Security definitions.
