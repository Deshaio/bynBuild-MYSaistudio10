# MYS AI Studio — bynBuild Android Source

This is the **Expo / React Native mobile app** source package intended for bynBuild's ZIP import workflow.

## Import
1. Upload this ZIP in bynBuild.
2. The ZIP root contains `package.json`, `app.json`, `App.js`, and `src/`.
3. Select Android build and start the cloud build.

## App setup
- Add an OpenAI-compatible provider in Settings.
- Enter provider name, base URL (for example `https://api.openai.com/v1`), model ID, and API key.
- Keys are stored on the device with Expo SecureStore. They are not included in the project ZIP.
- The app calls the provider from the device. The provider receives prompts and attached content according to its own API/privacy terms.

## Included
- Arabic-first RTL mobile UI with English-friendly model/provider labels
- Provider setup, selection, endpoint test, and removal
- Multiple conversations stored locally
- Text chat with OpenAI-compatible Chat Completions API
- Image attachments (vision models) and text/Markdown/CSV/JSON file attachments
- Bounded autonomous agent with tool-calling loop, calculator, and private notes
- Local settings and chat history

## Agent safety boundaries
The agent can calculate and manage notes only. It cannot execute shell commands, browse arbitrary websites, access other apps, send messages, or spend money. Add future capabilities only with explicit permission screens and server-side authorization.

## Important
This is a mobile client. It does not bundle a private AI model or provide free API credits. You need a valid API key from a compatible provider. For production multi-user use, move provider credentials and requests to an authenticated backend; do not embed shared API keys in the app.

## Build compatibility
The project targets Expo SDK 58 / React Native 0.88 and requires Node.js 22.13+ for local development. bynBuild's exact installed build image and dependency allowlist are controlled by bynBuild; if its cloud build rejects a package or SDK, share the build log and the source can be adjusted to that environment.
