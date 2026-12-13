# 🚕 TaxiAndes: Asistente del Conductor

Proyecto Final del Semillero · Equipo 3

Asistente conversacional con **LangChain** y **Google Gemini** para los conductores de la cooperativa TaxiAndes. Responde dudas sobre la normativa, lee la agenda manuscrita, ordena las carreras y calcula el cobro de cada pasajero.

## 👥 Integrantes

| Integrante | Parte del proyecto |
|---|---|
| Johan Ivan Torres Mendoza | Agente 1 |
| Yair Alejandro ochoa Arreaga | Agente 2 y Agente 3 |
| Melissa Denisse Montenegro Borja | Orquestador y Agente 4 |
| Joel Abraham Morales Pincay | NO TRABAJO |

## 🤖 Agentes

| Agente | Qué hace | Tecnología | Estado |
|---|---|---|---|
| 1. Normativa | Responde sobre tarifas y reglamento, y calcula el cobro | RAG con Chroma y `calcular_cobro` | Listo |
| 2. Lugares | Ubica paradas, recogidas y destinos | Chroma (un chunk por lugar, coordenadas en la metadata) | Listo |
| 3. Rutas | Ordena las carreras con menos km en vacío | `@tool`, grafo de calles y Dijkstra | Pendiente de integrar |
| 4. Multimodal | Lee la agenda manuscrita | Gemini visión | Listo |
| 5. Acción | Registra las carreras en `registro_carreras.txt` | `@tool` con validación | Pendiente de integrar |
| Orquestador | Conversa con el conductor y coordina los agentes | `create_agent` e `InMemorySaver` | Listo (con los agentes disponibles) |

**Modelos:** `gemini-3.1-flash-lite` (LLM y visión) y `gemini-embedding-2-preview` (embeddings).

## 📁 Estructura del proyecto

```
├── Agente1_Normativa_TaxiAndes.ipynb
├── Agente2_Lugares_TaxiAndes.ipynb
├── Agente4_Multimodal_TaxiAndes.ipynb
├── Orquestador_TaxiAndes.ipynb
├── base_conocimiento/
│   ├── 01_Ordenanza_Tarifaria_TaxiAndes.txt
│   └── 02_Reglamento_Operacion_Conductores.txt
├── datos_mapa/
├── imagenes/
│   └── agenda_carreras.png
└── README.md
```

## ▶️ Cómo ejecutarlo

1. Obtener una API key en [Google AI Studio](https://aistudio.google.com/apikey).
2. Instalar las librerías:

   ```bash
   pip install jupyter langchain langchain-google-genai langchain-chroma chromadb osmnx
   ```

3. Abrir `Orquestador_TaxiAndes.ipynb` en Jupyter.
4. Ejecutar las celdas en orden y pegar la API key cuando la pida. La clave no se guarda en el código.
5. La última celda abre el chat. Se termina escribiendo `salir`.

## 🛡️ Sistema de control

- Aplica la carrera mínima y distingue tarifa diurna y nocturna según la hora de inicio.
- No aplica descuento a la tarifa fija del aeropuerto.
- Avisa si faltan datos, si un lugar es ambiguo o si hay más de 2 maletas grandes.
- No inventa información que no esté en la normativa.

## 🧪 Casos de prueba

| Caso | Resultado esperado |
|---|---|
| Carrera mínima en la noche | USD 1,75 (sección 4) |
| Precio de un Uber al aeropuerto | "No tengo esa información" |
| Carrera desde "el parque" | Pregunta cuál parque |
| Misma distancia a las 18:50 y a las 19:05 | Tarifas distintas |
| Adulto mayor al aeropuerto | USD 26,00 fijos, sin descuento |

## 🎥 Video

https://drive.google.com/drive/folders/12uBIWmlN50VYChDmVw9i3MTH4A8aMl2d?usp=sharing

> El tarifario y el reglamento son documentos ficticios con fines académicos.
