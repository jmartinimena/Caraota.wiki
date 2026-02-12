# 🛡️ Quick Start Guide: Caraota Interceptor

The `MapleInterceptor` is the core orchestrator of the **Caraota.NET** suite. It is designed to intercept, decrypt, and manipulate MapleStory network traffic in real-time, leveraging the `WinDivert` driver to ensure maximum performance with minimal latency.

## 🚀 Prerequisites

* **Administrator Privileges**: WinDivert requires elevated permissions to manage the network stack.
* **WinDivert Binaries**: Ensure that `WinDivert.dll` and `WinDivert64.sys` are present in your project's output directory.
* **Architecture**: The project should preferably be compiled for **x64**.

---

## 💻 Example Code

While this library is compatible with any **.NET 10** application—not just console apps—I have chosen to provide a console-based example for the sake of simplicity.
Below is a base implementation for a console application that monitors MapleStory traffic.

```csharp
using Caraota.NET.Common.Events;
using Caraota.NET.Common.Attributes;
using Caraota.NET.Infrastructure.TCP;
using Caraota.NET.Infrastructure.Interception;

// Initialize the core interceptor engine
using MapleInterceptor interceptor = new();

// Subscribe to global system events
interceptor.ErrorOcurred += OnException;
interceptor.HandshakeReceived += OnHandshake; // Triggered on initial connection or IV reset
interceptor.SessionMonitor.Disconnected += OnDisconnected;

// Subscribe to generic traffic streams (Post-Decryption)
interceptor.Outgoing.Received += OnOutgoingReceived;
interceptor.Incoming.Received += OnIncomingReceived;

// Scans the provided class for methods decorated with [Outgoing] or [Incoming] attributes.
// This replaces manual registration and uses high-speed delegates for execution.
interceptor.SetHandlers<PacketHandlers>();

// Start filtering traffic on specific MapleStory Channel ports
// This uses the custom PortRange indexer for clean configuration
interceptor.StartListening(PortRange.Any[7575..7578]);

StartMessage();

void StartMessage()
{
    Console.ForegroundColor = ConsoleColor.Gray;
    Console.WriteLine("Waiting for handshake...");
    Console.WriteLine(new string('=', 32));
    Console.ResetColor();
    Console.ReadLine();
}

/// <summary>
/// Global exception handler for the WinDivert driver and packet processing logic.
/// </summary>
void OnException(Exception e)
{
    Console.ForegroundColor = ConsoleColor.Red;
    Console.WriteLine($"[ERROR]");
    Console.WriteLine($"[{DateTime.Now:HH:mm:ss}] {e.Message}");
    if (e.InnerException is not null)
        Console.WriteLine($"[{DateTime.Now:HH:mm:ss}] {e.InnerException.Message}");
    Console.WriteLine(new string('=', 32));
    Console.ResetColor();
}

/// <summary>
/// Fires when the server sends the Handshake packet. 
/// Essential for synchronizing the Shanda/AES IV vectors.
/// </summary>
void OnHandshake(HandshakeEventArgs args)
{
    Console.ForegroundColor = ConsoleColor.Yellow;
    Console.WriteLine($"[{args.FormattedTime}]");
    Console.WriteLine($"Handshake -> Version {args.Version}, RIV {Convert.ToHexString(args.RIV.ToArray())}, SIV {Convert.ToHexString(args.SIV.ToArray())}, Locale {args.Locale}");
    Console.WriteLine($"Incoming[{args.Opcode}] -> {Convert.ToHexString(args.Payload.ToArray())}");
    Console.WriteLine(new string('=', 32));
    Console.ResetColor();
}

void OnDisconnected()
{
    Console.ForegroundColor = ConsoleColor.Red;
    Console.WriteLine("Disconnected...");
    Console.WriteLine(new string('=', 32));
    Console.ResetColor();

    StartMessage();
}

/// <summary>
/// Processes decrypted Outgoing packets (Client -> Server).
/// </summary>
void OnOutgoingReceived(MaplePacketEventArgs args)
{
    if (args.Hijacked) // Check if the packet was modified by another handler
    {
        Console.ForegroundColor = ConsoleColor.Yellow;
        Console.WriteLine("[Hijacked]");
    }

    Console.ForegroundColor = ConsoleColor.Blue;
    Console.WriteLine($"[{args.Packet.FormattedTime}({args.Packet.IVStr})]");
    Console.WriteLine($"Outgoing[{args.Packet.Opcode}] -> {args.Packet.ToHexString()}");
    Console.WriteLine(new string('=', 32));
    Console.ResetColor();
}

/// <summary>
/// Processes decrypted Incoming packets (Server -> Client).
/// </summary>
void OnIncomingReceived(MaplePacketEventArgs args)
{
    if (args.Hijacked)
    {
        Console.ForegroundColor = ConsoleColor.Yellow;
        Console.WriteLine("[Hijacked]");
    }

    Console.ForegroundColor = ConsoleColor.Magenta;
    Console.WriteLine($"[{args.Packet.FormattedTime}({args.Packet.IVStr})]");
    Console.WriteLine($"Incoming[{args.Packet.Opcode}] -> {args.Packet.ToHexString()}");
    Console.WriteLine(new string('=', 32));
    Console.ResetColor();
}

/// <summary>
/// Decoupled Logic Container.
/// Methods must match the (MaplePacketEventArgs args) signature.
/// </summary>
public class PacketHandlers
{
    // [Outgoing(46)] maps this method to the General Chat opcode (0x2E).
    // The engine binds this via a static delegate for zero-overhead invocation.
    [Outgoing(46)]
    public static void OnOutGeneralChat(MaplePacketEventArgs args)
    {
        // Using PacketReader for non-destructive payload parsing
        var reader = args.Packet.GetReader();
        string message = reader.ReadString();

        Console.ForegroundColor = ConsoleColor.Yellow;
        Console.WriteLine($"Message detected: {message}");
        Console.WriteLine(new string('=', 32));
        Console.ResetColor();
    }
}
```

<img width="802" height="604" alt="{EEDD2F59-C120-4AF4-8F8B-B1DEAFBB5BB4}" src="https://github.com/user-attachments/assets/95c9d036-154e-4643-aff7-5f2b34e60d53" />


