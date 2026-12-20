# Modelado-VCO-ADC-para-anillo-medidor-de-Resistencia-Piel (GSR)

**(Estado del proyecto: En desarrollo. Actualmente, este repositorio recoge la descripción técnica del trabajo y la metodología empleada)**.

Modelado MATLAB/SIMULINK (En ejecución) para aplicaciones de protección de violencia a mujeres (UC3M4Safety) El trabajo consiste en el modelado, experimentación y validación del funcionamiento de un circuito electrónico desarrollado previamente como parte de una investigación. El circuito fue diseñado para dos tecnologías de fabricación diferentes:
- Tecnología flexible: probada previamente por el equipo sin obtener los resultados esperados.
- Tecnología TSMC de 65 nm: modelado y validación experimental actualmente en desarrollo como parte de mi TFG.

Partiendo del montaje electrónico real, que combina electrónica analógica y digital, y diseño microelectrónico, se lleva a cabo el modelado del sistema real ya existente mediante herramientas MATLAB/Simulink. Para ello, se implementa una topología VCO-ADC de cinco etapas con detección de flancos de subida y bajada (Actualmente se implementan 5 etapas para la sencillez del modelado, posteriormente se irán incorporando conforme al circuito real), seguida de una etapa de procesamiento digital mediante un filtro de diezmado y la posterior normalización y reconstrucción de la señal de entrada. Durante el modelado se evalúa el comportamiento lineal y no lineal del VCO (Modelando el VCO con ecuaciones de primer y cuarto orden, según los resultados experimentales con el circuito real, recogidos en el fichero excel), realizando un análisis mediante FFT de los efectos producidos durante la conversión de la señal y calculando las principales figuras de mérito del sistema (SNR, SQNR y SNDR), con el objetivo de evaluar la calidad de la conversión y la influencia de la no linealidad del VCO, actualmente para validar dichos resultados se ha introducido una técnica en paralela al sistema Simulink para validar los resultados con la técnica de "Ruido Blanco" y estoy trabajando e investigando para incorporar otro método de validación mediante PFM.

Posteriormente, se introduce en el modelado una etapa de acondicionamiento de la señal mediante un puente de Wheatstone, constituido por:
- Una rama formada por una resistencia fija y la propia resistencia eléctrica de la piel.
- Una segunda rama formada por un potenciómetro digital de 256 posiciones.
Aprovechando el potenciómetro digital, se implementa el cierre del lazo de realimentación, ajustando su posición en función de la salida del sistema.

El objetivo consiste en alcanzar una situación de equilibrio en el puente de Wheatstone, consiguiendo que la diferencia de tensión entre ambas ramas sea aproximadamente de 0 V y permitiendo obtener, a partir del valor digital del potenciómetro (alpha), la resistencia eléctrica de la piel. (El potenciómetro digital está implementado en el modelado pero está pendiente de calibrar)

Una vez el modelado esté finalizado o bastante avanzado, se llevará a cabo la validación experimental del circuito real mediante el uso de herramientas de laboratorio.
