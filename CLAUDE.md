# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Resume Intelligence is a Next.js 15 application that analyzes resumes against job descriptions using a LangGraph-based AI pipeline. It generates ATS scores, identifies skill gaps, and produces optimized resumes and cover letters.

## Commands

```bash
npm run dev      # Start development server with Turbopack
npm run build    # Production build
npm run lint     # Run ESLint
npm run format   # Format code with Prettier
```

## Architecture

### LangGraph Pipeline (`lib/langgraph/`)

The core analysis runs through a multi-stage pipeline defined in `lib/langgraph/graph.ts`:

1. **Parsing** - `parseResume`, `parseCoverLetter`, `ingestJd`
2. **Analysis** - `detectFakeJd`, `splitMultiRole` (multi-role JD detection)
3. **Matching** - `matchResumeJd` (skill/experience alignment)
4. **Scoring** - `scoreAtsConservative`, `scoreAtsAggressive`
5. **Risks** - `analyzeRisks` (gaps, red flags)
6. **Generation** - `rewriteResume`, `generateCoverLetter`
7. **Validation** - `validateOutput` (with retry loop up to 3 attempts)

Each node is implemented in `lib/langgraph/nodes/` and shares state defined in `lib/langgraph/state.ts` (GraphState interface). The pipeline uses conditional edges (`lib/langgraph/edges.ts`) for fake JD halting and validation retries.

### LLM Client (`lib/llm/`)

- `client.ts` - Provider-agnostic LLM client using OpenAI SDK with configurable `baseURL`
- `models.ts` - Task-to-model mapping for temperature/maxTokens/timeout defaults
- `prompts/` - Structured prompts for each pipeline node
- `mockResponses.ts` - Mock mode when `USE_MOCK_LLM=true`

The client uses the `openai` npm package with a configurable `baseURL`, supporting any OpenAI-compatible endpoint (OpenAI, Gemini, Anthropic, Ollama, etc.). Provider config (URL, API key, model name) is collected at runtime via the upload page UI and stored in `llmConfigStore`. All LLM functions accept a `providerConfig: LLMProviderConfig` parameter. The config flows through `GraphState.llmConfig` to every pipeline node.

### State Management (`stores/`)

Four Zustand stores with selectors:
- `documentStore.ts` - Input files and user options
- `analysisStore.ts` - Pipeline progress and results
- `versionStore.ts` - Resume version history
- `llmConfigStore.ts` - Runtime LLM provider config (baseUrl, apiKey, modelName)

### ATS Scoring (`lib/ats/scoringModels.ts`)

Two scoring models:
- **Conservative** - Higher keyword weight (0.35), 75% threshold
- **Aggressive** - Higher experience relevance weight (0.25), 60% threshold

System-specific rules for Workday, Greenhouse, Lever, and generic ATS.

### Type System (`types/`)

Central type exports in `types/index.ts`:
- `resume.ts` - ParsedResume, GeneratedResume, etc.
- `jd.ts` - ParsedJobDescription, JdQualityAssessment
- `analysis.ts` - MatchingAnalysis, AtsScores, RiskAnalysis
- `graph.ts` - GraphState, ValidationResult, GraphError

### API Routes (`app/api/`)

- `/api/analyze` - Main pipeline execution endpoint
- `/api/parse` - Document parsing
- `/api/export` - PDF generation
- `/api/scrape` - URL content extraction
- `/api/generate` - Content generation

### Page Routes

- `/` - Landing page
- `/upload` - Document upload and options
- `/analyze` - Results dashboard
- `/editor` - Resume/cover letter editor with diff view

## Environment Variables

Optional in `.env`:
```
USE_MOCK_LLM=true  # Enable mock mode (bypasses LLM calls)
```

LLM provider configuration (URL, API key, model name) is collected at runtime via the upload page UI — no environment variables required for provider config.

## Key Patterns

- Path alias: `@/*` maps to project root
- UI components use Radix UI primitives with Tailwind
- PDF parsing via `pdf-parse` (Node.js compatible, see `lib/parsers/pdfParser.ts`)
- PDF generation via `pdf-lib` (see `app/api/export/route.ts`)
- URL scraping in `lib/parsers/urlScraper.ts`
- Strict TypeScript config with `noUncheckedIndexedAccess` enabled
