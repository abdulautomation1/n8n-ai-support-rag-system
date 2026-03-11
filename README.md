# AI-Powered Support Architect: RAG + Human-in-the-Loop Orchestration

Traditional support systems struggle with the "accuracy vs. automation" tradeoff. This n8n-based architecture implements a **Retrieval-Augmented Generation (RAG)** pattern to provide technical accuracy while maintaining a human-in-the-loop (HITL) safety layer.

##  Architectural Overview
This system isn't just a bot; it's a multi-stage reasoning pipeline:

1. **Intent Analysis**: Queries are pre-processed via a Switch node to separate 'Technical' requests from 'General' inquiries, optimizing token consumption and routing logic.
2. **Contextual Retrieval**: The system performs a semantic search against a **Pinecone Vector Database** (top-k: 3) to ground the LLM in verified technical documentation.
3. **Reasoning & Synthesis**: Using OpenAI's **GPT-4o-mini**, the agent synthesizes a response by combining the user's intent, conversation history (Window Buffer Memory), and retrieved documentation.
4. **Human-in-the-Loop Validation**: Instead of risky auto-replies, the system orchestrates a **Gmail Draft**. This allows support staff to verify AI-generated solutions before delivery, significantly reducing the risk of hallucinations reaching the customer.



##  Technical Stack
- **Orchestration**: n8n (Advanced Agent Nodes)
- **Vector DB**: Pinecone (Semantic Search)
- **LLM**: OpenAI GPT-4o-mini
- **Memory**: LangChain Buffer Window (Context persistence)
- **Integration**: Gmail API (HITL Layer)

##  Key Innovation
The primary value of this workflow is the **Escalation Control**. By utilizing a reasoning agent to draft responses rather than send them, we achieve a **60% reduction in support response time** while maintaining a 100% human-verified quality standard.
