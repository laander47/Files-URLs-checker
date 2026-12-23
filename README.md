# Analizador seguro de archivos y URLs

Aplicación web que busca señales de riesgo en archivos y enlaces **sin ejecutarlos ni abrirlos**. El análisis se hace en tu navegador.

## Funciones
- **Archivos (hasta 50 MB):** tipo real según su contenido, extensiones engañosas, macros de Office, JavaScript en PDF, ejecutables dentro de ZIP, patrones sospechosos y huella SHA-256.
- **URLs:** HTTPS, uso de `@`, direcciones IP, dominios que imitan marcas, acortadores, descargas de programas y dominio real de destino.
- Veredicto con puntuación y motivos, informe copiable, consulta en VirusTotal y resultados que se pueden eliminar y reordenar.

## Uso
Abre `index.html` en un navegador moderno. No requiere instalación. La tipografía se carga desde Google Fonts.

## Privacidad
Los archivos no se suben a ningún servidor. Al pulsar «Consultar en VirusTotal» se envía a ese servicio la URL o la huella del archivo.

## Limitaciones
No es un antivirus. Usa reglas sencillas, por lo que puede haber falsos positivos y falsos negativos. «Sin señales de riesgo» no significa que algo sea seguro. VirusTotal puede mostrar «Item not found» si no tiene información.

## Pruebas rápidas
| URL | Resultado esperado |
|---|---|
| `https://www.wikipedia.org` | Sin señales |
| `https://paypal.verificar-cuenta.example/login` | Sospechoso |
| `http://paypal.com@192.0.2.10/verify/login.exe` | Peligroso |

## Ideas futuras
Backend con las API de VirusTotal o Google Safe Browsing y análisis con ClamAV.

## Licencia
MIT
