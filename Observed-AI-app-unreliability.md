Two major sources of LLM and Software failures:

1. Incorrect Function call - single shot failure
2. No Function call - multi shot failure

## Incorrect Function Call
LLM is expected to generate response that will include a call to function or JSON generation that software will translate to a function call. Single shot failure exhibits when query sent to LLM returns a response that
1. Wrong data passed to a function
2. Wrong parameters
2. Can not me mapped to a function - incorrect JSON
2. LLM fails to respond
3. LLM API failure


## No function call
In a conversational User interface user is waiting for AI app to produce some result. 
User is guided through a process that is setup by an LLM prompt containing multiple steps. In the conclusion of the process software have to determine that process has been completed. 

Typical failures are infinite chat or user is guided through the same questions again.

Chain of Thought Prompt, especially containing recursive instructions prone to never ending chat or chat that took too long to reach the goal.