<div align="center">

<img src="images/logo.svg" width="96" alt="Logo de Talento">

# Talento

**La plataforma de reclutamiento con IA que muestra sus pruebas.**

Convierte una pila de CV en una base de talento que se consulta con palabras propias,<br>y respalda cada coincidencia con una cita del CV.

[Demo](#demo) · [Funciones](#funciones) · [Cómo funciona](#cómo-funciona) · [Arquitectura](#arquitectura) · [Decisiones técnicas](#decisiones-técnicas) · [Resultados](#resultados)

<img src="https://img.shields.io/badge/estado-en_producción-2ea44f" alt="estado: en producción"> <img src="https://img.shields.io/badge/IA-local-5b4fd6" alt="IA: local"> <img src="https://img.shields.io/badge/código-privado-555555" alt="código: privado">

<img src="https://img.shields.io/badge/React-TypeScript-3a31a8?logo=react&logoColor=white" alt="React: TypeScript"> <img src="https://img.shields.io/badge/Node.js-Express-3a31a8?logo=nodedotjs&logoColor=white" alt="Node.js: Express"> <img src="https://img.shields.io/badge/PostgreSQL-pgvector-3a31a8?logo=postgresql&logoColor=white" alt="PostgreSQL: pgvector"> <img src="https://img.shields.io/badge/Python-AI_worker-3a31a8?logo=python&logoColor=white" alt="Python: AI worker"> <img src="https://img.shields.io/badge/Ollama-local_LLMs-3a31a8?logo=ollama&logoColor=white" alt="Ollama: local LLMs">

[English](README.md) | **Español**

</div>

## Demo

https://github.com/user-attachments/assets/053e4b37-d96d-460c-96fa-6f76d6102b30

> [!NOTE]
> Este repositorio es una vitrina: el código fuente es privado. Las pantallas son del sistema real con datos ficticios, así que todas las personas, empresas y CV son inventados. En el video, las esperas de la IA están acortadas.

## Por qué Talento

Los CV se acumulan en PDF, muchos escaneados. Cuando se abre un puesto, alguien tiene que recordar quién se postuló, abrir los archivos de a uno y compararlos a ojo. Se pierden buenos candidatos y cuesta explicar por qué se eligió a una persona y no a otra.

Talento lee cada CV una vez, lo deja disponible para buscar y responde lo que importa: **quién encaja en este puesto y cómo se sabe.**

## Funciones

- **Del PDF a la ficha.** Digital o escaneado, cada CV se convierte en una ficha con experiencia, estudios, licencias, habilidades y un resumen.
- **Búsqueda en lenguaje natural.** «Chofer con licencia profesional y experiencia en cadena de frío» es una búsqueda completa. No hacen falta filtros ni palabras exactas.
- **Pruebas, no solo un puntaje.** Cada requisito excluyente se marca como cumplido o no, junto a la frase del CV que lo demuestra.
- **Finalistas, frente a frente.** Compara una terna y arma un podio con fortalezas, debilidades y el motivo de cada posición.
- **Preguntas al CV.** Un asistente de IA responde sobre un candidato y cita la fuente. Se ve en la demo; todavía no está en producción.
- **Privado por diseño.** Los modelos corren en equipos propios: los CV no se envían a un servicio de IA externo.

| Del PDF a la ficha | Búsqueda con pruebas |
|:---:|:---:|
| ![Ficha armada desde un PDF](images/profile.jpg) | ![Resultados con citas del CV](images/search.jpg) |
| **Comparación de finalistas** | **Preguntas al CV** |
| ![Podio con el motivo de cada posición](images/podium.jpg) | ![Asistente que responde con citas](images/assistant.jpg) |

## Cómo funciona

1. **Carga** de uno o varios PDF. Los escaneados pasan por OCR.
2. **Lectura.** Un modelo local arma la ficha y sus vectores.
3. **Búsqueda.** El pedido se interpreta como un puesto y sus requisitos excluyentes. La similitud vectorial encuentra a los candidatos y el modelo reordena a los mejores.
4. **Verificación.** Cada requisito se controla contra el CV, con su cita.
5. **Decisión.** Se comparan los finalistas, se hacen preguntas y se elige. La decisión siempre es de una persona.

## Arquitectura

```mermaid
flowchart LR
  U["Navegador<br/>React"] --> A["API<br/>Node.js + Express"]
  A --> D[("PostgreSQL<br/>datos · vectores · cola")]
  W["Worker de IA<br/>Python"] --> D
  W --> M["Modelos locales<br/>texto · embeddings · OCR"]
```

La API es dueña de usuarios, permisos, auditoría y esquema de la base. El worker es dueño de todo lo que usa IA. Se comunican solo por la base de datos.

## Decisiones técnicas

| Decisión | Por qué |
|---|---|
| **La cita tiene que existir** | El modelo debe copiar la frase que prueba un requisito. El código, no el modelo, controla que esa frase esté en el CV. Si no está, el resultado pasa a «verificar». |
| **La cola de trabajos vive en PostgreSQL** | La GPU atiende de a un pedido. `FOR UPDATE SKIP LOCKED` con prioridades hace que quien espera en pantalla pase antes que una carga masiva, y si un worker se cae, otro retoma el trabajo al vencer el plazo. Para cientos de trabajos por día no se justificaba sumar Redis. |
| **El CV y su trabajo se guardan juntos** | Van en la misma transacción: ningún documento queda sin procesar. |
| **Plataforma en TypeScript, IA en Python** | La lógica de IA ya estaba escrita y medida en Python. Reescribirla obligaba a medir su calidad de nuevo. |
| **Los cambios de IA se miden** | Un modelo o un prompt nuevo se prueba contra un conjunto de referencia antes de publicarse. |

## Resultados

Medido en esta demo: 60 CV ficticios en equipos propios. Una sola corrida, no es un benchmark.

| Paso | Tiempo |
|---|---:|
| Leer un CV y armar su ficha | ~20 s |
| Encontrar 10 candidatos entre 60 | 18 s |
| Controlar a esos 10 contra los requisitos | 79 s |
| Comparar 3 finalistas | 16 s |
| Responder una pregunta sobre un CV | ~2,4 s |

**Límite conocido.** Dos pasos pueden evaluar distinto el mismo CV. En esta demo, un candidato cumple todos los requisitos en la búsqueda y después el análisis profundo pone en duda su experiencia en cadena de frío. Por eso las pruebas están siempre a la vista.

## Autoría

Diseñado y desarrollado por **Jesús Verdini**, Technical Product Manager y Product Engineer, desde las primeras conversaciones con los usuarios hasta producción.

[Perfil de GitHub](https://github.com/pipo508)

<sub>© 2026. Todos los derechos reservados. No se otorga licencia para copiar o reutilizar el contenido de este repositorio.</sub>
