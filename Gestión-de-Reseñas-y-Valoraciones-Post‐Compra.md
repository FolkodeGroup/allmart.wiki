# Manual Operativo de Gestión de Reseñas y Valoraciones Post-Compra — Allmart Bazar

Este documento constituye la guía operativa, arquitectónica y de experiencia de usuario (UX/UI) oficial para el **Sistema de Opiniones y Valoraciones Verificadas** de **Allmart Bazar** (`www.allmartbazar.com.ar`). Establece los lineamientos técnicos para la emisión automatizada de invitaciones por correo electrónico transaccional, la validación criptográfica de tokens firmados y la publicación de reseñas con sello de comprador verificado, alineándose a los estándares de la industria del comercio electrónico global (Shopify, Amazon, Mercado Libre).

---

## 1. Principios Operativos y Arquitectura del Negocio

En Allmart Bazar, el sistema de opiniones está diseñado bajo el principio de **Prueba Social Verificada (Verified Social Proof)**. A diferencia de plataformas abiertas donde cualquier usuario anónimo puede emitir calificaciones falsas o no contrastadas, Allmart implementa un flujo 100% verificado y sin fricción operativa:

1. **Transparencia y Cero Reseñas Falsas:** Solo los clientes que han completado efectivamente una compra y recibido su paquete pueden valorar un producto.
2. **Cero Fricción (Eliminación de Formularios Manuales):** El cliente **no necesita recordar contraseñas, buscar números de pedido ni transcribir códigos alfanuméricos**. El correo de entrega incluye un botón directo con un token criptográfico firmado que abre la tienda, hace auto-scroll hasta el formulario, autocompleta el nombre del comprador y lo acredita como verificado en un solo clic.
3. **Recálculo Atómico de Reputación:** Cada vez que se crea o elimina una reseña, la base de datos PostgreSQL recalcula en una sola transacción agregada el promedio de puntuación (`rating`) y la cantidad de opiniones (`reviewCount`) del producto.

---

## 2. Flujo y Ciclo de Vida de la Invitación a Opinar

El ciclo de recolección de reseñas se activa de forma automática e integrada al ciclo de vida del pedido:

```text
┌────────────────────────┐      ┌─────────────────────────┐      ┌─────────────────────────┐
│ Admin marca el pedido  │ ───> │ Backend genera Token    │ ───> │ Se envía Email con      │
│ como "Entregado"       │      │ JWT firmado (30 días)   │      │ plantilla Allmart       │
└────────────────────────┘      └─────────────────────────┘      └─────────────────────────┘
                                                                              │
┌────────────────────────┐      ┌─────────────────────────┐                   │
│ Se publica la reseña   │ <─── │ Cliente hace 1 clic en  │ <─────────────────┘
│ y se recalcula rating  │      │ "Dejar mi opinión"      │
└────────────────────────┘      └─────────────────────────┘
```

### Especificaciones Técnicas del Token Criptográfico:
* **Algoritmo:** JSON Web Token (`HS256`) firmado con `JWT_SECRET` del servidor.
* **Payload Inmutable:** `{ orderId, productId, customerEmail, customerName }`.
* **Vigencia:** 30 días corridos a partir del momento de la entrega.
* **Prevención de Reseñas Duplicadas:** La base de datos aplica una restricción única estricta `@@unique([productId, orderId])`. Si el cliente intenta utilizar el enlace por segunda vez, el sistema detecta que la opinión ya fue asentada y muestra un mensaje amigable de agradecimiento sin generar duplicados.

---

## 3. Maquetación y Entrega del Email Transaccional

El correo electrónico de invitación se envía a través del servicio transaccional SMTP (`reviewInvitationEmailService.ts`) y sigue rigurosamente el diseño corporativo de Allmart Bazar:

```text
┌─────────────────────────────────────────────────────────────┐
│  ALLMART                                                    │
│  ¿Qué te pareció tu compra?                                 │
├─────────────────────────────────────────────────────────────┤
│  ¡Hola, Darío Sebastián Gimenez!                            │
│  Tu compra fue entregada con éxito. Tu opinión es muy       │
│  importante para ayudarnos a mejorar...                     │
│                                                             │
│  PRODUCTOS PARA VALORAR:                                    │
│  ┌───────────────────────────────────────────────────────┐  │
│  │ [ Miniatura R2 ]  Set cubierto                        │  │
│  │                   $ 18.000                            │  │
│  │                                                       │  │
│  │   [ ★ Dejar mi opinión sobre este producto ]          │  │
│  └───────────────────────────────────────────────────────┘  │
│                                                             │
│  Compra 100% Verificada: Al acceder desde los botones de    │
│  este correo tu reseña se publicará automáticamente.        │
└─────────────────────────────────────────────────────────────┘
```

* **Compatibilidad Multi-Cliente:** Maquetado con tablas HTML y estilos inline para renderizado fluido en Gmail (Web/App), Apple Mail, Outlook y Yahoo Mail.
* **Resolución de Imágenes en Alta Definición:** Las miniaturas de los productos se resuelven contra las URLs públicas del CDN de **Cloudflare R2** (`https://imagenes.allmartbazar.com.ar/...`), evitando imágenes rotas en clientes de correo externos.
* **Privacidad y Limpieza:** El asunto (`Allmart: ¿Qué te pareció tu compra?`) y el cuerpo del mensaje no exponen números de orden internos, garantizando un tono cálido y conversacional.

---

## 4. Experiencia de Usuario (UX/UI) y Auto-Scroll en Tienda

Al presionar el botón CTA desde el correo electrónico:

1. **Navegación con Auto-Scroll:** La URL redirige a `/producto/:slug?review_token=TOKEN#opiniones`. Un efecto en React detecta el parámetro y desplaza suavemente la pantalla (*smooth scroll*) directo a la sección de opiniones.
2. **Banner de Comprador Verificado:** Se despliega un distintivo verde sage (`#769282`) que indica: *“Invitación de compra verificada para [Nombre del Cliente]”*.
3. **Selector de Estrellas Táctil:** 5 estrellas interactivas con respuesta visual al pasar el cursor o pulsar con el dedo (objetivo táctil $\ge 44\text{px}$). Muestra rótulos claros: *Muy malo*, *Malo*, *Regular*, *Bueno*, *Excelente*.
4. **Campos Opcionales con Contador Dinámico:**
   * Título de la opinión (máx. 120 caracteres).
   * Experiencia / Comentario (máx. 1000 caracteres con contador en vivo `0/1000 caracteres`).
5. **Estado de Carga y Publicación Inmediata:** Al presionar *“Publicar mi opinión”*, el botón muestra un estado de procesamiento y transiciona a la lista de opiniones con un cartel de confirmación verde.

---

## 5. Gestión Administrativa y Moderación de Reseñas

* **Consulta Pública de Reseñas (`GET /api/products/:productId/reviews`):** Devuelve la lista paginada de opiniones ordenadas cronológicamente (más recientes primero) junto al desglose estadístico.
* **Sello de Verificación:** Cada reseña originada mediante token almacena `verified: true`, exhibiendo públicamente la insignia verde `✓ Compra verificada`.
* **Moderación y Bajas:** En caso de comentarios que vulneren las normas de convivencia o contengan datos sensibles, el administrador con permisos puede dar de baja la reseña mediante `DELETE /api/reviews/:id`, lo que reajustará automáticamente el promedio de estrellas del producto en tiempo real.

---
---

# MANUAL DE USUARIO Y GUÍA DE PRUEBAS OPERATIVAS
### Módulo de Opiniones y Valoraciones — Allmart Bazar

Este documento es la guía oficial para el equipo de atención al cliente, marketing, ventas y control de calidad (QA). Explica cómo funciona el sistema de reseñas verificadas y detalla el procedimiento de pruebas paso a paso.

---

## 1. INTRODUCCIÓN: ¿QUÉ ES EL SISTEMA DE RESEÑAS VERIFICADAS?

En **Allmart Bazar**, las opiniones de los productos son **100% auténticas y de compradores reales**. 

Para evitar calificaciones inventadas o spam, **no permitimos que usuarios anónimos dejen opiniones directamente en la web sin haber comprado**. En su lugar, el sistema premia al cliente real enviándole una invitación por correo apenas recibe su pedido.

---

## 2. ¿CÓMO RECIBE EL CLIENTE LA INVITACIÓN PARA OPINAR?

1. El cliente compra en la tienda online.
2. El equipo de Allmart procesa y despacha el pedido.
3. Al momento en que el transporte entrega el paquete y el administrador marca el pedido como **Entregado** en el panel:
   * **El sistema envía automáticamente un correo electrónico al cliente** con el asunto: `Allmart: ¿Qué te pareció tu compra?`.
   * En el correo aparece la foto y nombre de cada producto que compró con un botón destacado: `★ Dejar mi opinión sobre este producto`.

---

## 3. EXPERIENCIA DEL COMPRADOR: OPINAR EN 1 CLIC

Cuando el cliente hace clic en el botón de su correo:

```text
┌─────────────────────────────────────────────────────────────┐
│  ✨ Invitación de compra verificada para Darío Gimenez       │
│                                                             │
│  Tu puntuación *                                            │
│  ★ ★ ★ ★ ★   Excelente                                      │
│                                                             │
│  Tu nombre                                                  │
│  [ Darío Sebastián Gimenez                                ] │
│                                                             │
│  Título de tu opinión (opcional)                            │
│  [ Excelente calidad y muy práctico                       ] │
│                                                             │
│  Contanos tu experiencia (opcional)                         │
│  [ Llegó muy bien embalado y el material es resistente... ] │
│  54/1000 caracteres                                         │
│                                                             │
│  [ Publicar mi opinión ]                                    │
└─────────────────────────────────────────────────────────────┘
```

1. **La página web se abre y baja sola** hasta el formulario de comentarios.
2. **No se le pide contraseña ni número de pedido.**
3. **El nombre ya viene escrito** con los datos que usó al comprar.
4. El cliente solo tiene que:
   * Tocar la cantidad de estrellas que le da al producto (1 a 5).
   * Escribir un comentario o título si lo desea.
   * Hacer clic en **Publicar mi opinión**.
5. La opinión se publica en el acto y el promedio de estrellas del producto se actualiza automáticamente.

---

## 4. VISUALIZACIÓN PÚBLICA EN LA TIENDA

Cualquier visitante que ingrese a la ficha del producto verá:
* **Resumen General:** Nota promedio (ej. `4.9`), estrellas doradas y barras de distribución (cuántos votaron 5 estrellas, 4 estrellas, etc.).
* **Tarjeta de Opinión:** El nombre del cliente, las estrellas otorgadas, su comentario, la fecha y el sello distintivo verde `✓ Compra verificada`.
* **Protección de Transparencia:** Si un usuario entra a la pestaña de opinar sin haber recibido la invitación por correo, verá un aviso informativo explicando que las valoraciones son exclusivas para compradores con entrega confirmada.

---

## 5. PREGUNTAS FRECUENTES (FAQ)

**¿Qué pasa si un cliente compró 3 productos distintos en el mismo pedido?**  
En el correo recibirá una tarjeta individual para cada uno de los 3 productos, cada una con su propio botón para opinar sobre el artículo correspondiente.

**¿Cuánto tiempo tiene el cliente para dejar su opinión?**  
El enlace del correo tiene una validez de **30 días corridos**. Pasado ese tiempo, el enlace caduca por seguridad.

**¿Puede un cliente calificar dos veces el mismo producto con el mismo pedido?**  
No. Si hace clic nuevamente en el correo, la página le indicará amablemente: *“¡Ya dejaste tu opinión! Muchas gracias por ayudar a la comunidad de compradores de Allmart”*.

**¿El cliente puede cambiar su nombre al opinar?**  
Sí. Aunque el campo viene pre-completado con su nombre real de compra, el cliente puede editarlo si prefiere figurar con su apodo o solo con su nombre de pila.

---

## CHECKLIST DE PRUEBAS FUNCIONALES (PARA TESTING / QA)

Utilice la siguiente lista de verificación para probar exhaustivamente el sistema de reseñas antes de cada pase a producción:

### Formato para Copiar y Pegar en Google Docs

*(Seleccioná la tabla visualmente a continuación, copiala con `Ctrl + C` / `Cmd + C` y pegala en Google Docs con `Ctrl + V` / `Cmd + V`)*:

| # | Caso de Prueba | Procedimiento y Validación | Estado |
| :---: | :--- | :--- | :---: |
| **1** | **Disparo Automático de Email al Entregar** | En `/admin/pedidos`, avanzar un pedido al estado *Entregado*.<br>Validar que el cliente reciba el correo con el asunto *“Allmart: ¿Qué te pareció tu compra?”*. | [ ] |
| **2** | **Renderizado de Imagen en el Correo** | Abrir el email recibido en Gmail o cliente de correo.<br>Validar que la foto del producto cargue nítida desde el CDN de Cloudflare R2 sin recuadros rotos. | [ ] |
| **3** | **Omisión de ID de Pedido en Email** | Revisar el asunto y cuerpo del correo.<br>Validar que no aparezca expuesto ningún número de orden interno y el texto diga *"Tu compra fue entregada con éxito"*. | [ ] |
| **4** | **Enlace con Token y Auto-Scroll** | Hacer clic en el botón *“★ Dejar mi opinión sobre este producto”* del correo.<br>Validar que abra la tienda y desplace suavemente la pantalla hasta la sección de opiniones (`#opiniones`). | [ ] |
| **5** | **Autocompletado de Comprador Verificado** | Al abrir el formulario con token, verificar los campos.<br>Validar que el nombre esté pre-cargado y **no exista ningún campo solicitando número de pedido**. | [ ] |
| **6** | **Contador Dinámico de Caracteres** | Escribir en el campo de experiencia/comentario.<br>Validar que el contador numérico inferior aumente en tiempo real (ej. `45/1000 caracteres`). | [ ] |
| **7** | **Envío y Sello de Compra Verificada** | Seleccionar 5 estrellas, escribir un comentario y presionar *“Publicar mi opinión”*.<br>Validar que se publique con el badge `✓ Compra verificada` y sume al promedio. | [ ] |
| **8** | **Bloqueo de Reenvío Duplicado** | Volver a hacer clic en el mismo enlace del correo electrónico.<br>Validar que el sistema reconozca la opinión previa e informe *“¡Ya dejaste tu opinión!”*. | [ ] |
| **9** | **Intento de Acceso sin Token** | Ingresar manualmente a `/producto/:slug` y tocar la pestaña *“¿Cómo opinar?”*.<br>Validar que muestre la tarjeta informativa de transparencia explicando que las opiniones son por invitación tras la entrega. | [ ] |
| **10** | **Recálculo Atómico de Promedio de Estrellas** | Verificar el contador de estrellas del producto tras emitir una reseña.<br>Validar que el número de opiniones y el promedio de estrellas aumenten de inmediato en la cabecera del producto. | [ ] |

---