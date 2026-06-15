### 📄 Core Components & Script Responsibilities

## 🚀 Root Configurations.

pre-commit-config.yaml: Runs safety checks and enforces code quality formatting via Ruff and Black automatically before any commit is processed.

pyproject.toml: The single source of truth for all dependencies (CrewAI, LangChain, etc.) and tool configurations.

## 🧠 Orchestration Layer (src/engineers/)

main.py: The definitive entry point of the application. It loads environmental variables, instantiates inputs (e.g., the target Python file/library path), and triggers the multi-agent crew execution loop.

crew.py: The brain of the CrewAI infrastructure. Uses decorators (@agent, @task, @crew) to bind definitions from the configuration files into active Python objects, assigning specific custom tools to relevant agents.

## 🤖 Custom Agents (src/engineers/agents/)

migrator.py: Contains specialized execution prompts and code logic for the migration agent. It translates high-level Python code patterns, typings, and data structures into modern, memory-safe idiomatic Rust.

reviewer.py: Critically analyzes generated Rust code against compilation paradigms. It checks for borrow checker rules, missing lifetime annotations, and unoptimized structures.

tester.py: Coordinates validation by interpreting live compilation logs and feedback loops, ensuring that errors discovered during physical execution are channeled back appropriately.

## 🛠️ Agent Tools (src/engineers/tools/)

code_parser.py: Parses the source Python code to map function signatures, dependencies, and docstrings so that agents receive a structured representation rather than raw unorganized text.

rust_builder.py: Writes code blocks into a temporary file path inside an isolated workspace and runs cargo check / cargo build. If compilation fails, it extracts the standard error and injects it back to the agents for self-correction.

test_runner.py: Automatically constructs a Rust unit test file, runs cargo test, and captures terminal diagnostics to guarantee functional equivalence between Python and Rust.

## 🗃️ Declarative Data (src/engineers/config/ & knowledge/)

config/agents.yaml: Pure text configurations defining the persona, backstory, and core objective of each agent to keep prompt engineering entirely distinct from the execution code.

config/tasks.yaml: Maps out the chronological flow of tasks (e.g., parse_python_task $\\\rightarrow$ generate_rust_task $\\\rightarrow$ validate_compilation_task).

knowledge/: A structured directory containing Markdown reference guides, migration patterns, and typical edge cases that the agents can tap into using Retrieval-Augmented Generation (RAG)."""
