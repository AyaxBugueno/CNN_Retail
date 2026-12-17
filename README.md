🛒 Monitor OSA: monitoreo de góndolas retail con visión por computador

Tesis de Ingeniería en Informática

Sistema que vigila las góndolas de un supermercado con una cámara y un modelo YOLO11 (red neuronal convolucional de detección de objetos). Detecta en tiempo real quiebres de stock, productos mal ubicados y góndolas desordenadas, compara lo que ve con el planograma de la tienda, genera alertas priorizadas para los reponedores y estima cuánta venta se está perdiendo mientras el problema sigue sin resolver.

Incluye una plataforma web completa con Django REST Framework, React 19 + TypeScript, PostgreSQL y Docker: inventario con Kardex, punto de venta, roles de usuario, editor de planogramas e indicadores de gestión.

🎯 El problema

En retail, un producto que no está en la góndola no se vende, aunque haya stock en bodega. La disponibilidad en góndola (OSA, On-Shelf Availability) se revisa normalmente a mano, en recorridos esporádicos, y los quiebres pueden pasar horas sin que nadie los note.

Este sistema automatiza esa revisión:

Sin el sistema	Con el sistema
Recorridos manuales cada cierto tiempo	La cámara revisa la góndola cada 0,5 s
El quiebre se descubre tarde	Se abre una alerta en segundos, con la foto como evidencia
No se sabe cuánto se pierde	Se estima la venta perdida en pesos según la rotación real del producto
Todas las tareas parecen igual de urgentes	Cada alerta tiene un puntaje de criticidad de 0 a 100
No hay datos para gestionar	Indicadores de OSA, cumplimiento de planograma y tiempos de reacción
🧠 Cómo funciona
Cámara / video
     │
     ▼
Worker YOLO11 ──► detecciones (clase, confianza, caja) ──► API Django
     │                                                      │
     └─► stream MJPEG en vivo con cajas                     ▼
                                          Motor de alertas: cruza cada detección
                                          con la zona del planograma que le corresponde
                                                            │
                         ┌──────────────────────────────────┼────────────────────────┐
                         ▼                                  ▼                        ▼
                 Alerta + evidencia                Estimación de venta       Indicadores
                 (para el reponedor)               perdida (desde el POS)    (OSA, tiempos)
Detección. Un worker en Python lee el video o la cámara y ejecuta YOLO11 sobre el frame más reciente. Detecta cada producto esperado, los productos desordenados y los productos intrusos.
Comparación con el planograma. El backend asigna cada detección a la zona (ROI) del planograma que contiene su centro y evalúa el estado de cada zona: OK, QUIEBRE, QUIEBRE_PARCIAL, MAL_UBICADO o DESORDEN.
Alertas estables. Una alerta se abre solo si el problema se repite en varios análisis seguidos y se cierra sola cuando la góndola vuelve a estar bien. Así se evitan falsas alarmas por un frame aislado.
Acción sugerida. Si hay stock en el sistema, la alerta pide reponer; si no lo hay, avisa sin existencias; si es desorden, pide ordenar.
Prioridad. Cada alerta recibe un puntaje de criticidad según su tipo, el tiempo que lleva abierta y la venta perdida estimada.
Venta perdida. Con las ventas del punto de venta se construye un perfil de unidades vendidas por producto, día de la semana y hora. La pérdida se calcula integrando esa tasa durante el tiempo que dura el quiebre.
🤖 Modelo de visión
Característica	Valor
Arquitectura	YOLO11n (Ultralytics), transfer learning desde pesos preentrenados
Resolución de entrada	960 px
Entrenamiento	Hasta 100 épocas, early stopping (paciencia 30), batch 4, GPU
Dataset	53 frames de 3 videos reales de góndola, 286 objetos etiquetados con AnyLabeling
División	42 imágenes de entrenamiento y 11 de validación, la validación es un video distinto para no filtrar información
Clases	5 productos (aconcagua_ok, alianza_ok, bonanza_ok, coliseo_ok, luchetti_ok), desordenado y producto_intruso
Experimentos

Se probaron dos formas de etiquetar el desorden y se eligió la de clase única:

Versión	Etiquetado del desorden	Precisión	Recall	mAP50	mAP50-95
v2 separado	Una clase de desorden por producto	0,851	0,733	0,882	0,642
v3 única (en uso)	Una sola clase desordenado	0,908	0,913	0,916	0,695

Unificar el desorden en una sola clase subió el recall de 0,73 a 0,91: el modelo aprende mejor qué es "desorden" cuando ve más ejemplos de una misma clase.

Prueba de punta a punta

Con el sistema completo corriendo sobre un video de demostración de 7 minutos y 44 segundos, el worker hizo 465 análisis, el backend abrió 22 alertas y las 22 se cerraron solas cuando la góndola volvió a su estado correcto.

Limitaciones conocidas
El dataset es pequeño (53 imágenes). Para producción hacen falta más videos, con distinta iluminación, ángulos y horarios.
La clase producto_intruso tiene muy pocos ejemplos etiquetados; la detección de productos mal ubicados depende sobre todo de ver un producto en la zona de otro.
✨ Funcionalidades
📹 Monitoreo de góndolas
Video en vivo de cada góndola, con y sin cajas de detección
Estado de cada zona del planograma en tiempo real
Captura exacta del momento en que se abrió cada alerta, como evidencia
Clave de dispositivo (X-Device-Key) para que solo el worker autorizado envíe detecciones
🚨 Alertas y reposición
Alertas priorizadas por criticidad (baja, media, alta, crítica)
Vista móvil para el reponedor: tomar la alerta, marcarla resuelta o "no corresponde"
Historial de alertas cerradas con quién las atendió y cuánto duraron
🗺️ Planogramas
Editor visual de zonas sobre la imagen real de la góndola
Versiones de planograma (borrador y vigente)
Mapa de la sala con la ubicación de cada góndola
📊 Indicadores
OSA (% de zonas con producto) y cumplimiento de planograma
Tiempo medio de reacción y de resolución
Tasa de atención y de descarte de alertas
Góndolas y productos con más alertas, con series diarias de 1 a 365 días
📦 Inventario, Kardex y punto de venta
Catálogo de productos y categorías, con importación desde CSV del ERP y vista previa
Kardex atómico: el stock solo cambia con modificar_stock() dentro de @transaction.atomic, con registro inmutable de cada movimiento
Punto de venta con sesiones de caja; sus ventas alimentan el cálculo de venta perdida
👥 Roles
Rol	Acceso
Jefatura de sala	Góndolas, alertas, mapa, indicadores, planogramas y productos
Reponedor	Sus alertas, en una vista para celular
Administrador / TI	Todo lo anterior, más categorías
🛠️ Stack tecnológico
Capa	Tecnologías
Visión por computador	YOLO11 (Ultralytics), OpenCV, NumPy, AnyLabeling
Worker	Python con hilos separados para video y análisis, stream MJPEG
Backend	Django 6, Django REST Framework, JWT (SimpleJWT), django-filter
Base de datos	PostgreSQL 15
Frontend	React 19, TypeScript, Vite 7, Tailwind CSS 4, shadcn/ui, Zustand, Recharts
Calidad	pytest, pytest-django, factory-boy, GitHub Actions
Infraestructura	Docker, docker-compose
💡 Decisiones de diseño

Video y análisis desacoplados. El worker usa un hilo para reproducir el video a velocidad real (hasta 30 fps) y otro para correr YOLO sobre el frame más reciente. Si el modelo tarda 300 ms, el video se sigue viendo fluido y solo las cajas se actualizan más lento. Si el equipo no da abasto, se descartan frames en vez de atrasar el reloj.

Histéresis en las alertas. Abrir y cerrar alertas exige varios análisis consecutivos coincidentes (umbrales configurables por planograma). Un frame ruidoso no dispara una alerta ni cierra una real.

Lógica de negocio en servicios. La detección solo entrega cajas; las reglas del planograma, la criticidad y la venta perdida viven en servicios del backend. El modelo se puede reentrenar o reemplazar sin tocar esas reglas.

Concurrencia segura. Cada análisis bloquea la fila de su góndola (select_for_update) dentro de una transacción, así dos análisis simultáneos no abren alertas duplicadas.

Kardex atómico. Nunca existe un movimiento de stock sin su cambio de stock, ni al revés.

🚀 Ejecutar localmente

Requisitos: Docker y docker-compose. Para el worker de visión: Python 3.10+ (GPU NVIDIA opcional).

1. Clonar el repositorio

bash
git clone https://github.com/AyaxBugueno/inventario_punto_venta.git
cd inventario_punto_venta

2. Crear backend/.env

bash
SECRET_KEY=cambiar-esta-clave
DEBUG=True
POSTGRES_DB=farma_db
POSTGRES_USER=ayax
POSTGRES_PASSWORD=cambiar-esta-clave
DB_HOST=db
DB_PORT=5432
VISION_API_KEY=cambiar-esta-clave-del-worker

3. Levantar la plataforma y preparar la demo

bash
docker compose up -d
docker compose exec backend python manage.py migrate
docker compose exec backend python manage.py preparar_demo --password "Demo2026!"

preparar_demo crea los usuarios jefatura, reponedor y admin_ti con esa contraseña.

4. Iniciar el worker de visión

bash
cd vision
pip install ultralytics opencv-python requests
set VISION_API_KEY=cambiar-esta-clave-del-worker   # Windows (en Linux/Mac: export)
python scripts/yolo_worker.py --source demo.mp4 --loop --gondola G-01

Con --source 0 usa la webcam. Con --imgsz 640 corre más rápido en equipos sin GPU.

5. Abrir

Servicio	URL
Plataforma web	http://localhost:5173
API	http://localhost:8000/api/
Video en vivo con detecciones	http://localhost:8765/stream
📡 Endpoints principales
POST  /api/token/                     # Login (JWT)

POST  /api/vision/snapshots/          # El worker envía las detecciones de un análisis
POST  /api/vision/frame/              # Frame de respaldo de la góndola
POST  /api/vision/evidencia/          # Captura que abrió una alerta

GET   /api/gondolas/                  # Góndolas con su planograma vigente
GET   /api/alertas/priorizadas/       # Alertas abiertas ordenadas por criticidad
GET   /api/alertas/historial/         # Alertas cerradas (?dias=&tipo=&estado=)
GET   /api/indicadores/?dias=7        # OSA, cumplimiento y tiempos de respuesta
GET   /api/plano/                     # Mapa de la sala

GET   /api/productos/                 # Catálogo
POST  /api/productos/importar/        # Importar catálogo desde CSV
GET   /api/kardex/                    # Movimientos de stock
POST  /api/ventas/                    # Registrar venta
🧪 Tests
bash
docker compose exec backend pytest

Incluye pruebas del inventario y del editor de planogramas, con datos generados por factory-boy.

👤 Autor

Ayax Bugueño · Ingeniería en Informática LinkedIn · GitHub
