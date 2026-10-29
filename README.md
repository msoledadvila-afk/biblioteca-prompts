# Prompt Studio PCA™ · Talento Impulsa Consulting

Biblioteca de 64 prompts del Modelo PCA™ — Productividad Consciente Aumentada, construidos con el marco C.R.E.F.™ para que un equipo use la IA con criterio compartido.

> El repositorio se llama `biblioteca-prompts`; el producto es **Prompt Studio PCA™**.

**Estado:** Producción · público
**App:** [prompts-studio-pca.netlify.app](https://prompts-studio-pca.netlify.app)

## Qué hace

- 64 prompts organizados por área de trabajo, listos para copiar y adaptar
- Cada prompt sigue el marco C.R.E.F.™
- Instancias configurables por consultora o equipo cliente

## Lugar en el Modelo PCA™

El Modelo PCA™ trabaja en tres momentos: Ordenar → Delegar → Sostener. Prompt Studio PCA™ acompaña el momento Delegar: da al equipo instrucciones claras y repetibles para trabajar con IA, dentro del Protocolo de Humanismo Digital.

> Los objetivos del Modelo PCA™ son recuperar entre 5 y 10 horas semanales y tener respuesta en 48 a 72 h. Son objetivos de trabajo, no resultados garantizados.

## Stack

| Capa | Tecnología |
| --- | --- |
| Frontend | React 18 + Babel en el navegador, archivo único |
| Datos | Firebase Firestore (Compat SDK), proyecto propio de Prompt Studio |
| Acceso | Firebase Auth |
| Hosting | Netlify |

## Seguridad

La `apiKey` de Firebase que aparece en el código es pública por diseño. La protección está en las Reglas de Firestore y en los dominios autorizados del proyecto.

## Licencia

© 2026 Talento Impulsa Consulting. Todos los derechos reservados. Código visible solo como referencia; no se autoriza su reutilización comercial.

---

**Talento Impulsa Consulting** · [talentoimpulsa.com.ar](https://talentoimpulsa.com.ar)
hola@talentoimpulsa.com.ar · presupuestos@talentoimpulsa.com.ar
