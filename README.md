# IA Inmobiliaria — Random Forest + Ollama/Mistral + Telegram

Proyecto individual que estima el precio de una vivienda a partir de un mensaje
libre enviado por Telegram, combinando un modelo de Machine Learning (Random
Forest) con un modelo de lenguaje local (Mistral vía Ollama).

## Objetivo

Construir un sistema conversacional que reciba un mensaje en lenguaje natural
(ej. *"Casa en Old Town de 120 metros cuadrados y 25 años"*), interprete los
datos con un LLM local, y use un modelo de Machine Learning entrenado sobre el
dataset Ames Housing para predecir el precio estimado.

## Arquitectura

```
Mensaje en Telegram
        ↓
Ollama + Mistral interpreta el texto
        ↓
Extrae sector + metros cuadrados + años de antigüedad
        ↓
Random Forest recibe los 3 datos
        ↓
Predice el precio
        ↓
Telegram responde únicamente con el precio estimado
```

## Dataset

Ames Housing (OpenML, ID 42165). Variables utilizadas:

| Dato solicitado | Variable original | Variable del modelo |
|---|---|---|
| Sector | `Neighborhood` | `Neighborhood` |
| Metros cuadrados | `GrLivArea` (ft²) | `Area_m2` |
| Años | `YearBuilt` + `YrSold` | `Antiguedad` |
| Precio (objetivo) | `SalePrice` | `SalePrice` |

## Contenido del repositorio

- `01_entrenamiento_random_forest_colab.ipynb` — notebook de entrenamiento (Google Colab).
- `bot_telegram_ollama.py` — bot que conecta Telegram, Ollama/Mistral y el modelo entrenado.
- `sectores_ames.json` — lista de sectores válidos del dataset.
- `requirements_local.txt` — dependencias para ejecutar el bot localmente.

> El archivo `modelo_casas.pkl` (modelo entrenado) no se incluye por su peso;
> se regenera ejecutando el notebook de Colab.

## Cómo ejecutarlo

1. Ejecutar el notebook en Google Colab y descargar `modelo_casas.pkl`,
   `sectores_ames.json` y `requirements_local.txt`.
2. Instalar [Ollama](https://ollama.com) y descargar el modelo:
   ```
   ollama pull mistral
   ```
3. Colocar `bot_telegram_ollama.py`, `modelo_casas.pkl`, `sectores_ames.json`
   y `requirements_local.txt` en la misma carpeta e instalar dependencias:
   ```
   pip install -r requirements_local.txt
   ```
4. Crear un bot en Telegram con [@BotFather](https://t.me/BotFather) y obtener el token.
5. Ejecutar el bot:
   ```
   python bot_telegram_ollama.py
   ```
   El token se solicita en tiempo de ejecución y nunca se guarda en el código.

## Ejemplo de uso

**Mensaje enviado a Telegram:**
> Casa en Old Town de 120 metros cuadrados y 25 años

**Respuesta del bot:**
> $184,350

## Advertencia académica

El resultado es una estimación educativa basada en datos históricos de Ames,
Iowa. No representa una tasación inmobiliaria profesional ni precios actuales
de Ecuador.
