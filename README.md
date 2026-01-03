# Proyecto-EDA
#Readme#
Objetivo: Realizar un análisis exploratorio de los datos (EDA).
Estructura del proyecto: 
La estructura del proyecto es la siguiente: 
● Transformación y limpieza de los datos.
● Análisis descriptivo de los datos.
● Visualización de los datos.
● Informe explicativo del análisis.
Las herramientas que he utilizado para realizar el proyecto son:
● Python
● Pandas
● Visual Studio Code
Datos: Indico los dos conjuntos de datos con los que he trabajado:
bank-additional.csv
customer-detail.xlsx
Definición de los datos: Estos conjuntos de datos están relacionados con campañas de marketing directo de una institución bancaria portuguesa. Las campañas de marketing se basaron en llamadas telefónicas. A menudo, se requería más de un contacto con el mismo cliente para determinar si el producto (depósito a plazo bancario) sería suscrito o no. Las columnas que tenemos en el primer dataset ('bank-additional.csv') son:
● age: La edad del cliente.
● job: La ocupación o profesión del cliente.
● marital: El estado civil del cliente.
● education: El nivel educativo del cliente.
● default: Indica si el cliente tiene algún historial de incumplimiento de pagos (1: Sí, 0: No).
● housing: Indica si el cliente tiene un préstamo hipotecario (1: Sí, 0: No).
● loan: Indica si el cliente tiene algún otro tipo de préstamo (1: Sí, 0: No).
● contact: El método de contacto utilizado para comunicarse con el cliente.
● duration: La duración en segundos de la última interacción con el cliente.
● campaign: El número de contactos realizados durante esta campaña para este cliente.
● pdays: Número de días que han pasado desde la última vez que se contactó con el cliente durante esta campaña.
● previous: Número de veces que se ha contactado con el cliente antes de esta campaña.
● poutcome: Resultado de la campaña de marketing anterior.
● emp.var.rate: La tasa de variación del empleo.
● cons.price.idx: El índice de precios al consumidor.
● cons.conf.idx: El índice de confianza del consumidor.
● euribor3m: La tasa de interés de referencia a tres meses.
● nr.employed: El número de empleados.
● y: Indica si el cliente ha suscrito un producto o servicio (Sí/No).
● date: La fecha en la que se realizó la interacción con el cliente.
● latitud
● longitud
● id_: Un identificador único para cada registro en el dataset.
El segundo set de datos ('customer-details.xlsx') es un archivo Excel que nos da información sobre las características demográficas y comportamiento de compra de los clientes del banco. Este Excel consta de 3 hojas de trabajo diferentes, en cada una de ellas tenemos los clientes que entraron en el banco en diferentes años. Sus columnas son:
● Income: Representa el ingreso anual del cliente en términos monetarios.
● Kidhome: Indica el número de niños en el hogar del cliente.
● Teenhome: Indica el número de adolescentes en el hogar del cliente.
● Dt_Customer: Representa la fecha en que el cliente se convirtió en cliente de la empresa.
● NumWebVisitsMonth: Indica la cantidad de visitas mensuales del cliente al sitio web de la empresa.
● ID: Identificador único del cliente.

A continuación, indico los pasos que he ido haciendo hasta llegar al resultado final del EDA.
Análisis preliminar:
Importación de las librerías necesarias.
Carga de los datos:
bank-additional.csv  df_bank
customers-details  df_customers
El fichero “customers” presenta tres pestañas, las tres con estructura y variables idénticas. Lo que he hecho es unir las tres pestañas en una única, añadiendo la columna “Año”. De esta forma, consigo un fichero mucho más manejable que contiene la información completa.
De esta forma el fichero “customers” contiene las variables ya indicadas más la variable Año. Y lo he llamado “df_cust_total”
A continuación, sigo viendo la estructura de ambos ficheros, veo el número de registros totales, el tipo de variables, si hay nulos o no, si hay duplicados o no, y compruebo que necesito modificar el tipo de dato de algunas variables.
También analizo la distribución de las variables con ayuda de los histogramas, boxplot, etc. Para poder sacar algunas conclusiones previas al EDA. Estos gráficos me ayudan a identificar posibles outliers, patrones más significativos, etc.
Todo esto lo guardo en “Analisis preliminar ProyectoF.ipynb”.
Transformación y limpieza de datos:
A continuación, todas las conclusiones a las que he llegado gracias al análisis preliminar, las ejecuto en este apartado. Borraré algunas variables que, bajo mi criterio, no me hacen falta para el análisis final o también puedo decidir borrar algunos valores atípicos. 
En general, me ha dado “un poco de miedo” borrar ciertos registros ya que perdería mucha información y creo que saber que una variable contiene valores nulos, pueden ayudar a dar luz a ciertas interpretaciones. También, si hiciéramos un análisis más profundo, podríamos analizar estas variables “desconocidas” y seguramente sacaríamos conclusiones importantes. Pero el objetivo de este proyecto creo que es realizar un análisis sencillo que busque relaciones entre variables, nada más. Por esta razón, he eliminado poco.
Entonces, del Data Frame “df_bank” elimino las variables: pdays, latitude, longitude, Unnamed:0, date. La razón es porque he considerado que no aportan nada importante al fichero, ya que la variable 'pdays' presentaba valor 999 en la mayoría de los registros. Las variables 'latitude' y 'longitude' al no conocer a qué se refieren y no ser relavantes, las podemos quitar. Y la variable 'Unnamed: 0 ' que simplemente es el índice sin valor ninguno. Y la variable 'date' no la voy a analizar puesto que no sé muy bien a qué hace referencia.
Del Data Frame “df_cust_total” elimino las variables: 'Unnamed:0 ', al tratarse de un índice que no aporta valor. Y la variable 'Dt_Customer' porque ya tengo la variable "Año" por si quisiera utilizarla para el análisis, la cual indica la antigüedad en años del cliente.
Por último, ya que los dos Data Frame contienen la variable “id” (identificador único del cliente), puedo unirlos por dicha variable en común. Con esta unión, apenas pierdo unos 170 reg. Así, puedo analizar el fichero completo de manera mucho más ágil.
El data frame resultante se denomina “df_combinado”. 
A continuación, realizo cambios en algunas variables con valores “missing” devolviendo el valor “Desconocido” o manteniendo los nulos en las variables numéricas. 
Además, agrupo ciertas variables en rangos para que el análisis sea más sencillo y esté más consolidado. Algunas como la ‘duration’, la cual paso a minutos y agrupo en tramos. La variable ‘campaign’ también la agrupo en tramos, así como ‘previous’, ‘Income’, ‘age’, ‘Income’, ‘NumVisitsWebMonth’. También la variable ‘y’ la convierto a binaria (0/1) para poder relacionarlas con las variables cuantitativas o numéricas.
EDA:
Tras el primer análisis preliminar realizado y extraídas las primeras conclusiones ya comentadas anteriormente, se procede a la realización del análisis EDA.
Se distinguen dos partes fundamentales en este apartado. En primer lugar, se ha realizado un análisis para ver si existe alguna relación entre variables. He comenzado con el análisis de algunas variables categóricas, continuando con el análisis de variables numéricas y he finalizado analizando la variable ‘y’ (si el cliente ha suscrito un producto o servicio bancario en algún momento) con otras variables destacables.
1.	Relaciones entre variables categóricas.
Income_group vs job: ¿Existe relación entre los ingresos del cliente y su ocupación o tipo de trabajo?
Al analizar la variable agrupada de los ingresos del cliente, y al haber formado cuatro cuartiles, la distribución es muy uniforme, por lo que esta variable por si sola no nos va aportar grandes diferencias. 
Las tablas de contingencia nos aportaron que, según qué tipo de trabajo, el volumen de ingresos podía variar. Las tablas de contingencia se analizan o bien por filas o bien por columnas, y esas dos lecturas pueden dar lugar a dos interpretaciones diferentes. 
Analizando por filas, vimos que el tipo de trabajo no marcaba grandes diferencias en la distribución de ingresos, ya que todos se situaban en el 25% aproximadamente. Esto es debido a que al estar agrupada la variable Income en cuartiles, la distribución es, en todos los grupos, muy similar. 
Por columnas, la lectura cambia. En cada uno de los tramos de ingresos, las ocupaciones destacadas fueron las pertenecientes al sector de la administración, al sector de la construcción, los servicios y las profesiones más tecnológicas. Estas profesiones presentan el mismo comportamiento en todos los rangos de ingresos.
Income_group vs education: ¿Existe relación entre el nivel educativo del cliente y los ingresos ganados?
A partir de aquí y teniendo en cuenta lo comentado antes de los cuartiles de la variable Income, vamos a interpretar las tablas por columnas, ya que nos dan una información más realista. Vemos que existe una alta relación entre el ingreso de los clientes y su nivel educativo. Los perfiles con nivel educativo superior son los que mayor cuantía de ingresos reciben. A mayor nivel educativo, mayores son los ingresos.
Income_group vs age_group: ¿Los ingresos dependen de la edad del cliente?
Analizando por columnas, cada grupo de ingresos presenta la misma distribución. Los mayores porcentajes se sitúan entre 26 y 60 años. Por tanto, no existe una asociación relevante entre los grupos de edad y los ingresos.
Income_group vs housing: ¿Depende en algo tener muchos ingresos a la hora de contratar una hipoteca? Esta asociación tampoco nos dice mucho más. La distribución en cada uno de los tramos de ingresos es muy parecida. Así que, la probabilidad de tener una hipoteca es prácticamente la misma tanto en ingresos bajos como altos.
2.	Relaciones entre variables numéricas.
He realizado correlaciones entre las variables macroeconómicas y han sido muy significativas.
Algunas presentan una correlación muy alta y positiva, lo que indica que se comportan de la misma manera, es decir, si sube una, sube la otra o si baja una, baja también la otra.
euribor3m vs emp.var.rate: correlación alta y positiva (0.97). Estas dos variables tienden a moverse juntas casi siempre: si la tasa de empleo sube, la tasa de interés también suele subir, y cuando una baja, la otra baja también. Este resultado es muy importante en términos económicos, los tipos de interés suben cuando nos encontramos con una economía fuerte, lo que explica muy bien esta alta correlación. Por eso, cuando nos situamos en un buen nivel económico, el empleo y las tasas de interés aumentan.
euribor3m vs cons.price.idx: correlacion moderada y positiva (0.70). 
En general, cuando la inflación sube, los bancos centrales suelen subir las tasas de interés para controlar la inflación. Por eso es normal que la tasa de interés y el nivel de precios se muevan en la misma dirección. (bajan o suben)
euribor vs cons.conf.idx: correlacion baja y positiva (0.30). La confianza del consumidor no responde de forma tan directa a los tipos de interés a corto plazo, ya que es algo más psicológico que depende más directamente del consumidor, es decir, creo que la confianza del consumidor responde más a otros términos, como la situación económica general del país o simplemente a una cuestión de mantenimiento del empleo o no.
emp.var.rate vs cons.price.idx: correlacion moderada y positiva (0.78). El mismo análisis: en un contexto económico saludable, si mejora el empleo suele generar mayor demanda, y a mayor demanda, mayor inflación, lo que esta asociación explica este comportamiento. 
emp.var.rate vs cons.conf.idx: correlacion baja y positiva (0.22). Correlación positiva débil. Es cierto que la tasa de variación del empleo mejora la confianza del consumidor, pero no es el único factor que forma parte de esa relación positiva. Podríamos decir que la situación económica, una situación de crisis o la situación política del país, por indicar algunos factores, también contribuyen a la confianza del consumidor.
cons.price.idx vs cons.conf.idx: correlación muy baja y positiva (0.08). La correlación es prácticamente nula entre el índice de precios al consumidor y la confianza del consumidor. Esto indica que la inflación no es un determinante directo de las expectativas o confianza de los consumidores a corto plazo.
3.	Relación variable ‘y’ vs otras variables.
He intentado buscar relaciones entre la variable ‘y’- el cliente ha suscrito un producto o servicio bancario- con alguna de las variables categóricas del dataframe. El 11,3% de los clientes ha suscrito alguna vez un producto bancario. Con este volumen de datos, medimos qué variable(s) pueden influir en la suscripción del producto.
Primero he buscado relaciones de ‘y’ con las variables socioeconómicas del cliente, tales como el estado civil, el tipo de ocupación, el nivel educativo, la edad, el nivel de ingresos. Y he calculado la tasa de conversión (tasa de suscripción del producto) con cada una de ellas. 
Resultado: Las variables socioeconómicas del cliente con mayor poder descriptivo en el EDA y,
por tanto, con mayor propensión a suscribir un producto o servicio son:
Estado civil: solteros y grupo “Desconocido”.
Edad: personas mayores (+60 años).
Ocupación: estudiantes y jubilados.
Nivel educativo: personas con mayor nivel educativo.

Después he analizado las variables que miden el comportamiento de las campañas, tales como la duración en segundos de la última iteración con el cliente, el número de contactos antes de la campaña, el número de contactos previos a la campaña y el resultado de la campaña anterior. Del mismo modo, he calculado la tasa de conversión y la he graficado para obtener mejores conclusiones.
Resultado: Aquí es necesario indicar que las variables que definen el comportamiento de los clientes en las campañas no es la causa directa de la suscripción. Por tanto, no podemos afirmar causalidad, pero sí podemos analizar la posible asociación. Las variables que ayudan o son relevantes a la suscripción del producto son:
Cuanto mayor es el tiempo de iteración con el cliente, a mayor número de contactos previos a la campaña, si ya partimos de éxito de campañas anteriores y menor es el número de contactos durante la campaña actual, mayor es la tasa de suscripción. Dicho de otra forma, el historial positivo del cliente importa a la hora de la suscripción y la insistencia repetida en una misma campaña, no. 

A continuación, he realizado el mismo análisis para las variables financieras (default, housing y loan). 
Resultado: analizando estas tres variables, podemos concluir que no existe una relación entre la suscripción de un producto y tener ya otros productos contratados.
Y, finalmente, he realizado lo mismo con las variables macroeconómicas y he añadido una variante tal como la tasa media global de suscripción, graficándola para mostrar mejor los resultados concluyentes.
Resultado: Las condiciones macroeconómicas favorables impactan significativamente en la suscripción.
Las campañas de marketing deberían intensificarse durante períodos de tipos de interés bajos, crecimiento del empleo, inflación controlada y alta confianza del consumidor para maximizar la tasa de conversión.

Nota: También he analizado la variable Año de antigüedad del cliente para intentar buscar algún patrón de comportamiento. El problema que he encontrado es que no sé si la variable ‘y’ corresponde a suscripciones realizadas en esos años.
Resultado: Los clientes del 2014 tienen mayor porcentaje de suscripciones que los clientes de años anteriores. 
Los clientes más antiguos (2012) han recibido mayor número de contactos para las campañas más actuales. En contraposición, los clientes recientes tienen un historial de contactos previos mayor, aunque se les ha contactado menos para la campaña actual.

Conclusión general

Como ya sabemos, no existe una única variable con relación causal directa con la suscripción. Sin embargo, el EDA muestra asociaciones claras que permiten perfilar al cliente más propenso a suscribirse, como: personas mayores, con mayor nivel educativo, historial previo positivo y en contextos macroeconómicos favorables. A nivel estratégico, se recomienda priorizar campañas con pocos contactos, alta calidad de interacción y aprovechar entornos económicos favorables para maximizar la conversión.

Algunas variables socioeconómicas, de forma individual, no segmentan fuertemente el nivel de ingresos, lo que sugiere una población bastante homogénea desde el punto de vista económico. Estas variables fueron: job, education, agre_group y housing. 

Otra de las conclusiones en relación a las variables económicas (loan, housing y default) es que el nivel de endeudamiento no está claramente asociado al nivel de ingresos de los clientes.

Las variables macroeconómicas están altamente correlacionadas entre sí. Se observan correlaciones altas y positivas entre variables macroeconómicas de: euribor3m, emp.var.rate y cons.price.idx.
Reflejando la naturaleza más subjetiva de la variable cons.conf.idx (connfianza del consumidor) ésta obtiene una correlación menor, lo que refleja perfectamente el comportamiento de los ciclos económicos coherentes.
