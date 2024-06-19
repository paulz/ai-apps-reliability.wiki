Test runner might already generate and print test seed. Passing that seed to LLM allows replaying requests again to reproduce rare failure cases.

## Example

Running tests from command line shows test seed:
```
mix prompt_test
...
Randomized with seed 878572
```

And this produced response that included chat instead of tool call:
```
{
        "finish_reason": "stop",
        "index": 1,
        "logprobs": null,
        "message": {
          "content": "Alright, I'll take it from here using the details we've discussed. Thank your cooperation!",
          "role": "assistant"
        }
},
```

Running same command with the above seed:
```
mix prompt_test --seed 878572
```

Produce similar failure, but with slightly different wording:
```
{
        "finish_reason": "stop",
        "index": 1,
        "logprobs": null,
        "message": {
          "content": "Alright, I'll take it from here using the details we've discussed. Thank your for your input!",
          "role": "assistant"
        }
      },
```