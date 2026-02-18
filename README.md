# Plataforma SaaS - Spring Boot + React

Sistema completo de gestión de suscripciones con autenticación, facturación automática y panel de administración.

## 🚀 Tecnologías

- **Backend:** Spring Boot 3.2, JPA, Hibernate Envers, MySQL
- **Frontend:** React 18, Vite, Tailwind CSS
- **Seguridad:** BCrypt, role-based access control

## ⚡ Características

- ✅ Autenticación con roles (Admin/Usuario)
- ✅ Gestión de suscripciones y ciclo de vida
- ✅ Facturación automática con impuestos
- ✅ Panel de administración con auditoría
- ✅ 3 planes: Básico (€9.99), Premium (€29.99), Empresarial (€99.99)


## 📦 Instalación y Ejecución

### 1. Requisitos previos
- Java 21
- Node.js 18+
- MySQL (puerto 3306, usuario root sin password por defecto)
- **Lombok**: Instala el plugin de Lombok en tu IDE (VS Code, IntelliJ, Eclipse). [Guía rápida abajo]

### 2. Configurar MySQL
```bash
# Inicia XAMPP o tu servidor MySQL en puerto 3306
# La base de datos 'saas_platform' se crea automáticamente
```

### 3. Backend (Spring Boot)
Desde la raíz del proyecto:
```bash
# Opción multiplataforma (recomendada):
./mvnw spring-boot:run         # Linux/Mac
.\mvnw.cmd spring-boot:run    # Windows

# O también (si tienes Maven instalado globalmente):
mvn spring-boot:run
```
Accede a: http://localhost:8080

### 4. Frontend (React + Vite)
```bash
cd frontend
npm install
npm run dev
```
Accede a: http://localhost:5173

## 🔐 Credenciales


**Admin:** `admin@saas.com` / `admin123`

**Usuarios:** Registrarse en la aplicación

## Perfiles de BD

---

## 🛠️ Troubleshooting y errores comunes

### Problemas con Lombok
- **Síntomas:** Errores como `cannot find symbol getX()`, `builder()`, o los getters/setters no existen.
- **Solución:**
  1. Instala el plugin de Lombok en tu IDE:
	  - **VS Code:** Busca "Lombok Annotations Support for VS Code" en extensiones.
	  - **IntelliJ:** Ve a Settings > Plugins > Marketplace > busca "Lombok" e instálalo.
	  - **Eclipse:** Help > Eclipse Marketplace > busca "Lombok" e instálalo.
  2. Reinicia el IDE tras instalar el plugin.
  3. Si el error persiste, ejecuta:
	  ```bash
	  ./mvnw clean install -DskipTests
	  # o
	  mvn clean install -DskipTests
	  ```
  4. Abre el proyecto como proyecto Maven, no solo como carpetas sueltas.

### Otros errores comunes
- **Puerto ocupado:** Cambia el puerto en `application.properties` (`server.port=8080`).
- **MySQL no disponible:** Verifica que el servicio esté activo y el puerto correcto.
- **Frontend no conecta al backend:** Asegúrate de que ambos estén corriendo y revisa CORS/proxy en `vite.config.js`.

---

Editar `spring.profiles.active` en `application.properties`:
- `dev`: H2 en memoria (por defecto)
- `mysql`: MySQL localhost:3306
