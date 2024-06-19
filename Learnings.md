Continued Discoveries:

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


Outcome:
- better prompt and function definitions
- multi level retry
- test bench to bring future bugs and failures for investigation


## Dialog Tests

1. Simple command line utility to simulate user inputs using another LLM
2. Prompt Engineer alone can reach 60-70% reliability, great start
3. Iterate with Prompt Engineer on the prompt to quickly experiment

Outcome:
- Prompt that works >99%
