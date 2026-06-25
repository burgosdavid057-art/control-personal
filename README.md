# 🎯 Control Personal

App local para controlar gasto en comida (calle/domicilio), horarios y hábitos.
Un solo archivo, sin instalar nada, datos privados en tu navegador.

## Cómo usar
1. Abre `index.html` con doble clic (se abre en tu navegador).
2. Para que quede a mano: clic derecho → *Crear acceso directo* en el escritorio,
   o márcala como favorito en el navegador.

## Qué hace
- **📊 Resumen:** gasto de hoy y del mes en comida fuera, presupuesto, racha, ahorro y meta de ahorro.
- **➕ Registrar:** anota en 2 toques cada comida (calle / domicilio / cociné / mercado).
- **⏰ Horarios:** define tus horas de comida y el plan del día (evita pedir por improvisar).
- **🧠 Hábitos:** check-in diario, racha cocinando y tus reglas personales.
- **🤖 Coach IA:** asistente conectado a la API gratuita de Groq que ve tus datos reales y te
  aconseja, te dice cuánto ahorrar y te frena cuando vas a pedir domicilio.
- **⚙️ Ajustes:** presupuesto, costo típico de domicilio, meta de ahorro, exportar respaldo, borrar todo.

## Activar el Coach IA (gratis)
1. Entra a **console.groq.com** y crea una cuenta.
2. En **API Keys → Create API Key**, copia la key (empieza por `gsk_...`).
3. En la app, pestaña **🤖 Coach IA**, pega la key y elige modelo (Llama 3.3 70B recomendado).
4. La key se guarda solo en tu navegador. **No subas este archivo a internet con la key dentro.**

No se hace "fine-tuning": la IA se personaliza con tus datos reales (gastos, racha, reglas,
presupuesto) que se le envían como contexto en cada mensaje. Resultado a tu medida, gratis e instantáneo.

## Datos
Se guardan en `localStorage` de este navegador (no se suben a ninguna nube).
Usa **Exportar respaldo** en Ajustes para guardar una copia `.json`.

## Ideas a futuro (reusable para "otros fines")
- Convertirlo en PWA instalable en el celular.
- Sincronizar con n8n / Google Sheets para reportes automáticos.
- Categorías genéricas (no solo comida): transporte, antojos, suscripciones.
- Notificaciones a la hora de comer.
