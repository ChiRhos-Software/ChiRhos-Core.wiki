ChiRhos is a fully AI capable system. There are a comprehensive set of [MCP tools](AI-MCP-Tools) available if you want to bring-your-own AI models and agents (such as Claude or CoPilot) or you can use the built-in AI chat feature that uses ChiRhos's own hosted models.

To call the chat, simply call:

**PUT** /api/v{version}/chat

The message that is returned contains the message returned, as well as information about any files that were generated along with any MCP tool approvals that are required. To confirm tools, simply set the 'confirmTools' to true and send the MCP approvals back with your next message.

## Files

If files were included in the chat message received from ChiRhos, you can download them by:

**POST** /api/v{version}/chat/file

You will need to pass in:
* Conversation ID
* Container ID
* File ID

All of these can be found in the chat message that was received.

## Capabilities

The AI chat is connected to the same MCP tools that you can call. Most of the functions are available in the MCP tooling, and you can ask the AI chat what tools you can use. It is recommended that you give the AI chat some context if you want to call ChiRhos. Typically, this would be the Silo and the Pass Key, or if you are using Direct Authentication then it would be Silo, DirectTenant and DirectBearer.

Typical AI Chat prompts might be something like "Tell me how many products I have in the Pet Food category" or "Create an excel file with the top 10 most sold products last month".

You can also create up to 100 random items for testing using the AI chat. Just prompt it with something like "Create 100 random pets in the Pets type".

## Cost

AI chat messages are charged at a flat rate of one ChiRhos Credit per chat message (excluding MCP tool approvals), plus any usage caused by using the MCP tools.

