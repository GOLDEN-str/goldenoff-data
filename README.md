# GoldenOff Data

Repositorio público de **paquetes regionales de navegación sin conexión** para [GoldenOff](https://github.com/GOLDEN-str/goldenoff-data).

Este repositorio distribuye los **datos** necesarios para calcular rutas con GoldenOff Routing Engine. El código de la aplicación y las bases de datos privadas del usuario no se publican aquí.

## Estado

- **Catálogo:** [`catalog.json`](catalog.json), preparado inicialmente sin regiones anunciadas.
- **Primera región prevista:** Pátzcuaro urbano, Michoacán, México.
- **Descargas públicas:** pendientes de publicar y verificar.

**Importante:** que una región esté compilada localmente no significa que ya esté disponible para descargar. Una región solo debe aparecer en el catálogo cuando los archivos de la Release sean accesibles, los tamaños y SHA-256 estén verificados, y la instalación haya sido probada.

## Cómo se publicará una región

1. Compilar con `GoldenOff Graph Compiler` en el proyecto de desarrollo.
2. Auditar el grafo y verificar rutas con el motor offline.
3. Publicar como activos de **GitHub Releases** el archivo `*.gor.sqlite` y su manifiesto `*.gor.sqlite.manifest.json`, sin alterar sus contenidos.
4. Verificar que los dos activos se descarguen públicamente por HTTPS.
5. Registrar en `catalog.json` los metadatos correctos, URL reales, hashes y tamaños, según el contrato que adopte el cliente GoldenOff.
6. Probar en la app la descarga, verificación, instalación y una ruta completamente sin internet.

**No subir los grandes archivos SQLite como commits habituales:** distribuirlos como archivos adjuntos de Releases. El manifiesto existente del compilador es la fuente de metadatos de integridad; no inventar hashes.

## Formato del catálogo

El archivo `catalog.json` contiene un objeto con `schema_version` y `regions`. Mientras no haya una Release real verificada, `regions` estará vacío. **La estructura detallada de una entrada se definirá y validará junto al cliente de descargas** antes de publicar Pátzcuaro; no es aún un contrato definitivo de API.

## Alcance de los datos

Los grafos viales permiten **calcular rutas**. Los mapas visuales offline, las teselas y los catálogos de puntos de interés son artefactos distintos, todavía no incluidos por defecto.

La cobertura de una región puede ser urbana o parcial. Sus límites y las conexiones recortadas deberán describirse con precisión; ningún paquete garantiza por sí mismo todas las rutas de un municipio o estado.

## Datos y licencias

Los datos viales se basan en **OpenStreetMap © colaboradores de OpenStreetMap** y pueden estar sujetos a las obligaciones de la licencia **Open Database License (ODbL) 1.0**.

- [Copyright, atribución y licencias de OpenStreetMap](https://www.openstreetmap.org/copyright)
- [Texto de la licencia ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/)

Antes de distribuir bases de datos derivadas, revisar las obligaciones de atribución, licencia, avisos y disponibilización de la base derivada, según corresponda.

---

**GoldenOff — Tu compañero de ruta.** 🐕
