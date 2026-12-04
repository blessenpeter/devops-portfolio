# DevOps portfolio

Hands-on AWS and DevOps projects: infrastructure as code, CI/CD, containers and Kubernetes. Each folder has its own README with the steps to run it and the results of testing it.

## Projects

| Project | What it shows |
|---|---|
| [docker/my-web](docker/my-web) | Custom nginx image: Dockerfile, build and tag, port mapping, release and rollback |
| [docker/postgres-volume](docker/postgres-volume) | PostgreSQL on a named Docker volume: data survives container replacement; mount checked with docker inspect |
| [docker/compose-postgres-adminer](docker/compose-postgres-adminer) | Two-service Compose app: PostgreSQL 18 + Adminer; DB reached by service name, only the UI is published, named volume, password kept out of Git via `.env` |
| [aws/s3-prefix-least-privilege](aws/s3-prefix-least-privilege) | IAM policy limiting S3 read access to one key prefix; bucket vs object ARNs; three IAM policy simulator tests (implicit deny vs explicit allow) |
| [terraform/vpc-basic](terraform/vpc-basic) | AWS VPC rebuilt in Terraform: public/private subnets, IGW, route tables (9 resources); dependency graph from references, plan/apply/destroy, drift detected and corrected; lock file committed; state migrated from local to the S3 remote backend; now built through the reusable VPC module |
| [terraform/vpc-web-server](terraform/vpc-web-server) | EC2 web server in Terraform: security group with separate ingress/egress rules (explicit egress), Amazon Linux 2023 AMI found by a data source, nginx installed by user_data, public URL as an output; saved plan applied, `depends_on` for a hidden dependency, tested with curl (HTTP 200), destroyed |
| [terraform/state-bootstrap](terraform/state-bootstrap) | Terraform remote state: bootstrap project creates a versioned, encrypted, private S3 state bucket (`prevent_destroy`); vpc-basic migrated with `init -migrate-state` (plan: no changes); S3 native locking shown blocking a second run; old state versions listed for rollback |
| [terraform/modules/vpc](terraform/modules/vpc) | Reusable Terraform VPC module: inputs as variables, results as outputs, no provider or backend inside; vpc-basic calls it with one `module` block (resources addressed `module.vpc.*`); verified with init, plan, apply, outputs and destroy |
| [.github/workflows](.github/workflows) | CI/CD with GitHub Actions: every pull request runs `terraform fmt -check`, `validate` and `plan` against AWS; logs in with OIDC (short-lived credentials, no stored keys) through a read-only IAM role that trusts only this repo's pull requests; `main` protected by a ruleset (pull request + passing check required, no force pushes or deletion) |
| [kubernetes/kind-web-app](kubernetes/kind-web-app) | Kubernetes Deployment and Service on local kind clusters: nginx manifest with 5 replicas and CPU/memory requests and limits; self-healing shown by deleting a pod, scaling by changing `replicas`, and a rolling update to a new image version; on a three-node cluster (one control-plane node, two workers): a worker node stopped and its pods recreated on the remaining worker after the default five-minute toleration, the control-plane `NoSchedule` taint, and a rollback with `kubectl rollout undo` to the ReplicaSet kept at 0; a ClusterIP Service in front of the pods, reached by name from another pod, with its endpoints updated when a pod is replaced while the Service address stays the same |
| [ansible/python-version-manager](ansible/python-version-manager) | Ansible playbook that sets the default Python version on macOS through pyenv: Homebrew and pyenv installs made idempotent with `creates` and `when`, shell set-up written to `~/.zshrc` with `blockinfile`, requested version validated with `assert` before any change; upgrade, downgrade, `changed=0` on a second run and a rejected invalid version shown with screenshots |
| [terraform/vpc-nat-two-az](terraform/vpc-nat-two-az) | VPC across two Availability Zones in Terraform (21 resources): two public and two private subnets, internet gateway, NAT gateway with an Elastic IP for outbound traffic from the private subnets, separate public and private route tables; web server with HTTP open and SSH limited to one address range passed in as a variable; planned, applied, checked and destroyed |

## How this repository is run

- Every change reaches `main` through a pull request. A ruleset requires the CI check to pass first and blocks direct pushes.
- CI logs in to AWS with OIDC and short-lived credentials. No access keys are stored in GitHub, and the CI role is read-only.
- Infrastructure is defined in Terraform, with remote state in S3 (versioned, encrypted and locked).
- Access follows least privilege, for IAM policies and for the CI role.
- Each project is tested, the results are recorded in its README, and cloud resources are destroyed afterwards.

## Roadmap

- Kubernetes: manifest checks in CI
- Helm and Argo CD for GitOps deployments, then Amazon EKS built with Terraform
- Monitoring with Prometheus and Grafana
- Security scanning in the pipeline
- An AI agent on AWS, built in Python and run with the same CI/CD and monitoring as any other service
