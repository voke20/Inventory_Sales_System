**FINAL-YEAR PROJECT | DOCUMENT 3 OF 3**

# Frontend Bible: Pages, Layers and Build Guide for the Retail Management Dashboard

What every page shows and does, how the frontend is layered, and the step-by-step build plan in M0 to M14 and P0 to P2 

![Wireframe: Dashboard](images/fb.pdf-0001-03.png)

_Companion documents: the Backend Bible (API, rules, data) and the Project Structure (hardware, experiments, plan). The frontend is built against the API contract frozen in ticket API-001. Pictures are wireframes: they show layout and content, not final styling. Sample names, numbers and tags are invented for illustration._ 

## 1. Final goal of the software

The dashboard is where the shop owner and staff see and control everything the hardware and the backend know. It must let a person, without reading a log: (1) manage products, tags, stock and purchases; (2) take a customer through checkout; (3) watch the shelf and the exit portal live; (4) review alerts and tamper cases with the evidence and decide; (5) run and review signal experiments; (6) read forecasts and anomalies; (7) see the health of every device and the audit trail. 

### 1.1 Design principles

- **Evidence, not accusation.** Alerts say "review", "possible", "evidence". Cases always show competing explanations next to the risk score. 

- **Honest states.** Every page has a loading, empty, error and offline state. If a device is offline the page says so instead of showing stale data as live. 

- **One screen, one job.** Each page answers one question: what is on the shelf, what is in this cart, is this passage paid. 

- **Role-aware.** Admin and Staff see different capabilities; the page hides what a role cannot use, but the server is what enforces it. 

- **Never show cost price to Staff.** The API does not send it (DR-006); the UI must not invent it. 

- **Calm live data.** Live pages poll every 1 to 2 seconds and flash changes gently; no page auto-refreshes while a form is being edited. 

## 2. Layers, stack and structure

|**Layer**|**What it holds**|**Rule**|
|---|---|---|
|5 Pages|one route per page (F0 to F13)|compose components; no fetch calls inside JSX|
|4 Feature components|CartTable, TagStatusChip, SignalChart, VerdictBanner, EvidenceList, DeviceCard|receive data through props|
|3 Hooks and state|useLivePoll, useAuth, usePermissions, useAlerts, useCart|all polling and caching lives here|
|2 API client|one module per backend area, typed functions, token refresh, error mapper|the only place that knows URLs and the error format|
|1 Design system|Chakra theme, colours, chips, tables, forms, layout shell|no business logic|

### 2.1 Stack and conventions

- React with Chakra UI; routing with React Router; a small data-fetching layer (React Query or plain hooks); charts with a light library (Recharts or similar). 

- Money is shown in naira from decimal strings sent by the API; never use floating-point arithmetic on money in the UI. 

- Timestamps arrive in UTC ISO 8601 and are shown in the shop time zone. 

- Business errors carry a stable code; the UI maps each code to a human message (table in section 5). 

- Device endpoints (/api/device/...) are never called from the browser. 

### 2.2 Folder layout

```
frontend/src/
```

```
  api/        client.js  auth.js  stock.js  rfid.js  carts.js  checkout.js  portal.js
              alerts.js  lab.js  ai.js  devices.js  dashboard.js  errors.js
  hooks/      useAuth.js  useLivePoll.js  usePermissions.js
  components/ layout/  chips/  tables/  charts/  forms/  evidence/
  pages/      Login  Dashboard  Products  Tags  Stock  Checkout  ShelfMonitor
              ExitPortal  Alerts  SignalLab  AIInsights  Purchasing  Devices  UsersAudit
              CustomerScreen
  theme/      colors.js  chips.js  index.js
  routes.jsx  guards.jsx
```

### 2.3 Status colours (the same everywhere)

|**Meaning**|**Colour**|**Examples**|
|---|---|---|
|Good / paid / online|green|PAID, GREEN, OK, online|
|**Meaning**|**Colour**|**Examples**|
|---|---|---|
|In progress / info|blue|IN_STOCK, NEW, ORDERED, SEEN|
|Active / on shelf|teal|ON_SHELF, RFID|
|Needs a look|amber|AMBER, SUSPECT, UNASSIGNED, TAG +1, PENDING|
|Problem|red|RED, unpaid, LOW, offline|
|In cart / seal|orange|IN_CART, RFID + seal|
|Finished / neutral|grey|EXITED, CLEARED, DRAFT|

## 3. Sitemap and access

|**Page**|**Route**|**Admin**|**Staff**|**Milestone**|
|---|---|---|---|---|
|F0 Login|/login|yes|yes|M1|
|F1 Dashboard|/|yes|yes (no scores)|M11|
|F2 Products|/products|edit|view (no cost)|M2|
|F3 Tags|/tags|register, correct|view|M5|
|F4 Stock|/stock|yes|yes|M2|
|F5 Checkout / sales|/checkout|yes|yes|M7|
|F6 Shelf monitor|/shelf|yes|yes|M6|
|F7 Exit portal|/portal|yes, override|view; override only if granted|M7|
|F8 Alerts and cases|/alerts|yes, cases|alerts only|M10|
|F9 Signal lab|/lab|yes|no|M8|
|F10 AI insights|/ai|all|forecasts and stock classes|M9|
|F11 Purchasing|/purchasing|yes|view, receive|M3|
|F12 Devices and settings|/devices|yes|health only|M5|
|F13 Users and audit|/users|yes|no|M1|
|F14 Customer screen|/customer|kiosk|kiosk|M7 (P1)|

The navigation bar shows only the pages a role may open. Opening a forbidden route shows a clear "not allowed" page, never a blank screen. 
## 4. Page-by-page specification

Each page lists what it provides, what a user can do, the API it uses, its special states, who may open it, and when it is built. Page numbers F0 to F14 are used in the plan in section 6. 

### F0 Login

![](images/fb.pdf-0004-03.png)

_Wireframe: Login_ 

**Purpose.** Sign in with a username and password. The role decides what the rest of the app shows.

#### What it shows

- Username and password fields; a sign-in button; the app name and three short value lines 

#### What a user can do

- Sign in; show an error for wrong credentials; keep the session and refresh the token 

|**API used**|**Special states**|**Roles**|**Built in**|
|---|---|---|---|
|auth login/refresh (existing)|Wrong password message; locked or disabled account message; offline|any|M1 (P0)|
||message|||
### F1 Dashboard

![](images/fb.pdf-0005-01.png)

_Wireframe: Dashboard_ 

**Purpose.** Give the owner the state of the shop in ten seconds. 

#### What it shows

- Four KPIs: sales today, low-stock items, open alerts, stock-versus-tag gaps 

- Sales versus forecast chart for 14 days with a forecast band 

- Live now: shelf tag count, open carts, last portal verdict, tracked people 

- Recent alerts; device health tiles; link to the shelf monitor 

#### What a user can do

- Click a KPI or alert to open the related page 

- Refresh button; the live card polls every 2 s 

|**API used**|**Special states**|**Roles**|**Built in**|
|---|---|---|---|
|GET /api/dashboard/summary/|Cards show a skeleton while loading;|A and S (Staff|M11 (P0)|
|GET /api/dashboard/live/|"device offline" turns the tile red|sees no AI scores)||
### F2 Products

![](images/fb.pdf-0006-01.png)

_Wireframe: Products_ 

**Purpose.** Create and edit products, set how each is identified, and start tag registration.

#### What it shows

- Table: name, SKU, price, tag mode chip (RFID, RFID + seal, Barcode), quantity 

- Detail panel: name, SKU, price, tag mode (RFID tag, tamper-evident, no tag), items per pack 

- Counts: units versus tags in the system 

#### What a user can do

- New product; edit; save; open "Register tags" (goes to F3 with the product selected) 

|**API used**|**Special states**|**Roles**|**Built in**|
|---|---|---|---|
|/api/stock/ products and categories|Empty list invites "New product";|A edit; S view|M2 (P0)|
|tag fields on Product (STK-010)|validation errors under each field; cost price field appears only for Admin|||
### F3 Tags and registration

![](images/fb.pdf-0007-01.png)

_Wireframe: Tags and registration_ 

**Purpose.** Register UHF tags to products, see every tag and its status, and reconcile tags against quantity stock. 

#### What it shows

- Register panel: product, batch size, live list of tags read by the counter reader with RSSI and NEW / TAKEN status 

- Tag list: EPC (end), product, status chip, tamper flag 

- Reconcile card: mismatches between quantity and tag counts 

#### What a user can do

- Start scan; assign selected new tags to the product; mark a tag DAMAGED or LOST with a reason; open a mismatch 

|**API used**|**Special states**|**Roles**|**Built in**|
|---|---|---|---|
|POST /api/rfid/tags/bulk-register/|Counter reader offline: "reader offline"|A register; S|M5 (P0)|
|GET /api/rfid/tags/|and the scan button disabled; TAKEN tags|view||
|PATCH /api/rfid/tags/{epc}/|are not assigned twice|||
|GET /api/rfid/tags/{epc}/events/||||
### F4 Stock

![](images/fb.pdf-0008-01.png)

_Wireframe: Stock_ 

**Purpose.** Show quantity by product and location, with a tag check beside it, and let users adjust or transfer.

#### What it shows

- Filters: location, category, search 

- Table: product, SKU, location, quantity, tag count, check chip (OK, LOW, TAG +1, TAG -1) 

- Buttons: Receive stock, Adjust, Transfer, Reconcile tags 

#### What a user can do

- Adjust (with reason); transfer between locations; receive stock; open reconcile 

|**API used**|**Special states**|**Roles**|**Built in**|
|---|---|---|---|
|/api/stock/ (existing)|Adjustments need a reason; a failed|A and S|M2 (P0)|
|reconcile action|double action shows the code from the server|||
### F5 Checkout and sales

![](images/fb.pdf-0009-01.png)

_Wireframe: Checkout and sales_ 

**Purpose.** Take one customer from virtual cart to paid sale and show every difference on the way. 

#### What it shows

- Virtual cart for a tracked person: item, tag, match confidence or UNASSIGNED, price 

- Counter reader panel: presented versus in cart; missing item named 

- Total, customer confirmation state, pay button (test mode), payment status chip 

#### What a user can do

- Assign an UNASSIGNED item or remove an item; start checkout; confirm; pay; cancel 

|**API used**|**Special states**|**Roles**|**Built in**|
|---|---|---|---|
|GET /api/carts/ and /{id}/|PAYMENT_NOT_CONFIRMED and|A and S|M7 (P0)|
|POST /api/carts/{id}/items/{item}/resolve/ POST /api/checkout/sessions/ and confirm / pay / cancel|CART_ITEM_UNASSIGNED have their own banners; the pay button is disabled until nothing is UNASSIGNED and the customer confirmed|||
### F6 Shelf monitor (live)

![](images/fb.pdf-0010-01.png)

_Wireframe: Shelf monitor (live)_ 

**Purpose.** Show the shelf zone as the system sees it, with events and signal evidence. 

#### What it shows

- Camera-view map of the shelf with tag slots (present or gone) and the tracked person box 

- Event timeline: pickups, returns, tag LEFT or ARRIVED, match confidence, orphans 

- Selected-tag signal chart (RSSI and phase) with the moment of the event marked 

#### What a user can do

- Select a tag or event; pause the live view; open the related cart 

|**API used** |**Special states** |**Roles** |**Built in** |
|---|---|---|---|
|GET /api/rfid/live/ |Camera or reader offline banner; live |A and S |M6 (P0) |
|GET /api/rfid/zones/shelf/presence/|view marks data older than 5 s as stale|||
|GET /api/vision/tracks/ and /events/||||
### F7 Exit portal (live)

![](images/fb.pdf-0011-01.png)

_Wireframe: Exit portal (live)_ 

**Purpose.** Show what the portal is saying right now and each passage with its reason. 

#### What it shows

- Large verdict banner GREEN, RED or AMBER with the time and buzzer state 

- Tags in the frame with product and status 

- Recent passages: time, tag count, verdict, reason, action 

#### What a user can do

- Open the alert; clear a RED passage with a reason (Admin or a Staff member granted override); add a note 

|**API used** |**Special states** |**Roles** |**Built in** |
|---|---|---|---|
|GET /api/portal/events/ and /{id}/ |Portal controller offline shown clearly; |A override; S |M7 (P0) |
|POST /api/portal/events/{id}/override/|override requires a reason and is audited|view||
### F8 Alerts and review cases

![](images/fb.pdf-0012-01.png)

_Wireframe: Alerts and review cases_ 

**Purpose.** Let a person work through alerts and see the evidence and the competing explanations for a tamper case. 

#### What it shows

- Alert list with severity, kind, time and state (OPEN, SEEN, CLEARED) 

- Case detail: risk bar, evidence list, other explanations 

- Actions: Explained, Confirm, Note, Assign 

#### What a user can do

- Acknowledge, investigate, resolve; mark a case explained or confirmed; assign to a user 

|**API used**|**Special states**|**Roles**|**Built in**|
|---|---|---|---|
|/api/alerts/ and ack / investigate / resolve|A note field is required to close; the page|A cases; S alerts|M10 (P0)|
|/api/cases/ and assign / close|repeats "a missing signal is not proof"|||
### F9 Signal lab

![](images/fb.pdf-0013-01.png)

_Wireframe: Signal lab_ 

**Purpose.** Run labelled experiments and see how the models perform on unseen sessions. 

#### What it shows

- New run form: session, material, orientation, distance, antenna 

- Live RSSI and phase charts during a run 

- Runs table; model results card (precision, recall, F1, model version); export button 

#### What a user can do

- Start and stop a run; save labels; export a session to CSV; activate a model version 

|**API used**|**Special states** **Roles**|**Built in**|
|---|---|---|
|/api/lab/sessions/ and runs / readings /|Warns if a session is marked both train A|M8 (P0)|
|export|and test; export disabled while a run is||
|GET /api/ai/models/ and activate|open||
### F10 AI insights

![](images/fb.pdf-0014-01.png)

_Wireframe: AI insights_ 

**Purpose.** Show forecasts, reorder advice, anomalies and dead-stock classes. 

#### What it shows

- Demand forecast chart with band and reorder line 

- Reorder suggestions: stock, reorder point, action 

- Anomaly list with reason; dead-stock classes; model versions in use 

#### What a user can do

- Choose a product; mark an anomaly reviewed; run jobs now (Admin) 

|**API used**|**Special states**|**Roles**|**Built in**|
|---|---|---|---|
|GET /api/ai/forecasts/ /anomalies/|"Not enough history" empty state for new|A all; S forecasts|M9 (P1)|
|/stock-classes/|products; every result shows its model|and classes||
|POST /api/ai/run/|version|||
### F11 Purchasing

![](images/fb.pdf-0015-01.png)

_Wireframe: Purchasing_ 

**Purpose.** Create and receive purchase orders. 

#### What it shows

- Purchase orders table: number, supplier, status, total 

- Order detail with lines and a Receive button 

- Note that receiving creates stock and lists tags to register 

#### What a user can do

- New order; edit a draft; receive an order (once) 

|**API used**|**Special states**|**Roles**|**Built in**|
|---|---|---|---|
|/api/purchasing/suppliers, orders,|Receive is disabled after one use and the|A full; S view and|M3 (P1)|
|orders/{id}/receive/|server blocks a double receive|receive||
### F12 Devices and settings

![](images/fb.pdf-0016-01.png)

_Wireframe: Devices and settings_ 

**Purpose.** Show device health and let an Admin tune thresholds and run calibration. 

#### What it shows

- Device cards: UHF reader, camera, portal ESP32, checkout reader; online state and last heartbeat 

- Thresholds table (MATCH_WINDOW_S, MIN_ASSIGN_CONF, ABSENT_TIMEOUT_S, LINGER_S, PORTAL_MIN_RSSI) 

- Actions: calibrate shelf zone, test lights and buzzer, rotate device key 

#### What a user can do

- Edit a threshold (audited); run calibration; rotate a key (secret shown once) 

|**API used** |**Special states** |**Roles** |**Built in** |
|---|---|---|---|
|GET /api/devices/health/|An offline device is red with how long it|A; S health only|M5 (P0)|
|POST /api/devices/{id}/rotate-key/ GET/PATCH /api/config/|has been silent|||
### F13 Users and audit

![](images/fb.pdf-0017-01.png)

_Wireframe: Users and audit_ 

**Purpose.** Manage users and read the audit log. 

#### What it shows

- Audit log: time, actor, action, detail 

- Role matrix 

- Users list and create (Admin) 

#### What a user can do

- Create or disable a user; change a role; filter the log 

|**API used**|**Special states**|**Roles**|**Built in**|
|---|---|---|---|
|/api/users/ (existing)|Filters by actor and action; the log is|A|M1 (P0)|
|GET /api/audit/ and /api/activity/|read-only|||
### F14 Customer screen (kiosk)

![](images/fb.pdf-0018-01.png)

_Wireframe: Customer screen (kiosk)_ 

**Purpose.** A simple full-screen page the customer sees at checkout: the basket, the total and one decision.

#### What it shows

- Large item list and total 

- Two buttons: Not right and Confirm and pay 

- A line saying payment is in test mode 

#### What a user can do

- Confirm (starts payment) or reject (returns to the cashier) 

|**API used**|**Special states**|**Roles**|**Built in**|
|---|---|---|---|
|POST /api/checkout/sessions/{id}/confirm/|If the session expires the screen returns|kiosk session|M7 (P1)|
|and pay/|to a welcome state|||
## 5. Live data, errors and states

### 5.1 What polls and how often

|**Page**|**Endpoint**|**Interval**|**Stops when**|
|---|---|---|---|
|Dashboard live card|/api/dashboard/live/|2 s|tab hidden|
|Shelf monitor|/api/rfid/live/ and /api/vision/events/|1 s|tab hidden or paused|
|Checkout|/api/checkout/sessions/{id}/|1 s|session closed|
|Exit portal|/api/portal/events/|1 s|tab hidden|
|Alerts|/api/alerts/|5 s|tab hidden|
|Devices|/api/devices/health/|5 s|tab hidden|
|Signal lab run|/api/lab/... readings|1 s|run stopped|

Polling is the P0 approach (DR-018). The Server-Sent Events stream (/api/stream/) replaces it later (STR-001, P1) by changing the live hook only; pages do not change. 

### 5.2 Error codes the UI must understand

|**Code**|**Message shown**|**Where**|
|---|---|---|
|CART_ITEM_UNASSIGNED|Some items have no owner yet. Assign or remove them.|Checkout|
|PAYMENT_NOT_CONFIRMED|The gateway has not confirmed this payment.|Checkout|
|CART_ITEM_NOT_PRESENTED|An item in the cart was not put on the counter.|Checkout|
|INVALID_TAG_TRANSITION|That tag cannot move to this state.|Tags|
|DUPLICATE_RECEIVE|This order was already received.|Purchasing|
|FORBIDDEN|You do not have permission for this.|any|
|DEVICE_OFFLINE|This device is not reporting.|Devices, live pages|

Check Swagger (API-001) for the final code list and update this table when it changes. 

### 5.3 Every page has five states

- Loading (skeletons, not spinners over old data) 

- Empty (a message and the next action) 

- Error (what failed and a retry) 

- Offline or stale (a banner, data greyed after 5 s) 

- Forbidden (a clear page, not a blank one) 

## 6. Step-by-step build plan (M0 to M14)

Frontend tickets use the prefix FE. Milestone numbers are the same as in the other two documents. Build against the simulators and the Swagger contract; never wait for hardware to start a page. 

### M0 Setup

|**Ticket**|**Step**|**Priority**|
|---|---|---|
|FE-001|Create the Vite React app, install Chakra, Router and the data layer; set the folder layout|P0|
|FE-002|Theme, colour tokens, status chip component, layout shell (sidebar, header)|P0|
|FE-003|API client with base URL, token handling and error mapper; read the Swagger file|P0|

**Exit bar:** app runs; a chip and the layout shell render; the API client calls the health endpoint. 

### M1 Core

|**Ticket**|**Step**|**Priority**|
|---|---|---|
|FE-010|Login page F0 and the auth hook; token refresh; logout|P0|
|FE-011|Route guards and the permissions hook; "not allowed" page|P0|
|FE-012|Users and audit page F13|P0|

**Exit bar:** an Admin and a Staff user see different menus; the audit log shows a login. 
### M2 Stock

|**Ticket**|**Step**|**Priority**|
|---|---|---|
|FE-020|Products page F2 with the tag mode control (saves tag fields)|P0|
|FE-021|Stock page F4: filters, table, adjust and transfer forms|P0|
|FE-022|Reusable table, form and confirm-dialog components|P0|

**Exit bar:** Staff never sees a cost field; adjusting stock updates the table. 

### M3 Purchasing

|**Ticket**|**Step**|**Priority**|
|---|---|---|
|FE-030|Purchasing page F11: list, detail, new order, receive|P1|

**Exit bar:** receiving an order once works; a second attempt shows the message. 

### M4 Sales and payment

|**Ticket**|**Step**|**Priority**|
|---|---|---|
|FE-040|Manual (cash) sale form on the Checkout page|P0|
|FE-041|Payment status chip and test-mode banner|P0|

**Exit bar:** a manual sale appears in the stock page as reduced quantity. 

### M5 Devices and RFID

|**Ticket**|**Step**|**Priority**|
|---|---|---|
|FE-050|Devices page F12: cards, heartbeat, thresholds, rotate key|P0|
|FE-051|Tags page F3: list, register panel with live scan, status changes|P0|
|FE-052|useLivePoll hook with pause and stale marking|P0|

**Exit bar:** registering tags from the simulator works; an offline device turns red. 

### M6 Shelf and cart

|**Ticket**|**Step**|**Priority**|
|---|---|---|
|FE-060|Shelf monitor F6: slot map, timeline, signal chart|P0|
|FE-061|Cart view and UNASSIGNED resolution on the Checkout page|P0|

**Exit bar:** running scenario S1 shows a pickup, a tag LEFT, a match, and the cart line. 

### M7 Checkout and portal

|**Ticket**|**Step**|**Priority**|
|---|---|---|
|FE-070|Checkout flow F5: comparison, confirm, pay, cancel|P0|
|FE-071|Exit portal page F7: verdict banner, tags, passages, override dialog|P0|
|FE-072|Customer screen F14|P1|

**Exit bar:** a paid walk-through shows GREEN and an unpaid one RED with an override audited. 

### M8 Tamper and lab

|**Ticket**|**Step**|**Priority**|
|---|---|---|
|FE-080|Signal lab F9: run form, live charts, runs table, export|P0|
|FE-081|Tag detail drawer with event history and tamper flag|P1|

**Exit bar:** one labelled session can be captured and exported from the page. 

### M9 AI

|**Ticket**|**Step**|**Priority**|
|---|---|---|
|FE-090|AI insights F10: forecast chart, reorder table, anomalies, classes|P1|
|FE-091|Model versions card with activate (Admin)|P1|
|**Exit bar:**|every figure on the page shows its model version.||
### M10 Alerts and cases

|**Ticket**|**Step**|**Priority**|
|---|---|---|
|FE-100|Alerts list and detail with actions|P0|
|FE-101|Case view: risk bar, evidence, explanations, explained / confirm|P0|

**Exit bar:** every alert kind from Backend Bible 7.8 renders and can be actioned. 

### M11 Frontend complete

|**Ticket**|**Step**|**Priority**|
|---|---|---|
|FE-110|Dashboard F1 with KPIs, chart, live card, alerts, device health|P0|
|FE-111|Loading, empty, error, offline and forbidden states on every page|P0|
|FE-112|Switch the live hook to the SSE stream|P1|
|FE-113|Responsive checks at laptop and projector sizes|P1|

**Exit bar:** every demo path has a working UI; Admin and Staff differ correctly. 

### M12 Integration and QA

|**Ticket**|**Step**|**Priority**|
|---|---|---|
|FE-120|Run the demo script end to end on the real hardware|P0|
|FE-121|Fix layout and wording issues found in rehearsal|P0|
|FE-122|Accessibility pass: contrast, keyboard use, labels|P2|

**Exit bar:** the demo script runs without touching the browser console. 

### M13 Defence

|**Ticket**|**Step**|**Priority**|
|---|---|---|
|FE-130|Demo mode: seeded data and a reset button reachable by Admin|P0|
|FE-131|Full-screen layouts for the shelf monitor and portal for the projector|P1|

**Exit bar:** three clean demo runs on the defence laptop. 

### M14 Finance (deferred)

|**Ticket**|**Step**|**Priority**|
|---|---|---|
|FE-140|Expenses, cash register, profit pages|P2|

**Exit bar:** only after M13. 

## 7. Working rules and checks

- Build one page at a time in the order above; finish the five states before moving on. 

- Use the simulators to produce every state: normal, UNASSIGNED, RED, AMBER, offline, stale. 

- Never put a cost price in the UI for Staff; add a test that renders Staff pages and fails if any cost field appears. 

- Never show a verdict colour without the reason text beside it. 

- Keep a screenshot of each finished page for the report. 

- Before the defence: test at the projector resolution, with the laptop on battery, and with the internet off (fake gateway). 

Open points: payment is shown as test mode (confirm the meaning of "not simulated"); the customer screen may run on a second laptop or a phone browser; the final page list may change if the supervisor asks for a simpler demo. 
