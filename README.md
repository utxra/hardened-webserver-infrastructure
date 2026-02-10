# 🛡️ Hardened Web Infrastructure

Este repositorio contiene el código fuente de mi proyecto de automatización de infraestructura segura. **He diseñado** una solución completa de hardening utilizando **Ansible** para transformar un servidor base en un entorno blindado y auditable.

> [!IMPORTANT]
> **Para un análisis profundo de la arquitectura, decisiones de seguridad y resolución de incidentes, visita la documentación completa en mi portfolio:**
> 🔗 **[https://www.franruiz.dev/proyectos/hardened-webserver](https://www.franruiz.dev/proyectos/hardened-webserver/)**

## 🚀 Resumen Técnico

En este proyecto, **he implementado**:
- **Hardening de SSH:** Acceso mediante puerto seguro (2222), deshabilitando root y autenticación por contraseña.
- **Firewall Proactivo:** Política de *Default Deny* configurada con **UFW**.
- **Seguridad en Capa de Aplicación:** Servidor **Nginx** con mitigación de fingerprinting y cabeceras de seguridad activa.
- **Gestión de Secretos:** Uso de **Ansible Vault** con cifrado AES-256.

## 📊 Evidencias de Auditoría

Tras el despliegue, **he validado** la postura de seguridad obteniendo los siguientes resultados:
- **Lynis Hardening Index:** 65/100.
- **Nmap Scan:** 65,532 puertos filtrados exitosamente.
- **Security Headers:** Calificación de seguridad verificada mediante `curl`.

## 🛠️ Cómo ejecutar este laboratorio

1. **Clonar el repo:** `git clone https://github.com/tu-usuario/hardened-webserver.git`
2. **Preparar el entorno:** `vagrant up`
3. **Desplegar la seguridad:** ```bash
   ansible-playbook site.yml --ask-vault-pass

---
   Desarrollado con 🛡️ por Fran Ruiz
