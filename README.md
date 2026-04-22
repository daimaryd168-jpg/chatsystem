#  Chatbot

A lightweight, single-file web chatbot UI for Anthropic’s Claude. Built with vanilla HTML, CSS, and JS. No frameworks, no build step.

### **Demo**
Clean chat interface with typing indicator, message history, and clear chat button. Runs entirely in the browser.

### **Features**
- **Zero dependencies** - Just open `index.html` in a browser
- **Chat history** - Maintains conversation context during the session
- **Typing indicator** - Shows when Claude is generating a response
- **Responsive UI** - Fixed 420x580px widget style, works on mobile
- **Error handling** - Displays API errors in a banner
- **Auto-resize input** - Textarea grows with your message
- **Clear chat** - One-click conversation reset

### **Setup**

1. **Get an Anthropic API key**  
   Sign up at https://console.anthropic.com → API Keys → Create Key

2. **Add your API key**  
   Open `index.html` and replace this line:
   ```js
   const API_KEY = 'YOUR_ANTHROPIC_API_KEY'; // 🔑 Replace this!
