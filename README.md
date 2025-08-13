# Backbase v7 to v18 Migration Guide - General Instructions

## 📋 Tổng quan

Tài liệu này tổng hợp hướng dẫn migration từ Backbase v7 sang v18 dựa trên kinh nghiệm thực tế từ việc migrate module `cards`. Hướng dẫn này có thể được sử dụng cho việc migration các module khác với các điều chỉnh cụ thể theo từng module (cấu trúc theo module đang thực hiện, cũng như tách nhỏ các batch theo nhóm service)

**🔧 Cách customize prompt tổng quan**:
- Cho AI input file step.md đang thực hiện và folder project cụ thể cần migrate để AI hỗ trợ cập nhật lại context thông tin tương ứng.

## 🎯 Mục tiêu Migration

- **Architectural Change**: Từ multi-service architecture (v7) sang unified service architecture (v18)
- **Technology Upgrade**: Java 21, Spring Boot 3.x, Jakarta EE, OpenAPI 3.0
- **Code Structure**: Consolidate presentation, persistence, integration services vào một service duy nhất
- **Dependency Injection**: Từ client injection sang direct service injection

---

## 📝 14-Step Migration Process

### Step 1: Create Skeleton Structure
**🎯 Mục đích**: Tạo cấu trúc thư mục rỗng theo chuẩn Backbase v18

**📋 Công việc cần làm**:
- Tạo folder structure mới: `{module-name}-v18/`
- Tạo 2 module chính: `{module-name}-service/` và `{module-name}-spec/`
- Thiết lập package structure trong service: `presentation/`, `persistence/`, `integration/`
- Tạo placeholder files (pom.xml, application.yml, etc.)

**🔧 Cách customize prompt**: Step1.md
```markdown
- Thay `cards` bằng tên module của bạn
- Cập nhật package structure: com.tpb.hydro.dbs.{module-name}
- Điều chỉnh folder structure dựa trên services hiện có trong v7
```

**⚠️ Lưu ý**:
- KHÔNG copy bất kỳ source code nào ở step này
- Chỉ tạo thư mục và placeholder files
- Log kết quả vào `skeleton.md`

---

### Step 2: Migrate Presentation Specification (RAML → OpenAPI)
**🎯 Mục đích**: Convert RAML specs sang OpenAPI 3.0 format

**📋 Công việc cần làm**:
- Convert `api.raml` → `client-api-v1.0.0.yaml`
- Migrate schemas từ `.json` files
- Rename schema files theo naming convention
- Move examples và lib folders
- Thêm tags và hashtags cho endpoints

**🔧 Cách customize prompt**: Step2.md
```markdown
- Sử dụng AI support với input là Step2.md và thư mục project thực tế -> Thay endpoint paths (`/branches` → `/{your-endpoints}`)
- Cập nhật schema folder names (`branch/` → `{your-domain}/`)
- Điều chỉnh file naming convention cho schema files
- Cập nhật tags và descriptions theo business domain
- Verify thông tin chính xác, điều chỉnh nếu cần.
```

**📝 Outputs cần có**: `spec-migration-log.md`

---

### Step 3: Migrate Presentation Service
**🎯 Mục đích**: Di chuyển REST controllers và business services

**📋 Công việc cần làm**:
- Update package declarations: `api` → `presentation.controller`
- Refactor controllers sử dụng `ResponseEntity`
- Migrate service interfaces và implementations
- Update exception handling

**🔧 Cách customize prompt**:
```markdown
- Thay class names (`BranchesApiImpl` → `{YourModule}ApiImpl`)
- Cập nhật service interface names
- Điều chỉnh exception class names
- Update method signatures theo OpenAPI generated interfaces
```

**📝 Outputs cần có**: `presentation-service-log.md`

---

### Step 4: Migrate Persistence Service
**🎯 Mục đích**: Di chuyển JPA entities, repositories và persistence services

**📋 Công việc cần làm**:
- Migrate JPA entities với Lombok và audit fields
- Update repository interfaces extend Spring Data JPA
- Migrate service layer với minimal enhancements
- Update package declarations

**🔧 Cách customize prompt**:
```markdown
- Thay entity class names (`Branch` → `{YourEntity}`)
- Cập nhật repository interfaces
- Điều chỉnh service method signatures
- Update JPA mappings theo database schema
```

**⚠️ Rules**:
- ❌ KHÔNG thêm validation annotations tự động
- ❌ KHÔNG thêm custom repository methods
- ❌ KHÔNG enhance business logic
- ✅ CHỈ migrate package và thêm Lombok + audit

**📝 Outputs cần có**: `log-persistence-service.md`

---

### Step 5: Migrate Integration Service
**🎯 Mục đích**: Di chuyển Camel listeners và integration services

**📋 Công việc cần làm**:
- Migrate Camel listeners từ `camel/listener/` → `integration/listener/`
- Update integration services
- Move utility classes sang `common/util/`
- Update package declarations

**🔧 Cách customize prompt**:
```markdown
- Thay listener class names (`CardLimitRequestListenerImpl` → `{YourIntegration}ListenerImpl`)
- Cập nhật Camel route configurations
- Điều chỉnh integration service interfaces
- Update utility class dependencies
```

**⚠️ Rules**:
- ❌ KHÔNG thêm circuit breaker patterns
- ❌ KHÔNG enhance error handling
- ❌ KHÔNG thêm async processing
- ✅ CHỈ migrate package và thêm Lombok basics

**📝 Outputs cần có**: `log-integration-service.md`

---

### Step 6: Migrate Integration Specification
**🎯 Mục đích**: Convert integration RAML specs sang OpenAPI format

**📋 Công việc cần làm**:
- Convert integration `api.raml` → `integration-api-v1.0.0.yaml`
- Migrate integration schemas
- Update error handling definitions
- Add appropriate tags cho integration endpoints

**🔧 Cách customize prompt**:
```markdown
- Thay integration endpoint paths (`/card-limit` → `/{your-integration-paths}`)
- Cập nhật integration schema names
- Điều chỉnh error handling traits
- Update integration descriptions và tags
```

**📝 Outputs cần có**: Update `spec-migration-log.md`

---

### Step 7: Refactor Cross-Layer Dependencies
**🎯 Mục đích**: Chuyển từ client injection sang direct service injection

**📋 Công việc cần làm**:
- Remove client dependencies từ POM
- Update service injections: Client → Direct Service
- Remove `InternalRequest` wrapper calls
- Update packaging từ WAR → JAR
- Update parent POM từ v7 → v18

**🔧 Cách customize prompt**:
```markdown
- Thay client class names (`PersistenceCardsBranchesClient` → `{YourModule}Client`)
- Cập nhật service injection names
- Điều chỉnh POM dependencies theo module
- Update application configuration
```

**⚠️ Yêu cầu CONFIRM**: Bước này thay đổi architecture cơ bản, cần confirm trước khi execute

**📝 Outputs cần có**: `presentation-service-migration-log.md`

---

### Step 8: Java 21 Compatibility (javax → jakarta)
**🎯 Mục đích**: Update imports cho Java 21 compatibility

**📋 Công việc cần làm**:
- Replace `javax.*` imports với `jakarta.*`
- Update persistence annotations
- Update servlet imports
- Update validation annotations

**🔧 Cách customize prompt**:
```markdown
- Không cần customize, pattern matching tự động
- Chỉ cần specify correct module path
```

**🔍 Common Mappings**:
- `javax.persistence.*` → `jakarta.persistence.*`
- `javax.servlet.*` → `jakarta.servlet.*`
- `javax.validation.*` → `jakarta.validation.*`

**📝 Outputs cần có**: Inline documentation trong step execution

---

### Step 9: Generate Schema Refactor Plan
**🎯 Mục đích**: Analyze và plan schema file reorganization

**📋 Công việc cần làm**:
- Scan `*-response-body.json` files
- Identify $ref patterns cần rename
- Generate refactor plan cho schema files
- Plan rename operations

**🔧 Cách customize prompt**:
```markdown
- Thay schema folder paths theo module
- Cập nhật naming conventions theo business domain
- Điều chỉnh property names theo module entities
```

**⚠️ Note**: Đây là planning step, chưa apply changes

**📝 Outputs cần có**: YAML format refactor plan

---

### Step 10: Extract Inline Objects to Separate Files
**🎯 Mục đích**: Modularize inline object definitions trong schemas

**📋 Công việc cần làm**:
- Identify inline `type: object` definitions
- Extract thành separate JSON files
- Update $ref references
- Generate creation plan

**🔧 Cách customize prompt**:
```markdown
- Thay schema paths theo module structure
- Cập nhật object naming theo business entities
- Điều chỉnh file naming conventions
```

**⚠️ Note**: Planning step, review before execution

**📝 Outputs cần có**: YAML format extraction plan -> Ví dụ output ra file step10a.md -> verify và AI thực hiện theo output.

---

### Step 11: Update OpenAPI operationId
**🎯 Mục đích**: Standardize operationId theo convention

**📋 Công việc cần làm**:
- Update operationId format: `{httpMethod}{PathInCamelCase}`
- Apply to all OpenAPI files
- Follow naming conventions

**🔧 Cách customize prompt**:
```markdown
- Apply to all OpenAPI files trong spec module
- Không cần customize pattern, chỉ specify file paths
```

**📝 Examples**:
- `POST /branches` → `postBranches`
- `GET /users/{userId}/orders` → `getUsersUserIdOrders`

**📝 Outputs cần có**: List of changes made

---

### Step 12: Refactor Builder Pattern (with{} → {})
**🎯 Mục đích**: Update builder method calls theo v18 conventions

**📋 Công việc cần làm**:
- Find `object.with{Name}(...)` patterns
- Replace với `object.{name}(...)`
- Apply to all Java files

**🔧 Cách customize prompt**:
```markdown
- Chỉ scan trong service module path
- Không cần customize pattern
```

**📝 Example**:
- `builder.withUserName(value)` → `builder.userName(value)`

**📝 Outputs cần có**: List of refactored calls

---

### Step 13: Update Import Package Structure
**🎯 Mục đích**: Update legacy imports theo v18 package structure

**📋 Công việc cần làm**:
- Update imports: `com.backbase.{layer}.cards.*` → `com.backbase.cards.{layer}.*`
- Distinguish API vs Model imports
- Apply package-base và api-version variables

**🔧 Cách customize prompt**:
```markdown
- Thay module name trong package paths (`cards` → `{your-module}`)
- Update package-base variable
- Điều chỉnh api-version nếu cần
```

**📝 Variables**:
```xml
<api-version>v1</api-version>
<package-base>com.backbase.{your-module}</package-base>
```

**📝 Outputs cần có**: List of import changes - Ví dụ output ra file step12a.md -> verify và AI thực hiện theo output.

---

### Step 14: Listener Refactoring Analysis
**🎯 Mục đích**: Analyze và document listener refactoring strategy

**📋 Công việc cần làm**:
- Find all listener classes
- Analyze dependencies và complexity
- Create refactoring roadmap
- Document step-by-step approach

**🔧 Cách customize prompt**:
```markdown
- Thay listener patterns theo module (`*Listener*.java`)
- Cập nhật business logic analysis theo domain
- Điều chỉnh complexity assessment
```

**📝 Outputs cần có**: `listener-refactoring-guide.md`

---

## 🔄 Execution Workflow

### Phase 1: Planning & Setup (Steps 1-2)
1. **Run Step 1**: Tạo skeleton structure
2. **Run Step 2**: Migrate presentation specs
3. **Review**: Kiểm tra structure và specs

### Phase 2: Service Migration (Steps 3-6)
1. **Run Step 3**: Migrate presentation service
2. **Run Step 4**: Migrate persistence service  
3. **Run Step 5**: Migrate integration service
4. **Run Step 6**: Migrate integration specs
5. **Review**: Test individual services

### Phase 3: Integration & Refactoring (Steps 7-8)
1. **Run Step 7**: **CONFIRM REQUIRED** - Refactor cross-layer dependencies
2. **Run Step 8**: Java 21 compatibility updates
3. **Review**: Test end-to-end functionality

### Phase 4: Schema & API Optimization (Steps 9-11)
1. **Run Step 9**: Generate schema refactor plan → **REVIEW OUTPUT**
2. **Apply** schema refactoring if approved
3. **Run Step 10**: Generate inline object extraction plan → **REVIEW OUTPUT**  
4. **Apply** extraction if approved
5. **Run Step 11**: Update operationId

### Phase 5: Code Quality & Final Cleanup (Steps 12-14)
1. **Run Step 12**: Refactor builder patterns
2. **Run Step 13**: Update import structures
3. **Run Step 14**: Analyze listener refactoring → **CREATE ROADMAP**
4. **Apply** listener refactoring systematically

---

## 📝 Prompt Customization Guidelines

### General Replacements Needed:
```markdown
1. Module Name: 
   - `cards` → `{your-module-name}`
   
2. Package Structure:
   - `com.tpb.hydro.dbs.cards` → `com.tpb.hydro.dbs.{your-module}`
   
3. Entity Names:
   - `Branch`, `BranchService` → `{YourEntity}`, `{YourEntity}Service`
   
4. API Endpoints:
   - `/branches` → `/{your-endpoints}`
   
5. Schema Folders:
   - `branch/` → `{your-domain}/`
   
6. Integration Endpoints:
   - `/card-limit` → `/{your-integration-paths}`
```

### Context Information to Provide:
```markdown
- Module source structure từ v7
- List of entities và business objects
- Integration endpoints và external systems
- Current API endpoints
- Database schema information (nếu có)
```

## ⚠️ Critical Notes

### Steps Requiring Human Review:
- **Step 7**: Architecture change - requires CONFIRM
- **Step 9**: Schema refactor plan - review before applying
- **Step 10**: Object extraction plan - review before applying  
- **Step 14**: Listener refactoring - manual implementation required

### Common Pitfalls:
1. **Don't enhance business logic** during migration
2. **Preserve existing functionality** - only change structure
3. **Test after each phase** - don't wait until the end
4. **Log all changes** - maintain detailed migration logs
5. **Review generated plans** before applying schema/structure changes

### Success Criteria:
- [ ] All services compile successfully
- [ ] API endpoints respond correctly
- [ ] Database operations work
- [ ] Integration points function
- [ ] No degradation in functionality
- [ ] Clean code structure following v18 patterns

---

## 📊 Migration Checklist

### Pre-Migration:
- [ ] Backup original v7 codebase
- [ ] Document current functionality
- [ ] Set up v18 development environment
- [ ] Review Backbase v18 documentation

### During Migration:
- [ ] Execute steps in order
- [ ] Review outputs after each step
- [ ] Test incrementally
- [ ] Maintain migration logs
- [ ] Handle conflicts promptly

### Post-Migration:
- [ ] Full regression testing
- [ ] Performance testing
- [ ] Documentation updates
- [ ] Code review
- [ ] Deployment verification

---

**💡 Tip**: Sử dụng tài liệu này như một checklist, customize các prompt theo module cụ thể, tách nhỏ, tăng size batch dần khi ổn định, và luôn review output trước khi apply changes quan trọng.
