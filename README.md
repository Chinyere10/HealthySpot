# The Healthy Spot — Visual Studio C# Solution

## Requirements
- Visual Studio 2022 (17.8 or newer) on Windows with the **ASP.NET and web development** workload
- .NET 8 SDK

## Open and run
1. Extract the ZIP file.
2. Open `HealthySpot.sln` in Visual Studio.
3. Allow NuGet restore to finish.
4. Set `HealthySpot` as the startup project if necessary.
5. Press Ctrl+F5 (Start Without Debugging), or use the terminal:
   `dotnet run --project HealthySpot/HealthySpot.csproj --urls http://localhost:5000`
6. Open http://localhost:5000 in a browser if it does not open automatically.

This is an ASP.NET Core web application, not a Windows Forms desktop app.
The frontend is embedded in `Program.cs`, with menu data and API endpoints.
Checkout is demonstration-only; no payments are processed.

Note: The code was carried over from the uploaded project. A .NET SDK was not available in the preparation environment, so compilation was not verified.

## Mac users
Visual Studio for Mac is discontinued. On macOS use VS Code with C# Dev Kit and the .NET 8 SDK, or run with `dotnet run`.


## Updated menu guide
The Ask the Healthy Spot Menu Guide now sends the customer's actual question and eligible menu to OpenAI when OPENAI_API_KEY is configured. Without a key, it uses improved deterministic matching and labels answers as menu rules.

In Windows PowerShell (before launching Visual Studio from the same terminal):
`$env:OPENAI_API_KEY="your-key-here"`
Do not commit API keys into source code. OpenAI API usage may incur charges. Restart the application after changing environment variables.

The separate Get AI Recommendations button still uses the goal, protein and restriction dropdowns, not chat questions. It may repeat results when those preferences are unchanged.
