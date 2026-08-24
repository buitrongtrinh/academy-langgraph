```python
from langchain_openai import ChatOpenAI
_set_env("OPENAI_API_KEY")
llm = ChatOpenAI(model="gpt-4o")
```

```python
from langchain_deepseek import ChatDeepSeek
_set_env("DEEPSEEK_API_KEY")
llm = ChatDeepSeek(model="deepseek-v4-flash")
```

```python
from langchain_google_genai import ChatGoogleGenerativeAI
_set_env("GEMINI_API_KEY")
llm = ChatGoogleGenerativeAI(model="gemini-3.1-flash-lite")
```
