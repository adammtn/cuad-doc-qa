# 🔍 cuad-doc-qa - Ask Contracts, Get Verifiable Answers

[![Download Now](https://img.shields.io/badge/Download-Now-purple?style=for-the-badge&logo=github)](https://github.com/adammtn/cuad-doc-qa)

cuad-doc-qa is a free, private tool that lets you ask questions about contracts and get answers with exact quotes from the document. It runs entirely on your own computer, so your data never leaves your machine. Whether you are reviewing a rental agreement, an NDA, or any other legal contract, this tool helps you find the information you need quickly and confidently.

## 📋 What Is This?

Imagine you have a long contract and you want to know something specific, like “What is the notice period for termination?” or “Who owns the intellectual property?” Instead of reading every page, you type your question into cuad-doc-qa. The tool searches through the contract, finds the most relevant passages, and gives you a short answer along with the exact quote from the document. That way, you can verify the answer yourself.

The tool is built on CUAD (Contract Understanding Atticus Dataset), a public collection of real legal contracts. It uses a local AI model through Ollama, a free program that runs AI models on your computer. No internet connection is required after setup, and no data is sent to any server. The system also includes a feature called “abstention” – if the answer isn’t in the contract, it tells you instead of making something up. And it comes with built-in evaluation so you can see how well it performs.

## ✨ Key Features

- **Verifiable citations** – Every answer includes the exact quote from the contract, so you can check it yourself.
- **Local and private** – Runs completely on your computer using Ollama. No cloud, no accounts, no data sharing.
- **Smart search** – Uses BM25, a proven search algorithm, to find the most relevant passages in the contract.
- **Grounded answers** – The AI only uses the retrieved text to form its answer, which greatly reduces made-up information.
- **Abstention** – If the answer isn’t in the document, the tool says so rather than guessing.
- **Evaluation built-in** – Measures accuracy and citation quality, with results reported in the repository.
- **Works with CUAD contracts** – Designed for a large collection of real legal agreements, but you can also use your own text files.
- **Simple interface** – No programming knowledge needed to use the tool once it is set up.

## 🖥️ What You Need

- Windows 10 or Windows 11 (64-bit)
- At least 8 GB of RAM (16 GB recommended for smoother performance)
- 2 GB of free disk space for the application and AI models
- Ollama installed (free from [ollama.com](https://ollama.com)) – this is the engine that runs the AI model locally
- An internet connection for the initial download and setup

## 📥 Download and Run

**Visit this link to download the application:**  
[https://github.com/adammtn/cuad-doc-qa](https://github.com/adammtn/cuad-doc-qa)

After downloading, follow the instructions in the repository to set up and start the application. The setup is designed to be straightforward, and you do not need any programming experience. The download page contains all the details you need.

## 🚀 How to Use

1. Start the application by following the instructions from the download page.
2. Load a contract from the CUAD dataset or your own text file.
3. Type a question about the contract in plain English.
4. Read the answer along with the highlighted quote from the contract.
5. If the answer isn’t in the document, the tool will tell you it cannot find an answer.

The first time you ask a question, the AI model may take a moment to load. After that, responses are faster.

## 🛠️ Troubleshooting

- **The app won’t start** – Make sure Ollama is installed and running. You can check by opening a command prompt and typing `ollama list`. If you see a list of models, Ollama is working.
- **No answers appear** – Ensure the contract text is loaded correctly. Try asking a simpler or more direct question.
- **Slow responses** – Close other programs to free up memory. The first question may take longer as the AI model loads into memory.
- **Download issues** – Visit the GitHub page directly and use the green “Code” button to download the repository as a ZIP file, then extract it.
- **Error messages** – Check the repository’s issue tracker or README for common solutions. The community is helpful and responsive.

## 📊 Evaluation and Accuracy

The tool includes built-in evaluation scripts that test how often it provides correct answers with proper citations. Results are reported in the repository. The system is designed to be transparent: you can see exactly which passage was used for each answer, so you can judge the accuracy yourself. This makes it a reliable assistant for contract review, not a black box.

## 🤝 Contributing

This is an open-source project. You can report issues, suggest new features, or contribute code on the GitHub page. All contributions are welcome. Whether you are a developer or just a user with feedback, your input helps improve the tool.

## 📄 License

The project is available under an open-source license. See the repository for full details.

Keywords: bm25, citations, contract-analysis, cuad, grounding, information-retrieval, legal-nlp, llm-evaluation, ollama, python, question-answering, rag, retrieval-augmented-generation, sqlite-fts5