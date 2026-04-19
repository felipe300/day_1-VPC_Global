# VPC Global & Bastion Host (GCP + Terraform + Ansible)

## Descripción

Este proyecto implementa una arquitectura básica pero fundamental en la nube utilizando **Google Cloud Platform (GCP)**, enfocada en buenas prácticas de red y acceso seguro.

La infraestructura es creada con **Terraform** (Infraestructura como Código) y configurada con **Ansible**, incluyendo:

- Red VPC personalizada
- Subredes
- Máquina virtual bastion (jump host)
- Acceso seguro vía SSH
- Configuración automatizada post-provisionamiento

## Arquitectura

```txt
            Internet
                │
                ▼
        ┌────────────────┐
        │ Bastion Host   │  (VM pública)
        └────────────────┘
                │
                ▼
        ┌────────────────┐
        │ Private Network│
        │ (Subredes VPC) │
        └────────────────┘
```

### Componentes principales:

- VPC global
- Subred(es)
- Bastion Host (Compute Engine)
- Reglas de firewall
- Acceso SSH controlado

## Tecnologías utilizadas

- **Terraform** → provisión de infraestructura
- **Ansible** → configuración automática
- **GCP Compute Engine** → máquinas virtuales
- **GCP VPC** → red privada

## Requisitos

Antes de comenzar:

- Cuenta en GCP
- `gcloud` CLI configurado
- Terraform >= 1.x
- Ansible
- SSH key configurada

## Estructura del proyecto

```sh
.
├── terraform/
│ ├── main.tf
│ ├── variables.tf
│ ├── outputs.tf
│
├── ansible/
│ ├── inventory
│ ├── playbook.yml
│
├── README.md
```

## Despliegue

### 1. Clonar repositorio

```bash
git clone https://github.com/tu-usuario/tu-repo.git
cd tu-repo
```

### 2. Iniciar Terraform

```bash
cd terraform
terraform init
```

### 3. Aplicar Infraestructura

```sh
terraform apply
```

Esto creará:

- VPC
- Subred
- Bastion host
- Reglas de firewall

### 4. Configurar con Ansible

Una vez creada la infraestructura:

```sh
cd ../ansible
ansible-playbook -i inventory playbook.yml
```

## Seguridad

Este proyecto implementa buenas prácticas básicas:

- Uso de Bastion Host para acceso a red privada
- Restricción de acceso SSH
- Separación de red pública y privada
- Infraestructura declarativa (IaC)

## Objetivos de aprendizaje

Este proyecto demuestra:

- Diseño de redes en GCP
- Uso de Terraform en entornos reales
- Automatización con Ansible
- Conceptos de seguridad cloud (bastion host)
- Infraestructura reproducible

## Conceptos clave

- VPC (Virtual Private Cloud)
- Bastion Host (Jump Server)
- Infraestructura como código (IaC)
- Automatización de configuración
- Seguridad en redes cloud

## Posibles mejoras

- Agregar subred privada con instancias internas
- Implementar VPN o IAP en lugar de SSH público
- Integrar CI/CD (GitHub Actions)
- Uso de módulos Terraform
- Hardening del bastion host

## Licencia

MIT

## Autor

Felipe Gutierrez
