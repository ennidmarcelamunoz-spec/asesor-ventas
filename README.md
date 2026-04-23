# Asesor Comercial IA

Sistema inteligente de asesoramiento comercial de productos, diseñado para proporcionar recomendaciones personalizadas, gestionar consultas de clientes y optimizar estrategias de venta.

## 📋 Descripción del Proyecto

Este proyecto implementa un **agente IA autónomo** que actúa como asesor comercial especializado. El agente utiliza habilidades específicas, datos de productos y clientes, y marcos legales para ofreccer asesoramiento profesional y confiable.

## 📁 Estructura del Proyecto

```
asesor-ventas/
├── skills/                  # Habilidades del agente
├── data/                    # Datos: productos, clientes, estrategias
├── docs/                    # Documentación legal y política
├── reports/                 # Reportes y resultados del agente
├── README.md               # Este archivo
├── AGENT.md                # Instrucciones del agente
└── .git/                   # Control de versión
```

### 📂 Carpetas Principales

#### **skills/**
Contiene los módulos de habilidades del agente IA:
- Análisis de productos
- Identificación de necesidades del cliente
- Generación de recomendaciones personalizadas
- Negociación y cierre de ventas
- Gestión de objeciones
- Seguimiento post-venta

#### **data/**
Base de datos y recursos del sistema:
- **Productos**: Catálogo completo con especificaciones técnicas, precios, stock, variantes
- **Clientes**: Perfiles, historial de compras, preferencias, categorización por valor
- **Estrategias**: Planes de venta, promociones activas, tácticas por segmento, comisiones

#### **docs/**
Documentación legal y política:
- **Términos y Condiciones**: Cobertura general, derechos y obligaciones
- **Devoluciones**: Plazos, procedimientos, reembolsos, condiciones
- **Posventa**: Garantía, servicio técnico, mantenimiento, soporte
- **Asuntos Legales**: Regulaciones, cumplimiento, privacidad de datos
- **Códigos de Ética**: Estándares de conducta comercial

#### **reports/**
Resultados y análisis del agente:
- Registros de interacciones con clientes
- Métricas de ventas y conversión
- Análisis de efectividad
- Recomendaciones de mejora

## 🤖 Características Principales

- ✅ **Asesoramiento Personalizado**: Recomendaciones basadas en perfiles de cliente
- ✅ **Gestión de Consultas**: Respuestas rápidas y precisas
- ✅ **Cumplimiento Normativo**: Adherencia a términos legales y políticas
- ✅ **Análisis de Datos**: Reportes detallados de desempeño
- ✅ **Seguimiento**: Gestión post-venta y satisfacción del cliente

## 🚀 Uso del Sistema

El agente IA se inicializa con:
1. Carga de skills (habilidades especializadas)
2. Acceso a datos de productos, clientes y estrategias
3. Aplicación de políticas y términos legales
4. Generación de reportes de actividad

### Flujo de Interacción Típico

```
Cliente Contacta → Análisis de Necesidad → Recomendación de Producto 
→ Presentación de Términos Legales → Cierre de Venta → Seguimiento Post-Venta
→ Registro en Reports
```

### Ejemplo de Uso Real

**Escenario**: Cliente interesado en comprar laptop

1. **Cliente contacta**: "Necesito una laptop para edición de video"
2. **Agente consulta `data/`**: Revisa catálogo de laptops, especificaciones, precios
3. **Identifica necesidades**: ¿Presupuesto? ¿Qué software usarás? ¿Portabilidad?
4. **Recomienda opciones**: Presenta 2-3 modelos según criterios
5. **Consulta `docs/`**: Explica garantía, política de devolución (30 días)
6. **Cierre**: Cliente acepta, agente registra venta
7. **Post-venta**: Seguimiento a 7 días, registro en `reports/`
8. **Reporte**: Metriza interacción para análisis futuro

## 📊 Resultados y Reportes

El agente genera reportes automáticos incluyendo:
- Interacciones registradas
- Conversiones exitosas
- Productos recomendados
- Retroalimentación de clientes
- Métricas de desempeño

## 📝 Documentación

Para más detalles sobre la configuración y funcionamiento del agente, consultar:
- **[AGENT.md](AGENT.md)** - Instrucciones completas del agente IA
- **docs/** - Políticas, términos y referencias legales

## � Quick Start

### Iniciar el Agente
```bash
python main.py
```

### Estructura Básica de Sesión
1. Cargar módulos desde `skills/`
2. Acceder a `data/` para información de productos y estrategias
3. Validar políticas desde `docs/`
4. Iniciar conversación con cliente
5. Guardar interacción en `reports/`

## 🔧 Requisitos Técnicos

- Python 3.8+
- Librerías IA/ML (NLP, análisis de sentimientos)
- Acceso a bases de datos de productos, clientes y políticas
- Conexión estable para procesamiento en tiempo real

## 📅 Información del Proyecto

- **Versión**: 1.0
- **Fecha de Creación**: 22 de abril de 2026
- **Idioma**: Español
- **Tipo**: Agente IA - Sistema de Asesoría Comercial

---

**Nota**: Este sistema está diseñado para operar dentro de marcos legales y regulatorios establecidos en la carpeta `docs/`.
