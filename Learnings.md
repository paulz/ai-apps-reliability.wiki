Continued Discoveries:

# Organization of tests
1. Separate suite of AI tests
2. CI job runs on commit
3. CI job that can run N iterations with expected M success rate
4. enable experimental branches `prompt_experiment/**' to run on CI only AI tests
5. AI tests should be light and fast, not load databases, require docker
6. Only keep tests that have been known to fail.

# Repeated tests

1. Rerun same tests multiple time to measure reliability. 
2. Report reliability as 8/10 or 95/100, not just %%
3. Include both single response and dialog, but not mix
4. Regression suite for model changes.

## Single Response Tests
1. Written in language of the app
2. Run against production LLM
3. Iterate on Prompt and Functions definitions
3. Extract into a separate suite, that can be run repeatedly 
4. Log LLM response to debug
5. Pass test seed to LLM to generate repeatable tests. See [[Seed LLM from Tests]]


### Outcome

- better prompt and function definitions
- multi level retry
- test bench to bring future bugs and failures for investigation

### Common Exceptions

#### `multi_tool_use.parallel`

Sometimes OpenAI Chat GPT API calls unknown function `multi_tool_use.parallel`

It happened 15 times out of 200 test runs with 2 tests.

Model, date and system fingerprint from the response:
```JSON
    "created": 1718860418,
    "id": "chatcmpl-9c4P4NYve8k2afG0pko70lTUSsEoT",
    "model": "gpt-4o-2024-05-13",
    "object": "chat.completion",
    "system_fingerprint": "fp_f4e629d0a5",
```
Chat completion get this JSON:
showing call to `multi_tool_use.parallel` function

```JSON
{
  "finish_reason": "tool_calls",
  "index": 3,
  "logprobs": null,
  "message": {
    "content": null,
    "role": "assistant",
    "tool_calls": [
      {
        "function": {
          "arguments": "{\"tool_uses\":[{\"recipient_name\":\"product_title\",\"parameters\":{\"content\":\"Story Scribe\"}},{\"recipient_name\":\"one_liner\",\"parameters\":{\"content\":\"Transform interview transcripts into actionable user stories\"}}]}",
          "name": "multi_tool_use.parallel"
        },
        "id": "call_IzGXwVa5OfBd9XcCJOkt2q0s",
        "type": "function"
      }
    ]
  }
}
```

while expecting a regular documented JSON.
See below example showing `tool_calls` with 2 functions:
```JSON
{
  "finish_reason": "tool_calls",
  "index": 4,
  "logprobs": null,
  "message": {
    "content": null,
    "role": "assistant",
    "tool_calls": [
      {
        "function": {
          "arguments": "{\"content\": \"StoryCrafter\"}",
          "name": "product_title"
        },
        "id": "call_IzGXwVa5OfBd9XcCJOkt2q0s",
        "type": "function"
      },
      {
        "function": {
          "arguments": "{\"content\": \"Transform raw interview transcripts into editable user stories.\"}",
          "name": "one_liner"
        },
        "id": "call_CEoZ8WKaYcsdPMWpYXqkmAVe",
        "type": "function"
      }
    ]
  }
}
```

To extract actual tool calls:
1. Parse `arguments` JSON object
2. Iterate over `tool_uses` array to call functions:
   1. get function name from `recipient_name` value
   2. `parameters` will be JSON object for function arguments


## Dialog Tests

1. Simple command line utility to simulate user inputs using another LLM
2. Prompt Engineer alone can reach 60-70% reliability, great start
3. Iterate with Prompt Engineer on the prompt to quickly experiment

Outcome:
- Prompt that works >99%
