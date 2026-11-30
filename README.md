# 🧠 LógicaU

App web para practicar **lógica proposicional, álgebra booleana, circuitos, conjuntos y mapas de Karnaugh**. Pensada para estudiantes universitarios y diseñada para usarse cómodamente desde el celular.

🔗 **Pruébala aquí:** https://TU-USUARIO.github.io/logicau/

## Qué incluye

| Sección | Qué puedes hacer |
|---|---|
| 📊 **Tablas** | Generar tablas de verdad con columnas intermedias y clasificar la proposición (tautología, contradicción o contingencia). Practicar rellenando tablas, en opción múltiple o en modo examen. |
| ⚖️ **Leyes** | Comprobar si dos expresiones son equivalentes y verificar leyes lógicas (De Morgan, distributiva, absorción, contrapositiva, etc.). |
| 🔌 **Circuitos** | Reducir expresiones con Quine-McCluskey y dibujar el circuito de compuertas original y el reducido. |
| 🔵 **Conjuntos** | Calcular operaciones (∩ ∪ − Δ complemento), ver diagramas de Venn y comparar igualdades. |
| 🎯 **Práctica** | Ejercicios al azar con corrección automática y explicación del concepto después de cada respuesta. |
| 🗺️ **Karnaugh** | Mapas de 2 a 4 variables con grupos coloreados y expresión mínima. |
| 🪜 **Pasos** | Simplificar expresiones paso a paso eligiendo la ley que aplicas en cada momento. |

### Exámenes e historial

- Modo examen de 10 preguntas y 10 minutos: tablas de verdad, conjuntos, leyes y reducción, Karnaugh, circuitos o mixto.
- Tres niveles de dificultad: fácil, medio y difícil.
- Revisión con explicación de cada pregunta y resumen por tema con qué repasar.
- Historial de notas, con exportación a CSV. Se guarda en el navegador de cada persona.

## Cómo escribir las expresiones

| Operación | Símbolo | Teclado |
|---|---|---|
| Negación | ¬ | `~` o `!` |
| Conjunción | ∧ | `&` |
| Disyunción | ∨ | `\|` |
| Condicional | → | `->` |
| Bicondicional | ↔ | `<->` |
| O exclusivo | ⊕ | `^` |

Ejemplo: `(p->q)<->(~q->~p)`

En conjuntos se usa `&` para ∩, `|` para ∪, `-` para la diferencia, `^` para Δ y `~` para el complemento.

## Cómo usarla

Es un solo archivo, `index.html`, sin instalación ni servidor. Se puede abrir directamente en el navegador o publicar con GitHub Pages.

La fuente Nunito se carga desde Google Fonts; sin conexión se usa la fuente del sistema y todo sigue funcionando.

## Tecnología

HTML, CSS y JavaScript puro, sin dependencias.
