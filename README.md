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
├── cleanup
├── README.md
```

## Despliegue

### 1. Clonar repositorio

```bash
git clone https://github.com/tu-usuario/tu-repo.git
cd tu-repo
```

### 2. Instalar `gcloud`

```sh
# actualizar paquetes
sudo apt update && sudo apt upgrade -y

# Instalar dependencias
sudo apt install apt-transport-https ca-certificates gnupg curl -y

# Agregar repositorio de Google Cloud
echo "deb [signed-by=/usr/share/keyrings/cloud.google.gpg] https://packages.cloud.google.com/apt cloud-sdk main" | sudo tee /etc/apt/sources.list.d/google-cloud-sdk.list

# Agregar clave GPG
curl https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo gpg --dearmor -o /usr/share/keyrings/cloud.google.gpg

# Instalar gcloud
sudo apt update
sudo apt install google-cloud-cli -y

# Verificar instalación
gcloud version

# Inicializar configuración
gcloud init
```

Esto te permitirá:

- Iniciar sesión con tu cuenta GCP
- Seleccionar proyecto
- Configurar región/zone

### 3. Iniciar Terraform

```bash
# Actualizar sistema
sudo apt update && sudo apt upgrade -y

# Instalar dependencias
sudo apt install -y gnupg software-properties-common curl

# Agregar la clave GPG de HashiCorp
curl -fsSL https://apt.releases.hashicorp.com/gpg | \
sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg

# Agregar el repositorio oficial
echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] \
https://apt.releases.hashicorp.com $(lsb_release -cs) main" | \
sudo tee /etc/apt/sources.list.d/hashicorp.list

# Instalar Terraform
sudo apt update
sudo apt install terraform -y

# Verificar instalación
terraform -version

# Dentro de tu proyecto
mkdir terraform && cd $_
terraform init
```

Revisa la correcta instalación de terraform dependiendo de tu sistema operativo. Mira la documentación oficial de HashiCorp.

### 4. Aplicar Infraestructura

```sh
terraform apply
```

Esto creará:

- VPC
- Subred
- Bastion host
- Reglas de firewall

### 5. Configurar con Ansible

Una vez creada la infraestructura:

```sh
cd ../ansible
ansible-playbook -i inventory playbook.yml
```

### Limpieza del entorno (Cleanup)

Para evitar costos innecesarios y mantener un entorno limpio, este proyecto incluye un script de limpieza que elimina todos los recursos creados.

**Ejecutar cleanup**

```sh
./cleanup
```

_Dale permisos de ejecución: `chmod +x cleanup`_.

¿Qué hace este script?

- Ejecuta terraform destroy
- Elimina recursos creados en GCP:
  - VPC
  - Subredes
  - Bastion Host
  - Reglas de firewall
  - Limpia archivos temporales si aplica

Esta acción es **irreversible**. Todos los recursos serán eliminados permanentemente.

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
