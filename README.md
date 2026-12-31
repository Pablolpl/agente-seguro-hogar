# Asistente de seguro de hogar: agente RAG en n8n

Agente de IA que responde dudas sobre las condiciones generales de un seguro de hogar. Busca en el documento antes de contestar, cita el apartado y avisa cuando la respuesta no aparece.

**Resultado:** 75 % de aciertos en 20 preguntas y ninguna respuesta inventada en las 5 que no estaban en el documento.

## Cómo funciona

1. **Carga:** un formulario recibe el PDF, que se divide en fragmentos y se convierte en vectores (`text-embedding-3-small`).
2. **Consulta:** el agente (`gpt-5.4-mini`) busca los fragmentos más parecidos a la pregunta y responde solo con ellos.

Instrucciones principales del agente:

- Usar solo la información del documento.
- Separar coberturas, exclusiones y límites económicos.
- No confirmar nunca si un siniestro concreto está cubierto.

## Evaluación

Documento de prueba: condiciones generales públicas de un seguro de hogar (134 páginas). Comparé cada respuesta con el texto original.

| Tipo de pregunta | Aciertos | Parciales | Fallos |
|---|---|---|---|
| La respuesta está en el documento (15) | 10 | 3 | 2 |
| La respuesta no está (5) | 5 | 0 | 0 |
| **Total (20)** | **15** | **3** | **2** |

"Parcial" significa que el dato es correcto, pero falta una condición importante.

### Qué falla y por qué

- **Omite condiciones (3 casos).** Da bien la cifra, pero no dice, por ejemplo, que hay que tener contratada otra garantía.
- **No encuentra el dato (2 casos).** No localizó el límite por hurto ni el máximo anual de reparaciones de electrodomésticos, aunque los dos están en el documento.
- **Cita mal el apartado** en 2 respuestas.

### Qué mejoré durante las pruebas

La primera versión presentaba como posible cobertura la reparación de tuberías dañadas por congelación, que está excluida. Añadí reglas para distinguir coberturas, exclusiones y límites, y el agente pasó a responder bien esa pregunta.

## Limitaciones

- Es una prueba de concepto. No debe usarse con clientes sin mejoras y supervisión humana.
- Son 20 preguntas y una sola pasada: el 75 % es orientativo, porque las respuestas varían entre ejecuciones.
- El almacén de vectores es temporal y se pierde al reiniciar n8n.

## Próximos pasos

- Recuperar más fragmentos por pregunta y hacerlos más grandes.
- Repetir la evaluación con preguntas nuevas.
- Usar un almacén de vectores permanente.

## Cómo probarlo

1. En n8n, importa `Asistente seguro de hogar (PDF + chat).json`.
2. Conecta tu credencial de OpenAI en *Modelo de chat* y en los dos bloques de *Embeddings*.
3. Ejecuta el formulario y sube un PDF sin datos personales.
4. Abre el chat y pregunta.

Flujo creado con ayuda del asistente de n8n.

**Autor:** Pablo Lamas Pillo · [LinkedIn](https://linkedin.com/in/pablo-lamas-pillo-710b75113)
