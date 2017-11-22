1.  [Introducción ](#introducción)

2.  [Requisitos ](#requisitos)

    [Funcionales](#requisitos-funcionales)

    [Técnicos](#requisitos-técnicos)

3.  [Modelo Conceptual](#modelo-conceptual)

    [Base del Modelo](#base-del-modelo)

    [Información Financiera](#información-financiera)

4.  [Orígenes de datos](#orígenes-de-datos)

    [Morning Star On Demand](#morning-star-on-demand)

5.   [Acceso al servicio](#acceso-al-servicio)

Introducción
============

"unience market data" es la  parte de la BBDD de **FINECT** relativa a información de instrumentos financieros.

En un primer momento propone una solución  para Instituciones de Inversión Colectiva (IIC) particularmente para Fondos de Inversión, Sicavs, y Planes de Pensiones.


Análisis
==========

### Funcionalidades

**"unience market data"** está preparada para dar soporte a las siguientes necesidades:

-   Proporcionar acceso a información para cualquier tipo de instrumento financiero susceptible de ser negociado.  
No obstante en esta primera fase se proporcionará información sobre Fondos de Inversión, Sicavs, y Planes de pensiones.

-   La información puramente financiera (cotizaciones, rentabilidades, riesgo, cartera, ...), puede proporcionar adicionalmente la información y características concretas que permitan la comercialización de cada instrumento.

-   El modelo de datos es susceptible de ser ampliado, tanto en tipos de instrumentos financieros como en atributos de información asociados  a cada instrumento.

-   Soporta múltiples orígenes de datos de forma que la información de cualquier instrumento puede proceder simultáneamente de varias fuentes.

-   En este momento integra datos procedentes de feeds de  Morning Star, Inverco y Jucaspe

-   Permite la agrupación de los instrumentos de acuerdo a  múltiples clasificaciones, de forma que se puedan establecer  comparaciones, crear rankings, … .

-   No se soprta la actualización de precios en tiempo real.  
La frecuencia óptima de actualización es diaria.

### Arquitectura.

-   Es una BBDD de tipo relacional sin requisitos especiales.

-   Se ha elegido MySql como motor.

### Modelo Conceptual

Tener vocación de actor protagonista en la industria financiera implica necesariamente comunicarse en el sentido más amplio con el resto de intervinientes, ya sean suministradores o consumidores de servicios financieros.

Con el fin de establecer estas comunicaciones se han desarrollado toda una serie de estándares ( ISO 15022 , ISO 8583 , FIX, FpML, SWIFT , XBRL ) que afrontan las diversas problemáticas de la comunicación financiera.

Es sin embargo el estándar *ISO 20022* el que tiene un propósito más ambicioso y el que está siendo adoptado más ampliamente. Una de sus ventajas es que se trata de un Estándar **de Negocio.**.

Este modelo desacopla las reglas de negocio (semántica o significado de los conceptos) del formato físico de los mensajes ( sintaxis ) proporcionando un lenguaje común para máquinas y personas. Este lenguaje
está definido en un diccionario formal que permite que todos los intervinientes identifiquen los conceptos de la misma forma.

#### Base del Modelo

Así pues, Unience Market Data adopta como base para su Modelo Conceptual de Fondos de Inversión el Modelo de Componentes de Negocio definido en ISO 20022 y lo ajusta a sus necesidades.

Dada su amplitud, la implementación del modelo ISO 20022 completa queda fuera  de alcance; se ha optado por desarrollar  aquellas carácterísicas que se ajustan al  ámbito del proyecto.

Lo que se pretende es una implementación selectiva que dote a Unience-Moneymatic de la base necesaria para ir completando el modelo según vayan surgiendo las necesidades.

La propuesta que da origen al modelo concreto es:

*Modelar los Componentes de Negocio relativos a Fondos de Inversión de acuerdo a las definiciones ISO 20022, seleccionando solo los elementos que sean necesarios para dar soporte a las funcionalidades actuales del negocio de Unience-Moneymatic. *

Entre otras, las ventajas de esta decisión son:

-   Las definiciones de los elementos han sido creadas de forma colaborativa por expertos de la industria de todo el mundo lo que da garantías respecto a su integridad y exactitud.

-   Alinea a Unience-Moneymatic con el resto de la comunidad financiera en cuanto a Fondos de Inversión, de forma que será mucho más fácil establecer negocios y relaciones.

-   El estándar ISO 20022 es libre para ser implementado en cualquier red. No hay que pagar ningún tipo de derecho.

En las siguientes imágenes se muestra la representación gráfica del modelo que se propone. Se trata básicamente del Modelo ISO 20022, seleccionando solo aquellos componentes que se han considerado necesarios.
![alt text](https://github.com/Finect/market-data/blob/master/Documentation/ModeloBase.xls "ISO 20022")
![alt text](https://github.com/adam-p/markdown-here/raw/master/src/common/images/icon48.png "Logo Title Text 1")
La descripción de cada uno de los Componentes de Negocio ( Bussiness components) en orden alfabético es la siguiente:

<table>
<tbody>
<tr class="odd">
<td align="left">Auditor</td>
<td align="left">Party in charge of examining and verifying a fund's financial and accounting records as well as supporting documents.</td>
</tr>
<tr class="even">
<td align="left">FundAccountantRole</td>
<td align="left">Party that keeps accounting records of available assets and liabilities of a fund. It calculates dealing prices, the net asset value (NAV) of the fund, and may provide fund performance and tax data. Can be sub-contracted by the fund administrator.</td>
</tr>
<tr class="odd">
<td align="left">FundAdministratorRole</td>
<td align="left">Party in charge of financial accounting, net asset value (NAV) calculation, management and performance fee calculation. Can also be in charge of orders centralisation and registration.</td>
</tr>
<tr class="even">
<td align="left">FundManagerRole</td>
<td align="left">Legal entity that sets up a fund, appoints agents, decides and implements an investment strategy. That is, selects portfolio investments in accordance with the objectives and strategy in the fund's prospectus, and places orders to effect or liquidate selected investments in accordance with net flow of capital into or out of the fund. Also called fund promoter or fund sponsor.</td>
</tr>
<tr class="odd">
<td align="left">FundPromoter</td>
<td align="left">Fund Promoter</td>
</tr>
<tr class="even">
<td align="left">Grantor</td>
<td align="left">Grantor role in the hedge funds industry.</td>
</tr>
<tr class="odd">
<td align="left">InvestmentFund</td>
<td align="left">Distinct pool of financial instruments managed by a single investment policy. May or not be part of an umbrella fund. The pool is issued in at least one investment fund class.</td>
</tr>
<tr class="even">
<td align="left">InvestmentFundClass</td>
<td align="left">Security that is a sub-set of an investment fund, and is governed by the same investment fund policy, for example, a dividend option or valuation currency.</td>
</tr>
<tr class="odd">
<td align="left">InvestmentFundClassProcessingCharacteristics</td>
<td align="left">Processing characteristics linked to the instrument, ie, not to the market.</td>
</tr>
<tr class="even">
<td align="left">InvestmentFundFamily</td>
<td align="left">Group of investment funds under the same fund management company.</td>
</tr>
<tr class="odd">
<td align="left">InvestmentFundPartyRole</td>
<td align="left">Specifies roles played by a party that are linked to the handling of investment funds but not related to a specific process.</td>
</tr>
<tr class="even">
<td align="left">InvestmentFundTax</td>
<td align="left">Tax related to an investment fund order.</td>
</tr>
<tr class="odd">
<td align="left">InvestmentFundTransaction</td>
<td align="left">Process of buying, selling, switching or transferring fund units.</td>
</tr>
<tr class="even">
<td align="left">PlacementAgent</td>
<td align="left">Party that helps hedge funds to refine their strategy. May also introduce partners such as fund of funds, pension funds, insurance companies and family offices.</td>
</tr>
<tr class="odd">
<td align="left">Reinvestment</td>
<td align="left">Parameters of the reinvestment of the income on the fund.</td>
</tr>
<tr class="even">
<td align="left">Role</td>
<td align="left">Role of a party in an activity.</td>
</tr>
<tr class="odd">
<td align="left">SecuritiesRelatedFees</td>
<td align="left">Fees related to securities trades.</td>
</tr>
<tr class="even">
<td align="left">Security</td>
<td align="left">Financial instruments representing a sum of rights of the investor vis-a-vis the issuer.</td>
</tr>
<tr class="odd">
<td align="left">Settlor</td>
<td align="left">Entity that creates a trust or contributes assets to the trust.</td>
</tr>
<tr class="even">
<td align="left">UmbrellaFund</td>
<td align="left">In securities, a collective investment scheme that has a contractual or a corporate form. When it has a contractual form, a fund is constituted under either the law of contract or under the trust law and thus it is not a legal entity. In its corporate form, a fund is a legal entity and is structured as a company.<br />
It has several distinct sub-funds which in effect are traded as individual investment funds.</td>
</tr>
</tbody>
</table>

En la hoja excel adjunta se puede ver un gŕafico con el modelo completo
y el detalle de todos y cada uno de los elementos ( items de información) que forman los Business Components según las definiciones de ISO 20022.

#####   

##### Información Financiera

Puesto que el modelo ISO 20022 está centrado en los Componentes del Negocio Financiero no entra en detalle para otros Componentes que proporcionen Información de ratios financieros o que permitan la clasificación o  comparación de los Fondos.

Por tanto:

*Se extenderá el modelo basado en ISO 20022 para dar cabida a otros Componentes que den soporte a las necesidades de información de ratios financieros, selección y clasificación de los Fondos, Sicavs, y Planes
de Pensiones.*

La imagen que se adjunta a continuación ( Fig.) representa esta parte del modelo.

La descripción de cada uno de las bloques funcionales es:

<table>
<tbody>
<tr class="odd">
<td align="left">Nucleus</td>
<td align="left">Nucleo central con las entidades que modelan los fondos.</td>
</tr>
<tr class="even">
<td align="left">Roles</td>
<td align="left">Mantiene las organizaciones que juegan algún papel en la inducstria de fondos: Gestoras, depositarias, comercializodres, asesores, auditores,….</td>
</tr>
<tr class="odd">
<td align="left">Breakdown</td>
<td align="left">Desgloses de la cartera de los fondos de acuerdo a los diferentes criterios: por tipo de activo, región geográfica, sector empresarial ,….</td>
</tr>
<tr class="even">
<td align="left">Clasification</td>
<td align="left"><p>Sectores, categorías, clasificaciones a las que pertenece un fondo.</p>
<p>Por ejemplo categoría Morning Star, CNMV, Inverco</p></td>
</tr>
<tr class="odd">
<td align="left">Ranking</td>
<td align="left"><p>Lugar que ocupa el fondo en las clasificaciones en las que se encuadra y para los diferentes periodos</p>
<p>Posición absoluta,Cuartiles, percentiles,...</p></td>
</tr>
<tr class="even">
<td align="left">Periodical data</td>
<td align="left"><p>Datos de rentabilidad, volatilidad, medidas estadísticas, … que se calculan para un periodo determinado.</p>
<p>Aplica tanto a los fondos como a las categorías o clasificaciones.</p></td>
</tr>
<tr class="odd">
<td align="left">Fees</td>
<td align="left">Los diferentes tipos de Comisiones.</td>
</tr>
</tbody>
</table>

### Orígenes de datos

Como origen de datos, la única fuente que se considera en este momento es “Morning Star” a través de su plataforma “On Demand”.

El universo de datos al que se tendrá acceso es el de los Fondos de Inversión, Sicavs, y Planes de Pensiones comercializados en España.

Adicionalmente se tendrá acceso a datos relativos a Securities, Etfs, e índices.

##### Morning Star On Demand

“On Demand” es la plataforma a través de la que Morningstar proporciona acceso a todas sus servicios de datos.

Está disponible en la URL:
[*http://edw.morningstar.com/default.aspx?clientid=Unience*](http://edw.morningstar.com/default.aspx?clientid=Unience).

Esta plataforma está segmentada en varias secciones, de forma que cada una permite el acceso a tipos de información funcionalmente distinta (“feeds” según la nomenclatura MS).

Las características técnicas del acceso a cada una de las feeds no es homogéneo. Hay información a la que se accede mediante peticiones individualizadas http con respuesta Xml y otros casos en los que la
información se encuentra en ficheros tipo csv con todo los datos de un universo concreto.

Las secciones, o feeds, relevantes para este proyecto son:
 
-   **Warehouse**: Proporciona datos mensuales o actualizados con muy  poca frecuencia tales como información de identificación y operación, cartera de inversiones y medidas de rendimiento con cálculos a fin de mes.

    Los segmentos de información a los que se tiene acceso y que nos interesan en este momento son:

    -   Datos de Fondos.

    -   Categorías Morningstar y datos de categorías locales.

    -   Datos de Benchmark ( índices de referencia para fondos ).

La actualización de la información se produce a nivel de instrumento y tiene frecuencia mensual para el cálculo de las medidas de rendimiento y sin frecuencia definida para el resto de datos por ser de tipo estático.

La información ha de solicitarse individualmente para cada producto (“share class” ) y se recibe en una única respuesta con formato XML.

-   **DR**: Proporciona las medidas de rentabilidad  calculadas diariamente. Solo están disponibles datos relativos al segmento de fondos, es decir para Fondos, categorías de fondos ,  rankings de fondos y Benchmarks asociados.

    La frecuencia de actualización de los datos es diaria con cuatro ejecuciones a lo largo del día.
    Los datos se proporcionan en varios ficheros tipo csv: fondos, categorías, rankings, índices.

    Cada fichero contiene todos los datos disponibles hasta el momento de la ejecución del universo completo de su tipo.

    Proporciona ficheros maestros para Fondos, Países de comercialización, Benchmarks, y comisiones.

<!-- -->

-   **Dictionary**: Propiamente no es una feed de datos, sino que es un repositorio a través del cual se puede acceder a las definiciones y valores maestros de las constantes utilizadas en el resto de secciones de “On Demand” .Por ejemplo, tipos, clasificaciones, sectores, monedas,....

    1.  ######### Acceso al servicio

<!-- -->

-   **Warehouse**

    El acceso es mediante peticiones http con respuesta XML. La estructura del XML de respuesta es distinta para cada tipo de petición y tipo de instrumento.

    Existe la posibilidad de pedir el listado (universo) de instrumentos que han cambiado durante un periodo. Esta información permite procesar solo los instrumentos que hayan cambiado.

    La estructura de las peticiones y las respuestas es distinta según el tipo de instrumento: Fondos ( incluyen Etfs y planes), Equitys, Categorías, e índices.

**GetUniverseXML** : Recupera el universo de instrumentos que han cambiado entre dos fechas.
 Para recuperar fondos, Sicavs, Etfs, y planes de pensiones la petición es
 http://edw.morningstar.com/GetUniverseXML.aspx?ClientId=Unience&CountryId=**ESP**&LegalStructureId=&FundShareClassId=&ISIN=&Name=&RegionId=&OldestShareClass=&Offshore=&StartDate=&EndDate=&SearchInPrivateList=0&NameSearch='

Pasando 'ESP' Como countryId recupera todo el universo.

Para recuperar datos de acciones, la petición es:
 http://edw.morningstar.com/GetStocksXML.aspx?ClientId=Unience&ExchangeId=&ShareClassId=&ISIN=&Name=&Symbol=&StartDate=&EndDate=&SearchInPrivateList=0&NameSearch=

En ambos casos se puede limitar el intervalo con los parámetros
“StartDate, EndDate”.

**Category Data**: Recupera las categorías que han cambiado.
http://edw.morningstar.com/GetCategoryXML.aspx?ClientId=Unience&Name=&CategoryId=&StartDate=&EndDate=&SearchInPrivateList=0&NameSearch=&type=All

Solo interesan las categorías Morning Star por lo que habrá que utilizar el parámetro

CategoryId=0

 **Index Data**: Recupera los índices que han cambiado

 http://edw.morningstar.com/GetIndexXML.aspx?ClientId=Unience&LegalStructureId=32&FundShareClassId=&ISIN=&Name=&OldestShareClass=&StartDate=&EndDate=&SearchInPrivateList=0&NameSearch=

Para pedir sólo indices de mercado hay que utilizar el parámetro:
>
> LegalStructureId=32
>
 El número de índices es muy elevado, por lo que es mejor hacer peticiones específicas por FundShareClassId.

**DESCARGA LOS DATOS PROPIAMENTE DICHOS**
 La petición es la misma para cualquier tipo de instrumento. Solo permite un instrumento por petición y hay que especificar el identificador Morning Star y el tipo
> http://edw.morningstar.com/DataOutput.aspx?Package=EDW&ClientId=Unience&Id=&IDTYpe=FundShareClassId&Content=FullFile&Currencies=BAS

Los parámetros relevantes para la identificación son:

> Id :Morningstar SecId
>
> IDType: 'FundShareClassId', 'CategoryId', 'IndexId'

-   **Paquete DR**

Todos los datos se suministran en ficheros de tipo csv que se descargan mediante una petición http.

Se hacen cuatro ejecuciones diarias y quedan disponibles los ficheros para cada una de ellas. Cada fichero contiene todos los datos disponibles hasta el momento de la ejecución.

**Datos Maestros: Los Datos se obtienen de un Fichero comprimido en formato zip que contiene ficheros csv con los siguientes contenidos:
 Maestros de Fondos, Relación de fondo y país donde se comercializa, horarios de comercialización de los fondos, comisiones**

La petición es:
>
> http://edw.morningstar.com/download.aspx?ClientId=Unience&action=ExtendedMasterlist
>
**Listado de ficheros disponibles**
Mediante petición http se puede obtener el listado en formato xml de ficheros disponibles con su url de acceso:
>
> http://edw.morningstar.com/GetNewDRPackageListXML.aspx?ClientId=Unience

**Ficheros de Categorías**:

La petición para obtener el fichero denominado en Euros es la siguiente:

> http://edw.morningstar.com/download.aspx?ClientId=Unience&action=newdr&fileid=5
>
**Ficheros de Rankings:**

> http://edw.morningstar.com/download.aspx?ClientId=Unience&action=newdr&fileid=14
>
**Ficheros Datos para Índices:**
La petición para obtener el fichero denominado en Euros es la siguiente:
>
> http://edw.morningstar.com/download.aspx?ClientId=Unience&action=newdr&fileid=27
>
**Fichero de Datos de Fondos**:
 > Área del 'Rest of the World' en Euros

> http://edw.morningstar.com/download.aspx?ClientId=Unience&action=newdr&fileid=45

