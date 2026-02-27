# ReceiptScanner

A minimal .NET 10 console app that connects to a local Ollama server and sends a chat prompt using `Microsoft.Extensions.AI` with `OllamaSharp`.

## Prerequisites
- .NET 10 SDK
- Ollama running locally at `http://localhost:11434`
- The `llama3.2-vision:latest` model available in Ollama

## Run
```bash
dotnet run
```

## What it does
The app creates an `IChatClient`, sends a single user message, and prints the model response to the console.

## Configuration
Update the Ollama endpoint or model in `Program.cs` if needed.
