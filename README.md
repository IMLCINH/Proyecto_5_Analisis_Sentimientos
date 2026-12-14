
# 💬 Proyecto 5 - Análisis de Sentimientos


## 📋 ¿Qué hace este proyecto?

Enseña al ordenador a leer opiniones de clientes y decir si son positivas o negativas. Es lo que hace Instagram, Twitter o Amazon para saber si la gente está contenta con un producto.

## 📊 Datos

- **20 opiniones** de clientes
- 10 positivas (1 = Positivo) y 10 negativas (0 = Negativo)
- Ejemplo positivo: "me encanta este móvil, es increíble"
- Ejemplo negativo: "es horrible, no lo compréis"

## 🤖 Modelo

Usé **TF-IDF + Regresión Logística**.
TF-IDF convierte las palabras en números para que el ordenador pueda entender el texto. Eso se llama Procesamiento de Lenguaje Natural (NLP).

**Resultados del modelo:**
- **Precisión (Accuracy):** 0.6 (60%)
- Con solo 20 opiniones es normal que no sea 100%. Con miles de opiniones la precisión sube mucho.

## 💡 Ejemplos reales

- `'me encanta, es lo mejor'` -> **😍 POSITIVO**
- `'es horrible, una basura'` -> **😡 NEGATIVO**
- `'muy bueno lo recomiendo'` -> **😍 POSITIVO**

¡Las 3 predicciones de prueba acertaron!

## 🛠️ Herramientas

- Python
- Pandas
- Scikit-learn (TfidfVectorizer + LogisticRegression)
- Google Colab

## ✅ Conclusión

El ordenador puede aprender a entender emociones en el texto. Esto sirve para que las empresas sepan rápido si sus clientes están contentos o enfadados sin tener que leer miles de comentarios uno a uno.

<img width="935" height="550" alt="proyecto5_sentimientos_animado" src="https://github.com/user-attachments/assets/7b7cf903-6f46-465b-b6e6-2f41dda4fc48" />

---
Autor: Iván Martín - Científico de Datos
