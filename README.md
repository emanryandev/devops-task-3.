# DevOps Task 3: Infrastructure as Code with Terraform and Docker

Terraform exercise that provisions a local Docker container running Nginx with the
`kreuzwerker/docker` provider.

## Provisioning diagram

<p align="center"><img src="docs/diagrams/devops_task3_terraform.png" alt="Terraform Docker provisioning" width="478"></p>

## Repository contents

| Path | Purpose |
|---|---|
| `main.tf` | Terraform configuration (provider, image and container resources) |
| `.terraform.lock.hcl` | Provider lock file |
| `execution_logs.txt` | Recorded `terraform init`, `plan` and `apply` output |
| `terraform.tfstate` | Local state from the exercise run |

## Resources declared in `main.tf`

- `docker_image.nginx_image`: pulls `nginx:latest`
- `docker_container.nginx_server`: container `devops_task_3_container`, mapping host port `8080`
  to container port `80`

## Usage

```bash
terraform init
terraform plan
terraform apply
# open http://localhost:8080
terraform destroy
```

## Notes

- The configuration targets the local Docker engine.
- `terraform.tfstate` in this repository is from the exercise environment; do not reuse it with
  another Docker host.
