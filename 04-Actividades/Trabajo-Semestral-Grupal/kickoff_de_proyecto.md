# Propuesta del Sistema: Sistema de Gestión de Cafetería Universitaria (CafeTrack)

**Alcance:**
El sistema se utilizará específicamente en la cafetería universitaria. Su propósito principal es resolver el problema de los estudiantes cuyos horarios de clases chocan con las horas de mayor demanda en la cafetería. Al permitirles ver la disponibilidad de comida en tiempo real, los estudiantes pueden asegurar su pedido, ya sea para llevar o para consumir en el local, evitando quedarse sin almuerzo al terminar sus turnos.

**Usuarios:**
- Cliente: Visualiza menú actualizado y realiza pedidos.
- Cocina: Actualiza stock de platos y gestiona entregas.
- Administrador: Configura menús, precios y horarios.

**Módulos:**
- Menú en vivo: Muestra opciones disponibles y agotadas al momento.
- Gestión de Pedidos: Procesa solicitudes y modalidades de consumo.
- Control de Horarios: Administra apertura y cierre por turnos diarios.
- Panel de Despacho: Visualización para que cocina prepare las órdenes.
- Inventario Diario: Resta automáticamente los platos que se van vendiendo.

**Entidades de datos:** Usuarios, Roles, Pedidos, Productos, Horarios, Detalle_Pedidos.

**Fuera de alcance:** No se implementarán pagos en línea ni servicio de entrega en aulas (delivery).

**Diferencia:** Se distingue de un sistema tradicional porque prioriza mostrar el stock al público en tiempo real, evitando largas filas.