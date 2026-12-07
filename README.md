# Análisis inferencial de la renta disponible y dificultad financiera según el régimen de tenencia en España (ECV 2025)

**Autor:** Fernando Roselló Sánchez  
**Año:** 2026  
**Herramientas:** R (`dplyr`, `ggplot2`, `scales`, `knitr`), R Markdown

---

## Objetivo del proyecto
Este repositorio contiene un análisis estadístico descriptivo e inferencial sobre las diferencias en el nivel de bienestar económico (medido a través de la **renta disponible por unidad de consumo**) y la percepción subjetiva de **dificultades para llegar a fin de mes** entre los hogares españoles en régimen de propiedad y en régimen de alquiler a precio de mercado.

Las tres preguntas de investigación abordadas son:
1. ¿Cuál es el nivel medio de renta disponible por unidad de consumo en hogares propietarios frente a inquilinos de mercado?
2. ¿Existen diferencias estadísticamente significativas entre la renta media de ambos grupos?
3. ¿Es significativamente mayor la proporción de hogares con dificultades para llegar a fin de mes entre los inquilinos frente a los propietarios con hipoteca y sin hipoteca?

---

##  Datos y variables
Los datos proceden de los microdatos de hogares de la **Encuesta de Condiciones de Vida (ECV) 2025** publicados por el Instituto Nacional de Estadística (INE). De las 29.369 observaciones originales se emplean **26.638 hogares** tras excluir casos sin respuesta en dificultad financiera y los regímenes de alquiler inferior al mercado y cesión gratuita.

| Variable ECV | Descripción | Uso en el análisis |
| :--- | :--- | :--- |
| `HH021` | Régimen de tenencia de la vivienda | Agrupación en Propiedad (con/sin hipoteca) y Alquiler a precio de mercado |
| `vhRentaa` | Renta disponible total del hogar del año anterior (€) | Numerador de la renta por unidad de consumo |
| `HX240` | Unidades de consumo (escala OCDE modificada) | Denominador de la renta por unidad de consumo (`renta_uc`) |
| `HS120` | Capacidad del hogar para llegar a fin de mes (1 a 6) | Indicador binario de dificultad financiera (categorías 1 a 3) |

---

## Metodología estadística
* **Estimación puntual e intervalos de confianza (95 %):** Construcción de intervalos asintóticos para medias y proporciones apoyados en el **Teorema Central del Límite** (dado el elevado tamaño muestral: $n = 22.905$ en propiedad y $n = 3.733$ en alquiler, frente a la asimetría positiva de la renta).
* **Contraste de diferencia de medias:** Prueba asintótica bilateral para muestras independientes con varianzas desconocidas ($\alpha = 0,05$) y análisis de robustez comparando únicamente propietarios con hipoteca frente a inquilinos.
* **Contraste de diferencia de proporciones:** Pruebas unilaterales mediante aproximación normal desagregando entre propiedad sin hipoteca, propiedad con hipoteca y alquiler de mercado.

---

## Principales resultados
* **Brecha de renta disponible:** La renta media estimada por unidad de consumo es de **25.374,8 €** en los hogares propietarios (IC 95 %: 25.184,1 € – 25.565,5 €) frente a **20.025,7 €** en los inquilinos (IC 95 %: 19.617,7 € – 20.433,7 €).
* **Diferencia significativa:** Los propietarios disponen en promedio de **5.349,1 € más** por unidad de consumo ($z = 23,28$, $p < 10^{-16}$), diferencia que se mantiene al comparar solo con propietarios hipotecados (**5.960,7 €**) y es significativa.
* **Dificultad para llegar a fin de mes:** Declaran dificultades el **61,7 %** de los hogares en alquiler, el **47,9 %** de los propietarios con hipoteca y el **32,8 %** de los propietarios sin hipoteca (diferencias estadísticamente significativas de 28,9 para los hogares propietarios sin hipoteca y 13,7 puntos porcentuales en los propietarios con hipoteca respecto al alquiler).

---

## Limitaciones metodológicas
* **Alcance descriptivo:** Los resultados muestran diferencias entre grupos sin controlar por variables (edad, región o patrimonio entre otras), por lo que no implican causalidad.
* **Diseño muestral:** La ECV es una encuesta estratificada y por etapas; al no aplicar factores de elevación en la inferencia, los intervalos de confianza pueden ser ligeramente más estrechos que los poblacionales.
* **Medición del gasto en vivienda:** La renta disponible utilizada no descuenta el pago mensual de hipoteca o alquiler, ni incorpora la información completa de las 6 categorías originales de `HS120`.


## Próximas mejoras 
El análisis actual constituye una primera versión cerrada y reproducible, pero está previsto ampliarlo en futuras iteraciones con las siguientes mejoras_
* **Diagnóstico formal y tamaño del efecto:** Incorporar contrastes formales de normalidad y medidas del tamaño del efecto (**d de Cohen** para medias y **$h$ de Cohen** para proporciones) para evaluar la magnitud práctica más allá de la significación estadística.
* **Inferencia robusta y muestreo complejo:** Incorporar los factores de elevación y el diseño estratificado de la ECV (mediante el paquete `survey`), así como intervalos de confianza mediante *Bootstrap* y contrastes no paramétricos sobre la mediana dada la asimetría de la renta.
* **Modelización multivariante:** Estimar modelos de regresión controlando por variables confusoras como edad, nivel educativo y comunidad autónoma.
