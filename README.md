# Desafio Telecom X - Análisis de Evasión de Clientes

Parte de la formacion de Alura Latam para Oracle.

# Objetivos:

- Simular un trabajo para una empresa donde se debe aplicar conceptos de Ciencias de Datos a una base de datos con el objetivo de encontrar la razon la perdida de cliente.

# Tecnologias:

- Python
- Pandas
- Seaborn
- Pyplot
- Numpy
- Google Colab
- Git

# Habilidades:

- Importar y manipular datos
- ETL (Extraccion ,Transformacion y carga)
- Visualizacion de datos
- Analisis Exploratorio de Datos

# Como ejecutar:

- Google Colab
    1. Descargar archivo notebook `TelecomX_LATAM_Josue_Marquez.ipynb`
    2. Importar a Google Colab
    3. Hacer click en 'Ejecutar todo'

# Informe

# Introduccion:

### El siguiente analisis tiene el objetivo de encontrar dentro de la base de datos de los clientes de Telecom X si existe alguna relacion entre la evasion y las demas variables.

# Limpieza y Tratamiento:

### Para poder ocupar la data primero se realizaron los siguientes pasos:

1. Importar la base de datos
2. Se normaliza la base de datos para extraer la informacion encontrada dentro de objetos json
3. Se modifico los nombres de las columnas para facilitar su manipulacion
4. Se elimino entradas con valores nulos
5. Se verifico que no hubieran entradas con valores mal tipeados
6. Se transformo valores de si o no a valores numericos

# Analisis Exploratorio:

### Se realizo un analisis profundo de los datos partiendo por unos simples datos numericos:

De los valores numericos se encontro que:

- **Antiguedad en meses**:
    - min: 1 mes
    - max: 72 meses
    - promedio: 32 meses
- **Cargo mensual**:
    - min: 18.3
    - max: 118.8
    - promedio: 64.8
- **Cargo total**:
    - min: 18.8
    - max: 8684.8
    - promedio: 2283.3
- **Clientes**:
    - No se han dado de baja: 5163 (73.4%)
    - Se han dado de baja: **1869** (26.5%)

**Otros datos:**

- La division de genero es casi 50-50
- 16.2% de los clientes son mayor de edad
- Un 29.8% tiene dependientes
- La mayoria de los clientes tienen contrato de mes a mes (55%)

**Graficos:**

La distribucion de clientes por **antiguedad** es la siguiente, estando la mayor concentracion en los **extremos**.
![alt text](/graficos/image.png)

La cantidad de clientes que han dado **de baja el servicio** es:
![alt text](/graficos/image-1.png)

Al dividir a los clientes por su **genero** _NO_ se nota una diferencia en la cantidad de personas que dejaron de ser clientes:
![alt text](/graficos/image-2.png)

Al separar a los clientes entre **tercera edad** y no, se nota una diferencia en la tasa de evasion:
![alt text](/graficos/image-3.png)

Personas sin **pareja** o **dependientes** tienen una mayor tasa de evasion:
![alt text](/graficos/image-4.png) ![alt text](/graficos/image-5.png)

Tener contratada una **linea telefonica** no tiene efecto en la tasa:
![alt text](/graficos/image-6.png)

Dentro de los **tipos de servicio** de internet contratado, la **fibra optica** tiene la tasa mas _alta_ de evasion:
![alt text](/graficos/image-7.png)

Y de las personas con **fibra**, la tasa de evasion es **muy alta** en personas _sin_ el servicio tecnico contratado:
![alt text](/graficos/image-8.png)

Se aprecia un nivel **muy alto** de _evasion_ en las personas con contrato de **mes a mes**:
![alt text](/graficos/image-9.png)

Por ultimo podemos ver una tasa mas alta de evasion en personas que tienen metodos de pago no automaticos(cheque electronico y cheque por correo):
![alt text](/graficos/image-10.png)

Al momento de analizar los cobros y los meses de antiguedad contra el numero de personas que dieron de baja los servicios se noto lo siguiente:

![alt text](/graficos/image-11.png)

![alt text](/graficos/image-12.png)

![alt text](/graficos/image-14.png)

# Conclusiones e Insights:

Tal como muestran los graficos existen variables que nos pueden ayudar a tomar decisiones para retener una mayor cantidad de clientes.

### Insights:

- Hay una mayor evasion en la gente **mayor de 65**.
- Da mayoria de las evasiones vienen de personas con **fibra**.
- De la gente con fibra la mayoria de las evasiones vienen de gente **sin servicio tecnico contratado**.
- La mayoria de las evasiones vienen de contratos **mes a mes**.
- La gente abandona con mayor frecuencia en los **primeros meses**.
- La gente que paga con sistemas no automaticos tienden a **dar de baja** el servicio, especialmente al pagar con **cheque electronico**.

# Recomendaciones:

- Poner especial cuidado en los grupos de peligro identificados.
- Se puede hacer un estudio mas a fondo para identificar razones por las cuales la gente mayor de 65 tiende a dar de baja el servicio, correlacionando mas variables con este grupo.
- Implementar algun tipo de oferta que le de acceso al servicio tecnico a clientes de fibra para ver si eso afecta la tasa de evasion.
- Implementar ofertas especiales para mover clientes a contratos de larga duracion.
- Implementar ofertas y tratado especial los primeros meses que ayuden a evitar que los clientes den de baja el servicio.
- Incentivar a los usuarios a ocupar sistemas de pago automaticos con ofertas exclusivas.
