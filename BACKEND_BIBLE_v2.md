# Intelligent Retail Management System — Backend Bible

*Project title: Design and Implementation of an Intelligent Retail Management System with RFID-Based Inventory Monitoring and Tamper Detection.*

*This is the process and design reference for everything the backend does: the original business software (core, stock, purchasing, sales, finance, notifications) AND the layers added for the hardware, computer vision, RFID signal analysis, tamper detection and AI. Read it top to bottom once; after that use the Contents table to jump. Companion documents: the **Project Structure** document (equipment, wiring, experiments, plan) and the **Frontend Bible** (pages and UI). All three share one milestone map (Part 5) and one naming scheme.*

*Text carried over unchanged from the earlier Bible (CORE/STK tickets, git workflow, DR-001 to DR-007) is kept word for word so history stays honest. New material is marked **[NEW]**.*

---

## Contents

| Part | Title |
|---|---|
| 0 | What changed since the last Bible [NEW] |
| 1 | Orientation |
| 2 | Engineering standards |
| 3 | Architecture, layers and app ownership [NEW] |
| 4 | Git workflow |
| 5 | Milestone gates (re-baselined) [NEW] |
| 6 | Data model by app [NEW] |
| 7 | How the system works end to end [NEW] |
| 8 | Device layer, authentication and endpoints [NEW] |
| 9 | Configuration values and thresholds [NEW] |
| 10 | AI and signal-analysis layer [NEW] |
| 11 | Task registry (tickets) |
| 12 | Simulators, testing and quality gates |
| 13 | Security, privacy and data retention [NEW] |
| 14 | Environment, repo layout and operations [NEW] |
| 15 | Project tracking |
| 16 | Decision records |
| 17 | Open items, risks and things to confirm [NEW] |
| 18 | Glossary |

---

## Part 0 — What changed since the last Bible [NEW]

1. **Scope grew from "a business management system" to a system linked to hardware.** The original apps are unchanged. New apps sit beside them: `devices`, `rfid`, `vision`, `carts`, `portal`, `lab`, `ai`, `alerts`.
2. **The milestone map was re-baselined** (DR-008). M1 to M4 keep their old meaning. The old M5 (Finance) and M6 (Notifications) moved later; hardware, vision and AI milestones were inserted. Ticket numbers never change; only the milestone label on a ticket may.
3. **Hardware decisions now fixed:** a UHF reader with RSSI and phase, one antenna at the shelf zone and one at the exit portal, a cheap USB reader at checkout, a USB camera, an ESP32 that drives the portal lights and buzzer, tamper-evident tags. **Dropped:** weight check, bag bay, infrared sensors, presence terminal, till camera.
4. **Payment** goes through a payment gateway in its test environment (DR-015).
5. **Facial recognition is not used.** The camera produces anonymous track IDs (`C001`, `C002`) and events only (DR-013).
6. **Software structure stays the same** (Django REST + PostgreSQL + React). Python services for reader and camera are added outside Django and talk to it over HTTPS.

---

## Part 1 — Orientation

**Mission:** Build a business management system (inventory, purchasing, sales, finance) covering multiple locations and role separation, **linked to a tabletop hardware prototype** that identifies products with UHF RFID, analyses RSSI and phase, detects pickups with a camera, builds a virtual cart, verifies checkout, checks payment at an exit portal, and flags possible tag tampering. The software is general (any business); the demonstration is a small retail shop.

**Team:** 1 developer (you) + AI assistant (Claude, as backend/frontend/QA/DevOps helper). No meetings needed: this document and the chat history are the coordination layer.

**Working agreement:**
- You write the code; the assistant explains concepts, reviews what you write, and helps debug, not the other way around.
- Every ticket follows: **Spec → Implement → Self-check → Verify → Move to Done.**
- "Done" means verified, not "written." A ticket moves to Done on an actual check that was run and its actual result.
- When something is ambiguous, resolve it together and log it as a **Decision Record** (Part 16).
- **New rule for hardware work:** nothing is "verified" on a simulator alone. A ticket that depends on a device has two checks: one against the simulator (so you can build before the hardware arrives) and one against the real device (before the milestone gate closes).

**Priorities** (used on every ticket):
- **P0** — needed for the defence demo. Do first.
- **P1** — needed for a complete, defensible project. Do after P0.
- **P2** — nice to have. Only if time remains. Never blocks a milestone gate.

---

## Part 2 — Engineering standards

**Stack (fixed):** Django 6 + Django REST Framework · PostgreSQL · React + Chakra UI · drf-spectacular (Swagger) · Docker (Postgres) · django-filter.
**Added:** Python 3.12 services for the reader and the camera (outside Django) · scikit-learn / XGBoost / statsmodels for models (training outside Django) · OpenCV + MediaPipe/YOLO for vision · ESP32 firmware (Arduino C++ or MicroPython) for the portal.

**Per-app file layout** (every Django app uses this):
```
models.py       — data structure
serializers.py  — translates model <-> JSON
views.py        — ViewSets (list/create/update/delete), no business logic here
urls.py         — routes
admin.py        — Django admin registration
permissions.py  — who can do what (Admin / Staff / Device)
tests.py        — at least one test per model/endpoint
services.py     — cross-app boundary functions (see Part 3 ownership rule)
```
Apps with logic beyond CRUD add: `selectors.py` (read-only queries), `rules.py` (pure functions holding the decision logic, testable without a database), `tasks.py` (management commands or scheduled jobs).

**API conventions:**
- Base path: `/api/`
- Money: always `DecimalField` (Naira), never float
- Timestamps: timezone-aware, stored in UTC, serialised ISO 8601
- Every endpoint auto-documented via drf-spectacular
- Errors: DRF default format, plus a stable `code` field for the new business errors (for example `CART_ITEM_UNASSIGNED`, `PAYMENT_NOT_CONFIRMED`) so the frontend can react to them
- Device endpoints live under `/api/device/...` and use device authentication (Part 8), never user login

**Naming convention for tickets:** `<APP>-<NUMBER>`, e.g. `STK-001`, `RFD-003`, `AI-002`. Numbers are never reused, even if a ticket is cancelled or superseded; a superseded ticket is marked as such and a new number is issued.

**Layering rule [NEW]:** logic is placed in the lowest layer that can own it (Part 3). A view never contains decision logic; a `rules.py` function never touches the database.

---

## Part 3 — Architecture, layers and app ownership [NEW]

### 3.1 The layers

```
LAYER 6  Dashboard (React)                      pages, charts, alerts, carts, lab
            |  HTTPS / JSON (polling now, SSE later)
LAYER 5  API layer (DRF views, permissions)     thin: validate, call services, return
LAYER 4  Services (services.py)                 the ONLY way apps talk to each other
LAYER 3  Rules (rules.py) + AI inference        pure decision logic: matching, verdicts, scores
LAYER 2  Models + database (PostgreSQL)         truth: stock, tags, events, carts, sales
LAYER 1  Device edge                            outside Django, talks to /api/device/*
            - reader_service (Python)  -> UHF reader  -> shelf antenna, portal antenna
            - vision_service (Python)  -> USB camera -> anonymous pickup events
            - portal_controller (ESP32)-> red/green light, buzzer (polls Django)
            - checkout reader (USB, HID) -> typed into the checkout page or reader_service
```
Training of ML models happens outside this stack (Part 10) and only versioned model files are loaded by Layer 3.

### 3.2 Ownership matrix

| App | Status | Owns | Does NOT own |
|---|---|---|---|
| `core` | built | Users, roles (Admin/Staff groups), audit log, activity timeline | Business logic for other domains |
| `stock` | built (closing) | Category, Location, Product, StockItem, StockAdjustment, StockTransfer. **Adds:** tag fields on Product | Tags themselves, sales, purchases |
| `purchasing` | next | Supplier, PurchaseOrder, PurchaseOrderItem | Creating StockItems directly (calls `stock`) |
| `sales` | planned | Customer, SalesOrder, SalesOrderItem, Invoice, Payment | Stock quantity changes directly (calls `stock`); virtual carts |
| `finance` | deferred (P2) | ExpenseCategory, Expense, CustomerDebt, CashRegisterSession, CashTransaction, profit | Sales/purchase logic |
| `notifications` | planned | Notification model, low-stock/debt alerts | Device/RFID alerts (those are `alerts`) |
| `devices` [NEW] | planned | Device registry, device keys, heartbeat, zones, antennas, cameras, health | Reading data |
| `rfid` [NEW] | planned | Tag, TagEvent, TagWindow, TagRead (raw), presence per zone, movement events, tamper catalogue and tamper scoring | Product/price data (reads `stock`), carts |
| `vision` [NEW] | planned | Track, VisionEvent | Product identity (that comes from RFID) |
| `carts` [NEW] | planned | VirtualCart, CartItem, CheckoutSession, event matching | Creating sales (calls `sales`) and tag status (calls `rfid`) |
| `portal` [NEW] | planned | PortalEvent (exit passage), PortalVerdict, portal command state, overrides | Payment truth (reads `rfid` tag status) |
| `lab` [NEW] | planned | ExperimentSession, ExperimentRun, labels, feature extraction, dataset export | Model training |
| `ai` [NEW] | planned | ModelVersion registry, inference, Forecast, AnomalyFlag, StockClass | Raw data collection |
| `alerts` [NEW] | planned | Alert, AlertAction, ReviewCase, CaseEvidence | Creating the underlying events |

**Cross-app rule (unchanged, and now more important):** one app never directly edits another app's models. It calls a function in that app's `services.py`. Examples of the calls that exist in this system:

| Caller | Calls | Why |
|---|---|---|
| `carts.services.complete_checkout` | `sales.services.create_sale_from_cart` | creates the order and payment |
| `sales.services.create_sale_from_cart` | `stock.services.adjust_stock_by_delta` | reduces stock |
| `sales.services.create_sale_from_cart` | `rfid.services.mark_tags_paid` | sets tags to PAID |
| `portal.services.evaluate_exit` | `rfid.selectors.tag_statuses` | reads tag state |
| `rfid.services.record_movement` | `alerts.services.raise_alert` | flags orphan/tamper events |
| `carts.services.match_events` | `rfid.selectors.recent_movements`, `vision.selectors.recent_events` | reads both streams |
| `ai.services.*` | `alerts.services.raise_alert` | anomaly flags |

### 3.3 Where the three streams meet

```
Camera frames --> vision_service --> POST /api/device/vision/events/ --> vision.VisionEvent --\
                                                                                             >-- carts.match_events --> CartItem
UHF reader   --> reader_service --> POST /api/device/rfid/ingest/    --> rfid.TagWindow/TagEvent --/
                                                                                |
                                                                                +--> rfid.tamper score --> alerts
Cart -> CheckoutSession -> payment gateway -> sales.SalesOrder -> rfid tags PAID -> portal verdict GREEN
```
Django is the only place where camera events and tag events are combined, and the only place where "paid" is decided.

---

## Part 4 — Git Workflow

*Added once real implementation started — carried over from the same habit on FainzyFlow, where every ticket got its own branch rather than working directly on the main branch. Corrected after CORE-004: this project's default branch is `master`, not `main` — commands below use the actual branch name.*

**Per ticket:**
1. **Before starting any work**, create/switch to a branch named after the ticket: `<ticket-id-lowercase>-<short-description>`, e.g. `core-002-audit-log`, `core-004-user-crud`.
   ```bash
   git checkout -b core-00X-short-name
   ```
2. Do all of that ticket's work on this branch — every step in its checklist.
3. **Commit as soon as the ticket's work is done and verified — before switching to any other branch.** This is the step that was missed for CORE-001/CORE-002: work sat uncommitted through both tickets and only got committed later, bundled together with CORE-004 under one commit message. A branch label alone does not save anything — only `git add` + `git commit` does.
   ```bash
   git add .
   git commit -m "CORE-00X: <what it does>, verified"
   ```
4. **Only after committing and after every checklist step is actually verified** — merge back:
   ```bash
   git checkout master
   git merge core-00X-short-name
   ```
5. **Keep the branch after merging — do not run `git branch -d`.** (Decided after STK-004: branches are cheap, and keeping them around makes it trivial to find "what exactly was STK-004's isolated work" later without digging through merge commits.)

**Why this matters even solo:** it keeps `master` always in a working, demonstrable state, and gives each ticket a clean, isolated diff in git history — which matters later if you ever need to find "what exactly changed for CORE-002" specifically, rather than everything that happened to be uncommitted at the time.

---

## Part 5 — Milestone gates (re-baselined) [NEW]

*Each gate has a stated exit bar, a concrete condition that must be true before the next milestone is considered safely underway. M0 to M13 are shared by all three documents; the Frontend Bible and Project Structure list their own tasks under the same numbers. Week numbers assume the 24-week plan and are estimates.*

| Gate | Delivers | Exit bar | Weeks |
|---|---|---|---|
| **M0 — Foundations and procurement** | Clean environment (one Postgres block, correct port), repo layout, simulators skeleton, hardware ordered, tamper-tag bench protocol written | `python manage.py check` and migrations pass on a fresh database; order list sent; simulator posts a fake read and gets 401 without a key | 1–3 |
| **M1 — Core** (DONE) | Auth, Admin/Staff groups, audit log, activity timeline | An Admin can create a Staff user via API; a test model save writes an `AuditLog` row | done |
| **M2 — Stock** (closing) | Category, Location, Product, StockItem, StockAdjustment, StockTransfer, plus the tag fields on Product | All models CRUD-able via Swagger; STK-008 and STK-009 closed | 1–3 |
| **M3 — Purchasing** | Supplier, PurchaseOrder, PurchaseOrderItem, "mark as received" | Marking a PO received creates StockItems + adjustments through the `stock` service boundary | 3–5 |
| **M4 — Sales and payment** | SalesOrder, SalesOrderItem, Invoice, Payment, gateway adapter (test mode) | A sale reduces stock through `stock` services; a test-mode payment confirmed by the gateway creates a PAID order; a failed payment creates none | 4–9 |
| **M5 — Devices and RFID ingestion** | `devices` app, device auth, `rfid` app: Tag registry, ingestion, windows, presence, movement events | A simulated reader posts reads; `GET presence` shows the right tag set; registering a tag to a product works; a real reader replaces the simulator and the same test passes | 6–10 |
| **M6 — Shelf zone, vision and virtual cart** | `vision` app, event matching, `carts` app | Scripted scenarios S1–S8 (Part 12) produce the expected cart contents and "unassigned" states, on the simulator and then with the real camera and shelf antenna | 9–14 |
| **M7 — Checkout verification and exit portal** | CheckoutSession, cart-vs-counter comparison, payment completion, `portal` app, ESP32 command endpoint | A paid walk-through gives GREEN; an unpaid one gives RED + buzzer; the portal controller shows "link lost" when the server is stopped | 11–16 |
| **M8 — Tamper and signal lab** | Tamper catalogue and scoring, `lab` app, experiment capture and dataset export | Bench test of the chosen tamper tag recorded; one full labelled session exported to CSV with session IDs; tamper rule tested on scripted cases | 8–16 |
| **M9 — AI and signal models** | `ai` registry, movement/material inference, forecasting, anomaly detection, dead-stock | Each model has a stored version with metrics from session-wise validation; inference returns a result with the model version used | 14–20 |
| **M10 — Alerts, cases and notifications** | `alerts` app, ReviewCase with evidence, notifications | Every event type in Part 7.8 raises the right alert; an Admin can acknowledge, investigate, resolve and override, each audited | 13–18 |
| **M11 — Frontend complete** | Every page in the Frontend Bible | Every endpoint needed for the demo has a working UI path; Admin and Staff see different capabilities | 11–20 |
| **M12 — Integration, QA and evaluation** | Full system on the tabletop; test tables from the proposal run | Every measure in the proposal's targets table has been run and recorded, including misses | 19–23 |
| **M13 — Defence and report** | Demo script rehearsed three times; report written | Three consecutive clean demo runs | 22–24 |
| **M14 — Finance (deferred, P2)** | Expense, CashRegisterSession, profit calculations | Only after M13 unless time allows | after |

**Sequencing notes:**
- M2 must be solid before M3/M4 because both call into `stock`.
- M5 can start with the simulator **before** the reader arrives. Do not wait for hardware.
- M8 data collection runs in parallel with M6/M7 because it needs the reader but not the carts.
- M9 needs M8's data. If data collection slips, M9 falls back to public and synthetic data for forecasting, and to the best available labelled data for signal models.

---

## Part 6 — Data model by app [NEW]

*Existing models (core, stock) keep their current fields; only additions are listed. `FK` = foreign key. All models carry `created_at`; models marked (A) also carry `updated_at`. On_delete is `PROTECT` unless stated.*

### 6.1 `stock` additions (Product)

| Field | Type | Meaning |
|---|---|---|
| `is_taggable` | bool | False for loose or very cheap goods (not tracked by tag) |
| `tag_type` | choice STANDARD / ON_METAL / PACKAGING / TAMPER_LABEL / TAMPER_SEAL | Which kind of tag this product should carry |
| `min_tagged_value` | decimal | Items below this selling price are not tagged (policy) |
| `signal_notes` | text | Free note, for example "liquid, tag on cap only" |

### 6.2 `devices`

| Model | Fields | Notes |
|---|---|---|
| `Zone` | name, kind (SHELF / CHECKOUT / PORTAL), location FK | One row per physical zone |
| `Device` | name, kind (READER_SERVICE / VISION_SERVICE / PORTAL_CONTROLLER / CHECKOUT_READER), secret (write-only), is_active, last_seen, firmware/version, zone FK (nullable) | Secret never returned by the API after creation |
| `Antenna` | device FK, port_number, zone FK, label, tx_power_dbm, position_note | Port 1 = shelf, port 2 = portal in the prototype |
| `Camera` | device FK, zone FK, label | The overhead shelf camera |
| `DeviceHeartbeat` (A) | device FK, received_at, status_json | Last heartbeat per device kept; older rows pruned |

### 6.3 `rfid`

| Model | Fields | Notes |
|---|---|---|
| `Tag` (A) | epc (unique), product FK (nullable), tag_model FK, status (see 7.1), current_zone FK (nullable), stock_item FK (nullable), last_seen_at, tamper_state (OK / SUSPECT / CONFIRMED / SEAL_BROKEN), registered_by FK | One physical tag |
| `TagModel` | name, behaviour (PLAIN / DESTRUCTIVE / STATE_BIT), band_note, supports_memory_read (bool), notes | Catalogue of tag types used (including the tamper tags under test) |
| `TagEvent` | tag FK, kind (REGISTERED / ENTERED_ZONE / LEFT_ZONE / SIGNAL_SHIFT / STATUS_CHANGE / TAMPER_FLAG), zone FK, from_status, to_status, evidence_json, occurred_at | Every state change of a tag; this is the tag's history |
| `TagWindow` | tag FK, antenna FK, window_start, window_seconds, n_reads, rssi_mean, rssi_var, rssi_min, rssi_max, phase_sin_mean, phase_cos_mean, phase_circ_var | One-second summaries; the default storage for reads (DR-011) |
| `TagRead` | tag FK (or epc text if unknown), antenna FK, rssi, phase, channel_mhz, read_at, lab_run FK (nullable) | Raw read. Stored only inside lab runs or event windows, then pruned (Part 13) |
| `PresenceSnapshot` | zone FK, taken_at, epcs_json | Optional periodic snapshot used for debugging |

### 6.4 `vision`

| Model | Fields | Notes |
|---|---|---|
| `Track` | code (C001…), first_seen, last_seen, zone FK, is_active | Anonymous. Code resets each day |
| `VisionEvent` | camera FK, track FK, kind (ENTER / EXIT / PICKUP / RETURN), zone FK, confidence, occurred_at, hand_in_zone_ms | No images stored |

### 6.5 `carts`

| Model | Fields | Notes |
|---|---|---|
| `VirtualCart` (A) | track FK, status (OPEN / AT_CHECKOUT / PAID / ABANDONED / REVIEW), opened_at, closed_at | One per active track |
| `CartItem` (A) | cart FK, tag FK, state (ADDED / REMOVED / UNASSIGNED / PRESENTED / MISSING), confidence, source (MATCHED / MANUAL / COUNTER), vision_event FK (nullable), tag_event FK (nullable), unit_price_snapshot | A cart row per tag, not per product |
| `CheckoutSession` (A) | cart FK, status (STARTED / VERIFIED / CONFIRMED / PAYING / PAID / FAILED / CANCELLED), counter_epcs_json, diff_json, confirmed_by FK (staff), confirmed_at | The comparison and confirmation step |

### 6.6 `sales`

| Model | Fields | Notes |
|---|---|---|
| `Customer` | name, contact, credit_limit | Optional; walk-in sales need none |
| `SalesOrder` (A) | number, customer FK (nullable), cart FK (nullable), status, subtotal, total, created_by FK | Created by `create_sale_from_cart` or by manual sale |
| `SalesOrderItem` | order FK, product FK, stock_item FK, tag FK (nullable), quantity, unit_price, line_total | |
| `Invoice` | order FK, number, issued_at, status | |
| `Payment` (A) | order FK, method (GATEWAY / CASH / TRANSFER), amount, gateway_reference (unique), status (PENDING / CONFIRMED / FAILED), raw_response_json | Gateway adapter in test mode |

### 6.7 `portal`

| Model | Fields | Notes |
|---|---|---|
| `PortalEvent` | zone FK, started_at, ended_at, epcs_json, peak_rssi_json, verdict (GREEN / RED / REVIEW), reasons_json, tag_count | One exit passage |
| `PortalCommand` | device FK, light (OFF / GREEN / RED / AMBER), buzzer (bool), valid_until, event FK | Latest command per controller; the ESP32 reads it |
| `PortalOverride` | event FK, user FK, reason_code, note, created_at | Authorised user clears a RED event |

### 6.8 `lab`

| Model | Fields | Notes |
|---|---|---|
| `ExperimentSession` | code (E1-S03), experiment (E1…E8), operator FK, environment_notes, started_at, ended_at, reader_power_dbm, antenna FK | One sitting. **The split unit for training/testing** |
| `ExperimentRun` | session FK, label fields (below), started_at, ended_at, tag FK, n_reads, notes | One labelled capture |
| Label fields on a run | material (AIR / CARDBOARD / PLASTIC_BAG / FABRIC_BAG / BACKPACK / HAND / SHELF / LIQUID_CONTAINER / METAL_CONTAINER), container_material, liquid_type, liquid_composition, fill_level_pct, tag_position, orientation_deg, distance_cm, motion (STILL / MOVED / PICKED / RETURNED / REMOVED), tamper_action (NONE / PEELED / TORN) | Free fields allowed where the list does not fit |
| `LabFeatureRow` | run FK, window_start, features_json, label_json | Derived rows used by training |

### 6.9 `ai`

| Model | Fields | Notes |
|---|---|---|
| `ModelVersion` | name, task (MOVEMENT / MATERIAL / FORECAST / ANOMALY / STOCKCLASS), version, artifact_path, trained_at, data_hash, metrics_json, is_active | Registry |
| `InferenceLog` | model FK, input_ref, output_json, created_at | For audit of what the model said |
| `Forecast` | product FK, location FK, run_at, horizon_days, values_json, model FK, reorder_point, suggested_qty | |
| `AnomalyFlag` | target_kind, target_id, score, top_features_json, model FK, status | |
| `StockClass` | product FK, location FK, label (FAST / SLOW / DEAD), silhouette, computed_at | |

### 6.10 `alerts`

| Model | Fields | Notes |
|---|---|---|
| `Alert` (A) | kind (see 7.8), severity (INFO / WARN / HIGH), status (OPEN / ACK / INVESTIGATING / RESOLVED / OVERRIDDEN), subject_kind, subject_id, summary, evidence_json, created_at | |
| `AlertAction` | alert FK, user FK, action (ACK / INVESTIGATE / RESOLVE / OVERRIDE / COMMENT), reason_code, note | Every action is audited |
| `ReviewCase` (A) | title, status, opened_by (system), assigned_to FK (nullable), risk_score, explanation_json | Groups related alerts |
| `CaseEvidence` | case FK, alert FK (nullable), kind, ref_id, payload_json | |

### 6.11 `core` additions

| Model | Fields | Notes |
|---|---|---|
| `SystemConfig` | key (unique), value_json, description, updated_by FK | Editable thresholds (Part 9); every change audited |

---

## Part 7 — How the system works end to end [NEW]

### 7.1 Tag lifecycle (the state machine)

```
UNASSIGNED --register--> IN_STOCK --place on shelf--> ON_SHELF --pickup matched--> IN_CART
                                                         ^                           |
                                                         |--return matched-----------+
IN_CART --presented at counter--> PRESENTED --payment CONFIRMED--> PAID --exits portal--> EXITED
Any state --silent/tamper rule--> TAMPER_SUSPECT (flag, not a status replacement: see tamper_state)
Any state --manual--> DAMAGED / LOST
```
Rules:
- Only functions in `rfid/services.py` change a tag's status. Each change writes a `TagEvent`.
- Invalid jumps are rejected (for example IN_STOCK straight to PAID) except by an Admin-only correction that is audited.
- `EXITED` tags do not raise alarms when re-read (a customer returning with a purchased item).
- Products with `is_taggable=False` never get tags; they are sold normally and are outside the portal check (stated limitation).

### 7.2 Tag registration and stock

1. Admin registers a Product (price, `tag_type`).
2. Admin scans new tags (bulk registration page) and assigns each EPC to a product and a StockItem (the stock location is the shelf location). Status becomes IN_STOCK, then ON_SHELF when first seen by the shelf antenna.
3. **Quantity versus tags (DR-009):** `StockItem.quantity` remains the business number. For tagged products, the number of tags in IN_STOCK/ON_SHELF at that location should equal it. `rfid.services.reconcile(location)` compares them and raises a `STOCK_TAG_MISMATCH` alert when they differ.

### 7.3 Ingestion (reader to database)

1. `reader_service` talks to the reader and collects reads: `epc, antenna_port, rssi, phase, channel, timestamp`.
2. Every 500 ms it posts a batch to `POST /api/device/rfid/ingest/`.
3. `rfid.services.ingest_batch`:
   - authenticates the device (Part 8.1) and rejects duplicate batches (`batch_id`);
   - maps `antenna_port` to a zone;
   - groups reads into one-second `TagWindow` rows (circular statistics for phase: store mean of sin and cos, and circular variance, because phase wraps; if the reader reports phase modulo π, double the angle before averaging — confirm with the reader documentation);
   - stores raw `TagRead` only when a lab run is active or an event window is open (DR-011);
   - updates `Tag.last_seen_at` and the zone presence set;
   - calls `rules.detect_movement` and records `TagEvent`s.
4. Unknown EPCs (not registered) are kept as `Tag` rows with `status=UNASSIGNED` and no product, and shown on the Tags page for registration.

### 7.4 Presence and movement detection (`rfid/rules.py`)

- A tag is **present** in a zone if it was read in the last `ABSENT_TIMEOUT_S` seconds with `rssi_mean` above `MIN_RSSI`.
- **LEFT_ZONE:** a present tag has no reads for `ABSENT_TIMEOUT_S`.
- **ENTERED_ZONE:** an absent tag is read again.
- **SIGNAL_SHIFT:** the one-second `rssi_mean` differs from the tag's baseline (rolling median of the last `BASELINE_N` windows) by more than `RSSI_SHIFT_K` × MAD, or the circular phase shifts by more than `PHASE_SHIFT_RAD`. A stationary tag stays near its baseline.
- The movement classifier (Part 10) may add a label (MOVED / PICKED / STILL) and confidence to these events. **The rules work without the model**, so the system still runs if the model is not ready.

### 7.5 Shelf matching (`carts/rules.py::match_events`)

Inputs: recent `VisionEvent`s (PICKUP/RETURN) and recent `TagEvent`s (LEFT_ZONE/ENTERED_ZONE/SIGNAL_SHIFT) for the shelf zone. All timestamps come from the same host clock (DR-010).

Algorithm, run every time a vision or tag event arrives and again after `MATCH_WINDOW_S`:
1. For each PICKUP, collect tag LEFT/SHIFT events within `±MATCH_WINDOW_S` (default 3 s).
2. For each such group count the **candidate tracks** (tracks with a PICKUP in the same window) and **candidate tags**.
3. Decide:

| Situation | Result |
|---|---|
| 1 track, 1 or more tags | Tags added to that track's cart as ADDED with `confidence = exp(−Δt/τ)` |
| 2+ tracks, any tags | Tags added as UNASSIGNED; shown for staff to resolve; resolved at checkout |
| 1 pickup, no tag change | `ORPHAN_PICKUP` alert candidate (item without a tag, or a reader miss) |
| Tag LEFT, no pickup | `ORPHAN_TAG_EVENT` candidate (camera blind spot, or tag removed or silent: feeds tamper scoring) |
| RETURN + tag ENTERED_ZONE | Cart item REMOVED, tag back to ON_SHELF |

4. Confidence also decreases with the number of candidates: `confidence = exp(−Δt/τ) / n_candidates`. Anything below `MIN_ASSIGN_CONF` becomes UNASSIGNED instead of assigned (we never guess).
5. If the camera is offline, tag LEFT events create UNASSIGNED cart items on a single default track so the cart still works (fallback, P1).

### 7.6 Checkout (`carts/services.py`)

1. Staff (or the kiosk page) starts a `CheckoutSession` for a cart.
2. Tags are read at the counter (the checkout reader posts EPCs). The comparison:

| Cart state vs counter | Result |
|---|---|
| In cart and on counter | PRESENTED |
| On counter, not in cart | Added with `source=COUNTER` and flagged `EXTRA_AT_COUNTER` (informational) |
| In cart, not on counter | MISSING; raises `CART_ITEM_NOT_PRESENTED` (possible concealment or return not seen). Staff may mark "returned to shelf" with a reason |
| UNASSIGNED items | Staff or customer confirms which belong to this customer |

3. The page shows products and prices from the database (the reader gives only the EPC). The customer confirms.
4. `pay`: creates a `Payment(PENDING)` and starts a gateway transaction (test mode). On the gateway's confirmation (webhook or verification call), `complete_checkout` runs inside one transaction: create `SalesOrder` and items → reduce stock via `stock.services` → mark tags PAID via `rfid.services.mark_tags_paid` → close the cart. If any step fails, nothing is kept and the payment is marked for reconciliation.
5. Idempotency: the same gateway reference confirmed twice never creates two sales.

### 7.7 Exit portal (`portal/rules.py::evaluate_exit`)

1. The portal antenna reads tags continuously; the reader service sends windows to the backend like any zone.
2. A **portal event** opens when a tag in the portal zone has at least `PORTAL_MIN_READS` reads above `PORTAL_MIN_RSSI` in `PORTAL_OPEN_S`, and closes after `PORTAL_HOLD_S` with no new tags. A passing tag normally shows an RSSI rise then fall; a tag that just sits near the portal shows a flat trace, which is treated as "lingering" and is ignored after `LINGER_S` (reduces false alarms from tags left near the frame).
3. For every tag in the event, read its status (`rfid.selectors.tag_statuses`):

| Tag status | Meaning |
|---|---|
| PAID, EXITED | Fine (EXITED = already left once) |
| IN_CART, PRESENTED | Unpaid: RED |
| IN_STOCK, ON_SHELF | Unpaid item leaving without a sale: RED |
| TAMPER state SUSPECT / SEAL_BROKEN | REVIEW: AMBER, alert raised |
| UNASSIGNED (unknown tag) | REVIEW: AMBER |

4. Verdict: GREEN if all fine; RED if any unpaid; AMBER if only review cases. A `PortalCommand` is written for the ESP32: light colour, buzzer on for `BUZZER_S` seconds, valid for `COMMAND_TTL_S`.
5. After a GREEN, PAID tags move to EXITED.
6. RED creates an `EXIT_UNPAID` alert and a review case. An authorised user can **override** with a reason code (`TAG_NOT_SCANNED`, `READER_GLITCH`, `RETURNED_ITEM`, `STAFF_ITEM`, `OTHER`) and a note; the override is audited and attached to the case. The portal never blocks anyone physically.
7. **ESP32 behaviour:** poll `GET /api/device/portal/command/` every 400 ms. If no valid command is received for `LINK_LOST_S`, show a blinking light (link lost) and no buzzer. Never show GREEN unless a fresh GREEN command is in hand.

### 7.8 Alert kinds

| Kind | Raised when | Severity |
|---|---|---|
| `EXIT_UNPAID` | Portal verdict RED | HIGH |
| `EXIT_REVIEW` | Portal AMBER | WARN |
| `CART_ITEM_NOT_PRESENTED` | Cart item missing at the counter | WARN |
| `ORPHAN_PICKUP` | Pickup with no tag change | INFO |
| `ORPHAN_TAG_EVENT` | Tag left the shelf with no pickup | INFO (WARN if repeated) |
| `TAMPER_SUSPECT` | Tamper score above threshold | HIGH |
| `TAMPER_SEAL_BROKEN` | A state-bit tag reports the tamper flag | HIGH |
| `STOCK_TAG_MISMATCH` | Tag count differs from StockItem quantity | WARN |
| `STOCK_ANOMALY` | AI anomaly flag | WARN |
| `LOW_STOCK` / `DEBT_AGING` | Original notifications | INFO / WARN |
| `DEVICE_OFFLINE` | Heartbeat missing for `OFFLINE_S` | WARN |

`alerts.services.raise_alert` de-duplicates by `(kind, subject)` inside a window, attaches evidence, and groups related alerts into one `ReviewCase` (same tag or same track within `CASE_WINDOW_S`). Case risk score = weighted sum of the evidence, shown with the list of reasons (**review priority, not an accusation**).

### 7.9 Tamper detection (`rfid/rules.py::score_tamper`)

Two kinds of tamper-evident tag are in scope (the bench test in M8 decides which is used):

| Tag behaviour | What the system sees | Rule |
|---|---|---|
| `STATE_BIT` (for example a seal tag whose chip has a tamper-alarm bit) | Tag stays readable but its tamper flag changes | Needs the reader to read tag memory (confirm with the reader). Flag change → `TAMPER_SEAL_BROKEN` (HIGH). Direct evidence |
| `DESTRUCTIVE` (antenna breaks when torn) | Tag goes silent | **A silent tag alone is not proof** (DR-014). Score evidence together |

Evidence for a `DESTRUCTIVE` tag: abrupt disappearance while stationary (RSSI was steady, then no reads, without the gradual change that a lifted product shows), no matching vision pickup, an `ORPHAN_PICKUP` close in time, tag missing at the counter (`CART_ITEM_NOT_PRESENTED`), another tag reading normally at the same spot, repeated events at the same shelf position. `score = Σ weight_i × evidence_i`, thresholds in config. Above `TAMPER_SCORE_ALERT`: `TAMPER_SUSPECT` alert; Admin investigates and marks EXPLAINED or CONFIRMED. A missing reading from distance, orientation or shielding must be explainable in the case view, which lists the competing explanations.

### 7.10 Full demo flow in API terms

```
1  Admin: POST /api/stock/products/                 (product, tag_type)
2  Admin: POST /api/rfid/tags/bulk-register/        (EPCs -> product/stock item) -> IN_STOCK
3  reader_service: POST /api/device/rfid/ingest/    (shelf antenna) -> ON_SHELF
4  vision_service: POST /api/device/vision/events/  (C001 ENTER, PICKUP)
5  Django: match_events -> CartItem(ADDED, conf 0.86) -> tag IN_CART
6  Staff:  POST /api/checkout/sessions/             (cart) ; counter reads -> compare
7  Staff:  POST /api/checkout/sessions/{id}/confirm/ ; /pay/ -> gateway (test)
8  Gateway: POST /api/payments/webhook/             -> complete_checkout -> sale, stock down, tags PAID
9  reader_service: ingest (portal antenna)          -> portal event -> GREEN command
10 ESP32: GET /api/device/portal/command/           -> green light
11 (unpaid case) RED + buzzer -> Alert -> ReviewCase -> Admin override or resolve
```

---

## Part 8 — Device layer, authentication and endpoints [NEW]

### 8.1 Device authentication (DR-012)

Every request to `/api/device/*` carries:
```
X-Device-Id:   <device id>
X-Timestamp:   <unix seconds>
X-Nonce:       <random string, unique per request>
X-Signature:   hex( HMAC_SHA256( device_secret,
                    timestamp + "\n" + nonce + "\n" + METHOD + "\n" + path + "\n" + sha256(body) ) )
```
The server rejects a request if the device is inactive, the timestamp is more than `DEVICE_CLOCK_SKEW_S` (60 s) from server time, the nonce was already seen inside that window (a small table or cache), or the signature does not match. The secret is shown once when the device is created and can be rotated. In the prototype the secret is stored in the database field and never exposed by the API; production would use a secrets manager. Device endpoints are rate limited.

### 8.2 Endpoint map

*Roles: A = Admin, S = Staff, D = Device. Existing routes of `core` and `stock` are unchanged (check Swagger for the exact paths).*

| Area | Method and path | Role | Purpose |
|---|---|---|---|
| auth | login/logout/refresh (existing) | any | Sessions or tokens as already implemented |
| users | `/api/users/…` (existing) | A | User CRUD, role change |
| stock | `/api/stock/…` (existing) | A/S | Categories, products, locations, stock items, adjust, transfer |
| purchasing | `/api/purchasing/suppliers|orders/`, `…/orders/{id}/receive/` | A/S | Suppliers, POs, receive |
| sales | `/api/sales/orders|invoices|payments/` | A/S | Order records; manual (cash) sale |
| devices | `GET/POST /api/devices/`, `POST /api/devices/{id}/rotate-key/`, `GET /api/devices/health/` | A (health: A/S) | Registry and status |
| devices (edge) | `POST /api/device/heartbeat/` | D | Device alive |
| rfid | `GET /api/rfid/tags/`, `GET /api/rfid/tags/{epc}/`, `GET /api/rfid/tags/{epc}/events/` | A/S | Tag list, detail, history |
| rfid | `POST /api/rfid/tags/bulk-register/`, `PATCH /api/rfid/tags/{epc}/` | A | Register or change a tag |
| rfid | `GET /api/rfid/zones/{zone}/presence/`, `GET /api/rfid/live/` | A/S | Current tag set and latest signal values |
| rfid (edge) | `POST /api/device/rfid/ingest/` | D | Batch of reads |
| rfid (edge) | `POST /api/device/rfid/counter/` | D | Tags at the checkout reader |
| vision (edge) | `POST /api/device/vision/events/` | D | Track and pickup events |
| vision | `GET /api/vision/tracks/`, `GET /api/vision/events/` | A/S | Active tracks, recent events |
| carts | `GET /api/carts/`, `GET /api/carts/{id}/` | A/S | Live carts |
| carts | `POST /api/carts/{id}/items/{item}/resolve/` | A/S | Resolve an unassigned item (assign, remove) |
| checkout | `POST /api/checkout/sessions/`, `GET …/{id}/` | A/S | Start and view comparison |
| checkout | `POST …/{id}/confirm/`, `POST …/{id}/pay/`, `POST …/{id}/cancel/` | A/S | Confirm, pay, cancel |
| payments | `POST /api/payments/webhook/` | gateway | Gateway callback (signature verified) |
| portal | `GET /api/portal/events/`, `GET /api/portal/events/{id}/` | A/S | Exit passages and verdicts |
| portal | `POST /api/portal/events/{id}/override/` | A (or authorised S) | Clear a RED event with a reason |
| portal (edge) | `GET /api/device/portal/command/` | D | ESP32 polls the light/buzzer command |
| alerts | `GET /api/alerts/`, `GET /api/alerts/{id}/`, `POST …/{id}/ack|investigate|resolve/` | A/S | Alert handling |
| cases | `GET /api/cases/`, `GET /api/cases/{id}/`, `POST …/{id}/assign|close/` | A | Review cases |
| lab | `GET/POST /api/lab/sessions/`, `POST …/{id}/start|stop/` | A | Experiment sessions |
| lab | `POST /api/lab/sessions/{id}/runs/`, `GET …/runs/`, `GET …/readings/`, `POST …/export/` | A | Labelled runs, raw reads, CSV export |
| ai | `GET /api/ai/forecasts/`, `/anomalies/`, `/stock-classes/` | A (S: forecasts, stock classes) | Insights |
| ai | `POST /api/ai/run/`, `GET /api/ai/models/`, `POST /api/ai/models/{id}/activate/` | A | Run jobs, manage versions |
| dashboard | `GET /api/dashboard/summary/`, `GET /api/dashboard/live/` | A/S | KPIs and live feed |
| config | `GET/PATCH /api/config/` | A | Thresholds |
| audit | `GET /api/audit/`, `GET /api/activity/` | A | Audit and activity timelines |
| stream | `GET /api/stream/` (Server-Sent Events) | A/S | Live push (P1) |

### 8.3 Permissions summary

| Capability | Admin | Staff | Device |
|---|---|---|---|
| See cost prices | yes | no (DR-006) | no |
| Create or edit products, tags | yes | no | no |
| Run checkout and take payment | yes | yes | no |
| Adjust or transfer stock | yes | yes | no |
| See alerts and carts | yes | yes | no |
| Override a RED exit | yes | only if the Admin has granted `can_override` | no |
| See cases, risk scores, lab, AI insights, config, audit | yes | no (forecasts and stock classes visible) | no |
| Post readings/events | no | no | yes (own device only) |

---

## Part 9 — Configuration values and thresholds [NEW]

*Stored in `SystemConfig` and seeded by a data migration. Defaults are starting points to be tuned from experiment data; do not treat them as measured results.*

| Key | Default | Meaning |
|---|---|---|
| `ABSENT_TIMEOUT_S` | 2.0 | Seconds without a read before a tag counts as gone |
| `MIN_RSSI_DBM` | tuned per zone | Reads below this are ignored |
| `BASELINE_N` | 20 | Windows used for each tag's baseline |
| `RSSI_SHIFT_K` | 4.0 | Shift threshold in MAD units |
| `PHASE_SHIFT_RAD` | 0.8 | Circular phase change counted as a shift |
| `MATCH_WINDOW_S` | 3.0 | Vision/tag time window |
| `MATCH_TAU_S` | 1.5 | Time constant in the confidence formula |
| `MIN_ASSIGN_CONF` | 0.5 | Below this, items stay UNASSIGNED |
| `PORTAL_MIN_READS` | 3 | Reads to open a portal event |
| `PORTAL_MIN_RSSI_DBM` | tuned | Ignore weaker reads at the portal |
| `PORTAL_OPEN_S` / `PORTAL_HOLD_S` | 1.5 / 1.5 | Open and close timing |
| `LINGER_S` | 6 | A flat trace longer than this is ignored |
| `BUZZER_S` | 4 | Buzzer length on RED |
| `COMMAND_TTL_S` | 8 | Light command stays valid |
| `LINK_LOST_S` | 3 | ESP32 link-lost threshold |
| `TAMPER_SCORE_ALERT` | 0.7 | Tamper score that raises an alert |
| `CASE_WINDOW_S` | 600 | Grouping window for cases |
| `OFFLINE_S` | 30 | Heartbeat gap that raises DEVICE_OFFLINE |
| `DEVICE_CLOCK_SKEW_S` | 60 | HMAC timestamp window |
| `RAW_RETENTION_DAYS` | 7 | Raw reads outside lab runs |
| `WINDOW_RETENTION_DAYS` | 60 | TagWindow rows |

---

## Part 10 — AI and signal-analysis layer [NEW]

### 10.1 Principles
- **Models score and suggest; people decide.** No model changes stock, marks a tag paid or accuses anyone.
- **Rules first, models second.** Every model-assisted decision (movement, material, tamper) has a rule fallback so the demo works if a model fails.
- **Training is outside Django.** Training scripts live in `ml/`; Django loads a versioned file through `ai.ModelVersion` and records which version produced every output (`InferenceLog`).
- **Split by session.** Data from one `ExperimentSession` never appears in both training and testing. Also hold out one product or bag type for a final unseen test.
- **Fast first.** Build for a small product set (three to five), accept low coverage, and report the limits.

### 10.2 Models

| Task | Input | Method | Output | Metric |
|---|---|---|---|---|
| Movement (STILL / MOVED / PICKED) | Window features per tag: RSSI mean/variance/slope/min/max, circular phase mean and variance, read rate, antenna | Rules baseline; Random Forest; SVM; compare | Label + confidence | Precision, recall, F1 per class |
| Surrounding material | Same features over a 1–2 s window | Random Forest vs SVM; try adding XGBoost | Material label + confidence | Macro-F1, confusion matrix, unseen-bag test |
| Liquid / container study | Same features, labels from E8 | Statistical comparison first (effect sizes, plots), classifier only if signal is clear | Report, not a live model | Change in RSSI, phase, read rate |
| Demand forecasting | Daily sales per product/location | Moving average, Holt-Winters, gradient boosting; ROP = dL + zσ√L | Forecast, reorder point, draft quantity | MAE, WAPE; rolling-origin |
| Stock anomaly | Adjustments, transfers, tag mismatches | Median-based score + Isolation Forest | Flag with top features | Precision, recall, F1 on injected anomalies |
| Dead stock | Days since sale, turnover, value | k-means (k = 3) | FAST / SLOW / DEAD | Silhouette |

### 10.3 Feature extraction (used by `lab` and live inference — keep identical)
Window length 1 s with 50 % overlap. Features: `n_reads`, `rssi_mean`, `rssi_var`, `rssi_min`, `rssi_max`, `rssi_slope`, `phase_circ_mean`, `phase_circ_var`, `phase_delta` (change from previous window), `antenna_id`. One function, `lab/features.py::window_features`, is imported by both the exporter and the live inference service so training and live data never drift apart.

### 10.4 Training workflow (outside Django)
1. Export a dataset from `lab` (`POST /api/lab/sessions/{id}/export/` → CSV with `session_id`).
2. Notebook or script in `ml/` fits models using group-wise cross-validation by `session_id`.
3. Save the artifact and a metrics JSON; register with `POST /api/ai/models/` (or a management command).
4. Activate a version; the live service loads it once and caches it.
5. Keep the dataset hash and code commit in `ModelVersion` so results can be reproduced.

### 10.5 Data for forecasting and anomaly work
Real sales will be too few. Use (a) a public retail benchmark (M5) for method comparison, (b) a documented synthetic shop generator (`ml/synth_shop.py`: weekly seasonality, promotions, injected anomalies with labels), and (c) any prototype data. Say plainly which data each result used.

---

## Part 11 — Task registry

*Original tickets (M1 core, M2 stock, M3 purchasing) are kept word for word; new tickets follow.*

### Milestone 1 — `core`

**CORE-001 — Django auth + custom User model** (status: DONE, verified)
- Priority: P0 · Depends on: (none)
- Build: custom `User(AbstractUser)` with `created_by` (already existed pre-implementation, superseding the original `UserProfile` plan — see below); `Admin`/`Staff` groups created via data migration; `StaffCreateView` lets an Admin create a user with a chosen role, setting `is_staff` to match (Admin → True, Staff → False)
- Acceptance: an Admin user can create a user via API with a chosen role; a non-Admin is rejected
- Verification: tested via Swagger — Admin successfully created both a Staff and confirmed role assignment; a Staff user attempting the same endpoint received a real `403 Forbidden` ("You do not have permission to perform this action")
- Note: original ticket spec assumed a separate `UserProfile` model; superseded once the existing custom `User` model (already extending `AbstractUser` with `created_by`) was discovered already in place — `is_active` came free from `AbstractUser`, so no second model was needed

**CORE-002 — Audit log + Activity timeline models** (status: DONE, verified)
- Priority: P0 · Depends on: CORE-001
- Build: `AuditLog`, `ActivityEvent` models with generic FK support; manual logging via `core/services.py::log_action()` (DR-002), not automatic signals
- Acceptance: any model save can optionally write an audit row
- Verification: created a test user via `StaffCreateView`, confirmed a real `AuditLog` row with correct `actor`, `action`, `target` (resolved via generic FK), and `changes`

**CORE-003 — Password reset via email** (status: not started, stub)
- Priority: P2 · Depends on: CORE-001
- Build: password-reset request endpoint (email-triggered token) + confirm endpoint; not yet designed in detail
- Acceptance: TBD when picked up
- Verification: TBD when picked up

**CORE-004 — Full CRUD for user management** (status: DONE, verified, merged to master)
- Priority: P1 · Depends on: CORE-001, CORE-002
- Build: `GenericViewSet` + `ListModelMixin`/`RetrieveModelMixin`/`UpdateModelMixin`/`DestroyModelMixin` for `User` (deliberately not `ModelViewSet`, to keep `create` structurally absent — create stays on its own dedicated CORE-001 endpoint, `/users/create/`, per DR-004); `destroy` overridden to deactivate, not hard-delete; separate `POST /users/{id}/role/` action for role reassignment, which also flips `is_staff` to match; all actions Admin-only; `log_action()` called from `perform_update`/`destroy`/`change_role`; `@extend_schema` added to `change_role` to fix a drf-spectacular bug where Swagger showed the wrong (UserSerializer) fields for that action instead of `UserRoleUpdateSerializer`'s
- Acceptance: Admin can list/retrieve/update/deactivate any user and reassign their role; deactivating never hard-deletes; non-Admin rejected on every action
- Verification: all five actions (list, retrieve, update, deactivate, role-change) confirmed working via real Swagger responses as Admin; all five confirmed returning 403 as an active Staff user; AuditLog rows confirmed for update/deactivate/role-change with correct before/after values in `changes`

### Milestone 2 — `stocks` (in progress — M2 substantially complete, STK-008 wrapping up)

**STK-001 — Category + Location models** (status: DONE, verified, merged)
- Build: `Category` (self-referential `parent`, `on_delete=SET_NULL` — see DR-005); `Location` (`location_type`: WAREHOUSE/RETAIL)
- Verification: created via Swagger, confirmed in admin and API

**STK-002 — Product model** (status: DONE, verified, merged)
- Build: `sku` (unique, manual), `standard_cost_price`, `standard_selling_price` (renamed from the original `cost_price`/`seling_price` typo)
- Verification: confirmed via Swagger create/list

**STK-003 — StockItem model (batch tracking)** (status: DONE, verified, merged — design later revised by STK-008, see DR-007)
- Build: `product`, `location` (both `PROTECT`), `quantity`, `unit_cost_price`, `unit_selling_price`
- Acceptance: two StockItems of the same Product can hold different quantities and different costs
- Verification: confirmed independent StockItems via API

**STK-004 — StockAdjustment model + `adjust_stock`/`adjust_stock_by_delta` services** (status: DONE, verified, merged)
- Build: `StockAdjustment` (FK to StockItem, `PROTECT`; `quantity_before`/`quantity_after`, required `reason`); `stock/services.py::adjust_stock()` and `adjust_stock_by_delta()`, both using `select_for_update()` inside `transaction.atomic()`
- Bugs found and fixed during build (see Part 9 for the underlying reasoning): a race condition from reading `quantity` before acquiring the lock — fixed by moving the read to after `select_for_update()`; code duplication between the two functions — resolved by making `adjust_stock_by_delta()` the one real implementation and `adjust_stock()` a thin wrapper that computes a delta and delegates
- Verification: adjustment via API confirmed to create a correct `StockAdjustment` row and update `StockItem.quantity` correctly; behavior re-confirmed after the fix

**STK-005 — StockTransfer model + `transfer_stock` service** (status: DONE, verified, merged)
- Build: `StockTransfer` (`source_stock_item`/`destination_location` `PROTECT`, `transported_by_staff` XOR `transported_by_external_name` enforced via a `CheckConstraint`, `adjustment_out`/`adjustment_in` linking to the two `StockAdjustment` rows a transfer produces); `stock/services.py::transfer_stock()`
- Bugs found and fixed during build: the same before-lock race reappeared one level up (pre-computing the new quantity before delegating to the now-fixed `adjust_stock()`) — fixed by having `transfer_stock()` call `adjust_stock_by_delta()` directly instead of pre-computing; six edge cases identified and fixed one at a time — zero/negative quantity rejected, same source/destination location rejected, `transported_by_staff` must be `is_active`, whitespace-only external name normalized to `None`, no separate third audit-log entry needed (the two per-StockItem entries suffice), and a same-two-locations-opposite-direction deadlock fixed by locking both StockItems in sorted-PK order before touching either
- Verification: all eight resulting test cases (baseline adjust, normal transfer, six rejections) run and confirmed individually via real API calls

**STK-006 — Admin registration for all stocks models** (status: DONE, verified, merged)
- Verification: all six models confirmed visible/editable in `/admin/`

**STK-007 — Serializers + ViewSets + URLs for stocks app** (status: DONE, verified, merged — later extended by STK-008)
- Build: `GenericViewSet` + selective mixins per model (full `ModelViewSet` for Category/Product/Location; List/Retrieve/Create only for StockItem, with `adjust`/`transfer` as custom `@action`s calling into `stock/services.py` rather than direct model writes; List/Retrieve only for StockAdjustment/StockTransfer, since those are audit records, not directly editable); `@extend_schema` added to `adjust`/`transfer` so Swagger reflects their actual request/response serializers instead of the ViewSet's default
- Bugs found and fixed: deleting a Product/Location/Category referenced by real stock raised a raw `500` (`ProtectedError`) — fixed by overriding `destroy()` on the three affected ViewSets to catch it and return a clean `400`; `Category.parent` was originally `CASCADE`, silently deleting all subcategories when a parent was deleted — changed to `SET_NULL` (DR-005) once caught via direct testing
- Verification: all endpoints confirmed reachable and correct via Swagger; delete-protection and orphaning behavior re-confirmed after the fixes

**STK-008 — Pricing visibility, search/filtering, and stock-creation merge policy** (status: IN PROGRESS)
- Priority: P0 · Depends on: STK-007
- Build so far: `unit_cost_price` removed entirely from `StockItemSerializer`'s exposed fields (not role-gated — nobody sees it via the stock-item endpoints); `ProductRestrictedSerializer` added and dispatched via `get_serializer_class()` for non-Admin users, excluding `standard_cost_price`/`standard_selling_price` (DR-006); `SearchFilter`/`DjangoFilterBackend` wired globally, with `search_fields` added to Category/Product/Location and `filterset_fields = ['product', 'location']` on StockItem; `stock/services.py::create_or_merge_stock_item()` added — restocking an existing `(product, location)` pair merges into the existing `StockItem` (adds quantity, overwrites price if it changed) instead of always creating a new batch row (DR-007)
- Known open items before this ticket can close:
  - Confirm `unit_cost_price` exclusion and the nested `Category.subcategories` field are actually saved in the live serializer file (last direct test still showed `unit_cost_price` in a create response — needs a fresh check)
  - Remove the now-dead `from core.services import log_action` import and the redundant `serializer_class = ProductSerializer` line left over in `stock/views.py` from before `get_serializer_class()` was added
  - Decide whether `.distinct()` is actually the right fix for the suspected Category search duplication, or whether the duplication is happening somewhere `.distinct()` can't reach (e.g. inside the nested `subcategories` field rather than the top-level queryset) — not yet root-caused
  - **Known gap, not yet fixed:** `create_or_merge_stock_item()`'s `select_for_update()` only locks a row that already exists — two concurrent first-time restocks of the same `(product, location)` can both see no existing row and both create one, producing the exact duplicate the merge policy was meant to prevent. Needs a `UniqueConstraint` on `(product, location)` (with `IntegrityError` caught and retried as a merge) or an equivalent lock taken before the existence check.
- Acceptance (once closed): Staff never see cost price anywhere in the stock API; restocking the same product+location never creates a duplicate `StockItem`; Category/Product/Location are searchable and StockItem is filterable by product/location

**STK-009 — `items_per_pack` field on StockItem** (status: not started, scoped but not built)
- Priority: P1 · Depends on: STK-008
- Context: some products are stocked and moved by the pack/bag (e.g. a bag of 250 belts vs. a bag of 200 belts of the same product), and `quantity` alone doesn't capture that — a business needs both "20 units of A24P" and "250 belts per unit" to know true item-level stock
- Build: add `items_per_pack` to `StockItem`; extend `create_or_merge_stock_item()`'s equality check (currently comparing cost/selling price) to also compare `items_per_pack` — a restock with a different pack size should create a new StockItem, the same way a price change does, since merging two different pack sizes would corrupt `quantity * items_per_pack` math
- Acceptance: TBD when picked up
- Verification: TBD when picked up

### Milestone 3 — `purchasing` (not started)

**PUR-001 — Supplier model**
- Priority: P1 · Depends on: (none)
- Build: name, contact_person, address (no email/phone)

**PUR-002 — PurchaseOrder + PurchaseOrderItem models**
- Priority: P0 · Depends on: PUR-001, STK-003
- Build: per design doc, source_type, is_paid, is_received flags

**PUR-003 — "Mark as received" service function**
- Priority: P0 · Depends on: PUR-002
- Build: a function in `purchasing/services.py` that creates StockItems + StockAdjustments in `stocks` when a PO is marked received. This is the cross-app boundary example: `purchasing` calls a `stocks` function, doesn't touch `stocks` models directly.

*(The original note that sales, finance and notifications "follow the same pattern" is replaced by the registry below. Milestone labels follow the re-baselined map in Part 5.)*

**Ticket format below (compact):** `ID — Title` (Priority · Milestone · Depends on) → **Build / Accept / Verify**. "Verify (sim)" = against the simulator; "Verify (real)" = against the real device before the milestone gate closes.

### M0 — Foundations and procurement

**OPS-001 — Clean environment and settings** (P0 · M0 · none)
- Build: single `DATABASES` block pointing at PostgreSQL (remove any leftover SQLite block); `.env.example` listing every variable (Part 14); `docker-compose.yml` for Postgres on a port not used by other projects; confirm which container belongs to this project.
- Accept: fresh clone + `docker compose up -d` + `migrate` + `createsuperuser` + `runserver` works, and Swagger opens.
- Verify: run on a fresh database; run `python manage.py check`.

**OPS-002 — Repo layout and tools skeleton** (P0 · M0 · OPS-001)
- Build: folders `backend/`, `services/reader_service/`, `services/vision_service/`, `firmware/portal_esp32/`, `ml/`, `tools/` (simulators), `docs/`; a README per folder.
- Accept: layout matches Part 14.3.

**OPS-003 — Hardware order list and tamper-tag bench protocol** (P0 · M0 · none)
- Build: order list from the Project Structure document; bench protocol (peel test, read before/after, record RSSI, phase, ID, tamper flag) in `docs/`.
- Accept: reader model chosen only after the supplier confirms **RSSI and phase output, antenna ports, frequency band, tag-memory read support and a usable SDK/protocol document** in writing.

**CORE-005 — SystemConfig model and seed values** (P0 · M0 · CORE-002)
- Build: `SystemConfig` (key, value_json, description, updated_by); data migration seeding Part 9; `config_value(key)` helper with caching; every change calls `log_action`.
- Accept: Admin can read/patch values; Staff gets 403; change creates an AuditLog row.

**SIM-001 — Simulators** (P0 · M0 · OPS-002)
- Build: `tools/sim_reader.py` (posts reads for N tags with configurable RSSI/phase patterns: still, lifted, removed, passing portal), `tools/sim_vision.py` (posts ENTER/PICKUP/RETURN), `tools/sim_portal.py` (polls the command endpoint and prints the colour); all use the real HMAC signing code.
- Accept: each tool can replay a JSON scenario file deterministically.

### M2 additions — `stock`

**STK-010 — Tag fields on Product** (P0 · M2 · STK-008)
- Build: `is_taggable`, `tag_type`, `min_tagged_value`, `signal_notes` on `Product`; serializers (Admin edits; Staff reads); migration.
- Accept: a Staff user can see tag fields but not cost price; products below `min_tagged_value` flagged as untagged by policy.

### M3 additions — `purchasing`

**PUR-004 — Serializers, ViewSets, URLs, permissions, tests for purchasing** (P0 · M3 · PUR-003)
- Accept: Staff cannot see cost price; receiving a PO twice never double-creates stock.

### M4 — `sales` and payment

**SAL-001 — Customer model** (P2 · M4 · none) — optional for walk-in sales.
**SAL-002 — SalesOrder, SalesOrderItem, Invoice models** (P0 · M4 · STK-008)
- Build: models per Part 6.6; `SalesOrderItem` references the `StockItem` and optional `Tag`.
**SAL-003 — `create_sale` service (manual sale)** (P0 · M4 · SAL-002)
- Build: `sales/services.py::create_sale()` inside one transaction; reduces stock through `stock.services.adjust_stock_by_delta`; rejects overselling.
- Verify: sale reduces stock; two concurrent sales of the last unit cannot both succeed.
**SAL-004 — Payment model and gateway adapter (test mode)** (P0 · M4 · SAL-002)
- Build: `PaymentGateway` interface with a `PaystackTestGateway` (or Flutterwave test) implementation and a `FakeGateway` for tests; `Payment` rows with unique `gateway_reference`.
- Accept: a test transaction can be initialised and verified.
**SAL-005 — Webhook and idempotency** (P0 · M4 · SAL-004)
- Build: `POST /api/payments/webhook/`: verify the gateway signature, look the transaction up again with the gateway, create the sale once.
- Verify: scenarios P1–P4 (Part 12).
**SAL-006 — Sales API, permissions, tests** (P0 · M4 · SAL-003)
**SAL-007 — `create_sale_from_cart` service** (P0 · M7 · SAL-003, CRT-001) — see M7.

### M5 — `devices` and `rfid`

**DEV-001 — Zone, Device, Antenna, Camera models** (P0 · M5 · CORE-001)
**DEV-002 — Device authentication** (P0 · M5 · DEV-001)
- Build: HMAC + timestamp + nonce (Part 8.1) as a DRF authentication class; replay cache; per-device rate limit; key rotation endpoint.
- Verify (sim): valid request 200; wrong signature 401; old timestamp 401; reused nonce 401; inactive device 403. (Maps to the proposal's "replay protection 100 % rejected" target.)
**DEV-003 — Heartbeat, health view, offline alert** (P1 · M5 · DEV-002)
**RFD-001 — Tag, TagModel, TagEvent models** (P0 · M5 · STK-010)
**RFD-002 — Tag registration (single and bulk) and listing API** (P0 · M5 · RFD-001)
- Accept: registering an EPC twice returns a clear error; unknown EPCs appear as UNASSIGNED.
**RFD-003 — `ingest_batch` service, TagWindow, retention rule** (P0 · M5 · RFD-001, DEV-002)
- Build: batch idempotency by `batch_id`; one-second windows with circular phase statistics; raw reads only in lab runs or event windows.
**RFD-004 — Presence and movement rules** (P0 · M5 · RFD-003)
- Build: `rules.py` functions (`present_set`, `detect_movement`) as pure functions with unit tests on recorded sample data.
- Verify (sim): lifted tag → LEFT or SHIFT; replaced tag → ENTERED; stationary tag → no event over 10 minutes.
**RFD-005 — Tag lifecycle service and reconcile** (P0 · M5 · RFD-004)
- Build: `transition(tag, to_status, reason)` rejecting invalid jumps; `reconcile(location)` comparing tag counts to `StockItem.quantity`.
**RFD-006 — `reader_service` for the real reader** (P0 · M5 · DEV-002)
- Build: a Python process that connects to the chosen reader through its SDK or protocol, extracts `epc, antenna, rssi, phase, channel, time`, batches and posts with retries; handles reader disconnects; logs raw reads to a local file for backup.
- Verify (real): same scenario file as the simulator passes with a real tag on the shelf antenna.
**RFD-007 — Retention job** (P1 · M5 · RFD-003) — management command pruning raw reads and windows per Part 9.

### M6 — `vision` and virtual cart

**VIS-001 — Track and VisionEvent models + ingest endpoint** (P0 · M6 · DEV-002)
**VIS-002 — `vision_service`** (P0 · M6 · VIS-001)
- Build: camera capture, person detection and tracking with anonymous IDs, hand/pickup detection in a configured shelf zone, event posting; **no frames saved**; zone polygon in a config file; calibration tool that overlays the zone on the live image.
- Accept: events appear for a person reaching in and withdrawing a hand holding an item; the same person keeps one ID while in view.
- Note: start with a pretrained person detector + hand landmarks (no training needed). Fine-tuning a small custom detector for "hand holding item" is P1 and only if the pretrained route is not accurate enough (see Project Structure, computer-vision section).
**CRT-001 — VirtualCart and CartItem models** (P0 · M6 · RFD-001, VIS-001)
**CRT-002 — `match_events` rules + unit tests** (P0 · M6 · RFD-004, VIS-001)
- Build: Part 7.5 as a pure function; all of scenarios S1–S8 as unit tests with no database.
- Accept: every scenario yields the exact expected cart/alert result.
**CRT-003 — Cart APIs and manual resolution** (P0 · M6 · CRT-001)
**CRT-004 — Camera-offline fallback** (P1 · M6 · CRT-002)
**VIS-003 — Zone calibration and clock check tool** (P1 · M6 · VIS-002) — verifies camera and reader events line up in time on the same host.

### M7 — Checkout and exit portal

**CRT-005 — CheckoutSession, counter ingest, comparison** (P0 · M7 · CRT-001, RFD-002)
- Build: Part 7.6 table; the counter reader posts EPCs to `/api/device/rfid/counter/` (or the page accepts keyboard-wedge input).
**CRT-006 — `complete_checkout` transaction** (P0 · M7 · SAL-005, CRT-005)
- Build: single transaction calling `sales.create_sale_from_cart`, `stock` adjustments and `rfid.mark_tags_paid`; safe to call twice.
- Verify: if stock reduction fails, no tag becomes PAID and no sale exists.
**PRT-001 — PortalEvent, PortalCommand, PortalOverride models** (P0 · M7 · RFD-001)
**PRT-002 — `evaluate_exit` rules** (P0 · M7 · RFD-004, RFD-005)
- Build: Part 7.7; pure function with tests X1–X6.
**PRT-003 — Command endpoint and ESP32 firmware** (P0 · M7 · PRT-001, DEV-002)
- Build: `/api/device/portal/command/` returns `{light, buzzer, valid_until}`; firmware polls every 400 ms, drives red/green LEDs through transistors or a relay board and the buzzer, shows link-lost blink, never shows GREEN without a fresh command.
- Verify (sim): `sim_portal.py` shows correct colour; (real): LEDs and buzzer match the verdict in 10 trials.
**PRT-004 — Override action** (P0 · M7 · PRT-002) — reason codes, audit, attach to case.
**PRT-005 — Portal tuning** (P1 · M7 · PRT-003) — tune `PORTAL_MIN_RSSI`, `LINGER_S`, antenna angle using logged data from the real frame.
**SAL-007 — `create_sale_from_cart`** (P0 · M7 · SAL-003, CRT-001) — builds `SalesOrderItem`s from cart tags (one line per product with quantity and tag references).

### M8 — Tamper and signal lab

**TMP-001 — Tamper tag catalogue and bench-test records** (P0 · M8 · RFD-001)
- Build: `TagModel` rows for each tag type tested; a bench-test form/record (tag, surface, before/after readings, visible evidence).
- Accept: the bench test is done on at least 10 tags before TMP-002 thresholds are chosen.
**TMP-002 — `score_tamper` rules** (P0 · M8 · TMP-001, CRT-002)
- Build: Part 7.9; evidence weights stored in config; the case view lists competing explanations.
- Verify: scripted cases T1–T4 (Part 12).
**TMP-003 — State-bit tamper reading** (P2 · M8 · TMP-001) — only if the chosen reader can read the tag's tamper flag.
**LAB-001 — Experiment models** (P0 · M8 · RFD-003)
**LAB-002 — Capture mode** (P0 · M8 · LAB-001)
- Build: starting a run stores raw reads with the run's labels; the capture page (Frontend) shows a live trace; run metadata required before start.
**LAB-003 — Feature extraction and dataset export** (P0 · M8 · LAB-002)
- Build: `lab/features.py::window_features`; CSV export with `session_id`, features, labels; dataset hash.
- Accept: the exporter and the live inference service import the same feature function.
**LAB-004 — Experiment plans E1–E8 as data** (P1 · M8 · LAB-001) — the checklists in the Project Structure document stored as session templates.

### M9 — AI and signal models

**AI-001 — ModelVersion registry and inference service** (P0 · M9 · LAB-003)
- Build: registry, activation, cached loading, `InferenceLog`; inference callable from `rfid.rules` with a rule fallback.
**AI-002 — Movement and material models** (P0 · M9 · AI-001)
- Build: training scripts in `ml/` with group-wise cross-validation; stored metrics.
- Accept: confusion matrix and per-class F1 on held-out sessions are saved with the version.
**AI-003 — Demand forecasting** (P1 · M9 · SAL-003) — baselines vs Holt-Winters vs gradient boosting; reorder point and draft quantity.
**AI-004 — Stock anomaly detection** (P1 · M9 · STK-004) — median-based score and Isolation Forest; flags with top features; evaluated on injected anomalies.
**AI-005 — Dead-stock classes** (P1 · M9 · SAL-003) — k-means k = 3.
**AI-006 — Synthetic shop generator and benchmark loader** (P1 · M9 · none)
**AI-007 — `run_ai_jobs` command** (P1 · M9 · AI-003..005)

### M10 — Alerts, cases and notifications

**ALT-001 — Alert and AlertAction models, `raise_alert`** (P0 · M10 · CORE-002)
- Build: de-duplication window, evidence payload, severity; every action calls `log_action`.
**ALT-002 — ReviewCase grouping and risk explanation** (P0 · M10 · ALT-001)
**ALT-003 — Alert and case APIs** (P0 · M10 · ALT-001) — acknowledge, investigate, resolve, assign.
**ALT-004 — Wire every alert kind in Part 7.8** (P0 · M10 · ALT-001, PRT-002, TMP-002, RFD-005) — one test per kind.
**NTF-001 — Notification model and low-stock alerts** (P1 · M10 · STK-004)
**NTF-002 — Debt aging alerts** (P2 · M10 · M14 finance)

### M11 — Dashboard data and live updates

**DSH-001 — Dashboard summary and live feed endpoints** (P0 · M11 · ALT-001, CRT-001)
**STR-001 — Server-Sent Events stream** (P1 · M11 · DSH-001) — upgrade from polling (DR-018).
**API-001 — OpenAPI freeze, CORS and error codes** (P0 · M11 · all APIs) — the Frontend Bible builds against this contract.

### M12 — Integration, QA and evaluation

**QA-001 — Scenario suite** (P0 · M12) — S1–S8, X1–X6, T1–T4, P1–P4 run as automated tests against the simulators.
**QA-002 — Evaluation scripts** (P0 · M12) — scripts that run and record the proposal's measures: portal 50 + 50 walk-throughs, scripted pickup association, tamper removals, replay test; results saved as CSV for the report.
**QA-003 — Security checks** (P1 · M12) — permission matrix test (Part 8.3), device auth tests, no cost price in any Staff response.
**QA-004 — Soak test** (P1 · M12) — reader simulator at full rate for one hour; database size and response time recorded.

### M13 — Defence

**OPS-004 — One-command demo bundle** (P0 · M13) — `docker compose up` starts Postgres, backend, frontend; separate commands start `reader_service`, `vision_service`.
**OPS-005 — Demo seed and reset** (P0 · M13) — management command to load products, tags, users and to reset carts, events and tag states between runs.
**OPS-006 — Offline demo fallback** (P1 · M13) — recorded reader/vision sessions replayed through the simulators if hardware fails on the day.

### M14 — Finance (deferred)

**FIN-001..FIN-00x** (P2) — expense, cash register, debt, profit as in the original plan; only after M13 unless time allows.


---

## Part 12 — Simulators, testing and quality gates

Given solo + AI-assisted development, there are no enterprise coverage targets, but the principle stays: **every model that touches money, quantity, tag status or an alert gets at least one test**, and **every decision rule is a pure function with scenario tests**.

**General rules (unchanged and extended):**
- Every model: at least one test confirming it saves correctly
- Every state-changing action (PO received, sale completed, stock transfer, tag transition, checkout): a test confirming the side effects happen
- Every admin-only endpoint: a test confirming a Staff user gets rejected
- Every cross-app service function: a test confirming it fails safely on bad input (double receive, double payment confirmation, invalid tag transition)
- Every device endpoint: tests for missing key, wrong signature, old timestamp, reused nonce
- Staff responses never contain cost price (DR-006)

**Scenario tables (pure-function tests, run with no database and then end to end on the simulators):**

| ID | Scenario | Expected |
|---|---|---|
| S1 | One track, one pickup, one tag leaves within 3 s | Tag IN_CART, confidence above `MIN_ASSIGN_CONF` |
| S2 | Pickup then return | Cart item REMOVED, tag ON_SHELF |
| S3 | One pickup, two tags leave | Both tags added to that track's cart |
| S4 | Two tracks pick up in the same window, one tag leaves | Item UNASSIGNED |
| S5 | Tag leaves, no pickup | `ORPHAN_TAG_EVENT`, no cart item |
| S6 | Pickup, no tag change | `ORPHAN_PICKUP` |
| S7 | Camera offline, tag leaves | Fallback cart item UNASSIGNED (P1) |
| S8 | Item in cart, not presented at counter | `CART_ITEM_NOT_PRESENTED` |
| X1 | Walk-through, all tags PAID | GREEN, tags EXITED |
| X2 | One unpaid tag among paid | RED, buzzer, `EXIT_UNPAID` |
| X3 | Shelf tag (IN_STOCK) walks out | RED |
| X4 | Tag with TAMPER_SUSPECT | AMBER, `EXIT_REVIEW` |
| X5 | Tag lingers near the frame | Ignored after `LINGER_S` |
| X6 | Server stopped | ESP32 shows link-lost, never GREEN |
| T1 | Abrupt silence, no pickup, orphan pickup nearby | Score above threshold, `TAMPER_SUSPECT` |
| T2 | Normal pickup (gradual change, matched) | No alert |
| T3 | Silence explained by moving out of range (RSSI fell gradually) | No alert, listed as an explanation |
| T4 | State-bit tag reports broken seal | `TAMPER_SEAL_BROKEN` |
| P1 | Gateway confirms payment | One sale, stock down, tags PAID |
| P2 | Gateway reports failure | No sale, cart returns to AT_CHECKOUT |
| P3 | Same confirmation received twice | Still one sale |
| P4 | Webhook with a bad signature | Rejected, nothing created |

**Simulators (SIM-001):** they use the real signing code, so they also test device authentication. Each takes a scenario file, for example:
```json
{"name":"S1","steps":[
 {"t":0.0,"vision":{"track":"C001","kind":"ENTER"}},
 {"t":1.0,"reader":{"antenna":1,"epc":"E2000001","rssi":-52,"phase":1.2,"repeat":10}},
 {"t":3.0,"vision":{"track":"C001","kind":"PICKUP"}},
 {"t":3.4,"reader":{"antenna":1,"epc":"E2000001","stop":true}}]}
```
**Recorded sessions:** `reader_service` and `vision_service` can write what they send to a JSONL file and replay it later, so a good demo run can be reproduced or used as the offline fallback (OPS-006).

---

## Part 13 — Security, privacy and data retention [NEW]

- **Devices:** per-device secret, HMAC, timestamp, nonce, rate limits (Part 8.1). A device can only write its own kind of data.
- **Users:** username login (DR-003); Admin-provisioned accounts; role checked on every endpoint; cost price excluded at the serializer level (DR-006).
- **Transport:** HTTPS for anything beyond the local demo; secrets in `.env`, never in git.
- **Camera privacy:** no facial recognition, no video or images stored, anonymous track IDs that reset daily, events only (DR-013). The shelf zone is posted with a sign. The design follows the principles of Nigeria's data protection law (purpose, minimisation, retention); confirm the exact wording with the university before any pilot outside the lab.
- **Retention:** see Part 9 (`RAW_RETENTION_DAYS`, `WINDOW_RETENTION_DAYS`); lab-run raw data is kept for the project.
- **Alerts are not accusations:** wording in the API and UI says "review", "possible", "evidence"; cases show competing explanations.
- **Audit:** every override, alert action, config change, tag correction and payment state change calls `log_action`.
- **Payments:** test mode only during development and defence; no card data ever stored; only the gateway reference and status.

---

## Part 14 — Environment, repo layout and operations [NEW]

### 14.1 Environment variables (`.env.example`)
```
DJANGO_SECRET_KEY=...            DEBUG=1
DB_NAME=retail  DB_USER=retail  DB_PASSWORD=...  DB_HOST=localhost  DB_PORT=5433
ALLOWED_HOSTS=localhost,127.0.0.1
CORS_ALLOWED_ORIGINS=http://localhost:5173
PAYMENT_GATEWAY=paystack_test    PAYSTACK_SECRET_KEY=sk_test_...
DEVICE_CLOCK_SKEW_S=60
MODEL_DIR=./ml/artifacts
```
(Keep the Postgres port different from any other project's container; confirm in OPS-001.)

### 14.2 Ports used on the demo laptop
Backend 8000 · Frontend dev server 5173 · Postgres 5433 · reader (network or USB) per vendor · `reader_service` and `vision_service` have no inbound ports (they only call out).

### 14.3 Repo layout
```
retail/
  backend/          Django project (core, stock, purchasing, sales, devices, rfid, vision,
                    carts, portal, lab, ai, alerts, notifications)
  frontend/         React app (see Frontend Bible)
  services/
    reader_service/ talks to the UHF reader, posts to /api/device/rfid/...
    vision_service/ camera, detection, posts to /api/device/vision/...
  firmware/
    portal_esp32/   lights and buzzer, polls the command endpoint
  ml/               notebooks, train scripts, synth_shop.py, artifacts/
  tools/            sim_reader.py, sim_vision.py, sim_portal.py, scenario JSON files
  docs/             this Bible, Project Structure, Frontend Bible, bench-test records
  docker-compose.yml
```

### 14.4 Everyday commands
```
docker compose up -d                          # Postgres
python manage.py migrate && python manage.py seed_demo
python manage.py runserver
python tools/sim_reader.py tools/scenarios/s1.json
python services/reader_service/main.py        # real reader
python services/vision_service/main.py        # real camera
python manage.py run_ai_jobs                  # forecasts, anomalies, classes
python manage.py prune_reads                  # retention
python manage.py test
```

### 14.5 Troubleshooting guide
| Symptom | Likely cause | First check |
|---|---|---|
| Tags never appear | Wrong antenna-to-zone mapping, or reader not posting | Devices page heartbeat; reader_service log |
| Cart items always UNASSIGNED | Clocks differ, or window too short | Run VIS-003; raise `MATCH_WINDOW_S` |
| Tags flicker in/out | `ABSENT_TIMEOUT_S` too small or tag at the edge of the read zone | Look at TagWindow `n_reads` |
| Portal alarms with nobody passing | Tags near the frame, power too high | `LINGER_S`, `PORTAL_MIN_RSSI`, reader power |
| ESP32 stays in link-lost | Wrong URL, device key, or clock skew | Serial log; `DEVICE_CLOCK_SKEW_S` |
| Payment stuck PENDING | Webhook not reachable from the internet | Use the gateway's verify call as a fallback |

---

## Part 15 — Project tracking

**Board (3 columns):** `TODO` → `IN PROGRESS` → `DONE`, with a fourth column `WAITING ON HARDWARE` for tickets blocked only by delivery.

**State tracker file (`tracker/state.md`):** a flat, append-only markdown table updated each session:
```
| Ticket | Status | Milestone | Last touched | Note |
|---|---|---|---|---|
| STK-008 | IN PROGRESS | M2 | 2026-11-11 | merge race fix pending |
| OPS-003 | TODO | M0 | | reader model not chosen |
```
**Daily log format:**
```
## 2026-11-12
Shipped: ...
In progress: ...
Blocked: waiting on reader delivery (RFD-006)
Decisions: DR-0xx
```
**Weekly check against the 24-week plan:** at each weekend compare the milestone table in Part 5 with what is actually Done. If a P0 milestone is more than one week late, move P1 items out before moving the defence date.

---

## Part 16 — Decision records

*(DR-001 to DR-007 carried over unchanged. DR-008 onwards are new.)*

## DR-001: Supplier and Customer stay as separate models
Date: 2026-08-02
Context: Same real-world contact can buy from us and sell to us.
Decision: Keep Supplier and Customer as separate models, no merge.
Reason: credit_limit only makes sense for Customer; avoids awkward shared-type flags.
```

```
## DR-002: Audit logging is manual, not automatic
Date: 2026-09-05
Context: AuditLog/ActivityEvent (CORE-002) need a logging trigger — either Django
signals firing on every save, or explicit log_action() calls placed inside service
functions.
Decision: Manual — log_action() called explicitly inside the specific service
functions that perform audit-worthy actions.
Reason: signals don't have natural access to the requesting user or a clean diff of
what changed, and would require thread-local middleware workarounds to get either.
Manual calls sit inside functions that already have both. It also keeps the audit
log meaningful (deliberate, business-relevant entries) rather than noisy (every
field touch on every save). The tradeoff — forgetting to add a call in a new
service function — is treated as a process risk, addressed by verification
discipline (Part 1), not an architectural one.
```

```
## DR-003: core.User uses AbstractUser + username login, not AbstractBaseUser + email login
Date: 2026-09-05
Context: A custom user model was needed either way; AbstractBaseUser + PermissionsMixin
with email as USERNAME_FIELD was considered as an alternative to the already-built
AbstractUser subclass with username-based login.
Decision: Keep AbstractUser + username login, as already built and migrated.
Reason: this system is an internal, Admin-provisioned staff tool (no public
self-registration, per the earlier decision restricting account creation to
Admins), not a public consumer product — username-based login is the standard,
unremarkable choice for that category. Switching to email-login now would mean
reworking the model, migration, and login flow for a benefit (email as primary
identifier) this product doesn't clearly need yet. Revisit only if a concrete
future requirement forces email-based login.
```

---

```
## DR-004: User create stays a separate endpoint, not folded into UserViewSet
Date: 2026-09-06
Context: CORE-004 needed list/retrieve/update/deactivate/role-change for User.
ModelViewSet would bundle all five CRUD actions including create, conflicting
with CORE-001's already-built-and-verified StaffCreateView (different serializer,
different validation, password handling, group assignment).
Decision: Use GenericViewSet + only the four needed mixins (no CreateModelMixin),
so `create` doesn't exist as an action on UserViewSet at all. StaffCreateView
stays at its own URL, /api/users/create/, untouched.
Reason: avoids reopening and re-verifying an already-closed, working ticket
(CORE-001) purely for URL-shape tidiness. The alternative (overriding
get_serializer_class() to dispatch StaffCreateSerializer for the create action,
unifying everything under one /api/users/ resource) was considered and is not
wrong, just deferred — a real option for a future ticket if the two-URL
inconsistency ever becomes a genuine problem, not just a cosmetic one.
```

```
## DR-005: Category.parent uses SET_NULL, not CASCADE
Date: 2026-09-15
Context: Deleting a parent Category was found (via direct testing, not anticipated
in advance) to silently delete every subcategory beneath it, since the original
field used on_delete=CASCADE.
Decision: Changed to on_delete=SET_NULL — deleting a parent orphans its
subcategories (they become top-level) instead of deleting them.
Reason: a subcategory represents real classification work already done on real
products; losing it silently because an unrelated parent was deleted is a data-loss
bug, not intended behavior. Orphaning is recoverable (re-assign a new parent);
deletion is not.
```

```
## DR-006: Cost price is excluded from the API entirely, not just hidden in the frontend
Date: 2026-09-20
Context: Staff should not see how much stock costs the business, only what it
sells for. The first instinct was to keep cost_price in every API response and
simply not render it in the Staff-facing frontend.
Decision: Exclude standard_cost_price/standard_selling_price from the
Staff-facing serializer (ProductRestrictedSerializer) and unit_cost_price from
StockItemSerializer entirely, at the API layer — not just the frontend.
Reason: a field present in the API response is visible to anyone who opens
devtools or calls the endpoint directly, regardless of what the frontend chooses
to render. Hiding in the frontend only protects against accidental viewing, not
deliberate inspection — for data considered sensitive enough to restrict by role,
that's not sufficient.
```

```
## DR-007: StockItem creation uses "last-price-wins" merge, not pure batch tracking
Date: 2026-09-24
Context: STK-003 originally modeled StockItem as an immutable batch (each
delivery its own row, preserving its own cost, to make true per-batch "actual
profit" calculable later in finance). In practice this meant restocking the same
product at the same location kept creating new rows rather than adding to
existing stock, which didn't match how the business actually wants to see
"how much do we have of X at this location" — as one number, not a growing list
of batches to add up.
Decision: create_or_merge_stock_item() merges a restock into the existing
StockItem for that (product, location) pair when one exists — adding to its
quantity, and overwriting unit_cost_price/unit_selling_price if the new delivery's
price differs from the existing record's.
Reason: matches how the business actually thinks about stock levels, and is
simpler to build and query than true batch tracking.
Tradeoff (accepted, not yet resolved downstream): this destroys per-batch cost
history. If a StockItem is restocked at a new price, the old price is gone — there
is no record of "20 units bought at ₦500, then 30 more at ₦550," only "50 units
currently priced at ₦550." finance's planned actual-profit calculation (Part 10:
profit using the price actually charged on a specific sale) will need to use the
StockItem price at time of sale rather than a true batch-cost trail. This is a
known, accepted simplification, not an oversight — revisit if a future
requirement needs true batch-level costing.
```


---

## DR-008: The milestone map is re-baselined (M0 to M14), shared by all three documents

- **Context:** The project grew hardware, vision, signal analysis and AI layers. The old map (M1 Core … M11 Deploy) had no place for them.
- **Decision:** One map, M0 to M14 (Part 5). M1 to M4 keep their meaning; Finance moves to M14 (deferred); Notifications folds into M10 with Alerts; Frontend is M11.
- **Why:** The Project Structure and Frontend Bible must point at the same gates, or progress cannot be compared.
- **Consequence:** Ticket numbers are unchanged; only milestone labels moved.

## DR-009: Tag-level tracking coexists with quantity-level stock

- **Context:** `StockItem.quantity` counts units. RFID tracks each physical unit.
- **Decision:** `StockItem.quantity` stays the business number. Tagged products also have `Tag` rows; `reconcile()` compares the two and raises `STOCK_TAG_MISMATCH`.
- **Why:** Untagged and loose goods still need quantity stock, and the original stock design must not be rewritten.
- **Consequence:** A sale of a tagged product reduces quantity **and** moves tags to PAID, inside one transaction.

## DR-010: One host clock for all event timestamps

- **Context:** Camera events and tag events are matched by time.
- **Decision:** `reader_service`, `vision_service` and Django run on the same laptop in the prototype; timestamps come from that host's clock. The ESP32 never timestamps events.
- **Why:** Avoids clock-offset errors in the matching window.
- **Consequence:** If services are later split across machines, a clock-sync step (NTP) and an offset estimate become required.

## DR-011: Raw reads are stored only in lab runs or event windows; otherwise one-second windows

- **Context:** A reader can produce hundreds of reads per second.
- **Decision:** Default storage is `TagWindow` (one-second summaries). Raw `TagRead` rows are written only during an active lab run or around an event, then pruned.
- **Why:** Keeps the database small while preserving full detail where research needs it.
- **Consequence:** Anything that needs raw reads later must be captured in a lab run or event window at the time.

## DR-012: Device authentication uses HMAC with timestamp and nonce

- **Decision:** Per-device secret; signature over timestamp, nonce, method, path and body hash; 60-second window; replay cache; rate limiting (Part 8.1).
- **Why:** Devices cannot hold user logins, and recorded requests must not be replayable.
- **Consequence:** The secret is shown once at creation; rotation is an Admin action.

## DR-013: The camera sends events only, never images, and no face recognition

- **Decision:** `vision_service` processes frames in memory and posts anonymous events (track code, kind, zone, time, confidence). Track codes reset daily.
- **Why:** Privacy and a simpler legal position; the project needs "who acted" only in the sense of "which anonymous person".
- **Consequence:** Debugging cannot rely on stored footage; use the calibration overlay and recorded event files instead.

## DR-014: A missing tag reading is not proof of tampering

- **Decision:** Tamper is a scored case with listed evidence and competing explanations; a human marks it EXPLAINED or CONFIRMED. Direct evidence exists only for tags that report a tamper flag.
- **Why:** Distance, orientation, shielding and interference also cause missing reads.
- **Consequence:** Alert text says "possible"; no automatic action is ever taken on a tamper score.

## DR-015: Payment goes through a gateway adapter in test mode; a sale exists only after confirmation

- **Context:** The brief says payment is not simulated, but real money is not appropriate for a university defence.
- **Decision:** A `PaymentGateway` interface with a test-mode implementation (Paystack or Flutterwave test environment) and a fake gateway for unit tests. The sale is created only after the gateway confirms; the confirmation is re-verified with the gateway and is idempotent on `gateway_reference`.
- **Why:** Demonstrates real integration without moving real funds.
- **Consequence:** The defence needs internet access, or the fake gateway as an offline fallback (OPS-006).
- **To confirm with the project owner:** whether "not simulated" meant live payments.

## DR-016: Model training happens outside Django

- **Decision:** `ml/` holds training code; Django loads versioned artifacts and logs which version answered. Every model-assisted decision has a rule-based fallback.
- **Why:** Keeps the web process light and the demo working if a model is missing.

## DR-017: The exit portal never blocks, and the ESP32 only shows what the server commands

- **Decision:** The portal shows GREEN/RED/AMBER lights and a buzzer. The ESP32 polls a command endpoint, never decides a verdict itself, shows a link-lost pattern when commands stop, and shows GREEN only on a fresh GREEN command.
- **Why:** Logic lives in one place; a dead network must not look like "all paid".

## DR-018: Live pages poll first; Server-Sent Events come later

- **Decision:** The frontend polls live endpoints every 1 to 2 seconds (P0). SSE (`/api/stream/`) is a P1 upgrade. WebSockets and Redis are not used.
- **Why:** Polling is simple, reliable and enough for a tabletop demo; fewer moving parts at the defence.

## DR-019: Weight check, bag bay, infrared sensors, presence terminal and till camera are out of scope

- **Decision:** Removed from the design. A load-cell shelf is an optional extra (P2) and does not appear in the data model.
- **Why:** Scope control; the walk-through reader, shelf camera and tamper tags carry the project.
- **Consequence:** The limitation that untagged items are not detected is stated plainly in the report.

---

## Part 17 — Open items, risks and things to confirm [NEW]

**To confirm with the supplier before ordering the reader (written answer):**
1. Does it output **RSSI and phase angle** for each tag read, and in what units (radians, degrees, raw counts, modulo π)?
2. How many **antenna ports**, and can a reading be attributed to a port?
3. Which **frequency band and region** is the unit set for, and does it match the tags and local rules (confirm Nigeria's allowance with the regulator)?
4. Can it **read tag memory** (needed only for the state-bit tamper flag)?
5. Does it have a documented **SDK or serial/network protocol** usable from Python?
6. What is the maximum **read rate** and adjustable **transmit power**?

**Technical risks:**
| Risk | Effect | Mitigation |
|---|---|---|
| Reader lacks phase | Material/movement models rely on RSSI only | Report the limitation; add read rate and antenna diversity features |
| Cheap tamper tag does not behave as advertised | Tamper subsystem weak | Bench test early (M8 first week); fall back to the scoring approach |
| Shelf and portal tags cross-read on a small table | False alarms | Low power, antenna angle and shielding material between zones, `PORTAL_MIN_RSSI`, `LINGER_S` |
| Matching fails with real camera | Cart unreliable | One person at a time; calibrate zone; fallback cart (CRT-004) |
| Payment gateway unavailable at defence | Checkout blocked | Fake gateway fallback (OPS-006) |
| Data collection slips | Models under-trained | Fixed experiment list; small product set; report limits |
| Scope too large | Late project | P0/P1/P2 discipline (Part 1); Finance and extras stay deferred |

**Carried over from earlier work:**
- STK-008 closure: UniqueConstraint on (product, location) with IntegrityError retry for the first-creation merge race; remove the unused `log_action` import and the redundant `serializer_class` in `stock/views.py`; decide whether Category search needs `.distinct()`.
- STK-009: `items_per_pack` on Product (pack vs unit selling).
- Naming: the code app is `stock` (some older text says `stocks`).

---

## Part 18 — Glossary

| Term | Meaning |
|---|---|
| **EPC** | The unique ID a UHF tag sends. Identifies the tag, not the price. |
| **UHF RFID** | Tags and readers that talk by radio at roughly 860–960 MHz; no line of sight needed |
| **RSSI** | Received Signal Strength Indicator: how strong the tag's reply is at the reader |
| **Phase angle** | The phase of the tag's reply relative to the reader's signal; changes with distance, orientation and surroundings; wraps around |
| **Circular statistics** | Averages/variances that respect wrap-around (use sin and cos of the angle) |
| **Antenna port** | Connector on the reader for one antenna; this project uses one at the shelf and one at the portal |
| **Zone** | A physical reading area: shelf, checkout, portal |
| **TagWindow** | A one-second summary of reads for one tag on one antenna |
| **Track** | An anonymous person ID from the camera (C001, C002); not a face identity |
| **Virtual cart** | The list of tags associated with a track, built from matched events |
| **UNASSIGNED** | A cart item the system refuses to guess an owner for |
| **Portal event** | One passage of tagged items through the exit frame |
| **Verdict** | GREEN (all paid), RED (unpaid), AMBER (review) |
| **Override** | An authorised user clears a RED event with a reason; always audited |
| **Tamper-evident tag** | A tag built so removal leaves evidence: it either breaks (silent) or reports a changed flag |
| **Review case** | Grouped alerts with evidence and a risk score for a human to review |
| **Session (lab)** | One experiment sitting; the unit for splitting training and test data |
| **P0 / P1 / P2** | Priority: demo-critical / needed for a complete project / optional |
| **M0 … M14** | Milestone gates shared by all three documents |
| **DR** | Decision Record |
| **ROP** | Reorder point = dL + zσ√L |

