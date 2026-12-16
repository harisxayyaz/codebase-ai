# Codebase AI

Chat with any public GitHub repository. Paste a repo URL, and Codebase AI indexes the code and answers questions about it in plain English using retrieval-augmented generation (RAG).

**Live demo:** https://codebase-ai.vercel.app

## How it works

1. **Ingest.** The server clones the repository, walks the file tree and keeps source files (`.js`, `.ts`, `.jsx`, `.tsx`, `.py`, `.java`, `.json`, `.md`). It skips `node_modules`, `.git`, and files that are very large or very small.
2. **Chunk.** Each file is split into 1,000-character chunks, tagged with its file path and chunk index.
3. **Embed.** Chunks are embedded in batches of 50 with OpenAI `text-embedding-3-small` and stored in Supabase Postgres.
4. **Retrieve.** The question is embedded with the same model. A Postgres function, `match_code_chunks`, returns the 30 most similar chunks for that repository.
5. **Answer.** The chunks and the question go to `gpt-4.1-mini` at temperature 0, with an instruction to answer from the context only or say it does not know. Each exchange is saved as chat history for the repository.

## Stack

- Next.js 16 (App Router), React 19, TypeScript
- Tailwind CSS and Radix UI components
- OpenAI API for embeddings and chat completions
- Supabase (Postgres) for repositories, code chunks, embeddings and chat history
- simple-git for cloning repositories
- Deployed on Vercel

## API routes

| Route | Purpose |
| --- | --- |
| `POST /api/upload-repo` | Clone, chunk, embed and store a repository |
| `POST /api/ask` | Answer a question about an indexed repository |
| `/api/repos` | List indexed repositories |
| `/api/chats/[repoId]` | Chat history for one repository |

## Run locally

```bash
git clone https://github.com/harisxayyaz/codebase-ai.git
cd codebase-ai
npm install
```

Create a `.env.local` file:

```bash
OPENAI_API_KEY=your-openai-key
NEXT_PUBLIC_SUPABASE_URL=your-supabase-project-url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-supabase-anon-key
```

Your Supabase project needs three tables (`repos`, `code_chunks`, `repo_chats`) and the `match_code_chunks` function for similarity search.

```bash
npm run dev
```

Then open http://localhost:3000.

## Roadmap

Planned for version 2:

- Structure-aware chunking, hybrid search (vector plus full-text) and reranking
- An agent with tools (search code, read file, list files) in place of single-shot retrieval
- Answers that cite file and line
- An evaluation set with retrieval and answer-quality metrics, run in CI
- Docker, CI/CD and deployment on AWS

## Author

Built by [Haris Ayyaz](https://www.linkedin.com/in/harisxayyaz/) · [Portfolio](https://harisayyaz.vercel.app/)
