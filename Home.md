# Mistral AI Unity Plugin Documentation ✨

---

## Introduction 🚀
This documentation covers the Mistral AI integration for Unity, including core classes, configuration, and chat management.

---

## Navigation Menu 🧭

- [Class `MistralConfiguration`](#class-mistralconfiguration)
  - [Overview](#overview)
  - [Properties](#properties)
- [Class `MistralAIChat`](#class-mistralaichat)
  - [Overview](#overview-1)
  - [Events](#events)
  - [Methods](#methods)

---

<a name="class-mistralconfiguration"></a>
## Class `MistralConfiguration` ⚙️

<a name="overview"></a>
### Overview 📌
Static class handling API configuration including endpoints, models and credentials.

<a name="properties"></a>
### Properties 🔧

#### `public static string ApiKey { get; }` 🔑
Returns the configured API key.

#### `public static string ApiUrl { get; }` 🌐
Returns the base API endpoint URL.

#### `public static string ModelName { get; }` 🧠
Returns the current model identifier.

<details>
<summary><b>Example: Accessing Configuration</b></summary>

```csharp
using Mistral.AI;
using UnityEngine;

public class ConfigExample : MonoBehaviour
{
    private void Start()
    {
        Debug.Log($"Using model: {MistralConfiguration.ModelName}");
        Debug.Log($"API endpoint: {MistralConfiguration.ApiUrl}");
    }
}
```
</details>

---

<a name="class-mistralaichat"></a>
## Class `MistralAIChat` 💬

<a name="overview-1"></a>
### Overview 📌
Main chat interface handling conversations with Mistral AI models.

<a name="events"></a>
### Events ⚡

#### `public static event Action<string> OnResponseReceived`
Triggered when complete response is received.

#### `public static event Action<string> OnStreamingResponse`
Triggered during streaming responses.

#### `public static event Action<string> OnErrorOccurred`
Triggered on API errors.

<details>
<summary><b>Example: Event Handling</b></summary>

```csharp
using Mistral.AI;
using UnityEngine;

public class ChatHandler : MonoBehaviour
{
    private void OnEnable()
    {
        MistralAIChat.OnResponseReceived += HandleResponse;
        MistralAIChat.OnErrorOccurred += HandleError;
    }

    private void OnDisable()
    {
        MistralAIChat.OnResponseReceived -= HandleResponse;
        MistralAIChat.OnErrorOccurred -= HandleError;
    }

    private void HandleResponse(string message) => Debug.Log(message);
    private void HandleError(string error) => Debug.LogError(error);
}
```
</details>

<a name="methods"></a>
### Methods 🛠️

#### `public static void SendRequest(string message, MonoBehaviour context, Action<string> callback = null)`
Sends message to Mistral AI.

| Parameter | Description |
|-----------|-------------|
| message | User input text |
| context | MonoBehaviour for coroutines |
| callback | Optional response handler |

<details>
<summary><b>Example: Basic Request</b></summary>

```csharp
using Mistral.AI;
using UnityEngine;

public class ChatExample : MonoBehaviour
{
    public void AskQuestion(string question)
    {
        MistralAIChat.SendRequest(question, this, response => {
            Debug.Log($"AI Response: {response}");
        });
    }
}
```
</details>

#### `public static void CancelCurrentRequest()`
Aborts ongoing API request.

#### `public static void ClearHistory(bool notify = true)`
Resets conversation history.

#### `public static string GetFormattedHistory(bool includeTimestamps = false)`
Returns formatted chat history.

<details>
<summary><b>Example: History Management</b></summary>

```csharp
using Mistral.AI;
using UnityEngine;

public class HistoryExample : MonoBehaviour
{
    private void PrintHistory()
    {
        string history = MistralAIChat.GetFormattedHistory(true);
        Debug.Log(history);
    }

    private void ClearChat()
    {
        MistralAIChat.ClearHistory();
    }
}
```
</details>

#### `public static void ExportHistory(string filePath, ExportFormat format)`
Exports history to file.

| Format | Description |
|--------|-------------|
| JSON | Structured JSON data |
| TXT | Plain text format |
| CSV | Comma-separated values |
| Markdown | Formatted markdown |

<details>
<summary><b>Example: Exporting Data</b></summary>

```csharp
using Mistral.AI;
using UnityEngine;

public class ExportExample : MonoBehaviour
{
    private void SaveConversation()
    {
        MistralAIChat.ExportHistory(
            "Assets/chat_history.json", 
            ExportFormat.JSON
        );
    }
}
```
</details>

---

## Data Structures 📦

### `Message`
```csharp
[Serializable]
public class Message
{
    [JsonProperty("role")]
    public string Role; // "user", "assistant", "system"
    
    [JsonProperty("content")]
    public string Content;

    public Message(string role, string content)
    {
        Role = role;
        Content = content;
    }
}
```

### `ChatRequest`
```csharp
[Serializable]
public class ChatRequest
{
    [JsonProperty("model")]
    public string Model;
    
    [JsonProperty("messages")]
    public Message[] Messages;
    
    [JsonProperty("stream")]
    public bool Stream;
}
```

---

## Best Practices ✅

1. **Always provide MonoBehaviour context** for coroutine execution
2. **Implement error handling** via `OnErrorOccurred`
3. **Clear history** periodically for long-running apps
4. **Use streaming** for long responses
5. **Store API keys** securely in ScriptableObjects

<details>
<summary><b>Example: Full Implementation</b></summary>

```csharp
using Mistral.AI;
using UnityEngine;
using UnityEngine.UI;

public class AIChatUI : MonoBehaviour
{
    [SerializeField] InputField inputField;
    [SerializeField] Text chatDisplay;
    
    private void Start()
    {
        MistralAIChat.OnResponseReceived += UpdateChat;
        MistralAIChat.EnableStreaming(true);
    }

    public void SendMessage()
    {
        MistralAIChat.SendRequest(inputField.text, this);
        inputField.text = "";
    }

    private void UpdateChat(string message)
    {
        chatDisplay.text += $"\nAI: {message}";
    }

    private void OnDestroy()
    {
        MistralAIChat.ClearHistory();
    }
}
```
</details>