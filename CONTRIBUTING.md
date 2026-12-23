# Guía de Contribución y Flujo de Trabajo (Git & GitHub)

Este documento define las normas de colaboración, flujo de trabajo y estándares de calidad de código obligatorios para todo el equipo de desarrollo de **AuzoSarea** (**Asier, Aitor, Aaron e Iker**).

---

## 🔀 1. Estrategia de Ramas (*Git Flow*)

El repositorio sigue un modelo de ramificación estricto basado en `main` y `develop`.

| Rama       | Descripción                                                                | Permisos de Push Directo |
|:---------- |:-------------------------------------------------------------------------- |:------------------------:|
| `main`     | Código en producción/estable. Solo recibe cambios desde `develop`.         | 🚫 Prohibido             |
| `develop`  | Rama principal de integración. Acumula los cambios de las características. | 🚫 Prohibido             |
| `feat/*`   | Desarrollo de nuevas funcionalidades o historias de usuario.               | 👤 Solo el creador       |
| `fix/*`    | Corrección de errores detectados en la fase de desarrollo o testeo (ASIR). | 👤 Solo el creador       |
| `hotfix/*` | Corrección crítica urgente para la rama `main`.                            | 👤 Solo el creador       |

> [!IMPORTANT]
> **Nomenclatura de ramas:**  
> Utiliza minúsculas y separa las palabras con guiones.  
> Ejemplos: `feat/auth-jwt`, `feat/solicitudes-api`, `fix/cors-gateway`, `hotfix/db-connection-timeout`.

---

## 🔄 2. Ciclo de Vida del Desarrollo

1. **Sincronización inicial:** Antes de crear una rama, actualiza tu entorno local con `develop`:
   
   ```bash
   git checkout develop
   git pull origin develop
   ```

2. **Creación de la rama:** Crea tu rama de trabajo siguiendo la convención:
   
   ```bash
   git checkout -b feat/solicitudes-view
   ```

3. **Mantenimiento:** Sincroniza periódicamente tu rama con `develop` para evitar conflictos masivos al final.

4. **Limpieza:** Una vez fusionado el Pull Request en GitHub, **elimina la rama remota y local**.

---

## 📝 3. Convención de Commits (*Conventional Commits*)

Los mensajes de commit deben ser atómicos, descriptivos y estructurados mediante prefijos estandarizados:

```text
<tipo>(<módulo/alcance>): <descripción corta en presente>

[cuerpo del mensaje opcional con detalles]
```

### Tipos de commit permitidos:

- `feat`: Nueva funcionalidad (ej. `feat(auth): añadir filtro de seguridad JWT para roles`).
- `fix`: Corrección de un error (ej. `fix(db): corregir mapeo @ManyToOne en entidad Solicitud`).
- `docs`: Cambios exclusivamente en la documentación.
- `style`: Formateo de código, espacios o comas sin cambio en la lógica.
- `refactor`: Reorganización de código que no añade funcionalidades ni corrige errores.
- `test`: Añadir o corregir pruebas unitarias/integración (JUnit en backend o Jasmine/Karma en frontend).
- `chore`: Tareas de mantenimiento, actualización de dependencias o configuración del build.

> [!TIP]
> **Ejemplo de commit estructurado:**
> 
> ```bash
> git commit -m "feat(security): implementar CustomUserDetailsService" \
> -m "Añadida la carga de usuarios precargados desde la base de datos." \
> -m "Implementada la encriptación de contraseñas con BCryptPasswordEncoder."
> ```

---

## 🔀 4. Flujo de Pull Requests (PR)

Toda integración en `develop` o `main` debe pasar formalmente por un Pull Request.

1. **Paso previo:** Pasa las pruebas automatizadas en local (`cd backend && ./mvnw test` y/o `cd frontend && npm test`) antes de abrir la solicitud.
2. **Revisión obligatoria:** Todo PR requiere al menos **1 aprobación** de otro miembro del equipo (Asier, Aitor, Aaron o Iker).
3. **Mantenimiento del PR:** Los PR deben ser **pequeños y focalizados** (menos de 300 líneas de cambio preferiblemente).

### 📋 Plantilla obligatoria para el PR:

```markdown
## 📌 Descripción del cambio
Explicación clara de qué se ha implementado o corregido.

## 🧪 Pasos para probar los cambios
1. Arrancar el backend con `cd backend && ./mvnw spring-boot:run`.
2. Arrancar el frontend con `cd frontend && npm start`.
3. Acceder a `http://localhost:4200` (o probar el endpoint correspondiente en `http://localhost:8080/api/...`).
4. Comprobar que el flujo funciona correctamente y sin errores en consola.

## 🛠️ Modificaciones realizadas
- [ ] Entidad/Repositorio JPA creado (Backend).
- [ ] Controlador REST / DTOs / Servicio integrados (Backend).
- [ ] Componente o servicio Angular integrado (Frontend).
- [ ] Test unitario añadido.
```

---

## 🛡️ 5. Seguridad y Gestión de Entorno

> [!CAUTION]
> **Queda estrictamente prohibido subir credenciales o secretos al repositorio.**

- Los archivos `backend/src/main/resources/application.yaml`, `application-dev.yaml` y `application-prod.yaml` en el repositorio solo contendrán variables genéricas o de plantilla.
- Las contraseñas locales, secretos JWT o configuraciones específicas de base de datos deben ir en un perfil local ignorado por Git (`application-local.yaml` o mediante un archivo `.env` / variables de entorno).
- Verifica siempre el archivo `.gitignore` antes de hacer un commit para evitar subir carpetas como `.idea/`, `target/`, `node_modules/`, `dist/` o archivos `.env`.

---

## 🎨 6. Estándares de Calidad y Limpieza

- **Código limpio:** Elimina código comentado, `System.out.println()`, `console.log()` residuales o importaciones sin usar antes de solicitar revisión.
- **Manejo de errores:** Captura excepciones de forma explícita; evita el uso de bloques `catch` vacíos.
- **Documentación:** Comenta los métodos de lógica de negocio complejas mediante JavaDoc (en backend) o TSDoc/comentarios claros (en frontend).

---

## 💬 7. Comunicación y Bloqueos

- **Aviso de bloqueo:** Si te encuentras bloqueado por una dependencia técnica durante más de **2 horas**, notifícalo inmediatamente en el canal de comunicación del equipo.
- **Cambios en arquitectura:** Cualquier modificación sobre la estructura de la base de datos (entidades JPA), contratos de la API REST o librerías del `pom.xml` / `package.json` debe ser discutida con el equipo antes de abrir el PR.
