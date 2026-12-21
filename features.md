# Features

These pages follow each user-facing feature of FUXA from the Angular screen in `client/src/app/`, through the REST router in `server/api/` and the socket.io handlers in `server/runtime/index.js`, down to the runtime service in `server/runtime/` that does the work. Start with operator screens for what an operator sees, then open the feature you need. For the overall structure see [Architecture](overview--architecture), and for terms see the [Glossary](overview--glossary).

| Page | What it covers |
|---|---|
| [Operator screens](features--operator-screens) | The screens used while a plant runs: recipe list with download and upload progress, alarm panel and history, and HMI views. |
| [Views and widgets](features--views-and-widgets) | How views are drawn in the editor and rendered at runtime, and how widgets bind to tags, animate and write values. |
| [Recipes](features--recipes) | Recipe types and instances, download to and upload from the PLC with progress and cancel, import and export. |
| [Alarms and notifications](features--alarms-and-notifications) | Alarm levels and state machine, acknowledge and history, alarm actions, mail and webhook notifications. |
| [Historical data and charts](features--historical-data) | DAQ logging of tag values, history queries over REST and `daq-query`, trend charts, bar and pie graphs. |
| [Scripts](features--scripts) | Server and client scripts, scheduling, system functions such as `$getTag` and `$setTag`, run authorization. |
| [Scheduler](features--scheduler) | A view widget and server service that switch tags on and off by weekly or monthly calendar slots. |
| [Reports](features--reports) | Daily, weekly or monthly PDF reports built from tag and alarm history, stored and optionally emailed. |
| [Users and permissions](features--users-and-permissions) | Optional security: JWT sign-in, guest access, and group bits or roles that limit views, devices, tags, scripts and schedulers. |
| [Integrations](features--integrations) | Embedded Node-RED, runtime plugins, API keys, HTTP device drivers and ODBC driver helpers. |
| [AR markers and maps](features--ar-and-maps) | QR-code AR markers scanned with the camera, and map views whose locations open cards, pages or URLs. |
