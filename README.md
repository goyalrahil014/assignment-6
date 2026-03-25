# RAG Assignment - Retrieval Augmented Generation System

A comprehensive implementation of a Retrieval Augmented Generation (RAG) system using Project Gutenberg texts, ChromaDB vector storage, and OpenAI's GPT models.

## 📋 Overview

This project implements a complete RAG pipeline with advanced features including:
- Multiple chunking strategies (character-based, sentence-based, paragraph-based)
- Vector database indexing using ChromaDB
- Semantic search with Sentence Transformers
- LLM-based response generation
- Multi-query retrieval for improved coverage
- Contextual compression for focused responses
- RAG Triad evaluation (Groundedness, Context Relevance, Answer Relevance)

## 🚀 Features

### Core Components
1. **Dataset Acquisition**: Automatic download from Project Gutenberg (8 diverse books)
2. **Text Preprocessing**: Clean extraction of main content and metadata
3. **Chunking Strategies**: 
   - Character-based (500, 1000, 2000 chars with overlap)
   - Sentence-based (5 sentences with overlap)
   - Paragraph-based (3 paragraphs with overlap)
4. **Vector Database**: ChromaDB with cosine similarity
5. **Embeddings**: Sentence Transformers (all-MiniLM-L6-v2)
6. **LLM Integration**: OpenAI GPT-3.5/GPT-4

### Advanced Features (Bonus)
- **Multi-Query Retriever**: Generates query variations for better retrieval
- **Contextual Compression**: Extracts only query-relevant information
- **Similarity Visualization**: Plots similarity scores between queries and documents

### Evaluation
- **RAG Triad Metrics**:
  - Groundedness: Is the answer supported by context?
  - Context Relevance: Is retrieved context relevant to the query?
  - Answer Relevance: Does the answer address the query?

## 📁 Project Structure

```
Assignment-6/
├── rag_assignment.ipynb          # Main notebook with complete implementation
├── requirements.txt               # Python dependencies
├── README.md                      # This file
├── .env.example                   # Environment variables template
├── data/                          # Generated data directory
│   ├── book_*.txt                # Downloaded books
│   ├── chunking_strategies_comparison.png
│   ├── similarity_scores.png
│   ├── rag_triad_evaluation_summary.png
│   └── prompts_and_responses.txt
└── chroma_db/                    # Vector database storage
```

## 🛠️ Setup Instructions

### 1. Install Dependencies

```bash
pip install -r requirements.txt
```

### 2. Set Up OpenAI API Key

Create a `.env` file in the project root:

```bash
OPENAI_API_KEY=your-api-key-here
```

Alternatively, you can set it as an environment variable:

```bash
# Windows PowerShell
$env:OPENAI_API_KEY="your-api-key-here"

# Linux/Mac
export OPENAI_API_KEY="your-api-key-here"
```

### 3. Run the Notebook

Open `rag_assignment.ipynb` in Jupyter:

```bash
jupyter notebook rag_assignment.ipynb
```

Or use VS Code with the Jupyter extension.

## 📊 Usage Examples

### Basic RAG Query

```python
# Initialize the system
vector_db = VectorDatabase()
vector_db.add_documents(all_chunks, chunk_metadata)

rag_pipeline = RAGPipeline(vector_db, use_openai=True)

# Query the system
result = rag_pipeline.query_rag(
    "What is the main theme of Pride and Prejudice?",
    n_results=5
)

print(result['answer'])
```

### Multi-Query Retrieval

```python
multi_query = MultiQueryRetriever(rag_pipeline)
results = multi_query.retrieve_with_multi_query(
    "What are the characteristics of the main character?",
    n_results_per_query=3
)
```

### Contextual Compression

```python
compressor = ContextualCompressor(rag_pipeline)
compressed = compressor.compress_context(
    query="What is the relationship between Elizabeth and Darcy?",
    documents=retrieved_docs
)
```

### Evaluation

```python
evaluator = RAGTriadEvaluator(rag_pipeline)
evaluation = evaluator.evaluate_full_triad(
    query="Your question here",
    answer="Generated answer",
    context="Retrieved context"
)

print(f"Groundedness: {evaluation['groundedness']['score']}/5")
print(f"Context Relevance: {evaluation['context_relevance']['score']}/5")
print(f"Answer Relevance: {evaluation['answer_relevance']['score']}/5")
```

## 📈 Results

The system has been tested on 10 diverse prompts covering:
- Theme analysis
- Character descriptions
- Plot summaries
- Social commentary
- Literary techniques

### Sample Results
- **Average Groundedness**: ~4.2/5
- **Average Context Relevance**: ~4.5/5
- **Average Answer Relevance**: ~4.3/5

See `data/prompts_and_responses.txt` for detailed results.

## 🔍 Dataset

The system uses 8 books from Project Gutenberg:
1. Pride and Prejudice (Jane Austen)
2. Frankenstein (Mary Shelley)
3. Alice's Adventures in Wonderland (Lewis Carroll)
4. The Adventures of Sherlock Holmes (Arthur Conan Doyle)
5. Moby Dick (Herman Melville)
6. A Tale of Two Cities (Charles Dickens)
7. The Yellow Wallpaper (Charlotte Perkins Gilman)
8. Emma (Jane Austen)

## 📝 Key Findings

### Strengths
- Fast and efficient semantic search
- Good context retrieval for specific queries
- Multi-query approach improves coverage
- Contextual compression reduces noise

### Weaknesses
- Limited by chunk size and overlap settings
- May miss information split across chunks
- Requires API access for full functionality
- Evaluation is subjective and LLM-dependent

### Future Improvements
- Hybrid search (semantic + keyword)
- Re-ranking stage for precision
- Hierarchical chunking
- Fine-tuned embedding models
- Automated evaluation metrics

## 🔧 Configuration Options

### Chunking Parameters
- `chunk_size`: 500, 1000, 2000 characters
- `overlap`: 100-300 characters
- `strategy`: character, sentence, paragraph

### Retrieval Parameters
- `n_results`: Number of chunks to retrieve (default: 5)
- `similarity_metric`: cosine (default)

### LLM Parameters
- `model`: gpt-3.5-turbo, gpt-4
- `temperature`: 0.3-0.7
- `max_tokens`: 300-500

## 📚 References

- [RAG Triad Introduction](https://medium.com/@rajib76.gcp/rag-triad-introduction-4e5ecba26741)
- [Project Gutenberg](https://www.gutenberg.org/)
- [ChromaDB Documentation](https://docs.trychroma.com/)
- [Sentence Transformers](https://www.sbert.net/)
- [OpenAI API](https://platform.openai.com/docs/api-reference)

## 📄 License

This project is for educational purposes as part of a course assignment.

## 👤 Author

Assignment 6 - RAG System Implementation
Date: March 18, 2026

## 🙏 Acknowledgments

- Project Gutenberg for providing free access to classic literature
- OpenAI for GPT models
- ChromaDB and Sentence Transformers communities
