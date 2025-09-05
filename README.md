# 🚀 OpenAI Agent SDK – Structured Output

## 🔹 Overview
Structured Output in the **OpenAI Agent SDK** allows you to enforce **typed, validated responses** from your agents.  
Instead of returning plain text, the model outputs data in a strict **schema** (defined using `pydantic`), ensuring reliability and easier integration with your applications.

---

## 🔹 Why Structured Output?
- ✅ Get **validated objects** instead of messy free text.  
- ✅ Define clear **schemas** with `pydantic`.  
- ✅ Reduce parsing errors and improve automation workflows.  
- ✅ Makes agents production-ready with **predictable outputs**.

---

## 🔹 Example

Below is a working example of **extracting structured information** about a person from natural language:

```python
import os, asyncio
from pydantic import BaseModel
from agents import Agent, Runner, OpenAIChatCompletionsModel, AsyncOpenAI

# Define schema
class BookInfo(BaseModel):
    title: str
    author: str
    year: int

# Setup model
llm_model = OpenAIChatCompletionsModel(
    model="gemini-2.5-flash",
    openai_client=AsyncOpenAI(
        api_key=os.getenv("GEMINI_API_KEY"),
        base_url="https://generativelanguage.googleapis.com/v1beta/openai/"
    )
)

# Create agent with structured output
agent = Agent(
    name="BookCollector",
    instructions="Extract book information from the user's message.",
    output_type=BookInfo,
    model=llm_model
)

async def main():
    result = await Runner.run(agent, "I just finished reading 'Atomic Habits' by James Clear, published in 2018.")
    print(result.final_output)

if __name__ == "__main__":
    asyncio.run(main())

```
## 🔹 Output

```

title='Atomic Habits' author='James Clear' year=2018

```