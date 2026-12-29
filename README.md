<p align="center">
  <a href="https://ag.tavardt.com/es/">
    <img src="https://ag.tavardt.com/assets/img/tavardt-banner.png" alt="TAVARDT" width="1024" />
  </a>
</p>

# Auditor de Cabeceras HTTP & ENS & RGPD Art. 32

[![CI](https://github.com/TAVARDT-Espana/analisis-cabeceras-seguridad-ens/actions/workflows/ci.yml/badge.svg)](https://github.com/TAVARDT-Espana/analisis-cabeceras-seguridad-ens/actions/workflows/ci.yml)
[![TAVARDT Diagnóstico Web](https://img.shields.io/badge/TAVARDT-Diagn%C3%B3stico%20Web-1e00ff.svg)](https://tools.tavardt.com/es/analisis-cabeceras-seguridad/)
[![Python 3.8+](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

Esquema Nacional de Seguridad (ENS, RD 311/2022), RGPD Art. 32 y LOPDGDD para seguridad perimetral en España

***

## 1. Alcance Técnico y Normativo

* **Strict-Transport-Security (HSTS)** (`max-age >= 15552000s`)
* **Content-Security-Policy (CSP)**
* **Protección Anti-Clickjacking (X-Frame-Options / frame-ancestors)**
* **X-Content-Type-Options (nosniff)**
* **Referrer-Policy**
* **Permissions-Policy**
* **Ocultación de Versión de Servidor (Server / X-Powered-By)**

***

## 2. Uso Rápido (CLI Sin Dependencias)

```bash
python scanner.py https://ag.tavardt.com/es/
python scanner.py https://ag.tavardt.com/es/ --markdown --strict
```

```text
==============================================================
  TAVARDT: Auditor HTTP de Seguridad & ENS & RGPD Art. 32
==============================================================
  Objetivo: https://ag.tavardt.com/es/
  Puntuación:  [####################] 100/100 (Nota A+)
  Estado: CONFORME (>= 80)
==============================================================
```

***

## 3. Automatización en GitHub Actions (CI/CD)

```yaml
name: HTTP Security Audit
on: [push, pull_request]

jobs:
  http-security:
    runs-on: ubuntu-latest
    steps:
      - uses: TAVARDT-Espana/analisis-cabeceras-seguridad-ens@v1
        with:
          target: https://ag.tavardt.com/es/
          strict: "true"
          format: "markdown"
```

***

## 4. Pruebas Automatizadas

```bash
python -m unittest discover -s tests -p "test_*.py" -v
```

***

## 5. Preguntas Frecuentes (FAQ Legal y Técnico)

### 1. ¿Cómo se vinculan las cabeceras HTTP con el ENS y el RGPD Art. 32?

El ENS (RD 311/2022) y el Art. 32 del RGPD exigen medidas técnicas de protección en tránsito y mitigación de inyección de código. HSTS, CSP y `nosniff` cubren la capa HTTP perimetral.

### 2. ¿Por qué se penaliza mostrar versiones en `Server` o `X-Powered-By`?

Las guías del CCN-CERT recomiendan ocultar versiones exactas de servidores y lenguajes para dificultar la enumeración automatizada de vulnerabilidades.

### 3. ¿Sirve `CSP frame-ancestors` como alternativa a `X-Frame-Options`?

Sí. El auditor valida positivamente cualquiera de las dos directivas para prevenir clickjacking.

### 4. ¿Cuál es el `max-age` mínimo evaluado para HSTS?

Se exige al menos `15552000` segundos (6 meses), recomendando `31536000` (1 año).

### 5. ¿Cómo automatizar la verificación en GitHub Actions?

Añada la GitHub Action con `strict: "true"` para bloquear despliegues con puntuación inferior a 80/100.

***

## Enlaces Útiles

* **Analizador Web Gratuito:** https://tools.tavardt.com/es/analisis-cabeceras-seguridad/
* **Portal Corporativo:** https://ag.tavardt.com/es/
* **Contacto Técnico:** https://ag.tavardt.com/es/contacto/

***

## Licencia

Distribuido bajo la Licencia MIT. Consulte [LICENSE](LICENSE).

© 2026 TAVARDT.
