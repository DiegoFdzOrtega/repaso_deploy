# 📦 Módulo de Despliegue de Aplicaciones Web

Este repositorio contiene una guía técnica y conceptual sobre la transición de entornos de desarrollo locales hacia servidores de producción, enfocada en el ciclo de vida de un proyecto de Desarrollo de Aplicaciones Multiplataforma (DAM).

---

## 🖥️ Análisis de Entornos

El éxito de un despliegue reside en comprender las diferencias críticas entre donde programamos y donde vive la aplicación.

| Característica | 💻 Desarrollo (Local) | 🖥️ Producción (Remoto) |
| :--- | :--- | :--- |
| **Interfaz** | Sistema Operativo con GUI | CLI (Ubuntu Server / Debian) |
| **Hardware** | Recursos dedicados | Recursos compartidos o limitados |
| **Acceso** | Físico inmediato | Remoto mediante SSH |
| **Objetivo** | Pruebas controladas | Alta disponibilidad y seguridad |

---

## 🚀 Metodologías de Despliegue

### 1. Transferencia Directa (FTP)
* **Herramientas:** Filezilla, WinSCP.
* **Uso:** Ideal para cambios rápidos o archivos estáticos.
* **Desventaja:** Carece de control de versiones.

### 2. Flujo Git (Recomendado)
* **Automatización:** Sincronización mediante repositorios.
* **Ventajas:** Permite reversión de errores (**rollback**) y trabajo colaborativo estructurado.

**Flujo de Trabajo:**
`💻 LOCAL` ➔ **PUSH** ➔ `🐙 GITHUB` ➔ **PULL** ➔ `🖥️ SERVER`

---

## 📋 Requisitos de Infraestructura

* **VPS / Cloud:** Instancia de servidor activa.
* **DNS:** Dominio configurado apuntando a la IP del servidor.
* **Seguridad:** Instalación de certificados SSL vía **Certbot** (Let's Encrypt).
* **Web Server (Apache):** El directorio raíz estándar suele ser `/var/www/html/[proyecto]`.

---

## 🎯 El Meta-Proyecto: Tu Portfolio Profesional

La web corporativa es el **nodo central** de tu carrera:
* **Estrategia:** Centraliza tus 23 mockups en este dominio.
* **Impacto:** Crea un portfolio profesional listo para el mercado laboral.

---

> **DAM · Despliegue de Aplicaciones Web · 2026**  
> *"De local a global."*