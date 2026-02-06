# 🛡️ Guía de Inicio Rápido: Caraota Interceptor

El `MapleInterceptor` es el orquestador central de la suite **Caraota.NET**. Está diseñado para interceptar, descifrar y manipular el tráfico de red de MapleStory en tiempo real, utilizando el driver `WinDivert` para garantizar el máximo rendimiento con una latencia mínima.

## 🚀 Requisitos Previos

* **Privilegios de Administrador**: WinDivert requiere permisos elevados para manejar el stack de red.
* **Binarios de WinDivert**: Asegúrate de tener `WinDivert.dll` y `WinDivert64.sys` en el directorio de salida de tu proyecto.
* **Arquitectura**: El proyecto debe compilarse preferiblemente para **x64**.

---

## 🛠️ Conceptos de la Arquitectura

Para mantener la flexibilidad y el rendimiento, el interceptor delega responsabilidades en tres módulos clave:

1.  **PacketDispatcher**: Maneja el flujo de paquetes ya descifrados hacia tu aplicación de forma asíncrona.
2.  **SessionMonitor**: Supervisa el estado de la conexión y detecta eventos de desconexión.
3.  **HijackManager**: Permite la inyección de paquetes personalizados y la modificación de tráfico (MITM).

---

## 💻 Código de Ejemplo

A continuación, se muestra una implementación base para una aplicación de consola que monitorea el tráfico de MapleStory.

```csharp
using Caraota.NET.Common.Events;
using Caraota.NET.Infrastructure.Interception;

// Inicialización del interceptor con el patrón 'using' para asegurar la liberación del driver
using MapleInterceptor interceptor = new();

// --- Suscripción a Eventos de Ciclo de Vida ---
interceptor.ErrorOcurred += OnException;
interceptor.HandshakeReceived += OnHandshake;
interceptor.SessionMonitor.Disconnected += OnDisconnected;

// --- Suscripción al Flujo de Paquetes (Criptografía ya resuelta) ---
interceptor.PacketDispatcher.OutgoingReceived += OnOutgoingReceived;
interceptor.PacketDispatcher.IncomingReceived += OnIncomingReceived;

// Inicio de la escucha en el puerto del Game Server (ej: 7575)
interceptor.StartListening(port: 7575);

StartMessage();

#region Handlers

void StartMessage()
{
    Console.ForegroundColor = ConsoleColor.Gray;
    Console.WriteLine("Waiting for handshake...");
    Console.WriteLine(new string('=', 32));
    Console.ResetColor();
    Console.ReadLine();
}

Task OnDisconnected()
{
    Console.ForegroundColor = ConsoleColor.Red;
    Console.WriteLine("Desconectado de la sesión actual...");
    Console.WriteLine(new string('=', 32));
    Console.ResetColor();

    StartMessage();
    return Task.CompletedTask;
}

Task OnException(Exception e)
{
    Console.ForegroundColor = ConsoleColor.Red;
    Console.WriteLine($"[ERROR]");
    Console.WriteLine($"[{DateTime.Now:HH:mm:ss}] {e.Message}");
    if (e.InnerException is not null)
        Console.WriteLine($"[{DateTime.Now:HH:mm:ss}] {e.InnerException.Message}");
    
    Console.WriteLine(new string('=', 32));
    Console.ResetColor();
    return Task.CompletedTask;
}

Task OnHandshake(HandshakeEventArgs args)
{
    Console.ForegroundColor = ConsoleColor.Yellow;
    Console.WriteLine($"[{args.FormattedTime}]");
    Console.WriteLine($"Handshake -> Version {args.Version}, Locale {args.Locale}");
    Console.WriteLine($"RIV {Convert.ToHexString(args.RIV.ToArray())} | SIV {Convert.ToHexString(args.SIV.ToArray())}");
    Console.WriteLine(new string('=', 32));
    Console.ResetColor();
    return Task.CompletedTask;
}

Task OnOutgoingReceived(MaplePacketEventArgs args)
{
    // Verificamos si el paquete es original o inyectado/modificado
    if (args.Hijacked)
    {
        Console.ForegroundColor = ConsoleColor.Cyan;
        Console.Write("[Hijacked] ");
    }

    Console.ForegroundColor = ConsoleColor.Blue;
    Console.WriteLine($"[{args.Packet.FormattedTime} (IV: {args.Packet.IVStr})]");
    Console.WriteLine($"Outgoing[{args.Packet.Opcode:X4}] -> {args.Packet.ToHexString()}");
    Console.WriteLine(new string('=', 32));
    Console.ResetColor();
    return Task.CompletedTask;
}

Task OnIncomingReceived(MaplePacketEventArgs args)
{
    if (args.Hijacked)
    {
        Console.ForegroundColor = ConsoleColor.Cyan;
        Console.Write("[Hijacked] ");
    }

    Console.ForegroundColor = ConsoleColor.Magenta;
    Console.WriteLine($"[{args.Packet.FormattedTime} (IV: {args.Packet.IVStr})]");
    Console.WriteLine($"Incoming[{args.Packet.Opcode:X4}] -> {args.Packet.ToHexString()}");
    Console.WriteLine(new string('=', 32));
    Console.ResetColor();
    return Task.CompletedTask;
}

#endregion