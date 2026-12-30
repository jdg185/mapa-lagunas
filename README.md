# Mapa de lagunas

App web para el iPhone: plano a escala de lagunas con el norte arriba, ubicación por GPS y ficha de cada laguna. Funciona sin señal una vez agregada a la pantalla de inicio.

**Este repositorio no lleva datos.** Las coordenadas y los datos de AquaManager se importan en cada teléfono (Editar > Importar) y se quedan en ese teléfono. No subas archivos .csv ni .json: el `.gitignore` los deja fuera. Guarda los respaldos en la carpeta `datos/` de tu computadora, que tampoco se sube.

## Publicar con GitHub Pages (desde el navegador, sin Git)
1. En github.com, crea tu cuenta (gratis) y confirma tu correo.
2. Arriba a la derecha: **+** > **New repository**. Nombre: `mapa-lagunas`. Elige **Public**. **Create repository**.
3. En la página del repositorio vacío, toca **uploading an existing file** (o **Add file** > **Upload files**).
4. Arrastra los archivos de esta carpeta: index.html, sw.js, manifest.webmanifest, icon-180.png, icon-512.png, README.md y .gitignore. Si el .gitignore no sube, no pasa nada; solo no subas archivos .csv ni .json. **Commit changes**.
5. **Settings** > **Pages** (en el menú de la izquierda). En "Build and deployment", Source: **Deploy from a branch**. Rama: **main**, carpeta **/(root)**. **Save**.
6. Espera unos minutos y recarga esa página: arriba aparece el enlace del sitio, con la forma `https://<tu-usuario>.github.io/mapa-lagunas/`.

Cuando tengas Git y Claude Code en tu computadora, clona este repositorio y trabaja ahí; cada cambio que subas a `main` se publica solo.

## En cada iPhone
1. Abre el enlace en Safari con señal.
2. Compartir > Agregar a pantalla de inicio. Ábrela siempre desde ese ícono.
3. Editar > Importar y elige el archivo de respaldo JSON de las lagunas.
4. Toca ◎ y permite la ubicación.

## Notas
- Cada cambio que subas a `main` se publica solo. Con señal, el teléfono recibe la versión nueva al abrir la app.
- Las ediciones hechas en un teléfono se quedan en él. Para pasarlas: Editar > Copiar respaldo JSON y en el otro teléfono Importar.
- Si la app pasa semanas sin abrirse, iOS puede borrar lo guardado. Conviene tener el respaldo.
