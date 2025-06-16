“Vibe coding" is an AI-dependent programming technique where a person describes a problem in a few sentences as a prompt to a large language model (LLM) tuned for coding. Vibe coding is claimed by its advocates to allow even amateur programmers to produce software without the extensive training and skills required for software engineering.

Having said that, it's interesting. For simple stuff I totally agree, you just word your problem in a good way (that might take a few tries), then throw it at your LLM of choice, and ta-da! you get code.

Turns out something as seemingly straightforward as the FrozenLake algorithm doesn't count as simple enough for vibe coding to be truly straightforward.

I chose to use PyRTL is lieu of something like Verilog both for the challenge and the fact that I could run everything in the same window without having to use other software. 

The issue arises that due to the nature and timescale of this project, vibe coding poses an interesting problem. I'm no expert at Python, hardly a novice. Furthermore, PyRTL is [as I've learned] extremely finicky and particular about things. Vibe coding with a mix of ChatGPT o4-mini-high and Gemini 2.5 Pro, I would submit my current code and whatever error I got when compiling or executing, repeatedly. Each time an error was fixed and another one popped up, I'd cycle back to the beginning, copy code, upload to LLM, ask for help, solve error, maybe get error. But due to my limited understanding of both the language as well as the key library, I was limited to this as a debugging method.