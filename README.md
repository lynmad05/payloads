# Payloads para Pentesting - SQLi & XSS

Colección organizada de payloads comunes para pruebas de penetración autorizadas.

## ⚠️ Uso responsable
Usar **únicamente** en sistemas sobre los que tengas autorización explícita
(entornos propios, laboratorios como DVWA/bWAPP/Juice Shop, o engagements
con alcance firmado). El uso no autorizado de estos payloads contra sistemas
de terceros es ilegal.

## Estructura

```
sql_injection/
  boolean_based.txt    # Inferencia true/false (MySQL, PostgreSQL, Oracle, MSSQL, SQLite)
  time_based.txt        # Basados en retardo (SLEEP, pg_sleep, WAITFOR, DBMS_LOCK, etc.)
  union_based.txt       # Extracción de datos vía UNION SELECT
  error_based.txt       # Forzar errores que filtran datos
  stacked_queries.txt   # Múltiples sentencias (DROP, INSERT, EXEC, etc.)

xss/
  basic_reflected.txt   # Payloads clásicos (script, img, svg, etc.)
  attribute_based.txt   # Inyección dentro de atributos HTML
  dom_based.txt         # Pensados para sinks DOM (innerHTML, eval, location.hash)
  filter_evasion.txt    # Variantes para evadir filtros/WAF básicos
```

## Notas
- Los payloads time-based pueden generar carga/latencia real en el servidor objetivo; usalos con cuidado en producción.
- Los stacked queries (`;`) dependen de que el driver/API permita múltiples sentencias (no todos lo permiten, ej. muchas APIs MySQL con `mysqli_query` simple no lo soportan).
- Herramientas recomendadas para automatizar: `sqlmap` (SQLi), Burp Suite + `XSS Hunter` / `dalfox` (XSS).
