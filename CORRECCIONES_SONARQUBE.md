# Resumen de Ajustes Realizados - Revisión SonarQube
# documento realizado por Andres Castro
## 📋 Resumen General

Tras el análisis efectuado con SonarQube, se corrigieron más de **28 incidencias** relacionadas con la calidad del código, incluyendo:
- ✅ 3 vulnerabilidades críticas de seguridad  
- ✅ Más de 15 problemas asociados a falta de encapsulación  
- ✅ 5 fallos en el manejo de excepciones  
- ✅ Varias recomendaciones sobre mejores prácticas de programación  

---

## 🔍 Detalle de Mejoras por Archivo

### 1. **BadDb.cs** — Capa de Datos

#### Hallazgos Corregidos:
- **S2068**: Uso de contraseña expuesta dentro del ConnectionString  
- **S1104**: Campo público sin encapsulación  
- **S2223**: Campo estático modificable sin control  
- **Manejo de recursos**: No liberaba correctamente conexiones

#### Ajustes Aplicados:
```csharp
// ANTES
public static string ConnectionString = "Server=localhost;Password=SuperSecret123!";

// DESPUÉS
private static string _connectionString = string.Empty;
public static string ConnectionString
{
    get => _connectionString;
    set => _connectionString = value ?? throw new ArgumentNullException(nameof(value));
}

// Liberación de recursos con using
using var conn = new SqlConnection(ConnectionString);
using var cmd = new SqlCommand(sql, conn);

###Logger.cs — Sistema de Logging
// ANTES
public static bool Enabled = true;
public static void Try(Action a)
{
    try { a(); } catch { }
}

// DESPUÉS
private static bool _enabled = true;
public static bool Enabled
{
    get => _enabled;
    set => _enabled = value;
}

public static void Try(Action a)
{
    try
    {
        a();
    }
    catch (Exception ex)
    {
        Log($"Error capturado: {ex.Message}");
    }
}

###Order.cs — Entidad Principal
// ANTES
public int Id;
public string CustomerName;
public string ProductName;
public int Quantity;
public decimal UnitPrice;

// DESPUÉS
public int Id { get; set; }
public string CustomerName { get; set; } = string.Empty;
public string ProductName { get; set; } = string.Empty;
public int Quantity { get; set; }
public decimal UnitPrice { get; set; }

###OrderService.cs — Lógica de Negocio
// ANTES
public static List<Order> LastOrders = new List<Order>();
var o = new Order { Id = new Random().Next(1, 9999999) };

// DESPUÉS
private static readonly List<Order> _lastOrders = new List<Order>();
public static ReadOnlyCollection<Order> LastOrders => _lastOrders.AsReadOnly();

private static int GenerateSecureRandomId()
{
    using var rng = RandomNumberGenerator.Create();
    var bytes = new byte[4];
    rng.GetBytes(bytes);
    return Math.Abs(BitConverter.ToInt32(bytes, 0) % 9999999) + 1;
}
###CreateOrderUseCase.cs — Caso de Uso
// ANTES
public Order Execute(string customer, string product, int qty, decimal price)
{
    System.Threading.Thread.Sleep(1500);
    return order;
}

// DESPUÉS
public static async Task<Order> ExecuteAsync(string customer, string product, int qty, decimal price)
{
    await Task.Delay(1500);
    return order;
}

###OrdersController.cs — Controlador API
// ANTES
public string DoNothing() => "This controller does nothing...";

// DESPUÉS
private const string InfoMessage = "This controller does nothing...";
public static string GetInfo() => InfoMessage;

###Program.cs — Configuración de la API
// ANTES
builder.Services.AddCors(o => o.AddPolicy("bad", p => p.AllowAnyOrigin()));
var x = new Random().Next();
if (x % 13 == 0) throw new Exception("random failure");
app.Use(async (ctx, next) => { try { await next(); } catch { } });
app.Run();

// DESPUÉS
builder.Services.AddCors(o => o.AddPolicy("restrictedCors", p =>
{
    p.WithOrigins("http://localhost:3000", "https://localhost:5001")
     .AllowAnyHeader()
     .AllowAnyMethod();
}));

using var rng = RandomNumberGenerator.Create();
var bytes = new byte[4];
rng.GetBytes(bytes);
var x = Math.Abs(BitConverter.ToInt32(bytes, 0));

if (x % 13 == 0)
{
    throw new InvalidOperationException("Fallo aleatorio en health check");
}

app.Use(async (ctx, next) =>
{
    try
    {
        await next();
    }
    catch (Exception ex)
    {
        Logger.Log($"Error en request: {ex.Message}");
        ctx.Response.StatusCode = 500;
        await ctx.Response.WriteAsync("Error interno del servidor");
    }
});

await app.RunAsync();

###appsettings.json — Configuración
// ANTES
{
  "ConnectionStrings": {
    "Sql": "...Password=YourPassword123!..."
  }
}

// DESPUÉS
{
  "ConnectionStrings": {
    "Sql": "Server=localhost;Database=master;User Id=sa;TrustServerCertificate=True"
  }
}
###Comandos de Verificación
dotnet build

dotnet sonarscanner begin /k:"BadCleanArch" /d:sonar.host.url="http://localhost:9000" /d:sonar.token="tu-token"
dotnet build
dotnet sonarscanner end /d:sonar.token="tu-token"
