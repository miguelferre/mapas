# Mapas

Galería de mapas de Miguel Ferreiro García: Galicia en 3D, ríos, rías y una carta náutica de 1838, dibujados con modelos de elevación, LiDAR, batimetría e imagen de satélite. Página estática en español e inglés.

Web: https://miguelferre.github.io/mapas/ (GitHub Pages).

## Qué hay aquí

| Fichero | Qué es |
|---|---|
| `index.html` | La página: filas justificadas y vista a pantalla completa (flechas, Esc, enlace por `#id`). Sin dependencias. |
| `galeria.json` | Los mapas: título, lugar, año, crédito, proporción y rutas. |
| `og.jpg`, `favicon.svg` | Imagen para compartir (recorte de «Galicia vista desde el Atlántico», con su crédito; CC BY-NC-SA 4.0) e icono. |
| `img/` | Copias WebP de 2400 px de lado largo. |
| `mini/` | Miniaturas WebP de 640 px. |
| `fonts/` | Allo 1.0.3 (Josh Puckett), con su licencia SIL OFL 1.1 en `fonts/OFL.txt`. |

`img/`, `mini/` y `galeria.json` no se editan a mano. Salen del script `scripts/exportar_web.py` del proyecto local `mapas-relieve`, que lee la selección de `finales/galeria-seleccion.json`. Los originales no están en este repositorio.

## Para ver la página en local

```
python -m http.server 8792 --bind 127.0.0.1
```

Después abre http://127.0.0.1:8792/.

## Fuentes de datos y licencias

Cada mapa lleva su crédito en la vista a pantalla completa. Textos copiados de la web de cada fuente el 2026-11-26.

| Mapa | Datos | Licencia de los datos |
|---|---|---|
| Galicia vista desde el Atlántico (2 versiones: satélite, y con altitudes y nombres) | Copernicus DEM GLO-30 y GLO-90; EMODnet DTM 2024; EOxCloudless 2025 (EOX, Sentinel-2); límite y ríos de OpenStreetMap (solo la versión con nombres) | Licencia de ESA para Copernicus DEM; CC BY 4.0; **CC BY-NC-SA 4.0**; ODbL |
| El Yarlung Tsangpo y el Kyi Chu (Lhasa) | Copernicus DEM GLO-30; ejes de río de OpenStreetMap | Licencia de ESA para Copernicus DEM; ODbL |
| La ría de Muros e Noia y el Tambre | MDT02 (IGN); MBAR24 (IHM); EMODnet DTM 2024; agua continental de OpenStreetMap | CC BY 4.0; **CC BY-NC 4.0**; CC BY 4.0; ODbL |
| Boca do Río, Carnota | MDT02 2015 (IGN); ejes de río de OpenStreetMap | CC BY 4.0; ODbL |
| El río Ahuriri | Canterbury LiDAR 1m DSM (2020-2023), LINZ y Environment Canterbury | CC BY 4.0. Eje del río dibujado a mano |
| La ría sobre la carta náutica de 1838 | «Plano de la Ría de Muros y de Noya» (1838, corr. 1868), Museo Naval A-10151_14, copia digital del Ministerio de Cultura vía BVPB | CC BY. Relieve de tierra y fondo: fuente sin confirmar |

Las imágenes no tienen una licencia abierta general. La de la ría de Muros e Noia usa MBAR24 del IHM, que no permite el uso comercial. Las dos de Galicia en 3D usan EOxCloudless, con licencia CC BY-NC-SA 4.0: no permite el uso comercial y obliga a compartir la obra derivada con la misma licencia. Por eso esas dos imágenes se publican con CC BY-NC-SA 4.0.

## Fuentes

- Copernicus DEM: https://dataspace.copernicus.eu/explore-data/data-collections/copernicus-contributing-missions/collections-description/COP-DEM
- IGN, condiciones de la licencia: https://www.ign.es/resources/licencia/Condiciones_licenciaUso_IGN.pdf
- IHM, licencia de MBAR24: https://cdihm.cnig.es/CentroDescargasIHM/licencia/LICENCIA_GENERICA_MBAR24_CDIHM_V2.pdf
- EMODnet Bathymetry: https://emodnet.ec.europa.eu/en/bathymetry
- EOxCloudless: https://cloudless.eox.at (licencia CC BY-NC-SA 4.0, consultada el 2026-11-26)
- LINZ, atribución de datos de elevación: https://www.linz.govt.nz/products-services/data/licensing-and-using-data/attributing-elevation-or-aerial-imagery-data
- Carta de 1838 en la BVPB: https://bvpb.mcu.es/es/consulta/registro.do?id=477111
- OpenStreetMap: https://www.openstreetmap.org/copyright y la guía de atribución https://osmfoundation.org/wiki/Licence/Attribution_Guidelines (consultadas el 2026-11-26). La guía pide un crédito visible sin interacción: la página lo pone al pie, con todos los créditos.

El crédito de EMODnet resume la frase oficial de sus términos de uso y añade el DOI del DTM 2024 que da su página. Los créditos de Lhasa, Carnota y la ría citan OpenStreetMap porque los ejes de río y el agua continental salen de OSM, según las notas de cada mapa.
