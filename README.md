# ☁️ Azure Blob Storage: Gestión de Accesos (Público vs Privado)

## 📖 Descripción

Práctica de infraestructura en la nube enfocada en la creación y configuración de cuentas de almacenamiento en Microsoft Azure, gestionando diferentes niveles de acceso a archivos mediante políticas de seguridad.

Este proyecto demuestra cómo administrar recursos públicos y privados en **Azure Blob Storage**, diferenciando entre contenido accesible libremente y archivos protegidos mediante mecanismos de autenticación.

---

## 🛠️ Stack Tecnológico

* ☁️ **Cloud Platform:** Microsoft Azure
* 📦 **Servicio Principal:** Azure Blob Storage (Storage Accounts)
* 🔐 **Seguridad:** Shared Access Signature (SAS Tokens)

---

## 🚀 Arquitectura del Proyecto

Se implementó una cuenta de almacenamiento llamada:

* **Cuenta:** `matriculas`
* **Grupo de recursos:** `Reto_Matriculas_Tusiniciales`

Dentro de esta cuenta se configuraron dos contenedores con diferentes niveles de acceso:

### 🌐 Contenedor Público (`web-assets`)

* Acceso anónimo habilitado
* Uso: almacenamiento de recursos web (ej. imágenes, logos)
* Permite visualización directa desde el navegador

---

### 🔒 Contenedor Privado (`documentos-estudiantes`)

* Acceso restringido
* Los archivos no son accesibles sin autorización
* Se requiere un **token SAS** para acceder temporalmente

---

## 🔐 Demostración de Seguridad

### 🌍 Acceso Público

Permite acceder directamente a un recurso sin autenticación:

```
https://matriculas.blob.core.windows.net/web-assets/archivo-ejemplo.avif
```

---

### 🔑 Acceso Privado (SAS Token)

Se generó una **Shared Access Signature (SAS)** para permitir acceso temporal a archivos privados:

```
https://matriculas.blob.core.windows.net/documentos-estudiantes/archivo.avif?sp=r&st=...&se=...&sig=...
```

⚠️ Sin el token SAS, el acceso es denegado automáticamente por Azure.

---

## 📸 Evidencia de Implementación

Incluye en el repositorio capturas como:

* `assets/generar-sas.png`
  Configuración de permisos y expiración del token SAS

* `assets/public-blob.png`
  Visualización del recurso público en el navegador

---

## 📉 Retos y Lecciones Aprendidas

### 🔐 Seguridad en la Nube

* Importancia de restringir accesos a datos sensibles
* Uso de SAS para control granular de permisos

### ⚙️ Configuración de Accesos

* Diferencia entre contenedores públicos y privados
* Gestión de permisos temporales

---

## 💰 Buenas Prácticas (FinOps)

Una vez finalizadas las pruebas:

* Se eliminó el grupo de recursos `Reto_Matriculas_Tusiniciales`
* Se evitaron costos innecesarios por recursos activos

👉 Esto demuestra buenas prácticas en gestión de costos en la nube.

---

## 💡 Aplicaciones Reales

* 🌐 Hosting de archivos estáticos para páginas web
* 🔐 Compartición segura de documentos privados
* 📦 Sistemas de almacenamiento en aplicaciones cloud

---

## 🎯 Conclusión

Este proyecto permitió comprender cómo gestionar almacenamiento en la nube de forma segura, aplicando controles de acceso diferenciados y buenas prácticas de administración en Azure.

---

## 👨‍💻 Autor

**Juan Gabriel Cardona Ballesteros**
📚 Ingeniería Informática
☁️ Cloud Computing & Azure
