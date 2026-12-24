# Mimo Dev Assistant

A powerful, browser-based AI coding assistant with integrated file management, project organization, and real-time code generation capabilities. Built with a modern glassmorphism UI design.

## Try it: https://benneberg.github.io/mimo-assistant-light/
## Features

### Core Functionality
- **AI-Powered Chat**: Interact with multiple MiMo model variants (Pro, Omni, Flash, TTS-enabled)
- **Integrated Code Editor**: Monaco Editor with syntax highlighting for JavaScript, HTML, CSS, and JSON
- **Project Management**: Create, rename, delete, and switch between multiple projects
- **File System**: Upload ZIP archives, manage files, and export projects as ZIP
- **Artefact Extraction**: Automatically parses and saves code blocks from AI responses
- **Vision Support**: Attach images to prompts for multimodal interactions
- **Voice Input**: Speech-to-text support for hands-free prompting

### Technical Highlights
- **Real-time Streaming**: Token-by-token response streaming with live metrics (latency, token count)
- **Local Storage Persistence**: All projects, files, chat history, and settings saved locally
- **Responsive Design**: Mobile-first layout with collapsible panels and touch-optimized controls
- **Context Indexing**: Build project context from files to enhance AI responses
- **Glassmorphism UI**: Modern frosted-glass aesthetic with Tailwind CSS

## 🛠️ Tech Stack

- **Frontend Framework**: Vanilla JavaScript with Tailwind CSS
- **Code Editor**: Monaco Editor v0.52.2
- **ZIP Handling**: JSZip v3.10.1
- **Icons**: Font Awesome 6.6.0
- **Fonts**: Inter & Space Grotesk (Google Fonts)
- **Storage**: Browser LocalStorage
- **API Integration**: MiMo API (OpenAI-compatible endpoint)

## 📦 Installation

1. **Clone or download** the repository
2. **Open `index.html`** in a modern web browser (Chrome, Firefox, Edge recommended)
3. **Configure API Key**:
   - Click the **Settings** button (sliders icon)
   - Enter your MiMo API key
   - Optionally click "Fetch Models" to auto-detect available models
   - Click "Save Settings"

No build process or server required—runs entirely client-side!

## 🎯 Usage Guide

### Getting Started

1. **Create a Project**: Use the project dropdown (folder icon) → "New Project"
2. **Upload Files**: Click "Upload ZIP" to import existing codebases
3. **Start Coding**: Select files from the file list to edit in Monaco Editor
4. **Chat with AI**: Switch to the Chat tab and ask questions about your code

### Project Management

- **Switch Projects**: Click the project name in the top-left dropdown
- **Rename**: Click the pencil icon next to a project name
- **Delete**: Click the trash icon (requires confirmation)
- **Export**: Click the green export button to download all project files as ZIP

### File Operations

- **Upload ZIP**: Imports all files from a ZIP archive into the current project
- **Edit Files**: Click any file in the file list to load it into the editor
- **Auto-Save**: Changes are automatically saved to localStorage after 1 second of inactivity

### AI Chat Features

#### Model Selection
Choose from various MiMo models:
- `mimo-v2.5-pro` / `mimo-v2-pro`: High-quality reasoning
- `mimo-v2.5-tts-*`: Text-to-speech variants
- `mimo-v2-flash`: Fast responses
- `mimo-v2-omni`: Multimodal capabilities

#### Sending Messages
- Type your prompt and press **Enter** or click the send button
- Use **Shift+Enter** for new lines
- Attach images using the image upload button
- Use the microphone button for voice input

#### Context Indexing
Click the **"Index"** button to:
- Compile all project files into a context string
- Send this context to the AI for better code-aware responses
- Limited to first 40 files, each truncated to 30,000 characters

#### Metrics Display
Toggle the "Metrics" checkbox to show:
- Model name used
- Response latency (milliseconds)
- Character/token count

### Artefacts

Code blocks in AI responses (formatted as \`\`\`language\ncode\`\`\`) are automatically:
- Extracted and saved to the project's artefact collection
- Displayed in the Artefacts tab with language identification
- Available for reference and reuse

## 🔧 Configuration

### API Endpoint
The application uses the MiMo API at:
```
https://token-plan-ams.xiaomimimo.com/v1/
```

### LocalStorage Keys
- `mimo_db`: Complete project database (projects, files, messages, artefacts)
- `mimo_api_key`: Your API authentication key
- `mimo_available_models`: Cached list of available models

### Environment Variables
None required—all configuration is done through the UI.

## 📱 Mobile Support

The interface is fully responsive:
- **Desktop**: Side-by-side editor and chat panels
- **Mobile**: Tabbed navigation (Editor / Chat / Artefacts)
- **Touch Optimizations**: Large tap targets, swipe-friendly drawers, safe area insets

## 🔒 Privacy & Security

- **Client-Side Only**: No data leaves your browser except API requests to MiMo
- **Local Storage**: All projects and chat history stored locally
- **API Key Security**: Keys stored in localStorage (consider using environment-specific keys)

## ⚠️ Limitations

- **Storage Limits**: Browser localStorage typically limited to 5-10MB. Export projects regularly if working with large codebases.
- **Browser Compatibility**: Requires modern browser with ES6+ support, Web Audio API (for voice), and Fetch API
- **No Backend**: Cannot run server-side code or access external APIs beyond the configured MiMo endpoint

## 🐛 Troubleshooting

### "Storage Full" Error
- Export and delete old projects
- Clear browser localStorage for the site
- Reduce number/size of uploaded files

### API Errors
- Verify your API key in Settings
- Check internet connectivity
- Ensure the MiMo API endpoint is accessible

### Voice Input Not Working
- Grant microphone permissions when prompted
- Use Chrome or Safari (best Web Speech API support)
- Check that your device has a microphone

### Editor Not Loading
- Ensure you have a stable internet connection (Monaco loads from CDN)
- Try refreshing the page
- Check browser console for errors

## 🤝 Contributing

This is a single-file application. To contribute:
1. Fork the repository
2. Make changes to `index.html`
3. Test thoroughly across browsers
4. Submit a pull request

## 📄 License

This project is provided as-is. Please respect the original creator's terms of use.

## 🙏 Acknowledgments

- **MiMo Team**: For the AI API infrastructure
- **Monaco Editor**: Microsoft's excellent web-based code editor
- **Tailwind CSS**: Utility-first CSS framework
- **JSZip**: Client-side ZIP handling

---

**Built with ❤️ for developers who want AI assistance without leaving their browser.**
