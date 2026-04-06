# ChatGPT Clone

A ChatGPT-like application built with Next.js, TypeScript, and Tailwind CSS, powered by OpenRouter API.

## Features

- Real-time chat interface
- Message history
- Responsive design
- TypeScript support
- Modern UI with Tailwind CSS

## Setup

1. Clone the repository
2. Install dependencies:
   ```bash
   npm install
   ```
3. Set up environment variables:
   - Copy `.env.local` and update with your OpenRouter API key
4. Run the development server:
   ```bash
   npm run dev
   ```
5. Open [http://localhost:3000](http://localhost:3000) in your browser

## Environment Variables

Create a `.env.local` file in the root directory:

```
OPENROUTER_API_KEY=your_openrouter_api_key_here
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

## Technologies Used

- Next.js 14
- React 18
- TypeScript
- Tailwind CSS
- OpenAI SDK
- OpenRouter API

## Project Structure

```
src/
├── app/
│   ├── api/
│   │   └── chat/
│   │       └── route.ts    # API route for chat completion
│   ├── globals.css         # Global styles
│   ├── layout.tsx          # Root layout
│   └── page.tsx            # Home page
└── components/
    ├── ChatInterface.tsx   # Main chat interface
    ├── Message.tsx         # Message component
    ├── MessageInput.tsx    # Message input component
    └── MessageList.tsx     # Message list component
```

## Usage

1. Type your message in the input field
2. Press Enter or click Send to send the message
3. The AI assistant will respond in real-time
4. Your conversation history is maintained during the session

## License

MIT License
