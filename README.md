# Tlamati 

> *Del náhuatl **tlamatini** (el que sabe, el investigador).*  
> Pipeline modular de química computacional y cribado virtual (*virtual screening*) para la evaluación fisicoquímica y filtrado de candidatos a fármacos.

---

## Descripción general

**Tlamati** es un entorno experimental diseñado para automatizar el análisis inicial de moléculas bioactivas antes de etapas avanzadas de modelado o síntesis. El proyecto conecta la extracción de datos experimentales reales desde bases de datos públicas con filtros farmacocinéticos automatizados en Python.

* **Idioma principal del repositorio:** Español (documentación, cuadernos y comentarios de código).
* **Próximas traducciones:** Inglés (`README.en.md` y versión paralela de cuadernos), japonés y otros idiomas en futuras versiones.

---

## Estructura del repositorio

```text
tlamati/
├── notebooks/
│   └── es/
│       ├── Tlamati-v0.1.ipynb   # Evaluador base: Regla de los 5 de Lipinski y controles de referencia
│       └── Tlamati-v0.2.ipynb   # Conexión en vivo a la API de ChEMBL y tabulación por potencia (IC50)
├── README.md                    # Documentación principal (Español)
└── requirements.txt             # Dependencias del entorno (rdkit, chembl_webresource_client, pandas)
```
