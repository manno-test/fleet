# Fleet Design & Architecture

![Fleet Architecture](./docs/arch.png)

## Overview

Fleet is a **GitOps and HelmOps at scale** platform designed to manage Kubernetes deployments across multiple clusters. Built by Rancher, Fleet excels at managing anywhere from a single cluster to hundreds or thousands of clusters, making it ideal for large-scale, multi-tenant, and multi-cluster Kubernetes environments.

## Core Philosophy

Fleet's fundamental design philosophy differs from traditional GitOps tools in one critical aspect: **nearly all business logic runs in the central Fleet controller cluster rather than in downstream clusters**. This controller-centric approach enables:

- Centralized decision-making and orchestration
- Reduced resource footprint on managed clusters
- Simplified troubleshooting and debugging
- Consistent policy enforcement across all clusters

## Key Features

### 1. **Multi-Cluster GitOps**
- Watch Git repositories and automatically deploy changes to targeted clusters
- Support for raw Kubernetes YAML, Helm charts, and Kustomize
- Path-based deployment with glob pattern support
- Branch and revision tracking with automatic updates

### 2. **Flexible Deployment Strategies**
- **Cluster Groups**: Organize and target clusters logically
- **Cluster Selectors**: Deploy based on labels and expressions
- **Bundle Deployment**: Atomic deployment units with dependency management
- **Progressive Rollouts**: Control deployment velocity and risk

### 3. **Helm-Powered Engine**
- All resources are dynamically converted to Helm charts
- Provides consistent deployment, rollback, and upgrade capabilities
- Built-in release management and versioning
- Unified approach regardless of source format (YAML, Kustomize, or Helm)

### 4. **Scalability & Performance**
- Designed for hundreds to thousands of clusters
- Efficient resource bundling and distribution
- Optimized for large numbers of deployments
- Support for OCI registry storage for large bundles

### 5. **Advanced Customization**
- Per-cluster customization via Helm values
- Overlay support for environment-specific configurations
- Namespace isolation and targeting
- Resource filtering and transformation

### 6. **Enterprise Integration**
- Native integration with Rancher (required component in v2.6+)
- Support for private Git repositories with SSH/HTTPS auth
- Private Helm repository authentication
- Webhook support for GitHub, GitLab, and other Git providers

## Architecture

### Component Overview

#### Fleet Controller
The **Fleet Controller** is the brain of the system, running in the management/local cluster:

- Watches `GitRepo` custom resources
- Clones and processes Git repositories
- Generates `Bundle` resources from repository contents
- Creates `BundleDeployment` resources for each target cluster
- Monitors cluster health and deployment status
- Manages the reconciliation loop

#### Fleet Agent
The **Fleet Agent** runs in each managed cluster (including the local cluster):

- Pulls desired state from the Fleet Controller
- Deploys bundles using Helm
- Reports status back to the controller
- Monitors deployed resources for drift
- Handles bundle lifecycle (install, upgrade, delete)

#### Custom Resource Definitions (CRDs)

**GitRepo**: Defines a Git repository to watch
```yaml
apiVersion: fleet.cattle.io/v1alpha1
kind: GitRepo
metadata:
  name: example
  namespace: fleet-local
spec:
  repo: https://github.com/rancher/fleet-examples
  paths:
  - simple
  targets:
  - clusterSelector: {}
```

**Bundle**: A collection of resources to deploy (auto-generated from GitRepo)
- Contains all resources from a path in the Git repo
- Dynamically rendered into a Helm chart
- Includes deployment options and customizations

**BundleDeployment**: Represents a bundle deployed to a specific cluster
- One per bundle per cluster
- Tracks deployment status and health
- Manages the actual Helm release

**Cluster**: Represents a managed Kubernetes cluster
- Auto-registered or manually created
- Contains labels for targeting
- Reports cluster status and capabilities

**ClusterGroup**: Logical grouping of clusters
- Simplifies targeting multiple clusters
- Inheritable configuration

### Data Flow

1. **Git Repository Discovery**: User creates a `GitRepo` resource pointing to a Git repository
2. **Repository Processing**: Fleet Controller clones the repository and scans specified paths
3. **Bundle Generation**: Controller generates `Bundle` resources for each deployable unit
4. **Target Selection**: Bundles are matched to clusters based on selectors
5. **Bundle Deployment Creation**: `BundleDeployment` resources are created for each target cluster
6. **Agent Synchronization**: Fleet Agents pull bundle deployments and deploy via Helm
7. **Status Reporting**: Agents report deployment status back to the controller
8. **Continuous Reconciliation**: Controller and agents continuously reconcile desired vs actual state

### Pull-Based Architecture

Fleet uses a **pull-based model** where:
- Agents pull configuration from the controller
- Reduces security risks (no inbound connections to managed clusters)
- Agents can operate behind firewalls and NAT
- Controller doesn't need direct cluster access

### Sharding Support

Fleet supports sharding for extreme scale:
- Multiple controller instances can share the workload
- Each controller handles a subset of GitRepos
- Enables horizontal scaling for very large deployments

## What Makes Fleet Special

### 1. **True Scale**
Unlike many GitOps tools designed for single clusters, Fleet is built from the ground up for managing **hundreds to thousands** of clusters simultaneously. It handles the complexity of:
- Diverse cluster types (edge, datacenter, cloud)
- Varying network conditions
- Different deployment schedules per cluster group
- Massive configuration sets

### 2. **Helm as the Universal Engine**
By converting everything to Helm charts, Fleet provides:
- **Consistency**: Same deployment mechanism regardless of source
- **Reliability**: Proven Helm release management
- **Auditability**: Full history and rollback capability
- **Flexibility**: Leverage the entire Helm ecosystem

### 3. **Granular Control**
Fleet offers unparalleled control over:
- **Who** deploys (integration with Rancher RBAC)
- **What** gets deployed (resource filtering, transformations)
- **Where** it goes (sophisticated cluster selectors)
- **When** it happens (progressive rollouts, staging)
- **How** it's configured (per-cluster customization)

### 4. **Developer and Operator Friendly**
- **Simple for small**: Works great for single cluster scenarios
- **Powerful for large**: Scales to enterprise requirements
- **GitOps native**: Everything declarative and version-controlled
- **Kubernetes native**: Standard CRDs and kubectl workflows

### 5. **Production Hardened**
As a core component of Rancher, Fleet is:
- Battle-tested in production environments
- Continuously improved with enterprise feedback
- Integrated with Rancher's security and monitoring features
- Supported by SUSE/Rancher engineering

### 6. **State Management**
Fleet provides comprehensive visibility:
- Real-time deployment status across all clusters
- Resource-level status reporting
- Drift detection and reporting
- Historical deployment tracking

## Advanced Capabilities

### OCI Storage for Large Bundles
For very large bundles that could overwhelm etcd, Fleet supports storing bundle contents in OCI registries, keeping only metadata in Kubernetes.

### HelmOps - Helm Repository Monitoring
Fleet can watch Helm repositories and automatically deploy updates when new chart versions are available, enabling Helm-native GitOps workflows.

### Image Scanning
Integration with image scanning solutions to ensure deployed images meet security policies.

### Webhook Automation
Automatic deployment triggers via webhooks from Git providers, enabling near-instant deployments on code changes.

### Bundle Dependencies
Support for bundle dependencies and ordering to ensure complex applications deploy in the correct sequence.

## Design Principles

### 1. **Controller-Centric Intelligence**
Business logic lives in the controller, not agents. This reduces complexity in managed clusters and enables sophisticated orchestration.

### 2. **Declarative Everything**
All configuration is declarative Kubernetes resources. No imperative commands or external state.

### 3. **Minimal Agent Footprint**
Agents are lightweight and focused solely on deployment. Heavy lifting happens in the controller.

### 4. **Fail-Safe Operations**
Fleet is designed to be safe by default:
- Dry-run capabilities
- Rollback support
- Health checks and readiness gates
- Graceful degradation

### 5. **Extensibility**
Fleet leverages Kubernetes' extensibility:
- Custom Resource Definitions for all concepts
- Controller pattern for reconciliation
- Standard RBAC integration
- Webhook support for validation

## Technology Stack

- **Language**: Go 1.24+
- **Kubernetes**: Native integration (v1.32+)
- **Helm**: v3 for all deployments
- **Git**: Multi-provider support (GitHub, GitLab, Bitbucket, etc.)
- **OCI**: Container registry support for artifacts
- **Controller Runtime**: Kubernetes controller-runtime and Wrangler
- **Testing**: Ginkgo/Gomega for BDD-style tests

## Integration with Rancher

Fleet is a required component of Rancher v2.6+:
- Tight integration with Rancher's cluster management
- Leverages Rancher RBAC and authentication
- Unified UI for Fleet operations
- Workspace and project isolation

## Use Cases

### 1. **Multi-Cluster Application Deployment**
Deploy the same application across dev, staging, and production clusters with environment-specific customizations.

### 2. **Edge Computing**
Manage hundreds of edge clusters with limited connectivity, each potentially running different configurations.

### 3. **Multi-Tenant Platforms**
Provide isolated namespaces and configurations for different teams or customers across shared cluster infrastructure.

### 4. **Hybrid and Multi-Cloud**
Manage clusters across on-premises datacenters, public clouds, and edge locations from a single control plane.

### 5. **Continuous Deployment**
Implement continuous deployment pipelines that automatically promote changes through environments.

## Performance Considerations

Fleet is optimized for scale but requires tuning for large deployments:
- Controller resource allocation based on cluster count
- Bundle size management (use OCI storage for large bundles)
- Polling interval tuning for Git repositories
- Agent resource allocation based on deployment count

For detailed performance analysis, see [docs/performance.md](./docs/performance.md).

## Conclusion

Fleet represents a modern approach to multi-cluster GitOps that prioritizes scale, control, and reliability. By combining the power of Git-based workflows with Helm's proven deployment engine and Kubernetes-native architecture, Fleet enables organizations to manage Kubernetes at any scale—from a single cluster to thousands—with confidence and ease.

Whether you're running a few clusters or managing a massive fleet of edge devices, Fleet provides the tools, flexibility, and reliability needed for production Kubernetes deployments.

## Learn More

- [Official Documentation](https://fleet.rancher.io/)
- [Development Guide](./DEVELOPING.md)
- [Architecture Details](./docs/design.md)
- [GitHub Repository](https://github.com/rancher/fleet)
