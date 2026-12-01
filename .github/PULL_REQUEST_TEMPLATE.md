<!--
  Título obligatorio de la PR (sin espacio dentro de los corchetes para vincular Linear):
  [FIN-X] <type>(<scope>): <resumen claro de los cambios>
  Ejemplo: [FIN-7] docs(nucleo): physical ERD in PostgreSQL with RLS
-->

## Issue de Linear

- Closes FIN-X
<!-- Si esta PR es solo un avance parcial y NO debe cerrar la issue aún, reemplaza la línea anterior por: Part of FIN-X -->

## Resumen de cambios

- ¿Qué se agregó, corrigió o actualizó?
- ¿Por qué era necesario este cambio?

## Archivos o áreas principales afectadas

- `ruta/al/archivo`

## Cómo verificar / Evidencia

- [ ] Enlaces internos Markdown verificados (`0` enlaces rotos) *(si aplica a docs)*
- [ ] Pruebas unitarias / integración / linters ejecutados localmente *(si aplica a código)*
- Detalle de comandos ejecutados o capturas adjuntas:

## Checklist del Autor (Reglas de Oro)

- [ ] La rama nació de `main` actualizado y no incluye cambios de otras issues.
- [ ] Se respetó el aislamiento `organizacion_id` / RLS y la separación entre Núcleo (`Capa 1`), Motores (`Capa 2`) y Clústeres (`Capa 3`).
- [ ] Se respetaron inmutabilidad (`NUC-RN-01`), ocultamiento de totales al analista (`NUC-RN-30`) y precisión `DECIMAL` (si aplica).
- [ ] No se suben credenciales, `.env` ni datos reales privados sin anonimizar.
- [ ] Reviewers asignados en GitHub según [01-estandar-git-pr-linear.md](../docs/general/06-gestion/01-estandar-git-pr-linear.md).
