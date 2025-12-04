# Fleet Design and Architecture

## Overview

Fleet is a **GitOps and HelmOps at scale** platform designed to manage deployments across multiple Kubernetes clusters. Built by Rancher, Fleet excels at managing anything from a single cluster to hundreds or thousands of clusters, making it ideal for large-scale, multi-tenant environments.

## Core Philosophy

Fleet's design philosophy centers on **centralized control with distributed execution**. Unlike traditional GitOps tools, nearly all business logic executes in the management cluster rather than downstream clusters. This architecture provides superior visibility, control, and auditability while minimizing the footprint on managed clusters.

## Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    Management Cluster                           │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │              cattle-fleet-system                         │   │
│  │  ┌────────────────────┐  ┌────────────────────────────┐  │   │
│  │  │ fleet-controller   │  │      fleet-gitjob          │  │   │
│  │  │  - Reconciliation  │  │  - Git polling             │  │   │
│  │  │  - Bundle mgmt     │  │  - Commit scanning         │  │   │
│  │  │  - Cluster mgmt    │  │                            │  │   │
│  │  └────────────────────┘  └────────────────────────────┘  │   │
│  │  ┌────────────────────────────────────────────────────┐  │   │
│  │  │              fleet-helmops                         │  │   │
│  │  │  - OCI registry support                            │  │   │
│  │  │  - Image scanning                                  │  │   │
│  │  └────────────────────────────────────────────────────┘  │   │
│  └──────────────────────────────────────────────────────────┘   │
│                              │                                  │
└──────────────────────────────┼──────────────────────────────────┘
                               │
                ┌──────────────┼──────────────┐
                │              │              │
        ┌───────▼──────┐ ┌────▼──────┐ ┌────▼──────┐
        │  Cluster A   │ │ Cluster B │ │ Cluster C │
        │ ┌──────────┐ │ │┌─────────┐│ │┌─────────┐│
        │ │fleet-    │ │ ││fleet-   ││ ││fleet-   ││
        │ │agent     │ │ ││agent    ││ ││agent    ││
        │ └──────────┘ │ │└─────────┘│ │└─────────┘│
        └──────────────┘ └───────────┘ └───────────┘
```

### Core Components

#### 1. Fleet Controller

The brain of the system running in the management cluster:

- **GitRepo Reconciliation**: Watches Git repositories for changes and creates Bundles
- **Bundle Management**: Converts all resources (YAML, Helm, Kustomize) into Helm charts
- **Cluster Management**: Tracks registered clusters and their capabilities
- **Target Selection**: Determines which clusters should receive which bundles based on selectors
- **Status Aggregation**: Collects and presents deployment status across all clusters

#### 2. Fleet GitJob

A specialized component for Git operations:

- **Repository Polling**: Monitors Git repositories for new commits
- **Multi-Source Support**: Handles GitHub, GitLab, Bitbucket, and generic Git servers
- **Authentication**: Manages SSH keys, tokens, and basic auth credentials
- **Webhook Integration**: Optionally receives push notifications for faster updates

#### 3. Fleet HelmOps

Handles advanced Helm and OCI operations:

- **OCI Registry Support**: Pulls and scans images from OCI registries
- **Image Scanning**: Monitors container registries for new image tags
- **Automated Updates**: Can automatically update deployments when new images are available

#### 4. Fleet Agent

Lightweight agent deployed to each managed cluster:

- **Bundle Deployment**: Applies Helm charts to the local cluster
- **Status Reporting**: Reports deployment status back to the controller
- **Drift Detection**: Monitors for configuration drift
- **Resource Monitoring**: Tracks health of deployed resources

### Custom Resource Definitions (CRDs)

Fleet introduces several Kubernetes CRDs that form its API:

#### GitRepo
Defines a Git repository to watch and deploy from:
```yaml
apiVersion: fleet.cattle.io/v1alpha1
kind: GitRepo
spec:
  repo: https://github.com/example/repo
  branch: main
  paths: ["./charts"]
  targets: [...]
```

#### Bundle
Internal representation of a deployment unit (auto-generated from GitRepo):
- Contains processed Helm charts
- Includes target cluster selectors
- Tracks deployment options and dependencies

#### Cluster
Represents a registered downstream cluster:
- Cluster labels for targeting
- Connection credentials
- Agent status and version

#### ClusterGroup
Logical grouping of clusters for easier targeting:
- Cluster selectors
- Shared deployment configurations

#### BundleDeployment
Represents a Bundle deployed to a specific Cluster:
- Deployment status per cluster
- Resource state tracking
- Helm release information

## Key Features

### 1. Universal Source Support

Fleet transforms everything into Helm charts internally, providing consistency regardless of source:

- **Raw Kubernetes YAML**: Directly from Git repositories
- **Helm Charts**: From Git, Helm repos, or OCI registries
- **Kustomize**: With full overlay support
- **Mixed Combinations**: Use all three in the same repository

### 2. Scale-Oriented Design

Built from the ground up for massive scale:

- **Efficient Reconciliation**: Optimized controllers with sharding support
- **Batch Operations**: Deploy to thousands of clusters simultaneously
- **Selective Deployment**: Target specific clusters using labels and expressions
- **Resource Optimization**: Minimal agent footprint on downstream clusters

### 3. Multi-Cluster Targeting

Sophisticated targeting system for flexible deployments:

```yaml
targets:
  - name: production
    clusterSelector:
      matchLabels:
        env: production
  - name: dev-us
    clusterSelector:
      matchExpressions:
        - key: region
          operator: In
          values: ["us-east", "us-west"]
        - key: env
          operator: In
          values: ["dev"]
```

### 4. Advanced Deployment Options

Fine-grained control over how resources are deployed:

- **Namespacing**: Force all resources into specific namespaces
- **Value Overlays**: Per-cluster or per-group value customization
- **Diff Strategies**: Control what changes trigger updates
- **Helm Options**: Full access to Helm capabilities (atomic, wait, timeout, etc.)
- **Ordering**: Define deployment dependencies and sequencing

### 5. Comprehensive Status Tracking

Real-time visibility into deployment state:

- **Per-Cluster Status**: Detailed status for each cluster deployment
- **Resource-Level Tracking**: State of individual Kubernetes resources
- **Aggregated Views**: Summary status across all clusters
- **Conditions**: Rich condition types for troubleshooting
- **Metrics**: Prometheus metrics for monitoring and alerting

### 6. GitOps Best Practices

Native GitOps implementation:

- **Declarative Configuration**: All state defined in Git
- **Automatic Synchronization**: Continuous reconciliation
- **Drift Detection**: Identifies manual changes to deployed resources
- **Version Control**: Full deployment history via Git
- **Rollback Capability**: Easy reversion to previous commits

### 7. Security and Multi-Tenancy

Enterprise-ready security features:

- **RBAC Integration**: Kubernetes-native access control
- **Namespace Isolation**: Workspaces for team separation
- **Secret Management**: Secure credential handling for Git and Helm repos
- **TLS Support**: Encrypted communication between components
- **Cluster Registration Tokens**: Secure cluster enrollment

### 8. Fleet Managing Fleet

Unique capability for hierarchical deployments:

- Fleet can manage other Fleet installations
- Enables scenarios like Rancher managing Rancher
- Multiple fleet-agent deployments per cluster for different management layers
- Critical for hosted platforms and managed service providers

## What Makes Fleet Stand Out

### 1. **Centralized Intelligence, Distributed Execution**

Unlike tools that run complex logic on every cluster, Fleet concentrates intelligence in the management cluster. This provides:
- Superior observability and debugging
- Reduced resource consumption on managed clusters
- Consistent behavior across all deployments
- Easier upgrades and maintenance

### 2. **Helm as the Universal Engine**

By converting everything to Helm internally, Fleet provides:
- Consistent deployment mechanics
- Built-in rollback capabilities
- Release tracking and history
- Proven stability and reliability
- Full Helm ecosystem compatibility

### 3. **True Multi-Cluster Scale**

Purpose-built for environments with:
- Hundreds or thousands of clusters
- Tens of thousands of deployments
- Multiple teams and tenants
- Diverse cluster configurations and locations

### 4. **Flexible and Unopinionated**

Works with your existing tools and workflows:
- No required repository structure
- Support for any Git provider
- Compatible with existing Helm charts
- Integrates with existing CI/CD pipelines
- Works standalone or integrated with Rancher

### 5. **Production-Hardened**

Built on proven technologies:
- **Wrangler**: Rancher's battle-tested Kubernetes controller framework
- **Helm**: Industry-standard package manager
- **Go**: Efficient, reliable runtime
- Used in production by Rancher for managing customer clusters

### 6. **Comprehensive Observability**

Deep insights into deployment state:
- Resource-level status tracking
- Cross-cluster aggregation
- Prometheus metrics integration
- Detailed condition reporting
- Performance profiling via pprof

## Technical Design Highlights

### Controller Architecture

Fleet uses the **controller-runtime** pattern with several specialized controllers:

- **GitRepo Controller**: Monitors Git repos and creates Bundles
- **Bundle Controller**: Manages bundle lifecycle and targeting
- **BundleDeployment Controller**: Tracks per-cluster deployments
- **Cluster Controller**: Handles cluster registration and status
- **ClusterGroup Controller**: Manages logical cluster groupings
- **Content Controller**: Processes and validates resources
- **Image Scan Controller**: Monitors OCI registries for updates

### Reconciliation Strategy

Efficient reconciliation optimized for scale:

1. **Event-Driven**: React to changes via Kubernetes watches
2. **Periodic Sync**: Configurable intervals for drift detection
3. **Sharding Support**: Distribute load across multiple controller instances
4. **Rate Limiting**: Prevent overload during mass updates
5. **Exponential Backoff**: Handle transient failures gracefully

### State Management

All state stored in Kubernetes:

- **No External Database**: Kubernetes API server is the source of truth
- **CRDs for Everything**: Resources, state, and configuration
- **Status Subresources**: Optimized status updates
- **Owner References**: Automatic garbage collection

### Agent Communication

Agents communicate with the controller via Kubernetes API:

- **Pull-Based Model**: Agents fetch BundleDeployments
- **Status Updates**: Agents report status via CRD status fields
- **Service Account Auth**: Kubernetes-native authentication
- **Minimal Privileges**: Agents run with least-privilege RBAC

## Package Structure

```
fleet/
├── cmd/                      # Binary entrypoints
│   ├── fleetcontroller/     # Management cluster controller
│   ├── fleetagent/          # Downstream cluster agent
│   ├── fleetcli/            # CLI tool for Fleet operations
│   └── codegen/             # Code generation utilities
├── pkg/
│   ├── apis/                # CRD definitions and API types
│   ├── git/                 # Git operations and cloning
│   ├── durations/           # Time and duration utilities
│   └── version/             # Version information
├── internal/
│   ├── cmd/                 # Command implementations
│   │   ├── controller/      # Controller reconciliation logic
│   │   └── agent/           # Agent logic
│   ├── bundlereader/        # Parse and process bundles
│   ├── content/             # Resource processing
│   ├── helmdeployer/        # Helm deployment engine
│   ├── manifest/            # Kubernetes manifest handling
│   ├── metrics/             # Prometheus metrics
│   └── resourcestatus/      # Resource state tracking
├── charts/                   # Helm charts for Fleet itself
│   ├── fleet/               # Main Fleet chart
│   ├── fleet-agent/         # Agent chart
│   └── fleet-crd/           # CRD chart
└── docs/                     # Documentation
```

## Performance Characteristics

Fleet is designed for performance at scale:

- **Minimal Memory Footprint**: Agent uses <100MB RAM in typical deployments
- **Efficient CPU Usage**: Event-driven architecture minimizes CPU consumption
- **Network Optimization**: Batched status updates and compressed payloads
- **Concurrent Operations**: Parallel deployment to multiple clusters
- **Caching**: Intelligent caching of Git repos and processed bundles

## Integration Points

Fleet integrates seamlessly with the Kubernetes ecosystem:

- **Rancher**: First-class integration as required component in v2.6+
- **Prometheus**: Native metrics for monitoring
- **Kubernetes RBAC**: Full support for access control
- **GitOps Providers**: Works with GitHub, GitLab, Bitbucket, and more
- **Helm Repositories**: Public and private Helm repos
- **OCI Registries**: Docker Hub, Harbor, ECR, GCR, ACR, and others
- **Secret Management**: Kubernetes secrets for credentials

## Conclusion

Fleet represents a sophisticated, production-ready GitOps platform purpose-built for multi-cluster Kubernetes management at scale. Its unique architecture of centralized intelligence with lightweight agents, universal Helm-based deployment engine, and flexible targeting system make it exceptionally well-suited for organizations managing large fleets of Kubernetes clusters. Whether you're running a single cluster or thousands, Fleet provides the control, visibility, and reliability needed for modern cloud-native deployments.
