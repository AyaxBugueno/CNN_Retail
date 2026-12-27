Monitor OSA

On-shelf availability monitoring for retail, using computer vision.

A camera watches a supermarket shelf, a YOLO11 model detects the products, and the system compares what it sees with the store's planogram. When a product is missing, misplaced or messy, it opens a prioritized alert with a photo as evidence.

Built as my final degree project in Computer Engineering.

Python Django REST Framework React TypeScript PostgreSQL YOLO11 Docker

<!-- Add the images to docs/ and remove these comment marks:
![Live monitor with detections](docs/monitor.png)
![Prioritized alerts](docs/alerts.png)
![Planogram editor](docs/planogram-editor.png)
-->

The problem

A product that is not on the shelf does not sell, even if there is stock in the back room. Stores usually check shelves by walking the aisles from time to time, so a gap can go unnoticed for hours.

Monitor OSA checks the shelf continuously, tells staff what to fix first, and keeps a record of how long each problem lasted.

How it works

flowchart LR
    A[Camera or video] --> B[YOLO11 worker]
    B -->|detections| C[Django API]
    C --> D[Alert engine]
    P[Planogram zones] --> D
    D --> E[Alerts for staff]
    D --> F[Metrics for managers]

1. The worker runs YOLO11 on the latest frame and sends the detections to the API.
2. The backend matches each detection to a planogram zone and sets its state: OK, out of stock, partially out of stock, misplaced or messy.
3. If the same problem repeats across several snapshots, an alert opens. It closes on its own once the shelf is back to normal.
4. Each alert gets a 0-100 priority score, based on its type, how long it has been open and the estimated lost sales.

Main features

• Live monitoring of each shelf, with the state of every planogram zone
• Prioritized alerts and a mobile view for restocking staff
• Visual planogram editor with drafts and published versions
• Store map and metrics: availability, planogram compliance, reaction and resolution times
• Inventory and point of sale, with a ledger of stock movements and CSV catalog import

Inventory and point of sale features

• Checkout that validates stock and records each sale in the stock ledger
• Cash register sessions with opening, closing and history
• Stock ledger (Kardex): every movement records the user, reason, and stock before and after
• CSV catalog import with a preview before saving

Engineering decisions

Alerts use hysteresis. Opening or closing an alert requires several matching snapshots in a row. A single noisy frame neither triggers a false alert nor hides a real one. The thresholds are set per planogram.

Snapshots are processed under a row lock. Each analysis locks its shelf with select_for_update inside a transaction, so two simultaneous snapshots cannot open duplicate alerts.

Business rules live in a service layer. The model only returns bounding boxes. Planogram rules, priority and lost sales are handled in backend services, so the model can be retrained or replaced without touching them.

Video playback and inference run in separate threads. The video stays smooth when the model is slow, and old frames are dropped instead of building up a delay.

Vision model

Model	YOLO11n, fine-tuned from pretrained weights
Dataset	53 frames from 3 real shelf videos, 286 labeled objects
Split	42 training and 11 validation images, with validation taken from a separate video
Classes	5 products, desordenado (messy) and producto_intruso (foreign product)

I compared two ways of labeling messy products:

Labeling	Precision	Recall	mAP50	mAP50-95
One messy class per product	0.851	0.733	0.882	0.642
Single messy class (in use)	0.908	0.913	0.916	0.695

Merging the classes raised recall from 0.73 to 0.91, because the model sees more examples of a single concept.

In an end-to-end run on a 7:44 demo video, the worker completed 465 analyses. The backend opened 22 alerts, and all 22 closed on their own when the shelf returned to its correct state.

Run it locally

You need Docker and Docker Compose.

1. Clone the repository

git clone https://github.com/AyaxBugueno/CNN_Retail.git
cd CNN_Retail

2. Create backend/.env

SECRET_KEY=change-me-to-a-long-random-value
DEBUG=True
POSTGRES_DB=farma_db
POSTGRES_USER=ayax
POSTGRES_PASSWORD=change-me
DATABASE_URL=postgres://ayax:change-me@db:5432/farma_db
VISION_API_KEY=change-me-too

The password in DATABASE_URL must match POSTGRES_PASSWORD.

3. Start the platform and load the demo data

docker compose up -d --build
docker compose exec backend python manage.py migrate
docker compose exec backend python manage.py seed_gondola_yolo
docker compose exec backend python manage.py seed_tienda
docker compose exec backend python manage.py preparar_demo --password "Demo2026!"
docker compose exec backend python manage.py preparar_plano
docker compose exec backend python manage.py simular_historial --dias 90

4. Open http://localhost:5173 and log in with the password you chose:

User	Role
jefatura	Store manager
reponedor	Restocking staff
mercaderista	External merchandiser
admin_ti	IT administrator

5. Start the vision worker (optional)

Note: the vision/ folder is not in this repository yet, so this step cannot be run for now. The rest of the platform works without it.

It needs Python 3.10+ and works without a GPU, only slower.

cd vision
pip install ultralytics opencv-python requests
export VISION_API_KEY=change-me-too   # Windows (cmd): set VISION_API_KEY=change-me-too
python scripts/yolo_worker.py --source demo.mp4 --loop --gondola G-01

Use --source 0 for a webcam.

Tests

docker compose exec -e VISION_API_KEY= backend pytest gondolas/

This runs the shelf and planogram tests. They call the vision endpoints without a device key, so the variable is left empty.

Known limitations and next steps

Issues found in a review after the last release, still to be fixed.

To fix first

☐︎ A rejected sale can still change stock. If one product in the cart has no stock, the sale is rejected, but the stock already deducted for the previous products is not restored. The view returns the error without rolling back the transaction.
☐︎ The users endpoint does not check roles. Any logged-in user can edit accounts, including their own role. It must be limited to administrators.
☐︎ Session cookies are readable from JavaScript. They need HttpOnly, and Secure when served over HTTPS.

Code and tests

☐︎ Outdated inventory tests. The 14 tests in modulo_principal still use models from the pharmacy version, so they fail on import.
☐︎ The frontend production build fails. npm run build stops on type errors, mostly in old screens. The development server is not affected.
☐︎ CI does not run on main. The workflow only covers an old feature branch.

Features

☐︎ The vision/ folder is not in the repository yet. It holds the YOLO11 worker and will be uploaded soon.
☐︎ Sales and cash register screens are not in the menu. The code and the API are in the repository, but the screens have no route.
☐︎ Lost sales use demo sales profiles. The function that builds them from point-of-sale data still filters by a field that no longer exists.

Vision model

☐︎ The dataset is small. A production model would need more videos, with different lighting, angles and times of day.
☐︎ Few examples of foreign products. Misplaced items are mostly detected by finding a known product in another product's zone.
☐︎ Only shelf G-01 uses real detections. The other 19 shelves and the alert history are simulated.

Where it comes from

The project started as an inventory and point-of-sale system for pharmacies. I later extended it to supermarkets and added the computer vision module, so some internal names still reflect its origin.

Author

Ayax Bugueño · GitHub · LinkedIn
