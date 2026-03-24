# 📊 ANÁLISIS PROFUNDO LÍNEA POR LÍNEA: CADA ARCHIVO DEL MÓDULO 1

---

## 📑 TABLA DE CONTENIDOS

1. **AlertaController.cs** - Web API (Presentación)
2. **RegistrarAlertaUseCase.cs** - Lógica de Negocio
3. **Alerta.cs** - Entidad de Dominio
4. **IAlertaRepository.cs** - Interfaz (Contrato)
5. **AlertaRepositoryFirestore.cs** - Persistencia (BD)
6. **UserRepositoryFirestore.cs** - Repositorio Usuarios
7. **ListarAlertasUseCase.cs** - UseCase Secundario
8. **IUserRepositoryFirestore.cs** - Interfaz Usuarios

---

## 🔴 ARCHIVO 1: AlertaController.cs
**Ruta**: `WebAPI/Controllers/AlertaController.cs`  
**Tamaño**: ~300 líneas  
**Responsabilidad**: Recibidor de solicitudes HTTP + Coordinador de flujo

### 🎯 OBJETIVO PRINCIPAL
Actúa como orquestador entre:
- **Entrada**: Webhooks JSON desde The Things Stack (LoRaWAN)
- **Procesamiento**: Extracción, validación, correlación de datos
- **Persistencia**: Delegación a UseCase y Repository
- **Salida**: HTTP responses + SignalR broadcasts + FCM push

---

### 📋 SECCIÓN 1: IMPORTS Y CLASE (Líneas 1-14)

```csharp
using Microsoft.AspNetCore.Mvc;
using System.Text.Json;
using Domain.Entities;
using WebAPI.Filters;
using Application.UseCases;
using WebAPI.Models;
using Domain.Interfaces;
using WebAPI.Hubs;
using Microsoft.AspNetCore.SignalR;

[ApiController]
[Route("api/[controller]")]
public class AlertaController : ControllerBase
```

**Análisis**:
- ✅ **Imports relacionados**: Todos los `using` son necesarios
- ✅ **[ApiController]**: Activa validación automática de modelos
- ✅ **[Route("api/[controller]")]**: Genera ruta `/api/alerta` automáticamente
- ✅ **Herencia ControllerBase**: Correcto para API sin vistas (no ASP.NET MVC)

---

### 📋 SECCIÓN 2: INYECCIÓN DE DEPENDENCIAS (Líneas 15-38)

```csharp
public class AlertaController : ControllerBase
{
    private readonly RegistrarAlertaUseCase _registrarAlertaUseCase;         // Línea 16
    private readonly IUserRepositoryFirestore _userRepository;              // Línea 17
    private readonly ListarAlertasUseCase _listarAlertasUseCase;            // Línea 18
    private readonly IHubContext<AlertaHub> _hubContext;                    // Línea 19
    private readonly IAlertaRepository _alertaRepository;                   // Línea 20
    private readonly IFCMService _fcmService;                               // Línea 21

    public AlertaController(
        RegistrarAlertaUseCase registrarAlertaUseCase,                      // Línea 24
        ListarAlertasUseCase listarAlertasUseCase,                          // Línea 25
        IUserRepositoryFirestore userRepository,                            // Línea 26
        IHubContext<AlertaHub> hubContext,                                  // Línea 27
        IAlertaRepository alertaRepository,                                 // Línea 28
        IFCMService fcmService)                                             // Línea 29
    {
        _registrarAlertaUseCase = registrarAlertaUseCase;                  // Línea 31
        _listarAlertasUseCase = listarAlertasUseCase;                      // Línea 32
        _userRepository = userRepository;                                  // Línea 33
        _hubContext = hubContext;                                          // Línea 34
        _alertaRepository = alertaRepository;                              // Línea 35
        _fcmService = fcmService;                                          // Línea 36
    }
```

**Análisis Profundo**:

| Dependencia | Tipo | Razón | Crítica |
|-------------|------|-------|---------|
| `RegistrarAlertaUseCase` | UseCase | Contiene lógica de urgencia/recurrencia | ✅ SÍ |
| `ListarAlertasUseCase` | UseCase | Listar alertas existentes | ❌ NO |
| `IUserRepositoryFirestore` | Interfaz | Buscar víctima por deviceId | ✅ SÍ |
| `IHubContext<AlertaHub>` | SignalR | Notificación tiempo real web | ❌ NO (feature adicional) |
| `IAlertaRepository` | Interfaz | Acceso a BD alertas | ❌ Parcial (UseCase ya accede) |
| `IFCMService` | Servicio | Notificaciones push móvil | ❌ NO (feature adicional) |

**Problemas Identificados**:
1. 🔴 **Too Many Dependencies**: El controller tiene 6 dependencias
   - Regla: Controllers NO deben tener >3 dependencias
   - Solución: Usar patrón Facade o Mediator
2. 🟡 **Responsabilidad mezclada**: HTTP + parsing + BD + signalR + FCM

---

### 📋 SECCIÓN 3: ENDPOINT PRINCIPAL - RegistrarLorawanWebhook (Línea 40)

```csharp
[HttpPost("lorawan-webhook")]
public async Task<IActionResult> RegistrarLorawanWebhook([FromBody] JsonElement data)
```

**Desglose**:
- **Ruta real**: `POST /api/alerta/lorawan-webhook`
- **Tipo entrada**: `JsonElement` (flexible, no requiere modelo específico)
- **Por qué JsonElement?**: El payload TTS es altamente dinámico, no hay DTOs predefinidos

---

#### 📍 SUBSECCIÓN 3.1: Logging Inicial (Líneas 42-43)

```csharp
Console.WriteLine(data.ToString()); // Log para depuración
```

🔴 **CRÍTICO - PROBLEMA P1**:
```
❌ Console.WriteLine() + JSON completo
   ├─ Expone estructura completa en logs
   ├─ Visibles en stdout/Azure AppService logs
   ├─ Contiene potencialmente datos sensibles
   └─ NO debería estar en producción

✅ SOLUCIÓN:
   _logger.LogDebug("Webhook recibido: {ControllerName}", nameof(AlertaController));
   // Evita volcar toda la estructura JSON
```

---

#### 📍 SUBSECCIÓN 3.2: Inicialización Variables (Líneas 45-56)

```csharp
string? devEUI = null;                                      // Línea 45
string? deviceId = null;                                    // Línea 46
double? lat = null;                                         // Línea 47
double? lon = null;                                         // Línea 48
double? bateria = null;                                     // Línea 49
DateTime timestamp = DateTime.UtcNow;                       // Línea 50

try {
    // Parse JsonElement
}
catch (Exception ex) {
    Console.WriteLine($"Error parseando Lorawan: {ex.Message}");
}
```

**Análisis de diseño**:
- ✅ Usa tipos **nullable** (`?`) para coordenadas que pueden faltar
- ✅ Inicializa `timestamp` con `UtcNow` (fallback si TTS no envía)
- ✅ Try-catch para parseo JSON robusto
- 🟡 Variables anidadas en método largo (refactor: extract methods)

---

#### 📍 SUBSECCIÓN 3.3: Parse DevEUI y DeviceId (Líneas 59-67)

```csharp
// DevEUI y DeviceId                                        // Línea 57
if (data.TryGetProperty("end_device_ids", out JsonElement endDeviceIds))  // Línea 58
{
    if (endDeviceIds.TryGetProperty("dev_eui", out JsonElement devEuiProp))
        devEUI = devEuiProp.GetString();                    // Línea 61

    if (endDeviceIds.TryGetProperty("device_id", out JsonElement deviceIdProp))
        deviceId = deviceIdProp.GetString();                // Línea 64
}
```

**Estructura esperada del webhook TTS**:
```json
{
  "end_device_ids": {
    "dev_eui": "70B3D57ED003F00F",      ← Identificador LoRaWAN único
    "device_id": "paxel-vic-01"          ← ID amigable para aplicación
  }
}
```

**Análisis**:
- ✅ Usa `TryGetProperty()` (seguro, no lanza excepciones)
- ✅ Niveles anidados correctos
- 🟠 **Magic strings** ("end_device_ids", "dev_eui") sin constantes → P6

---

#### 📍 SUBSECCIÓN 3.4: DECODIFICACIÓN BASE64 (Líneas 69-127)

```csharp
// Uplink_message y payload                                 // Línea 69
if (data.TryGetProperty("uplink_message", out JsonElement uplinkMessage) &&
    uplinkMessage.TryGetProperty("frm_payload", out JsonElement frmPayloadProp) &&
    frmPayloadProp.ValueKind == JsonValueKind.String)      // Línea 72 - ✅ Validar tipo
{
    var frmPayloadBase64 = frmPayloadProp.GetString();     // Línea 74
    if (!string.IsNullOrEmpty(frmPayloadBase64))           // Línea 75
    {
        byte[] decodedBytes;
        try
        {
            decodedBytes = Convert.FromBase64String(frmPayloadBase64);  // Línea 80
        }
        catch (FormatException)                             // Línea 82 - Específico
        {
            return BadRequest(new { mensaje = "Formato de frm_payload inválido (no es Base64 válido)" });
        }

        string payloadDecoded = System.Text.Encoding.UTF8.GetString(decodedBytes);  // Línea 87
        
        using var doc = JsonDocument.Parse(payloadDecoded); // Línea 89 - ✅ Using (libera recursos)
        var payloadJson = doc.RootElement;
```

**Flujo de datos**:
```
Webhook TTS (JSON)
  ↓
frm_payload: "AQIDBAUG..."  (Base64)
  ↓ Convert.FromBase64String()
[1, 2, 3, 4, 5, 6]  (bytes)
  ↓ UTF8.GetString()
'{"GPS":"12.3,45.6","Battery":95.2}'  (JSON string)
  ↓ JsonDocument.Parse()
{GPS: "12.3,45.6", Battery: 95.2}  (object)
```

**Análisis Crítico**:
- ✅ Validación: `frmPayloadProp.ValueKind == JsonValueKind.String`
- ✅ Excepción específica: `catch (FormatException)` vs genérico
- ✅ Liberación de recursos: `using var doc`
- 🔴 **PROBLEMA P2**: No hay validación de rangos GPS después de parsear

---

#### 📍 SUBSECCIÓN 3.5: Extracción de GPS (Líneas 92-108)

```csharp
// GPS                                                      // Línea 92
if (payloadJson.TryGetProperty("GPS", out JsonElement gpsProp))
{
    var gpsString = gpsProp.GetString();                   // Línea 95
    if (!string.IsNullOrEmpty(gpsString))                  // Línea 96
    {
        var coords = gpsString.Split(',');                 // Línea 98 - Split manual
        if (coords.Length == 2 &&                          // Línea 99 - Longitud exacta
            double.TryParse(coords[0], out var latVal) &&  // Línea 100 - TryParse (seguro)
            double.TryParse(coords[1], out var lonVal))    // Línea 101
        {
            lat = latVal;
            lon = lonVal;
        }
    }
}
```

**Formato esperado**:
```
GPS: "12.3456,-70.2345"  ← string con formato lat,lon
```

**Análisis**:
- ✅ `Split(',')` simple pero efectivo
- ✅ `double.TryParse()` seguro (no lanza excepciones)
- 🔴 **CRÍTICO P2**: NO valida rangos
  ```
  // ❌ Acepta :
  lat = 95.0   (inválido, rango es -90 a 90)
  lon = 360.0  (inválido, rango es -180 a 180)
  
  // ✅ Debería validar:
  if (lat < -90 || lat > 90) return BadRequest("Lat fuera de rango");
  ```

---

#### 📍 SUBSECCIÓN 3.6: Extracción Battery (Líneas 110-117)

```csharp
// Batería                                                  // Línea 110
if (payloadJson.TryGetProperty("Battery", out JsonElement batteryProp) &&
    batteryProp.TryGetDouble(out var batteryVal))          // Línea 113 - Directo a double
{
    bateria = batteryVal;
}
```

**Análisis**:
- ✅ `TryGetDouble()` es más específico que parsear string
- 🟡 No valida rango (0-100%) → P2

---

#### 📍 SUBSECCIÓN 3.7: Fallback GPS (Líneas 119-130)

```csharp
// Fallback: ubicación por locations.user                  // Línea 119
if ((lat == null || lon == null) &&
    data.TryGetProperty("uplink_message", out JsonElement uplinkMessage2) &&
    uplinkMessage2.TryGetProperty("locations", out JsonElement locations) &&
    locations.TryGetProperty("user", out JsonElement user))  // Línea 124
{
    if (user.TryGetProperty("latitude", out JsonElement latProp) &&
        user.TryGetProperty("longitude", out JsonElement lonProp) &&
        latProp.TryGetDouble(out var latVal) &&
        lonProp.TryGetDouble(out var lonVal))               // Línea 128
    {
        lat = latVal;
        lon = lonVal;
    }
}
```

**Propósito**:
Si el payload decodificado NO tiene GPS (frm_payload fallido), intenta obtener de:
```json
{
  "uplink_message": {
    "locations": {
      "user": { "latitude": 12.345, "longitude": -70.234 }
    }
  }
}
```

**Análisis**:
- ✅ Encadenamiento correcto de condiciones
- ✅ Fallback inteligente (plan B)
- 🟡 Duplicación de lógica: similar a frm_payload parsing

---

#### 📍 SUBSECCIÓN 3.8: Extracción Timestamp (Líneas 132-137)

```csharp
// Timestamp                                                // Línea 132
if (data.TryGetProperty("received_at", out JsonElement receivedAtProp) &&
    receivedAtProp.ValueKind == JsonValueKind.String &&   // Línea 134 - Validar tipo
    DateTime.TryParse(receivedAtProp.GetString(), out var ts))  // Línea 135
{
    timestamp = ts;
}
```

**Análisis**:
- ✅ Validación de tipo (String)
- ✅ `TryParse` seguro
- ✅ Fallback a `DateTime.UtcNow` si falla

---

#### 📍 SUBSECCIÓN 3.9: Validación Básica (Líneas 139-140)

```csharp
// Validación básica                                        // Línea 138
if (string.IsNullOrEmpty(devEUI) || lat == null || lon == null || bateria == null)
    return BadRequest(new { mensaje = "Datos incompletos o inválidos" });
```

🔴 **PROBLEMA**:
```
❌ Validation genérica
   ├─ No diferencia qué falta
   ├─ Cliente no sabe qué corregir
   └─ No valida rangos (P2)

✅ SOLUCIÓN:
   var validationErrors = new List<string>();
   if (string.IsNullOrEmpty(devEUI)) 
       validationErrors.Add("devEUI es requerido");
   if (lat < -90 || lat > 90) 
       validationErrors.Add("Latitud fuera de rango");
   if (lon < -180 || lon > 180) 
       validationErrors.Add("Longitud fuera de rango");
   if (validationErrors.Any()) 
       return BadRequest(new { errores = validationErrors });
```

---

#### 📍 SUBSECCIÓN 3.10: Correlación Usuario (Líneas 142-158)

```csharp
// Buscar víctima por deviceId                             // Línea 141
UsuarioDto? victima = null;                                // Línea 142
string nombreVictima = "Sin asignar";                      // Línea 143
string apellidoVictima = "";                               // Línea 144
string dniVictima = "";                                    // Línea 145
if (!string.IsNullOrEmpty(deviceId))                       // Línea 146
{
    victima = await _userRepository.BuscarPorDeviceIdAsync(deviceId);  // Línea 148
    if (victima != null)
    {
        nombreVictima = victima.Nombre;                    // Línea 150
        apellidoVictima = victima.Apellido;                // Línea 151
        dniVictima = victima.Dni;                          // Línea 152
    }
}
```

**Flujo**:
```
deviceId: "paxel-vic-01"
  ↓ BuscarPorDeviceIdAsync()
  ↓ Query Firestore: WHERE device_id = "paxel-vic-01"
UsuarioDto { Nombre: "Maria", Apellido: "Pérez", Dni: "12345678" }
```

**Análisis**:
- ✅ Busca solo si deviceId existe
- ✅ Maneja null (fallback: "Sin asignar")
- ✅ Extrae tres campos: nombre, apellido, DNI
- 🔴 **PROBLEMA P1**: Línea 151 expone `dniVictima` en logs después
- 🟡 Solo busca si deviceId !== null, pero ¿si viene vacío?

---

#### 📍 SUBSECCIÓN 3.11: Creación Entity Alerta (Líneas 160-169)

```csharp
// Guarda o actualiza la alerta en Firestore               // Línea 159
var alerta = new Alerta(
    devEUI,
    lat.Value,                                              // Línea 163 - .Value seguro (validado arriba)
    lon.Value,
    bateria.Value,
    timestamp,
    deviceId ?? string.Empty,                              // Línea 167 - Null coalescing
    $"{nombreVictima} {apellidoVictima}"                   // Línea 168 - String interpolation
);
await _registrarAlertaUseCase.EjecutarAsync(alerta);      // Línea 169 - Delega lógica
```

**Análisis**:
- ✅ Constructor de Alerta espera valores no-nulos
- ✅ Usa `.Value` porque validó arriba (lat != null, etc.)
- ✅ `deviceId ?? string.Empty` maneja null
- ✅ Delegación correcta a UseCase (separation of concerns)

---

#### 📍 SUBSECCIÓN 3.12: SignalR Broadcast (Líneas 171-185)

```csharp
// --- ENVÍA LA ALERTA EN TIEMPO REAL AL FRONTEND WEB (SignalR) ---  // Línea 171
await _hubContext.Clients.All.SendAsync("RecibirAlerta", new      // Línea 172
{
    estado = "Despachada",                                          // Línea 173
    nombre = nombreVictima,
    apellido = apellidoVictima,
    dni = dniVictima,                                               // 🔴 EXPONE DNI
    lat = lat,
    lon = lon,
    bateria = bateria,
    timestamp = timestamp,
    device_id = deviceId,
});
```

🔴 **PROBLEMAS**:
1. **P1: Exposición DNI** 
   - DNI se envía a TODOS los clientes connected
   - Si hay eavesdropper en la red, ve DNI
   - Solución: NO enviar DNI vía SignalR público

2. **Broadcast sin autenticación**
   - `.Clients.All` = envía a TODO EL MUNDO conectado
   - Debería ser `.Clients.Group("admin")` o similar

---

#### 📍 SUBSECCIÓN 3.13: FCM Push Notifications (Líneas 187-222)

```csharp
// --- 🆕 ENVÍA NOTIFICACIÓN PUSH FCM A PATRULLEROS ---      // Línea 187
try
{
    // Obtener tokens FCM de patrulleros activos                // Línea 189
    var tokensFcm = await _userRepository.ObtenerTokensFcmPorRoleAsync("patrullero", soloActivos: true);  // Línea 190

    if (tokensFcm.Any())                                        // Línea 192
    {
        var alertaData = new Dictionary<string, string>         // Línea 193
        {
            ["type"] = "emergency_alert",
            ["lat"] = lat?.ToString() ?? "0",
            ["lon"] = lon?.ToString() ?? "0",
            ["nombre"] = nombreVictima,
            ["apellido"] = apellidoVictima,
            ["dni"] = dniVictima,                               // 🔴 EXPONE DNI EN NOTIFICACIÓN
            ["device_id"] = deviceId ?? "",
            ["timestamp"] = timestamp.ToString("O"),
            ["bateria"] = bateria?.ToString() ?? "0"
        };

        string tituloNotificacion = "🚨 Nueva Alerta de Emergencia";
        string cuerpoNotificacion = !string.IsNullOrEmpty(nombreVictima) && nombreVictima != "Sin asignar"
            ? $"Alerta de {nombreVictima} {apellidoVictima}"
            : "Nueva alerta de emergencia detectada";

        int notificacionesEnviadas = await _fcmService.EnviarNotificacionMultipleAsync(  // Línea 210
            tokensFcm,
            tituloNotificacion,
            cuerpoNotificacion,
            alertaData
        );

        Console.WriteLine($"📱 Notificaciones FCM enviadas: {notificacionesEnviadas}/{tokensFcm.Count}");  // Línea 216
    }
    else
    {
        Console.WriteLine("⚠️ No se encontraron tokens FCM activos para patrulleros");
    }
}
catch (Exception ex)
{
    Console.WriteLine($"❌ Error enviando notificaciones FCM: {ex.Message}");
    // No interrumpir el flujo si FCM falla
}
```

**Análisis**:
- ✅ Try-catch evita que FCM crashee el webhook
- ✅ `soloActivos: true` filtra patrulleros operativos
- ✅ Verifica que existan tokens (`tokensFcm.Any()`)
- 🔴 **P1: DNI expuesto** en diccionario alertaData
- 🟡 Console.WriteLine (sin logger)
- ✅ Formato ISO 8601 para timestamp: `timestamp.ToString("O")`

---

#### 📍 SUBSECCIÓN 3.14: Respuesta HTTP (Líneas 224-239)

```csharp
// Respuesta HTTP normal                                    // Línea 224
return Ok(new
{
    estado = "Despachada",
    nombre = nombreVictima,
    apellido = apellidoVictima,
    dni = dniVictima,                                       // 🔴 EXPONE DNI EN RESPUESTA
    lat = lat,
    lon = lon,
    bateria = bateria,
    timestamp = timestamp,
    device_id = deviceId
});
```

**Análisis**:
- ✅ Código 200 OK apropiado
- ✅ Estructura simétrica con SignalR
- 🔴 **P1: DNI expuesto** nuevamente

---

### 📋 SECCIÓN 4: Endpoint ListarAlertas (Líneas 241-275)

```csharp
[FirebaseAuthGuardAttribute]                                // Línea 241 - ✅ Requiere autenticación
[HttpGet("listar")]
public async Task<IActionResult> ListarAlertas()           // Línea 243
{
    var alertas = await _listarAlertasUseCase.EjecutarAsync();  // Línea 244
    var result = alertas.Select(a => new
    {
        id = a.Id,                                           // ✅ Incluye ID
        estado = a.Estado ?? "disponible",                  // ✅ Null coalescing
        nombre = string.IsNullOrWhiteSpace(a.NombreVictima) ? "Sin asignar" : a.NombreVictima,
        lat = a.Lat,
        lon = a.Lon,
        bateria = a.Bateria,
        timestamp = a.Timestamp,
        device_id = a.DeviceId,
        // 🔥 NUEVOS CAMPOS SISTEMA DE PRIORIDADES
        cantidadActivaciones = a.CantidadActivaciones,
        ultimaActivacion = a.UltimaActivacion,
        nivelUrgencia = a.NivelUrgencia,                     // ← Sistema de urgencia
        esRecurrente = a.EsRecurrente,                      // ← Recurrencia detectada
        devEUI = a.DevEUI,
        patrulleroAsignado = a.PatrulleroAsignado ?? "",
        fechaTomada = a.FechaTomada,
        fechaLlegada = a.FechaLlegada,
        fechaAtendida = a.FechaAtendida,
        fechaResuelto = a.FechaResuelto
    }).ToList();

    return Ok(result);
}
```

**Análisis**:
- ✅ Autenticado con `[FirebaseAuthGuardAttribute]`
- ✅ Mapeo anónimo genera DTO dinámico
- ✅ Incluye nuevos campos: urgencia, recurrencia, activaciones
- ✅ Null coalescing defensivo

---

### 📋 SECCIÓN 5: Endpoint Rango Fechas (Líneas 277-310)

```csharp
[FirebaseAuthGuardAttribute]
[HttpGet("rango")]
public async Task<IActionResult> ObtenerAlertasPorRango([FromQuery] DateTime fechaInicio, [FromQuery] DateTime fechaFin)  // Línea 280
{
    try
    {
        var alertas = await _alertaRepository.ObtenerAlertasPorRangoFechas(fechaInicio, fechaFin);  // Línea 284
        // ... mapping similar ...
    }
    catch (Exception ex) { /* ... */ }
}
```

**Propósito**: Análisis histórico de alertas por período  
**Parámetros**:
```
GET /api/alerta/rango?fechaInicio=2025-03-01&fechaFin=2025-03-31
```

---

## 🟢 ARCHIVO 2: RegistrarAlertaUseCase.cs
**Ruta**: `Application/UseCases/RegistrarAlertaUseCase.cs`  
**Tamaño**: ~130 líneas  
**Responsabilidad**: Lógica de negocio pura (urgencia + recurrencia)  
**Patrón**: Use Case + Strategy semi-aplicado

---

### 🎯 OBJETIVO PRINCIPAL
Implementar algoritmo de detección de:
1. **Activación de alerta reciente** → incrementar contador
2. **Nueva alerta** vs **recurrencia histórica** → cambiar estrategia
3. **Cálculo de urgencia** → baja/media/crítica

---

### 📋 SECCIÓN 1: Clase e Inyección (Líneas 1-10)

```csharp
using Domain.Interfaces;
namespace Application.UseCases
{
    public class RegistrarAlertaUseCase
    {
        private readonly IAlertaRepository _alertaRepository;      // Línea 6

        public RegistrarAlertaUseCase(IAlertaRepository alertaRepository)  // Línea 8
        {
            _alertaRepository = alertaRepository;                  // Línea 10
        }
```

**Análisis**:
- ✅ Solo una dependencia (interfaz)
- ✅ Inyección por constructor
- ✅ Campo `readonly` (no puede reasignarse)
- ✅ Depende de abstracción, no implementación

---

### 📋 SECCIÓN 2: Método Principal EjecutarAsync (Línea 12)

```csharp
public async Task EjecutarAsync(Alerta nuevaAlerta)  // Línea 12
```

**Parámetro**:
- `nuevaAlerta`: Ya creada por Controller
- Estado inicial: `CantidadActivaciones=1`, `NivelUrgencia="baja"`

---

#### 📍 PASO 1.0: Buscar alerta ACTIVA reciente (Líneas 14-22)

```csharp
// 🔍 Buscar alertas ACTIVAS recientes (últimos 10 minutos, NO vencidas/no_resuelta)  // Línea 14
var desde = DateTime.UtcNow.AddMinutes(-10);                     // Línea 15 - VENTANA 10 MIN
Console.WriteLine($"[UseCase] BuscarAlertaRecienteAsync para {nuevaAlerta.DevEUI} desde {desde:O}");  // Línea 16
var alertaReciente = await _alertaRepository.BuscarAlertaRecienteAsync(
    nuevaAlerta.DevEUI,                                          // Línea 18 - Buscar por DevEUI
    desde                                                        // Línea 19 - En últimos 10 min
);
```

🔴 **PROBLEMA P4: Magic Number 10 minutos**
```
❌ Hardcoded -10
   ├─ ¿De dónde viene este número?
   ├─ ¿Si cambian requisitos?
   └─ Dirección de negocio no sabe

✅ SOLUCIÓN: Constante nombrada
   public static class AlertaConstants {
       public static readonly TimeSpan VENTANA_ALERTA_ACTIVA = TimeSpan.FromMinutes(10);
   }
   var desde = DateTime.UtcNow.Subtract(AlertaConstants.VENTANA_ALERTA_ACTIVA);
```

---

#### 📍 PASO 1.1: Filtrar alertas inactivas (Líneas 24-28)

```csharp
// ✅ FILTRAR: Solo considerar alertas ACTIVAS (no vencidas ni no_resuelta)  // Línea 24
if (alertaReciente != null && (alertaReciente.Estado == "vencida" || 
                                alertaReciente.Estado == "no_resuelta" || 
                                alertaReciente.Estado == "resuelto"))
{
    Console.WriteLine($"[UseCase] Alerta encontrada pero está en estado '{alertaReciente.Estado}', se tratará como NO reciente");  // Línea 26
    alertaReciente = null; // Ignorar alertas ya cerradas  // Línea 27
}
```

**Lógica**:
```
SI se encontró alerta en últimos 10 min
  PERO está en estado {vencida, no_resuelta, resuelto}
    → Tratarla como Si NO EXISTIERA alerta reciente
    → Motivo: Esos estados significan "no activa"
```

**Estados ACTIVOS**: {disponible, tomada, llegada, atendida}

---

#### 📍 PASO 2: RAMA A - Alerta ACTIVA reciente existe (Líneas 30-44)

```csharp
if (alertaReciente != null)  // ✅ Alerta ACTIVA reciente  // Línea 30
{
    Console.WriteLine($"[UseCase] ✅ Alerta ACTIVA encontrada: id={alertaReciente.Id} estado={alertaReciente.Estado} cantidadActivaciones={alertaReciente.CantidadActivaciones}");  // Línea 31
    
    // 🔥 INCREMENTAR CONTADOR DE ACTIVACIONES (actualizamos la misma alerta)  // Línea 33
    var nuevasCantidadActivaciones = alertaReciente.CantidadActivaciones + 1;  // Línea 34
    var nuevoNivelUrgencia = CalcularNivelUrgencia(nuevasCantidadActivaciones);  // Línea 35

    var updates = new Dictionary<string, object>  // Línea 37
    {
        { "lat", nuevaAlerta.Lat },                        // Actualizar coordenadas
        { "lon", nuevaAlerta.Lon },
        { "bateria", nuevaAlerta.Bateria },                // Actualizar batería
        { "timestamp", DateTime.UtcNow },                  // Nuevo timestamp
        { "cantidadActivaciones", nuevasCantidadActivaciones },  // 🔥 INCREMENTA AQUÍ
        { "ultimaActivacion", DateTime.UtcNow },           // Marca timestamp
        { "nivelUrgencia", nuevoNivelUrgencia }            // 🔥 ACTUALIZA URGENCIA
    };
    await _alertaRepository.UpdateFieldsAsync(alertaReciente.Id, updates);  // Línea 48
    Console.WriteLine($"🔄 Alerta actualizada: {alertaReciente.Id}");  // Línea 49
}
```

**Flujo Exacto**:
```
Webhook llega con mismo deviceId dentro de 10 min
  ↓
BuscarAlertaRecienteAsync() encuentra alerta anterior
  ↓
Estado anterior: "disponible" (ACTIVA) ✅
  ↓
CantidadActivaciones: 1 → 2
  ↓
CalcularNivelUrgencia(2) → "media"  (2-3 activaciones)
  ↓
UpdateFieldsAsync() con 7 campos
  ↓
Firestore: UPDATE alertas SET cantidadActivaciones=2, nivelUrgencia="media", ...
```

**Análisis**:
- ✅ Increment seguro (suma 1)
- ✅ Recalcula urgencia basada en nuevo contador
- ✅ Update atómico en Firestore (single document)
- ✅ Actualiza GPS/batería (la víctima puede haberse movido)

---

#### 📍 PASO 3: RAMA B - NO hay alerta activa reciente (Líneas 51-102)

```csharp
else  // ❌ NO alerta ACTIVA reciente                      // Línea 51
{
    Console.WriteLine($"[UseCase] ❌ NO se encontró alerta ACTIVA reciente para {nuevaAlerta.DevEUI}");  // Línea 52
    
    // 🔥 BUSCAR LA ALERTA MÁS RECIENTE DEL MISMO DISPOSITIVO (cualquier estado)  // Línea 54
    var todasLasAlertas = await _alertaRepository.ListarAlertasAsync();  // Línea 55 - 🔴 PROBLEMA P3
    var alertaAnterior = todasLasAlertas
        .Where(a => a.DevEUI == nuevaAlerta.DevEUI)        // Línea 57 - Filtro en memoria
        .OrderByDescending(a => a.UltimaActivacion)        // Línea 58 - Ordena descendente
        .FirstOrDefault();                                  // Línea 59 - Obtén la 1ª
```

🔴 **CRÍTICO PROBLEMA P3 - Cargando TODO en memoria**:
```
❌ ListarAlertasAsync() obtiene TODAS las alertas de BD
   ├─ A 10,000 alertas = 50MB
   ├─ A 100,000 alertas = Out of Memory
   ├─ PEOR: esto sucede CON CADA WEBHOOK
   └─ Performance degrada exponencialmente

✅ SOLUCIÓN:
   // En IAlertaRepository:
   Task<Alerta?> BuscarAlertaMasRecientePorDeviceIdAsync(string devEUI);
   
   // En AlertaRepositoryFirestore:
   public async Task<Alerta?> BuscarAlertaMasRecientePorDeviceIdAsync(string devEUI) {
       var query = _firestoreDb.Collection("alertas")
           .WhereEqualTo("devEUI", devEUI)
           .OrderByDescending("ultimaActivacion")
           .Limit(1);  // ← Query en BD, no en memoria
       var snapshot = await query.GetSnapshotAsync();
       // ... mapear 1 documento ...
   }
```

---

#### 📍 PASO 3.1: Análisis de alerta anterior (Líneas 61-77)

```csharp
if (alertaAnterior != null)  // Si existe alerta anterior      // Línea 61
{
    Console.WriteLine($"📋 Encontrada alerta anterior: {alertaAnterior.Id} (estado: {alertaAnterior.Estado}, activaciones: {alertaAnterior.CantidadActivaciones})");  // Línea 62

    // ⏰ Calcular tiempo transcurrido desde la última activación  // Línea 64
    var tiempoTranscurrido = DateTime.UtcNow - alertaAnterior.UltimaActivacion;  // Línea 65
    var horasTranscurridas = tiempoTranscurrido.TotalHours;      // Línea 66
    Console.WriteLine($"⏱️ Tiempo transcurrido desde última activación: {horasTranscurridas:F2} horas");  // Línea 67
```

**Ejemplo**:
- UltimaActivacion: 2025-03-22 10:00 UTC
- Ahora: 2025-03-22 13:30 UTC
- Tiempo: 3h 30m = 3.5 horas

---

#### 📍 PASO 3.2: Condición 1 - Crear alerta NUEVA (Líneas 69-82)

```csharp
    // ✅ CONDICIONES PARA CREAR ALERTA COMPLETAMENTE NUEVA:  // Línea 69
    // 1. La alerta anterior está RESUELTA
    // 2. Pasaron más de 5 HORAS desde la última activación (caso nuevo, no recurrencia)
    if (alertaAnterior.Estado == "resuelto" || horasTranscurridas > 5)  // Línea 72
    {
        if (alertaAnterior.Estado == "resuelto")          // Línea 73
        {
            Console.WriteLine($"✅ La alerta anterior está RESUELTA, se creará una alerta completamente nueva");
        }
        else
        {
            Console.WriteLine($"✅ Pasaron más de 5 horas desde la última alerta, se creará una alerta completamente nueva (no es recurrencia)");
        }
        
        nuevaAlerta.CantidadActivaciones = 1;             // Línea 81 - RESET
        nuevaAlerta.NivelUrgencia = "baja";               // Línea 82 - START
        nuevaAlerta.EsRecurrente = false;                 // Línea 83 - NO recurrence
    }
```

🔴 **PROBLEMA P4: Magic Number 5 horas**
```
❌ if (horasTranscurridas > 5)
   ├─ ¿Por qué 5?
   ├─ ¿Requisito del negocio?
   └─ Dirección no sabe

✅ SOLUCIÓN:
   public static class AlertaConstants {
       public static readonly TimeSpan UMBRAL_RESET_ALERTAS = TimeSpan.FromHours(5);
   }
   if (horasTranscurridas > AlertaConstants.UMBRAL_RESET_ALERTAS.TotalHours)
```

---

#### 📍 PASO 3.3: Condición 2 - RECURRENCIA detectada (Líneas 84-105)

```csharp
    else  // 🔴 Alerta dentro de las 5 horas              // Línea 84
    {
        // 🔥 COPIAR DATOS DE LA ALERTA ANTERIOR (solo si NO está resuelta Y pasaron <5 horas)  // Línea 86
        Console.WriteLine($"🔴 Alerta dentro de las 5 horas, se heredarán datos (recurrencia)");
        nuevaAlerta.CantidadActivaciones = alertaAnterior.CantidadActivaciones + 1;  // Línea 88 - HEREDA CONTADOR
        nuevaAlerta.NivelUrgencia = "critica";            // Línea 89 - SIEMPRE CRÍTICA
        nuevaAlerta.EsRecurrente = true;                  // Línea 90 - MARCA RECURRENCIA

        // 🔥 MARCAR LA ALERTA ANTERIOR COMO VENCIDA/NO_RESUELTA  // Línea 92
        if (alertaAnterior.Estado == "disponible" || alertaAnterior.Estado == "tomada" || alertaAnterior.Estado == "llegada")  // Línea 93
        {
            string nuevoEstado = alertaAnterior.Estado == "tomada" ? "no_resuelta" : "vencida";  // Línea 95
            var updateEstado = new Dictionary<string, object> { { "estado", nuevoEstado } };
            await _alertaRepository.UpdateFieldsAsync(alertaAnterior.Id, updateEstado);  // Línea 97
            Console.WriteLine($"✅ Alerta anterior {alertaAnterior.Id} marcada como {nuevoEstado.ToUpper()}");  // Línea 98
        }

        Console.WriteLine($"🔴 CREANDO NUEVA ALERTA CRÍTICA: {nuevaAlerta.CantidadActivaciones} activaciones totales");  // Línea 101
    }
```

**Lógica de Recurrencia**:
```
Caso: Víctima presiona botón 2 veces en 30 minutos

T=0:00   Webhook #1 → Crea Alerta A, CantidadActivaciones=1, NivelUrgencia="baja"
T=0:30   Webhook #2 → Entra en RAMA B (>10 min desde anterior)
         ↓
         BuscarAlertaMasReciente() → Alerta A (hace 30 min)
         ↓
         Condición: 0.5 horas < 5 horas → RECURRENCIA
         ↓
         Alerta A → estado: "vencida" (marca como expirada)
         ↓
         Crea Alerta B con:
           - CantidadActivaciones = 1 + 1 = 2
           - NivelUrgencia = "critica" 🔴
           - EsRecurrente = true
           
Resultado en Firestore:
  Alerta A: estado="vencida", no se actualiza más
  Alerta B: estado="disponible", CantidadActivaciones=2, NivelUrgencia="critica"
```

**Estados Después de Recurrencia**:
```
SI alertaAnterior.Estado = "tomada"  → Marca como "no_resuelta" (patrullero no completó)
SI alertaAnterior.Estado = "disponible" o "llegada" → Marca como "vencida" (tiempo expiró)
```

---

#### 📍 PASO 3.4: Caso sin alerta anterior (Líneas 106-109)

```csharp
                }
                else
                {
                    Console.WriteLine($"📋 Primera alerta del dispositivo {nuevaAlerta.DevEUI}");  // Línea 107
                }

                // ✅ SIEMPRE CREAR LA NUEVA ALERTA (no actualizar la vencida)  // Línea 110
                await _alertaRepository.SaveAsync(nuevaAlerta);  // Línea 111
                Console.WriteLine($"✅ Nueva alerta creada con ID generado por Firestore");  // Línea 112
            }
        }
```

**Análisis**:
- ✅ Primer webhook del dispositivo → crear sin antecedente
- ✅ `SaveAsync()` genera ID automático en Firestore
- ✅ Se ejecuta en 3 ramas: reciente, nueva, recurrencia

---

### 📋 SECCIÓN 3: Método Auxiliar CalcularNivelUrgencia (Líneas 114-120)

```csharp
// 🎯 MÉTODO PARA CALCULAR NIVEL DE URGENCIA BASADO EN ACTIVACIONES  // Línea 114
private string CalcularNivelUrgencia(int cantidadActivaciones)
{
    if (cantidadActivaciones >= 4) return "critica";      // Línea 117 - 4+ = ROJO 🔴
    if (cantidadActivaciones >= 2) return "media";        // Línea 118 - 2-3 = AMARILLO 🟡
    return "baja";                                          // Línea 119 - 1 = VERDE 🟢
}
```

🔴 **PROBLEMA P4: Magic Numbers 4 y 2**
```
❌ if (cantidadActivaciones >= 4)
    if (cantidadActivaciones >= 2)
    
   ├─ ¿De dónde vienen 4 y 2?
   ├─ Negocio decidió cantidad exacta
   └─ Código no lo deja claro

✅ SOLUCIÓN:
   public static class AlertaConstants {
       public const int UMBRAL_ACTIVACIONES_CRITICA = 4;
       public const int UMBRAL_ACTIVACIONES_MEDIA = 2;
   }
   
   private string CalcularNivelUrgencia(int cantidadActivaciones) {
       if (cantidadActivaciones >= AlertaConstants.UMBRAL_ACTIVACIONES_CRITICA) 
           return "critica";
       if (cantidadActivaciones >= AlertaConstants.UMBRAL_ACTIVACIONES_MEDIA) 
           return "media";
       return "baja";
   }
```

---

## 🟡 ARCHIVO 3: Alerta.cs (Entity - Dominio)
**Ruta**: `Domain/Entities/Alerta.cs`  
**Tamaño**: ~230 líneas  
**Responsabilidad**: Entidad de dominio con lógica (Rich Model)  
**Patrón**: Domain-Driven Design

---

### 🎯 OBJETIVO PRINCIPAL
Encapsular datos + comportamiento de una alerta de emergencia. NO es un simple POCO (Plain Old CLR Object).

---

### 📋 SECCIÓN 1: Enums (Líneas 1-10)

```csharp
public enum AlertaEstado  // Línea 1
{
    Disponible,           // Línea 3 - Creada, sin patrullero
    Tomada,               // Línea 4 - Patrullero asignado
    Llegada,              // Línea 5 - Patrullero llegó (GPS)
    Atendida,             // Línea 6 - Atestado completado
    Resuelto,             // Línea 7 - Caso cerrado
    NoAtendida,           // Línea 8 - Expiró sin respuesta
    Vencida,              // Línea 9 - Nueva alerta del mismo dispositivo
    NoResuelta            // Línea 10 - Patrullero llegó pero no completó
}
```

**Máquina de Estados**:
```
          [Disponible]
            /\    \
           /  \    \
        [Tomada]  [Vencida] ← No se atiende, nueva alerta del mismo
        /  |  \
       /   |   \
    [Llegada] |  [NoAtendida] ← 5 horas sin atender
       |     \
    [Atendida]
       |
    [Resuelto] ← Caso cerrado


[NoResuelta] ← Patrullero llegó pero no completó atestado
```

---

### 📋 SECCIÓN 2: Propiedades principales (Líneas 12-32)

```csharp
public class Alerta
{
    // 🆔 ID del documento de Firestore
    public string Id { get; set; } = "";                   // Línea 14 - Asignado después leer BD

    // 📋 Campos obligatorios (siempre llenos)
    public string DevEUI { get; set; }                     // Línea 17 - Identificador LoRaWAN
    public double Lat { get; set; }                        // Línea 18 - Latitud
    public double Lon { get; set; }                        // Línea 19 - Longitud
    public double Bateria { get; set; }                    // Línea 20 - % batería
    public DateTime Timestamp { get; set; }                // Línea 21 - ⏰ Se actualiza cada evento
    public DateTime FechaCreacion { get; set; }            // Línea 22 - 🏁 NO se actualiza
    public string DeviceId { get; set; }                   // Línea 23 - ID amigable
    public string NombreVictima { get; set; }              // Línea 24 - Nombre usuario

    // 🔥 NUEVOS CAMPOS PARA SISTEMA DE PRIORIDADES
    public int CantidadActivaciones { get; set; } = 1;   // Línea 27 - Contador
    public DateTime UltimaActivacion { get; set; }        // Línea 28 - Última vez que se accionó
    public string NivelUrgencia { get; set; } = "baja";  // Línea 29 - baja/media/critica
    public bool EsRecurrente { get; set; } = false;       // Línea 30 - Múltiples activaciones
```

**Análisis**:
- ✅ Campos bien documentados
- ✅ Valores por defecto apropiados (1, "baja", false)
- ✅ String para urgencia (simple) vs Enum (riguroso) → Trade-off aceptable

---

### 📋 SECCIÓN 3: Campos Opcionales (Líneas 32-40)

```csharp
    // 🆕 Campos opcionales (se llenan después)            // Línea 32
    public string Estado { get; set; }                     // Línea 33 - ✅ inicializado en constructor
    public DateTime? FechaLlegada { get; set; }            // Línea 34 - Nullable
    public DateTime? FechaAtendida { get; set; }           // Línea 35
    public DateTime? FechaResuelto { get; set; }           // Línea 36
    public DateTime? FechaTomada { get; set; }             // Línea 37
    public string PatrulleroAsignado { get; set; }         // Línea 38
```

**Análisis**:
- ✅ `DateTime?` para fechas opcionales (no siempre hay transición)
- ✅ `string` para PatrulleroAsignado (ID del usuario patrullero)

---

### 📋 SECCIÓN 4: Constructor Simple (Líneas 40-63)

```csharp
    public Alerta(string devEUI, double lat, double lon, double bateria, DateTime timestamp, string deviceId, string nombreVictima)  // Línea 40
    {
        // Campos obligatorios
        DevEUI = devEUI;                                   // Línea 43
        Lat = lat;
        Lon = lon;
        Bateria = bateria;
        Timestamp = timestamp;
        FechaCreacion = timestamp;  // 🏁 Se asigna solo en la creación inicial  // Línea 48
        DeviceId = deviceId;
        NombreVictima = nombreVictima;

        // 🔥 INICIALIZACIÓN NUEVOS CAMPOS
        CantidadActivaciones = 1;                          // Línea 53
        UltimaActivacion = timestamp;                      // Línea 54
        NivelUrgencia = "baja";                            // Línea 55
        EsRecurrente = false;                              // Línea 56

        // 🔧 Valores por defecto para campos opcionales
        Estado = "disponible";                             // Línea 58
        FechaLlegada = null;
        FechaAtendida = null;
        FechaResuelto = null;
        FechaTomada = null;
        PatrulleroAsignado = "";
    }
```

**Análisis**:
- ✅ 7 parámetros obligatorios en constructor
- ✅ Inicializa campos de sistema de prioridades
- ✅ `FechaCreacion = timestamp` (punto de referencia)

**Nota**: Este constructor NO recibe ID, se asigna después desde Firestore

---

### 📋 SECCIÓN 5: Constructor Completo (Líneas 65-85)

```csharp
    // 🆕 Constructor adicional para cuando se leen datos completos de la BD  // Línea 64
    public Alerta(string devEUI, double lat, double lon, double bateria, DateTime timestamp, DateTime fechaCreacion,
                  string deviceId, string nombreVictima, string estado, DateTime? fechaLlegada, DateTime? fechaAtendida,
                  DateTime? fechaResuelto, DateTime? fechaTomada, string patrulleroAsignado,
                  int cantidadActivaciones = 1, DateTime? ultimaActivacion = null, string nivelUrgencia = "baja", bool esRecurrente = false)  // Línenes 65-68
    {
        DevEUI = devEUI;
        Lat = lat;
        Lon = lon;
        Bateria = bateria;
        Timestamp = timestamp;
        FechaCreacion = fechaCreacion;                     // 🏁 Separado del timestamp
        DeviceId = deviceId;
        NombreVictima = nombreVictima;
        Estado = estado;
        FechaLlegada = fechaLlegada;
        FechaAtendida = fechaAtendida;
        FechaResuelto = fechaResuelto;
        FechaTomada = fechaTomada;
        PatrulleroAsignado = patrulleroAsignado;

        // 🔥 NUEVOS CAMPOS
        CantidadActivaciones = cantidadActivaciones;      // Línea 84
        UltimaActivacion = ultimaActivacion ?? timestamp;  // Línea 85 - Null coalescing
        NivelUrgencia = nivelUrgencia;
        EsRecurrente = esRecurrente;
    }
```

**Propósito**: Reconstruir Alerta desde datos de BD  
**Parámetros opcionales**: Nuevos campos (cantidadActivaciones, ultimaActivacion, etc.)

---

### 📋 SECCIÓN 6: Métodos de Dominio (Líneas 88-160)

```csharp
    // 🎯 MÉTODO PARA CALCULAR NIVEL DE URGENCIA
    public string CalcularNivelUrgencia()                  // Línea 89
    {
        if (CantidadActivaciones >= 4) return "critica";
        if (CantidadActivaciones >= 2) return "media";
        return "baja";
    }

    // ⏰ MÉTODO PARA VERIFICAR SI DEBE ARCHIVARSE (5+ horas sin atender)  // Línea 96
    public bool DebeArchivarse()                           // Línea 97
    {
        var tiempoLimite = FechaCreacion.AddHours(5);      // 🔴 MAGIC NUMBER 5
        return DateTime.UtcNow > tiempoLimite && Estado == "disponible";
    }

    // 🕒 MÉTODO PARA VERIFICAR SI ESTÁ DENTRO DEL RANGO DE 10 MINUTOS  // Línea 103
    public bool EstaDentroDelRango()                       // Línea 104
    {
        var tiempoLimite = UltimaActivacion.AddMinutes(10);  // 🔴 MAGIC NUMBER 10
        return DateTime.UtcNow <= tiempoLimite;
    }

    // 🔥 MÉTODO PARA INCREMENTAR ACTIVACIONES
    public void IncrementarActivacion()                    // Línea 110
    {
        CantidadActivaciones++;
        UltimaActivacion = DateTime.UtcNow;
        Timestamp = DateTime.UtcNow;

        // Actualizar nivel de urgencia automáticamente
        NivelUrgencia = CalcularNivelUrgencia();

        // Marcar como recurrente si se activa más de una vez
        if (CantidadActivaciones > 1)
        {
            EsRecurrente = true;                           // Línea 123 - Auto-marca recurrencia
        }
    }

    // ❌ MÉTODO PARA MARCAR COMO VENCIDA
    public void MarcarComoVencida()                        // Línea 127
    {
        Estado = "vencida";
    }

    // 🎯 MÉTODO PARA OBTENER ESTADO COMO ENUM  // Línea 132
    public AlertaEstado EstadoAlerta
    {
        get
        {
            return Estado.ToLower() switch
            {
                "disponible" => AlertaEstado.Disponible,
                "tomada" => AlertaEstado.Tomada,
                "llegada" => AlertaEstado.Llegada,
                "atendida" => AlertaEstado.Atendida,
                "resuelto" => AlertaEstado.Resuelto,
                "noatendida" => AlertaEstado.NoAtendida,
                "vencida" => AlertaEstado.Vencida,
                "no_resuelta" => AlertaEstado.NoResuelta,
                _ => AlertaEstado.Disponible
            };
        }
    }
```

**Análisis**:
- ✅ Métodos de dominio encapsulan reglas de negocio
- 🔴 Magic numbers 5, 10 repetidos
- ✅ `EstadoAlerta` property transforma string → enum

---

### 📋 SECCIÓN 7: Conversión OpenData (Líneas 150-210)

```csharp
    // 📊 MÉTODO PARA CONVERTIR ALERTA EXPIRADA A OPENDATA
    /// <summary>
    /// Convierte una alerta expirada (vencida/no_resuelta) a OpenData con información limitada
    /// Se usa cuando la alerta NO fue resuelta completamente (no hay atestado policial)
    /// </summary>
    public backend_alert.Domain.Entities.OpenDataIncidente ConvertirAOpenDataSinAtestado()  // Línea 160
    {
        // Calcular tiempos si existen fechas
        double? tiempoRespuesta = FechaTomada.HasValue 
            ? (FechaTomada.Value - FechaCreacion).TotalMinutes 
            : null;                                         // Línea 165 - Minutos desde creación hasta toma
        
        double? tiempoLlegada = (FechaTomada.HasValue && FechaLlegada.HasValue)
            ? (FechaLlegada.Value - FechaTomada.Value).TotalMinutes
            : null;                                         // Línea 169 - Minutos desde toma hasta llegada

        // Determinar razón de no resolución
        string razonNoResolucion = Estado switch
        {
            "vencida" => "sin_patrullero_disponible",
            "no_resuelta" when FechaLlegada.HasValue => "atestado_incompleto",
            "no_resuelta" when FechaTomada.HasValue => "no_llego_a_tiempo",
            "no_resuelta" => "tiempo_expirado",
            _ => "desconocido"
        };
```

**Propósito**: Crear registros anonimizados para análisis público (Open Data)  
- Redondea coordenadas (3 decimales ≈ 111 metros)
- Clasifica violencia según otros datos
- Marca como "no verificado" si no hay atestado

---

## 🟣 ARCHIVO 4: IAlertaRepository.cs (Interfaz)
**Ruta**: `Domain/Interfaces/IAlertaRepository.cs`  
**Tamaño**: ~30 líneas  
**Responsabilidad**: Contrato entre Aplicación e Infraestructura

---

### 🎯 OBJETIVO PRINCIPAL
Define qué operaciones sobre alertas puede realizar la aplicación, SIN conocer cómo se persisten.

---

### 📋 MÉTODOS DEFINIDOS

```csharp
public interface IAlertaRepository
{
    Task SaveAsync(Alerta alerta);                                     // Crear nueva
    Task<List<Alerta>> ListarAlertasAsync();                           // Obtener todas
    Task<Alerta?> ObtenerPorIdAsync(string alertaId);                  // Por ID
    Task UpdateFieldsAsync(string alertaId, IDictionary<string, object> updates);  // Actualizar
    Task<Alerta?> BuscarAlertaRecienteAsync(string deviceId, DateTime desde);     // Últimos 10m
    Task<List<Alerta>> BuscarAlertasArchivadasAsync(string deviceId); // Vencidas
    Task ArchivarAlertasVencidas();                                    // Archived batch
    Task<List<Alerta>> ListarAlertasActivasAsync();                    // Solo no-archivadas
    Task<List<Alerta>> BuscarAlertasPorDeviceIdYTiempoAsync(string devEUI, DateTime fechaDesde);  // Rango
    Task<List<Alerta>> ObtenerAlertasPorRangoFechas(DateTime fechaInicio, DateTime fechaFin);     // Analytics
    Task<List<Alerta>> ObtenerAlertasPorEstadosYRangoAsync(string[] estados, DateTime fechaInicio, DateTime fechaFin);  // OpenData
}
```

**Análisis**:
- ✅ Métodos genéricos (no específicos de Firestore)
- ✅ Retorna `Task` para operaciones async
- ✅ Permite múltiples implementaciones (Firestore, MongoDB, SQL Server)
- 🟡 Algunos métodos NO se usan (ArchivarAlertasVencidas, ListarAlertasActivasAsync)

---

## 🔵 ARCHIVO 5: AlertaRepositoryFirestore.cs (Persistencia)
**Ruta**: `Infrastructure/Persistence/AlertaRepositoryFirestore.cs`  
**Tamaño**: ~350 líneas  
**Responsabilidad**: Traducción entre Alerta (dominio) ↔ Firestore (BD)

---

### 🎯 OBJETIVO PRINCIPAL
Implementar IAlertaRepository usando Google Cloud Firestore como BD.

---

### 📋 SECCIÓN 1: Constructor e Inyección (Líneas 1-13)

```csharp
public class AlertaRepositoryFirestore : IAlertaRepository           // Línea 11
{
    private readonly FirestoreDb _firestoreDb;                        // Línea 13

    public AlertaRepositoryFirestore(FirestoreDb firestoreDb)         // Línea 15
    {
        _firestoreDb = firestoreDb;
    }
```

**Análisis**:
- ✅ Inyecta `FirestoreDb` (singleton en Program.cs)
- ✅ Campo `readonly` (no puede reasignarse)

---

### 📋 SECCIÓN 2: SaveAsync (Crear nueva alerta) (Líneas 19-46)

```csharp
    public async Task SaveAsync(Alerta alerta)                        // Línea 19
    {
        // Asegura que el timestamp es UTC                            // Línea 21
        DateTime utcTimestamp = alerta.Timestamp.Kind == DateTimeKind.Utc
            ? alerta.Timestamp
            : alerta.Timestamp.ToUniversalTime();                     // Línea 23 - Conversión UTC

        // Asegura que fe chaCreacion también es UTC
        DateTime utcFechaCreacion = alerta.FechaCreacion.Kind == DateTimeKind.Utc  // Línea 26
            ? alerta.FechaCreacion
            : alerta.FechaCreacion.ToUniversalTime();

        await _firestoreDb.Collection("alertas").AddAsync(new         // Línea 30 - Crea doc nuevo
        {
            // Campos obligatorios (siempre presentes)
            devEUI = alerta.DevEUI,                                   // Línea 33
            lat = alerta.Lat,
            lon = alerta.Lon,
            bateria = alerta.Bateria,
            timestamp = utcTimestamp,                                 // Línea 36 - CONVERTIDO
            fechaCreacion = utcFechaCreacion,  // 🏁 NO se actualiza nunca  // Línea 37
            nombre_victima = alerta.NombreVictima,                    // Línea 38 - Mapping: NombreVictima → nombre_victima

            // 🔥 NUEVOS CAMPOS SISTEMA DE PRIORIDADES
            cantidadActivaciones = alerta.CantidadActivaciones,       // Línea 41
            ultimaActivacion = utcTimestamp,                          // Línea 42
            nivelUrgencia = alerta.NivelUrgencia,                     // Línea 43
            esRecurrente = alerta.EsRecurrente,                       // Línea 44

            // Campos opcionales (por defecto o nulos)
            estado = alerta.Estado,                                   // Línea 47
            fechaLlegada = alerta.FechaLlegada,
            fechaAtendida = alerta.FechaAtendida,
            fechaResuelto = alerta.FechaResuelto,
            fechaTomada = alerta.FechaTomada,
            patrulleroAsignado = alerta.PatrulleroAsignado
        });
    }
```

🔴 **PROBLEMA P5: DateTime conversion duplicada**
```
✅ Aquí hacemos UTC:
   DateTime utcTimestamp = alerta.Timestamp.Kind == DateTimeKind.Utc ? ... : ...ToUniversalTime()

✗ Si los DataTimes eran ya UTC, pasamos 2 veces por TryParse

✅ SOLUCIÓN: Centralizar conversion
   private class FirestoreMapper {
       public static Google.Cloud.Firestore.Timestamp ToFirestoreTimestamp(DateTime dt) {
           var utc = DateTime.SpecifyKind(dt, DateTimeKind.Utc);
           return Google.Cloud.Firestore.Timestamp.FromDateTime(utc);
       }
   }
```

---

### 📋 SECCIÓN 3: UpdateFieldsAsync (Actualizar campos) (Líneas 53-78)

```csharp
    public async Task UpdateFieldsAsync(string alertaId, IDictionary<string, object> updates)  // Línea 53
    {
        if (string.IsNullOrEmpty(alertaId))                           // Línea 55
            throw new ArgumentException("alertaId es requerido", nameof(alertaId));

        var docRef = _firestoreDb.Collection("alertas").Document(alertaId);  // Línea 58
        
        // Convertir DateTime en Timestamp para asegurar consistencia en Firestore  // Línea 59
        var normalized = new Dictionary<string, object>();            // Línea 60
        foreach (var kv in updates)                                   // Línea 61
        {
            if (kv.Value is DateTime dt)                             // Línea 63
            {
                normalized[kv.Key] = Google.Cloud.Firestore.Timestamp.FromDateTime(dt.ToUniversalTime());  // Línea 65
            }
            else if (kv.Value is DateTimeOffset dto)                 // Línea 67
            {
                normalized[kv.Key] = Google.Cloud.Firestore.Timestamp.FromDateTime(dto.UtcDateTime);
            }
            else
            {
                normalized[kv.Key] = kv.Value!;                      // Línea 72
            }
        }

        Console.WriteLine($"[AlertaRepo] UpdateFieldsAsync: alertaId={alertaId} updates={{ {string.Join(", ", normalized.Keys)} }}");  // Línea 75
        await docRef.UpdateAsync(normalized);                         // Línea 76
    }
```

**Propósito**: Actualizar selectivamente (field-level), no reemplazar documento completo.

**Ejemplo de uso** (desde RegistrarAlertaUseCase):
```csharp
var updates = new Dictionary<string, object> {
    { "cantidadActivaciones", 2 },
    { "nivelUrgencia", "media" },
    { "timestamp", DateTime.UtcNow }  // ← Will be converted aquí
};
await _alertaRepository.UpdateFieldsAsync(alertaId, updates);
```

**Análisis**:
- ✅ Validación de alertaId
- ✅ Conversión automática DateTime → Firestore.Timestamp
- ✅ UpdateAsync es atómico en Firestore
- 🔴 **P5**: Duplicación de lógica (mismo código en SaveAsync)

---

### 📋 SECCIÓN 4: ObtenerPorIdAsync (Leer por ID) (Líneas 80-157)

Este método lee un documento completo y reconstruye la entidad Alerta. Es LARGO (~80 líneas) porque:

```csharp
public async Task<Alerta?> ObtenerPorIdAsync(string alertaId)        // Línea 80
{
    if (string.IsNullOrEmpty(alertaId))
        return null;

    var docRef = _firestoreDb.Collection("alertas").Document(alertaId);  // Obtener referencia
    var snapshot = await docRef.GetSnapshotAsync();                      // Ejecutar query

    if (!snapshot.Exists)
        return null;

    var data = snapshot.ToDictionary();                                  // Convertir a diccionario
    string documentId = snapshot.Id;                                     // Obtener ID doc

    // EXTRACTO DE LECTURA (MILES de lineas de nullchecks):
    DateTime fecha = DateTime.MinValue;
    if (data.ContainsKey("timestamp") && data["timestamp"] is Google.Cloud.Firestore.Timestamp ts)  // 🔴 Repetido N veces
    {
        fecha = ts.ToDateTime();
    }

    double lat = data.ContainsKey("lat") ? Convert.ToDouble(data["lat"]) : 0;  // Nullable → double
    // ... etc para cada campo ...

    var alerta = new Alerta(
        data.ContainsKey("devEUI") ? data["devEUI"]?.ToString() ?? "" : "",
        lat, lon, bateria, fecha, fechaCreacion,
        deviceId, nombreVictima, estado,
        fechaLlegada, fechaAtendida, fechaResuelto, fechaTomada, patrulleroAsignado,
        cantidadActivaciones, ultimaActivacion, nivelUrgencia, esRecurrente
    );

    alerta.Id = documentId;  // ✅ Asignar ID del documento
    return alerta;
}
```

🔴 **PROBLEMAS**:
- P1: **Código gigante** (80 líneas para 1 método)
- P2: **Repetición** del mismo patrón para cada campo
- P3: **Null-checking** tedioso

---

### 📋 SECCIÓN 5: ListarAlertasAsync (Leer todas) (Líneas 159-234)

Similar a ObtenerPorIdAsync pero con LOOP:

```csharp
public async Task<List<Alerta>> ListarAlertasAsync()                 // Línea 159
{
    var snapshot = await _firestoreDb.Collection("alertas")
        .OrderByDescending("timestamp")                               // Ordenar por más recientes
        .GetSnapshotAsync();                                          // ← Obtiene TODAS

    var alertas = new List<Alerta>();
    foreach (var doc in snapshot.Documents)                           // Para cada documento
    {
        // ... mismo null-checking tedioso para cada campo ...
        alerta.Id = documentId;
        alertas.Add(alerta);
    }
    return alertas;
}
```

🔴 **PROBLEMA P3: ListarAlertasAsync NO tiene LIMIT**
```
❌ await _firestoreDb.Collection("alertas")
       .OrderByDescending("timestamp")
       .GetSnapshotAsync();  ← SIN LIMIT

A 10,000 alertas = 50MB descargado
A 100,000 alertas = Out of Memory

Usado en RegistrarAlertaUseCase línea 55:
    var todasLasAlertas = await _alertaRepository.ListarAlertasAsync();
```

---

### 📋 SECCIÓN 6: BuscarAlertaRecienteAsync (Query filtrado) (Líneas 236-310)

```csharp
public async Task<Alerta?> BuscarAlertaRecienteAsync(string deviceId, DateTime desde)  // Línea 236
{
    Console.WriteLine($"[AlertaRepo] BuscarAlertaRecienteAsync: deviceId={deviceId} desde={desde:O}");

    // Ordenar por timestamp descendente y limitar a 1 para obtener la alerta MÁS RECIENTE  // Línea 240
    var query = _firestoreDb.Collection("alertas")
        .WhereEqualTo("devEUI", deviceId)                             // Línea 242
        .WhereGreaterThanOrEqualTo("timestamp", desde)                // Línea 243
        .OrderByDescending("timestamp")                               // Línea 244
        .Limit(1);                                                    // Línea 245 - ✅ LIMIT aquí

    var snapshot = await query.GetSnapshotAsync();

    if (snapshot.Documents.Count > 0)
    {
        // ... mismo null-checking ...
        return alerta;
    }

    return null;
}
```

**Análisis**:
- ✅ USA `.Limit(1)` (obtiene solo 1 documento)
- ✅ Filtro en BD: __WHERE devEUI = X AND timestamp >= Y__
- ✅ Ordenado descendente (más reciente primero)
- 🟡 Requiere índice compuesto en Firestore (devEUI, timestamp)

---

### 📋 SECCIÓN 7: Otros métodos (Líneas 312-350+)

```csharp
// 🔥 BUSCAR ALERTAS ARCHIVADAS DE UN DISPOSITIVO
public async Task<List<Alerta>> BuscarAlertasArchivadasAsync(string deviceId) { ... }

// ⏰ ARCHIVAR ALERTAS VENCIDAS (5+ horas sin atender)
public async Task ArchivarAlertasVencidas() { ... }

// REST DE MÉTODOS STUBS O VACÍOS
```

---

## 🟢 ARCHIVO 6: UserRepositoryFirestore.cs (Persistencia Usuarios)
**Ruta**: `Infrastructure/Persistence/UserRepositoryFirestore.cs`  
**Tamaño**: ~400 líneas  
**Responsabilidad**: Gestión de usuarios en Firestore

---

### 🎯 MÉTODOS CRÍTICOS PARA MÓDULO 1

#### 1. **BuscarPorDeviceIdAsync** (Línea 85)

```csharp
public async Task<UsuarioDto?> BuscarPorDeviceIdAsync(string deviceId)  // Línea 85
{
    var query = _firestoreDb.Collection("users").WhereEqualTo("device_id", deviceId);  // Línea 87
    var snapshot = await query.GetSnapshotAsync();
    foreach (var doc in snapshot.Documents)
    {
        return doc.ConvertTo<UsuarioDto>();                          // Línea 91
    }
    return null;
}
```

**Propósito**: Correlacionar dispositivo → usuario  
**Usado en**: AlertaController línea 148

---

#### 2. **ObtenerTokensFcmPorRoleAsync** (Línea 252)

```csharp
public async Task<List<string>> ObtenerTokensFcmPorRoleAsync(string role, bool soloActivos = true)  // Línea 252
{
    try
    {
        // 🔧 SOLUCIÓN: Usar ListarUsuariosAsync() y filtrar en memoria  // Línea 256
        var todosUsuarios = await ListarUsuariosAsync(limite: 500);   // Línea 257 - Obtén hasta 500
        
        // Filtrar por role
        var usuariosPorRole = todosUsuarios.Where(u =>
            u.Role?.ToLower() == role?.ToLower()).ToList();           // Línea 261 - Filtro en memoria

        // Filtrar por estado activo si se requiere
        var usuariosFiltrados = soloActivos
            ? usuariosPorRole.Where(u => u.Estado == "activo").ToList()
            : usuariosPorRole;

        var tokens = new List<string>();

        foreach (var usuario in usuariosFiltrados)                    // Línea 269 - Loop
        {
            if (!string.IsNullOrEmpty(usuario.FcmToken))             // Línea 276 - Validar token
            {
                // Verificar si está conectado recientemente
                if (usuario.UltimaConexion.HasValue)                 // Línea 280
                {
                    var minutosDesdeUltimaConexion = (DateTime.UtcNow - usuario.UltimaConexion.Value).TotalMinutes;
                    
                    // Solo incluir tokens de usuarios conectados en las últimas 24 horas  // Línea 283
                    if (minutosDesdeUltimaConexion <= 1440)          // 1440 = 24 horas
                    {
                        tokens.Add(usuario.FcmToken);
                    }
                }
                else
                {
                    // Si no hay timestamp de última conexión, incluir el token
                    tokens.Add(usuario.FcmToken);
                }
            }
        }

        return tokens;
    }
    catch (Exception ex)
    {
        Console.WriteLine($"[ObtenerTokensFcmPorRoleAsync] Error: {ex.Message}");
        return new List<string>();
    }
}
```

**Análisis**:
- ✅ Limita a 500 usuarios (evita OOM)
- ✅ Filtro en memoria por role
- ✅ Verifica conectividad (últimas 24 horas)
- ✅ Manejo de excepciones silencioso (no interrumpe flujo)

---

## 🔶 ARCHIVO 7: ListarAlertasUseCase.cs
**Ruta**: `Application/UseCases/ListarAlertasUseCase.cs`  
**Tamaño**: ~15 líneas  
**Responsabilidad**: Caso de uso simple: listar todas las alertas

---

```csharp
public class ListarAlertasUseCase
{
    private readonly IAlertaRepository _alertaRepository;      // Línea 6

    public ListarAlertasUseCase(IAlertaRepository alertaRepository)  // Línea 8
    {
        _alertaRepository = alertaRepository;
    }

    public async Task<List<Alerta>> EjecutarAsync()            // Línea 13
    {
        return await _alertaRepository.ListarAlertasAsync();   // Línea 15 - Delega directo
    }
}
```

**Análisis**:
- ✅ Patrón de 1 responsabilidad pura
- 🟡 MUY simple, casi un wrapper (podría eliminarse)
- ✅ Permite insertar lógica futura (filtros, paginación)

---

## 🟠 ARCHIVO 8: IUserRepositoryFirestore.cs (Interfaz Usuarios)
**Ruta**: `Domain/Interfaces/IUserRepositoryFirestore.cs`  
**Tamaño**: ~30 líneas  
**Responsabilidad**: Contrato para operaciones con usuarios

---

```csharp
public interface IUserRepositoryFirestore
{
    // Búsquedas básicas
    Task<UsuarioDto?> BuscarPorDniAsync(string dni);
    Task<UsuarioDto?> BuscarPorUidAsync(string uid);
    Task<List<UsuarioDto>> BuscarPorRolAsync(string rol);
    Task<string?> GetRoleByUidAsync(string uid);
    Task VincularDispositivoAsync(VincularDispositivoDto vincularDto);
    Task<UsuarioDto?> BuscarPorDeviceIdAsync(string deviceId);  // ← CRÍTICA PARA MÓDULO 1

    // Registro de usuarios
    Task<string> RegistrarUsuarioAsync(Usuario usuario);
    Task<Usuario?> BuscarUsuarioPorEmailAsync(string email);
    Task<Usuario?> BuscarUsuarioPorDniAsync(string dni);
    Task<List<Usuario>> ListarUsuariosPorRoleAsync(string role);

    // Listado y edición
    Task<List<Usuario>> ListarUsuariosAsync(int limite = 50, string? filtroRole = null);
    Task<bool> EditarUsuarioAsync(Usuario usuario);

    // FCM Push Notifications
    Task<bool> ActualizarFcmTokenAsync(string uid, string fcmToken);
    Task<List<string>> ObtenerTokensFcmPorRoleAsync(string role, bool soloActivos = true);  // ← CRÍTICA
    Task<bool> ActualizarUltimaConexionAsync(string uid);
    Task<List<Usuario>> ObtenerUsuariosConFcmActivoAsync(string? role = null);
}
```

---

## 🎯 RESUMEN: FLUJO COMPLETO WEBHOOK → BD

### **Timeline: Webhook TTS recibido → Alerta guardada**

```
T=0.00s  POST /api/alerta/lorawan-webhook
         JsonElement body (TTS JSON)
         
T=0.10s  AlertaController.RegistrarLorawanWebhook()
         ├─ Parse JSON end_device_ids → devEUI, deviceId
         ├─ Decodifica frm_payload Base64
         ├─ Parse JSON decodificado → GPS, Battery
         ├─ BuscarPorDeviceIdAsync(deviceId) → UsuarioDto
         │  └─ Firestore: SELECT * FROM users WHERE device_id=X
         └─ Crea Alerta entity (CantidadActivaciones=1, NivelUrgencia="baja")

T=0.20s  await _registrarAlertaUseCase.EjecutarAsync(alerta)
         RegistrarAlertaUseCase.EjecutarAsync()
         ├─ BuscarAlertaRecienteAsync(devEUI, -10m)
         │  └─ Firestore: SELECT * FROM alertas 
         │     WHERE devEUI=X AND timestamp>=NOW-10m 
         │     ORDER BY timestamp DESC LIMIT 1
         │
         ├─ SI encontrada Y estado ACTIVO:
         │  ├─ CantidadActivaciones++
         │  ├─ NivelUrgencia = CalcularNivelUrgencia()
         │  └─ UpdateFieldsAsync() → Firestore UPDATE
         │
         └─ SI NO encontrada:
            ├─ ListarAlertasAsync() → Obtener TODAS 🔴 PROBLEMA P3
            ├─ Filtrar por DevEUI, ordenar, tomar primera
            ├─ Calcular tiempo transcurrido
            ├─ SI >5 horas DESDE anterior:
            │  └─ Nueva alerta (reset)
            │     Alerta.CantidadActivaciones = 1
            │     Alerta.NivelUrgencia = "baja"
            │     Alerta.EsRecurrente = false
            ├─ SI <5 horas:
            │  ├─ RECURRENCIA
            │  ├─ Alerta.CantidadActivaciones = anterior + 1
            │  ├─ Alerta.NivelUrgencia = "critica" 🔴
            │  ├─ Alerta.EsRecurrente = true
            │  └─ Marcar anterior como "vencida"/"no_resuelta"
            │     UpdateFieldsAsync(anteriorId, {estado: "vencida"})
            └─ SaveAsync(alerta) → Firestore ADD

T=0.50s  await _hubContext.Clients.All.SendAsync("RecibirAlerta", ...)
         SignalR broadcast a web clients

T=0.60s  await _fcmService.EnviarNotificacionMultipleAsync(...)
         FCM push a dispositivos móviles patrulleros
         (ObtenerTokensFcmPorRoleAsync("patrullero"))

T=1.00s  return Ok({estado: "Despachada", ...})
         Respuesta HTTP 200 a TTS

TOTAL: ~1 segundo de procesamiento
```

---

## 📊 MATRIZ RESUMEN: PROBLEMAS × ARCHIVOS

| Problema | AlertaController | RegistrarAlertaUseCase | Alerta.cs | Repository |
|----------|------------------|----------------------|-----------|-----------|
| P1: Console.WriteLine | ✅ Línea 45 | ✅ Línea 16+ | ❌ | ✅ Línea 19+ |
| P2: GPS sin validación | ✅ Línea 92-108 | ❌ | ❌ | ❌ |
| P3: ListarAlertas() sin limite | ❌ | ✅ Línea 55 | ❌ | ✅ Línea 159 |
| P4: Magic numbers | ❌ | ✅ Línea 15,72,146 | ✅ Línea 97,104 | ❌ |
| P5: DateTime conversion duplicada | ❌ | ❌ | ❌ | ✅ Línea 23,65 |
| P6: Magic strings TTS | ✅ Línea 57+ | ❌ | ❌ | ❌ |
| P7: Sin índices Firestore | ❌ | ❌ | ❌ | ✅ (Config) |
| P8: Métodos largos | ✅ 300+ líneas | ✅ 130 líneas | ❌ | ✅ 350+ líneas |
| P9: Excepciones genéricas | ✅ Línea 137 | ❌ | ❌ | ✅ Línea 321 |
| P10: Tests limitados | ✅ NO HAY | ✅ LIMITED | ✅ NO HAY | ✅ NO HAY |

---

**FIN DEL ANÁLISIS PROFUNDO**
