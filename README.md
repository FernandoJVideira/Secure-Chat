# Secure Chat

Multi-client chat with a central server, built for the course Tópicos de Segurança (TeSP PSI, Politécnico de Leiria, 2021/22). Clients connect to one TCP server, which relays messages and files between them.

## Team

- Fernando Videira ([@FernandoJVideira](https://github.com/FernandoJVideira))
- João Ferreira ([@JPTRON](https://github.com/JPTRON))
- Rodrigo Carreira ([@RFCarreira33](https://github.com/RFCarreira33))

## Features

- Sign in and sign up (WinForms login screen). A successful sign up opens the chat directly.
- Group chat: a message sent by one client is relayed by the server to the other connected clients. Messages are limited to 100 characters.
- File sending: any file picked in the client is relayed to all connected clients; clicking a received file entry opens a save dialog.
- Online-user counter, updated when clients connect or disconnect.
- Server and disconnect notices ("'user' connected" / "'user' disconnected") shown in the chat.
- Server console output and a `logs.txt` file (appended in the server's working directory) with connects, disconnects, messages and file names.
- The server refuses a login for a username that already has an open chat session.

## Security design

Everything below is taken from the code (`Projeto/LoginForm.cs`, `Projeto/ChatForm.cs`, `Server/Program.cs`, `Server/BDHandler.cs`).

**Framing.** Both sides use `ProtocolSI` (`EI.SI`) packets. Command types used:

| Command | Use |
|---|---|
| `USER_OPTION_4` | login request (client to server); online-user count (server to client) |
| `USER_OPTION_5` | sign-up request |
| `DATA` | login/sign-up result text; chat messages |
| `ACK` | end of login/sign-up reply; acknowledgement of `SECRET_KEY` and `IV` |
| `USER_OPTION_1` | username when opening the chat connection; file name when sending a file |
| `PUBLIC_KEY` | client RSA public key (XML string) |
| `SECRET_KEY`, `IV` | AES key and IV, RSA-encrypted, server to client |
| `USER_OPTION_3` | announces the size of the next message or file (JSON `Info`: `tamanho`, `tipo`) |
| `USER_OPTION_2` | file payload |
| `EOT` | disconnect |

Large payloads are cut into 1400-byte chunks and reassembled using the announced length.

**Login and sign up.** These use their own short-lived TCP connection. The client hashes the password with SHA-256 (`LoginForm.HashPassword`, lowercase hex) and sends `{username, passwordHash}` as JSON in a `USER_OPTION_4` (login) or `USER_OPTION_5` (sign up) packet. The server (`BDHandler.CompareCredentials`) compares the received hash string to the `password` column; `usersTS.sql` stores `SHA2(password, 256)`. The server never sees the plain password. This connection is not encrypted, and the hash is sent as-is.

**Key exchange.** When the chat window opens, a second connection is made:

1. The client creates an `RSACryptoServiceProvider` (default key size of that class, 1024 bits on .NET Framework) and sends the public key as XML (`ToXmlString(false)`) in a `PUBLIC_KEY` packet, after sending its username in `USER_OPTION_1`.
2. The server (`ClientHandler`) loads it with `FromXmlString` and encrypts the AES key, then the IV, with `RSA.Encrypt(..., false)` (PKCS#1 v1.5 padding, not OAEP). Each is sent as `SECRET_KEY` / `IV` and the client answers `ACK` after each. Both are the UTF-16 bytes of the Base64 string.
3. The client decrypts them with its private key.

The AES key and IV are generated once at server start (`AesCryptoServiceProvider`, framework defaults: 256-bit key, CBC, PKCS7 padding) and are the same for every client and every session until the server restarts.

**Client to server messages and files.** `ChatForm.PackMessage` signs the plaintext with `RSA.SignData(msg, SHA1)`, encrypts it with AES, and sends JSON `ArrayM {message, signatureHash}`. The server decrypts (`AesDecrypt`) and checks the signature against the client's public key with `RSA.VerifyData(msg, SHA1, signature)` (`ClientHandler.VerifyData`). Only if it verifies is the message relayed and logged; otherwise it is dropped silently.

**Server to client.** Chat text and notices are AES-encrypted with the shared key and are not signed. File payloads are relayed as a `BinaryFormatter`-serialized `List<byte[]>` (file name, bytes, description) in `USER_OPTION_2` packets without AES encryption.

## Stack

- C# WinForms client (`Projeto/`, assembly `Cliente`) and C# console server (`Server/`), .NET Framework 4.7.2
- TCP sockets: server listens on `IPAddress.Any`, port 10000; client connects to `IPAddress.Loopback` (127.0.0.1), port 10000
- MySQL via `MySql.Data` 8.0.29
- `System.Text.Json` for the JSON messages; `System.Security.Cryptography` for RSA, AES and SHA
- `ProtocolSI.dll` (course-provided message framing library)
- Guna UI / Guna UI2 WinForms controls (vendored DLLs)
- NuGet packages also include BouncyCastle (referenced; no use found in the code)

## Requirements and setup

Windows, Visual Studio 2022 with the .NET desktop development workload, MySQL Server on `127.0.0.1:3306`.

1. Run `usersTS.sql` in MySQL. It creates the `usersTS` database and a `users` table (`username`, `password`) and inserts three demo users.
2. Database settings are hard-coded in `Server/BDHandler.cs` (`Server=127.0.0.1`, `Port=3306`, `Database=usersts`, `Uid=root`, empty password). Edit them there if your MySQL differs. Neither `App.config` holds a connection string.
3. Open `Projeto_Ts.sln` and restore NuGet packages.
4. `Server/Server.csproj` references `ProtocolSI.dll` at `..\..\ProtocolSI.dll`, outside this repository. Repoint it to `ProtocolSI\ProtocolSI.dll` (the client project already does).
5. Start `Server` first, then one or more `Cliente` instances (set multiple startup projects, or run the built `Cliente.exe` several times). The client only connects to localhost, so everything runs on one machine.
6. Sign in with a demo user from `usersTS.sql` (the passwords are in that script), or sign up. The client only accepts usernames of letters and digits (`^[a-zA-Z0-9]+$`), so the demo user `JoãoFerreira` cannot sign in through the client.

## Structure

```
Projeto_Ts.sln
usersTS.sql          database and demo users
Projeto/             WinForms client (Cliente.csproj): LoginForm, ChatForm, resources
Server/              console server (Server.csproj): Program.cs, BDHandler.cs, Logger.cs
ProtocolSI/          ProtocolSI.dll
Guna.UI WinForms/    vendored Guna.UI.dll
Guna.UI2 WinForms/   vendored Guna.UI2.dll
```

## Known limitations

Visible in the code; this was a course project.

- Server address and port are hard-coded; the client can only reach a server on the same machine.
- Database credentials (root, empty password) are hard-coded in `BDHandler.cs`.
- Passwords are stored as unsalted SHA-256 hashes, and the hash itself is the credential sent to the server, over an unencrypted connection.
- `usersTS.sql` contains the demo users' passwords in plain text.
- SQL queries are built by string concatenation (`BDHandler`), so they are open to SQL injection; the client-side username check is the only filter.
- One AES key and IV for all clients and sessions; the IV never changes.
- RSA 1024-bit with PKCS#1 v1.5 and SHA-1 signatures, all now considered weak.
- Chat connections are not authenticated: the username is whatever the client sends in `USER_OPTION_1`.
- Files are relayed without AES encryption and deserialized with `BinaryFormatter`.
- Failed signature checks are dropped silently; there is no replay protection.

Archived; this README was written from the code, the project was not built or run during the cleanup.
