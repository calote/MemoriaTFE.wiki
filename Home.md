¡Bienvenidos a la wiki de MemoriaTFE!

# Los problemas más comunes de uso de la plantilla

1. **Problemas relacionados con "UTF-8"**. **La recomendación es que siempre se editen los ficheros en RStudio (u otro editor) con la codificación UTF-8**. Este problema principalmente le ocurre a los usuarios de Windows, el cual no trae por defecto la codificación UTF-8.

    - El fichero de proyecto RStudio: "MemoriaTFE.Rproj" viene configurado para que al hacer doble clic sobre este fichero, RStudio se cargue con la codificación UTF8. De este modo se trabajará correctamente.

    - Si se abre un fichero Rmd (o bib) de la MemoriaTFE al hacer clic sobre él, seguramente se abra en otra codificación diferente, y esto ocasionará muchos errores al crear el fichero pdf. Estos problemas se pueden evitar:

        + Abriendo los ficheros siempre desde RStudio cuando este se ha iniciado desde el proyecto RStudio "MemoriaTFE.Rproj".

        + Configurando RStudio para que por defecto siempre trabaje con codificación UTF-8. Seguir la siguiente selección de menús: "Tools -> Global Options... -> Code -> Saving -> Default text encoding" y seleccionar **UTF-8**.



