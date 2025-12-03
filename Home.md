Welcome to the proyecto-si889-2025-ii-u3-lastshot_gutierrez_chire_fuentes wiki!

# LastShot - Wiki de Producto

## Descripción General
**LastShot** es una aplicación móvil de juegos de mesa digitales que permite a los usuarios disfrutar de juegos en modalidad **solo device** o **multijugador en tiempo real**. La plataforma está diseñada con un enfoque **mobile-first**, gamificación, y persistencia en la nube, ofreciendo una experiencia divertida, intuitiva y social para jóvenes y adultos.

La aplicación permite la creación de salas de juego mediante códigos únicos y QR, sincronización de partidas multijugador, animaciones interactivas y progreso guardado para cada usuario.

---

## Versiones del Producto

### Versión 1.0 - Unidad Académica 1
**Fecha de liberación:** 15 de septiembre de 2025  
**Características principales:**
- Juego **Solo Device**: "Yo Nunca" digital, con mazo de cartas, animaciones y contador de turnos.
- Juego **Multijugador**: "VASTA" básico, con creación de sala, unión mediante código, y sincronización en tiempo real de jugadores.
- Gestión básica de perfil de usuario: registro, inicio de sesión y edición de perfil.
- Persistencia de datos mediante Firebase Firestore.
- Interfaz **Mobile-First** y animaciones sencillas para mejorar experiencia de usuario.
- Configuración inicial de salas: tiempo por turno y número de rondas.

**Notas adicionales:**
- Primera implementación de la arquitectura cliente-servidor con WebSockets.
- Soporte limitado a partidas de hasta 8 jugadores por sala.
- Funcionalidades básicas de seguridad y manejo de errores.

---

### Versión 2.0 - Unidad Académica 2
**Fecha de liberación:** 30 de octubre de 2025  
**Características principales:**
- Nuevo juego **Solo Device**: "TODITO", con dado virtual, animaciones y registro de estadísticas.
- Nuevo juego **Multijugador**: "El Infiltrado", con lógica de roles secretos y sincronización de acciones.
- Mejoras en la interfaz de usuario: panel de administración de sala, contador de jugadores y animaciones adicionales.
- Registro de progreso mejorado: los jugadores pueden retomar partidas guardadas.
- Actualización de la arquitectura WebSocket para soporte de salas simultáneas.
- Validación de mínimos de jugadores para iniciar partidas multijugador.
- Optimización de latencia para partidas de hasta 10 jugadores.

**Notas adicionales:**
- Implementación de notificaciones en tiempo real para eventos de sala.
- Integración de feedback visual para cambios en configuraciones de juego.
- Corrección de errores menores reportados en la versión 1.0.

---

### Versión 3.0 - Unidad Académica 3
**Fecha de liberación:** 5 de diciembre de 2025  
**Características principales:**
- Mejoras de experiencia de usuario: animaciones avanzadas, sonidos y efectos visuales.

**Notas adicionales:**
- Implementación de autenticación avanzada y seguridad de datos.
- Optimización de base de datos para consultas en tiempo real.
- Documentación completa para usuarios y desarrolladores.

---

## Futuras Versiones
- **Versión 4.0:** Nuevos juegos temáticos peruanos, integración con redes sociales, personalización de avatares y logros.
- **Versión 5.0:** Expansión de funcionalidades multijugador: torneos, rankings globales y sistema de recompensas.
- **Versión 6.0:** Multiplataforma (iOS, tablets), integración con VR/AR para experiencias de juego inmersivas.

---

## Resumen de Versiones

| Versión | Fecha de Liberación | Juegos Solo Device | Juegos Multijugador | Características Clave |
|---------|-------------------|-----------------|------------------|--------------------|
| 1.0     | 15/09/2025        | 1               | 1                | Registro de perfil, salas básicas, sincronización inicial |
| 2.0     | 30/10/2025        | 2               | 2                | Nuevos juegos, mejoras UI, progreso guardado |
| 3.0     | 05/12/2025        | 3               | 3                | Animaciones avanzadas |
