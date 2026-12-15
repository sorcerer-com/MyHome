---
name: aspnetcore-web-api
description: >-
  Use this skill when adding or modifying ASP.NET Core 9 controllers, routes,
  authentication, serialization, or middleware in MyHome (Program.cs, Controllers/).
---

# ASP.NET Core 9 Backend & API Conventions

MyHome runs on **.NET 9** (`MyHome.csproj`) with a single `MyHome` singleton registered in [Program.cs](file:///home/hristo/dev/MyHome/Program.cs) (`services.AddSingleton(new MyHome())`). All backend state is persisted to `bin/data.json` via `MyHome.Load()` and `MyHome.Save()`.

## Key Entry Points & Files

- **Bootstrap & Middleware**: [Program.cs](file:///home/hristo/dev/MyHome/Program.cs) (`ConfigureServices`, `Configure`, `Login`, `Authenticate`, `Authenticated`, `ShouldSkipAuthentication`).
- **Controllers**:
  - [ApiController.cs](file:///home/hristo/dev/MyHome/Controllers/ApiController.cs) (`[Route("[controller]")]` -> `/api/...`): status, OIDC callback (`/api/oauth2/callback`), config, backup-mode, logs, map image, notifications, upgrade/restart, audio streaming (`/api/songs/{fileName}`), reflection subtypes (`/api/types/{typeName}`), and TypeScript definitions (`/api/typescript-models`).
  - [RoomsController.cs](file:///home/hristo/dev/MyHome/Controllers/RoomsController.cs) (`[Route("api/[controller]")]` -> `/api/rooms/...`): room CRUD, device CRUD/method invocation (`/{roomName}/devices/{deviceName}/{funcName}`), sensor data (`/sensors/{sensorName}/data/{valueType}`), MJPEG camera stream & PTZ/restart.
  - [SystemsController.cs](file:///home/hristo/dev/MyHome/Controllers/SystemsController.cs) (`[Route("api/[controller]")]` -> `/api/systems/...`): system read/update/call, Actions CRUD/trigger (`/api/systems/Actions/...`), and Assistant voice recording (`/api/systems/Assistant/processRecord`).
  - [WebSocketController.cs](file:///home/hristo/dev/MyHome/Controllers/WebSocketController.cs) (`[Route("/ws")]` -> `/ws/refresh`): ping-pong keepalive and `"refresh"` push on `MyHome.Events`.
- **Serialization & UI Metadata**: [UiPropertyAttribute](file:///home/hristo/dev/MyHome/Utils/Attributes.cs) and [Extensions.cs](file:///home/hristo/dev/MyHome/Utils/Extensions.cs) (`ToUiObject()`, `SetObject()`, `CallMethod()`), plus dropdown providers in [Selectors.cs](file:///home/hristo/dev/MyHome/Models/Selectors.cs).
- **Logging**: NLog configured in [nlog.config](file:///home/hristo/dev/MyHome/nlog.config) (`console`, `memory` target read by `/api/logs`, and rolling `../../log.log` relative to build output).

## Authentication Flow

All requests pass through `Login(context, myHome)` in [Program.cs](file:///home/hristo/dev/MyHome/Program.cs) unless `ShouldSkipAuthentication` matches (`/external`, `/images`, `/scripts.js`, `/style.css`, `/login.html`, `/api/status`, `/api/oauth2/callback`, `/api/songs`):

1. **POST `/login`**: Hashes `password` form field with SHA-256 hex and compares to `myHome.Config.Password`.
   - With `token` form field: returns an HMAC-SHA256 JWT signed with `myHome.Config.Password` (`exp` = 2h for IPs in `SecuritySystem.PresenceDeviceIPs`, 15m otherwise).
   - Otherwise: sets session `"password"` and redirects to `./`.
2. **Request Validation (`Authenticated`)**:
   - Checks `Authorization` header as a JWT signed with `myHome.Config.Password`.
   - Or validates session `"password"` / OpenID Connect via [OpenIdConnect.cs](file:///home/hristo/dev/MyHome/Utils/OpenIdConnect.cs).
3. Unauthenticated `/api/*` requests receive `401 Unauthorized`; page requests trigger OIDC (if configured) or redirect to `./login.html`.

## Conventions When Adding or Editing Endpoints

1. Inject `MyHome myHome` via constructor on a `ControllerBase` subclass in `Controllers/` with `[ApiController]`.
2. Return UI payloads using `.ToUiObject()` so the frontend `object-editor` receives `$type`, `$subtypes`, and `$baseTypes`.
3. Apply partial JSON updates using `JToken.Parse(...).SetObject(target)` and set `this.myHome.SystemChanged = true;` whenever persisted state changes (picked up by the 1s `MyHome.Update()` loop to call `Save()`).
4. Expose parameterless or form-parameterized device/system actions via `CallMethod(funcName, Request.HasFormContentType ? Request.Form : null)` rather than duplicating per-action routes.
5. Handle errors by logging with NLog (`logger.Error(...)` + `logger.Debug(e)`) and returning `this.NotFound(...)`, `this.BadRequest(e.Message)`, or `this.Conflict()`.
6. Note `MyHome.Load()` / `Save()` use `Newtonsoft.Json` with `TypeNameHandling.All`, `PreserveReferencesHandling.All`, and `ConstructorHandling.AllowNonPublicDefaultConstructor` — keep private parameterless constructors where deserialization needs them, and mark computed/runtime properties `[JsonIgnore]`.

## Verification

- Build the project: `dotnet build MyHome.csproj`
- Check OpenAPI / status endpoint when running: `curl -f http://localhost:5000/api/status`
