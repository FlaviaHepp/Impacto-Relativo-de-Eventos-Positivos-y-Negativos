# 📉Impacto Relativo de Eventos Positivos y Negativos

Análisis Fundamental Calificado por Tipo de Evento

## 📌Descripción General

Este proyecto mide y compara el impacto promedio en el precio de distintos tipos de eventos corporativos, clasificados por su naturaleza (positiva o negativa), para un ticker específico.

En lugar de tratar todos los eventos como equivalentes, este análisis responde una pregunta clave:
¿qué tipo de noticia realmente mueve más el precio de esta empresa?

## 📍Insight Clave

¿Para un ticker determinado (ej. NVDA), los eventos positivos generan un impacto promedio mayor que los eventos negativos?

Este enfoque permite cuantificar:
- la sensibilidad real del mercado a cada tipo de noticia,
- el sesgo estructural del activo frente a buenas o malas noticias,
- la asimetría en la reacción del precio.

## 💼Valor de Negocio

Permite entender el perfil de riesgo informacional de un activo.

Útil para:
- trading event-driven,
- gestión de riesgo específica por ticker,
- análisis de reputación y resiliencia empresarial.

Ayuda a responder preguntas como:
- ¿el mercado perdona malas noticias?
- ¿las buenas noticias ya están descontadas?

Mejora la toma de decisiones antes de eventos futuros.

Fuentes de Datos
- eventos_corporativos
- ticker_id
- fecha
- tipo_evento
- precios_diarios
- ticker_id
- fecha
- close

## 🧠Lógica del Análisis

Se seleccionan eventos corporativos relevantes:
- Ganancias,
- Problemas Regulatorios,
- Acuerdos Comerciales.
- Para cada evento se calcula el rendimiento post-evento inmediato, usando:
  - el cierre del día del evento,
  - el cierre del día anterior.

Se agrupan los resultados por:
- ticker,
- tipo de evento.

Se calcula el impacto promedio porcentual por tipo de noticia.

## 📊Interpretación de Resultados

Impacto promedio positivo alto en Ganancias
→ El mercado premia fuertemente resultados positivos.

Impacto negativo moderado en eventos adversos
→ El mercado es tolerante o ya descuenta el riesgo.

Eventos negativos con mayor impacto que positivos
→ Perfil frágil, alta sensibilidad al downside.

Asimetría clara entre tipos de eventos
→ Sesgo estructural en la percepción del activo.

## 🧩Casos de Uso

- Preparación previa a earnings o anuncios clave.
- Comparación de sensibilidad entre empresas similares.
- Ajuste de exposición antes de eventos negativos.
- Modelos de scoring fundamental cuantitativo.
- Evaluación histórica de reputación de mercado.

## 🚀Posibles Extensiones

- Separar impactos positivos vs. negativos netos.
- Medir impacto a 3, 5 o 10 días post-evento.
- Normalizar por volatilidad histórica.
- Comparar resultados entre distintos tickers.
- Analizar dispersión además del promedio.

## ✒️Nota Final

No todas las noticias pesan igual.
Y no todas las empresas reaccionan igual a las noticias.

Este insight no mide si un evento es bueno o malo, mide qué tan en serio se lo toma el mercado 📊⚖️

## 👤Autora
Flavia Hepp Proyecto de SQL aplicó un análisis de riesgo basado en eventos.

***
📊 **No todas las noticias impactan igual… incluso en la misma acción.**

Cuando analizamos eventos en el mercado, solemos asumir:

👉 Buenas noticias → sube
👉 Malas noticias → baja

Pero la realidad es más interesante:

🧠 **Cada tipo de evento tiene un impacto distinto… incluso dentro del mismo activo.**

---

📈 En este análisis medí:

👉 El rendimiento promedio del precio tras distintos eventos:

* Ganancias 📊
* Problemas regulatorios ⚖️
* Acuerdos comerciales 🤝

---

⚠️ Pregunta clave:

👉 Para una acción como NVDA,
¿qué mueve más el precio?

* ¿Las buenas noticias (earnings)?
* ¿O las malas (riesgo regulatorio)?

---

💡 Resultado conceptual:

👉 No todos los eventos tienen el mismo “peso”
👉 Algunos generan movimientos consistentes
👉 Otros tienen impacto más débil o irregular

---

🚨 Insight clave:
**El mercado no reacciona solo a si la noticia es buena o mala…
reacciona a qué tipo de noticia es.**

---

🔍 ¿Qué permite este análisis?

✔️ Entender qué eventos realmente mueven un activo
✔️ Priorizar señales más relevantes
✔️ Diseñar estrategias event-driven más precisas

---

📉 Porque en trading, no alcanza con seguir noticias…
hay que saber **cuáles importan de verdad**.

---

#Quant #Trading #DataScience #EventDriven #Earnings #RiskManagement #Finanzas
