# Mi Amigo IA 🤖

Un proyecto para crear un asistente de IA simple y personal, diseñado para ser tu compañero digital. Esta IA aprende de tus gustos, recuerda información clave sobre ti y te ofrece consejos y compañía basados en lo que ha aprendido.

Construido con Python, este proyecto es un punto de partida perfecto para cualquiera interesado en la inteligencia artificial, el procesamiento del lenguaje natural y el aprendizaje automático, sin necesidad de librerías complejas para empezar.

![Robot friend waving](https://i.imgur.com/gT3d5t7.png)

---

## ✨ Características Principales

* 🧠 **Memoria Persistente**: La IA guarda todo lo que aprende sobre ti en un archivo `memoria.json`. De esta forma, cada conversación continúa donde la dejaste.
* ❤️ **Aprendizaje de Gustos**: Puedes decirle a la IA lo que te gusta (ej: "me gusta el anime") y lo recordará para futuras interacciones.
* 💬 **Conversación Interactiva**: Te saluda de forma personalizada, recuerda tu nombre y puede darte sugerencias sencillas cuando estás aburrido.
* 🧩 **Fácil de Entender y Modificar**: El código está escrito de forma clara y sencilla, ideal para que puedas añadir tus propias ideas y funcionalidades.

---

## 🚀 Cómo Empezar

Sigue estos pasos para tener tu propio Amigo IA funcionando en tu computadora.

### Prerrequisitos

* Asegúrate de tener [Python 3](https://www.python.org/downloads/) instalado en tu sistema.

### Instalación

1.  **Clona este repositorio** en tu máquina local:
    ```bash
    git clone [https://github.com/tu-usuario/mi-amigo-ia.git](https://github.com/tu-usuario/mi-amigo-ia.git)
    ```
    *(Recuerda reemplazar `tu-usuario` con tu nombre de usuario de GitHub).*

2.  **Navega al directorio** del proyecto:
    ```bash
    cd mi-amigo-ia
    ```

3.  **Ejecuta el script** de Python:
    ```bash
    python mejor_amigo_ia.py
    ```

¡Y listo! La consola se abrirá y podrás empezar a chatear con tu IA. La primera vez que lo ejecutes, creará el archivo `memoria.json` para empezar a conocerte.

---

## ✍️ Cómo Usarlo

Una vez que el programa esté en ejecución, puedes interactuar con tu IA usando frases simples. Aquí tienes algunos ejemplos:

* Para presentarte:
    > `hola`
    > `mi nombre es Alex`

* Para enseñarle tus gustos:
    > `me gusta programar en python`
    > `me gusta ver películas de ciencia ficción`

* Para pedirle una sugerencia:
    > `estoy aburrido`
    > `qué puedo hacer`

* Para terminar la conversación y guardar los cambios:
    > `adiós`
    > `salir`

---

## 🔮 Próximos Pasos

Este proyecto tiene un gran potencial para crecer. Aquí hay algunas ideas para futuras mejoras:

- [ ] **Integrar NLP**: Usar librerías como `spaCy` o `NLTK` para un análisis de texto más profundo y entender frases más complejas.
- [ ] **Conectar a APIs externas**: Darle la capacidad de consultar el clima, las noticias del día o buscar información en Wikipedia.
- [ ] **Implementar un modelo de lenguaje avanzado**: Conectar la IA a una API como la de OpenAI (GPT) o modelos de Hugging Face para respuestas mucho más naturales y coherentes.
- [ ] **Crear una interfaz gráfica**: Desarrollar una interfaz de usuario con `Tkinter`, `PyQt` o una interfaz web con `Flask` para que la experiencia sea más amigable.
- [ ] **Migrar la memoria a una base de datos**: Cambiar el archivo `json` por una base de datos como `SQLite` para una gestión de la memoria más robusta y escalable.

---

## 🤝 ¿Quieres Contribuir?

Este es un proyecto personal y de aprendizaje. Si tienes ideas para mejorarlo, sugerencias o encuentras algún error, ¡no dudes en abrir un **Issue** o enviar un **Pull Request**! Toda contribución es bienvenida.