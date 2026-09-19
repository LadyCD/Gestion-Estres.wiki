# Marco Legal

Normativa colombiana que sustenta el diseño del sistema, especialmente en lo referente al tratamiento de datos personales y de salud, y a la gestión de riesgos psicosociales en el trabajo.

## Protección de Datos Personales

**Ley 1581 de 2012** — Regula la protección de datos personales en Colombia y establece los principios y procedimientos para su tratamiento adecuado. El sistema debe garantizar el consentimiento informado del usuario antes de recopilar sus datos fisiológicos y personales, así como la seguridad y confidencialidad de dicha información.

## Salud Mental y Riesgos Psicosociales

**Ley 1616 de 2013** — Garantiza el derecho a la salud mental de la población colombiana. Define responsabilidades para las ARL en la atención de trabajadores con trastornos mentales derivados del ámbito laboral, y promueve la promoción y prevención en este campo.

**Resolución 2646 de 2008** (Ministerio de Protección Social) — Exige que las empresas identifiquen, evalúen y aborden activamente los factores de riesgo psicosocial en el trabajo, incluyendo el estrés laboral.

**Ley 1562 de 2012** — Modifica el sistema de gestión en seguridad y salud en el trabajo y reconoce los trastornos mentales como enfermedades laborales.

**Decreto 2566 de 2009** — Describe patologías causadas por estrés en el trabajo (sobrecarga cuantitativa, trabajo repetitivo, entre otras), reconociéndolas como enfermedades laborales.

## Consideraciones sobre Datos Biométricos

El sistema captura señales fisiológicas (frecuencia cardíaca, HRV) a través de un wearable comercial. Es importante distinguir:
- **Dato de salud**: la señal fisiológica en sí (frecuencia cardíaca, variabilidad) — sujeta a la Ley 1581 de 2012 como dato sensible.
- **Dato biométrico de identificación**: no aplica en este sistema, ya que no se usa la señal para identificar o autenticar a la persona (no hay reconocimiento facial ni huella), sino solo para medir su estado fisiológico.

Por lo anterior, la Circular 001 de 2025 de la Superintendencia de Industria y Comercio (SIC), relativa a datos biométricos de identificación, no aplica directamente al alcance actual del sistema.

## Principios de Diseño derivados del Marco Legal

- **Privacy by Design** (Cavoukian, 2009): minimización de datos recopilados, separación de capas (datos individuales vs. reportes agregados).
- **Consentimiento informado**: obligatorio antes de vincular el wearable y comenzar el monitoreo (ver [HU001](HU001)).
- **Anonimización en reportes organizacionales**: los datos entregados al equipo de SST/RRHH nunca deben permitir identificar a un trabajador individual (ver [HU010](HU010)).