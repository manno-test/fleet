# Fleet Design and Architecture

## Overview

Fleet is a **GitOps and HelmOps at scale** platform designed to manage deployments across multiple Kubernetes clusters. Built by Rancher, Fleet excels at managing deployments for organizations with large-scale infrastructure - whether that means many clusters, many deployments, or many teams.

## What Makes Fleet Special

### 🎯 GitOps at Scale
Fleet is purpose-built for multi-cluster management at enterprise scale. While it works great for single clusters, its true power emerges when managing hundreds or thousands of clusters simultaneously.

### 🔄 Universal Helm Engine
Fleet converts **everything** to Helm charts under the hood - whether your source is raw Kubernetes YAML, Helm charts, or Kustomize. This unified approach provides:
- **Consistency**: Single deployment engine across all resource types
- **Control**: Fine-grained control over what gets installed
- **Auditability**: Track exactly what's running on each cluster

### 📊 Centralized Intelligence
Unlike traditional GitOps tools that push logic to edge clusters, Fleet's design philosophy places nearly all business logic in the **management cluster**. This centralized approach:
- Simplifies debugging and monitoring
- Reduces complexity on downstream clusters
- Enables better observability and control

### 🎨 Flexibility
- Deploy from Git repositories (GitHub, GitLab, Bitbucket, etc.)
- Support for raw YAML, Helm charts, and Kustomize
- Advanced targeting: deploy different configs to different cluster groups
- Dynamic content with Helm templating and overlays

## Architecture

### Component Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                    Management Cluster                            │
│                                                                   │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │              cattle-fleet-system                          │   │
│  │                                                           │   │
│  │  ┌────────────────────┐      ┌────────────────────────┐  │   │
│  │  │ fleet-controller   │      │   fleet-gitjob         │  │   │
│  │  │                    │      │                        │  │   │
│  │  │ - GitRepo reconcile│      │ - Git polling          │  │   │
│  │  │ - Bundle creation  │      │ - Content fetching     │  │   │
│  │  │ - Target matching  │      │                        │  │   │
│  │  │ - Status aggreg.   │      └────────────────────────┘  │   │
│  │  └────────────────────┘                                   │   │
│  │          │                                                │   │
│  │          │  ┌────────────────────────┐                   │   │
│  │          └──│   fleet-helmops        │                   │   │
│  │             │                        │                   │   │
│  │             │ - Image scanning       │                   │   │
│  │             │ - Helm polling         │                   │   │
│  │             └────────────────────────┘                   │   │
│  └──────────────────────────────────────────────────────────┘   │
│                                                                   │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │          cattle-fleet-local-system                        │   │
│  │                                                           │   │
│  │  ┌────────────────────┐                                  │   │
│  │  │ fleet-agent (local)│                                  │   │
│  │  │                    │                                  │   │
│  │  │ - Bundle deploy    │                                  │   │
│  │  │ - Drift detection  │                                  │   │
│  │  │ - Status reporting │                                  │   │
│  │  └────────────────────┘                                  │   │
│  └──────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
                         │
                         │ Watches & Deploys
                         ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Downstream Clusters                           │
│                                                                   │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │          cattle-fleet-system                              │   │
│  │                                                           │   │
│  │  ┌────────────────────┐                                  │   │
│  │  │ fleet-agent        │                                  │   │
│  │  │                    │                                  │   │
│  │  │ - Bundle deploy    │                                  │   │
│  │  │ - Drift detection  │                                  │   │
│  │  │ - Status reporting │                                  │   │
│  │  │ - Local reconcile  │                                  │   │
│  │  └────────────────────┘                                  │   │
│  └──────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

### Core Components

#### 1. **fleet-controller**
The brain of Fleet, running in the management cluster:
- **GitRepo Reconciler**: Monitors Git repositories for changes
- **Bundle Controller**: Creates Bundle resources from Git content
- **Target Matcher**: Determines which clusters receive which bundles
- **Status Aggregator**: Collects and summarizes deployment status across clusters
- **Cluster Manager**: Manages cluster registrations and health

#### 2. **fleet-gitjob**
Specialized component for Git operations:
- Polls Git repositories on schedules or via webhooks
- Fetches content securely with support for SSH keys and tokens
- Handles Git authentication and cloning
- Updates GitRepo resources with latest commit information

#### 3. **fleet-helmops**
Handles Helm-specific operations:
- **Image Scanning**: Automatically detects new container image versions
- **Chart Polling**: Monitors Helm repositories for chart updates
- **Automated Updates**: Can automatically update deployments when new versions are available

#### 4. **fleet-agent**
Runs on each managed cluster:
- **Bundle Deployer**: Applies Helm releases from Bundle resources
- **Drift Detection**: Monitors for configuration drift
- **Status Reporter**: Reports deployment status back to management cluster
- **Resource Monitor**: Tracks health of deployed resources

## Core Resources (Custom Resource Definitions)

### GitRepo
The entry point for GitOps. Defines a Git repository to watch and deploy.

```yaml
apiVersion: fleet.cattle.io/v1alpha1
kind: GitRepo
metadata:
  name: my-app
  namespace: fleet-default
spec:
  repo: https://github.com/example/my-app
  branch: main
  paths:
  - manifests
  targets:
  - clusterSelector:
      matchLabels:
        env: production
```

**Key Features**:
- Git authentication (SSH, HTTPS, tokens)
- Path-based filtering
- Branch/tag/commit selection
- Polling intervals and webhooks
- Target cluster selection

### Bundle
Internal resource created from GitRepo content. Represents a deployable unit.

**Responsibilities**:
- Contains Helm chart data
- Defines deployment options
- Specifies target clusters
- Tracks deployment status across clusters

### BundleDeployment
Created for each Bundle-Cluster pair. Represents an actual deployment.

**Lifecycle**:
1. Created by fleet-controller when Bundle targets a Cluster
2. Picked up by fleet-agent on target cluster
3. Deployed using Helm
4. Monitored for drift and status
5. Updated when Bundle changes

### Cluster
Represents a registered Kubernetes cluster.

**Properties**:
- Labels for targeting
- Client credentials
- Agent configuration
- Health status
- Cluster metadata

### ClusterGroup
Groups clusters for easier targeting.

```yaml
apiVersion: fleet.cattle.io/v1alpha1
kind: ClusterGroup
metadata:
  name: production
spec:
  selector:
    matchLabels:
      env: production
```

## Key Design Patterns

### 1. **Centralized Control Plane**
All business logic lives in the management cluster:
- Bundle creation from Git content
- Target matching and cluster selection
- Status aggregation and rollout coordination
- Reduces agent complexity and resource usage

### 2. **Everything is Helm**
Regardless of source format, all deployments use Helm:
- Raw YAML → Converted to Helm chart
- Kustomize → Rendered then wrapped in Helm chart
- Helm charts → Used directly
- **Benefits**: Atomic operations, rollback capability, release tracking

### 3. **Declarative Targeting**
Use label selectors to define where workloads deploy:
```yaml
targets:
- clusterSelector:
    matchLabels:
      env: production
      region: us-west
- clusterGroup: staging
```

### 4. **Progressive Deployment**
Control rollout behavior:
- **Partitions**: Deploy to subset of clusters first
- **Auto-rollback**: Revert on failures
- **Manual approval**: Require confirmation before proceeding

### 5. **Drift Detection**
Continuously monitors deployed resources:
- Detects manual changes to resources
- Can auto-correct drift
- Reports drift status to management cluster

### 6. **Sharding Support**
Scale fleet-controller horizontally:
- Distribute GitRepo processing across multiple controller instances
- Label-based shard assignment
- Enables handling thousands of GitRepos

## Data Flow

### Deployment Flow
```
1. Git Repository
   ↓
2. fleet-gitjob polls and fetches content
   ↓
3. fleet-controller detects GitRepo change
   ↓
4. Content processed (Helm/Kustomize/YAML)
   ↓
5. Bundle resources created
   ↓
6. Target clusters matched via selectors
   ↓
7. BundleDeployment created per target
   ↓
8. fleet-agent picks up BundleDeployment
   ↓
9. Helm release installed/upgraded
   ↓
10. Status reported back to management cluster
```

### Status Aggregation
```
Deployed Resources (downstream)
   ↓
fleet-agent monitors
   ↓
Updates BundleDeployment status
   ↓
fleet-controller aggregates
   ↓
Updates Bundle status
   ↓
Updates GitRepo status
   ↓
User views consolidated status
```

## Advanced Features

### 📦 **OCI Storage**
Store Bundle content in OCI registries:
- Reduces management cluster storage requirements
- Leverages existing container registry infrastructure
- Supports air-gapped environments

### 🔐 **Private Registries & Git**
Full support for authentication:
- SSH keys for Git
- Personal access tokens
- Registry credentials
- Secret management integration

### 🎯 **Per-Cluster Customization**
Customize deployments per cluster/group:
```yaml
targetCustomizations:
- name: production-override
  clusterSelector:
    matchLabels:
      env: production
  helm:
    values:
      replicas: 10
```

### 📊 **Image Scanning**
Automatically update container images:
- Scan registries for new image tags
- Semantic version constraints
- Automatic PR creation or direct updates

### ⏰ **Scheduled Deployments**
Deploy on schedule:
```yaml
forceSyncGeneration:
  schedule: "0 0 * * *"  # Daily at midnight
```

### 🔍 **Namespace Management**
Control namespace creation:
- Auto-create target namespaces
- Namespace labels and annotations
- Workspace isolation

## Integration with Rancher

Fleet is a core component of Rancher v2.6+:

```
Rancher Cluster Management
         ↓
Fleet Workspace (Namespace)
         ↓
Fleet Cluster Resources
         ↓
Provisioning Cluster
         ↓
Management Cluster
```

**Key Integrations**:
- Cluster resources linked to Rancher provisioning
- FleetWorkspaces map to namespaces
- Unified RBAC and authentication
- Shared cluster lifecycle management

## Performance Characteristics

### Scalability
- **Clusters**: Tested with 1000+ clusters
- **Deployments**: Handles thousands of GitRepos
- **Resources**: Efficient status aggregation
- **Sharding**: Horizontal controller scaling

### Optimization Strategies
- Centralized logic reduces downstream overhead
- Efficient status reporting with summarization
- OCI storage for large deployments
- Namespace-based workload isolation

### Monitoring
Built-in observability:
- Prometheus metrics exposure
- pprof endpoints for profiling
- Detailed logging with structured logs
- Event recording for audit trails

## Development Philosophy

### Code Organization
```
cmd/                    # Entry points
  fleetcontroller/      # Controller binary
  fleetagent/          # Agent binary
  fleetcli/            # CLI tool
internal/              # Internal packages
  cmd/controller/      # Controller logic
    reconciler/        # Core reconcilers
    gitops/           # Git operations
    helmops/          # Helm operations
  cmd/agent/          # Agent logic
    deployer/         # Deployment engine
pkg/                  # Public API
  apis/               # CRD definitions
```

### Testing Strategy
- **Unit Tests**: Fast, isolated component testing
- **Integration Tests**: Multi-component interaction
- **E2E Tests**: Full workflow validation
- **Test Clusters**: Lightweight test data for speed

### Quality Practices
- Semantic versioning
- Backward compatibility focus
- Extensive use of Kubernetes controller patterns
- Code generation for client libraries

## Security Model

### Authentication & Authorization
- Kubernetes RBAC for API access
- Service account tokens for agent communication
- Secret management for credentials
- Namespace isolation

### Multi-tenancy
- Workspace-based isolation
- GitRepoRestriction for limiting repository access
- Namespace boundaries
- RBAC integration

## What's Best About Fleet

### 🚀 **True Multi-Cluster Management**
Purpose-built for scale, not retrofitted. Handles edge cases that emerge only at enterprise scale.

### 🎯 **Operational Simplicity**
Centralized control plane means:
- Single point of observability
- Easier troubleshooting
- Reduced downstream complexity
- Lower resource footprint on edge clusters

### 🔧 **Ultimate Flexibility**
- Any Git repository structure
- Mix and match YAML, Helm, Kustomize
- Powerful targeting and customization
- Progressive rollout controls

### 📈 **Production Proven**
- Powers Rancher's multi-cluster management
- Battle-tested at scale
- Active community and enterprise support
- Continuous innovation

### 🛠️ **Developer Friendly**
- Clear resource model
- Kubernetes-native APIs
- Strong CLI tooling
- Comprehensive documentation

## Use Cases

### 🌍 **Edge Computing**
Deploy and manage applications across thousands of edge locations with minimal overhead.

### 🏢 **Multi-Tenant Platforms**
Provide GitOps capabilities to multiple teams with isolation and control.

### 🔄 **Continuous Deployment**
Automate deployment pipelines from Git to production across your fleet.

### 🌐 **Hybrid/Multi-Cloud**
Manage workloads consistently across on-prem, AWS, Azure, GCP, and edge.

### 📦 **Application Delivery**
Package and deliver applications to customer clusters with version control.

## Comparison with Other Tools

**vs. ArgoCD/FluxCD**:
- Fleet: Multi-cluster first, centralized control
- Argo/Flux: Single-cluster focused, distributed control

**vs. Rancher Multi-Cluster Apps**:
- Fleet: More flexible, GitOps native
- Multi-Cluster Apps: Simpler, UI-driven

**Key Differentiator**: Fleet's centralized intelligence model enables unprecedented visibility and control at scale.

## Future Directions

Fleet continues to evolve with focus on:
- Enhanced drift detection and remediation
- Improved image update automation
- Better multi-tenancy primitives
- Performance optimizations for massive scale
- Advanced deployment strategies

## Getting Started

```bash
# Install Fleet
helm repo add fleet https://rancher.github.io/fleet-helm-charts/
helm install fleet-crd fleet/fleet-crd -n cattle-fleet-system --create-namespace
helm install fleet fleet/fleet -n cattle-fleet-system

# Create your first GitRepo
kubectl apply -f - <<EOF
apiVersion: fleet.cattle.io/v1alpha1
kind: GitRepo
metadata:
  name: my-app
  namespace: fleet-local
spec:
  repo: https://github.com/rancher/fleet-examples
  paths:
  - simple
EOF

# Watch it deploy
kubectl -n fleet-local get gitrepo
```

## Resources

- **Documentation**: https://fleet.rancher.io/
- **Source Code**: https://github.com/rancher/fleet
- **Examples**: https://github.com/rancher/fleet-examples
- **Community**: Rancher Users Slack

---

*Fleet: GitOps at Scale - Making multi-cluster management simple, powerful, and production-ready.*
