# YapCam in ChatGPT

[YapCam](https://yapcam.cc) is a teleprompter. This app lets someone who writes a video script, a speech or a pitch in ChatGPT send it to YapCam's teleprompter and read it to camera: on a computer in the [web teleprompter](https://yapcam.cc/teleprompter), on an iPhone in the YapCam camera app.

## What is here

- `plugin.json`, `mcp.json`, `assets/`: the app package submitted to OpenAI's plugin directory.
- `demo.mp4`: the review walkthrough. Every tool result in it is a real call to the server, and every link it returns is opened on yapcam.cc.

## The server

`https://yapcam.cc/api/mcp` (MCP, Streamable HTTP, no sign-in). Two tools:

- `send_script_to_teleprompter` takes the script (and an optional title and language) and answers a short private link, `yapcam.cc/s/<id>`, that opens it ready to read. The script is kept 30 days, then erased.
- `time_script` says how long a script takes to say and how many words to cut to fit a target length. It stores nothing.

Any MCP client can connect to it. Privacy: https://yapcam.cc/legal/privacy. Support: https://yapcam.cc/support.
