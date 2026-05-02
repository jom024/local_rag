# Universal Multimodal RAG Pipeline Development Plan
## Local Implementation for M4 Mac (24GB RAM, Samsung 990 Pro)

**Last Updated:** May 2026  
**Target Environment:** macOS with Ollama, Python 3.11+  
**Hardware:** Apple M4 Chip, 24GB Unified Memory, Samsung 990 Pro SSD

---

## Executive Summary

This plan outlines a production-ready **Multimodal RAG (Retrieval-Augmented Generation)** system that transcends text-only retrieval. Your system will intelligently process and retrieve information from:
- **Text documents** (PDFs, markdown, plain text)
- **Structured data** (Excel tables, CSV files)
- **Visual content** (charts, diagrams, scanned images, photographs)

---

## Module Map: Modular Architecture for Streamlined Implementation

This project is structured as **independent, swappable modules** with clear interfaces. Each module can be developed, tested, and replaced independently.

```
rag_project/
├── config.yaml                          # Single source of truth
│
├── core/                                # Core RAG logic (backend)
│   ├── __init__.py
│   ├── parsers.py                       # Module: Document parsing abstraction
│   ├── embeddings.py                    # Module: Embedding interface
│   ├── vector_store.py                  # Module: Vector DB abstraction
│   ├── ingestion.py                     # Module: Unified ingestion pipeline
│   ├── retrieval.py                     # Module: Retrieval + ranking
│   └── generation.py                    # Module: LLM generation
│
├── ui/                                  # UI layer (frontend)
│   ├── __init__.py
│   ├── streamlit_app.py                 # Streamlit entry point
│   ├── pages/                           # Streamlit multipage
│   │   ├── 01_query.py
│   │   ├── 02_ingest.py
│   │   ├── 03_inspect.py
│   │   └── 04_settings.py
│   └── components.py                    # Reusable UI widgets
│
├── cli/                                 # CLI interface (alternative to Streamlit)
│   ├── __init__.py
│   ├── cli.py                           # Click-based CLI
│   └── commands/                        # Command modules
│       ├── ingest.py
│       ├── query.py
│       └── inspect.py
│
├── api/                                 # REST API (Phase 4)
│   ├── __init__.py
│   └── fastapi_app.py
│
├── utils/                               # Utilities
│   ├── __init__.py
│   ├── config.py                        # Config loader
│   ├── logging.py                       # Structured logging
│   ├── health.py                        # System health checks
│   └── cache.py                         # Caching utilities
│
├── tests/                               # Unit tests (per module)
│   ├── test_parsers.py
│   ├── test_embeddings.py
│   ├── test_ingestion.py
│   └── test_retrieval.py
│
├── requirements.txt
└── README.md
```

### Module Interface Contracts

Each module defines clear inputs/outputs and can be tested independently:

```
┌──────────────┐
│ parsers.py   │  Parse(document_path) → {'text': [], 'tables': [], 'images': []}
└──────┬───────┘
       │
       ▼
┌──────────────────┐
│ ingestion.py     │  Ingest(elements) → [Vector(type, content, metadata)]
└──────┬───────────┘
       │
       ▼
┌──────────────────┐
│ embeddings.py    │  Embed(text) → [float; 2048]
└──────┬───────────┘
       │
       ▼
┌──────────────────┐
│ vector_store.py  │  Store(vectors) → None; Retrieve(query_vec) → [Hit]
└──────┬───────────┘
       │
       ▼
┌──────────────────┐
│ retrieval.py     │  Retrieve(query_str) → [Result(content, type, score)]
└──────┬───────────┘
       │
       ▼
┌──────────────────┐
│ generation.py    │  Generate(query, context) → Answer(text, sources, confidence)
└──────────────────┘
```

### Why Modular?

| Benefit | Example |
|---------|---------|
| **Testability** | Test `embeddings.py` without ChromaDB running |
| **Replaceability** | Swap ChromaDB for Qdrant by changing `vector_store.py` only |
| **Parallelization** | Develop UI and ingestion pipeline simultaneously |
| **Debugging** | Test each module via CLI before Streamlit integration |
| **Reusability** | Use `core/` modules for CLI, Streamlit, and REST API without duplication |
| **Scaling** | Extract a module to a separate service (e.g., embedding server) |

---

## Table of Contents & Development Timeline

This document provides a **complete incremental development roadmap** divided into 5 phases over 4 weeks:

| Phase | Timeline | Focus | Deliverable | UI |
|-------|----------|-------|-------------|-----|
| **Phase 1** | Week 1 | Core RAG | Text-only retrieval + generation | CLI |
| **Phase 2** | Week 2 | Multimodal | Tables + images + text | CLI |
| **Phase 3** | Week 3 | Web Interface | User-friendly document & query management | **Streamlit** ✨ |
| **Phase 4** | Week 4 | Production | Reranking, caching, API, streaming | Streamlit + REST |
| **Phase 5+** | Future | Optional | Advanced features (fine-tuning, graphs, etc.) | — |

**Key: Each phase produces a working system you can use/demo immediately.**

---

## How to Use This Document

1. **For Phase 1-2 (Week 1-2):** Jump to Part 12.1 and 12.2. Use CLI examples.
2. **For Phase 3 (Week 3):** Follow Part 13 for complete Streamlit setup.
3. **For Phase 4 (Week 4+):** Combine Part 12.4 with Phase 3's Streamlit foundation.
4. **For Reference:** Use earlier parts (1-11) for architecture, config, troubleshooting.

---

## Part 1: Architecture Overview

### 1.1 Pipeline Workflow

```
┌─────────────────────────────────────────────────────────────┐
│                    INPUT DOCUMENTS                          │
│         (PDF, Excel, Images, Text, Markdown)               │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│              UNIVERSAL PARSING LAYER                        │
│    Unstructured.io or LlamaParse                           │
│    ├─ Extract text, tables, images, titles                │
│    └─ Convert to standardized format (Markdown/JSON)      │
└────────────────────────┬────────────────────────────────────┘
                         │
                ┌────────┴──────────┬──────────┐
                │                   │          │
                ▼                   ▼          ▼
        ┌───────────────┐  ┌──────────────┐  ┌──────────────┐
        │    TEXT       │  │   TABLES     │  │  IMAGES      │
        │  CHUNKS       │  │  → Summary   │  │ → Llama3.2   │
        │               │  │    via LLM   │  │   Vision     │
        └───────┬───────┘  └──────┬───────┘  │   Descrip    │
                │                  │         │   tion       │
                │                  │         └──────┬───────┘
                └──────────────────┼────────────────┘
                                   │
                                   ▼
                ┌─────────────────────────────────┐
                │  MULTI-VECTOR REPRESENTATION    │
                │  - Text summaries               │
                │  - Table summaries              │
                │  - Image descriptions           │
                │  - Original source data (raw)   │
                └────────────┬────────────────────┘
                             │
                             ▼
        ┌────────────────────────────────────────┐
        │   EMBEDDING GENERATION                 │
        │   qwen3-vl-embed-2b:q8                │
        │   (Cross-modal: text + images)         │
        └────────────┬───────────────────────────┘
                     │
                     ▼
        ┌────────────────────────────────────────┐
        │   VECTOR DATABASE STORAGE              │
        │   ChromaDB / Qdrant                    │
        │   (Samsung 990 Pro SSD)                │
        │   - Embeddings indexed                 │
        │   - Metadata & source data linked      │
        └────────────┬───────────────────────────┘
                     │
        ┌────────────┴──────────────┐
        │                           │
        ▼                           ▼
    ┌──────────────┐          ┌──────────────┐
    │ RETRIEVAL    │          │  RE-RANKING  │
    │ Query        │          │  (Optional)  │
    │ Embedding    │          │              │
    │ + Search     │          └──────────────┘
    └──────┬───────┘                │
           │                        │
           └────────────┬───────────┘
                        │
                        ▼
        ┌────────────────────────────────────────┐
        │   GENERATION                           │
        │   qwen3:14b or mistral-nemo           │
        │   + Retrieved context + source data    │
        └────────────┬───────────────────────────┘
                     │
                     ▼
        ┌────────────────────────────────────────┐
        │   FINAL ANSWER + CITATIONS             │
        │   (with table/image references)        │
        └────────────────────────────────────────┘
```

### 1.2 Component Stack

| Component | Tool/Model | Purpose | Hardware |
|-----------|-----------|---------|----------|
| **Parsing** | Unstructured.io / LlamaParse | Extract & structure documents | CPU |
| **Vision Processing** | llama3.2-vision:11b | Generate descriptions for images/charts | GPU (8-10GB) |
| **Primary LLM** | qwen3:14b or mistral-nemo:latest | Inference & synthesis | GPU (14GB max) |
| **Embedding Model** | batiai/qwen3-vl-embed-2b:q8 | Cross-modal embeddings | GPU (2-3GB) |
| **Vector Database** | ChromaDB or Qdrant | Persistent storage | SSD (990 Pro) |
| **Orchestration** | Python + LangChain/RAG framework | Pipeline coordination | CPU |

---

## Part 2: Hardware Specifications & Optimization

### 2.1 Memory Allocation Strategy

**Total Available:** 24GB unified memory (M4)

```
├─ Embedding Model (qwen3-vl-embed-2b:q8): 2-3 GB
├─ Primary LLM (qwen3:14b):                 10-12 GB
├─ Vision Model (llama3.2-vision:11b):      8-10 GB (loaded on demand)
├─ Vector DB (ChromaDB/Qdrant):             1-2 GB (query cache)
├─ Python process overhead:                 1-2 GB
└─ OS/Buffer:                               1-2 GB
                                            ─────────
                                            ~25-30 GB
```

**Key Point:** You'll need to manage model loading carefully. Use model unloading between inference steps or run separate Ollama instances.

### 2.2 Storage Architecture

**Samsung 990 Pro Configuration:**

```
990_Pro_Mount/
├── vector_db/
│   ├── chroma/              # Vector embeddings (~500MB - 2GB for 100k docs)
│   ├── qdrant/              # Alternative vector DB
│   └── metadata.jsonl       # Document metadata index
├── model_cache/
│   ├── embedding_model/
│   ├── primary_llm/
│   └── vision_model/
├── document_store/
│   ├── raw_documents/       # Original PDFs, images
│   ├── parsed_elements/     # Extracted text, tables, images
│   └── descriptions/        # LLM-generated descriptions
└── logs/
    ├── ingestion_logs/
    └── retrieval_logs/
```

**Storage Estimates:**
- Vector DB (100k documents): 500MB - 2GB
- Cached models: 25-30GB
- Raw documents + parsed: 5-50GB (depends on document volume)
- **Recommended minimum free space:** 100GB on 990 Pro

### 2.3 M4 GPU Optimization

**Memory Management Settings:**

```python
# ~/.ollama/ollama.sh or environment variables

# Limit GPU memory to prevent swapping
export OLLAMA_GPU_LAYERS=40          # Balance CPU/GPU
export OLLAMA_NUM_PARALLEL=1         # One model at a time
export OLLAMA_KEEP_ALIVE=5m          # Unload models after 5 min

# Enable Metal acceleration (native M4 support)
# Ollama automatically detects and uses Metal on macOS
```

---

## Part 3: Model Selection & Justification

### 3.1 Embedding Model: `batiai/qwen3-vl-embed-2b:q8`

**Why This Model?**

- **Cross-modal capability:** Creates embeddings in a shared vector space for text AND images
- **Efficiency:** 2B parameters fit easily in 2-3GB VRAM
- **2026 Benchmark:** Ranked #1 for multimodal retrieval tasks
- **Quantization:** q8 reduces memory footprint while maintaining quality
- **Inference speed:** ~50-100ms per embedding on M4

**Alternatives if unavailable:**

- `nomic-embed-text:latest` (text-only, but excellent quality)
- `all-minilm-l6-v2` (lightweight, fast)
- Proprietary: OpenAI's text-embedding-3-small (remote)

**Usage Pattern:**

```python
# Load once, keep resident for retrieval
from langchain.embeddings import OllamaEmbeddings

embeddings = OllamaEmbeddings(
    model="batiai/qwen3-vl-embed-2b:q8",
    base_url="http://localhost:11434"
)
```

### 3.2 Primary LLM: `qwen3:14b` or `mistral-nemo:latest`

**Qwen3:14b**
- Fast reasoning, multilingual support
- Fits comfortably in 12GB
- Good at structured data synthesis
- **Recommended for table/data-heavy workflows**

**Mistral-Nemo**
- Better instruction following
- Faster inference
- Smaller quantized version available
- **Recommended for general-purpose RAG**

**Trade-off Matrix:**

| Model | Size | Speed | Quality | Memory |
|-------|------|-------|---------|--------|
| qwen3:14b | 14B | Medium | ⭐⭐⭐⭐ | 12GB |
| mistral-nemo:latest | 12B | Fast ⚡ | ⭐⭐⭐⭐ | 11GB |
| llama2:13b-chat | 13B | Medium | ⭐⭐⭐ | 11GB |
| neural-chat:7b | 7B | Very Fast | ⭐⭐⭐ | 6GB |

**Recommendation:** Start with `mistral-nemo:latest` for speed, switch to `qwen3:14b` for better table synthesis.

### 3.3 Vision Model: `llama3.2-vision:11b`

**Purpose:** Generate detailed descriptions of charts, diagrams, and complex images during ingestion.

**Usage Pattern:**

```python
# Load during ingestion, unload after processing
from ollama import Client

client = Client(host="http://localhost:11434")

# Process image
image_base64 = base64.b64encode(open("chart.png", "rb").read()).decode()
response = client.generate(
    model="llama3.2-vision:11b",
    prompt="Describe this chart in detail for a text search engine:",
    images=[image_base64],
    stream=False
)
description = response['response']
```

**Output Example:**
> "This is a bar chart showing quarterly revenue trends from 2023-2025. Q1-Q4 data displays growth from $2M (Q1 2023) to $8.5M (Q4 2025). The chart uses blue bars for 2023, red for 2024, and green for 2025. A dotted trend line shows consistent 30% YoY growth."

---

## Part 4: Modular Ingestion Strategy

### 4.1 Parser Module Interface

```python
# core/parsers.py
from abc import ABC, abstractmethod
from dataclasses import dataclass
from typing import List, Dict, Any
from pathlib import Path

@dataclass
class ParsedElement:
    """Standardized output from any parser."""
    type: str  # 'text' | 'table' | 'image'
    content: str  # Raw text or path to image
    metadata: Dict[str, Any]  # Source, page number, etc.

class DocumentParser(ABC):
    """Abstract base class for document parsers."""
    
    @abstractmethod
    def can_parse(self, file_path: Path) -> bool:
        """Check if this parser can handle the file."""
        pass
    
    @abstractmethod
    def parse(self, file_path: Path) -> List[ParsedElement]:
        """Parse document and return standardized elements."""
        pass

class PDFParser(DocumentParser):
    """Parse PDFs using Unstructured.io."""
    
    def can_parse(self, file_path: Path) -> bool:
        return file_path.suffix.lower() == '.pdf'
    
    def parse(self, file_path: Path) -> List[ParsedElement]:
        from unstructured.partition.pdf import partition_pdf
        
        elements = []
        partitions = partition_pdf(
            str(file_path),
            strategy="hi_res",
            extract_images_in_pdf=True,
            infer_table_structure=True
        )
        
        for partition in partitions:
            elem_type = self._classify_element(partition)
            element = ParsedElement(
                type=elem_type,
                content=partition.text,
                metadata={
                    'source': str(file_path),
                    'element_id': partition.element_id if hasattr(partition, 'element_id') else None
                }
            )
            elements.append(element)
        
        return elements
    
    @staticmethod
    def _classify_element(partition) -> str:
        class_name = str(type(partition).__name__)
        if 'Table' in class_name:
            return 'table'
        elif 'Image' in class_name:
            return 'image'
        else:
            return 'text'

class ExcelParser(DocumentParser):
    """Parse Excel/CSV files."""
    
    def can_parse(self, file_path: Path) -> bool:
        return file_path.suffix.lower() in ['.xlsx', '.xls', '.csv']
    
    def parse(self, file_path: Path) -> List[ParsedElement]:
        from unstructured.partition.xlsx import partition_xlsx
        from unstructured.partition.csv import partition_csv
        
        if file_path.suffix.lower() == '.csv':
            partitions = partition_csv(str(file_path), infer_table_structure=True)
        else:
            partitions = partition_xlsx(str(file_path), infer_table_structure=True)
        
        elements = []
        for partition in partitions:
            element = ParsedElement(
                type='table',
                content=partition.text,
                metadata={'source': str(file_path)}
            )
            elements.append(element)
        
        return elements

class MarkdownParser(DocumentParser):
    """Parse Markdown files."""
    
    def can_parse(self, file_path: Path) -> bool:
        return file_path.suffix.lower() in ['.md', '.txt']
    
    def parse(self, file_path: Path) -> List[ParsedElement]:
        text = file_path.read_text(encoding='utf-8')
        
        # Simple split by headers or paragraphs
        elements = []
        for chunk in text.split('\n\n'):
            if chunk.strip():
                element = ParsedElement(
                    type='text',
                    content=chunk.strip(),
                    metadata={'source': str(file_path)}
                )
                elements.append(element)
        
        return elements

class ImageParser(DocumentParser):
    """Parse standalone images."""
    
    def can_parse(self, file_path: Path) -> bool:
        return file_path.suffix.lower() in ['.png', '.jpg', '.jpeg', '.gif']
    
    def parse(self, file_path: Path) -> List[ParsedElement]:
        element = ParsedElement(
            type='image',
            content=str(file_path),  # Store path, not image data
            metadata={'source': str(file_path)}
        )
        return [element]

class DocumentParsingFactory:
    """Factory for parser selection."""
    
    def __init__(self):
        self.parsers = [
            PDFParser(),
            ExcelParser(),
            ImageParser(),
            MarkdownParser()
        ]
    
    def parse(self, file_path: Path) -> List[ParsedElement]:
        """Find and use appropriate parser."""
        for parser in self.parsers:
            if parser.can_parse(file_path):
                return parser.parse(file_path)
        
        raise ValueError(f"No parser available for {file_path}")
```

**Usage:**
```python
factory = DocumentParsingFactory()
elements = factory.parse(Path("document.pdf"))
# elements = [ParsedElement(...), ParsedElement(...), ...]
```

### 4.2 Element Processor Module Interface

```python
# core/element_processors.py
from abc import ABC, abstractmethod
from typing import Dict, Any

@dataclass
class ProcessedVector:
    """Output after processing an element."""
    type: str  # 'text' | 'table' | 'image'
    embedding_text: str  # What gets embedded
    original_data: str  # What gets displayed
    metadata: Dict[str, Any]

class ElementProcessor(ABC):
    """Abstract processor for different element types."""
    
    @abstractmethod
    def process(self, element: ParsedElement, llm_client) -> ProcessedVector:
        """Convert parsed element to embeddable vector."""
        pass

class TextProcessor(ElementProcessor):
    """Process text: chunking."""
    
    def __init__(self, chunk_size: int = 500, overlap: int = 100):
        self.chunk_size = chunk_size
        self.overlap = overlap
    
    def process(self, element: ParsedElement, llm_client) -> List[ProcessedVector]:
        from langchain.text_splitter import RecursiveCharacterTextSplitter
        
        splitter = RecursiveCharacterTextSplitter(
            separators=["\n\n", "\n", ". ", " ", ""],
            chunk_size=self.chunk_size,
            chunk_overlap=self.overlap
        )
        
        chunks = splitter.split_text(element.content)
        
        processed = []
        for i, chunk in enumerate(chunks):
            vector = ProcessedVector(
                type='text',
                embedding_text=chunk,
                original_data=chunk,
                metadata={
                    **element.metadata,
                    'chunk_index': i,
                    'total_chunks': len(chunks)
                }
            )
            processed.append(vector)
        
        return processed

class TableProcessor(ElementProcessor):
    """Process tables: summarization."""
    
    def process(self, element: ParsedElement, llm_client) -> ProcessedVector:
        prompt = f"""
        Summarize this table for search indexing. Include:
        - What the table shows (title/purpose)
        - Key columns and their meanings
        - Notable data points or trends
        - Any patterns or anomalies
        
        Table:
        {element.content}
        
        Summary:
        """
        
        response = llm_client.generate(
            model="qwen3:14b",
            prompt=prompt,
            stream=False
        )
        
        vector = ProcessedVector(
            type='table',
            embedding_text=response['response'],  # Embed summary
            original_data=element.content,  # Store original table
            metadata={**element.metadata, 'summary': response['response']}
        )
        return vector

class ImageProcessor(ElementProcessor):
    """Process images: vision description."""
    
    def process(self, element: ParsedElement, llm_client) -> ProcessedVector:
        import base64
        
        image_path = element.content
        with open(image_path, 'rb') as f:
            image_base64 = base64.b64encode(f.read()).decode()
        
        prompt = """
        Analyze this image/chart thoroughly. Provide:
        1. Type (bar chart, line graph, photograph, diagram, etc.)
        2. Title and main subject
        3. Key data points (if applicable)
        4. Colors and visual elements
        5. Any text visible in the image
        6. Overall purpose and what insights it conveys
        
        Be detailed and specific so this description can be searched by text.
        """
        
        response = llm_client.generate(
            model="llama3.2-vision:11b",
            prompt=prompt,
            images=[image_base64],
            stream=False
        )
        
        vector = ProcessedVector(
            type='image',
            embedding_text=response['response'],  # Embed description
            original_data=image_path,  # Store path
            metadata={**element.metadata, 'description': response['response']}
        )
        return vector

class ElementProcessorFactory:
    """Factory for processor selection."""
    
    def __init__(self, config: Dict):
        self.config = config
        self.processors = {
            'text': TextProcessor(
                chunk_size=config['INGESTION']['chunk_size'],
                overlap=config['INGESTION']['chunk_overlap']
            ),
            'table': TableProcessor() if config['INGESTION']['summarize_tables'] else None,
            'image': ImageProcessor() if config['INGESTION']['describe_images'] else None
        }
    
    def process(self, element: ParsedElement, llm_client) -> List[ProcessedVector]:
        """Process element based on type."""
        processor = self.processors.get(element.type)
        
        if processor is None:
            # Fallback: treat as text
            return self.processors['text'].process(element, llm_client)
        
        result = processor.process(element, llm_client)
        return result if isinstance(result, list) else [result]
```

**Usage:**
```python
factory = ElementProcessorFactory(config)
processed_vectors = factory.process(parsed_element, llm_client)
# processed_vectors = [ProcessedVector(...), ...]
```

### 4.3 Unified Ingestion Module

```python
# core/ingestion.py
from typing import List
from pathlib import Path
from datetime import datetime
import json

class UniversalRAGIngester:
    """Unified ingestion pipeline using modular components."""
    
    def __init__(self, config: Dict, vector_store, llm_client):
        self.config = config
        self.vector_store = vector_store
        self.llm_client = llm_client
        
        # Initialize modular components
        self.parser_factory = DocumentParsingFactory()
        self.processor_factory = ElementProcessorFactory(config)
        
        self.ingestion_log = []
    
    def ingest_document(self, file_path: Path) -> List[Dict]:
        """
        Full ingestion pipeline for a single document.
        
        Pipeline:
        1. Parse (document → elements)
        2. Process (elements → vectors)
        3. Embed (vectors → embeddings)
        4. Store (embeddings → vector DB)
        """
        file_path = Path(file_path)
        print(f"📄 Processing {file_path.name}...")
        
        try:
            # Step 1: Parse
            parsed_elements = self.parser_factory.parse(file_path)
            print(f"  ├─ Parsed: {len(parsed_elements)} elements")
            
            # Step 2: Process (summarize/describe)
            processed_vectors = []
            for element in parsed_elements:
                results = self.processor_factory.process(element, self.llm_client)
                processed_vectors.extend(results)
            
            print(f"  ├─ Processed: {len(processed_vectors)} vectors")
            
            # Step 3: Embed
            embeddings = []
            for vector in processed_vectors:
                emb = self._embed(vector.embedding_text)
                embeddings.append(emb)
            
            # Step 4: Store
            ids = [f"{file_path.stem}_{i}" for i in range(len(processed_vectors))]
            self._store_vectors(processed_vectors, embeddings, ids)
            
            print(f"  ✅ Ingested: {len(processed_vectors)} vectors")
            
            # Log
            self.ingestion_log.append({
                'document': str(file_path),
                'timestamp': datetime.now().isoformat(),
                'vectors_created': len(processed_vectors),
                'breakdown': {
                    'text': sum(1 for v in processed_vectors if v.type == 'text'),
                    'tables': sum(1 for v in processed_vectors if v.type == 'table'),
                    'images': sum(1 for v in processed_vectors if v.type == 'image')
                }
            })
            
            return processed_vectors
        
        except Exception as e:
            print(f"  ❌ Error: {e}")
            self.ingestion_log.append({
                'document': str(file_path),
                'timestamp': datetime.now().isoformat(),
                'error': str(e)
            })
            raise
    
    def ingest_directory(self, directory: Path):
        """Batch ingest all supported files."""
        directory = Path(directory)
        
        # Find all supported files
        supported_patterns = ['*.pdf', '*.xlsx', '*.csv', '*.md', '*.txt', 
                            '*.png', '*.jpg', '*.jpeg']
        files = []
        for pattern in supported_patterns:
            files.extend(directory.glob(f"**/{pattern}"))
        
        print(f"📚 Found {len(files)} documents")
        
        for file in files:
            try:
                self.ingest_document(file)
            except Exception as e:
                print(f"⚠️ Skipped {file}: {e}")
    
    def _embed(self, text: str):
        """Embed text (to be called by vector_store module)."""
        # Delegated to embeddings module
        from core.embeddings import EmbeddingModel
        embedder = EmbeddingModel(self.config)
        return embedder.embed(text)
    
    def _store_vectors(self, processed_vectors: List[ProcessedVector], 
                       embeddings: List, ids: List[str]):
        """Store vectors (to be called by vector_store module)."""
        # Delegated to vector_store module
        self.vector_store.add_vectors(processed_vectors, embeddings, ids)
```

**Usage:**
```python
ingester = UniversalRAGIngester(config, vector_store, llm_client)
ingester.ingest_document(Path("report.pdf"))
ingester.ingest_directory(Path("/data/documents"))
```

### 4.4 Benefits of Modular Approach

**Example: Testing TextProcessor independently**
```python
# tests/test_processors.py
def test_text_processor():
    processor = TextProcessor(chunk_size=500, overlap=100)
    element = ParsedElement(
        type='text',
        content="Long text here...",
        metadata={}
    )
    result = processor.process(element, llm_client=None)
    
    assert len(result) > 0
    assert result[0].type == 'text'
    assert len(result[0].embedding_text) > 0
    print("✅ TextProcessor works")
```

**Example: Swapping a parser**
```python
# To switch from Unstructured.io to LlamaParse:
class LlamaParseParser(DocumentParser):
    # Implement interface...
    pass

# Just add to factory:
factory = DocumentParsingFactory()
factory.parsers.append(LlamaParseParser())
```

**Example: Disabling image processing**
```python
# In config.yaml:
INGESTION:
  describe_images: false

# ImageProcessor returns None, factory skips it automatically
```

---

## Part 5: Modular Vector Store Interface

### 5.1 Vector Store Abstraction

```python
# core/vector_store.py
from abc import ABC, abstractmethod
from typing import List, Dict, Any, Optional
from dataclasses import dataclass

@dataclass
class VectorSearchResult:
    """Standardized search result."""
    document_id: str
    content: str
    metadata: Dict[str, Any]
    similarity_score: float

class VectorStore(ABC):
    """Abstract interface for vector databases."""
    
    @abstractmethod
    def add_vectors(self, vectors: List, embeddings: List[List[float]], 
                    ids: List[str], metadatas: List[Dict]):
        """Store vectors with embeddings and metadata."""
        pass
    
    @abstractmethod
    def search(self, query_embedding: List[float], 
               n_results: int = 5) -> List[VectorSearchResult]:
        """Retrieve top N results by similarity."""
        pass
    
    @abstractmethod
    def search_with_filter(self, query_embedding: List[float],
                           filter_dict: Dict, 
                           n_results: int = 5) -> List[VectorSearchResult]:
        """Retrieve with metadata filtering."""
        pass
    
    @abstractmethod
    def get_count(self) -> int:
        """Total vectors stored."""
        pass
    
    @abstractmethod
    def delete(self, ids: List[str]):
        """Delete vectors by ID."""
        pass

class ChromaDBStore(VectorStore):
    """ChromaDB implementation."""
    
    def __init__(self, storage_path: str):
        import chromadb
        
        self.client = chromadb.PersistentClient(path=storage_path)
        self.collection = self.client.get_or_create_collection(
            name="universal_rag",
            metadata={"hnsw:space": "cosine"},
            get_or_create=True
        )
    
    def add_vectors(self, vectors: List, embeddings: List[List[float]], 
                    ids: List[str], metadatas: List[Dict]):
        """Add vectors to ChromaDB."""
        documents = [v.embedding_text for v in vectors]
        
        self.collection.add(
            documents=documents,
            embeddings=embeddings,
            metadatas=metadatas,
            ids=ids
        )
    
    def search(self, query_embedding: List[float], 
               n_results: int = 5) -> List[VectorSearchResult]:
        """Search by embedding."""
        results = self.collection.query(
            query_embeddings=[query_embedding],
            n_results=n_results,
            include=['documents', 'metadatas', 'distances']
        )
        
        search_results = []
        for doc, meta, distance in zip(
            results['documents'][0],
            results['metadatas'][0],
            results['distances'][0]
        ):
            search_results.append(VectorSearchResult(
                document_id=meta.get('chunk_id'),
                content=doc,
                metadata=meta,
                similarity_score=1 - distance  # Convert distance to similarity
            ))
        
        return search_results
    
    def search_with_filter(self, query_embedding: List[float],
                           filter_dict: Dict, 
                           n_results: int = 5) -> List[VectorSearchResult]:
        """Search with metadata filtering."""
        results = self.collection.query(
            query_embeddings=[query_embedding],
            where=filter_dict,
            n_results=n_results,
            include=['documents', 'metadatas', 'distances']
        )
        
        search_results = []
        for doc, meta, distance in zip(
            results['documents'][0],
            results['metadatas'][0],
            results['distances'][0]
        ):
            search_results.append(VectorSearchResult(
                document_id=meta.get('chunk_id'),
                content=doc,
                metadata=meta,
                similarity_score=1 - distance
            ))
        
        return search_results
    
    def get_count(self) -> int:
        return self.collection.count()
    
    def delete(self, ids: List[str]):
        self.collection.delete(ids=ids)

class QdrantStore(VectorStore):
    """Qdrant implementation (for scalability)."""
    
    def __init__(self, storage_path: str):
        from qdrant_client import QdrantClient
        from qdrant_client.models import Distance, VectorParams
        
        self.client = QdrantClient(path=storage_path)
        
        try:
            self.client.create_collection(
                collection_name="universal_rag",
                vectors_config=VectorParams(size=2048, distance=Distance.COSINE)
            )
        except:
            pass  # Collection may exist
    
    def add_vectors(self, vectors: List, embeddings: List[List[float]], 
                    ids: List[str], metadatas: List[Dict]):
        """Add vectors to Qdrant."""
        from qdrant_client.models import PointStruct
        
        points = [
            PointStruct(
                id=i,
                vector=emb,
                payload={
                    'text': v.embedding_text,
                    'original': v.original_data,
                    'type': v.type,
                    **meta
                }
            )
            for i, (v, emb, meta) in enumerate(zip(vectors, embeddings, metadatas))
        ]
        
        self.client.upsert(collection_name="universal_rag", points=points)
    
    def search(self, query_embedding: List[float], 
               n_results: int = 5) -> List[VectorSearchResult]:
        """Search by embedding."""
        from qdrant_client.models import PointIdsList
        
        results = self.client.search(
            collection_name="universal_rag",
            query_vector=query_embedding,
            limit=n_results
        )
        
        search_results = []
        for result in results:
            search_results.append(VectorSearchResult(
                document_id=str(result.id),
                content=result.payload.get('text', ''),
                metadata=result.payload,
                similarity_score=result.score
            ))
        
        return search_results
    
    def search_with_filter(self, query_embedding: List[float],
                           filter_dict: Dict, 
                           n_results: int = 5) -> List[VectorSearchResult]:
        """Search with filtering."""
        from qdrant_client.models import Filter, FieldCondition, MatchValue
        
        # Convert filter_dict to Qdrant Filter format
        # Implementation depends on filter_dict structure
        
        results = self.client.search(
            collection_name="universal_rag",
            query_vector=query_embedding,
            limit=n_results
            # filter=qdrant_filter  # Add filter if needed
        )
        
        return [VectorSearchResult(
            document_id=str(r.id),
            content=r.payload.get('text', ''),
            metadata=r.payload,
            similarity_score=r.score
        ) for r in results]
    
    def get_count(self) -> int:
        info = self.client.get_collection("universal_rag")
        return info.points_count
    
    def delete(self, ids: List[str]):
        self.client.delete(
            collection_name="universal_rag",
            points_selector=ids
        )

class VectorStoreFactory:
    """Factory for creating vector stores."""
    
    @staticmethod
    def create(provider: str, path: str) -> VectorStore:
        if provider.lower() == 'chromadb':
            return ChromaDBStore(path)
        elif provider.lower() == 'qdrant':
            return QdrantStore(path)
        else:
            raise ValueError(f"Unknown provider: {provider}")
```

**Usage:**
```python
# Easy swap between implementations
vector_store = VectorStoreFactory.create('chromadb', '/Volumes/990Pro/vector_db/chroma')
# or
vector_store = VectorStoreFactory.create('qdrant', '/Volumes/990Pro/vector_db/qdrant')

# Use same interface for both
results = vector_store.search(query_embedding, n_results=5)
```

### 5.2 ChromaDB Persistent Configuration

For your 990 Pro:

```python
# config.yaml
STORAGE:
  ssd_mount: "/Volumes/990Pro"
  vector_db_path: "/Volumes/990Pro/vector_db/chroma"

# Initialize
vector_store = VectorStoreFactory.create(
    config['VECTOR_DB']['provider'],
    config['STORAGE']['vector_db_path']
)
```

---

## Part 6: Modular Retrieval & Generation

### 6.1 Embedding Module Interface

```python
# core/embeddings.py
from abc import ABC, abstractmethod
from typing import List, Union

class EmbeddingModel(ABC):
    """Abstract interface for embedding models."""
    
    @abstractmethod
    def embed_text(self, text: str) -> List[float]:
        """Embed single text string."""
        pass
    
    @abstractmethod
    def embed_documents(self, texts: List[str]) -> List[List[float]]:
        """Embed multiple texts."""
        pass
    
    @abstractmethod
    def get_dimension(self) -> int:
        """Embedding vector dimension."""
        pass

class OllamaEmbedding(EmbeddingModel):
    """Ollama-based embeddings."""
    
    def __init__(self, model: str, base_url: str = "http://localhost:11434"):
        from langchain.embeddings import OllamaEmbeddings
        
        self.model = model
        self.embeddings = OllamaEmbeddings(
            model=model,
            base_url=base_url
        )
        self.dimension = 2048  # For qwen3-vl-embed-2b
    
    def embed_text(self, text: str) -> List[float]:
        return self.embeddings.embed_query(text)
    
    def embed_documents(self, texts: List[str]) -> List[List[float]]:
        return self.embeddings.embed_documents(texts)
    
    def get_dimension(self) -> int:
        return self.dimension

class EmbeddingFactory:
    """Factory for creating embedding models."""
    
    @staticmethod
    def create(model_name: str, config: Dict) -> EmbeddingModel:
        if 'ollama' in model_name.lower():
            return OllamaEmbedding(
                model=model_name,
                base_url=config['MODELS']['embedding']['ollama_url']
            )
        else:
            raise ValueError(f"Unknown embedding model: {model_name}")
```

**Usage:**
```python
embedder = EmbeddingFactory.create("batiai/qwen3-vl-embed-2b:q8", config)
embedding = embedder.embed_text("What is the revenue?")
```

### 6.2 Retrieval Module (Unified Interface)

```python
# core/retrieval.py
from typing import List, Dict
from dataclasses import dataclass

@dataclass
class RetrievedContext:
    """Retrieved result with metadata."""
    rank: int
    content: str
    element_type: str  # 'text' | 'table' | 'image'
    source: str
    chunk_id: str
    similarity_score: float
    original_data: Optional[str] = None  # For tables

class Retriever:
    """Unified retrieval interface."""
    
    def __init__(self, vector_store, embedding_model):
        self.vector_store = vector_store
        self.embedding_model = embedding_model
    
    def retrieve(self, query: str, top_k: int = 5, 
                 source_filter: Optional[str] = None) -> List[RetrievedContext]:
        """
        Retrieve relevant chunks from all modalities.
        
        Args:
            query: User question
            top_k: Number of results
            source_filter: Optional document source to filter by
        
        Returns:
            List of RetrievedContext
        """
        # Embed query
        query_embedding = self.embedding_model.embed_text(query)
        
        # Search vector store
        if source_filter:
            filter_dict = {"source": {"$eq": source_filter}}
            results = self.vector_store.search_with_filter(
                query_embedding, filter_dict, n_results=top_k
            )
        else:
            results = self.vector_store.search(query_embedding, n_results=top_k)
        
        # Format results
        retrieved = []
        for i, result in enumerate(results):
            context = RetrievedContext(
                rank=i + 1,
                content=result.content,
                element_type=result.metadata.get('type', 'text'),
                source=result.metadata.get('source'),
                chunk_id=result.document_id,
                similarity_score=result.similarity_score,
                original_data=result.metadata.get('original_data')
            )
            retrieved.append(context)
        
        return retrieved
    
    def retrieve_with_reranking(self, query: str, top_k: int = 10,
                               rerank_top_n: int = 5, 
                               llm_client=None) -> List[RetrievedContext]:
        """
        Retrieve and rerank using LLM for better relevance.
        """
        # Initial retrieval with larger k
        candidates = self.retrieve(query, top_k=top_k)
        
        if not llm_client or rerank_top_n >= len(candidates):
            return candidates[:rerank_top_n]
        
        # Rerank using LLM
        rerank_prompt = f"""
        Query: {query}
        
        Rank these snippets by relevance (1=most relevant):
        """
        
        for cand in candidates:
            preview = cand.content[:150] + "..." if len(cand.content) > 150 else cand.content
            rerank_prompt += f"\n[{cand.chunk_id}] {preview}"
        
        response = llm_client.generate(
            model="mistral-nemo:latest",
            prompt=rerank_prompt,
            stream=False
        )
        
        # Parse response and reorder (simplified)
        # In production, parse LLM output to extract ranking
        
        return candidates[:rerank_top_n]
```

**Usage:**
```python
retriever = Retriever(vector_store, embedding_model)
results = retriever.retrieve("What was Q3 revenue?", top_k=5)
for result in results:
    print(f"{result.rank}. [{result.element_type}] {result.source}")
    print(f"   Similarity: {result.similarity_score:.2%}")
```

### 6.3 Context Assembly Module

```python
# core/context_assembly.py
from typing import List

class ContextAssembler:
    """Format retrieved chunks for LLM."""
    
    def __init__(self, max_context_tokens: int = 2000):
        self.max_context_tokens = max_context_tokens
    
    def assemble(self, retrieved: List[RetrievedContext]) -> str:
        """
        Combine retrieved chunks into coherent context.
        Prioritizes denser content (images > tables > text).
        """
        # Sort by type priority
        type_priority = {'image': 0, 'table': 1, 'text': 2}
        sorted_results = sorted(
            retrieved,
            key=lambda x: type_priority.get(x.element_type, 3)
        )
        
        context_parts = []
        token_count = 0
        
        for chunk in sorted_results:
            if token_count >= self.max_context_tokens:
                break
            
            part = self._format_chunk(chunk)
            context_parts.append(part)
            token_count += len(part.split())
        
        return "\n---\n".join(context_parts)
    
    @staticmethod
    def _format_chunk(chunk: RetrievedContext) -> str:
        """Format chunk based on type."""
        if chunk.element_type == 'image':
            return f"""
[IMAGE: {chunk.source}]
Description: {chunk.content}
Relevance: {chunk.similarity_score:.2%}
"""
        elif chunk.element_type == 'table':
            return f"""
[TABLE from {chunk.source}]
{chunk.original_data}

Summary: {chunk.content}
Relevance: {chunk.similarity_score:.2%}
"""
        else:  # text
            return f"""
[From {chunk.source}]
{chunk.content}
Relevance: {chunk.similarity_score:.2%}
"""
```

### 6.4 Generation Module (LLM Interface)

```python
# core/generation.py
from abc import ABC, abstractmethod
from typing import Dict
from dataclasses import dataclass

@dataclass
class GeneratedAnswer:
    """Generated response."""
    text: str
    sources: List[Dict]
    confidence: float
    generation_time_ms: float

class LLMGenerator(ABC):
    """Abstract interface for LLM generation."""
    
    @abstractmethod
    def generate(self, prompt: str, **kwargs) -> str:
        """Generate response from prompt."""
        pass

class OllamaGenerator(LLMGenerator):
    """Ollama-based generation."""
    
    def __init__(self, model: str, base_url: str = "http://localhost:11434"):
        from ollama import Client
        
        self.model = model
        self.client = Client(host=base_url)
    
    def generate(self, prompt: str, **kwargs) -> str:
        response = self.client.generate(
            model=self.model,
            prompt=prompt,
            stream=False,
            **kwargs
        )
        return response['response']

class Generator:
    """Unified generation interface."""
    
    def __init__(self, llm_generator: LLMGenerator, 
                 context_assembler: ContextAssembler):
        self.llm = llm_generator
        self.assembler = context_assembler
    
    def generate_answer(self, query: str, retrieved: List[RetrievedContext],
                       generation_params: Dict = None) -> GeneratedAnswer:
        """
        Generate answer from query and retrieved context.
        """
        import time
        start = time.time()
        
        # Assemble context
        context = self.assembler.assemble(retrieved)
        
        # Build prompt
        prompt = self._build_prompt(query, context)
        
        # Generate
        answer_text = self.llm.generate(
            prompt,
            **(generation_params or {})
        )
        
        # Format output
        sources = self._extract_sources(retrieved)
        confidence = self._estimate_confidence(retrieved)
        
        return GeneratedAnswer(
            text=answer_text,
            sources=sources,
            confidence=confidence,
            generation_time_ms=(time.time() - start) * 1000
        )
    
    @staticmethod
    def _build_prompt(query: str, context: str) -> str:
        return f"""
You are a helpful assistant answering questions based on provided documents.

DOCUMENTS RETRIEVED:
{context}

USER QUESTION: {query}

INSTRUCTIONS:
1. Answer using ONLY information from the documents
2. When citing a fact, include the source document
3. If you cannot find the answer, say so clearly

ANSWER:
"""
    
    @staticmethod
    def _extract_sources(retrieved: List[RetrievedContext]) -> List[Dict]:
        """Format sources for display."""
        sources = []
        for chunk in retrieved:
            source_info = {
                'document': chunk.source,
                'type': chunk.element_type,
                'chunk_id': chunk.chunk_id,
                'relevance': f"{chunk.similarity_score:.1%}"
            }
            
            if chunk.element_type == 'image':
                source_info['preview'] = chunk.content[:200]
            elif chunk.element_type == 'table':
                source_info['preview'] = chunk.original_data[:500] if chunk.original_data else "N/A"
            else:
                source_info['preview'] = chunk.content[:200]
            
            sources.append(source_info)
        
        return sources
    
    @staticmethod
    def _estimate_confidence(retrieved: List[RetrievedContext]) -> float:
        """Estimate answer confidence."""
        if not retrieved:
            return 0.0
        
        avg_similarity = sum(c.similarity_score for c in retrieved) / len(retrieved)
        return min(avg_similarity * 1.2, 1.0)  # Scale and cap
```

**Usage:**
```python
generator = Generator(
    llm_generator=OllamaGenerator("qwen3:14b"),
    context_assembler=ContextAssembler(max_context_tokens=2000)
)

answer = generator.generate_answer(
    query="What was Q3 revenue?",
    retrieved=retrieved_contexts
)

print(answer.text)
print(f"Confidence: {answer.confidence:.1%}")
```

### 6.5 Benefits of Modular Retrieval & Generation

**Easy to test:**
```python
# Test without running full pipeline
retriever = Retriever(mock_vector_store, mock_embedder)
results = retriever.retrieve("test query")
assert len(results) > 0
```

**Easy to swap components:**
```python
# Use different LLM without changing retrieval
generator = Generator(
    llm_generator=OllamaGenerator("mistral-nemo:latest"),  # Swap model
    context_assembler=ContextAssembler()
)
```

**Easy to add features:**
```python
# Add reranking to any retriever instance
results = retriever.retrieve_with_reranking(query, llm_client=llm)
```

---

## Part 7: Complete End-to-End Pipeline

### 7.1 Configuration File

```yaml
# config.yaml

STORAGE:
  ssd_mount: "/Volumes/990Pro"
  vector_db_path: "/Volumes/990Pro/vector_db/chroma"
  document_store: "/Volumes/990Pro/document_store"
  models_cache: "/Volumes/990Pro/model_cache"

MODELS:
  embedding:
    model: "batiai/qwen3-vl-embed-2b:q8"
    ollama_url: "http://localhost:11434"
    dimension: 2048
  
  primary_llm:
    model: "qwen3:14b"
    ollama_url: "http://localhost:11434"
    temperature: 0.7
    max_tokens: 2048
  
  vision:
    model: "llama3.2-vision:11b"
    ollama_url: "http://localhost:11434"
    load_on_demand: true

INGESTION:
  parser: "unstructured"  # or "llamaparse"
  chunk_size: 500
  chunk_overlap: 100
  summarize_tables: true
  describe_images: true

RETRIEVAL:
  top_k: 5
  use_reranking: false
  max_context_tokens: 2000
  similarity_threshold: 0.3

VECTOR_DB:
  provider: "chromadb"  # or "qdrant"
  collection_name: "universal_rag"
```

### 7.2 Main Application Class

```python
# rag_pipeline.py

import yaml
from pathlib import Path
from ollama import Client
from typing import Optional

class UniversalMultimodalRAG:
    """
    Complete RAG system for local multimodal documents.
    """
    
    def __init__(self, config_path: str):
        """Initialize RAG pipeline from config."""
        with open(config_path) as f:
            self.config = yaml.safe_load(f)
        
        # Initialize components
        self._init_storage()
        self._init_models()
        self._init_vector_db()
        self._init_ingester()
        self._init_retriever()
        self._init_generator()
    
    def _init_storage(self):
        """Create necessary storage directories."""
        for key, path in self.config['STORAGE'].items():
            Path(path).mkdir(parents=True, exist_ok=True)
    
    def _init_models(self):
        """Initialize LLM clients."""
        self.ollama = Client(
            host=self.config['MODELS']['embedding']['ollama_url']
        )
    
    def _init_vector_db(self):
        """Initialize vector database."""
        from chromadb_vectorstore import ChromaDBVectorStore
        
        db_path = self.config['STORAGE']['vector_db_path']
        self.vector_db = ChromaDBVectorStore(db_path)
    
    def _init_ingester(self):
        """Initialize document ingester."""
        self.ingester = UniversalRAGIngester(
            doc_store_path=self.config['STORAGE']['document_store'],
            vector_db=self.vector_db,
            llm_client=self.ollama,
            vision_client=self.ollama
        )
    
    def _init_retriever(self):
        """Initialize retriever."""
        self.retriever = MultimodalRAGRetriever(
            vector_db=self.vector_db,
            embedding_model=self.config['MODELS']['embedding']['model'],
            llm_model=self.ollama
        )
    
    def _init_generator(self):
        """Initialize generator."""
        self.generator = MultimodalRAGGenerator(
            llm_model=self.ollama,
            generation_params={
                'temperature': self.config['MODELS']['primary_llm']['temperature'],
                'num_predict': self.config['MODELS']['primary_llm']['max_tokens']
            }
        )
    
    def ingest(self, documents_dir: str):
        """Ingest documents from directory."""
        print(f"🔄 Starting ingestion from {documents_dir}")
        self.ingester.ingest_directory(documents_dir)
        print("✅ Ingestion complete")
    
    def query(self, question: str, top_k: Optional[int] = None) -> Dict:
        """
        Full RAG query pipeline.
        
        Args:
            question: User's question
            top_k: Override config top_k
        
        Returns:
            {
                'answer': str,
                'sources': List[Dict],
                'confidence': float,
                'processing_time': float
            }
        """
        import time
        start = time.time()
        
        top_k = top_k or self.config['RETRIEVAL']['top_k']
        
        # Retrieval
        print(f"🔍 Retrieving context for: {question}")
        retrieved = self.retriever.retrieve(question, top_k=top_k)
        
        # Context assembly
        print("📚 Assembling context...")
        context = ContextAssembler().assemble_context(
            retrieved,
            max_tokens=self.config['RETRIEVAL']['max_context_tokens']
        )
        
        # Generation
        print("🤔 Generating answer...")
        result = self.generator.generate_answer(question, context, retrieved)
        
        # Add timing
        result['processing_time_ms'] = (time.time() - start) * 1000
        
        return result
    
    def chat(self):
        """Interactive chat interface."""
        print("\n🤖 Universal Multimodal RAG Chat")
        print("Commands: 'ingest <path>', 'quit'")
        print("-" * 50)
        
        while True:
            query = input("\nYou: ").strip()
            
            if query.lower() == 'quit':
                break
            elif query.startswith('ingest '):
                path = query.split(' ', 1)[1]
                self.ingest(path)
            else:
                result = self.query(query)
                print(f"\n🤖 Assistant: {result['answer']}")
                print(f"\n📌 Sources ({len(result['sources'])} documents):")
                for src in result['sources']:
                    print(f"  - {src['document']} [{src['type']}] "
                          f"({src['relevance']})")
                print(f"⏱️  Time: {result['processing_time_ms']:.1f}ms")
```

### 7.3 Usage Example

```python
# main.py

if __name__ == "__main__":
    # Initialize RAG
    rag = UniversalMultimodalRAG("config.yaml")
    
    # Option 1: Batch ingest
    rag.ingest("/path/to/documents")
    
    # Option 2: Single query
    result = rag.query("What was the revenue in Q3 2024?")
    print(result['answer'])
    print(f"Confidence: {result['confidence']:.1%}")
    
    # Option 3: Interactive chat
    rag.chat()
```

---

## Part 8: Optimization & Performance Tuning

### 8.1 Memory Management

**Monitor Usage:**

```bash
# In terminal
watch -n 1 'top -l 1 | head -20'

# Or with more detail
memory_monitor.sh  # See script below
```

**Memory Monitor Script:**

```bash
#!/bin/bash
# memory_monitor.sh

echo "🔍 M4 Memory Usage"
echo "================="

# Check unified memory
vm_stat | grep "Pages free" | awk '{print "Free: " $3 * 4096 / 1024 / 1024 / 1024 " GB"}'

# Check Ollama process
pgrep -f ollama | xargs ps aux | grep ollama

# Check Python RAG process
pgrep -f "python.*rag" | xargs ps aux | grep python
```

**Optimization Strategies:**

```python
# Strategy 1: Model offloading between operations
def inference_with_unload(model_name: str, prompt: str, unload_other=True):
    """
    Run inference and optionally unload other models.
    """
    if unload_other:
        # Unload heavy models
        ollama.generate(model="", prompt="")  # Trigger cleanup
    
    result = ollama.generate(model=model_name, prompt=prompt)
    return result

# Strategy 2: Batch processing for vision descriptions
def batch_describe_images(image_paths: List[str], batch_size=3):
    """
    Load vision model once, process multiple images.
    """
    descriptions = []
    
    for batch in chunks(image_paths, batch_size):
        for image_path in batch:
            desc = describe_image(image_path)
            descriptions.append(desc)
        
        # Periodically unload
        if len(descriptions) % 10 == 0:
            print(f"Processed {len(descriptions)}, freeing memory...")
            gc.collect()
    
    return descriptions

# Strategy 3: Embedding in batches
def batch_embed_texts(texts: List[str], batch_size=32):
    """Embed texts in batches for efficiency."""
    embeddings = []
    
    for i in range(0, len(texts), batch_size):
        batch = texts[i:i+batch_size]
        batch_embeddings = embeddings_model.embed_documents(batch)
        embeddings.extend(batch_embeddings)
    
    return embeddings
```

### 8.2 Latency Profiling

```python
import time
from functools import wraps

def profile_latency(func):
    """Decorator to profile function execution time."""
    @wraps(func)
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        result = func(*args, **kwargs)
        elapsed = time.perf_counter() - start
        
        print(f"⏱️  {func.__name__}: {elapsed*1000:.1f}ms")
        
        return result
    return wrapper

# Usage
@profile_latency
def retrieve_and_generate(query: str):
    retrieved = retriever.retrieve(query)
    answer = generator.generate_answer(query, context, retrieved)
    return answer
```

**Expected Latencies (M4):**

| Operation | Time |
|-----------|------|
| Embed query (qwen3-vl-embed-2b) | 50-100ms |
| Vector search (5 results) | 10-50ms |
| LLM inference (qwen3:14b) | 1-3s |
| Vision model describe image | 2-5s |
| **Total end-to-end** | **3-9s** |

### 8.3 Quantization & Model Selection

**If memory is tight, switch to smaller models:**

```yaml
# config.yaml - lightweight mode

MODELS:
  embedding:
    model: "nomic-embed-text:latest"  # Smaller, faster
  
  primary_llm:
    model: "mistral-nemo:latest"  # Faster, slightly less capable
    # OR
    model: "neural-chat:7b"  # Very fast, sacrifice quality
  
  vision:
    model: "llava:7b"  # Lightweight vision, slower
```

**Performance Trade-offs:**

| Config | Embedding | LLM | Vision | Memory | Speed |
|--------|-----------|-----|--------|--------|-------|
| **Maximum Quality** | qwen3-vl-embed-2b | qwen3:14b | llama3.2-v:11b | ~24GB | Slow |
| **Balanced** | nomic-embed | mistral-nemo | llava:13b | ~18GB | Medium |
| **Fast** | nomic-embed | neural-chat:7b | llava:7b | ~12GB | Fast ⚡ |

---

## Part 9: Monitoring & Logging

### 9.1 Structured Logging

```python
import logging
import json
from datetime import datetime

class RAGLogger:
    def __init__(self, log_dir: str):
        self.log_dir = Path(log_dir)
        self.log_dir.mkdir(parents=True, exist_ok=True)
        
        # JSON logger for structured data
        self.json_handler = logging.FileHandler(
            self.log_dir / "rag_events.jsonl"
        )
        
        # Human-readable logger
        self.text_handler = logging.FileHandler(
            self.log_dir / "rag.log"
        )
    
    def log_ingestion(self, doc_name: str, vectors_created: int, 
                     duration_ms: float, error: Optional[str] = None):
        """Log ingestion event."""
        event = {
            'event_type': 'ingestion',
            'timestamp': datetime.now().isoformat(),
            'document': doc_name,
            'vectors_created': vectors_created,
            'duration_ms': duration_ms,
            'error': error
        }
        self._write_json(event)
    
    def log_query(self, query: str, results_count: int, 
                 duration_ms: float, confidence: float):
        """Log query event."""
        event = {
            'event_type': 'query',
            'timestamp': datetime.now().isoformat(),
            'query': query[:100],  # Truncate long queries
            'results': results_count,
            'duration_ms': duration_ms,
            'confidence': confidence
        }
        self._write_json(event)
    
    def _write_json(self, event: dict):
        """Write event as JSON line."""
        with open(self.log_dir / "rag_events.jsonl", 'a') as f:
            f.write(json.dumps(event) + '\n')
```

### 9.2 Health Check & Statistics

```python
class RAGSystemHealth:
    """Monitor RAG system health."""
    
    def __init__(self, rag_system: UniversalMultimodalRAG):
        self.rag = rag_system
    
    def check_health(self) -> Dict:
        """Comprehensive system health check."""
        return {
            'timestamp': datetime.now().isoformat(),
            'ollama_status': self._check_ollama(),
            'vector_db_status': self._check_vector_db(),
            'storage_status': self._check_storage(),
            'memory_status': self._check_memory(),
            'models_loaded': self._check_models()
        }
    
    def _check_ollama(self) -> Dict:
        """Check Ollama service."""
        try:
            tags = self.rag.ollama.list()
            return {
                'status': 'healthy',
                'models_available': len(tags['models']),
                'models': [m['name'] for m in tags['models']]
            }
        except Exception as e:
            return {'status': 'error', 'error': str(e)}
    
    def _check_vector_db(self) -> Dict:
        """Check vector database."""
        try:
            count = self.rag.vector_db.collection.count()
            return {
                'status': 'healthy',
                'vectors_stored': count
            }
        except Exception as e:
            return {'status': 'error', 'error': str(e)}
    
    def _check_storage(self) -> Dict:
        """Check storage availability."""
        import shutil
        
        storage_config = self.rag.config['STORAGE']
        stats = {}
        
        for name, path in storage_config.items():
            p = Path(path)
            if p.exists():
                usage = shutil.disk_usage(p)
                stats[name] = {
                    'total_gb': usage.total / 1e9,
                    'used_gb': usage.used / 1e9,
                    'free_gb': usage.free / 1e9,
                    'percent_used': (usage.used / usage.total) * 100
                }
        
        return stats
    
    def _check_memory(self) -> Dict:
        """Check system memory (M4 unified memory)."""
        import subprocess
        
        try:
            result = subprocess.run(
                "vm_stat | grep 'Pages free'",
                shell=True,
                capture_output=True,
                text=True
            )
            # Parse and return memory info
            return {'status': 'unknown'}  # Implement parsing
        except:
            return {'status': 'error'}
    
    def _check_models(self) -> Dict:
        """Check which models are currently loaded."""
        # Use Ollama's process list if available
        return {
            'embedding_loaded': True,
            'llm_loaded': True,
            'vision_loaded': False
        }
    
    def get_statistics(self) -> Dict:
        """Get system statistics."""
        return {
            'health': self.check_health(),
            'vector_count': self.rag.vector_db.collection.count(),
            'estimated_disk_usage_gb': sum(
                sum(f.stat().st_size 
                    for f in Path(p).rglob('*') 
                    if f.is_file())
                for p in self.rag.config['STORAGE'].values()
            ) / 1e9
        }
```

---

## Part 10: Deployment Checklist

### 10.1 Pre-Launch Verification

```bash
# Checklist before going live

☐ Ollama installed and running (ollama serve)
☐ Required models downloaded:
  ☐ batiai/qwen3-vl-embed-2b:q8
  ☐ qwen3:14b (or mistral-nemo:latest)
  ☐ llama3.2-vision:11b

☐ Dependencies installed:
  ☐ unstructured[all-docs]
  ☐ chromadb (or qdrant-client)
  ☐ langchain
  ☐ ollama (Python client)
  ☐ yaml

☐ Storage paths created on 990 Pro:
  ☐ /Volumes/990Pro/vector_db/
  ☐ /Volumes/990Pro/document_store/
  ☐ /Volumes/990Pro/model_cache/
  ☐ /Volumes/990Pro/logs/

☐ Config.yaml created and paths updated

☐ Test ingestion with sample document

☐ Test query with known answer

☐ Memory usage under 24GB

☐ Average query latency acceptable (<10s)
```

### 10.2 Installation Commands

```bash
# Step 1: Install Ollama (if not already)
# Download from https://ollama.ai

# Step 2: Start Ollama service
ollama serve

# Step 3: In another terminal, pull models
ollama pull batiai/qwen3-vl-embed-2b:q8
ollama pull qwen3:14b
ollama pull llama3.2-vision:11b

# Step 4: Create Python environment
python3.11 -m venv rag_env
source rag_env/bin/activate

# Step 5: Install dependencies
pip install \
  "unstructured[all-docs]" \
  chromadb \
  langchain \
  ollama \
  pyyaml \
  numpy \
  pillow

# Step 6: Verify installation
python -c "import chromadb; import ollama; print('✅ Ready')"
```

### 10.3 First Run Walkthrough

```python
# run_first_time.py

from rag_pipeline import UniversalMultimodalRAG
from pathlib import Path

# Initialize
print("🚀 Initializing RAG system...")
rag = UniversalMultimodalRAG("config.yaml")

# Check health
print("✅ System health check:")
health = rag.health.check_health()
for key, value in health.items():
    print(f"  {key}: {value}")

# Ingest sample documents
sample_docs = Path("/path/to/sample_documents")
if sample_docs.exists():
    print(f"\n📚 Ingesting sample documents from {sample_docs}...")
    rag.ingest(str(sample_docs))
else:
    print(f"⚠️  Create sample documents at {sample_docs} to test ingestion")

# Test query
print("\n🧪 Test query...")
result = rag.query("What is the main topic of the documents?")
print(f"Answer: {result['answer'][:200]}...")
print(f"Confidence: {result['confidence']:.1%}")
print(f"Time: {result['processing_time_ms']:.1f}ms")

print("\n✨ RAG system ready!")
print("Use rag.chat() for interactive mode")
```

---

## Part 11: Troubleshooting Guide

### 11.1 Common Issues

**Issue: "Out of Memory" errors**
```
Solution:
1. Reduce embedding model: switch to nomic-embed-text
2. Reduce LLM size: use neural-chat:7b
3. Lower chunk_size in config (300 instead of 500)
4. Disable vision model until needed
5. Monitor with `watch -n 1 'ps aux | grep ollama'`
```

**Issue: Vector search returns irrelevant results**
```
Solution:
1. Check embedding model is qwen3-vl-embed-2b (cross-modal)
2. Increase top_k in retrieval (try 10 instead of 5)
3. Adjust similarity threshold in config
4. Re-ingest documents with better chunking
5. Enable reranking in retrieval pipeline
```

**Issue: Slow query response (>10s)**
```
Solution:
1. Profile latencies (see Part 8.2)
2. Check if vision model is loaded unnecessarily
3. Switch to faster LLM (mistral-nemo)
4. Reduce max_context_tokens
5. Use ChromaDB instead of Qdrant (lower overhead)
6. Increase OLLAMA_NUM_PARALLEL if CPU has capacity
```

**Issue: Table data lost during ingestion**
```
Solution:
1. Verify unstructured.io is using hi_res strategy
2. Add infer_table_structure=True to parser
3. Manually check extracted tables with partition_pdf
4. Store original_data in vector DB metadata
```

### 11.2 Debugging Tools

```python
# debug_tools.py

def inspect_vector_db():
    """Inspect vector database contents."""
    results = rag.vector_db.collection.get(
        include=['metadatas', 'documents']
    )
    
    print(f"Total vectors: {len(results['ids'])}")
    
    type_counts = {}
    for meta in results['metadatas']:
        t = meta.get('type', 'unknown')
        type_counts[t] = type_counts.get(t, 0) + 1
    
    print("By type:")
    for t, count in type_counts.items():
        print(f"  {t}: {count}")

def test_embedding_quality():
    """Test embedding model quality."""
    test_queries = [
        "revenue Q3 2024",
        "revenue",
        "2024 third quarter earnings"
    ]
    
    embeddings = []
    for q in test_queries:
        emb = rag.retriever.embeddings.embed_query(q)
        embeddings.append(emb)
    
    # Check similarity between related queries
    import numpy as np
    cos_sim = np.dot(embeddings[0], embeddings[2]) / (
        np.linalg.norm(embeddings[0]) * np.linalg.norm(embeddings[2])
    )
    print(f"Similarity: {cos_sim:.3f} (should be high ~0.7+)")

def test_model_latencies():
    """Benchmark individual model latencies."""
    import time
    
    print("Embedding latency:")
    start = time.perf_counter()
    rag.retriever.embeddings.embed_query("test query")
    print(f"  {(time.perf_counter() - start)*1000:.1f}ms")
    
    print("LLM latency:")
    start = time.perf_counter()
    rag.ollama.generate(
        model="qwen3:14b",
        prompt="Hello, what is 2+2?",
        stream=False
    )
    print(f"  {(time.perf_counter() - start)*1000:.1f}ms")
```

---

## Part 12: Incremental Development Roadmap

### Why Incremental Development?

This project is complex with multiple components (parsing, embedding, retrieval, generation, UI). An incremental approach allows you to:
- **Validate each component** before building on it
- **Get early wins** (working RAG in Week 2)
- **Catch integration issues** early
- **Deploy partial features** while building others
- **Reduce risk** of system-wide failures

Each phase produces a **working, deployable system** that you can use or demo—not just scaffolding.

---

### 12.1 Phase 1: Core RAG Pipeline (Week 1) — CLI Only

**Goal:** Get a working end-to-end RAG system running locally.

**Deliverables:**
- ✅ ChromaDB initialized on 990 Pro
- ✅ Text-only ingestion (PDFs, markdown, TXT)
- ✅ Basic chunking (recursive 500-token chunks)
- ✅ qwen3-vl-embed-2b embeddings working
- ✅ Single-query retrieval + generation
- ✅ CLI interface for testing

**Tasks:**
1. Create storage structure on 990 Pro
2. Set up ChromaDB with persistent storage
3. Implement `parse_document()` for text-only (ignore tables/images)
4. Implement `chunk_text()` with RecursiveCharacterTextSplitter
5. Implement `UniversalRAGIngester` for batch text ingestion
6. Implement `MultimodalRAGRetriever` for vector search
7. Implement `MultimodalRAGGenerator` with source citations
8. Write CLI tester script

**Success Metrics:**
- Ingest 5-10 test documents (PDFs, markdown)
- Query returns relevant results
- E2E latency < 10s
- Memory usage < 18GB

**Example Output:**
```
$ python rag_cli.py ingest /path/to/docs
📚 Ingested 47 text chunks

$ python rag_cli.py query "What is the revenue?"
🤖 Answer: Based on Q3 2024 data...
📌 Sources: quarterly_report.pdf [text] (92%)
⏱️ Time: 4.2s
```

**Code Scope:** ~300 lines (ingester + retriever + generator core)

---

### 12.2 Phase 2: Multimodal Ingestion (Week 2) — Still CLI

**Goal:** Handle tables and images alongside text.

**Deliverables:**
- ✅ Table extraction & summarization
- ✅ Image description via vision model
- ✅ Multi-vector storage (separate entries for text/table/image)
- ✅ Type-aware retrieval

**Tasks:**
1. Integrate Unstructured.io for multi-element extraction
2. Implement `summarize_table()` using qwen3:14b
3. Implement `describe_image()` using llama3.2-vision:11b
4. Update `UniversalRAGIngester` to handle all types
5. Store `original_data` in metadata for reference
6. Update vector DB schema to track element type
7. Update `MultimodalRAGRetriever` to handle mixed types
8. Update `ContextAssembler` to format different types correctly

**Success Metrics:**
- Ingest Excel/CSV files with correct table summaries
- Image descriptions are detailed and searchable
- Mixed-type queries work (e.g., "show me the revenue chart and description")
- Type-aware context assembly preserves table structure

**Example Output:**
```
$ python rag_cli.py ingest /path/to/docs
📄 Parsed quarterly_report.pdf:
  ├─ 156 text chunks
  ├─ 8 table summaries
  ├─ 3 image descriptions
  └─ 167 total vectors ✅

Query: "What were Q3 sales by region?"
Answer: ...
[TABLE] Sales by Region (Q3 2024)
...original Excel data...
⏱️ Time: 5.1s
```

**Code Scope:** ~250 additional lines (table/image handlers)

**Dependency Check:**
- Verify unstructured.io can parse your document types
- Test vision model output quality
- Check memory during image processing

---

### 12.3 Phase 3: Streamlit Web UI (Week 3)

**Goal:** User-friendly web interface for document management and querying.

**Why Streamlit?**
- **Ideal for RAG:** Built for LLM/ML workflows
- **Fast prototyping:** Pages with multipage support in Streamlit 1.27+
- **Local-first:** Perfect for M4 Mac, runs with `streamlit run app.py`
- **No frontend code:** Pure Python, leverage existing backend
- **Real-time updates:** Show progress during ingestion/generation
- **Inspection tools:** Display embeddings, vector DB stats, logs
- **Caching:** Built-in `@st.cache_resource` for model loading

**Deliverables:**
- ✅ Streamlit app with pages: Query, Ingest, Inspect
- ✅ Document upload & batch ingestion
- ✅ Query interface with streaming responses
- ✅ Source visualization & metadata display
- ✅ System health dashboard
- ✅ Conversation history per session

**Code Structure:**
```
rag_project/
├── core/
│   ├── ingester.py        # UniversalRAGIngester
│   ├── retriever.py       # MultimodalRAGRetriever
│   └── generator.py       # MultimodalRAGGenerator
├── ui/
│   ├── streamlit_app.py   # Main entry point
│   ├── pages/
│   │   ├── 01_query.py
│   │   ├── 02_ingest.py
│   │   ├── 03_inspect.py
│   │   └── 04_settings.py
│   └── components.py      # Reusable UI elements
├── config.yaml
└── requirements.txt
```

**Installation:**
```bash
pip install streamlit streamlit-extras streamlit-chat
```

**Core App Structure:**

```python
# streamlit_app.py
import streamlit as st
from pathlib import Path
from datetime import datetime

st.set_page_config(
    page_title="Universal Multimodal RAG",
    page_icon="🤖",
    layout="wide",
    initial_sidebar_state="expanded"
)

# Initialize session state
if 'rag_system' not in st.session_state:
    st.session_state.rag_system = None
if 'conversation' not in st.session_state:
    st.session_state.conversation = []

@st.cache_resource
def load_rag_system():
    """Load RAG system once, reuse across reruns."""
    from rag_pipeline import UniversalMultimodalRAG
    return UniversalMultimodalRAG("config.yaml")

# Sidebar for settings
with st.sidebar:
    st.title("⚙️ Settings")
    
    system_loaded = st.checkbox("Load RAG System", value=True)
    if system_loaded:
        st.session_state.rag_system = load_rag_system()
        st.success("✅ RAG system ready")
    
    # Model selection
    llm_choice = st.selectbox(
        "Primary LLM",
        ["qwen3:14b", "mistral-nemo:latest", "neural-chat:7b"]
    )
    
    # Advanced settings
    with st.expander("Advanced"):
        top_k = st.slider("Retrieved results", 3, 20, 5)
        temperature = st.slider("Temperature", 0.0, 1.0, 0.7)
        max_tokens = st.slider("Max response tokens", 512, 4096, 2048)

# Main content (pages loaded via st.navigation)
st.title("🤖 Universal Multimodal RAG")
st.markdown("""
Query your documents with intelligent retrieval across text, tables, and images.
""")
```

**Page: 01_query.py**

```python
import streamlit as st

st.title("🔍 Query Documents")

# Query input
query = st.text_area(
    "Ask a question",
    placeholder="What was the Q3 2024 revenue?",
    height=80
)

col1, col2 = st.columns([1, 4])
with col1:
    search_button = st.button("🔍 Search", use_container_width=True)
with col2:
    st.markdown("")  # Spacing

if search_button and query and st.session_state.rag_system:
    with st.spinner("🔄 Retrieving and generating..."):
        result = st.session_state.rag_system.query(query)
    
    # Display answer
    st.markdown("### 🤖 Answer")
    st.markdown(result['answer'])
    
    # Display metrics
    col1, col2, col3 = st.columns(3)
    with col1:
        st.metric("Confidence", f"{result['confidence']:.1%}")
    with col2:
        st.metric("Processing Time", f"{result['processing_time_ms']:.0f}ms")
    with col3:
        st.metric("Sources", len(result['sources']))
    
    # Display sources
    st.markdown("### 📌 Sources")
    for i, source in enumerate(result['sources'], 1):
        with st.expander(
            f"{i}. {source['document'].split('/')[-1]} "
            f"[{source['type'].upper()}] ({source['relevance']})"
        ):
            st.write(f"**Type:** {source['type']}")
            st.write(f"**Chunk ID:** {source['chunk_id']}")
            
            if source['type'] == 'table' and 'preview' in source:
                st.code(source['preview'], language='text')
            elif source['type'] == 'image' and 'preview' in source:
                st.write(source['preview'])
            else:
                st.write(source.get('preview', 'N/A'))
    
    # Add to conversation history
    st.session_state.conversation.append({
        'query': query,
        'answer': result['answer'],
        'sources': result['sources'],
        'timestamp': datetime.now()
    })
    
    # Save to session
    st.rerun()

# Conversation history
if st.session_state.conversation:
    st.markdown("### 📜 Conversation History")
    for i, exchange in enumerate(st.session_state.conversation[-5:]):
        with st.expander(f"Q{i+1}: {exchange['query'][:50]}..."):
            st.write(exchange['answer'])
```

**Page: 02_ingest.py**

```python
import streamlit as st
from pathlib import Path

st.title("📤 Ingest Documents")

# File uploader
uploaded_files = st.file_uploader(
    "Upload documents (PDF, Excel, Markdown, Images)",
    accept_multiple_files=True,
    type=["pdf", "xlsx", "csv", "md", "txt", "png", "jpg", "jpeg"]
)

# Directory ingestion option
ingest_type = st.radio("Ingestion method", ["Upload files", "From directory"])

if ingest_type == "From directory":
    directory = st.text_input("Directory path", "/path/to/documents")
    if st.button("📁 Ingest Directory") and directory and st.session_state.rag_system:
        with st.spinner("📚 Ingesting documents..."):
            progress_bar = st.progress(0)
            status_text = st.empty()
            
            st.session_state.rag_system.ingester.ingest_directory(directory)
            progress_bar.progress(100)
            status_text.text("✅ Ingestion complete")

else:  # Upload files
    if uploaded_files and st.button("📤 Ingest Uploaded Files"):
        temp_dir = Path("/tmp/rag_uploads")
        temp_dir.mkdir(exist_ok=True)
        
        with st.spinner("📚 Processing files..."):
            progress_bar = st.progress(0)
            
            for i, uploaded_file in enumerate(uploaded_files):
                # Save temp file
                temp_path = temp_dir / uploaded_file.name
                temp_path.write_bytes(uploaded_file.getbuffer())
                
                # Ingest
                vectors = st.session_state.rag_system.ingester.ingest_document(temp_path)
                
                progress_bar.progress((i + 1) / len(uploaded_files))
                st.write(f"✅ {uploaded_file.name} ({len(vectors)} vectors)")
        
        st.success(f"✅ Ingested {len(uploaded_files)} files")

# Ingestion statistics
st.markdown("### 📊 Ingestion Statistics")
col1, col2, col3 = st.columns(3)

if st.session_state.rag_system:
    vector_count = st.session_state.rag_system.vector_db.collection.count()
    
    with col1:
        st.metric("Total Vectors", vector_count)
    with col2:
        st.metric("Recent Ingestions", len(st.session_state.rag_system.ingester.processed_log))
    with col3:
        st.metric("Unique Documents", "?")

# Ingestion log
st.markdown("### 📋 Ingestion Log")
if st.session_state.rag_system:
    log_df = st.dataframe(
        st.session_state.rag_system.ingester.processed_log[-10:],
        use_container_width=True
    )
```

**Page: 03_inspect.py**

```python
import streamlit as st

st.title("🔬 System Inspection")

if st.session_state.rag_system:
    # Health check
    st.markdown("### 💚 System Health")
    health = st.session_state.rag_system.health.check_health()
    
    col1, col2, col3 = st.columns(3)
    with col1:
        ollama_status = "✅" if health['ollama_status']['status'] == 'healthy' else "❌"
        st.metric("Ollama", ollama_status)
    with col2:
        db_status = "✅" if health['vector_db_status']['status'] == 'healthy' else "❌"
        st.metric("Vector DB", db_status)
    with col3:
        st.metric("Vectors Stored", health['vector_db_status'].get('vectors_stored', 0))
    
    # Storage status
    st.markdown("### 💾 Storage Status")
    storage_status = health['storage_status']
    for name, stats in storage_status.items():
        col1, col2, col3 = st.columns(3)
        with col1:
            st.metric(f"{name} Total", f"{stats['total_gb']:.1f}GB")
        with col2:
            st.metric(f"{name} Used", f"{stats['used_gb']:.1f}GB")
        with col3:
            st.metric(f"{name} Free", f"{stats['free_gb']:.1f}GB")
    
    # Model status
    st.markdown("### 🤖 Models Status")
    models_status = health['models_loaded']
    
    col1, col2, col3 = st.columns(3)
    with col1:
        status = "✅ Loaded" if models_status['embedding_loaded'] else "❌ Unloaded"
        st.write(f"**Embedding:** {status}")
    with col2:
        status = "✅ Loaded" if models_status['llm_loaded'] else "❌ Unloaded"
        st.write(f"**LLM:** {status}")
    with col3:
        status = "✅ Loaded" if models_status['vision_loaded'] else "❌ Unloaded"
        st.write(f"**Vision:** {status}")
    
    # Available models
    st.markdown("### 📦 Available Models")
    ollama_models = health['ollama_status']['models']
    for model in ollama_models:
        st.write(f"- `{model}`")
    
    # Vector DB inspection
    st.markdown("### 🔍 Vector DB Inspection")
    
    # Query count by type
    vectors = st.session_state.rag_system.vector_db.collection.get(
        include=['metadatas']
    )
    
    type_counts = {}
    for meta in vectors['metadatas']:
        t = meta.get('type', 'unknown')
        type_counts[t] = type_counts.get(t, 0) + 1
    
    st.bar_chart(type_counts)
    
    # Source distribution
    st.markdown("### 📄 Documents in Vector DB")
    source_counts = {}
    for meta in vectors['metadatas']:
        s = meta.get('source', 'unknown')
        source_counts[s] = source_counts.get(s, 0) + 1
    
    for source, count in sorted(source_counts.items(), key=lambda x: -x[1]):
        st.write(f"- {source}: {count} vectors")
```

**Page: 04_settings.py**

```python
import streamlit as st
import yaml

st.title("⚙️ Settings")

config_file = "config.yaml"

# Load current config
with open(config_file) as f:
    config = yaml.safe_load(f)

st.markdown("### 🎯 Model Configuration")

# Embedding model
embedding_model = st.selectbox(
    "Embedding Model",
    ["batiai/qwen3-vl-embed-2b:q8", "nomic-embed-text:latest"],
    index=0
)

# Primary LLM
primary_llm = st.selectbox(
    "Primary LLM",
    ["qwen3:14b", "mistral-nemo:latest", "neural-chat:7b"],
    index=0
)

# Vision model
vision_model = st.selectbox(
    "Vision Model (for image descriptions)",
    ["llama3.2-vision:11b", "llava:13b"],
    index=0
)

st.markdown("### 🔧 Retrieval Settings")

top_k = st.slider("Top K Results", 1, 20, config['RETRIEVAL']['top_k'])
use_reranking = st.checkbox("Enable Reranking", value=config['RETRIEVAL']['use_reranking'])
max_context = st.slider("Max Context Tokens", 500, 4000, 
                        config['RETRIEVAL']['max_context_tokens'])

st.markdown("### 📋 Ingestion Settings")

chunk_size = st.slider("Chunk Size (tokens)", 200, 1000, 
                       config['INGESTION']['chunk_size'])
chunk_overlap = st.slider("Chunk Overlap", 0, 200, 
                          config['INGESTION']['chunk_overlap'])
summarize_tables = st.checkbox("Summarize Tables", 
                               value=config['INGESTION']['summarize_tables'])
describe_images = st.checkbox("Describe Images", 
                              value=config['INGESTION']['describe_images'])

# Save button
if st.button("💾 Save Configuration"):
    config['MODELS']['embedding']['model'] = embedding_model
    config['MODELS']['primary_llm']['model'] = primary_llm
    config['MODELS']['vision']['model'] = vision_model
    config['RETRIEVAL']['top_k'] = top_k
    config['RETRIEVAL']['use_reranking'] = use_reranking
    config['RETRIEVAL']['max_context_tokens'] = max_context
    config['INGESTION']['chunk_size'] = chunk_size
    config['INGESTION']['chunk_overlap'] = chunk_overlap
    config['INGESTION']['summarize_tables'] = summarize_tables
    config['INGESTION']['describe_images'] = describe_images
    
    with open(config_file, 'w') as f:
        yaml.dump(config, f)
    
    st.success("✅ Configuration saved!")
    st.rerun()
```

**Running the App:**

```bash
streamlit run streamlit_app.py --logger.level=info
```

**Success Metrics:**
- Query page responsive and fast
- Ingest page handles file uploads without errors
- Inspect page shows accurate system stats
- Settings page persists changes
- Session state manages conversation history
- No crashes during normal use

**Code Scope:** ~800 lines (app + 4 pages + components)

---

### 12.4 Phase 4: Advanced Features & Optimization (Week 4)

**Goal:** Production-ready system with advanced retrieval, caching, and API.

**Deliverables:**
- ✅ Query reranking (LLM-based relevance scoring)
- ✅ Metadata filtering (search within specific documents)
- ✅ Conversation memory (multi-turn with context)
- ✅ Response streaming (stream tokens as they generate)
- ✅ Query caching (avoid re-generating identical queries)
- ✅ REST API (for external tools/integrations)
- ✅ Advanced logging & monitoring

**Tasks:**

1. **Reranking:**
   ```python
   def rerank_results(query, candidates, llm):
       """Use LLM to score relevance beyond embeddings."""
       # Implement rerank_with_reranking() from Part 6.1
   ```

2. **Conversation Memory:**
   ```python
   class ConversationManager:
       def add_turn(self, query, answer, sources):
           """Track multi-turn conversation."""
       
       def get_context(self, max_turns=3):
           """Return recent context for coherence."""
   ```

3. **Streaming:**
   ```python
   # In Streamlit query page
   with st.chat_message("assistant"):
       response_container = st.empty()
       full_response = ""
       
       for token in rag_system.generate_streaming(query, context):
           full_response += token
           response_container.markdown(full_response)
   ```

4. **REST API:**
   ```bash
   pip install fastapi uvicorn pydantic
   ```
   
   ```python
   # api.py
   from fastapi import FastAPI, UploadFile
   
   app = FastAPI()
   rag = UniversalMultimodalRAG("config.yaml")
   
   @app.post("/query")
   def api_query(query: str):
       return rag.query(query)
   
   @app.post("/ingest")
   def api_ingest(files: List[UploadFile]):
       for file in files:
           rag.ingester.ingest_document(file)
       return {"status": "ok"}
   
   @app.get("/health")
   def api_health():
       return rag.health.check_health()
   ```

5. **Caching:**
   ```python
   from functools import lru_cache
   
   @lru_cache(maxsize=100)
   def cached_query(query: str):
       """Cache recent queries."""
       return rag.query(query)
   ```

6. **Advanced Logging:**
   - Structured logging to file (JSONL format)
   - Query analytics (popular queries, latencies)
   - Retrieval effectiveness metrics
   - A/B testing framework for model changes

**Success Metrics:**
- Reranking improves top-1 accuracy by 15%+
- Multi-turn queries maintain coherent context
- Streaming reduces TTFR (Time To First Response) by 40%
- API handles 10 concurrent requests
- Query cache hit rate > 30% for typical usage
- System remains stable for 24h continuous operation

**Code Scope:** ~600 additional lines (reranking + API + conversation + caching)

---

### 12.5 Phase 5+: Beyond MVP (Future)

**Optional enhancements after core system is stable:**

- **Fine-tuning:** Fine-tune qwen3:14b on your domain-specific documents
- **Knowledge Graph:** Build entity relationships from documents
- **Hybrid Search:** Combine semantic + BM25 keyword search
- **Query Expansion:** Rewrite queries for better retrieval
- **Multi-language:** Support non-English documents
- **Batch Analysis:** Process large document sets with progress tracking
- **Export Reports:** Generate markdown/PDF reports with findings
- **RAG Evaluation:** Automated benchmarking (BLEU, ROUGE, LLM judges)
- **Document Relationships:** Show how documents cite/reference each other

---

## Part 13: Streamlit Implementation Details

### 13.1 Why Streamlit for This Project?

| Aspect | Streamlit | FastAPI + React | Flask + HTML |
|--------|-----------|-----------------|-------------|
| **Setup Time** | 5 minutes ⚡ | 1-2 weeks | 1-2 weeks |
| **Code** | 100% Python | Python + JavaScript | Python + HTML/JS |
| **Real-time Updates** | Native (st.rerun) | WebSocket required | Polling |
| **LLM Integration** | Built-in patterns | Manual setup | Manual setup |
| **Caching** | @st.cache_resource | Manual Redis/etc | Manual |
| **Deployment** | Streamlit Cloud / Docker | Any server | Any server |
| **Learning Curve** | Hours | Days-weeks | Days |
| **Performance** | Good for <100 concurrent | Excellent | Good |

**Verdict:** Streamlit is perfect for a local, single-user RAG system on your M4 Mac. If you later need multi-user or need to deploy to many users, you can refactor to FastAPI + React.

### 13.2 Streamlit Architecture

```
┌─────────────────────────────────────────┐
│     Streamlit Frontend (Browser)        │
│  ├─ 01_query.py (Chat-like interface)  │
│  ├─ 02_ingest.py (File uploader)       │
│  ├─ 03_inspect.py (System dashboard)   │
│  └─ 04_settings.py (Configuration)     │
└────────────┬────────────────────────────┘
             │ Session state / Callbacks
             ▼
┌─────────────────────────────────────────┐
│   Streamlit Backend (Python Runtime)    │
│  ├─ streamlit_app.py (main router)      │
│  ├─ components.py (reusable widgets)    │
│  └─ @st.cache_resource decorators       │
└────────────┬────────────────────────────┘
             │ Function calls
             ▼
┌─────────────────────────────────────────┐
│   RAG Core (Shared with CLI)            │
│  ├─ core/ingester.py                    │
│  ├─ core/retriever.py                   │
│  └─ core/generator.py                   │
└────────────┬────────────────────────────┘
             │ Ollama / Local models
             ▼
┌─────────────────────────────────────────┐
│   Local Services                        │
│  ├─ Ollama (http://localhost:11434)     │
│  ├─ ChromaDB (990 Pro SSD)              │
│  └─ Models (qwen3, llama3.2-vision)     │
└─────────────────────────────────────────┘
```

### 13.3 Session State Management

```python
# Persistent across reruns
if 'rag_system' not in st.session_state:
    st.session_state.rag_system = load_rag_system()

if 'conversation' not in st.session_state:
    st.session_state.conversation = []

if 'current_model' not in st.session_state:
    st.session_state.current_model = "qwen3:14b"

# Modifications trigger rerun
st.session_state.conversation.append(new_exchange)
st.rerun()  # Re-execute entire app with updated state
```

### 13.4 Custom Components

```python
# components.py

import streamlit as st

def render_source_card(source: Dict, index: int):
    """Reusable source card component."""
    with st.container(border=True):
        cols = st.columns([1, 3, 1])
        with cols[0]:
            st.metric("Rank", index)
        with cols[1]:
            filename = source['document'].split('/')[-1]
            st.write(f"**{filename}** [{source['type'].upper()}]")
            st.caption(f"Similarity: {source['relevance']}")
        with cols[2]:
            st.write(f"📋 {source['type']}")

def render_conversation_message(role: str, content: str):
    """Render chat message."""
    with st.chat_message(role):
        st.markdown(content)

def render_metric_cards(metrics: Dict):
    """Render metrics row."""
    cols = st.columns(len(metrics))
    for col, (label, value) in zip(cols, metrics.items()):
        with col:
            st.metric(label, value)

def render_progress_ingestion(documents: List[str]):
    """Show progress during batch ingestion."""
    progress_bar = st.progress(0)
    status = st.empty()
    
    for i, doc in enumerate(documents):
        # Process...
        progress_bar.progress((i + 1) / len(documents))
        status.text(f"Processing: {doc}")
    
    st.success("✅ Complete")
```

### 13.5 Performance Optimization for Streamlit

**1. Model Caching (Essential)**

```python
@st.cache_resource
def load_rag_system():
    """Load RAG once, not on every rerun."""
    from rag_pipeline import UniversalMultimodalRAG
    return UniversalMultimodalRAG("config.yaml")

# Without caching: RAG reloads every button click (slow!)
# With caching: RAG persists across reruns (fast)
```

**2. Query Caching**

```python
@st.cache_data(ttl=3600)  # Cache for 1 hour
def cached_query(query: str):
    rag = st.session_state.rag_system
    return rag.query(query)

# Identical queries within 1 hour return cached result
# Saves LLM inference (typically 1-3s)
```

**3. Lazy Loading of Heavy Components**

```python
if st.session_state.inspect_tab:
    # Only load health checks if tab is active
    health = st.session_state.rag_system.health.check_health()
    st.write(health)
```

### 13.6 Deployment Options

**Local Only (M4 Mac):**
```bash
streamlit run streamlit_app.py
# Access at http://localhost:8501
```

**Share with Ngrok (Tunnel):**
```bash
streamlit run streamlit_app.py --logger.level=error
# In another terminal:
ngrok http 8501
# Share URL with others
```

**Streamlit Cloud (Free Tier):**
```bash
# Push to GitHub, connect to Streamlit Cloud
# WARNING: Only use for small/non-sensitive data
# Your documents would be uploaded to Streamlit's servers
```

**Docker (For Production):**
```dockerfile
FROM python:3.11-slim

WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt

COPY . .

CMD ["streamlit", "run", "streamlit_app.py"]
```

```bash
docker build -t rag-app .
docker run -p 8501:8501 -v /Volumes/990Pro:/data rag-app
```

### 13.7 Troubleshooting Streamlit Issues

**Issue: App reruns too frequently**
```python
# Use st.session_state to prevent reruns
if st.button("Query"):
    st.session_state.should_query = True

if st.session_state.get('should_query', False):
    result = rag.query(query)
    st.session_state.should_query = False
```

**Issue: Large file uploads fail**
```python
# Configure Streamlit
# ~/.streamlit/config.toml
[client]
maxUploadSize = 200  # MB

[server]
maxUploadSize = 200
```

**Issue: Model loads slowly on each query**
```python
# Already solved by @st.cache_resource
# But if you need to force reload:
st.cache_resource.clear()  # Clear cache
st.rerun()
```

**Issue: Out of memory on Streamlit Cloud**
```
# Streamlit Cloud has limited memory
# Keep large models local on M4 Mac
# Only use Streamlit Cloud for simple UI + REST API calls
```

---

## Appendix A: Key References & Resources

### Papers & Benchmarks
- "Multimodal RAG: Towards Generalist VLMs for Context-Aware Retrieval" - Multiple modalities, 2024
- Qwen3-VL embedding benchmarks: MTEB scores for cross-modal tasks
- ChromaDB documentation: Embedding persistence

### Tools & Libraries
- **Unstructured.io:** https://unstructured.io
- **LlamaParse:** https://cloud.llamaindex.ai
- **ChromaDB:** https://docs.trychroma.com
- **LangChain:** https://langchain.com
- **Ollama:** https://ollama.ai
- **Streamlit:** https://streamlit.io (Docs: https://docs.streamlit.io)
- **Streamlit Multipage:** https://docs.streamlit.io/get-started/tutorials/create-an-app/multipage-apps

### Optimization Resources
- M4 GPU optimization: Apple Metal Performance Guide
- Vector database scaling: https://qdrant.tech/documentation
- LLM quantization: GPTQ, AWQ formats
- Streamlit Performance: https://docs.streamlit.io/develop/concepts/architecture/caching
- Streamlit Session State: https://docs.streamlit.io/develop/api-reference/session-state

---

## Appendix B: Quick Reference Commands

```bash
# Ollama commands
ollama list                    # Show installed models
ollama pull MODEL_NAME         # Download model
ollama run MODEL_NAME          # Interactive chat
ollama serve                   # Start server

# Python commands
python -c "from ollama import Client; print(Client().list())"
python rag_pipeline.py         # Run RAG system
python -m pdb rag_pipeline.py  # Debug

# Monitoring
watch -n 1 'ps aux | grep ollama'   # Monitor processes
du -sh /Volumes/990Pro/*             # Check storage usage
```

---

## Appendix C: Example Ingestion Output

```
🚀 Starting ingestion from /Documents/knowledge_base
📄 Parsing quarterly_report_2024.pdf...
  ├─ Processing text chunks... (245 chunks)
  ├─ Summarizing tables... (8 tables)
  ├─ Describing images... (3 charts)
  ├─ Creating 256 vectors...
  ✅ Ingested: 256 vectors

📄 Parsing sales_data.xlsx...
  ├─ Processing text chunks... (5 chunks)
  ├─ Summarizing tables... (12 tables)
  ├─ Creating 17 vectors...
  ✅ Ingested: 17 vectors

📄 Parsing market_analysis.md...
  ├─ Processing text chunks... (87 chunks)
  ├─ Summarizing tables... (2 tables)
  ├─ Creating 89 vectors...
  ✅ Ingested: 89 vectors

📚 Ingestion Summary:
   Total documents: 3
   Total vectors: 362
   Total time: 2m 43s
   Storage used: 45MB
```

## Appendix D: Example Query Output

```
Query: "What was the revenue trend in 2024?"

🤖 Assistant:
In 2024, revenue showed consistent growth across all regions:
- Q1: $2.1M (baseline)
- Q2: $2.8M (+33%)
- Q3: $5.2M (+86%)
- Q4: $8.5M (+63%)

This represents a 305% increase from Q1 to Q4, driven primarily by 
expansion in the West region and successful product launches.

📌 Sources:
  - quarterly_report_2024.pdf [table] (98%)
    └ Q1-Q4 revenue breakdown by region
  - quarterly_report_2024.pdf [table] (96%)
    └ Regional performance metrics
  - market_analysis.md [text] (84%)
    └ Analysis of growth factors and market conditions

⏱️  Processing time: 4,523ms
🎯 Confidence: 94%
```

---

**Document Version:** 1.0  
**Last Updated:** May 2026  
**Status:** Ready for Implementation