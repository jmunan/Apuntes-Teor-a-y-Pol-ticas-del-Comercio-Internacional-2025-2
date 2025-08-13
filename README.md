<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Curso: Teorías y Políticas del Comercio Internacional</title>
    <style>
        :root {
            --bg-color: #121212;
            --text-color: #e0e0e0;
            --primary-color: #bb86fc;
            --secondary-color: #03dac6;
            --surface-color: #1e1e1e;
            --header-color: #333333;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
            margin: 0;
            background-color: var(--bg-color);
            color: var(--text-color);
            display: flex;
            font-size: 1.2rem; /* Base font size */
        }

        #sidebar {
            width: 350px;
            background-color: var(--surface-color);
            height: 100vh;
            position: fixed;
            left: 0;
            top: 0;
            padding: 20px;
            overflow-y: auto;
            transition: transform 0.3s ease;
            z-index: 1000;
            border-right: 1px solid var(--header-color);
        }

        #sidebar.collapsed {
            transform: translateX(-100%);
        }

        #sidebar h2 {
            color: var(--primary-color);
            margin-top: 0;
        }

        #sidebar ul {
            list-style-type: none;
            padding: 0;
        }

        #sidebar ul li a {
            display: block;
            color: var(--text-color);
            text-decoration: none;
            padding: 12px 15px;
            border-radius: 5px;
            margin-bottom: 8px;
            transition: background-color 0.2s ease;
        }

        #sidebar ul li a:hover, #sidebar ul li a.active {
            background-color: var(--primary-color);
            color: #000;
        }

        #main-content {
            margin-left: 370px;
            padding: 25px 40px;
            width: calc(100% - 410px);
            transition: margin-left 0.3s ease;
        }
        
        #main-content.full-width {
            margin-left: 20px;
            width: calc(100% - 60px);
        }

        .content-section {
            display: none;
        }

        .content-section.active {
            display: block;
        }

        .collapsible {
            cursor: pointer;
            background-color: var(--header-color);
            padding: 20px;
            width: 100%;
            border: none;
            text-align: left;
            color: var(--primary-color);
            font-size: 2.2rem;
            margin-top: 20px;
            border-radius: 5px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .collapsible-content {
            padding: 10px 25px;
            max-height: 0;
            overflow: hidden;
            transition: max-height 0.5s ease-out;
            background-color: var(--surface-color);
            border-radius: 0 0 5px 5px;
        }
        
        .collapsible-content p, 
        .collapsible-content ul, 
        .collapsible-content h4 {
            font-size: 1.8rem; /* Large font for projection */
            line-height: 1.6;   /* Generous line spacing */
            margin-bottom: 1.5rem;
        }

        .collapsible-content h4 {
            color: var(--secondary-color);
            font-size: 2rem;
            margin-top: 2rem;
            border-bottom: 1px solid var(--secondary-color);
            padding-bottom: 0.5rem;
        }
        
        .collapsible-content ul {
            list-style-position: inside;
            padding-left: 20px;
        }

        .collapsible-content li {
            margin-bottom: 1rem;
        }

        .collapsible .arrow {
            transition: transform 0.3s ease;
        }

        .collapsible.active .arrow {
            transform: rotate(90deg);
        }

        #menu-toggle {
            position: fixed;
            top: 20px;
            left: 15px;
            background-color: var(--primary-color);
            color: black;
            border: none;
            padding: 10px 15px;
            cursor: pointer;
            z-index: 1001;
            border-radius: 5px;
            font-size: 1.2rem;
        }
        
        .citation {
            font-style: italic;
            font-size: 1.1rem;
            color: #a0a0a0;
            text-align: right;
            margin-top: 20px;
            border-top: 1px solid var(--header-color);
            padding-top: 10px;
        }

        h1 {
            font-size: 3rem;
            color: var(--primary-color);
        }
        
        h3 {
            font-size: 2.5rem;
            color: var(--text-color);
            border-bottom: 2px solid var(--primary-color);
            padding-bottom: 10px;
            margin-bottom: 20px;
        }

        /* Styles for tables and visuals */
        .visual-container {
            margin: 2rem 0;
            padding: 1.5rem;
            background-color: #2c2c2c;
            border-radius: 8px;
            border: 1px solid var(--header-color);
        }

        .visual-container h5 {
            font-size: 1.8rem;
            color: var(--secondary-color);
            margin-top: 0;
            text-align: center;
        }

        table.custom-table {
            width: 100%;
            border-collapse: collapse;
            font-size: 1.5rem;
        }

        .custom-table th, .custom-table td {
            border: 1px solid var(--header-color);
            padding: 12px;
            text-align: center;
        }

        .custom-table th {
            background-color: var(--primary-color);
            color: #000;
        }

        .custom-table td {
            background-color: var(--surface-color);
        }

        svg {
            width: 100%;
            height: auto;
            background-color: #f0f0f0;
            border-radius: 5px;
        }

    </style>
</head>
<body>

<button id="menu-toggle">☰</button>

<div id="sidebar">
    <h2>Menú del Curso</h2>
    <ul>
        <li><a href="#bloque1" class="nav-link">Bloque I: Fundamentos</a></li>
        <li><a href="#bloque2" class="nav-link">Bloque II: Teorías y Políticas</a></li>
        <li><a href="#bloque3" class="nav-link">Bloque III: Desarrollo y Retos</a></li>
        <li><a href="#referencias" class="nav-link">Referencias</a></li>
    </ul>
</div>

<div id="main-content">
    <header>
        <h1>Curso Interactivo: Teorías y Políticas del Comercio Internacional</h1>
    </header>

    <div id="bloque1" class="content-section">
        <h3>Primer Bloque Temático</h3>
        
        <button type="button" class="collapsible">El Crecimiento Económico Mundial <span class="arrow">▶</span></button>
        <div class="collapsible-content">
            <h4>Definición e Importancia</h4>
            <p>El crecimiento económico mundial se refiere al incremento sostenido de la producción de bienes y servicios en la economía global, usualmente medido a través del Producto Interno Bruto (PIB) real. Este fenómeno es de vital importancia porque está directamente correlacionado con la mejora del nivel de vida de la población. Un crecimiento robusto permite a los países generar más empleos, aumentar los ingresos, financiar mejores servicios públicos como la sanidad y la educación, y reducir la pobreza. Como señala Carbaugh (2017), el crecimiento económico es el motor principal que impulsa el desarrollo y el bienestar a largo plazo.</p>
            <p>Históricamente, las tasas de crecimiento han variado significativamente entre regiones y épocas. Después de la Segunda Guerra Mundial, el mundo experimentó un período de crecimiento excepcional, conocido como la "Edad de Oro", impulsado por la reconstrucción, la innovación tecnológica y la liberalización del comercio. Sin embargo, en décadas más recientes, aunque el crecimiento ha continuado, ha sido más volátil y desigual. Krugman, Obstfeld y Melitz (2016) destacan que las economías emergentes, especialmente en Asia, han sido las principales locomotoras del crecimiento mundial en el siglo XXI, mientras que las economías avanzadas han enfrentado un crecimiento más moderado.</p>
            
            <h4>Factores Determinantes del Crecimiento</h4>
            <p>El crecimiento económico es un proceso complejo impulsado por múltiples factores interrelacionados:</p>
            <ul>
                <li><strong>Acumulación de Capital:</strong> Incluye tanto el capital físico (maquinaria, infraestructuras) como el capital humano (educación, habilidades de la fuerza laboral). La inversión en estos dos tipos de capital aumenta la capacidad productiva de una economía.</li>
                <li><strong>Progreso Tecnológico:</strong> La innovación es quizás el motor más crucial del crecimiento a largo plazo. Nuevas tecnologías permiten producir más con los mismos recursos (aumento de la productividad total de los factores) y crean industrias y productos completamente nuevos.</li>
                <li><strong>Apertura Comercial:</strong> La integración en la economía mundial a través del comercio permite a los países especializarse en lo que hacen mejor, acceder a mercados más grandes, importar tecnologías y bienes de capital a menor costo, y fomenta la competencia, lo que impulsa la eficiencia.</li>
                <li><strong>Calidad de las Instituciones:</strong> Un marco institucional sólido, que incluye el respeto al estado de derecho, la protección de los derechos de propiedad, un gobierno estable y baja corrupción, es fundamental para crear un entorno propicio para la inversión y la innovación.</li>
            </ul>
            <p class="citation">Fuentes: Carbaugh (2017); Krugman, Obstfeld, & Melitz (2016).</p>
        </div>

        <button type="button" class="collapsible">La Complejidad e Importancia del Crecimiento del Comercio Internacional <span class="arrow">▶</span></button>
        <div class="collapsible-content">
            <h4>La "Segunda Globalización" y las Cadenas de Valor</h4>
            <p>El comercio internacional ha crecido a un ritmo mucho más rápido que la producción mundial durante las últimas décadas, un fenómeno que Krugman, Obstfeld y Melitz (2016) denominan la "segunda globalización". Una característica distintiva de esta era es la fragmentación de la producción a través de las fronteras, dando lugar a las Cadenas Globales de Valor (CGV). Ya no se comercia simplemente con productos finales; ahora, el comercio está dominado por flujos de componentes y servicios intermedios. Por ejemplo, un smartphone puede ser diseñado en Estados Unidos, sus componentes fabricados en Corea del Sur y Taiwán, ensamblado en China y vendido en todo el mundo. Esta especialización vertical permite a las empresas optimizar costos y eficiencia a una escala sin precedentes, pero también crea una interdependencia económica mucho más profunda y compleja entre los países.</p>

            <h4>Importancia del Comercio para el Desarrollo</h4>
            <p>Para los países en desarrollo, el comercio internacional es una herramienta poderosa para el crecimiento. Permite a las empresas locales acceder a mercados mucho más grandes que el doméstico, logrando economías de escala. La necesidad de competir en los mercados globales las obliga a ser más innovadoras y eficientes. Además, las importaciones son cruciales: permiten a las economías acceder a maquinaria, tecnología y bienes intermedios que no podrían producir localmente, impulsando así su propia capacidad industrial (Carbaugh, 2017). El comercio también facilita la difusión de conocimientos y tecnologías, un proceso que Chacholiades (1981) ya identificaba como un beneficio dinámico fundamental del intercambio internacional.</p>
            
            <h4>Retos y Complejidades</h4>
            <p>A pesar de sus beneficios, el crecimiento del comercio no está exento de desafíos. La creciente interconexión significa que las crisis económicas o políticas en un país pueden transmitirse rápidamente a otros (efecto contagio). Además, aunque el comercio genera riqueza a nivel agregado, puede tener efectos distributivos adversos dentro de un país, perjudicando a industrias y trabajadores que no pueden competir con las importaciones. Esto genera tensiones políticas y sociales que pueden llevar a demandas de proteccionismo. La gestión de estas complejidades, desde la regulación de las CGV hasta la implementación de políticas de ajuste para los perdedores del comercio, es uno de los principales retos de la política económica actual.</p>
            <p class="citation">Fuentes: Krugman, Obstfeld, & Melitz (2016); Carbaugh (2017); Chacholiades (1981).</p>
        </div>

        <button type="button" class="collapsible">Las Ventajas Comparativas y Absolutas <span class="arrow">▶</span></button>
        <div class="collapsible-content">
            <h4>Ventaja Absoluta (Adam Smith)</h4>
            <p>El primer intento sistemático de explicar los patrones de comercio provino de Adam Smith en "La Riqueza de las Naciones" (1776). Smith propuso el concepto de **ventaja absoluta**. Un país tiene una ventaja absoluta en la producción de un bien si puede producirlo utilizando menos recursos (en su modelo, horas de trabajo) que otro país. Según Smith, los países deberían especializarse en la producción y exportación de aquellos bienes en los que tienen una ventaja absoluta e importar aquellos en los que su socio comercial la tiene. Este intercambio sería mutuamente beneficioso, ya que permitiría a ambos países consumir más de lo que podrían producir en autarquía.</p>

            <h4>Ventaja Comparativa (David Ricardo)</h4>
            <p>David Ricardo, en "Principios de Economía Política y Tributación" (1817), llevó el análisis un paso más allá con la teoría de la **ventaja comparativa**, que es la piedra angular de la teoría del comercio internacional moderno. Ricardo demostró que el comercio mutuamente beneficioso es posible incluso si un país tiene una ventaja absoluta en la producción de *todos* los bienes. Lo que importa no es la productividad absoluta, sino la **productividad relativa**.</p>
            <p>Un país tiene una ventaja comparativa en la producción de un bien si el **costo de oportunidad** de producir ese bien (es decir, la cantidad de otros bienes que se deben sacrificar) es menor en ese país que en otros. Todos los países tienen una ventaja comparativa en algo. La especialización basada en la ventaja comparativa, y no en la absoluta, maximiza la producción mundial y permite que todos los países que participan en el comercio mejoren su bienestar.</p>
            
            <div class="visual-container">
                <h5>Tabla: Ejemplo del Modelo Ricardiano</h5>
                <table class="custom-table">
                    <thead>
                        <tr>
                            <th>País</th>
                            <th>Horas por 1 de Queso</th>
                            <th>Horas por 1 de Vino</th>
                            <th>Costo de Oportunidad de 1 Queso (en Vino)</th>
                            <th>Costo de Oportunidad de 1 Vino (en Queso)</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr>
                            <td>Portugal</td>
                            <td>1</td>
                            <td>2</td>
                            <td>0.5</td>
                            <td>2</td>
                        </tr>
                        <tr>
                            <td>Inglaterra</td>
                            <td>6</td>
                            <td>3</td>
                            <td>2</td>
                            <td>0.5</td>
                        </tr>
                    </tbody>
                </table>
                <p style="font-size: 1.4rem; text-align: center; margin-top: 1rem;">Portugal tiene ventaja comparativa en Queso (0.5 < 2). Inglaterra tiene ventaja comparativa en Vino (0.5 < 2).</p>
            </div>

            <p>La tabla ilustra claramente el núcleo del argumento de Ricardo. Aunque Portugal es más productivo en términos absolutos en ambos bienes (requiere menos horas para cada uno), su superioridad es mucho mayor en el queso (1 hora frente a 6) que en el vino (2 horas frente a 3). Inglaterra, aunque menos productiva en general, es *relativamente* menos mala en la producción de vino. Este diferencial en las productividades relativas es lo que crea la base para el comercio mutuamente beneficioso.</p>
            <p class="citation">Fuentes: Krugman, Obstfeld, & Melitz (2016); Carbaugh (2017); Chacholiades (1981).</p>
        </div>
    </div>

    <div id="bloque2" class="content-section">
        <h3>Segundo Bloque Temático</h3>
        
        <button type="button" class="collapsible">Producción, Consumo y Equilibrio en Autarquía <span class="arrow">▶</span></button>
        <div class="collapsible-content">
            <h4>La Frontera de Posibilidades de Producción (FPP)</h4>
            <p>La Frontera de Posibilidades de Producción (FPP) es una herramienta gráfica fundamental que representa todas las combinaciones máximas de dos bienes que una economía puede producir, dados sus recursos y su tecnología. En modelos realistas, la FPP es cóncava (curvada hacia afuera). Esto refleja un costo de oportunidad creciente: a medida que una economía produce más de un bien, debe reasignar recursos que no son igualmente eficientes en la producción de ese bien, por lo que debe renunciar a cantidades cada vez mayores del otro.</p>

            <h4>Las Curvas de Indiferencia Comunitarias</h4>
            <p>Mientras que la FPP muestra lo que una economía *puede* producir, las curvas de indiferencia comunitarias representan lo que *quiere* consumir. Cada curva muestra combinaciones de dos bienes que proporcionan el mismo nivel de satisfacción o bienestar a la comunidad. Las curvas más alejadas del origen representan niveles más altos de bienestar.</p>

            <h4>Equilibrio en Autarquía (sin comercio)</h4>
            <p>Una economía cerrada debe consumir lo que produce. El punto de equilibrio se encuentra donde la FPP es tangente a la curva de indiferencia más alta posible. En este punto de tangencia (Punto A en el gráfico de abajo), la tasa marginal de sustitución en el consumo (la pendiente de la curva de indiferencia) es igual a la tasa marginal de transformación en la producción (la pendiente de la FPP). El precio relativo de los bienes en la economía es igual a esta pendiente común.</p>
        </div>

        <button type="button" class="collapsible">Equilibrio General y las Ganancias del Comercio <span class="arrow">▶</span></button>
        <div class="collapsible-content">
            <h4>Determinación del Precio Relativo Mundial</h4>
            <p>El análisis de equilibrio general busca entender cómo se determinan simultáneamente todos los precios y cantidades en la economía. En el comercio internacional, esto implica determinar el **precio relativo mundial** de equilibrio. Este precio se establece por la intersección de la oferta relativa mundial (OR) y la demanda relativa mundial (DR).</p>
            <p>La curva de oferta relativa mundial es una función escalonada (en el modelo ricardiano) o creciente que muestra la cantidad total de un bien (ej. queso) suministrada por todos los países, en relación con la cantidad total del otro bien (ej. vino), para cada precio relativo posible. La curva de demanda relativa mundial es decreciente, ya que los consumidores demandarán más de un bien a medida que su precio relativo cae.</p>
            <p>El punto donde OR = DR determina el precio relativo mundial de equilibrio. Este es el precio al que los países comerciarán.</p>

            <h4>Visualización de las Ganancias del Comercio</h4>
            <p>El comercio internacional permite a un país separar sus decisiones de producción y consumo. El país especializa su producción según su ventaja comparativa, produciendo en el punto de su FPP que es tangente a la línea de precios mundiales (Punto P en el gráfico). Al poder comerciar a estos precios, el país puede alcanzar un punto de consumo (Punto C) en una curva de indiferencia más alta, que antes era inalcanzable. El triángulo entre los puntos A, P y C a menudo se denomina "triángulo de las ganancias del comercio".</p>
            
            <div class="visual-container">
                <h5>Gráfico: Ganancias del Comercio</h5>
                <svg viewBox="0 0 400 300" xmlns="http://www.w3.org/2000/svg">
                    <path d="M 50 250 Q 150 150 280 50" stroke="#bb86fc" stroke-width="2" fill="none" id="fpp" />
                    <text x="285" y="50" fill="#e0e0e0" font-size="10">FPP</text>
                    <path d="M 30 270 Q 150 180 250 100" stroke="#03dac6" stroke-width="1.5" stroke-dasharray="4" fill="none" />
                    <text x="255" y="100" fill="#e0e0e0" font-size="10">CI_A</text>
                    <path d="M 80 280 Q 200 210 300 130" stroke="#03dac6" stroke-width="1.5" stroke-dasharray="4" fill="none" />
                    <text x="305" y="130" fill="#e0e0e0" font-size="10">CI_C</text>
                    <line x1="20" y1="280" x2="320" y2="80" stroke="#e0e0e0" stroke-width="1" />
                    <text x="325" y="80" fill="#e0e0e0" font-size="10">Precio Mundial</text>
                    <circle cx="165" cy="165" r="4" fill="red" />
                    <text x="170" y="175" fill="red" font-size="10">A (Autarquía)</text>
                    <circle cx="230" cy="97" r="4" fill="yellow" />
                    <text x="235" y="97" fill="yellow" font-size="10">P (Producción)</text>
                    <circle cx="205" cy="185" r="4" fill="cyan" />
                    <text x="210" y="195" fill="cyan" font-size="10">C (Consumo)</text>
                    <text x="200" y="290" fill="#e0e0e0" font-size="12">Bien X (Queso)</text>
                    <text x="10" y="150" transform="rotate(-90 10,150)" fill="#e0e0e0" font-size="12">Bien Y (Vino)</text>
                </svg>
            </div>
            <p class="citation">Fuentes: Krugman, Obstfeld, & Melitz (2016); Carbaugh (2017).</p>
        </div>

        <button type="button" class="collapsible">Comercio y Factores de Producción (Modelo Heckscher-Ohlin) <span class="arrow">▶</span></button>
        <div class="collapsible-content">
            <h4>El Modelo de Heckscher-Ohlin (Teoría de la Dotación de Factores)</h4>
            <p>Desarrollado por los economistas suecos Eli Heckscher y Bertil Ohlin, este modelo explica la ventaja comparativa basándose en las diferencias en la **dotación de factores de producción** (trabajo, capital, tierra) entre los países. El **Teorema de Heckscher-Ohlin** establece que un país exportará el bien que utiliza intensivamente su factor de producción relativamente abundante.</p>
            
            <div class="visual-container">
                <h5>Tabla: Ejemplo del Modelo Heckscher-Ohlin</h5>
                <table class="custom-table">
                    <thead>
                        <tr>
                            <th></th>
                            <th>País A (Abundante en Capital)</th>
                            <th>País B (Abundante en Trabajo)</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr>
                            <td><strong>Bien X (Maquinaria, Int. en Capital)</strong></td>
                            <td>Exporta</td>
                            <td>Importa</td>
                        </tr>
                        <tr>
                            <td><strong>Bien Y (Textiles, Int. en Trabajo)</strong></td>
                            <td>Importa</td>
                            <td>Exporta</td>
                        </tr>
                    </tbody>
                </table>
            </div>

            <h4>El Teorema de Stolper-Samuelson</h4>
            <p>Este teorema afirma que la apertura al comercio **aumentará la remuneración real del factor relativamente abundante del país y disminuirá la remuneración real de su factor relativamente escaso**. Esto explica por qué algunos grupos se oponen al libre comercio. Para el País A (abundante en capital), los dueños del capital ganan con el comercio, mientras que los trabajadores pueden perder. Para el País B (abundante en trabajo), los trabajadores ganan y los dueños del capital pueden perder.</p>

            <h4>El Teorema de Igualación de los Precios de los Factores</h4>
            <p>Una implicación sorprendente del modelo H-O es que, bajo supuestos ideales, el comercio de bienes puede llevar a la **igualación completa de las remuneraciones de los factores** (salarios y rendimientos del capital) entre los países. En esencia, el comercio de bienes actúa como un sustituto de la movilidad de factores. En la realidad, esta igualación no ocurre plenamente debido a barreras comerciales, costos de transporte y diferencias tecnológicas, pero el teorema indica la poderosa tendencia que el comercio ejerce sobre los precios de los factores.</p>
            <p class="citation">Fuentes: Krugman, Obstfeld, & Melitz (2016); Carbaugh (2017); Chacholiades (1981).</p>
        </div>

        <button type="button" class="collapsible">Teorías Modernas del Comercio; Política Comercial <span class="arrow">▶</span></button>
        <div class="collapsible-content">
            <h4>Economías de Escala y Competencia Imperfecta</h4>
            <p>Las teorías clásicas se basan en la competencia perfecta y los rendimientos constantes a escala. Sin embargo, gran parte del comercio mundial, especialmente entre países industrializados con dotaciones de factores similares, no se explica bien con estos modelos. Las teorías modernas introducen dos conceptos clave: **economías de escala** y **competencia imperfecta**.</p>
            <p>Las **economías de escala** (o rendimientos crecientes) ocurren cuando el costo por unidad de producción disminuye a medida que aumenta la escala de producción. Esto incentiva a las empresas a especializarse en un rango limitado de productos para producir a gran escala y a bajo costo. Esto puede ser una fuente de ventaja comparativa independiente de la dotación de factores y da lugar al **comercio intraindustrial** (ej. Alemania exporta BMW a Francia y Francia exporta Peugeot a Alemania).</p>

            <h4>Política Comercial Estratégica</h4>
            <p>En mercados de competencia imperfecta (oligopolios), los gobiernos pueden, en teoría, utilizar políticas comerciales (como subsidios a la exportación) para desplazar los beneficios de las empresas extranjeras a las nacionales. El ejemplo clásico es el de la industria aeronáutica (Boeing vs. Airbus). Sin embargo, esta política es muy controvertida. Krugman, Obstfeld y Melitz (2016) advierten que es difícil para los gobiernos tener la información perfecta para aplicarla correctamente, y a menudo puede degenerar en costosas guerras de subsidios que perjudican a todos.</p>

            <h4>Movimiento de Factores: Migración y Inversión Extranjera Directa (IED)</h4>
            <p>El comercio internacional no se limita a bienes y servicios; también incluye el movimiento de factores de producción. La **migración laboral** y la **inversión extranjera directa (IED)** son dos formas clave. La IED es un motor clave de la globalización y las cadenas de valor, permitiendo la transferencia de capital, tecnología y conocimientos de gestión, siendo una fuente vital de crecimiento para los países receptores (Carbaugh, 2017).</p>
            <p class="citation">Fuentes: Krugman, Obstfeld, & Melitz (2016); Carbaugh (2017).</p>
        </div>
    </div>

    <div id="bloque3" class="content-section">
        <h3>Tercer Bloque Temático</h3>
        
        <button type="button" class="collapsible">Desarrollo Económico y Problemas de Países No Industrializados <span class="arrow">▶</span></button>
        <div class="collapsible-content">
            <h4>La Hipótesis de Prebisch-Singer</h4>
            <p>Esta hipótesis sostiene que existe una tendencia a largo plazo al **deterioro de los términos de intercambio** de los países en desarrollo, que se especializan en productos primarios. Argumenta que los precios de sus exportaciones (materias primas) caen con el tiempo en relación con los precios de sus importaciones (manufacturas). Si bien fue muy influyente, la evidencia empírica ha sido mixta. Algunos países exportadores de materias primas han experimentado booms (como los países petroleros), y la volatilidad de los precios de los commodities a menudo es un problema mayor que una tendencia secular al declive.</p>

            <h4>Estrategias de Industrialización</h4>
            <ul>
                <li><strong>Industrialización por Sustitución de Importaciones (ISI):</strong> Busca fomentar la industria nacional protegiéndola con altas barreras comerciales. A menudo condujo a industrias ineficientes, de altos costos y poca innovación (Krugman, Obstfeld, & Melitz, 2016).</li>
                <li><strong>Industrialización Orientada a la Exportación (IOE):</strong> Se centra en promover industrias que puedan competir en los mercados mundiales. Obliga a las empresas a ser eficientes e innovadoras y les permite aprovechar las economías de escala del mercado global. La evidencia empírica favorece abrumadoramente a la IOE sobre la ISI como una estrategia de desarrollo exitosa (Carbaugh, 2017).</li>
            </ul>
        </div>

        <button type="button" class="collapsible">Cuestiones Actuales del Comercio <span class="arrow">▶</span></button>
        <div class="collapsible-content">
            <h4>El Auge del Proteccionismo y las Guerras Comerciales</h4>
            <p>En los últimos años ha resurgido el proteccionismo, debido a la percepción de pérdidas de empleo, preocupaciones sobre competencia "injusta" y motivos de seguridad nacional. Esto ha llevado a tensiones comerciales, como la guerra comercial entre Estados Unidos y China, que perturban las cadenas globales de valor y elevan los precios para los consumidores (Carbaugh, 2017).</p>

            <h4>Nuevos Horizontes: Comercio Digital y de Servicios</h4>
            <p>El comercio del siglo XXI está cada vez más dominado por los flujos de datos y el comercio de servicios (consultoría, finanzas, software, entretenimiento). La digitalización permite que muchos servicios que antes no eran comerciables ahora se puedan prestar a través de las fronteras. Esto presenta enormes oportunidades, pero también nuevos desafíos regulatorios en áreas como la privacidad de los datos, la ciberseguridad y la fiscalidad de las empresas digitales multinacionales.</p>

            <h4>Comercio y Medio Ambiente</h4>
            <p>La relación entre comercio y medio ambiente es compleja. Por un lado, puede facilitar la difusión de tecnologías limpias. Por otro, puede llevar a la especialización en industrias contaminantes en países con regulaciones laxas (hipótesis del "paraíso de la contaminación"). La gobernanza global, a través de acuerdos comerciales que incluyen cláusulas ambientales, busca promover un comercio que sea sostenible.</p>

            <h4>El Futuro de la Globalización: Resiliencia y Reconfiguración</h4>
            <p>La pandemia y las tensiones geopolíticas han llevado a un debate sobre el futuro de la globalización. Las empresas buscan aumentar su resiliencia a través del "reshoring" (devolver la producción al país) o "nearshoring" (trasladarla a países cercanos). Es más probable que veamos una reconfiguración de la globalización en lugar de su fin: un sistema quizás más regionalizado y con mayor énfasis en la resiliencia, pero donde el comercio internacional seguirá siendo un pilar fundamental de la economía mundial.</p>
            <p class="citation">Fuentes: Carbaugh (2017); Krugman, Obstfeld, & Melitz (2016).</p>
        </div>
    </div>
    
    <div id="referencias" class="content-section">
        <h3>Referencias</h3>
        <div class="collapsible-content" style="max-height: none; padding-top: 1px;">
            <p>Carbaugh, R. J. (2017). <em>Economía internacional</em> (13ª ed.). Cengage Learning.</p>
            <p>Chacholiades, M. (1981). <em>Principles of international economics</em>. McGraw-Hill.</p>
            <p>Krugman, P. R., Obstfeld, M., & Melitz, M. J. (2016). <em>Economía internacional: Teoría y política</em> (10ª ed.). Pearson Educación.</p>
        </div>
    </div>

</div>

<script>
document.addEventListener('DOMContentLoaded', function () {
    const navLinks = document.querySelectorAll('.nav-link');
    const contentSections = document.querySelectorAll('.content-section');
    const collapsibles = document.querySelectorAll('.collapsible');
    const sidebar = document.getElementById('sidebar');
    const mainContent = document.getElementById('main-content');
    const menuToggle = document.getElementById('menu-toggle');

    function showSection(hash) {
        contentSections.forEach(section => {
            section.classList.toggle('active', '#' + section.id === hash);
        });
        navLinks.forEach(link => {
            link.classList.toggle('active', link.getAttribute('href') === hash);
        });
    }

    navLinks.forEach(link => {
        link.addEventListener('click', function (e) {
            e.preventDefault();
            const targetHash = this.getAttribute('href');
            if(window.location.hash !== targetHash) {
                history.pushState(null, null, targetHash);
            }
            showSection(targetHash);
        });
    });

    window.addEventListener('popstate', function() {
        showSection(window.location.hash || '#bloque1');
    });

    const initialHash = window.location.hash || '#bloque1';
    showSection(initialHash);

    collapsibles.forEach(button => {
        button.addEventListener('click', function () {
            this.classList.toggle('active');
            const arrow = this.querySelector('.arrow');
            if (arrow) {
                arrow.style.transform = this.classList.contains('active') ? 'rotate(90deg)' : 'rotate(0deg)';
            }
            
            const content = this.nextElementSibling;
            if (content.style.maxHeight) {
                content.style.maxHeight = null;
            } else {
                content.style.maxHeight = content.scrollHeight + "px";
            }
        });
    });

    menuToggle.addEventListener('click', function() {
        sidebar.classList.toggle('collapsed');
        mainContent.classList.toggle('full-width');
        if (sidebar.classList.contains('collapsed')) {
            this.style.transform = 'translateX(0)';
            this.innerHTML = '☰';
        } else {
            this.style.transform = `translateX(${sidebar.offsetWidth}px)`;
            this.innerHTML = '✖';
        }
    });
    
    sidebar.addEventListener('transitionend', () => {
        if (!sidebar.classList.contains('collapsed')) {
            menuToggle.style.transform = `translateX(${sidebar.offsetWidth}px)`;
        }
    });

});
</script>

</body>
</html>
