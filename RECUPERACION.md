# Informe de recuperación de archivos - Raquel

### 1. Error simulado
Eliminé el archivo `errores.sh` usando el comando `rm` y después realicé un commit confirmando el borrado (`Borrado accidental del script`). En ese punto, el archivo ya no existía en el repositorio.

### 2. Comandos utilizados para la recuperación
Primero utilicé `git reflog` para ver el historial secreto de Git y localizar el código del commit donde el archivo aún existía. El código era `54edce7`.
Después ejecuté:
`git checkout 54edce7 errores.sh`

### 3. Aprendizaje
Este ejercicio me ha servido para ganar mucha seguridad. Al principio me bloqueaba pensando que si borraba algo lo perdía para siempre, pero ahora sé que Git es como una red de seguridad: si has hecho un commit, siempre puedes volver atrás y recuperarlo.
