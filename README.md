# Summary

This is a quick attempt at recreating the [Michael Reeves short about gaslighting LLMs](https://www.youtube.com/shorts/WP5_XJY_P0Q). I attempt using both the responses API and the chat completions API and I was unsuccessful in recreating the behavior presented in the video. 

Potential Reasons:

1. OpenAI made a patch after observing that Michael was able to cause the bot to absolutely fall apart.

2. It was a patch created as part of trying to prevent the model from spiraling. For instance, asking ChatGPT models that cannot use the internet for search about the existence of a seahorse emoji sends the LLM into a spiral of self correction that never corrects.

3. Michael included a system prompt (which is hinted at in the clip) that is critical for the recreation.