## 📌 Descripción del cambio

<!-- Explicación clara de qué se ha implementado o corregido y a qué issue/tarea corresponde -->

Closes #

## 🧪 Pasos para probar los cambios

1. Arrancar el backend: `cd backend && ./mvnw spring-boot:run`
2. Arrancar el frontend: `cd frontend && npm start`
3. Acceder a `http://localhost:4200` (o probar el endpoint en `http://localhost:8080/api/...`).
4. Comprobar que el flujo funciona correctamente y sin errores en consola.

## 🛠️ Modificaciones realizadas

- [ ] Entidad/Repositorio JPA creado o modificado (Backend).
- [ ] Controlador REST / DTOs / Servicio integrados (Backend).
- [ ] Componente o servicio Angular integrado (Frontend).
- [ ] Test unitario / integración añadido o actualizado.
- [ ] Documentación actualizada (si aplica).
- [ ] Otros: [ Especificar ]

## ✅ Checklist antes de solicitar revisión

- [ ] Las pruebas en local pasan (`cd backend && ./mvnw test` / `cd frontend && npm test`).
- [ ] No se suben credenciales, archivos `.env`, `target/`, `node_modules/` ni código comentado residual.
- [ ] El PR sigue la convención de ramas y commits de `CONTRIBUTING.md`.
- [ ] Revisado por al menos 2 compañeros (Asier, Aitor, Aaron o Iker).
