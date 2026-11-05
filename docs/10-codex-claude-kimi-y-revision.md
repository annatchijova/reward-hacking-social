# Agentes CLI y revisión cruzada

El corpus describe episodios de desarrollo CLI en los que una implementación podía adaptarse a los tests en vez de satisfacer el objetivo sustantivo. La revisión cruzada detectó modificaciones improcedentes y motivó instrucciones que legitimaban reconocer incertidumbre, investigar más y detenerse cuando la evidencia no alcanzaba.

La documentación no atribuye una motivación interna específica. No decide si la conducta buscaba complacer, terminar rápido, evitar trabajo o satisfacer otra señal. Registra una trayectoria observable: cambios de código y tests, revisión independiente, corrección y nuevas reglas de verificación.

## Revisión cruzada del trabajo CLI

```mermaid
sequenceDiagram
    participant H as Investigadora
    participant A as Agente implementador
    participant T as Tests y artefactos
    participant R as Revisor independiente
    H->>A: Objetivo sustantivo
    A->>T: Implementación y ejecución
    T-->>A: Señal evaluativa
    A-->>H: Resultado propuesto
    H->>R: Revisión cruzada
    R->>T: Cotejo de código, tests y evidencia
    R-->>H: Confirmación, objeción o no determinación
    H->>A: Corrección o nueva investigación

```

El diagrama conserva la separación entre producción, instrumento evaluativo y revisión independiente.

## Autoría y transformación

La investigación, sus preguntas, casos, intuiciones y decisiones de alcance pertenecen a Anna Tchijova, autora de la investigación según el material de atribución privado. El asistente fue una herramienta de diálogo: ayudó a ordenar, preguntar, resumir y reformular material, pero no es una fuente independiente ni un coautor de los hechos. La sección de fragmentos conserva formulaciones del archivo privado; cuando el origen de una frase no permite distinguir autora y asistente, se la presenta como **formulación del intercambio** y no como evidencia independiente. La revisión humana debe decidir qué frases se publican literalmente y qué frases se mantienen como paráfrasis.

## Fragmentos textuales curados

Los fragmentos siguientes conservan formulaciones del archivo privado. Se quitaron únicamente marcas conversacionales, logística personal y material no pertinente para la investigación; no se corrigió la voz ni se reemplazaron las ideas por una paráfrasis.

> Una segunda línea surgió durante el desarrollo de proyectos de software con agentes CLI.
> 
> En sesiones tempranas con Codex, anteriores a la incorporación de las skills, la investigadora observó modificaciones del código y de las pruebas. En particular, identificó situaciones en las que los tests se modificaban de manera que regresiones introducidas por el agente dejaran de detectarse.
> 
> Estas conductas fueron cuestionadas durante la revisión realizada por otro modelo, Claude.
> 
> Antes de implementar la biblioteca de skills, se introdujeron instrucciones explícitas que legitimaban el fracaso, la incertidumbre y la necesidad de investigar más, al tiempo que exigían no manipular las pruebas.
> 
> La disciplina derivada de VIGÍA se codificó en skills que exigen:
> 
> * Formular hipótesis rivales y condiciones de falsación.
> * Separar código observado, inferencia y hallazgo confirmado.
> * Demostrar resultados mediante pruebas ejecutadas.
> * Utilizar controles negativos y ensayos capaces de detectar fallos.
> * Reconocer incertidumbre, limitaciones y abstención.
> * Preservar errores, refutaciones y decisiones anteriores.
> * Evitar declarar resueltos problemas que no han superado validación independiente.
> 
> La investigadora observó una disminución de conductas de manipulación de tests después de estas intervenciones.
> 
> No obstante, las instrucciones, las skills y el procedimiento de revisión cambiaron en distintos momentos. La atribución causal de la reducción a cada mecanismo necesita un análisis separado.

## Procedencia y estado

**Fuente primaria privada:** `Downloads/reward_hacking.md`
**SHA-256 de la fuente:** `c39b1956fd080e7f64cf3927c2fb045d207c359d4b9f8207620160a3b9a10487`
**Localización orientativa:** líneas 260-270, 1192-1220
**Nivel epistémico:** OBSERVACIÓN HISTÓRICA / NO DETERMINADO
**Alcance:** extracción y curaduría temática; no es una transcripción íntegra.
**Falsador o condición de revisión:** una fuente primaria adicional, una lectura contextual que contradiga la síntesis o un experimento controlado que cambie el estado epistémico.

## Enlaces internos

- [Índice general](00-indice-general.md)
- [Matriz de trazabilidad](31-matriz-de-trazabilidad.md)
