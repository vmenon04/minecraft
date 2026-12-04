# AIBot

AIBot is a small Paper plugin that adds one command, `/ai <question>`. The question goes to an AI answering service, and the answer comes back in chat.

## Using it

```
/ai what's the fastest way to find a stronghold
```

- The player sees their question echoed in grey, then the answer in aqua.
- A player can have one question in flight at a time. Asking again before the answer arrives gets "Please wait for your previous AI response".
- Only players can use it, not the server console.
- If the service doesn't connect within 10 seconds or answer within 30, the player gets "AI request timed out. Please try again." Any other failure gives "Failed to contact AI."

The request runs off the server's main thread, so a slow answer never holds up the game.

## How a question is sent

Every question is prefixed with a short context, so answers stay about Minecraft. The default is "This question comes from a player on a Minecraft Java Edition server, so answer it in the context of Minecraft: ". The plugin then sends a JSON `POST` to the configured endpoint:

```json
{ "action": "answer", "query": "<context><question>" }
```

and shows the `answer` field of the JSON reply.

## Configuration

`plugins/AIBot/config.yml`, written with the defaults on first start:

| Key | Default | Meaning |
| --- | --- | --- |
| `ai_endpoint` | `https://why.com/api/ultimate-search` | The full URL of the answering service |
| `question_context` | the sentence above | Text put in front of every question |

## Building and releasing

```sh
mvn -B -f aibot/pom.xml package   # aibot/target/AIBot-X.Y.Z.jar
```

The jar bundles its one dependency (`org.json`), relocated so it can't clash with another plugin's copy. Its release (tag `aibot-vX.Y.Z`, made by release-please, which also sets the version in `pom.xml`) gets the jar attached. The [server image](rocket-lockett.md) doesn't use the released jar: it builds AIBot from source at the same commit.
