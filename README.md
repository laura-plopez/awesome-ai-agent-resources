# Awesome AI Agent Resources   [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

Curated list of official and production-ready resources for building AI agents.

This list focuses on **agent-oriented AI development**, including single-agent and multi-agent systems, with an emphasis on:
- Official SDKs and templates
- Production-ready starter kits
- Reference architectures
- Actively maintained open-source projects

## Table of Contents

- [Templates and Starter Kits](#templates-and-starter-kits)
- [Agent Frameworks](#agent-frameworks)
- [Official SDKs](#official-sdks)
- [Tools and Utilities](#tools-and-utilities)
- [Use Cases](#use-cases)
- [Contributing](#contributing)
- [License](#license)

## Templates and Starter Kits

### Google Cloud

- **Agent Starter Pack**  
  Official production-ready agent template for Google Cloud, including infrastructure, CI/CD, and observability.  
  [Repo](https://github.com/GoogleCloudPlatform/agent-starter-pack) · [Docs](https://googlecloudplatform.github.io/agent-starter-pack/)

  **Requires**: Google Cloud account, Vertex AI

- **Google Agentic Workflows Samples**  
  Collection of official examples showcasing agentic workflows (RAG, assistants, voice, etc.) built on Vertex AI and the ADK.  
  [Repo](https://github.com/google/adk-samples) · [Docs](https://google.github.io/adk-docs/)

  **Requires**: Google Cloud account, Vertex AI

### Microsoft Azure

- **Azure AI Agent Samples**  
  Official examples of agents and workflows built using Azure AI Studio.  
  [Repo](https://github.com/Azure-Samples/azureai-samples)

  **Requires**: Azure account

### OpenAI

- **OpenAI Agents & RAG Cookbook Examples**  
  Collection of official examples for building agents, using tools, implementing RAG, and creating multi-step workflows with OpenAI APIs.  
  [Repo](https://github.com/openai/openai-cookbook)

- **OpenAI Realtime / Voice Agents Starter**  
  Examples of real-time and voice-enabled agents built on OpenAI’s Realtime API.  
  [Repo](https://github.com/openai/openai-realtime-api-beta)

  **Requires**: OpenAI API access

## Agent Frameworks

- **AutoGen**  
  Conversational multi-agent framework focused on research and agent-to-agent collaboration.  
  [Repo](https://github.com/microsoft/autogen) · [Docs](https://microsoft.github.io/autogen/)

- **CrewAI**  
  Lightweight framework for role-based multi-agent orchestration with simple abstractions.  
  [Repo](https://github.com/joaomdmoura/crewAI) · [Docs](https://docs.crewai.com/)

- **Flowise**  
  Popular visual builder for orchestrating agents and RAG pipelines using LangChain, LlamaIndex, and multiple model providers.  
  [Repo](https://github.com/FlowiseAI/Flowise) · [Docs](https://docs.flowiseai.com/)

  **Requires**: LangChain or LlamaIndex

- **LangChain**  
  Popular framework for building agents with tools, memory, and broad ecosystem integrations.  
  [Repo](https://github.com/langchain-ai/langchain) · [Docs](https://python.langchain.com/)

- **LangGraph**  
  Graph-based framework for building stateful and deterministic agent workflows.  
  [Repo](https://github.com/langchain-ai/langgraph) · [Docs](https://langchain-ai.github.io/langgraph/)

- **Letta (formerly MemGPT)**  
  Framework designed for stateful agents with long-term memory, suited for use cases where persistent context is critical.  
  [Repo](https://github.com/letta-ai/letta) · [Docs](https://docs.letta.ai/)

- **LlamaIndex**  
  Widely adopted framework for RAG and building agents over proprietary data, with deep integrations across the LLM ecosystem.  
  [Repo](https://github.com/run-llama/llama_index) · [Docs](https://docs.llamaindex.ai/)

- **Rasa**  
  Widely used framework for conversational assistants and task-oriented agents, with a strong focus on production and enterprise deployment.  
  [Repo](https://github.com/RasaHQ/rasa) · [Docs](https://rasa.com/docs/)

- **Semantic Kernel**  
  Enterprise-oriented SDK for orchestrating agents, planners, plugins, and memory across multiple languages.  
  [Repo](https://github.com/microsoft/semantic-kernel) · [Docs](https://learn.microsoft.com/semantic-kernel/)

## Official SDKs

- **Anthropic SDKs (Claude)**  
  Official SDKs for building agent systems using Claude models.  
  [Python](https://github.com/anthropics/anthropic-sdk-python) · [TypeScript](https://github.com/anthropics/anthropic-sdk-typescript)

  **Requires**: Anthropic API access

- **Azure OpenAI SDKs**  
  Enterprise-grade SDKs for OpenAI models hosted on Azure.  
  [Python](https://github.com/Azure/azure-sdk-for-python/tree/main/sdk/ai/azure-ai-inference) · [.NET](https://github.com/Azure/azure-sdk-for-net/tree/main/sdk/openai/Azure.AI.OpenAI)

  **Requires**: Azure account

- **Google Vertex AI SDKs**  
  SDKs for integrating Gemini models and agent workflows on Google Cloud.  
  [Python](https://github.com/googleapis/python-aiplatform) · [Node.js](https://github.com/googleapis/nodejs-vertexai)

  **Requires**: Google Cloud account

- **OpenAI SDKs**  
  Official SDKs for building agents with OpenAI models and APIs.  
  [Python](https://github.com/openai/openai-python) · [Node.js](https://github.com/openai/openai-node) · [.NET](https://github.com/openai/openai-dotnet)

  **Requires**: OpenAI API access

## Tools and Utilities

<details>
<summary><strong>Observability and Monitoring</strong></summary>

- **Helicone**  
  Observability and analytics layer for LLM API usage, including latency and cost tracking.  
  [Site](https://www.helicone.ai/) · [Docs](https://docs.helicone.ai/)

- **LangSmith**  
  Observability, debugging, and evaluation platform for LangChain-based agents.  
  [Site](https://smith.langchain.com/) · [Docs](https://docs.smith.langchain.com/)

  **Requires**: LangChain

- **Langfuse**  
  Open-source observability and tracing platform for LLM applications and agents.  
  [Repo](https://github.com/langfuse/langfuse) · [Docs](https://langfuse.com/docs)

- **TWZRD Agent Intel**  
  On-chain trust scoring and identity verification for AI agents on Solana. MCP server exposes `score_agent`, `preflight_check` (free), and `get_trust_receipt` (HTTP 402 micropayment) — lets agent systems monitor and verify peer-agent trustworthiness before delegating tasks or funds.  
  [Site](https://intel.twzrd.xyz) · [MCP](https://intel.twzrd.xyz/mcp)

</details>

<details>
<summary><strong>Evaluation and Testing</strong></summary>

- **DeepEval**  
  Testing and evaluation framework for LLMs and agent pipelines.  
  [Repo](https://github.com/confident-ai/deepeval) · [Docs](https://docs.confident-ai.com/)

- **Promptfoo**  
  Tool for testing, comparing, and validating prompts and LLM outputs.  
  [Repo](https://github.com/promptfoo/promptfoo) · [Docs](https://promptfoo.dev/docs)

- **RAGAS**  
  Evaluation framework for retrieval-augmented generation systems.  
  [Repo](https://github.com/explodinggradients/ragas) · [Docs](https://docs.ragas.io/)

  **Requires**: RAG-based system

</details>

<details>
<summary><strong>Vector Databases</strong></summary>

- **Chroma**  
  Lightweight open-source vector database focused on developer experience.  
  [Repo](https://github.com/chroma-core/chroma) · [Docs](https://docs.trychroma.com/)

- **Qdrant**  
  High-performance open-source vector database written in Rust.  
  [Repo](https://github.com/qdrant/qdrant) · [Docs](https://qdrant.tech/documentation/)

- **Pinecone**  
  Managed vector database designed for production-scale semantic search and RAG systems.  
  [Site](https://www.pinecone.io/) · [Docs](https://docs.pinecone.io/)

  **Requires**: Cloud account

- **Weaviate**  
  Open-source vector database with hybrid search and GraphQL API.  
  [Repo](https://github.com/weaviate/weaviate) · [Docs](https://weaviate.io/developers/weaviate)

</details>

<details>
<summary><strong>Workflow and Orchestration</strong></summary>

- **Prefect**  
  Workflow orchestration tool for data and AI pipelines.  
  [Repo](https://github.com/PrefectHQ/prefect) · [Docs](https://docs.prefect.io/)

- **Temporal**  
  Durable execution platform for long-running and stateful workflows, often used with agent systems.  
  [Site](https://temporal.io/) · [Docs](https://docs.temporal.io/)

</details>

## Use Cases

<details>
<summary><strong>Customer Support and Conversational Agents</strong></summary>

- **Azure Customer Service Conversational Insights**  
  End-to-end conversational agent solution for customer support scenarios on Azure.  
  [Repo](https://github.com/Azure-Samples/communication-services-AI-customer-service-sample)

- **Google ADK Customer Service Agent**  
  Reference implementation of a customer service agent using Google’s Agent Development Kit.  
  [Repo](https://github.com/google/adk-samples/tree/main/python/agents/customer-service)

</details>

<details>
<summary><strong>Retrieval-Augmented Generation (RAG)</strong></summary>

- **Azure Contoso Chat**  
  Complete reference architecture for a RAG-based enterprise chat application.  
  [Repo](https://github.com/Azure-Samples/contoso-chat)

- **Google Agentic RAG**  
  Agentic RAG example built on Google Cloud’s Agent Starter Pack.  
  [Repo](https://github.com/GoogleCloudPlatform/agent-starter-pack/tree/main/agent_starter_pack/agents/agentic_rag)

- **LlamaIndex RAG Examples**  
  Collection of practical RAG examples using LlamaIndex.  
  [Repo](https://github.com/run-llama/llama_index/tree/main/docs/examples)

</details>

<details>
<summary><strong>Multi-Agent Systems</strong></summary>

- **AutoGen Multi-Agent Notebooks**  
  Research-oriented examples of multi-agent coordination using AutoGen.  
  [Repo](https://github.com/microsoft/autogen/tree/main/python/packages/autogen-studio)

- **CrewAI Examples**  
  Example projects demonstrating collaborative multi-agent workflows with CrewAI.  
  [Repo](https://github.com/joaomdmoura/crewAI-examples)

- **Google Multi-Agent Marketing Agency**  
  Multi-agent system simulating a marketing agency built with Google ADK.  
  [Repo](https://github.com/google/adk-samples/tree/main/python/agents/marketing-agency)

</details>

<details>
<summary><strong>Code and Developer Assistants</strong></summary>

- **Software Bug Assistant (Google ADK)**  
  Agent designed to assist with debugging and software issue analysis.  
  [Repo](https://github.com/google/adk-samples/tree/main/python/agents/software-bug-assistant)

- **Plumber Data Engineering Assistant**  
  Agent focused on assisting with data engineering tasks and pipelines.  
  [Repo](https://github.com/google/adk-samples/tree/main/python/agents/plumber-data-engineering-assistant)

</details>

<details>
<summary><strong>Voice and Real-Time Agents</strong></summary>

- **Google Realtime Conversational Agent**  
  Example of a real-time conversational agent built with Google ADK.  
  [Repo](https://github.com/google/adk-samples/tree/main/python/agents/realtime-conversational-agent)

- **OpenAI Realtime API Examples**  
  Examples showcasing real-time and voice-enabled agents using OpenAI APIs.  
  [Repo](https://github.com/openai/openai-realtime-api-beta)

</details>


## Contributing

Contributions are welcome!  
Please read [CONTRIBUTING.md](CONTRIBUTING.md) before submitting a pull request.


## License

MIT
