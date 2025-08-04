# LangChain and LangGraph Tutorial Series

A comprehensive, hands-on tutorial series for mastering LangChain and LangGraph development. This tutorial takes you from basic setup to advanced production-ready patterns with practical examples and real-world applications.

## Tutorial Overview

This tutorial series consists of 7 progressive lessons, each building upon the previous ones:

### [Lesson 1: Setup and Installation](./lesson-1-setup/)
- Python environment setup
- Installing LangChain and LangGraph
- API key configuration
- Basic functionality testing
- Troubleshooting common issues

### [Lesson 2: LangChain Basics](./lesson-2-langchain-basics/)
- Core LangChain components (Messages, Chat Models, Prompts)
- Output Parsers and chain composition
- LangChain Expression Language (LCEL)
- Error handling and model comparison
- Building reusable chain patterns

### [Lesson 3: Working with LLMs](./lesson-3-working-with-llms/)
- Multiple LLM providers (OpenAI, Anthropic, local models)
- Model parameters and configuration
- Streaming responses and token management
- Cost estimation and optimization
- Performance benchmarking

### [Lesson 4: Chains and Prompting](./lesson-4-chains-and-prompting/)
- Advanced prompting techniques (Chain-of-thought, Few-shot learning)
- Structured output with Pydantic
- Sequential and conditional chains
- Memory-enabled conversational chains
- Tool usage and function calling

### [Lesson 5: LangGraph Introduction](./lesson-5-langgraph-introduction/)
- Transition from LangChain to LangGraph
- State management with TypedDict
- Nodes, edges, and conditional routing
- Cycles and iterative processing
- Graph visualization and debugging

### [Lesson 6: Building Workflows](./lesson-6-building-workflows/)
- Agent-like workflows with tool usage
- Human-in-the-loop interactions
- Multi-agent collaboration systems
- Error handling and recovery patterns
- Workflow monitoring and observability

### [Lesson 7: Advanced Patterns](./lesson-7-advanced-patterns/)
- Performance optimization and parallel processing
- Advanced caching strategies
- Async workflows and health monitoring
- Multi-modal data processing pipelines
- Production deployment patterns

## Getting Started

### Prerequisites
- Python 3.8 or higher
- Basic understanding of Python programming
- API keys for LLM providers (OpenAI, Anthropic - optional but recommended)

### Quick Start
1. Clone this repository:
   ```bash
   git clone https://github.com/yourusername/langchain-langgraph-tutorial.git
   cd langchain-langgraph-tutorial
   ```

2. Start with Lesson 1 to set up your environment:
   ```bash
   jupyter notebook lesson-1-setup/lesson-1-setup-and-installation.ipynb
   ```

3. Follow each lesson in order for the best learning experience.

## What You'll Learn

### Core Skills
- **LangChain Fundamentals**: Messages, prompts, chains, and output parsing
- **LLM Integration**: Working with multiple providers and optimizing performance
- **Advanced Prompting**: Chain-of-thought, few-shot learning, and structured output
- **LangGraph Workflows**: State management, conditional routing, and complex workflows
- **Production Patterns**: Error handling, monitoring, caching, and deployment

### Real-World Applications
- Build conversational AI systems
- Create document analysis pipelines
- Implement approval workflows with human oversight
- Design multi-agent collaboration systems
- Deploy production-ready AI applications

## Technologies Covered

- **LangChain**: Framework for developing applications with LLMs
- **LangGraph**: Library for building stateful, multi-actor applications
- **OpenAI GPT Models**: GPT-3.5 and GPT-4 integration
- **Anthropic Claude**: Claude-3 model integration
- **Jupyter Notebooks**: Interactive development environment
- **Python Libraries**: AsyncIO, Pydantic, Redis, SQLAlchemy, and more

## Project Structure

```
langchain-langgraph-tutorial/
├── lesson-1-setup/
│   └── lesson-1-setup-and-installation.ipynb
├── lesson-2-langchain-basics/
│   └── lesson-2-langchain-basics.ipynb
├── lesson-3-working-with-llms/
│   └── lesson-3-working-with-llms.ipynb
├── lesson-4-chains-and-prompting/
│   └── lesson-4-chains-and-prompting.ipynb
├── lesson-5-langgraph-introduction/
│   └── lesson-5-langgraph-introduction.ipynb
├── lesson-6-building-workflows/
│   └── lesson-6-building-workflows.ipynb
├── lesson-7-advanced-patterns/
│   └── lesson-7-advanced-patterns.ipynb
├── .gitignore
└── README.md
```

## Learning Path

### Beginner Path (Lessons 1-3)
Perfect for those new to LangChain:
- Start with setup and basic concepts
- Learn core LangChain components
- Understand different LLM providers

### Intermediate Path (Lessons 4-5)
For developers ready to build more complex applications:
- Master advanced prompting techniques
- Transition to LangGraph for stateful workflows
- Implement conditional logic and routing

### Advanced Path (Lessons 6-7)
For production-ready application development:
- Build sophisticated multi-agent systems
- Implement monitoring and optimization
- Deploy scalable AI applications

## Key Features

- **Hands-on Examples**: Every concept includes working code examples
- **Progressive Difficulty**: Each lesson builds on previous knowledge
- **Real-world Focus**: Practical examples relevant to production use
- **Error Handling**: Robust error handling and fallback mechanisms
- **Best Practices**: Industry-standard coding patterns and techniques
- **Performance Optimization**: Caching, parallel processing, and monitoring

## Dependencies

### Core Dependencies
```
langchain >= 0.1.0
langgraph >= 0.0.40
openai >= 1.0.0
anthropic >= 0.8.0
jupyter >= 1.0.0
python-dotenv >= 1.0.0
```

### Optional Dependencies
```
redis >= 4.0.0          # For advanced caching
psutil >= 5.9.0         # For system monitoring  
sqlalchemy >= 2.0.0     # For persistent state
aiohttp >= 3.8.0        # For async operations
prometheus-client       # For metrics collection
```

## Additional Resources

### Documentation
- [LangChain Documentation](https://python.langchain.com/)
- [LangGraph Documentation](https://langchain-ai.github.io/langgraph/)
- [OpenAI API Documentation](https://platform.openai.com/docs)
- [Anthropic API Documentation](https://docs.anthropic.com/)

### Community
- [LangChain Discord](https://discord.gg/cU2adEyC7w)
- [LangChain GitHub](https://github.com/langchain-ai/langchain)
- [LangGraph GitHub](https://github.com/langchain-ai/langgraph)

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request. For major changes, please open an issue first to discuss what you would like to change.

### Areas for Contribution
- Additional practice exercises
- More real-world examples
- Performance optimizations
- Documentation improvements
- Bug fixes and error handling

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- The LangChain team for creating an amazing framework
- The LangGraph team for building powerful workflow capabilities
- The open-source community for continuous improvements and feedback

---

## Support

If you encounter any issues or have questions:

1. Check the troubleshooting section in Lesson 1
2. Review the specific lesson's documentation
3. Open an issue on GitHub with detailed information about your problem

Happy learning!