# Productos Service — Análisis SonarQube Post-Contenido 2
### Maria Jose Cruz - 02230131003
## Objetivo
Corregir bugs y code smells identificados en el Post-Contenido 1, configurar un 
Quality Gate personalizado y automatizar el análisis con GitHub Actions.

## Cómo ejecutar el proyecto
```bash
mvn clean verify
```

## Cómo ejecutar el análisis SonarQube (local)
```bash
mvn clean verify sonar:sonar -Dsonar.token=TU_TOKEN -Dsonar.host.url=http://localhost:9000 -Dsonar.projectKey=com.universidad:productos-service
```

## Comparativa antes/después del análisis

| Categoría | Antes (Post-1) | Después (Post-2) |
|-----------|---------------|-----------------|
| Bugs | 1 | 0 |
| Vulnerabilidades | 0 | 0 |
| Code Smells | 3 | 0 |
| Cobertura | 3.1% | 8.8% |
| Duplicaciones | 0.0% | 0.0% |

## Correcciones aplicadas

### Bug corregido: orElse(null)
- Archivo: ProductoService.java
- Descripción: El método buscar() retornaba null, ahora lanza NoSuchElementException

### Code Smell 1: Inyección por constructor
- Archivo: ProductoService.java
- Descripción: Se reemplazó @Autowired en campo por inyección por constructor

### Code Smell 2: isBlank() en lugar de equals("")
- Archivo: ProductoService.java
- Descripción: Se reemplazó n.equals("") por nombre.isBlank()

### Code Smell 3: Extracción de método validarDatos()
- Archivo: ProductoService.java
- Descripción: Se redujo la complejidad ciclomática extrayendo las validaciones

## Quality Gate — Estándar Universidad

| Condición | Valor límite | Resultado |
|-----------|-------------|-----------|
| Bugs | > 0 | Passed |
| Coverage | < 60% | Passed |
| Code Smells | > 5 | Passed |
| Duplicated Lines | > 5% | Passed |

## Capturas del dashboard

### Antes de las correcciones (Post-Contenido 1)
![Dashboard antes](img/antes.png)

### Después de las correcciones (Post-Contenido 2)
![Dashboard después](img/despues.png)

### Configuración Quality Gate Estándar Universidad
![Quality Gate Config](img/estandar.png)

### Quality Gate Passed
![Quality Gate](img/passed.png)



> Nota: El análisis de SonarQube se ejecuta localmente con Docker.
> El workflow de CI compila y ejecuta las pruebas automáticamente en cada push.
