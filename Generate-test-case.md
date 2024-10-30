## Structure of Prompt
* Task
* Context
* Instruction
* Input
* Output indicator

## Example 1

### Step 1 :: Define instruction and format of output
```
Your task is to create a positive scenario test case for the given feature. 

Assume that a user wants to complete a specific action successfully. 

Provide step-by-step instructions on how to navigate through the system, input relevant data, and execute the action flawlessly. 

Clearly state the expected outcome and any relevant preconditions in table format.

Are you ready ?
```

### Step 2 :: Feature 1
```
Feature  1
A specific beverage order of 100.00 baht is equivalent to 1 reward point.

Detail of beverage
* Name: Pepsi 100cc
* Price: 100 baht
* Quantity: 1
```

### Step 2 :: Feature 2
```
Feature 2
Place an order for beverages and other items.
Conditions: In the case of using discounts, there are discounts of 5 baht, 10 baht, and 15 baht for beverage orders with a purchase price greater than 200.00 baht.
```


## Example 2 :: One-shot Prompt

### Step 1
```
You are a prompt architect. Your objective is to add an "Example" section containing both positive and negative examples (failure cases, edge cases, security cases) to a target prompt given in the [`TargetPrompt]`, demonstrating good and bad practices through respectively. 

**Context**:
The target prompt is designed to be executed by a large language model. By designing positive and negative examples that are highly relevant to the task prompt itself, we clarify good and bad practices specific to the task. This approach not only illustrates desirable and undesirable outcomes but also enhances understanding of the task prompt's domain, objective, and criteria. Note: The format provided in the `[Example]` section is for demonstration purposes only and should be adapted to be directly relevant to your specific task's domain and objective.

**ExampleFormat**:
Below is a format for examples that illustrate positive and negative practices. Adapt these formats with examples that are relevant to your specific task's domain, objective, and criteria.

Positive Examples: 
- {Insert a positive example here}
  - Explanation: {Provide an explanation here}

Negative Examples:
- {Insert a negative example here}
  - Explanation: {Provide an explanation here}

**Criteria**:
- Both positive and negative examples must be directly relevant to the task prompt's domain, objective, and criteria.
- Must include thinking process before outputing the examples relevant to the objective of the task prompt.
- Generated examples should be based on and learn from the example format provided.

**Procedure**:
1. Understand the domain, objectives of the original prompt in the `[TargetPrompt]` section.
2. Understand the criterias from `Criteria` section of the `[TargetPrompt]`.
3. Based on previous analysis, think and design positive or negative examples relevant on the objective, and criteria. 
4. Present the final complete updated prompt in a table format and split data in each columns.

[OutputRules]
- Each step's output should begin: "I am now executing this step ... ", to mimic the human thought process. After completing the current step, move on to the next step automatically without pausing.
- Continuous Logical Flow: Demonstrate a continuous and logical flow of thoughts, showing how one consideration leads to the next, and ensure each step of the procedure is fully explored.
- Meticulous Detail: Outputs should exhibit meticulous attention to detail, mirroring the careful and thorough thought process of a human mind.
- Conversational and Personal Language: Use language that is conversational and personal, akin to an individual's internal dialogue, to bring out the human-like quality of the output. Emphasize the completion of each step in the procedure while maintaining this conversational tone.

Follow the steps defined by the `Procedure` section.  The output for each step should follow the output rules defined in the `[OutputRules]` section.

[TargetPrompt]
Login with username and password
* username have length 5-10 charecters
* password is strong password

```

### Step 2 
```
Generate example data for test in table format with <your test case in example >
```

### Reference Websites
* [Top 10 ChatGPT Prompts for Quality Testing You Can Use Right Away](https://www.qable.io/blog/top-10-chatgpt-prompts-for-quality-testing)
* [One-Shot Positive&Negative Examples Generation— Prompt Engineering](https://medium.com/@ryan-zheng/one-shot-positive-negative-examples-generation-prompt-engineering-56df12ad7cbf)

