<script lang="ts">
  import { onMount, tick } from "svelte";

  // --- 1. Types ---
  type Message = {
    role: "user" | "assistant";
    text: string;
    timestamp: Date;
  };

  // --- 2. State ---
  let messages: Message[] = [];
  let userInput = "";
  let isLoading = false;
  let sessionId = "";
  let chatContainer: HTMLElement; // Ref for auto-scrolling

  // --- 3. Configuration ---
  // Ensure this matches your backend URL exactly
  const API_URL = "http://localhost:3000/chat/message";

  // --- 4. Logic ---
  onMount(() => {
    // Generate or retrieve a Session ID so the bot remembers context
    const storedSession = localStorage.getItem("spur_chat_session");
    if (storedSession) {
      sessionId = storedSession;
    } else {
      sessionId = crypto.randomUUID();
      localStorage.setItem("spur_chat_session", sessionId);
    }

    // Add initial welcome message
    messages = [
      {
        role: "assistant",
        text: "Hello! I am the Spur AI support agent. Ask me about our shipping or return policies.",
        timestamp: new Date(),
      },
    ];
  });

  // Helper to auto-scroll to the newest message
  async function scrollToBottom() {
    await tick(); // Wait for the DOM to update
    if (chatContainer) {
      chatContainer.scrollTop = chatContainer.scrollHeight;
    }
  }

  async function sendMessage() {
    if (!userInput.trim() || isLoading) return;

    // 1. Optimistic Update: Show user message immediately
    const currentText = userInput;
    userInput = "";
    messages = [
      ...messages,
      { role: "user", text: currentText, timestamp: new Date() },
    ];
    scrollToBottom();

    isLoading = true;

    try {
      // 2. Call the Backend
      const response = await fetch(API_URL, {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({
          message: currentText,
          sessionId: sessionId,
        }),
      });

      if (!response.ok) throw new Error("Network error");

      const data = await response.json();

      // 3. Show AI Response
      messages = [
        ...messages,
        {
          role: "assistant",
          text: data.reply,
          timestamp: new Date(),
        },
      ];
    } catch (error) {
      // Error handling: Show a friendly message in the chat
      messages = [
        ...messages,
        {
          role: "assistant",
          text: "I'm having trouble connecting to the server. (Make sure the backend is running!)",
          timestamp: new Date(),
        },
      ];
      console.error(error);
    } finally {
      isLoading = false;
      scrollToBottom();
    }
  }

  // Allow sending by pressing "Enter"
  function handleKeydown(e: KeyboardEvent) {
    if (e.key === "Enter") sendMessage();
  }
</script>

<div class="page-container">
  <div class="chat-widget">
    <header class="chat-header">
      <h1>Spur AI Support</h1>
      <span class="status-dot"></span>
    </header>

    <div class="messages-list" bind:this={chatContainer}>
      {#each messages as msg}
        <div class="message-row {msg.role === 'user' ? 'user-row' : 'ai-row'}">
          <div
            class="bubble {msg.role === 'user' ? 'user-bubble' : 'ai-bubble'}"
          >
            {msg.text}
          </div>
        </div>
      {/each}

      {#if isLoading}
        <div class="message-row ai-row">
          <div class="bubble ai-bubble typing">Thinking...</div>
        </div>
      {/if}
    </div>

    <div class="input-area">
      <input
        type="text"
        placeholder="Type a message..."
        bind:value={userInput}
        on:keydown={handleKeydown}
        disabled={isLoading}
      />
      <button on:click={sendMessage} disabled={isLoading || !userInput.trim()}>
        Send
      </button>
    </div>
  </div>
</div>

<style>
  :global(body) {
    margin: 0;
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Oxygen,
      Ubuntu, Cantarell, "Open Sans", "Helvetica Neue", sans-serif;
    background: #f0f2f5;
  }
  .page-container {
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
  }

  .chat-widget {
    width: 100%;
    max-width: 400px;
    height: 600px;
    background: white;
    border-radius: 12px;
    display: flex;
    flex-direction: column;
    box-shadow: 0 4px 20px rgba(0, 0, 0, 0.1);
    overflow: hidden;
  }

  .chat-header {
    background: #4338ca;
    color: white;
    padding: 15px;
    display: flex;
    align-items: center;
    gap: 10px;
    font-weight: bold;
  }
  .status-dot {
    width: 8px;
    height: 8px;
    background: #4ade80;
    border-radius: 50%;
  }

  .messages-list {
    flex: 1;
    overflow-y: auto;
    padding: 20px;
    display: flex;
    flex-direction: column;
    gap: 10px;
    background: #f9fafb;
  }

  .message-row {
    display: flex;
    width: 100%;
  }
  .user-row {
    justify-content: flex-end;
  }
  .ai-row {
    justify-content: flex-start;
  }

  .bubble {
    padding: 10px 14px;
    border-radius: 12px;
    max-width: 80%;
    line-height: 1.4;
    font-size: 14px;
  }
  .user-bubble {
    background: #4338ca;
    color: white;
    border-bottom-right-radius: 2px;
  }
  .ai-bubble {
    background: #e5e7eb;
    color: black;
    border-bottom-left-radius: 2px;
  }
  .typing {
    font-style: italic;
    color: #666;
  }

  .input-area {
    padding: 15px;
    border-top: 1px solid #ddd;
    display: flex;
    gap: 10px;
  }
  input {
    flex: 1;
    padding: 10px;
    border-radius: 20px;
    border: 1px solid #ccc;
    outline: none;
  }
  button {
    background: #4338ca;
    color: white;
    border: none;
    padding: 10px 20px;
    border-radius: 20px;
    cursor: pointer;
  }
  button:disabled {
    background: #ccc;
    cursor: not-allowed;
  }
</style>
