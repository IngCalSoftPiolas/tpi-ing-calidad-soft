# TP5 - Eje 3: Relevamiento de Métricas DORA en GitHub Actions

## 1. Alcance, fuentes y criterios

* **Repositorio:** `IngCalSoftPiolas/tpi-ing-calidad-soft`
* **Período:** 07/10/2026 al 11/12/2026, ambos inclusive: **66 días (9,43 semanas)**. Cubre TP3, TP4 y el inicio del TP5.
* **Fuentes:** API de GitHub Actions (74 ejecuciones, ver Anexo) e historial de Git de `main`. Horas en UTC-03:00.
* **Workflows:**

| Workflow | Archivo | Uso en este relevamiento |
| :--- | :--- | :--- |
| `CI Pipeline` (TP3) | `ci.yml` | Integración. No publica imagen. |
| `Publicar imagen Docker` (TP3) | `docker.yml` | Despliegue: publica en Docker Hub desde `main`. |
| `CI/CD Pipeline` (TP4) | `deploy.yml` | Reemplaza a los dos anteriores e incorpora el Quality Gate (`needs: run-tests`). |
| `Validar Nombre de Rama` | `branch-name.yml` | Solo para MTTR (fallos de pipeline). |
| `SonarCloud` (TP5) | `build.yml` | Análisis estático. No condiciona el despliegue. |

* **Definición de despliegue:** publicación exitosa de la imagen en Docker Hub por un push a `main`. Azure App Service toma la imagen `latest` desde allí (según lo documentado en `docker.yml`). El pipeline no verifica que Azure la haya activado, por lo que la publicación se usa como aproximación del despliegue.
* **Marca de tiempo de fin:** campo `updated_at` de cada ejecución.

## 2. Tabla resumen

| Métrica DORA | Período / muestra | Resultado | Unidad | Clasificación |
| :--- | :--- | :---: | :---: | :--- |
| **Deployment Frequency** | 07/10 al 11/12; 3 despliegues | **0,32** | despliegues / semana | **High** (≈1,4 por mes) |
| **Change Lead Time** (mediana, hasta despliegue) | 17 PR desplegados | **482,83** (20,1 días) | horas | **Medium** (entre 1 semana y 1 mes) |
| **Time to Restore Service** (mediana) | 2 incidentes de pipeline recuperados | **101,6** (1 h 42 min) | minutos | **High** (menos de 1 día) |

La guía de la cátedra no define todos los rangos intermedios de Change Lead Time; 20 días se ubica en *Medium* según la escala habitual de DORA.

**Indicadores complementarios (integración, no son despliegues):**

| Indicador | Muestra | Resultado |
| :--- | :--- | :---: |
| Frecuencia de integración | 18 push con CI en verde sobre `development` y `main` | 1,91 por semana |
| Lead time hasta integración (mediana) | 15 PR con CI disponible (#9 a #28) | 1,33 h (1 h 20 min) |

## 3. Detalle de cálculos

### 3.1 Deployment Frequency

| # | Fin del despliegue | Workflow y corrida | Commit |
| :---: | :---: | :--- | :---: |
| 1 | 25/10 20:07:19 | Publicar imagen Docker #1 | `d3a8aac` |
| 2 | 25/10 20:58:53 | Publicar imagen Docker #2 | `50bae00` |
| 3 | 11/12 20:35:23 | CI/CD Pipeline #17 | `c160bea` |

DF = 3 / 9,43 semanas = **0,32 despliegues por semana**.

Integración: `CI Pipeline` #2, #4, #6, #9, #10, #12, #14, #16, #18, #21, #22 (11) y `CI/CD Pipeline` #2, #6, #8, #10, #13, #15, #17 (7) = 18 / 9,43 = 1,91. La corrida `CI/CD` #5 quedó cancelada porque los PR #22 y #23 se fusionaron con 35 segundos de diferencia.

### 3.2 Change Lead Time

Para cada PR se mide desde su primer commit propio hasta el fin del primer despliegue que lo incluye. Se excluyen las sincronizaciones entre `main` y `development` (#12, #14, #16, #29) y el #5, que repite el cambio del #4. La columna "Integrado" es el fin de la primera corrida de CI en verde por push que contiene el cambio.

| PR | Rama → destino | Primer commit | Integrado | Horas hasta integración | Desplegado | Horas hasta despliegue |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: |
| #2 | `feature/hu03-github-actions` → `main` | 07/10 17:56:16 (`07b828b`) | — (sin CI) | — | 25/10 20:07:19 (Publicar imagen #1) | 434,18 |
| #4 | `hotfix/permitir-sync` → `development` | 07/10 21:14:06 (`68dca51`) | — (sin CI) | — | 25/10 20:07:19 (Publicar imagen #1) | 430,89 |
| #9 | `feature/hu05-ci-pipeline` → `development` | 08/10 17:24:28 (`35a9701`) | 08/10 18:27:06 | 1,04 | 25/10 20:07:19 (Publicar imagen #1) | 410,71 |
| #10 | `feature/hu07-swagger-azure` → `development` | 16/10 12:04:01 (`2f8af1c`) | 16/10 13:23:34 | 1,33 | 25/10 20:07:19 (Publicar imagen #1) | 224,06 |
| #11 | `feature/HU-04` → `main` | 20/10 11:39:42 (`e03e1e6`) | 20/10 12:07:10 | 0,46 | 25/10 20:07:19 (Publicar imagen #1) | 128,46 |
| #13 | `feature/docker-hub-deploy` → `development` | 25/10 19:52:19 (`809dc00`) | 25/10 20:02:32 | 0,17 | 25/10 20:07:19 (Publicar imagen #1) | 0,25 |
| #15 | `feature/seed-productos` → `development` | 25/10 20:43:19 (`8cdf080`) | 25/10 20:55:02 | 0,20 | 25/10 20:58:53 (Publicar imagen #2) | 0,26 |
| #17 | `test/estructura-proyectos` → `development` | 11/11 19:23:16 (`696ca56`) | 11/11 19:35:54 | 0,21 | 11/12 20:35:23 (CI/CD #17) | 721,20 |
| #18 | `feature/tp4-02-unit-tests-product-create` → `development` | 11/11 20:16:45 (`ece47b5`) | 12/11 17:47:15 | 21,51 | 11/12 20:35:23 (CI/CD #17) | 720,31 |
| #19 | `feature/tp4-04-unit-tests-product-list` → `development` | 11/11 20:25:16 (`6056398`) | 12/11 17:47:53 | 21,38 | 11/12 20:35:23 (CI/CD #17) | 720,17 |
| #20 | `test/quality-gate-ci` → `development` | 12/11 16:29:30 (`a61deb5`) | 12/11 18:06:33 | 1,62 | 11/12 20:35:23 (CI/CD #17) | 700,10 |
| #22 | `test/unit-ordenes` → `development` | 14/11 17:23:09 (`7d67b18`) | 14/11 22:55:29 | 5,54 | 11/12 20:35:23 (CI/CD #17) | 651,20 |
| #23 | `test/integration-productos` → `development` | 14/11 18:59:21 (`f67dd63`) | 14/11 22:55:29 | 3,94 | 11/12 20:35:23 (CI/CD #17) | 649,60 |
| #24 | `test/integration-listado` → `development` | 12/11 18:44:49 (`419be06`) | 19/11 15:59:47 | 165,25 | 11/12 20:35:23 (CI/CD #17) | 697,84 |
| #25 | `test/integration-ordenes` → `development` | 19/11 18:15:09 (`71afbfd`) | 21/11 15:38:39 | 45,39 | 11/12 20:35:23 (CI/CD #17) | 530,34 |
| #27 | `test/unit-productos-validacion` → `development` | 21/11 17:45:27 (`aad9d15`) | 21/11 17:57:56 | 0,21 | 11/12 20:35:23 (CI/CD #17) | 482,83 |
| #28 | `chore/tp5-calidad-codigo-dotnet` → `development` | 11/12 20:17:30 (`9edad8c`) | 11/12 20:31:12 | 0,23 | 11/12 20:35:23 (CI/CD #17) | 0,30 |

* **Mediana hasta despliegue** (valor 9 de 17 ordenados, PR #27): **482,83 h**. Promedio: 441,34 h.
* **Mediana hasta integración** (valor 8 de 15): **1,33 h** (PR #10). Promedio: 17,90 h.

**Interpretación:** el equipo integra los cambios en poco más de una hora (mediana), pero los publica en tandas. Los PR #17 a #27 esperaron entre 20 y 30 días en `development` hasta el PR #29. El cuello de botella está en la promoción a `main`, no en el pipeline.

### 3.3 Time to Restore Service

Se consideran los fallos de cualquier workflow del pipeline. Cada incidente va desde el fin de la primera corrida en rojo hasta el fin de la primera corrida en verde del mismo workflow tras la corrección.

| Incidente | Fallo | Corrección | Verde | Duración |
| :--- | :---: | :--- | :---: | :---: |
| Validar Nombre de Rama #2: el PR `main` → `development` no cumplía el prefijo | 07/10 18:01:42 | `68dca51` (excepción para ramas principales), corrida #3 | 07/10 21:16:14 | 3 h 14 min 32 s |
| Validar Nombre de Rama #5 y #6: rama `rama-testeo-hu3` sin prefijo válido | 07/10 22:06:02 | Rama `hotfix/rama-testeo` (`bd76c54`), corrida #7 | 07/10 22:14:47 | 8 min 45 s |

Mediana de 2 incidentes = (194,53 + 8,75) / 2 = **101,6 minutos**.

**Limitaciones:**
* Ambos incidentes son de la regla de nombres de rama, no caídas del servicio.
* No hubo fallos de compilación, pruebas o despliegue sobre `development` ni `main`. Con la definición estricta de DORA (servicio en producción), el MTTR no es calculable por falta de incidentes.

**Quality Gate (`CI/CD Pipeline` #11):** el 21/11 16:34:54 falló el PR de evidencia `test/evidencia-quality-gate` (`90d514a`), y el despliegue no se ejecutó. Fue un fallo provocado que no se iba a fusionar, por lo que no tiene corrección y se excluye del MTTR.

## 4. Cómo reproducir

1. Descargar las ejecuciones: `curl -s "https://api.github.com/repos/IngCalSoftPiolas/tpi-ing-calidad-soft/actions/runs?per_page=100" -o runs.json`
2. Filtrar las creadas entre el 07/10/2026 y el 11/12/2026 (UTC-03:00).
3. Aplicar los criterios de las secciones 1 y 3. El primer commit de cada PR se obtiene con `git log --no-merges <merge>^1..<merge>^2`, usando la fecha de autor.

Con el mismo rango de fechas deben obtenerse los mismos valores. El Anexo conserva los datos por si GitHub elimina ejecuciones antiguas.

## Anexo: ejecuciones relevadas

| Workflow | N.º | Evento | Rama | Commit | Resultado | Inicio | Fin |
| :--- | :---: | :---: | :--- | :---: | :---: | :---: | :---: |
| Validar Nombre de Rama | 1 | PR | `feature/hu03-github-actions` | `07b828b` | success | 07/10 17:56:57 | 07/10 17:57:05 |
| Validar Nombre de Rama | 2 | PR | `main` | `3ee0073` | failure | 07/10 18:01:32 | 07/10 18:01:42 |
| Validar Nombre de Rama | 3 | PR | `hotfix/permitir-sync` | `68dca51` | success | 07/10 21:16:06 | 07/10 21:16:14 |
| Validar Nombre de Rama | 4 | PR | `hotfix/permitir-sync` | `68dca51` | success | 07/10 21:19:53 | 07/10 21:20:02 |
| Validar Nombre de Rama | 5 | PR | `rama-testeo-hu3` | `1824087` | failure | 07/10 22:05:55 | 07/10 22:06:02 |
| Validar Nombre de Rama | 6 | PR | `rama-testeo-hu3` | `1824087` | failure | 07/10 22:06:35 | 07/10 22:06:43 |
| Validar Nombre de Rama | 7 | PR | `hotfix/rama-testeo` | `bd76c54` | success | 07/10 22:14:39 | 07/10 22:14:47 |
| CI Pipeline | 1 | PR | `feature/hu05-ci-pipeline` | `c063b98` | success | 08/10 17:31:09 | 08/10 17:31:44 |
| Validar Nombre de Rama | 8 | PR | `feature/hu05-ci-pipeline` | `c063b98` | success | 08/10 17:31:09 | 08/10 17:31:16 |
| CI Pipeline | 2 | push | `development` | `d006d82` | success | 08/10 18:26:44 | 08/10 18:27:06 |
| CI Pipeline | 3 | PR | `feature/hu07-swagger-azure` | `bcdd625` | success | 16/10 13:07:00 | 16/10 13:07:42 |
| Validar Nombre de Rama | 9 | PR | `feature/hu07-swagger-azure` | `bcdd625` | success | 16/10 13:07:00 | 16/10 13:07:06 |
| CI Pipeline | 4 | push | `development` | `e72f356` | success | 16/10 13:22:57 | 16/10 13:23:34 |
| CI Pipeline | 5 | PR | `feature/HU-04` | `e03e1e6` | success | 20/10 11:41:57 | 20/10 11:43:10 |
| Validar Nombre de Rama | 10 | PR | `feature/HU-04` | `e03e1e6` | success | 20/10 11:41:57 | 20/10 11:42:05 |
| CI Pipeline | 6 | push | `main` | `a7dceb1` | success | 20/10 12:06:02 | 20/10 12:07:10 |
| CI Pipeline | 7 | PR | `main` | `a7dceb1` | success | 25/10 19:15:56 | 25/10 19:17:09 |
| Validar Nombre de Rama | 11 | PR | `main` | `a7dceb1` | success | 25/10 19:15:56 | 25/10 19:16:04 |
| CI Pipeline | 8 | PR | `feature/docker-hub-deploy` | `809dc00` | success | 25/10 19:54:14 | 25/10 19:55:31 |
| Validar Nombre de Rama | 12 | PR | `feature/docker-hub-deploy` | `809dc00` | success | 25/10 19:54:14 | 25/10 19:54:21 |
| CI Pipeline | 9 | push | `development` | `7e78a5c` | success | 25/10 20:00:29 | 25/10 20:01:35 |
| CI Pipeline | 10 | push | `development` | `3e563c1` | success | 25/10 20:01:21 | 25/10 20:02:32 |
| CI Pipeline | 11 | PR | `development` | `3e563c1` | success | 25/10 20:03:49 | 25/10 20:05:04 |
| Validar Nombre de Rama | 13 | PR | `development` | `3e563c1` | success | 25/10 20:03:49 | 25/10 20:03:56 |
| CI Pipeline | 12 | push | `main` | `d3a8aac` | success | 25/10 20:05:24 | 25/10 20:06:32 |
| Publicar imagen Docker | 1 | push | `main` | `d3a8aac` | success | 25/10 20:05:24 | 25/10 20:07:19 |
| CI Pipeline | 13 | PR | `feature/seed-productos` | `8cdf080` | success | 25/10 20:47:47 | 25/10 20:49:11 |
| Validar Nombre de Rama | 14 | PR | `feature/seed-productos` | `8cdf080` | success | 25/10 20:47:47 | 25/10 20:47:54 |
| CI Pipeline | 14 | push | `development` | `858e923` | success | 25/10 20:53:46 | 25/10 20:55:02 |
| CI Pipeline | 15 | PR | `development` | `858e923` | success | 25/10 20:54:12 | 25/10 20:55:25 |
| Validar Nombre de Rama | 15 | PR | `development` | `858e923` | success | 25/10 20:54:12 | 25/10 20:54:19 |
| CI Pipeline | 16 | push | `main` | `50bae00` | success | 25/10 20:56:57 | 25/10 20:58:12 |
| Publicar imagen Docker | 2 | push | `main` | `50bae00` | success | 25/10 20:56:57 | 25/10 20:58:53 |
| CI Pipeline | 17 | PR | `test/estructura-proyectos` | `696ca56` | success | 11/11 19:27:06 | 11/11 19:28:12 |
| Validar Nombre de Rama | 16 | PR | `test/estructura-proyectos` | `696ca56` | success | 11/11 19:27:06 | 11/11 19:27:13 |
| CI Pipeline | 18 | push | `development` | `d75dc3e` | success | 11/11 19:34:18 | 11/11 19:35:54 |
| CI Pipeline | 19 | PR | `feature/tp4-02-unit-tests-product-create` | `ece47b5` | success | 11/11 20:33:43 | 11/11 20:35:07 |
| Validar Nombre de Rama | 17 | PR | `feature/tp4-02-unit-tests-product-create` | `ece47b5` | success | 11/11 20:33:43 | 11/11 20:33:50 |
| CI Pipeline | 20 | PR | `feature/tp4-04-unit-tests-product-list` | `6056398` | success | 11/11 20:33:57 | 11/11 20:35:24 |
| Validar Nombre de Rama | 18 | PR | `feature/tp4-04-unit-tests-product-list` | `6056398` | success | 11/11 20:33:57 | 11/11 20:34:04 |
| CI Pipeline | 21 | push | `development` | `253706d` | success | 12/11 17:45:57 | 12/11 17:47:15 |
| CI Pipeline | 22 | push | `development` | `fea31e6` | success | 12/11 17:46:25 | 12/11 17:47:53 |
| CI/CD Pipeline | 1 | PR | `test/quality-gate-ci` | `a61deb5` | success | 12/11 17:58:56 | 12/11 18:02:31 |
| Validar Nombre de Rama | 19 | PR | `test/quality-gate-ci` | `a61deb5` | success | 12/11 17:58:56 | 12/11 17:59:02 |
| CI/CD Pipeline | 2 | push | `development` | `72e7bb6` | success | 12/11 18:02:57 | 12/11 18:06:33 |
| CI Pipeline | 23 | PR | `test/integration-productos` | `d75dc3e` | success | 12/11 18:35:03 | 12/11 18:36:21 |
| Validar Nombre de Rama | 20 | PR | `test/integration-productos` | `d75dc3e` | success | 12/11 18:35:03 | 12/11 18:35:10 |
| CI/CD Pipeline | 3 | PR | `test/unit-ordenes` | `14f4113` | success | 14/11 17:34:24 | 14/11 17:36:17 |
| Validar Nombre de Rama | 21 | PR | `test/unit-ordenes` | `14f4113` | success | 14/11 17:34:24 | 14/11 17:34:32 |
| CI/CD Pipeline | 4 | PR | `test/integration-productos` | `d7a8dc8` | success | 14/11 19:08:17 | 14/11 19:10:17 |
| Validar Nombre de Rama | 22 | PR | `test/integration-productos` | `d7a8dc8` | success | 14/11 19:08:17 | 14/11 19:08:24 |
| CI/CD Pipeline | 5 | push | `development` | `c792a17` | cancelled | 14/11 22:53:12 | 14/11 22:54:34 |
| CI/CD Pipeline | 6 | push | `development` | `ad5b7bc` | success | 14/11 22:53:46 | 14/11 22:55:29 |
| CI/CD Pipeline | 7 | PR | `test/integration-listado` | `419be06` | success | 18/11 01:58:10 | 18/11 02:00:12 |
| Validar Nombre de Rama | 23 | PR | `test/integration-listado` | `419be06` | success | 18/11 01:58:10 | 18/11 01:58:19 |
| CI/CD Pipeline | 8 | push | `development` | `df57a50` | success | 19/11 15:58:12 | 19/11 15:59:47 |
| CI/CD Pipeline | 9 | PR | `test/integration-ordenes` | `71afbfd` | success | 20/11 13:24:29 | 20/11 13:26:30 |
| Validar Nombre de Rama | 24 | PR | `test/integration-ordenes` | `71afbfd` | success | 20/11 13:24:29 | 20/11 13:24:36 |
| CI/CD Pipeline | 10 | push | `development` | `f4a926b` | success | 21/11 15:36:27 | 21/11 15:38:39 |
| CI/CD Pipeline | 11 | PR | `test/evidencia-quality-gate` | `90d514a` | failure | 21/11 16:34:10 | 21/11 16:34:54 |
| Validar Nombre de Rama | 25 | PR | `test/evidencia-quality-gate` | `90d514a` | success | 21/11 16:34:10 | 21/11 16:34:17 |
| CI/CD Pipeline | 12 | PR | `test/unit-productos-validacion` | `aad9d15` | success | 21/11 17:47:45 | 21/11 17:49:38 |
| Validar Nombre de Rama | 26 | PR | `test/unit-productos-validacion` | `aad9d15` | success | 21/11 17:47:45 | 21/11 17:47:51 |
| CI/CD Pipeline | 13 | push | `development` | `9556435` | success | 21/11 17:56:25 | 21/11 17:57:56 |
| CI/CD Pipeline | 14 | PR | `chore/tp5-calidad-codigo-dotnet` | `87ac394` | success | 11/12 20:19:37 | 11/12 20:22:21 |
| SonarCloud | 1 | PR | `chore/tp5-calidad-codigo-dotnet` | `87ac394` | success | 11/12 20:19:37 | 11/12 20:23:05 |
| Validar Nombre de Rama | 27 | PR | `chore/tp5-calidad-codigo-dotnet` | `87ac394` | success | 11/12 20:19:37 | 11/12 20:19:43 |
| CI/CD Pipeline | 15 | push | `development` | `91a93ef` | success | 11/12 20:27:49 | 11/12 20:31:12 |
| SonarCloud | 2 | push | `development` | `91a93ef` | success | 11/12 20:27:50 | 11/12 20:30:20 |
| CI/CD Pipeline | 16 | PR | `development` | `91a93ef` | success | 11/12 20:28:47 | 11/12 20:31:36 |
| SonarCloud | 3 | PR | `development` | `91a93ef` | success | 11/12 20:28:47 | 11/12 20:31:23 |
| Validar Nombre de Rama | 28 | PR | `development` | `91a93ef` | success | 11/12 20:28:47 | 11/12 20:28:53 |
| CI/CD Pipeline | 17 | push | `main` | `c160bea` | success | 11/12 20:32:26 | 11/12 20:35:23 |
| SonarCloud | 4 | push | `main` | `c160bea` | success | 11/12 20:32:26 | 11/12 20:36:16 |