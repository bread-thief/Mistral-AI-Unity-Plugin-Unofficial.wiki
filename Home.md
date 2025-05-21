## Plugin Documentation ✨

---

## Introduction 🚀

This documentation explains how to use classes to interact with MistralAI in Unity. It includes descriptions of classes, variables, methods, and example scripts.

---

## Navigation Menu 🧭

- [Class `Data`](#class-data)
  - [Overview](#overview)
  - [Methods](#methods)
- [Class `MistralAIChat`](#class-mistralaichat)
  - [Overview](#overview-1)
  - [Variables](#variables)
  - [Methods](#methods-1)

---

<a name="class-data"></a>
## Class `Data` 🔧

<a name="overview"></a>
### Overview 📌

The `Data` class manages API configuration data such as API keys, URLs, and model types.  
It provides static methods to retrieve these settings, which are used throughout the application for communication with the server.

<a name="methods"></a>
### Methods 🛠️

<a name="getting-settings"></a>
#### `private static string GetApiKey()` 🔑

Returns the current API key used for authorization.

<details>
<summary><b>Example</b></summary>

```csharp
using Mistral.AI;
using Mistral.AI.Logger;
using UnityEngine;

public class Usage : MonoBehaviour
{
    private void Start()
    {
        string apiKey = Data.GetApiKey();
        MistralLogger.Log("API Key: " + apiKey);
    }
}
```

</details>

*This method is used to retrieve the API key needed for authorized requests.*

---

<a name="api-url"></a>
#### `private static string GetApiUrl()` 🌐

Returns the API URL.

<details>
<summary><b>Example</b></summary>

```csharp
using Mistral.AI;
using Mistral.AI.Logger;
using UnityEngine;

public class Usage : MonoBehaviour
{
    private void Start()
    {
        string apiUrl = Data.GetApiUrl();
        MistralLogger.Log("API URL: " + apiUrl);
    }
}
```

</details>

*Use this method to get the server endpoint for API requests.*

---

<a name="model-type"></a>
#### `private static ModelType GetModelType()` 🧠

Returns the selected model type.

<details>
<summary><b>Example</b></summary>

```csharp
using Mistral.AI;
using Mistral.AI.Logger;
using UnityEngine;

public class Usage : MonoBehaviour
{
    private void Start()
    {
        ModelType model = Data.GetModelType();
        MistralLogger.Log("Selected Model: " + model.ToString());
    }
}
```

</details>

*This method fetches the current AI model type used for requests.*

---

<a name="class-mistralaichat"></a>
## Class `MistralAIChat` 💬

<a name="overview-1"></a>
### Overview 🌟

`MistralAIChat` manages chat conversations with AI, including message history, sending requests, and analytics.  
It provides static methods for managing dialogue, saving/loading history, and interacting with the AI.

<a name="variables"></a>
### Variables 📝

- **`private static List<Message> history`**  
  Stores all chat messages (user and AI), enabling context-aware conversations.

- **`private static string currentResponse`**  
  The latest response received from the AI.

- **`private static List<DateTime> messageTimestamps`**  
  Keeps timestamps for each message for tracking.

- **`private static bool hasResponded`**  
  Indicates whether the AI responded to the last message.

<a name="methods-1"></a>
### Methods 🔧

---

#### History Management 🗂️

<details>
<summary><b>GetHasResponded</b></summary>
  
Checks if the AI has responded to the last message.

```csharp
using Mistral.AI;
using Mistral.AI.Logger;
using UnityEngine;

public class Usage : MonoBehaviour
{
    private void Start()
    {
        if (MistralAIChat.GetHasResponded())
            MistralLogger.Log("AI has responded to the last message.");
        else
            MistralLogger.Log("Waiting for AI response...");
    }
}
```

</details>

*Use this method to determine if the AI has replied to the previous message.*

---

<details>
<summary><b>ReplyToLastMessage</b></summary>
  
Sends a request based on the last user message and updates chat history.

```csharp
using Mistral.AI;
using Mistral.AI.Logger;
using UnityEngine;

public class Usage : MonoBehaviour
{
    private void Start()
    {
        MistralAIChat.ReplyToLastMessage(this);
        string response = MistralAIChat.GetCurrentResponse();
        MistralLogger.Log(response);
    }
}
```

</details>

*This method triggers a new AI response based on the latest message.*

---

<details>
<summary><b>GetHistory</b></summary>
  
Returns the entire chat history as a string for display or analysis.

```csharp
using Mistral.AI;
using Mistral.AI.Logger;
using UnityEngine;

public class Usage : MonoBehaviour
{
    private void Start()
    {
        string historyText = MistralAIChat.GetHistory();
        MistralLogger.Log("Chat History:\n" + historyText);
    }
}
```

</details>

*Retrieve the full conversation history for review.*

---

<details>
<summary><b>ClearHistory</b></summary>
  
Clears all stored chat messages, useful for starting fresh.

```csharp
using Mistral.AI;
using Mistral.AI.Logger;
using UnityEngine;

public class Usage : MonoBehaviour
{
    private void Start()
    {
        MistralAIChat.ClearHistory();
        MistralLogger.Log("Chat history cleared.");
    }
}
```

</details>

*Reset conversation history before starting a new dialogue.*

---

<details>
<summary><b>GetHistoryCount</b></summary>
  
Returns the number of messages in chat history.

```csharp
using Mistral.AI;
using Mistral.AI.Logger;
using UnityEngine;

public class Usage : MonoBehaviour
{
    private void Start()
    {
        int count = MistralAIChat.GetHistoryCount();
        MistralLogger.Log("Total messages in history: " + count);
    }
}
```

</details>

*Useful to monitor chat length or limit messages.*

---

<details>
<summary><b>GetMessageAt</b></summary>
  
Retrieves a specific message by index.

```csharp
using Mistral.AI;
using Mistral.AI.Logger;
using UnityEngine;
using Mistral.AI.Components;

public class Usage : MonoBehaviour
{
    private void Start()
    {
        Message msg = MistralAIChat.GetMessageAt(0);
        if (msg != null)
            MistralLogger.Log($"Message at index 0: Role={msg.GetRole()}, Content={msg.GetContent()}");
    }
}
```

</details>

*Access individual messages in the history.*

---

<details>
<summary><b>GetCurrentResponse</b></summary>
  
Gets the last AI response.

```csharp
using Mistral.AI;
using Mistral.AI.Logger;
using UnityEngine;

public class Usage : MonoBehaviour
{
    private void Start()
    {
        string response = MistralAIChat.GetCurrentResponse();
        MistralLogger.Log("Last AI response: " + response);
    }
}
```

</details>

*Use this to process or display the latest reply.*

---

<details>
<summary><b>SaveHistoryToFile</b></summary>
  
Saves the chat history to a specified JSON file.

```csharp
using Mistral.AI;
using Mistral.AI.Logger;
using UnityEngine;

public class Usage : MonoBehaviour
{
    private void Start()
    {
        MistralAIChat.SaveHistoryToFile("Assets/ChatHistory.json");
        MistralLogger.Log("History saved.");
    }
}
```

</details>

*Persist conversation data for later review or debugging.*

---

<details>
<summary><b>LoadHistoryFromFile</b></summary>
  
Loads chat history from a JSON file.

```csharp
using Mistral.AI;
using Mistral.AI.Logger;
using UnityEngine;

public class Usage : MonoBehaviour
{
    private void Start()
    {
        MistralAIChat.LoadHistoryFromFile("Assets/ChatHistory.json");
        MistralLogger.Log("History loaded.");
    }
}
```

</details>

*Restore previous conversations from saved files.*

---

<details>
<summary><b>GetMessageCountByRole</b></summary>
  
Counts messages grouped by role.

```csharp
using Mistral.AI;
using Mistral.AI.Logger;
using UnityEngine;
using System.Collections.Generic;

public class Usage : MonoBehaviour
{
    private void Start()
    {
        var counts = MistralAIChat.GetMessageCountByRole();
        foreach (var roleCount in counts)
            MistralLogger.Log($"{roleCount.Key}: {roleCount.Value}");
    }
}
```

</details>

*Provides insights into the composition of the conversation.*

---

<details>
<summary><b>SearchMessages</b></summary>
  
Finds messages containing a specific keyword.

```csharp
using Mistral.AI;
using Mistral.AI.Logger;
using UnityEngine;
using System.Collections.Generic;

public class Usage : MonoBehaviour
{
    private void Start()
    {
        List<Message> results = MistralAIChat.SearchMessages("hello");
        foreach (var msg in results)
            MistralLogger.Log($"Found message: Role={msg.GetRole()}, Content={msg.GetContent()}");    
    }
}
```

</details>

*Useful for analyzing conversation content.*

---

<details>
<summary><b>EditMessage</b></summary>
  
Edits a message at a specific index.

```csharp
using Mistral.AI;
using Mistral.AI.Logger;
using UnityEngine;

public class Usage : MonoBehaviour
{
    private void Start()
    {
        bool success = MistralAIChat.EditMessage(0, "Edited message");
        MistralLogger.Log(success ? "Message edited." : "Failed to edit message.");
    }
}
```

</details>

*Modify previous messages if necessary.*

---

#### Sending Requests 🚀

<details>
<summary><b>SendRequest</b></summary>
  
Sends a message to the AI and triggers a response.

```csharp
using Mistral.AI;
using Mistral.AI.Logger;
using UnityEngine;

public class Usage : MonoBehaviour
{
    private void Start()
    {
        MistralAIChat.SendRequest("Hello, AI!", this);
        string response = MistralAIChat.GetCurrentResponse();
        MistralLogger.Log("Last AI response: " + response);
    }
}
```

</details>

*Basic way to initiate an AI reply.*

---

<details>
<summary><b>SendRequest with API key</b></summary>
  
Sends a message with a custom API key.

```csharp
using Mistral.AI;
using Mistral.AI.Logger;
using UnityEngine;

public class Usage : MonoBehaviour
{
    private void Start()
    {
        string customApiKey = "your_api_key";
        MistralAIChat.SendRequest("Testing with custom API key", this, customApiKey);
    }
}
```

</details>

*Use when working with multiple API keys or permissions.*

---
  
Sends a message specifying API key and model type.

<details>
<summary><b>SendRequest with API key and model</b></summary>

```csharp
using Mistral.AI;
using Mistral.AI.Logger;
using UnityEngine;
using Mistral.AI.Components;

public class Usage : MonoBehaviour
{
    private void Start()
    {
        string apiKey = "your_api_key";
        ModelType model = ModelType.MistralSmall;
        MistralAIChat.SendRequest("Testing with custom model", this, apiKey, model);
        string response = MistralAIChat.GetCurrentResponse();
        MistralLogger.Log("Last AI response: " + response);
    }
}
```

</details>
```