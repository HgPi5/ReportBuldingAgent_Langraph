# Document Assistant Project

This project can summarize, perform calculations and answer questions based on documents. 

## Getting Started
agent.py
AgentState is created with state variables which are shared between nodes and are updated if needed. qa-agent, summarization_agent, calculation_agents are implemented to do the respective calculation taking proper structured prompts from prompts.py and perform required operations like calling tools, summarization.
The intent is classified and is passed on as next_step to invoke qa/summarization/calculation agent. update_memory is invoked after every agent call. MEMORY_SYSTEM_PROMPT is used to call llm, to keep concise summary of the chat history, documents referenced so far. UpdateMemroyResponse is used to get a structured output. The assistant keep asking for new task until it was told to end.
schemas.py
Pydantic Class is used to implement schemas which will maintain structured output when there is answer response, summarized response, calculation response, user memory update, user intent and session state
tools.py
Calculator tool to be available for llm is implemented here. logs that are needed to maintain errors handling is implemented in this script.

For langgraph implementation coniditional edges are created based on next_step values. The graph is compiled using inmemorysaver is used. InMemorySaver() compilations uses RAM memory to store runs which will be lost once the system shuts down. checkpointer compilation uses backend memory like cloud to store/ restore each run. Configurations with threadids are used to maintain seperate threads for seperate users.

# What happens when the assistant is invoked.
The assistance initially has some welcome messages and asks for a user id when run as first messages.
1. When a user id is given, it is taken as thread id and is updated as config in the agentstate and is passed to all nodes. This is consistent across each run and cannot be changed internally. 
2. A prompt is requested from the user on what request is needed. When the prompt is given, the text is passed to classify_intent function which analyses the text and finds the 'intent' of user. Based on this intent, the user request text/ prompt is sent to respective agent qa_agent/summarization_agent/calculation_agent. In case of calculation_agent tools are used if there is any calculation requested by user.
3. After completing invoking the agent, at every step memory is updated with all the messages/ interactions so far and documents if at all any used.
4. after finishing the user request in a structured format with schemas, If a used requests for additional information the assistant again starts the entire process again. When given END, the assistant exits.


