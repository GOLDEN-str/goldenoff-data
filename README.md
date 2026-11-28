# GoldenOff Data

Repositorio público de **paquetes regionales de navegación sin conexión** para [GoldenOff](https://github.com/GOLDEN-str/goldenoff-data).

Este repositorio distribuye los **datos** necesarios para calcular rutas con GoldenOff Routing Engine. El código de la aplicación y las bases de datos privadas del usuario no se publican aquí.

## Estado

- **Catálogo:** [`catalog.json`](catalog.json), con Pátzcuaro urbano registrado pero todavía deshabilitado para clientes.
- **Primera Release publicada:** [Pátzcuaro urbano v1.0.0](https://github.com/GOLDEN-str/goldenoff-data/releases/tag/patzcuaro-urbana-v1.0.0).
- **Siguiente paso:** verificar las descargas completas, el manifiesto y la instalación en la app antes de activar la región.

**Importante:** que una región esté compilada localmente no significa que ya esté disponible para descargar. Una región puede registrarse en el catálogo al publicarse la Release, pero debe permanecer con `enabled: false` hasta que se comprueben las descargas reales, la integridad y la instalación en la aplicación.

## Cómo se publicará una región

1. Compilar con `GoldenOff Graph Compiler` en el proyecto de desarrollo.
2. Auditar el grafo y verificar rutas con el motor offline.
3. Publicar como activos de **GitHub Releases** el archivo `*.gor.sqlite` y su manifiesto `*.gor.sqlite.manifest.json`, sin alterar sus contenidos.
4. Verificar que los dos activos se descarguen públicamente por HTTPS.
5. Registrar en `catalog.json` los metadatos correctos, URL reales, hashes y tamaños, según el contrato que adopte el cliente GoldenOff.
6. Probar en la app la descarga, verificación, instalación y una ruta completamente sin internet.

**No subir los grandes archivos SQLite como commits habituales:** distribuirlos como archivos adjuntos de Releases. El manifiesto existente del compilador es la fuente de metadatos de integridad; no inventar hashes.

## Formato del catálogo

El archivo `catalog.json` contiene un objeto con `schema_version` y `regions`. `regions` contiene una entrada inicial de Pátzcuaro con sus URL y los SHA-256 que informa GitHub para los activos. La entrada está **deshabilitada** mientras no se complete la prueba de instalación. **Este catálogo aún no es un contrato definitivo de API**: se debe alinear y validar con el cliente de descargas antes de habilitar la región.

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
