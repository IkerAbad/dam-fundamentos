# FirstALProject

Mi primer proyecto en AL, el lenguaje de extensiones de Microsoft Dynamics 365 Business Central (abril-mayo de 2023). La extensión se llama `WDTU` y gira en torno a un caso de emisoras de radio: programas, tipos de programa, listas de reproducción, oyentes y fans.

## Qué hay

- `src/table`: tablas como `RadioShow`, `RadioShowType`, `PlaylistHeader`, `PlaylistLine`, `RadioShowEntry`, `ListenershipEntry`, `Publisher` o `RadioShowFan`, y una extensión de la tabla `Item`.
- `src/page`: listas, fichas, subpáginas y factboxes de esas tablas, más algunas páginas de pruebas (`Customer`, `DateFormula`, `LotAvailbyBin`).
- `src/report` y los ficheros `RadioShows.RDLC` y `*.docx`: informes de programas, programas por tipo y lista de promoción de fans.
- `src/codeunit`, `src/query` y `src/xmlport`: un servicio web, utilidades de fórmulas de fecha, consultas y una importación de valoraciones.
- Apunta a la plataforma 22 de Business Central (`app.json`).

No he podido compilarla ni desplegarla: no tengo el compilador de AL ni un entorno de Business Central, así que no he comprobado que funcione.

## Cómo abrirlo

Abre la carpeta en Visual Studio Code con la extensión de AL Language, descarga los símbolos de un entorno de Business Central y compila con `Ctrl+Shift+B`.

## Licencia

MIT, ver [LICENSE](LICENSE).

---

# FirstALProject (English)

My first AL project, the extension language of Microsoft Dynamics 365 Business Central (April to May 2023). The extension is called `WDTU` and revolves around a radio-station case: shows, show types, playlists, listeners and fans.

## What's inside

- `src/table`: tables such as `RadioShow`, `RadioShowType`, `PlaylistHeader`, `PlaylistLine`, `RadioShowEntry`, `ListenershipEntry`, `Publisher` or `RadioShowFan`, and an extension of the `Item` table.
- `src/page`: lists, cards, subpages and factboxes for those tables, plus a few test pages (`Customer`, `DateFormula`, `LotAvailbyBin`).
- `src/report` and the `RadioShows.RDLC` and `*.docx` files: reports for shows, shows by type and a fan promotion list.
- `src/codeunit`, `src/query` and `src/xmlport`: a web service, date-formula helpers, queries and a ratings import.
- Targets Business Central platform 22 (`app.json`).

I could not compile or deploy it: I do not have the AL compiler or a Business Central environment, so I have not checked that it works.

## Opening it

Open the folder in Visual Studio Code with the AL Language extension, download the symbols from a Business Central environment and build with `Ctrl+Shift+B`.

## License

MIT, see [LICENSE](LICENSE).
