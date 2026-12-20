# Modelado-VCO-ADC-para-anillo-medidor-de-Resistencia-Piel (GSR)

**(Estado del proyecto: En desarrollo. Actualmente, este repositorio recoge la descripción técnica del trabajo y objetivos planteados)**.

Modelado del dispositivo electrónico ya diseñado mediante la herramienta de simulación MATLAB/Simulink, para aplicaciones de protección de las mujeres frente a la violencia de género (UC3M4Safety). El trabajo consiste en el modelado, experimentación y validación del funcionamiento de un circuito electrónico desarrollado previamente como parte de una investigación. El circuito fue diseñado para dos tecnologías de fabricación diferentes:
- Tecnología flexible: Probado anteriormente con unos resultados no favorables.
- Tecnología TSMC de 65 nm: Mi contribución práctica de investigación y desarrollo de TFG.

En primer lugar, se realizó una serie de pruebas y ensayos en laboratorio con el circuito real como toma de contacto, estudiando los rangos de funcionamiento del dispositivo y obteniendo las frecuencias de oscilación del VCO ante diferentes niveles de tensión de entrada (Siempre dentro del rango de funcionamiento). A partir de los datos experimentales obtenidos, se realizó la representación gráfica de la frecuencia de oscilación frente a la tensión de entrada (Fosc/Vin). Lo que permitió esta primera fase en laboratorio es además de estudiar la no-linealidad del dispositivo fabricado (Respuesta bastante lineal) y el coeficiente de determinación (R2), conocer el comportamiento del mismo para poder empezar a modelarlo (Modelar el VCO con ecuaciones polinómicas que permitan un funcionamiento equivalente a si se estuviese en el laboratorio, implementar que para tensiones inferiores a su rango de funcionamiento el oscilador no funcione y permanezca en reposo, definir una frecuencia máxima de oscilación una vez se ha llegado al límite, etc.)

Partiendo del montaje electrónico real, que combina electrónica analógica y digital y diseño microelectrónico, se lleva a cabo el modelado del sistema ya existente mediante MATLAB/Simulink. Para ello, se implementa una topología VCO-ADC de cinco etapas con detección de flancos de subida y bajada (actualmente se implementan cinco etapas para simplificar el modelado, posteriormente se irán incorporando el resto conforme al circuito real), seguida de una etapa de procesamiento digital mediante un filtro de diezmado (Que mejore considerablemente la conversión de la señal capturada por el VCO-ADC y mejore la SQNR) y la posterior normalización y reconstrucción de la señal de entrada.

Durante el modelado se evalúa el comportamiento lineal y no lineal (Real del circuito) del VCO (modelando el VCO mediante ecuaciones de primer y cuarto grado obtenidas a partir de los resultados experimentales), realizando un análisis mediante FFT de los efectos producidos durante la conversión de la señal y calculando las principales figuras de mérito del sistema (SNR, SQNR y SNDR), con el objetivo de evaluar la calidad de la conversión y la influencia de la no linealidad del VCO.

Actualmente, para validar los resultados obtenidos de SNR, SQNR y SNDR, se ha incorporado en paralelo al modelo principal de Simulink un método de análisis basado en el modelo de ruido blanco de cuantificación. De momento, dicho modelo funciona correctamente y permite contrastar los resultados obtenidos en el modelo principal. Por otro lado, estoy trabajando e investigando para incorporar un segundo método de validación mediante PFM (Pulse Frequency Modulation).

Posteriormente, se introduce en el modelado una etapa de acondicionamiento de la señal mediante un puente de Wheatstone, constituido por:
- Una rama formada por una resistencia fija (Rbias) y la propia resistencia eléctrica (variable) de la piel (Rskin).
- Una segunda rama formada por un potenciómetro digital (200 kohm) de 256 posiciones.
La finalidad de implementar un potenciómetro digital es permitir el cierre del lazo de realimentación, utilizando la salida del sistema para ajustar la posición del potenciómetro situado a la entrada del circuito.

El objetivo consiste en alcanzar el equilibrio entre las ramas del puente de Wheatstone, es decir, consiguiendo que la diferencia de tensión entre ambas ramas sea lo más próxima a 0 V y permitiendo obtener, a partir del valor digital del potenciómetro (alpha), la resistencia eléctrica de la piel (También es aprovechable la medida de la resistencia para el calculo de la conductancia: 1/Rskin). 

Una vez el modelado esté finalizado o bastante avanzado, se llevará a cabo la validación experimental del sistema completo mediante el uso de instrumentación de laboratorio, comparando los resultados obtenidos en simulación con los obtenidos experimentalmente en el circuito real.
