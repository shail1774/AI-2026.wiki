# Function Calling

Customizable Actions: Define functions to extend the capabilities of your Azure OpenAI assistants, enabling them to perform specific tasks beyond built-in functionalities.

Dynamic Execution: The model decides when to call a function based on the context of the conversation and the prompt.

Function Definition: Functions are described using a specific syntax within the prompt, including details like name, parameters, and expected output.

Parameter Passing: Functions can receive arguments (parameters) from the user or previous function calls to customize their behavior.

JSON Response: When the model decides to call a function, it provides a JSON object containing the function name and arguments within the response.

Iterative Calls: The model can call functions multiple times within a conversation, allowing for complex workflows and information exchange.
