# Terraform + Ansible + Kubernetes Monorepo Structure

This document outlines two proposed directory structures for managing infrastructure as code in a monorepo setup using Terraform, Ansible, and Kubernetes.

SME/Startups are more aligned with Proposal 1
Enterprises, as well as GitOps workflows, are more aligned with Proposal 2

---

## Proposal 1: Environment-Centric Structure

This approach organizes by environment first, keeping all related configurations together.

```
infrastructure/
├── terraform/
│   ├── modules/                    # Reusable Terraform modules
│   │   ├── vpc/
│   │   │   ├── main.tf
│   │   │   ├── variables.tf
│   │   │   └── outputs.tf
│   │   ├── eks/                    # or gke/, aks/
│   │   │   ├── main.tf
│   │   │   ├── variables.tf
│   │   │   └── outputs.tf
│   │   ├── rds/
│   │   ├── s3/
│   │   └── iam/
│   │
│   ├── environments/               # Environment-specific configs
│   │   ├── dev/
│   │   │   ├── main.tf
│   │   │   ├── variables.tf
│   │   │   ├── outputs.tf
│   │   │   ├── backend.tf
│   │   │   └── terraform.tfvars
│   │   ├── staging/
│   │   │   ├── main.tf
│   │   │   ├── variables.tf
│   │   │   ├── outputs.tf
│   │   │   ├── backend.tf
│   │   │   └── terraform.tfvars
│   │   └── prod/
│   │       ├── main.tf
│   │       ├── variables.tf
│   │       ├── outputs.tf
│   │       ├── backend.tf
│   │       └── terraform.tfvars
│   │
│   └── global/                     # Shared infra (DNS, IAM, etc.)
│       ├── main.tf
│       ├── variables.tf
│       └── backend.tf
│
├── ansible/
│   ├── inventories/
│   │   ├── dev/
│   │   │   ├── hosts.yml
│   │   │   └── group_vars/
│   │   │       ├── all.yml
│   │   │       └── kubernetes.yml
│   │   ├── staging/
│   │   │   ├── hosts.yml
│   │   │   └── group_vars/
│   │   └── prod/
│   │       ├── hosts.yml
│   │       └── group_vars/
│   │
│   ├── playbooks/
│   │   ├── cluster-setup.yml
│   │   ├── deploy-app.yml
│   │   ├── security-hardening.yml
│   │   └── monitoring-setup.yml
│   │
│   ├── roles/
│   │   ├── common/
│   │   │   ├── tasks/
│   │   │   ├── handlers/
│   │   │   ├── templates/
│   │   │   ├── files/
│   │   │   ├── vars/
│   │   │   └── defaults/
│   │   ├── kubernetes/
│   │   ├── monitoring/
│   │   └── logging/
│   │
│   └── ansible.cfg
│
├── kubernetes/
│   ├── base/                       # Kustomize base configs
│   │   ├── deployments/
│   │   │   └── app-deployment.yaml
│   │   ├── services/
│   │   │   └── app-service.yaml
│   │   ├── configmaps/
│   │   ├── secrets/
│   │   └── kustomization.yaml
│   │
│   ├── overlays/                   # Environment overrides
│   │   ├── dev/
│   │   │   ├── kustomization.yaml
│   │   │   └── patches/
│   │   ├── staging/
│   │   │   ├── kustomization.yaml
│   │   │   └── patches/
│   │   └── prod/
│   │       ├── kustomization.yaml
│   │       └── patches/
│   │
│   └── helm-charts/                # Custom Helm charts
│       └── my-app/
│           ├── Chart.yaml
│           ├── values.yaml
│           ├── values-dev.yaml
│           ├── values-staging.yaml
│           ├── values-prod.yaml
│           └── templates/
│
├── scripts/
│   ├── bootstrap.sh                # Initial setup
│   ├── deploy.sh
│   ├── destroy.sh
│   └── rotate-secrets.sh
│
├── .github/
│   └── workflows/
│       ├── terraform-plan.yml
│       ├── terraform-apply.yml
│       ├── ansible-lint.yml
│       └── k8s-validate.yml
│
├── docs/
│   ├── architecture.md
│   ├── getting-started.md
│   └── runbooks/
│       ├── disaster-recovery.md
│       └── scaling.md
│
├── Makefile                        # Common commands
├── .gitignore
├── .pre-commit-config.yaml
└── README.md
```

### Pros
- Clear separation between provisioning (Terraform), configuration (Ansible), and deployment (K8s)
- Easy to understand workflow progression
- Familiar structure for teams experienced with each tool individually

### Cons
- Cross-environment changes require touching multiple directories
- May lead to duplication if not careful with modules/roles

---

## Proposal 2: Component-Centric Structure (Terragrunt-Style)

This approach organizes by infrastructure component, with environments as subdirectories. Better suited for larger teams and complex infrastructures.

```
infrastructure/
├── live/                           # Live infrastructure definitions
│   ├── _envcommon/                 # Shared configurations across envs
│   │   ├── vpc.hcl
│   │   ├── eks.hcl
│   │   └── rds.hcl
│   │
│   ├── dev/
│   │   ├── env.hcl                 # Environment-wide variables
│   │   ├── account.hcl
│   │   ├── networking/
│   │   │   └── vpc/
│   │   │       └── terragrunt.hcl
│   │   ├── compute/
│   │   │   └── eks/
│   │   │       └── terragrunt.hcl
│   │   ├── data/
│   │   │   ├── rds/
│   │   │   │   └── terragrunt.hcl
│   │   │   └── redis/
│   │   │       └── terragrunt.hcl
│   │   └── kubernetes/
│   │       ├── namespaces/
│   │       ├── ingress/
│   │       └── monitoring/
│   │
│   ├── staging/
│   │   ├── env.hcl
│   │   ├── account.hcl
│   │   ├── networking/
│   │   ├── compute/
│   │   ├── data/
│   │   └── kubernetes/
│   │
│   └── prod/
│       ├── env.hcl
│       ├── account.hcl
│       ├── networking/
│       ├── compute/
│       ├── data/
│       └── kubernetes/
│
├── modules/                        # Reusable Terraform modules
│   ├── networking/
│   │   └── vpc/
│   │       ├── main.tf
│   │       ├── variables.tf
│   │       ├── outputs.tf
│   │       └── README.md
│   ├── compute/
│   │   ├── eks/
│   │   └── ec2/
│   ├── data/
│   │   ├── rds/
│   │   └── redis/
│   └── security/
│       ├── iam/
│       └── security-groups/
│
├── ansible/
│   ├── inventories/
│   │   ├── dev.aws_ec2.yml         # Dynamic inventory from AWS
│   │   ├── staging.aws_ec2.yml
│   │   └── prod.aws_ec2.yml
│   │
│   ├── playbooks/
│   │   ├── site.yml                # Master playbook
│   │   ├── cluster/
│   │   │   ├── setup.yml
│   │   │   └── upgrade.yml
│   │   ├── security/
│   │   │   ├── hardening.yml
│   │   │   └── patch.yml
│   │   └── observability/
│   │       ├── monitoring.yml
│   │       └── logging.yml
│   │
│   ├── roles/
│   │   ├── requirements.yml        # Galaxy dependencies
│   │   ├── common/
│   │   ├── docker/
│   │   ├── kubernetes-node/
│   │   ├── prometheus/
│   │   └── fluentd/
│   │
│   ├── group_vars/
│   │   ├── all/
│   │   │   ├── vars.yml
│   │   │   └── vault.yml           # Encrypted secrets
│   │   ├── dev.yml
│   │   ├── staging.yml
│   │   └── prod.yml
│   │
│   ├── host_vars/
│   │
│   ├── filter_plugins/
│   ├── library/                    # Custom modules
│   └── ansible.cfg
│
├── kubernetes/
│   ├── apps/                       # Application manifests
│   │   ├── app-a/
│   │   │   ├── base/
│   │   │   │   ├── deployment.yaml
│   │   │   │   ├── service.yaml
│   │   │   │   ├── hpa.yaml
│   │   │   │   └── kustomization.yaml
│   │   │   └── overlays/
│   │   │       ├── dev/
│   │   │       ├── staging/
│   │   │       └── prod/
│   │   └── app-b/
│   │       ├── base/
│   │       └── overlays/
│   │
│   ├── platform/                   # Platform components
│   │   ├── cert-manager/
│   │   ├── external-dns/
│   │   ├── ingress-nginx/
│   │   ├── prometheus-stack/
│   │   └── argocd/
│   │
│   ├── policies/                   # OPA/Kyverno policies
│   │   ├── pod-security/
│   │   ├── network-policies/
│   │   └── resource-quotas/
│   │
│   └── helm-values/                # Helm value files per env
│       ├── dev/
│       ├── staging/
│       └── prod/
│
├── ci-cd/
│   ├── .github/
│   │   └── workflows/
│   │       ├── terraform-pr.yml
│   │       ├── terraform-apply.yml
│   │       ├── ansible-lint.yml
│   │       ├── k8s-validate.yml
│   │       └── security-scan.yml
│   │
│   ├── jenkins/                    # Alternative: Jenkins pipelines
│   │   └── Jenkinsfile
│   │
│   └── argocd/                     # GitOps app definitions
│       ├── projects/
│       └── applications/
│
├── scripts/
│   ├── bootstrap/
│   │   ├── init-backend.sh
│   │   └── setup-workstation.sh
│   ├── operations/
│   │   ├── backup-etcd.sh
│   │   ├── rotate-certs.sh
│   │   └── scale-nodes.sh
│   └── utilities/
│       ├── generate-kubeconfig.sh
│       └── sync-secrets.sh
│
├── tests/
│   ├── terraform/
│   │   └── terratest/
│   ├── ansible/
│   │   └── molecule/
│   └── kubernetes/
│       └── conftest/
│
├── docs/							# always markdown for onboarding new devs!
│   ├── architecture/
│   │   ├── diagrams/
│   │   └── decisions/              # ADRs
│   ├── runbooks/
│   └── onboarding/
│
├── terragrunt.hcl                  # Root Terragrunt config
├── Makefile
├── .gitignore
├── .pre-commit-config.yaml
├── .editorconfig
└── README.md
```

### Pros
- Better scalability for large infrastructures
- Terragrunt enables DRY configurations and dependency management
- Clearer component ownership for platform teams
- Built-in support for GitOps with ArgoCD structure (inspired by OpenShift)

### Cons
- Steeper learning curve
- Requires Terragrunt knowledge
- More complex directory navigation

---

## Comparison Table

| Aspect | Proposal 1 (Environment-Centric) | Proposal 2 (Component-Centric) |
|--------|----------------------------------|--------------------------------|
| **Best For** | Small-medium teams, simpler infra | Large teams, complex multi-account setups |
| **Learning Curve** | Lower | Higher |
| **DRY Principle** | Modules + roles | Terragrunt + includes |
| **Dependency Management** | Manual | Terragrunt dependency blocks |
| **GitOps Ready** | Basic | Native ArgoCD structure |
| **Testing** | Ad-hoc | Dedicated test directory |
| **CI/CD** | Single workflow dir | Flexible multi-tool support |

---

## Sample Configuration Files

### Makefile (Common Commands)

```makefile
.PHONY: init plan apply destroy configure deploy

# Default environment
ENV ?= dev
REGION ?= ap-southeast-1

# Terraform commands
tf-init:
	cd terraform/environments/$(ENV) && terraform init

tf-plan:
	cd terraform/environments/$(ENV) && terraform plan -out=tfplan

tf-apply:
	cd terraform/environments/$(ENV) && terraform apply tfplan

tf-destroy:
	cd terraform/environments/$(ENV) && terraform destroy

# Ansible commands
ansible-lint:
	cd ansible && ansible-lint playbooks/

configure:
	cd ansible && ansible-playbook -i inventories/$(ENV) playbooks/cluster-setup.yml

configure-check:
	cd ansible && ansible-playbook -i inventories/$(ENV) playbooks/cluster-setup.yml --check

# Kubernetes commands
k8s-validate:
	kubectl kustomize kubernetes/overlays/$(ENV) | kubeval --strict

k8s-deploy:
	kubectl apply -k kubernetes/overlays/$(ENV)

k8s-diff:
	kubectl diff -k kubernetes/overlays/$(ENV)

# Combined workflows
bootstrap: tf-init tf-plan tf-apply configure
	@echo "Infrastructure bootstrapped for $(ENV)"

full-deploy: tf-apply configure k8s-deploy
	@echo "Full deployment completed for $(ENV)"

# Utility commands
fmt:
	terraform fmt -recursive terraform/
	ansible-lint --write ansible/

validate:
	cd terraform/environments/$(ENV) && terraform validate
	cd ansible && ansible-playbook --syntax-check playbooks/*.yml

clean:
	find . -name "*.tfplan" -delete
	find . -name ".terraform" -type d -exec rm -rf {} +
```

### .gitignore

```gitignore
# Terraform
*.tfstate
*.tfstate.*
*.tfplan
.terraform/
.terraform.lock.hcl
crash.log
override.tf
override.tf.json
*_override.tf
*_override.tf.json
*.auto.tfvars

# Ansible
*.retry
ansible/roles/galaxy/

# Kubernetes
*.kubeconfig

# Secrets (never commit!)
*.pem
*.key
**/secrets.yml
**/vault.yml
!**/secrets.yml.example

# IDE
.idea/
.vscode/
*.swp
*.swo

# OS
.DS_Store
Thumbs.db

# Logs
*.log
logs/

# Local env files
.env
.env.*
!.env.example
```

### .pre-commit-config.yaml

```yaml
repos:
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v4.5.0
    hooks:
      - id: trailing-whitespace
      - id: end-of-file-fixer
      - id: check-yaml
        args: ['--unsafe']
      - id: check-added-large-files
      - id: detect-private-key
      - id: check-merge-conflict

  - repo: https://github.com/antonbabenko/pre-commit-terraform
    rev: v1.86.0
    hooks:
      - id: terraform_fmt
      - id: terraform_validate
      - id: terraform_docs
        args:
          - --hook-config=--path-to-file=README.md
          - --hook-config=--add-to-existing-file=true
          - --hook-config=--create-file-if-not-exist=true
      - id: terraform_tflint
      - id: terraform_trivy

  - repo: https://github.com/ansible/ansible-lint
    rev: v6.22.1
    hooks:
      - id: ansible-lint
        files: \.(yaml|yml)$
        exclude: ^kubernetes/

  - repo: https://github.com/hadolint/hadolint
    rev: v2.12.0
    hooks:
      - id: hadolint-docker
```

---

## Workflow Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                        Development Workflow                          │
└─────────────────────────────────────────────────────────────────────┘

    ┌──────────┐      ┌──────────┐      ┌──────────┐      ┌──────────┐
    │  Code    │ ──▶  │   PR     │ ──▶  │  Review  │ ──▶  │  Merge   │
    │  Change  │      │ Created  │      │ & Tests  │      │  to Main │
    └──────────┘      └──────────┘      └──────────┘      └──────────┘
                            │                                   │
                            ▼                                   ▼
                    ┌──────────────┐                    ┌──────────────┐
                    │ CI Pipeline  │                    │ CD Pipeline  │
                    │ - tf plan    │                    │ - tf apply   │
                    │ - lint       │                    │ - ansible    │
                    │ - validate   │                    │ - k8s deploy │
                    └──────────────┘                    └──────────────┘

┌─────────────────────────────────────────────────────────────────────┐
│                      Infrastructure Flow                             │
└─────────────────────────────────────────────────────────────────────┘

    ┌──────────────┐     ┌──────────────┐     ┌──────────────┐
    │  Terraform   │ ──▶ │   Ansible    │ ──▶ │  Kubernetes  │
    │              │     │              │     │              │
    │ - VPC        │     │ - OS Config  │     │ - Apps       │
    │ - EKS/GKE    │     │ - Security   │     │ - Services   │
    │ - RDS        │     │ - Packages   │     │ - Ingress    │
    │ - IAM        │     │ - Agents     │     │ - Monitoring │
    └──────────────┘     └──────────────┘     └──────────────┘
          │                    │                    │
          │                    │                    │
          ▼                    ▼                    ▼
    ┌─────────────────────────────────────────────────────────┐
    │                  State Management                        │
    │  - S3 + DynamoDB (Terraform)                            │
    │  - Git (Ansible + K8s manifests)                        │
    │  - ArgoCD (GitOps sync state)                           │
    └─────────────────────────────────────────────────────────┘
```

---

## Recommendations

### For NUS-ISS Teaching Context

For educational purposes, **Proposal 1** is recommended because:

1. **Clearer learning progression** - Students can understand each tool's role independently
2. **Lower cognitive load** - Simpler directory structure to navigate
3. **Easier demonstrations** - Commands map directly to folders
4. **Industry-standard** - Many organizations use this pattern

### For Production Environments

Consider **Proposal 2** when:

1. Managing multiple AWS accounts or GCP projects
2. Team size exceeds 5-10 engineers
3. Infrastructure spans 50+ resources
4. Strict compliance requirements exist
5. Full GitOps adoption is planned

---

## Additional Resources

- [Terraform Best Practices](https://www.terraform-best-practices.com/)
- [Ansible Best Practices](https://docs.ansible.com/ansible/latest/tips_tricks/ansible_tips_tricks.html)
- [Kustomize Documentation](https://kustomize.io/)
- [Terragrunt Documentation](https://terragrunt.gruntwork.io/)
- [ArgoCD Getting Started](https://argo-cd.readthedocs.io/)
