# brms: modelos de regresión bayesianos con Stan — Panorama para la investigación ecológica

## Qué hace brms

brms (de Paul-Christian Bürkner) es una interfaz para Stan. Los modelos se escriben con la conocida sintaxis de fórmulas de `lme4`, y brms los traduce a código Stan, los compila y muestrea la distribución posterior mediante Monte Carlo Hamiltoniano (NUTS). Así se obtiene inferencia bayesiana completa sin escribir código Stan a mano, aunque siempre es posible inspeccionar o modificar el código generado (`stancode()`).

Su fortaleza es la amplitud. Una sola interfaz cubre:

- **Muchas distribuciones de respuesta**: Gaussiana, Poisson, binomial negativa, binomial, beta, familias infladas en cero y hurdle, beta inflada en cero y uno, ordinales (cumulative, sratio), categórica, Weibull y otras familias de supervivencia, von Mises, entre otras. También se pueden definir familias propias.
- **Estructura jerárquica**: interceptos y pendientes aleatorios, efectos cruzados y anidados, y efectos aleatorios correlacionados entre submodelos mediante la sintaxis `|ID|`.
- **Regresión distribucional**: se puede modelar no solo la media, sino también la dispersión, la probabilidad de inflación en cero o la forma en función de predictores, p. ej., `bf(y ~ x, phi ~ x)`.
- **Términos especiales**: splines y suavizados tipo GAM (`s()`, `t2()`), procesos gaussianos (`gp()`), autocorrelación (`ar()`, `car()` para datos espaciales), error de medición (`me()`, y `mi()` para datos faltantes) y fórmulas no lineales.
- **Estructuras de covarianza filogenéticas y otras conocidas**, mediante `gr(species, cov = A)`.
- **Modelos multivariados**: varias respuestas ajustadas en conjunto con `mvbf()` o `bf() + bf()`. Esto hace posible el análisis de rutas (path analysis) o los SEM por partes (piecewise SEM) en versión bayesiana.
- **Evaluación y comparación de modelos**: `pp_check()`, LOO-CV (`loo()`, `loo_compare()`), factores de Bayes mediante bridge sampling, `hypothesis()` para probar contrastes a medida, y buena integración con `tidybayes`, `emmeans`, `marginaleffects` y `bayesplot`.

## Aplicaciones en ecología de interacciones planta–animal

- **Frecuencias de interacción**, como las visitas florales de *Sephanoides* o la remoción de frutos por *Dromiciops*: los conteos suelen estar sobredispersos y llenos de ceros. Las familias `zero_inflated_negbinomial()` o `hurdle_negbinomial()` resuelven esto, con planta, sitio o cámara como efectos aleatorios. También se puede permitir que la inflación en cero dependa de sus propios predictores.
- **Proporciones**, como la fructificación (fruit set), la germinación de semillas o la florivoría como proporción de área dañada: se usa `binomial()` con `trials()`, o `zero_one_inflated_beta()` cuando hay 0 y 1 exactos.
- **Análisis comparativos de rasgos** entre especies de muérdagos o plantas hospederas: modelos mixtos filogenéticos con una matriz de covarianza filogenética, opcionalmente multivariados para varios rasgos florales.
- **Modelos causales tipo SEM**, como florivoría → rasgos florales → visitas → éxito reproductivo: cada ruta se ajusta como un submodelo dentro de un único modelo multivariado en brms. Esto propaga toda la incertidumbre y permite calcular los efectos indirectos directamente a partir de las muestras de la posterior.
- **Dinámicas temporales y espaciales**, como la abundancia estacional, la actividad en cámaras trampa según la temperatura o las respuestas en experimentos de calentamiento: suavizados (`s(day_of_year, bs = "cc")` para estacionalidad cíclica), términos `ar()` o `gp()` sobre las coordenadas.
- **Datasets de campo pequeños o desbalanceados**: los priors débilmente informativos estabilizan las estimaciones cuando los GLMM frecuentistas no convergen o dan ajustes singulares. En la práctica, este suele ser el argumento más convincente ante los revisores.
- **Datos ordinales**, como clases de daño o estados fenológicos: `cumulative("logit")` es mucho mejor que tratar esos puntajes como continuos.

## Ejemplo mínimo

```r
library(brms)

# Visitas de colibríes por flor, sobredispersas y con exceso de ceros
fit <- brm(
  bf(visitas ~ temperatura + tratamiento + offset(log(tiempo_obs)) + (1 | id_planta),
     zi ~ tratamiento),                    # también se modela la inflación en cero
  family = zero_inflated_negbinomial(),
  data   = visitas_df,
  prior  = c(prior(normal(0, 1), class = "b"),
             prior(exponential(1), class = "sd")),
  chains = 4, cores = 4, iter = 4000,
  backend = "cmdstanr"                     # más rápido que rstan
)

summary(fit)
pp_check(fit, type = "rootogram")          # chequeo predictivo posterior para conteos
conditional_effects(fit, "temperatura")
hypothesis(fit, "tratamientocalentamiento > 0")  # probabilidad posterior de un efecto
```

## Consejos prácticos

- Usar `cmdstanr` como backend; es más rápido y está más actualizado que `rstan`.
- Realizar siempre chequeos predictivos de los priors con `sample_prior = "only"`.
- Revisar R-hat (< 1.01), el tamaño efectivo de muestra (ESS) y las transiciones divergentes.
- Reportar medianas posteriores con intervalos de credibilidad del 95%, y la probabilidad de dirección cuando sea útil.
- Los modelos complejos con muchos efectos aleatorios pueden tardar de minutos a horas. La paralelización dentro de las cadenas (`threads = threading()`) puede ayudar. Para datos imputados múltiples veces se usa `brm_multiple()`.

## Referencias clave

- Bürkner, P.-C. (2017). brms: An R package for Bayesian multilevel models using Stan. *Journal of Statistical Software*, 80(1), 1–28.
- Bürkner, P.-C. (2018). Advanced Bayesian multilevel modeling with the R package brms. *The R Journal*, 10(1), 395–411.
- McElreath, R. *Statistical Rethinking* (fundamentos conceptuales), y la traducción libre de este libro a brms, de Solomon Kurz.
