# Windows .NET: School pickup check

Makes sure the adult collecting a child is on the approved list. I put this together in C# for Windows .NET.

Staff capture a face at the gate and the match runs against the approved guardians.

I used the FaceOnLive SDK for the biometric part. Its docs cover the engine settings.

## Quick start

1. Start the recognition service on port 8092.
2. Point `Reference:ImagePath` at a reference photo in `appsettings.json`, or set `Reference__ImagePath`.
3. Run `dotnet run` and open the URL it prints.

## Files

- `Check.csproj`
- `Program.cs`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Gotchas

Keep the engine files next to the built executable, or the service can't find them.

Fixes and questions are welcome. Open an issue if something breaks.
