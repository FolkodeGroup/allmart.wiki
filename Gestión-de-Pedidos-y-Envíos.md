<h1>Manual Operativo de Gestión de Pedidos y Envíos — Allmart Bazar</h1>
<p>Este documento constituye la guía operativa, arquitectónica y logística oficial para la administración, seguimiento, procesamiento y liquidación de <strong>Pedidos y Envíos</strong> en la plataforma de comercio electrónico de <strong>Allmart Bazar</strong> (<code>www.allmartbazar.com.ar</code>). Está diseñado según los estándares de la industria del e-commerce B2B y B2C, asegurando el control del ciclo logístico de los productos, la trazabilidad del inventario y la gestión financiera de los cobros.</p>
<hr>
<h2>1. Principios Operativos y Arquitectura del Negocio</h2>
<p>En el modelo operativo de Allmart Bazar, la gestión de pedidos separa estrictamente dos dimensiones de negocio para brindar máxima flexibilidad operativa:</p>
<ol>
<li><strong>Estado Logístico del Pedido (<code>OrderStatus</code>):</strong> Refleja la etapa física en la que se encuentra la mercadería desde que el comprador realiza la orden vía web hasta que la recibe en su domicilio o la retira en un punto de entrega.</li>
<li><strong>Estado Financiero del Cobro (<code>PaymentStatus</code>):</strong> Refleja la acreditación del dinero (sin abonar, seña parcial del 50% o totalmente abonado).</li>
</ol>
<pre><code>┌────────────────────────────────────────┐       ┌────────────────────────────────────────┐
│     DIMENSIÓN LOGÍSTICA (Stock)        │       │     DIMENSIÓN FINANCIERA (Cobro)       │
│  Pendiente ➔ Confirmado ➔ En prep.     │  vs.  │  No abonado ➔ Seña 50% ➔ Abonado 100%  │
│  ➔ Preparado ➔ Enviado ➔ Entregado     │       │  (Transferencia, MP, Efectivo Destino) │
└────────────────────────────────────────┘       └────────────────────────────────────────┘
</code></pre>
<h3>Principios Arquitectónicos Clave:</h3>
<ul>
<li><strong>Trazabilidad Inmutable (<code>OrderStatusHistory</code>):</strong> Cada cambio de estado, nota explicativa y usuario interviniente se registra de forma secuencial e inalterable en la base de datos con marca temporal precisa (timestamp).</li>
<li><strong>Reserva Atómica de Inventario:</strong> Al pasar un pedido al estado <em>Confirmado</em>, el stock queda formalmente reservado y asignado en el sistema, descontándose del stock disponible para evitar sobreventa (<em>overselling</em>).</li>
<li><strong>Pragmatismo Operativo y Baja Fricción:</strong> El panel no impone trabas burocráticas innecesarias (como exigir códigos de estantería o números de comprobante largos) si el operador no los necesita, pero garantiza los controles críticos para la facturación y el despacho.</li>
</ul>
<hr>
<h2>2. Ciclo de Vida del Pedido (Estados Logísticos)</h2>
<p>El flujo estándar de cumplimiento de una orden comprende seis estados secuenciales (<em>Happy Path</em>) y un estado terminal de cancelación:</p>
<pre><code>[1. Pendiente] ──(Confirmar Pedido)──&gt; [2. Confirmado] ──(Iniciar Embalaje)──&gt; [3. En preparación]
                                                                                       │
[6. Entregado] &lt;──(Confirmar Entrega)── [5. Enviado] &lt;──(Despachar / Enviar)── [4. Preparado]
      │
[❌ Cancelado] (Disponible en etapas 1 a 5 -&gt; Restituye stock automáticamente)
</code></pre>
<ol>
<li><strong>Pendiente (<code>pendiente</code>):</strong> Registro inicial del pedido generado por el cliente en el checkout web. El pedido aún no cuenta con seña verificada ni aprobación de despacho.</li>
<li><strong>Confirmado (<code>confirmado</code>):</strong> Verificación del comprobante bancario (100% o seña del 50%) o aprobación para pago contra entrega. El inventario queda reservado formalmente.</li>
<li><strong>En preparación (<code>en-preparacion</code>):</strong> El pedido ingresa a la mesa de armado; se verifica la dirección de entrega y se acondiciona el paquete con las protecciones requeridas para bazar y vajilla.</li>
<li><strong>Preparado (<code>preparado</code>):</strong> El paquete está embalado, etiquetado y cerrado, listo para ser entregado a la mensajería o para retiro en el local.</li>
<li><strong>Enviado (<code>enviado</code>):</strong> El bulto fue entregado al transporte (Tarifa Plana Express, OCA, Andreani, Flete o Moto) y cuenta con su medio de envío registrado.</li>
<li><strong>Entregado (<code>entregado</code>):</strong> El cliente recibe la mercadería en conformidad. Si existía saldo pendiente, se cobra en mano y la orden se liquida automáticamente como <em>Abonada</em> con saldo restante en $0.</li>
<li><strong>Cancelado (<code>cancelado</code>):</strong> Anulación del pedido en cualquier etapa previa a la entrega. Los productos se reincorporan de inmediato al stock disponible.</li>
</ol>
<hr>
<h2>3. Gestión Financiera y Modalidades de Cobro</h2>
<p>El panel de administración soporta tres esquemas comerciales adaptados a la realidad de cobros en Argentina:</p>
<pre><code>┌───────────────────────────────┬────────────────────────────────────────────────────────┐
│ Modalidad de Cobro            │ Comportamiento en el Panel Administrador               │
├───────────────────────────────┼────────────────────────────────────────────────────────┤
│ 1. Seña del 50%               │ • Activa la seña del 50% y reserva el producto.        │
│    (Reserva por transferencia)│ • Calcula automáticamente el saldo restante a cobrar.  │
│                               │ • Estado de cobro: No abonado (Parcial).               │
├───────────────────────────────┼────────────────────────────────────────────────────────┤
│ 2. Pago 100% Acreditado       │ • Registra la cancelación total de la orden.           │
│    (Transferencia / Digital)  │ • Estado de cobro: Abonado (Saldo restante: $0).       │
│                               │ • Almacena fecha y hora exacta de acreditación.        │
├───────────────────────────────┼────────────────────────────────────────────────────────┤
│ 3. Efectivo contra entrega    │ • Permite avanzar la preparación sin cobro previo.     │
│    (Cobro en destino/retiro)  │ • Al entregar, el modal auto-tilda el cobro en mano.   │
│                               │ • Cierra el pedido en estado Abonado automáticamente.  │
└───────────────────────────────┴────────────────────────────────────────────────────────┘
</code></pre>
<hr>
<h2>4. Matriz de Validación en Modales de Transición</h2>
<p>Para evitar bloqueos innecesarios en la operativa diaria y a la vez garantizar la integridad de los datos, el sistema clasifica los campos de cada modal de transición:</p>
<pre><code>┌───────────────────────────────┬───────────────────────────────┬───────────────────────────────┐
│ Modal de Transición           │ Campos Obligatorios           │ Campos Opcionales / Defaults  │
├───────────────────────────────┼───────────────────────────────┼───────────────────────────────┤
│ 1. Confirmar Pedido           │ • Modalidad de cobro (Seña,   │ • N° de comprobante / ref.    │
│    (Pendiente ➔ Confirmado)   │   Pago 100% o Contra entrega) │ • Nota interna adicional      │
├───────────────────────────────┼───────────────────────────────┼───────────────────────────────┤
│ 2. Iniciar Preparación        │ • Modalidad de envío          │ • Depósito (Default: Central) │
│    (Confirmado ➔ En prep.)    │ • Calle y N° (Solo si es      │ • Ciudad / CP (Toma cliente)  │
│                               │   envío a domicilio/correo)   │ • Checkboxes de embalaje      │
├───────────────────────────────┼───────────────────────────────┼───────────────────────────────┤
│ 3. Bulto Preparado            │ • Cantidad de bultos          │ • Ubicación en estantería     │
│    (En prep. ➔ Preparado)     │   (Número entero &gt;= 1)        │ • Nota de preparación         │
├───────────────────────────────┼───────────────────────────────┼───────────────────────────────┤
│ 4. Despachar Pedido           │ • Empresa / Medio de envío    │ • N° de guía / seguimiento    │
│    (Preparado ➔ Enviado)      │                               │ • Nota de chofer/reparto      │
├───────────────────────────────┼───────────────────────────────┼───────────────────────────────┤
│ 5. Entregar Pedido            │ • Confirmar cobro de saldo    │ • Nombre y DNI del receptor   │
│    (Enviado ➔ Entregado)      │   (Viene auto-tildado)        │ • Nota de conformidad         │
└───────────────────────────────┴───────────────────────────────┴───────────────────────────────┘
</code></pre>
<hr>
<h2>5. Estándares UX/UI de Renderizado (Desktop vs. Mobile)</h2>
<p>El módulo de pedidos está diseñado bajo el paradigma <strong>Mobile-First</strong>:</p>
<h3>En Pantallas de Escritorio ($\ge 1024\text{px}$):</h3>
<ul>
<li><strong>Línea de Tiempo Superior (<em>Pipeline Stepper</em>):</strong> Indica con círculos y barras de avance el progreso visual del pedido en tiempo real.</li>
<li><strong>Barra de Acción Inteligente (<em>Smart Action Bar</em>):</strong> Sugiere el botón del siguiente paso lógico con icono distintivo (ej. <code>✓ Confirmar Pedido</code>, <code>📦 Iniciar Preparación</code>, <code>🚚 Despachar</code>).</li>
<li><strong>Maquetación en 2 Columnas (65% / 35%):</strong>
<ul>
<li><em>Columna Izquierda:</em> Estado actual, tabla detallada de ítems, línea de tiempo histórica y notas internas editables con confirmación de borrado.</li>
<li><em>Columna Derecha:</em> Tarjeta del cliente (con accesos directos a WhatsApp y Email), tarjeta de dirección de envío (con botón de edición rápida), tarjeta financiera con cálculo de saldo restante y zona de anulación.</li>
</ul>
</li>
</ul>
<h3>En Dispositivos Móviles (&lt; 1024px):</h3>
<ul>
<li><strong>Modales como Paneles Inferiores (<em>Bottom Sheets</em>):</strong> Se abren desde la parte inferior de la pantalla con bordes redondeados y tirador táctil superior.</li>
<li><strong>Áreas Táctiles Optimizadas:</strong> Todos los botones, checkboxes y campos tienen una altura mínima de $44\text{px}$ para evitar pulsaciones erróneas.</li>
<li><strong>Lista Acordeón Compacta:</strong> En <code>/admin/pedidos</code>, los pedidos se muestran en tarjetas colapsables que exhiben cliente, total y estado, desplegando el desglose de productos al tocarlas.</li>
</ul>
<hr>
<h2>6. Políticas de Envío y Guía de Embalaje para Depósito</h2>
<h3>Opciones de Envío Disponibles en la Tienda</h3>
<ol>
<li><strong>Tarifa Plana Express (AMBA / CABA):</strong> Mensajería privada para entregas en 24 a 48 hs hábiles tras el despacho.</li>
<li><strong>Envío a Domicilio (Correo Nacional):</strong> Distribución vía OCA / Andreani a todo el territorio argentino.</li>
<li><strong>Envío a Sucursal de Correo:</strong> Despacho para retiro en sucursales autorizadas.</li>
<li><strong>Envío Sin Cargo:</strong> Aplicable automáticamente a compras que alcancen o superen el monto mínimo configurado.</li>
<li><strong>Retiro en Punto de Entrega (Sin cargo):</strong> Retiro coordinado en el local o depósito central sin costo.</li>
</ol>
<h3>Guía Operativa Interna de Embalaje para Artículos de Bazar</h3>
<p>Para reducir costos sin arriesgar roturas en piezas frágiles (vidrio, cerámica, porcelana):</p>
<ul>
<li><strong>Cartón Corrugado:</strong> Envolver botellas, frascos y tazas con cartón antes de colocar en la caja. Otorga rigidez y absorbe impactos.</li>
<li><strong>Relleno Kraft:</strong> Colocar bollos de papel kraft o reciclado en la base y en los huecos vacíos. La inmovilidad total del producto es la principal protección.</li>
<li><strong>Plástico de Burbujas:</strong> Reservar como primera capa directa sobre superficies vidriadas delicadas.</li>
<li><strong>Cajas Estándar:</strong> No sobrecargar cajas livianas y sellar las solapas en cruz con cinta de embalaje reforzada.</li>
</ul>
<hr>
<hr>
<h1>MANUAL DE USUARIO Y GUÍA DE PRUEBAS OPERATIVAS</h1>
<h3>Módulo de Gestión de Pedidos y Envíos — Allmart Bazar</h3>
<p>Este documento es la guía práctica para el equipo de ventas, atención al cliente, logística, depósito y control de calidad (QA). Explica de manera sencilla cómo procesar un pedido desde que entra en la web hasta que se cobra y se entrega al comprador.</p>
<hr>
<h2>1. INTRODUCCIÓN: ¿QUÉ ES EL MÓDULO DE PEDIDOS Y PARA QUÉ SIRVE?</h2>
<p>En <strong>Allmart Bazar</strong>, el módulo de pedidos es el centro de control de todas las ventas de la tienda online. Permite:</p>
<ul>
<li><strong>Saber qué hay que preparar:</strong> Ver la lista de productos, cantidades y variantes que compró el cliente.</li>
<li><strong>Controlar los cobros:</strong> Saber si el cliente ya pagó el total, si dejó una seña del 50% por transferencia o si pagará en efectivo al recibir.</li>
<li><strong>Organizar el despacho:</strong> Guardar la dirección de entrega, imprimir la etiqueta y registrar el número de seguimiento del correo.</li>
<li><strong>Mantener al cliente informado:</strong> Enviar mensajes directos a su WhatsApp con un solo clic.</li>
</ul>
<hr>
<h2>2. ESTADOS DEL PEDIDO Y ESTADOS DE PAGO (¿CÓMO SE COMBINAN?)</h2>
<p>Un pedido avanza paso a paso por 6 estados lógicos. Al mismo tiempo, su cobro puede estar en 3 situaciones financieras:</p>
<pre><code>ESTADO DEL PEDIDO (Logística):
[Pendiente] ➔ [Confirmado] ➔ [En preparación] ➔ [Preparado] ➔ [Enviado] ➔ [Entregado]

ESTADO DEL COBRO (Dinero):
• Sin abonar    (El cliente todavía no pagó nada o pagará en mano).
• 50% Seña      (El cliente transfirió la mitad para reservar mercadería).
• Abonado       (El pedido está 100% cancelado).
</code></pre>
<hr>
<h2>3. MODALIDADES DE PAGO Y GESTIÓN DE SEÑAS</h2>
<p>Cuando un cliente hace un pedido por la web, el operador se comunica por WhatsApp y define cómo se cobrará:</p>
<ol>
<li><strong>Opción A: Seña del 50% (Transferencia Bancaria)</strong>
<ul>
<li>El cliente transfiere la mitad para asegurar su pedido.</li>
<li>En el panel se activa la opción <strong>Seña del 50%</strong>.</li>
<li>El sistema calcula de inmediato cuánto resta cobrar (ejemplo: si el pedido es de $\$20.000$, muestra que faltan cobrar $\$10.000$).</li>
</ul>
</li>
<li><strong>Opción B: Pago Completo 100% (Transferencia / Mercado Pago)</strong>
<ul>
<li>El cliente paga la totalidad antes del despacho.</li>
<li>Al confirmar el pago, el saldo restante queda en $\$0$.</li>
</ul>
</li>
<li><strong>Opción C: Efectivo contra entrega</strong>
<ul>
<li>El cliente paga en mano al repartidor cuando llega a su casa.</li>
<li>El pedido viaja como <em>Sin abonar</em> y, al momento de marcarlo como <em>Entregado</em>, el sistema cobra y liquida la cuenta automáticamente.</li>
</ul>
</li>
</ol>
<hr>
<h2>4. GUÍA PASO A PASO: DEL INGRESO WEB A LA ENTREGA FINAL</h2>
<p>A continuación se detalla el procedimiento que debe seguir el operador en cada etapa:</p>
<pre><code>┌────────────────────────────────────────────────────────────────────────────────────────┐
│ PASO 1: Ingreso de la orden (Estado: Pendiente)                                        │
│ • El pedido aparece en la lista con badge amarillo &quot;Pendiente&quot;.                        │
│ • El operador abre el detalle, revisa los productos y contacta al cliente por WhatsApp.│
├────────────────────────────────────────────────────────────────────────────────────────┤
│ PASO 2: Confirmar Pedido y Cobro (Pendiente ➔ Confirmado)                              │
│ • Clic en el botón verde superior &quot;Avanzar pedido&quot;.                                    │
│ • En la ventana emergente, elegir: Seña 50%, Pago 100% o Cobro en mano.               │
│ • (Opcional) Escribir el número de comprobante de la transferencia.                    │
│ • Clic en &quot;Confirmar y Reservar Stock&quot;.                                                │
├────────────────────────────────────────────────────────────────────────────────────────┤
│ PASO 3: Embalaje y Dirección (Confirmado ➔ En preparación)                             │
│ • Clic en &quot;Avanzar pedido&quot;.                                                            │
│ • Seleccionar el método de envío (Tarifa Plana, Correo OCA/Andreani, Retiro).          │
│ • Verificar que la calle y altura de entrega estén completas.                          │
│ • Clic en &quot;Iniciar Embalaje y Guardar Datos&quot;.                                          │
├────────────────────────────────────────────────────────────────────────────────────────┤
│ PASO 4: Marcar Paquete Listo (En preparación ➔ Preparado)                              │
│ • Cuando la caja está armada y cerrada con cinta en el local, clic en &quot;Avanzar pedido&quot;.│
│ • Indicar la cantidad de cajas (por defecto: 1) y la ubicación si aplica.              │
│ • Clic en &quot;Marcar como Bulto Preparado&quot;.                                               │
├────────────────────────────────────────────────────────────────────────────────────────┤
│ PASO 5: Despachar con el Transporte (Preparado ➔ Enviado)                              │
│ • Cuando el chofer o correo retira el paquete, clic en &quot;Avanzar pedido&quot;.               │
│ • Seleccionar la empresa de transporte y (opcional) colocar el número de guía.         │
│ • Clic en &quot;Confirmar Despacho&quot;.                                                        │
├────────────────────────────────────────────────────────────────────────────────────────┤
│ PASO 6: Entrega y Cierre de Cobranza (Enviado ➔ Entregado)                             │
│ • Cuando el cliente recibe el paquete, clic en &quot;Avanzar pedido&quot;.                       │
│ • La casilla de cobro en efectivo vendrá marcada por defecto si había saldo pendiente.│
│ • (Opcional) Indicar quién recibió la caja.                                            │
│ • Clic en &quot;Marcar como Entregado y Finalizar&quot;.                                         │
│ • El pedido queda 100% cerrado y abonado.                                              │
└────────────────────────────────────────────────────────────────────────────────────────┘
</code></pre>
<hr>
<h2>5. GESTIÓN DE ENVÍOS Y GUÍA DE EMBALAJE PRÁCTICA</h2>
<h3>Cómo modificar la dirección sin cambiar de estado</h3>
<p>En la columna derecha del detalle del pedido, dentro del bloque <strong>Datos de Envío y Despacho</strong>, se encuentra el botón <code>✏️ Editar Dirección de Envío</code>. Permite corregir la calle, piso o ciudad en cualquier momento sin alterar el estado del pedido.</p>
<h3>Reglas de Oro para el Embalaje de Bazar:</h3>
<ol>
<li><strong>Nada suelto:</strong> Agitar suavemente la caja antes de cerrarla. Si algo se mueve adentro, agregar más bollos de papel kraft.</li>
<li><strong>Vidrio protegido:</strong> Ninguna pieza de vidrio o cerámica debe tocar directamente las paredes de cartón de la caja.</li>
</ol>
<hr>
<h2>6. PREGUNTAS FRECUENTES Y GUÍA DE PRUEBAS RÁPIDAS (FAQ &amp; QA)</h2>
<h3>Preguntas Frecuentes</h3>
<p><strong>¿Qué pasa si el cliente me manda el comprobante por WhatsApp pero no tengo ganas de copiar el código largo?</strong></p>
<p>No es obligatorio copiarlo. Puedes dejar el campo de comprobante vacío, seleccionar <em>Seña del 50%</em> o <em>Pago 100%</em> y confirmar el pedido inmediatamente.</p>
<p><strong>¿Qué pasa si un cliente pide para retirar por el local?</strong></p>
<p>En el Paso 3 (Preparación), eliges la opción <em>&quot;Retiro en Punto de Entrega (Sin cargo)&quot;</em>. El sistema no te exigirá que completes calle ni número de envío.</p>
<p><strong>¿Puedo anular un pedido que se cargó por error?</strong></p>
<p>Sí. En la parte inferior derecha, dentro de <strong>Zona Peligrosa</strong>, presionas <code>🗑️ Eliminar este pedido</code>. El pedido pasa a estado <em>Cancelado</em> y los productos vuelven automáticamente al stock de la tienda.</p>
<hr>
<h2>CHECKLIST DE PRUEBAS FUNCIONALES (PARA TESTING / QA)</h2>
<p>Esta tabla contiene los casos de prueba listos para validar el correcto funcionamiento del sistema.</p>
<h3>Formato para Copiar y Pegar en Google Docs</h3>
<p><em>(Seleccioná la tabla visualmente a continuación, copiala con <code>Ctrl + C</code> / <code>Cmd + C</code> y pegala en Google Docs con <code>Ctrl + V</code> / <code>Cmd + V</code>)</em>:</p>

# Casos de Prueba - Flujo de Pedidos y Logística

| # | Caso de Prueba | Procedimiento y Validación | Estado |
| :-: | :--- | :--- | :-: |
| **1** | **Confirmación con Seña del 50%** | En un pedido *Pendiente*, abrir el modal y elegir **Seña del 50%**.<br>→ *Validar:* El pedido pasa a **Confirmado**, el stock se reserva y el balance muestra el 50% restante por cobrar. | [ ] |
| **2** | **Confirmación con Pago 100%** | En un pedido *Pendiente*, confirmar con **Pago 100% Acreditado**.<br>→ *Validar:* El estado de pago pasa a **Abonado** con fecha y hora, y el saldo restante queda en `$0`. | [ ] |
| **3** | **Comprobante Opcional** | Confirmar un pedido sin escribir número de referencia bancaria.<br>→ *Validar:* El modal permite confirmar sin arrojar errores ni bloqueos. | [ ] |
| **4** | **Preparación con Retiro en Local** | Avanzar a *En preparación* seleccionando **Retiro en Punto de Entrega**.<br>→ *Validar:* No exige completar calle ni número de entrega. | [ ] |
| **5** | **Preparación con Envío a Domicilio** | Avanzar a *En preparación* seleccionando **Tarifa Plana Express** dejando la calle vacía.<br>→ *Validar:* El modal resalta el campo en rojo e impida guardar hasta escribir la dirección. | [ ] |
| **6** | **Marcar Bulto Preparado** | Avanzar a *Preparado* con 1 bulto y estantería vacía.<br>→ *Validar:* Guarda correctamente sin exigir nombre de estantería obligatorio. | [ ] |
| **7** | **Despacho con Transporte** | Avanzar a *Enviado* seleccionando **OCA** o **Andreani**.<br>→ *Validar:* Guarda la empresa en los datos de logística y en la línea de tiempo. | [ ] |
| **8** | **Entrega Final y Cobro Automático** | En un pedido con saldo restante pendiente, avanzar a *Entregado* con la casilla de cobro tildada.<br>→ *Validar:* El pedido pasa a **Entregado**, el estado de pago cambia a **Abonado** y el saldo queda en `$0`. | [ ] |
| **9** | **Edición Directa de Dirección** | En la tarjeta lateral de *Envío*, hacer clic en **Editar Dirección de Envío**.<br>Modificar la calle y guardar.<br>→ *Validar:* La dirección se actualiza sin alterar el estado del pedido. | [ ] |
| **10** | **Cancelación y Devolución de Stock** | En un pedido confirmado, presionar **Eliminar este pedido** en la *Zona Peligrosa*.<br>→ *Validar:* El pedido pasa a **Cancelado** y el stock de los productos se restituye automáticamente. | [ ] |