1. GPT (General Pretrained Transformer)
A General Pretrained Transformer (GPT) is a type of large language model that is trained on a massive amount of text data to generate human-like text. The workflow of a GPT model is as follows:

Pretrain on massive text corpora: The model is trained on a large dataset of text and code.

Encode input prompts via tokenization & embeddings: The input text is broken down into smaller units called tokens, which are then converted into numerical representations called embeddings.

Process through transformer layers to produce hidden states: The embeddings are processed through a series of transformer layers, which are neural networks that are designed to process sequential data.

Decode and output text: The model decodes the hidden states to generate the output text.

Sample or select top-k tokens sequentially: The model selects the most likely next token from a probability distribution.

Calculate next-token logits and probabilities: The model calculates the probability of each possible next token.

2. MoE (Mixture of Experts)
A Mixture of Experts (MoE) is a type of neural network architecture that consists of multiple "expert" networks, each of which is specialized in a different task. The workflow of an MoE model is as follows:

Train sub-networks plus a gating/routing network: The model is trained with multiple expert networks and a gating network that learns which expert to use for a given input.

Tokenize and embed input text: The input text is tokenized and converted into embeddings.

Gating network selects top-k experts per token: The gating network selects the most relevant expert networks for each token.

Decode based on selected result: The output is generated based on the output of the selected expert networks.

Merge expert outputs (weighted or aggregated): The outputs of the expert networks are combined to produce the final output.

Forward input to only those experts: The input is only sent to the selected expert networks, which saves computational resources.

3. LRM (Large Reasoning Model)
A Large Reasoning Model (LRM) is a type of large language model that is designed to perform logical reasoning. The workflow of an LRM is as follows:

Tokenize input and context: The input text and context are tokenized.

Generate initial chain-of-thought steps internally: The model generates a series of intermediate reasoning steps.

Evaluate/rank possible reasoning paths (reflection/actor): The model evaluates the different reasoning paths and selects the most likely one.

Output supported by final reasoning: The final output is based on the selected reasoning path.

Decode on final logical answer: The model decodes the final logical answer.

Optionally re-generate reasoning steps: The model can optionally regenerate the reasoning steps to improve the quality of the output.

4. VLM (Vision Language Model)
A Vision Language Model (VLM) is a type of model that can process both images and text. The workflow of a VLM is as follows:

Encode image: The input image is encoded into a numerical representation.

Tokenize any text input: The input text is tokenized.

Fuse vision & text modalities into unified embeddings: The image and text representations are combined into a single representation.

Decode answer on fused representation: The model decodes the answer based on the fused representation.

Attend across modalities to generate reasoning: The model attends to both the image and text to generate the reasoning.

Process through joint transformer layers: The fused representation is processed through a series of transformer layers.

5. SLM (Small Language Model)
A Small Language Model (SLM) is a type of language model that is smaller in size than a large language model. The workflow of an SLM is as follows:

Tokenize input: The input text is tokenized.

Embed tokens into lower-dimensional space: The tokens are embedded into a lower-dimensional space, which reduces the computational cost.

Process through fewer transformer layers: The embeddings are processed through a smaller number of transformer layers.

Decode and output text: The model decodes the output text.

Sample or pick the most likely tokens: The model selects the most likely next token from a probability distribution.

Compute next-token probabilities: The model calculates the probability of each possible next token.

6. LAM (Large Action Model)
A Large Action Model (LAM) is a type of model that can take actions in an environment. The workflow of a LAM is as follows:

Task description and environment state: The model is given a description of the task and the current state of the environment.

Tokenize description and environment: The task description and environment state are tokenized.

Plan sequence of actions (CoT planning): The model plans a sequence of actions to achieve the goal.

Monitor results, revise or iterate as needed: The model monitors the results of its actions and revises its plan as needed.

Execute actions in environment: The model executes the actions in the environment.

Generate API/command calls or control signals: The model generates the necessary API calls or control signals to execute the actions.

7. HRM (Hierarchical Reasoning Model)
A Hierarchical Reasoning Model (HRM) is a type of model that can perform hierarchical reasoning. The workflow of an HRM is as follows:

Encode high-level task context: The model encodes the high-level context of the task.

High-level planner: abstract planning: The model generates an abstract plan to solve the task.

Low-level L-model: detailed computation: The model uses a low-level model to perform detailed computations.

Decode final answer: The model decodes the final answer.

Iterate H and L until task completion: The model iterates between the high-level and low-level models until the task is complete.

Hierarchical convergence loop: The model uses a hierarchical convergence loop to ensure that the high-level and low-level models are consistent.

8. ToolFormer (Tools trained models)
ToolFormer is a type of model that can use external tools to improve its performance. The workflow of a ToolFormer model is as follows:

Pretrain base LLM: The model is pretrained on a large dataset of text and code.

Prompt the model to sample outputs: The model is prompted to generate outputs that can be improved by using external tools.

Filter outputs: The outputs are filtered to select the ones that are most likely to be improved by using external tools.

Evaluate the output: The output is evaluated to determine if it can be improved by using external tools.

Test model at inference to call tools: The model is tested to see if it can call the external tools correctly.

Fine-tune model on filtered data: The model is fine-tuned on the filtered data to improve its ability to use external tools.
