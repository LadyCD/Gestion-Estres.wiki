# Descripción del Proyecto

El estrés laboral afecta la salud mental y el bienestar de los trabajadores, generando consecuencias tanto individuales (ansiedad, agotamiento, insomnio) como organizacionales (ausentismo, rotación de personal, pérdida de productividad).

Este proyecto propone el diseño de una herramienta tecnológica que integra:

- Un **dispositivo wearable comercial** (integrado mediante **Health Connect** en Android) para capturar señales fisiológicas (frecuencia cardíaca, HRV)
- Una **aplicación móvil Android** (nativa, en Java) con cuestionario de autorreporte, que complementa la señal fisiológica
- Un **panel organizacional** con reportes agregados y anónimos para el equipo de SST/RRHH

## Tecnologías

| Componente | Tecnología |
|---|---|
| Backend (API REST) | Java + Spring Boot (Maven, IntelliJ) |
| Base de datos | MySQL |
| Aplicación móvil | Android nativo en Java (Android Studio), carpeta `app-movil` del repositorio |
| Integración con wearable | Health Connect (Android) |

## Objetivo General
Diseñar un sistema tecnológico de monitoreo continuo del estrés laboral mediante la integración de un dispositivo wearable con una aplicación de autorreporte que permita a las empresas prevenir el deterioro de la salud mental de sus trabajadores.

## Objetivos Específicos
- Identificar los requerimientos funcionales y no funcionales del sistema a partir de los factores de riesgo psicosocial identificados en el estado del arte.
- Generar los diagramas UML correspondientes según las historias de usuario y los RF/RNF.
- Diseñar pruebas de software que comprueben la eficiencia del sistema.

## Alcance (Práctica de Ingeniería III)
Esta fase se centra en el **diseño del sistema**: definir requisitos, arquitectura y un prototipo funcional al 40%.