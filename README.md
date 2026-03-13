# Explaing the following Prompt Engineering types with examples - Straightforward Prompts - Tabular Format Prompting - Missing Word Prompting - Preceding Question Prompting.
# AIM:
To design an AI-powered chatbot, start with Straightforward Prompting to define a professional, empathetic persona focused on troubleshooting and order tracking. Use Tabular Format Prompting to provide a structured knowledge base of common issues and solutions for quick, accurate retrieval. Incorporate Missing Word Prompting to ensure the bot uses pre-approved, brand-consistent templates for sensitive topics like refunds or delays. Finally, apply Preceding Question Prompting to force the AI to assess the user's tone and data completeness before it generates a response, ensuring a logical and user-friendly interaction.
# Straightforward Prompts:
Straightforward Prompting is the foundational technique of giving the AI a single, clear, direct command that defines its entire operating reality. It is the core instruction that sets the AI's identity, tone of voice, and primary purpose from the very beginning. For your customer support chatbot, a straightforward prompt would explicitly state: "You are the TechFlow Support AI; remain professional, helpful, and empathetic at all times, and only assist with product and order issues." This primary directive acts as the guardrails for every interaction, ensuring the AI doesn't stray off-topic or adopt an inappropriate persona, making it the most critical element of the bot’s configuration.

<img width="829" height="603" alt="image" src="https://github.com/user-attachments/assets/31e5466d-d931-4829-ae08-ad2cbd2b3b38" />

#  Zero-Shot Prompting
   Zero-shot prompting involves asking the AI to perform a task without providing any examples or demonstrations. The model relies entirely on its pre-trained knowledge to generate a response.
<img width="800" height="400" alt="image" src="https://github.com/user-attachments/assets/c110db43-11f9-4dd0-95e8-ffb8a6cfb033" />

#  Few-Shot Prompting
Few-shot prompting provides the AI with several examples (typically 2-5) of the desired task before asking it to complete a new instance. These examples demonstrate the input-output pattern the model should follow.
<img width="999" height="469" alt="image" src="https://github.com/user-attachments/assets/edf15a46-ae87-4692-bd3f-ae36f0cf7db9" />

#  Chain-of-Thought (CoT) Prompting
 Chain-of-thought prompting encourages the AI to show its reasoning process step-by-step before arriving at a final answer. This technique mimics human logical thinking and is particularly effective for complex problems requiring multi-step reasoning.
<img width="1200" height="900" alt="image" src="https://github.com/user-attachments/assets/4a579075-6edf-4708-a1f1-831c5762f0f4" />
# Tabular Format Prompting :
Tabular Format Prompting is a highly effective technique for organizing complex logic or data sets into a structured reference that the AI can easily parse. By presenting information in rows and columns, you eliminate the ambiguity that often comes with long-winded, prose-based instructions. For a customer service chatbot, this means you can provide a "lookup table" where specific customer problems are mapped directly to validated solutions and required follow-up questions. This structure acts as a restricted knowledge base, ensuring the AI delivers high-integrity technical support without hallucinating incorrect steps.

<img width="1236" height="826" alt="image" src="https://github.com/user-attachments/assets/f7dfd20e-e2e8-45f4-9297-6f43c2930e04" />
The benefits of tabular format prompting extend across multiple dimensions of AI interaction quality. Accuracy improves because the AI draws from precisely organized information rather than interpreting ambiguous text. Consistency increases because all responses reference the same structured data rather than relying on variable retrieval from unstructured knowledge. Scalability becomes manageable because adding new rows to tables is simpler than rewriting paragraphs, and the structure ensures new information integrates seamlessly with existing content.

## Missing Word Prompting:
Missing Word Prompting is a sophisticated prompt engineering technique that strategically omits specific words or phrases within a template, requiring the artificial intelligence to fill in only the designated blanks while keeping all surrounding text intact. This approach functions as a controlled fill-in-the-blank mechanism that forces the AI to adhere to pre-approved, brand-consistent language for sensitive topics while allowing for minimal personalization where appropriate. The technique is particularly valuable in customer service applications where maintaining consistent messaging around refunds, shipping delays, policy explanations, or complaint handling is essential for legal compliance and brand integrity

## Preceding Question Prompting:
Preceding Question Prompting is a strategic "warm-up" technique designed to guide the AI’s internal logic before it generates a final response to a user. Instead of asking the AI to immediately answer a customer, you first provide a set of reflective questions it must "consider" or "answer" internally. This forces the model to slow down and analyze the context, emotional subtext, and missing information within a query. By framing the prompt this way, you ensure the AI doesn't just provide a generic reply, but rather a calculated response based on a deeper understanding of the specific situation at hand.


In a customer service environment, this technique is vital for handling complex or emotionally charged interactions. For example, before responding to a complaint about a broken device, you might prompt the AI to first determine if the user is frustrated, if the device is still under warranty, and if the user has already tried basic troubleshooting. By answering these "preceding questions" internally, the AI can pivot its tone to be more empathetic if the user is upset, or more technical if the user is asking for specific repair steps. It essentially creates a "mental checklist" that the AI must complete to ensure high-quality output.

## conclusion :
 designing an AI-powered chatbot using these diverse prompting techniques ensures a balance between technical precision and human-like empathy. By layering Straightforward Prompts to establish a persona, Tabular Format Prompting to organize troubleshooting data, Missing Word Prompting to maintain brand consistency

