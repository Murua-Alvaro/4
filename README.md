# Mapa de aspirantes por sección - Mazatlán

Esta carpeta reconstruye el primer mapa que se usó en GitHub Pages y se conectó a Softr por embed.

## Archivos

- `index.html`: página principal del mapa. Incluye HTML, CSS y JavaScript en un solo archivo.
- `secciones_aspirantes.json`: base agregada por sección. Aquí van aspirantes, semáforo y rangos de edad.
- `mazatlan_secciones_5pct_wgs84.geojson`: polígonos de secciones. El archivo incluido aquí es un ejemplo mínimo. Para producción, reemplázalo por el GeoJSON completo de Mazatlán.

## Cómo subirlo a GitHub

1. Entra al repositorio donde vas a publicar el mapa.
2. Sube estos archivos en la raíz del repositorio:
   - index.html
   - secciones_aspirantes.json
   - mazatlan_secciones_5pct_wgs84.geojson
3. Ve a Settings > Pages.
4. En Source selecciona Deploy from a branch.
5. Selecciona branch `main` y carpeta `/root`.
6. Guarda.
7. El enlace quedará con una estructura similar a:
   https://murua-alvaro.github.io/NOMBRE_DEL_REPOSITORIO/

## Código para Softr

Pega este iframe en un bloque Embed / Custom Code de Softr:

<iframe
  src="https://murua-alvaro.github.io/NOMBRE_DEL_REPOSITORIO/"
  width="100%"
  height="900"
  style="border:0; border-radius:16px; overflow:hidden;"
  loading="lazy">
</iframe>

## Importante

El mapa cruza los datos usando `seccion`.
El GeoJSON debe tener en `properties` los campos:

- `seccion`
- `distrito_l`

El JSON de aspirantes debe tener claves por sección, por ejemplo:

{
  "2756": {
    "distrito_l": "22",
    "total_aspirantes": 14,
    "semaforo": "Amarillo",
    "color": "#FBC02D",
    "rango_edad_principal": "18 a 29",
    "edad_18_29": 8,
    "edad_30_44": 4,
    "edad_45_59": 2,
    "edad_60_mas": 0
  }
}
