# Registro de Estados de Configuración

| EC-ID | Elemento | Tipo | Versión | Estado | Responsable | Evidencia |
|------|----------|------|---------|--------|-------------|-----------|
## Incidente: Exposición de archivo de configuración

Durante la revisión del repositorio se identificó el versionado indebido del archivo `.env`,
el cual contenía información sensible. El incidente fue corregido mediante la eliminación
del archivo del control de versiones y la actualización del archivo `.gitignore` para
prevenir recurrencias.

Estado: Cerrado  
Responsable: Holger Zambrano  
Acción aplicada: Corrección y aseguramiento de configuración