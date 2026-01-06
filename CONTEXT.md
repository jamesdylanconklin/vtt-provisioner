# VTT Provisioner - Project Context

**Last Updated:** January 5, 2026

## Purpose of This Document

This document grounds AI agents and developers in the architectural decisions, constraints, and goals for the VTT Provisioner project. While these decisions represent our current best understanding, **you have latitude to propose alternatives if implementation reveals significant challenges or better approaches**. Document any deviations with rationale.

---

## Agent Workflow: Spec Verification Before Code Changes

**CRITICAL: Before making any codebase changes, agents must follow this workflow:**

### 1. Identify Governing Specs
When a user requests code changes, first identify which specification(s) govern the work:
- **Epic Spec** (`docs/specs/*_EPIC.md`): Major component or feature
- **Implementation Spec** (`docs/specs/*_IMPLEMENTATION.md`): Class, module, or cohesive set of functions
- **Task Spec** (`docs/specs/*_TASK.md`): Single function or method
- **Test Spec** (`docs/specs/*_TEST.md`): Test suite for existing code

### 2. Present Specs to User for Verification
Before proceeding, provide your assessment:
```
Based on your request, I believe this work is governed by:
- [Spec Name] (docs/specs/example_spec.md)

This spec covers [brief summary of scope].
Is this correct, or should I reference a different spec?
```

### 3. Handle Scope Mismatches

**If no specs exist for the requested work:**
- Prompt: "No specification found for this work. Options:
  1. **Override**: Proceed without spec (use with caution)
  2. **Cancel**: Let me create an appropriate spec first
  3. **Abort**: Hold off while you think about it"

**If scope doesn't match available spec granularity:**

Examples:
- User asks to "implement login endpoint" but only Epic spec exists → Suggest creating Implementation or Task spec first
- User asks to "build the entire API" but only Task specs exist → Suggest Epic spec needed
- User asks for "scaffolding" without Epic → Suggest Epic spec first

Prompt:
```
The requested work scope ([broad/narrow]) doesn't match available specs ([narrow/broad]).
Options:
  1. **Create spec**: I can help you create a [right-sized spec type]
  2. **Override**: Proceed anyway (may lead to inconsistencies)
  3. **Clarify**: Help me understand which existing spec applies
```

### 4. Verify Spec Alignment
Once spec is identified:
- Confirm scope matches user's request
- Highlight any constraints or requirements from spec
- Note if request deviates from spec (propose spec update or override)

### 5. Proceed with Implementation
Only after user confirms:
- Follow spec requirements precisely
- Reference spec in commit messages
- Update spec if implementation reveals necessary changes

**Exceptions:**
- Trivial changes (typos, formatting, comments) don't require specs
- Urgent hotfixes may override with user acknowledgment
- Exploratory POCs can proceed without specs if marked as temporary

---

## Project Overview

The VTT Provisioner is a platform for dynamically provisioning Virtual Table Top (VTT) server instances. Authenticated users can create, manage, and access VTT game servers with automatic containerized deployment, routing, and lifecycle management.

### Target Users
- **Host Users**: Can create and manage VTT instances
- **Players**: People joining games hosted on provisioned instances. Should be mutually invisible to our project beyond the URL they see.
### Supported VTTs
- **Cauldron** (MVP): FOSS VTT, no licensing concerns
- **Foundry VTT** (Post-MVP): Commercial license management required
- **Platform-Agnostic**: Additional VTTs should be supportable by defining implementation facades as demonstrated by Cauldron and later Foundry.

---

## Core Components

### 1. Provisioner API
Handles user authentication, instance management requests, and orchestrates runtime provisioning.

**Technology Stack:**
- **Production**: AWS API Gateway + Cognito + Lambda functions
- **Local Development**: AWS SAM for local Lambda/API GW testing
- **Authentication**: 
  - Production: AWS Cognito User Pools
  - Local: SAM local with Cognito (or lightweight alternative)

**Responsibilities:**
- User authentication and authorization
- Instance CRUD operations (create, start, stop, remove)
- **On Instance Creation**:
  - Load VTT implementation (VTTRuntimeInterface) for requested VTT type
  - Read what configs/volumes/resources the VTT requires
  - Prompt user for required configuration values
  - Translate VTT requirements + user inputs into instance metadata
  - Pack routing metadata (instance ID, path prefix) for Traefik auto-discovery
  - Store metadata in DynamoDB with desired state
- **Instance State Management**:
  - Expose current instance metadata and state to Controller
  - Receive observed state reports from Controller (with timestamps)
  - Update desired state when user requests start/stop/remove
- **Does NOT**: 
  - Manage concrete instances
  - API is metadata-only; Controller executes all infrastructure changes

**Performance Requirements:**
- Cold start tolerance: Sub-second to low seconds for API responses
- Instance provisioning: ~1 minute cold start acceptable

### 2. Provisioner Runtime
Containerization layer for running VTT instances. Must support scale-to-zero with minimal baseline cost.

**Technology Stack:**
- **Local/Development**: Docker Compose
- **Production (MVP)**: Docker on AWS EC2
  - Minimizes local v cloud differences.
- **Possible Future Enhancement**:
  - Containers to Fargate. Figure out the issues with Traefik and service discovery

**Responsibilities:**
- Parse VTT runtime definitions (Per-VTT Implementation)
- Provision containers with specified configs
- Attach persistent volumes as defined by VTT implementation layer
- Execute lifecycle hooks (init, start, stop, kill)
- Monitor health checks (liveness/readiness/activity probes)
- Manage container networking

**Per-VTT Implementations**
- Define necessary config
- Define runtime (Docker Compose)
- Define Health Checks (Live/Ready/Active)
- Define necessary storage (Mount volume of a given type at a given path)
  - Will probably want to define AWS and local options

**State Reconciliation (Controller Service):**

Docker Compose alone does not provide continuous reconciliation of desired vs actual state (unlike Kubernetes). We need a controller component:

**Controller Responsibilities:**
- Act as client of Provisioner API (not direct DB access)
- Poll desired instance state via API endpoints
  - Receives: instance metadata (ID, VTT type, desired state, config values)
- **For each instance, load corresponding VTT implementation:**
  - Reads VTTRuntimeInterface for that VTT type (e.g., Cauldron, Foundry)
  - Gets: required volumes, environment variables, docker-compose definition, health checks
- **Execute reconciliation using VTT implementation + instance metadata:**
  - **Create**: Provision containers with VTT's docker-compose + instance-specific values
  - **Volumes**: Attach volumes (VTT says "I need X volume", metadata provides instance-specific path/name)
  - **Config**: Inject environment variables (VTT says "I need Y env var", metadata provides value)
  - **Networking**: Tag containers for Traefik auto-discovery using routing metadata from API (instance ID, path prefix)
  - **Start**: Start containers marked as "should be running" but stopped
  - **Stop**: Stop containers based on:
    - User request (desired state = stopped)
    - Timeout exceeded (Controller checks timestamps, makes decision)
    - Health check failures
  - **Health Checks**: Monitor per VTT's liveness/readiness definitions
  - **Restart**: Restart unhealthy containers with simple retry (3 attempts)
  - **Remove**: Delete containers and volumes for removed instances
- Query actual state via Docker API
- **Report observed state back to API**: "Instance X, Service Y observed in state Z at time T"
- **Decision-making**:
  - Controller owns timeout/lifecycle decisions based on observed timestamps
  - Controller determines when to stop inactive instances
  - Controller decides when to mark instances as failed after restart attempts
- **State reporting behavior**:
  - Reports state changes immediately
  - Once service is running and healthy, backs off reporting
  - Resumes reporting on failed health checks 

**Implementation Options:**
1. **Custom Controller Service (MVP Approach)**
   - Long-running container
   - Reconciliation loop with configurable interval

2. **Event-Driven Alternative**
   - Lambda functions triggered on state changes
   - Write desired state → trigger reconciliation
   - More serverless-native but eventually consistent

3. **Future: Docker Swarm or Nomad**
   - Built-in reconciliation if we outgrow custom controller
   - Swarm: lightweight, Docker-native
   - Nomad: more features, still simpler than k8s

**Architecture Flow:**
```
User Request → API (Lambda) → Write Desired State (DynamoDB)
                    ↑                       ↓
                    |               Controller Service
                    |                       ↓
                    |          Read Desired State from API
                    |                       ↓
                    |          Query Actual State from Docker API
                    |                       ↓
                    |          Execute Actions (create/start/stop/remove)
                    |                       ↓
                    └──────── Report Observed State
                              ("Instance X, Service Y, State Z, Time T")
```

**Deployment:**
- **Local**: Controller runs as Docker container with access to Docker socket
- **Production**: Same as Local, except not on same host as Proxy.

### 3. Provisioner Networking
Dynamic routing to map user requests to the correct running instance.

**Routing Strategy:**
- **Path-based routing**: `provisioner.com/instances/{instance-id}/`
- Simpler than subdomain (no dynamic DNS configuration)
- Proxy/ingress handles request forwarding

**Networking Requirements:**
- **External Routing**: User requests → VTT instance services
- **Internal Routing**: Inter-service communication within an instance (e.g., web ↔ DB ↔ socket server)
  - May use shared DB server with instance-scoped databases
  - Internal URIs can be hardcoded/local where appropriate
- **Path Awareness**: VTT instances must know their external path for link generation

**Technology Options (TBD):**
- Native Docker Compose service discovery + external proxy
- Traefik (dynamic configuration)
- Application Load Balancer (AWS, path-based routing rules)

---

## VTT Abstraction Layer

Each VTT implementation is a self-contained package defining how it runs within the provisioner.

### Directory Structure
```
implementations/
  cauldron/          # MVP implementation
  foundry/           # Future
  <vtt-name>/
```

### Abstraction Components

Each VTT implementation must provide:

1. **Runtime Definition**
   - Docker Compose file (or k8s manifests for future)
   - Container images, networks, dependencies
   
2. **Configuration Schema**
   - Required environment variables
   - Secrets (e.g., DB passwords, API keys)
   - VTT-specific settings
   
3. **Persistent Volumes**
   - Volume mount definitions
   - Purpose-agnostic from provisioner perspective
   
4. **Health Checks**
   - Liveness probes (is container alive?)
   - Readiness probes (is service ready for traffic?)
   - Active Probes (is service in use? Post-MVP - requires sidecar trawling logs)
   
5. **Lifecycle Hooks**
   - **Init**: First-time setup steps. Probably baked into Dockerfile. Must include admin user setup
   - **Start**: How to start services
   - **Stop**: Basic SIGTERM shutdown (MVP). Graceful hooks with pre-shutdown scripts = Post-MVP 
   - **Kill**: Force termination
   
6. **Networking Manifest**
   - Internal services and their ports
   - External-facing services and ports
   - WebSocket requirements
   - How to inject external path/URL for link generation

### Example: Cauldron (TBD - Needs Investigation)
- **Services**: Webserver (Apache), DB (sqlite?), Websocket Server (cauldrond/hiawatha?)
- **Internal Networking**: configurable internal DB connection
- **External Routing**: 80/443 for WS, TBD for cauldrond
- **Volumes**: TBD
- **Note**: Current docker-compose.yml in implementations/cauldron is WIP and not authoritative
- **Admin Injection**: Set up provisioner user as admin.

### Example: Foundry VTT (Future)
- **Additional Requirement**: License key management in Provisioner API
  - Store encrypted license key
  - User provides passphrase for decryption (not stored)
  - Passphrase required to start instance
  - Enforce license uniqueness
    - License key decrypted in memory to feed to instance
    - Hash/Fingerprint it, store as metadata for instance and maybe add as key to a redis store
    - Check live fingerprints for dup before launch.
- Alternatively, include an checkbox acknowledging that the user is responsible for ensuring proper use of their license. AWS wouldn't need to worry about this if someone was running an extra instance on an EC2.
---

## Instance Lifecycle

### States and Transitions

**Create**
- Trigger: Manual by owner via API
- Action: Allocate metadata, assign instance ID, store configuration
- State: `created` (not running)

**Start**
- Trigger: Manual by owner only (license protection)
- Action: Provision containers, attach volumes, run init hooks, start services
- State: `starting` → `running`
- Cold start time: ~1 minute acceptable

**Stop**
- Triggers:
  - Manual by owner
  - Health check failure (defined in VTT runtime)
  - Configurable absolute timeout (per-instance)
- Action: Run stop hooks, gracefully shutdown containers, detach volumes
- State: `stopping` → `stopped`

**Remove**
- Triggers:
  - Manual by owner
  - Automatic on owner account deletion or long-term stopped. 
- Action: Delete containers, remove volumes, purge metadata
- State: `removed`

### Concurrency Rules (Multi-tenancy)

**FOSS VTTs (e.g., Cauldron)**
- User can run multiple concurrent instances
- No license restrictions

**Licensed VTTs (e.g., Foundry)**
- One active instance per license key
- Enforce uniqueness via license fingerprinting or force user to assume responsibility for proper use. 

### Future Enhancements
- **Cold Storage Archival**: Move volumes for long-unused instances to cheaper storage tiers
- **Scheduled Start/Stop**: Automated scheduling based on user preferences

---

## MVP Scope

### In Scope
- User authentication (Cognito)
- Create/start/stop/remove instances via API
- Cauldron as first VTT implementation
- Docker Compose runtime (local)
- Docker on EC2 (production)
- Path-based routing (Traefik w/ service discovery)
- Persistent volume management
- Basic health check monitoring (liveness/readiness)
- Global instance timeout (all instances auto-stop after X hours)
- Multiple concurrent Cauldron instances per user

### Out of Scope (Post-MVP)
- Foundry VTT support
- License key encryption/management
- Backup/export functionality
- Volume backups
- Cold storage archival
- Instance runtime config export
- Scheduled start/stop
- ECS/Fargate deployment
- Guest user instance creation (only owners can start)
- Active probes (activity detection via log trawling)
- Graceful shutdown lifecycle hooks
- Auto-remove long-term stopped instances and volumes
- Per-instance timeout configuration (use global default)

---

## Key Constraints and Considerations

### Cost Optimization
- **Scale to Zero**: Must support zero-instance baseline cost
- **Pay-per-use**: Charge only for active instances
- **Storage Costs**: Persistent volumes are main baseline cost

### Security
- **License Protection**: Only owners can start instances (post-MVP: prevents license misuse)
- **Isolation**: Each instance must be properly isolated (network, storage)
- **Secrets Management**: Secure handling of DB passwords, API keys, license keys

### Performance
- **API Response**: Fast enough for good UX (sub-second to low seconds)
- **Instance Cold Start**: ~1 minute acceptable
- **Auto-stop**: Prevent runaway costs via timeouts and health checks

### Development Experience
- **Local Testing**: Must work with SAM local and Docker Compose
- **AWS Parity**: Local environment should closely mirror production

---

## Implementation Flexibility

While these decisions represent our current best thinking, **implementation may reveal better approaches**. If you encounter:

- Significant technical blockers with chosen technologies
- More cost-effective alternatives
- Simpler solutions that meet requirements
- Edge cases that challenge current assumptions

**You are authorized to propose changes.** Document:
1. The challenge encountered
2. Why the current approach is problematic
3. Your proposed alternative
4. Trade-offs and implications

Architectural decisions are not sacred—they're hypotheses to be validated through implementation.

---

## Next Steps
### Phase 0: with stubbed instance metadata, spawn one or more cauldron instances
1. Manual POC -> Run Cauldron locally through Docker Compose.
  - Artifacts: Docker Compose files plus default application configs
  Small lift. Mostly config discovery.
2. Manual POC (AWS) 
  - Repeat (1) on Public EC2 instance
  - Set up Traefik on public EC2 to point at Cauldron containers on private EC2
  - Set up Traefik service discovery 
  - Artifacts:
    - Teraform definitions 
      - AMI: Traefik proxy, added as startup service
        - Note: Might be tricky to get this to talk to host without manual intervention. 
      - AMI: Docker host. Might just work off-shelf
      - VPC (Public and Private Subnets)
      - EC2 Proxy (On both subnets, use Traefik AMI)
      - EC2 Host (Private subnet)
      - SG and Roles  (Proxy can talk to Tasks on container Host, Public access to Proxy)
    - Cost alerts (Tag verything for the provisioner project)
    - Look into organizing account by env
  - Big lift. Lots of (re)learning, lots of moving pieces

3. Specs:
  - Epic: Runtime Controller
  - Implementation: VTTRuntimeInterface, DockerAdapter, RuntimeScheduler
  - Task: DockerAdapter.start, DockerAdapter.attach_volume
  - Task: RuntimeScheduler.poll, RuntimeScheduler.reconcile (draft 0)
  - Test: DockerAdapter.start, DockerAdapter.attach_volume
  - Test: RuntimeScheduler.poll, RuntimeScheduler.reconcile (skip-include other cases surfaced in Task Spec)
  - Big lift
4. Implement Local Cauldron Runtime via VTTRuntimeInterface
  - Might not be a huge lift, actually.
5. Test Provisioning cauldron instances locally.  

### Phase 1: Provisioner API draft
6. Specs:
  - Epic: Provisioner API
  - Implementation: Define Interface
  - Implementation: Local SAM setup, GW + echo lambdas
  - Task/Test: Instance CRUD
      - Instance Creation should read VTT definition from implementations
      - Instance metadata should be written to DB
        - Include enough info for controller to manage mounts, initial user, traefik tagging
  - Implementation: Automated OpenAPI documentation from GW config
  - Task/Test: Intance Metadata RU
7. Test Provisioning cauldron instances locally through API
8. Spec:
  Implementation: Teraform definitions for AWS resources
  - API GW
  - Lambda Fns
  - DB (Dynamo)
  - Roles: Controller -> API, API <-> Lambda, Lambda -> DB
  - Note: No auth yet: require assumed role for sso login.
9. Spec: E2E Tests
  - Test: CreateAndVerifyInstance (Live, Ready, Active checks)

### Phase 2: Fill out Controller/API
10. Specs:
  - Task/Test: DockerAdapter.stop, DockerAdapter.remove, etc.
  - Task/Test: RuntimeController.reconcile (revisit - implement skipped features)
  - Implementation: ProvisionerAPI authentication (register, login, logout)
    - Use Cognito. See if we can't just delegate locally to a cheap-enough dev-enough env. Might need to set up a separate org within account to accomplish this 
  - Task/Test: ProvisionerApi.register (plus .confirm? Would likely require some sort of email setup - yikes.), .login, .logout
  - Test: 
    - In general:
      - Make change in API or simulate issue on instance
      - Run RuntimeController.poll and .reconcile
      - Metadata API report is covered in above unit tests
      - Verify with testcontainers that desired changes are made
        - Container state + volume status
    - Stop Instance
    - Simulate instance failure
    - Simulate inactive instance
    - Restart instance
    - Special: Traefik redrawing routes on new/modified instance isn't really an 'us' test. Automatic testing including routes will prova a challenge if we choose to tackle it.
12. Test locally and in AWS

### Phase 3. Repeatability. User-Testing
13. Write User-friendly setup guides
  - See about setting up sandbox within account to deploy it again
  - Document process for cloud deploy
  - Document process for local deploy
  - Document process for users
    - How do hosts administer VTT servers?
    - Player management not in scope for MVP. Inclusion would require acting as Identity provider.
###

---