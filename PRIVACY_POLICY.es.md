# Kaimori — Política de Privacidad

[English](./PRIVACY_POLICY.md) | [繁體中文](./PRIVACY_POLICY.zh-TW.md) | [日本語](./PRIVACY_POLICY.ja.md) | [한국어](./PRIVACY_POLICY.ko.md) | **Español** | [Português (Brasil)](./PRIVACY_POLICY.pt-BR.md) | [Deutsch](./PRIVACY_POLICY.de.md) | [Français](./PRIVACY_POLICY.fr.md)

**Última actualización:** 2026-12-08

---

## Sus datos pertenecen únicamente a usted

**Kaimori** está diseñada con una arquitectura **Local-First** (prioridad local). Respetamos su privacidad y construimos nuestra aplicación bajo los principios de minimización de datos, cero rastreo y cero publicidad.

### 1. Modo exclusivamente local (sin iniciar sesión)
- Si usted no inicia sesión, todas las categorías, nombres de productos, marcas, fotografías, valoraciones, notas, historiales de precios y artículos de la lista de compras (incluidas las notas de origen y los enlaces de referencia) que cree en Kaimori permanecen **exclusivamente en su dispositivo** y nunca se transmiten a servidores externos.

### 2. Inicio de sesión opcional y sincronización en la nube (Kaimori Pro)
- **Información de la cuenta (minimización de datos):** Si usted elige iniciar sesión con Apple o Google, únicamente almacenamos su identificador de usuario (User ID) y su dirección de correo electrónico opcional (compatible con "Ocultar mi correo" de Apple) en Google Firebase. **No** recopilamos ni almacenamos su nombre real en nuestra base de datos.
- **Sincronización entre dispositivos:** Cuando usted inicia sesión y se suscribe a **Kaimori Pro**, sus categorías, registros de productos, historiales de precios, artículos de la lista de compras (incluidas notas de origen y URL de referencia) y miniaturas comprimidas se sincronizan mediante conexiones cifradas a su espacio aislado en Google Firebase (Cloud Firestore y Cloud Storage), exclusivamente para su propio acceso entre dispositivos y respaldo.
- **Verificación de suscripción:** Al adquirir o restaurar una suscripción, los comprobantes de transacción de la tienda se verifican en el servidor para confirmar su derecho a Kaimori Pro y su asignación mensual de créditos de IA.

### 3. Registro inteligente con IA e importación compartida opcionales (empaques, recibos, enlaces y capturas de pantalla)
- **Preselección en el dispositivo y extracción de metadatos:** Cuando usted pulsa explícitamente una acción de escaneo con IA o importación compartida, las imágenes se analizan primero sin conexión en su dispositivo para comprobar su nitidez y las características del recibo. En el caso de enlaces de productos compartidos, el título y la descripción públicos de la página web se obtienen directamente desde su dispositivo (sin rastreo web desde el servidor).
- **Reconocimiento en la nube sin entrenamiento de modelos:** Únicamente después de que usted active explícitamente el reconocimiento con IA y supere la preselección, la imagen comprimida y/o el texto compartido, el título/descripción de la página web y la URL de referencia se transmiten de forma segura a Google Cloud Vertex AI (Gemini) para extraer el nombre del producto, la marca, la categoría, el precio, la nota de origen o los artículos del recibo. **Sus imágenes y el contenido compartido se utilizan exclusivamente para devolver los resultados del reconocimiento y nunca se utilizan para entrenar modelos de IA.**
- **Registro de créditos de IA y prevención de abusos:** Para mantener saldos precisos de créditos de IA y prevenir usos indebidos, el servidor conserva bajo su cuenta un registro de movimientos de créditos de solo lectura para el titular (el cual se elimina al borrar su cuenta) y retiene registros de sistema anonimizados (sin detalles de productos, fotografías ni datos personales) durante un período limitado (30 días). Para evitar el abuso reiterado de la prueba gratuita única, se registra un hash criptográfico irreversible (sin datos personales recuperables) al reclamar dicha prueba.

### 4. Sin rastreo, sin SDK de publicidad y sin venta de datos
- Kaimori **no lo rastrea** a través de aplicaciones ni sitios web (Tracking = No) y **no incluye** ningún SDK publicitario de terceros ni herramientas de seguimiento de comportamiento.
- Nunca vendemos ni alquilamos sus datos personales ni sus registros de compras a terceros.

### 5. Permisos del dispositivo
- **Cámara y fototeca (opcional):** Se utilizan únicamente cuando usted toma o selecciona miniaturas de productos o inicia el escaneo con IA de empaques o recibos.
- **Notificaciones locales (opcional):** Se utilizan únicamente cuando usted activa el ajuste "Recordatorio de reseña pendiente a los 3 días", programado de forma local sin ningún servidor externo de notificaciones push.
- **Exportación e importación de archivos (opcional):** Al exportar o importar copias de seguridad en formato JSON, los archivos se gestionan directamente a través de la interfaz del sistema Archivos bajo su control.

### 6. Eliminación de cuenta y datos
- Usted puede eliminar de forma permanente su cuenta y todas las categorías, productos, registros de precios, artículos de la lista de compras, registros de créditos y fotografías almacenados en la nube en cualquier momento desde la aplicación en **Menú y ajustes → Gestión de cuenta → Eliminar cuenta y datos en la nube**, y elegir si desea conservar o borrar los registros locales de su dispositivo.

### 7. Contacto
Si tiene alguna pregunta respecto a esta Política de Privacidad, por favor comuníquese con nosotros a través de [Kaimori Support Issues](https://github.com/CypressKuo/kaimori-support/issues).
