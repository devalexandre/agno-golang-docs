# agno-go port backlog

This file lists what the documentation describes for upstream Agno (Python) but agno-go does not
have yet, or has only in part. It was built from the gaps recorded while the site was rewritten
for Go. Pages for features that Go lacks were removed from the site. You can recover the original
Python page from inside `webdoc` with:

```bash
git show HEAD:<path>          # for example: git show HEAD:workflows/hitl/overview.mdx
```

Each entry gives the priority, the status (**Missing**: Go has nothing yet; **Partial**: Go has
part of it), the original page path and the agno-python module. Entries are grouped by area and
sorted high, medium, low within each area. A feature can appear in more than one area (for
example, team chat history), because each area recorded it from its own pages.

This file is not part of the site navigation.

## Core (agents, input/output, context, dependencies, hooks)

- **high**: Structured input (`input_schema`) on Team. Missing. `input-output/structured-input/team.mdx`. `agno.team.Team(input_schema=...)`
- **high**: Structured output (`output_schema`) on Team. Missing. `input-output/structured-output/team.mdx`. `agno.team.Team(output_schema=...)`
- **high**: Dependencies set on AgentConfig (`Dependencies`, `AddDependenciesToContext`). The fields exist but are never read; only the run options `WithDependencies` / `WithAddDependenciesToContext` work. Partial. `dependencies/agent/overview.mdx`. `agno.agent.Agent(dependencies=..., add_dependencies_to_context=...)`
- **high**: Tools that read dependencies or the run context (RunContext / agent injected into tool functions). Go tools get `context.Background()`. Missing. `dependencies/agent/access-dependencies-in-tool.mdx`. `agno.run.RunContext`, tool params `run_context` / `agent`
- **high**: Typed streaming events (`stream_events`, RunEvent: RunStarted, ToolCallStarted, ReasoningStep, Memory/Hook events, CustomEvent). `Agent.RunStream` streams only text bytes (AgentOS SSE has some events). Partial. `agents/running-agents.mdx`. `agno.run.agent.RunEvent` / `RunOutputEvent`
- **medium**: Callable dependencies resolved at run time (`agent.DependencyManager` exists with resolvers but is not wired into Agent). Partial. `dependencies/agent/add-dependencies-run.mdx`. `agno.agent` dependencies with callables
- **medium**: Team dependencies (run option, context, tool access, references). Missing. `dependencies/team/overview.mdx`. `agno.team.Team(dependencies=...)`
- **medium**: Team pre/post hooks. Missing. `hooks/usage/team/input-validation-pre-hook.mdx`. `agno.team.Team(pre_hooks=..., post_hooks=...)`
- **medium**: Team context engineering (datetime, name, additional_context, expected_output, system_message, max_tool_calls_from_history on TeamConfig). Missing. `context/team/overview.mdx`. `agno.team.Team` context params
- **medium**: Instructions as a function, a list, or dynamic per run (Go `Instructions` is a fixed string). Partial. `context/agent/dynamic-instructions.mdx`. `agno.agent.Agent(instructions=callable)`
- **medium**: Few-shot learning with `additional_input` messages. Missing. `context/agent/few-shot-learning.mdx`. `agno.agent.Agent(additional_input=...)`
- **medium**: Custom logging configuration (`configure_agno_logging`, `log_info`); Go uses `log.Printf` and terminal panels with no hook. Missing. `custom-logging.mdx`. `agno.utils.log.configure_agno_logging`
- **medium**: RunStream parity with Run: media options, dependencies/session state in context, OutputSchema parsing, retries and knowledge filters are ignored by `RunStream` / `RunStreamWithResponse`. Partial. `agents/running-agents.mdx`. `agno.agent.Agent.run(stream=True)`
- **medium**: Native structured outputs / `use_json_mode` (Go is prompt-based JSON only). Partial. `input-output/structured-output/agent.mdx`. `agno.agent.Agent(use_json_mode=...)`, model structured outputs
- **medium**: Media in run output (images, audio, video in RunResponse; TODO in `models.RunResponse`). Partial. `input-output/multimodal.mdx`. `agno.run.agent.RunOutput` images/audio/videos
- **low**: Location context from geolocation (Go `AddLocationToContext` only adds the TimezoneIdentifier). Partial. `context/agent/location-instructions.mdx`. `agno.agent.Agent(add_location_to_context=True)`
- **low**: Per-run `output_schema` override. Missing. `input-output/structured-output/agent.mdx`. `agno.agent.Agent.run(output_schema=...)`
- **low**: `add_instruction_tags`, list instructions, `add_knowledge_to_context` in the user message. Partial. `context/agent/overview.mdx`. `agno.agent.Agent` context params
- **low**: `debug_level` / `AGNO_DEBUG` env var. Partial. `agents/debugging-agents.mdx`. `agno.agent.Agent(debug_level=2)`
- **low**: Framework comparison benchmarks (Python numbers removed; the Go page shows `eval.NewPerformanceEval`). Partial. `performance.mdx`. `cookbook/evals/performance`

## Teams

- **high**: Coordinate mode where the leader picks members and writes a sub-task for each (delegate tool). In Go the plan is generated but discarded; every member gets the full prompt, in order. Partial. `teams/delegation.mdx`. `agno.team.Team` coordinate / `delegate_task_to_member`
- **high**: Chat history in the leader context (`AddHistoryToMessages` / `NumHistoryRuns` exist but are unused; stored messages are never added to prompts). Partial. `teams/running-teams.mdx`. `agno.team.Team(add_history_to_context=, num_history_runs=)`
- **high**: Real token streaming and stream events (TeamRunContent, tool calls, member events, `stream_member_events`). Go `RunStream` chunks the final answer after the run. Partial. `teams/usage/streaming.mdx`. `agno.team.Team.run(stream=True, stream_events=True)`
- **medium**: Nested teams (a Team as a member of another Team). `TeamConfig.Members` is `[]*agent.Agent`. Missing. `teams/overview.mdx`. `agno.team.Team(members=[..., Team(...)])`
- **medium**: Tasks mode (`TeamMode.tasks`, `max_iterations`, task list loop). Missing. `teams/delegation.mdx`. `agno.team.mode.TeamMode.tasks`
- **medium**: Model inheritance: members without a model use the team model (Go `agent.NewAgent` errors on a nil Model). Missing. `teams/building-teams.mdx`. `agno.team.Team`
- **medium**: Team-level tools, knowledge and reasoning for the leader (`TeamConfig.Tools` exists but is unused). Missing. `teams/building-teams.mdx`. `agno.team.Team(tools=, knowledge=, reasoning=)`
- **medium**: Per-run user_id/session_id, images/files input, output_schema for teams. Missing. `teams/running-teams.mdx`. `agno.team.Team.run(user_id=, session_id=, images=, output_schema=)`
- **medium**: `member_responses` and metrics on the team run output. Missing. `teams/running-teams.mdx`. `agno.run.team.TeamRunOutput`
- **medium**: Team HITL over AgentOS: `POST /teams/{id}/runs` goes through `RunStreamWithOptions`, which drops the PAUSED status; `/resume` is event replay, not ContinueRun. Partial. `teams/running-teams.mdx`. `agno.os` team `continue_run`
- **low**: `determine_input_for_members` / `respond_directly` / `delegate_to_all_members` legacy flags and structured input to members. Missing. `teams/delegation.mdx`. `agno.team.Team`
- **low**: Callable factories for members/tools/knowledge and their caching. Missing. `teams/building-teams.mdx`. `agno.team.Team` callable members
- **low**: Async API and concurrent members in coordinate mode (Go: Async only in collaborate mode). Partial. `teams/running-teams.mdx`. `agno.team.Team.arun`
- **low**: `print_response`, `cli_app`, `debug_level`, `AGNO_DEBUG` for teams. Missing. `teams/debugging-teams.mdx`. `agno.team.Team.print_response` / `cli_app`
- **low**: Pre/post hooks on teams. Missing. `teams/running-teams.mdx`. `agno.team.Team(pre_hooks=, post_hooks=)`
- **low**: HITL pauses in collaborate mode with `Async: true` (pauses are not detected in concurrent member runs). Partial. `teams/human-in-the-loop.mdx`. `agno.team.Team` `continue_run`

## Workflows

- **high**: Human-in-the-loop in workflows (step confirmation, user input, router/condition/loop/steps pauses, HITL error handling, `continue_run`). Missing. `workflows/hitl/overview.mdx`. `agno.workflow` (Step `requires_confirmation` / `requires_user_input`, `workflow.continue_run`)
- **high**: HITL pause on Step. Missing. `workflows/hitl/step.mdx`. `agno.workflow.step.Step`
- **high**: Early stop: `StepOutput(stop=True)` ends the workflow successfully from any step (Go only has errors, Condition, or a function workflow). Missing. `workflows/early-stop.mdx`. `agno.workflow.types.StepOutput.stop`
- **high**: Agent/team steps receive the workflow input plus the previous step content (Go agent steps only get the original message; the docs show the function-step workaround). Partial. `workflows/building-workflows.mdx`. `agno.workflow.step.Step` (agent executor input building)
- **high**: Steps group usable inside workflows and containers. Go `*v2.Steps` exists but workflows/containers reject it. Partial. `workflows/workflow-patterns/grouped-steps-workflow.mdx`. `agno.workflow.steps.Steps`
- **medium**: HITL pause on Router. Missing. `workflows/hitl/router.mdx`. `agno.workflow.router.Router`
- **medium**: HITL pause on Condition. Missing. `workflows/hitl/condition.mdx`. `agno.workflow.condition.Condition`
- **medium**: HITL pause on Loop. Missing. `workflows/hitl/loop.mdx`. `agno.workflow.loop.Loop`
- **medium**: HITL error handling / retry-or-skip decisions by the user. Missing. `workflows/hitl/error-handling.mdx`. `agno.workflow` (on_error with HITL)
- **medium**: Conversational workflows: WorkflowAgent decides to answer from history or run the workflow; workflow history in context. Missing. `workflows/conversational-workflows.mdx`. `agno.workflow.agent.WorkflowAgent`
- **medium**: Background execution in the library (`arun(background=True)` + polling `get_run`). Go only has goroutines and AgentOS `background=true`. Partial. `workflows/background-execution.mdx`. `agno.workflow.Workflow.arun(background=True)`
- **medium**: Router `step_choices`: selector returning Step objects or lists of steps, dynamic inspection, nested selection (Go routes only by returned string name). Partial. `workflows/usage/router-with-step-choices.mdx`. `agno.workflow.router.Router(choices=..., selector=...)`
- **medium**: Structured input/output per step (agent `output_schema` flowing as typed content). Go agent steps return text only. Partial. `workflows/usage/structured-io-at-each-step-level.mdx`. `agno.workflow.step.Step` + `Agent(output_schema)`
- **medium**: Container events (Parallel/Condition/Loop/Router/Steps started/completed, loop iteration events) are declared in Go but never emitted. Partial. `workflows/running-workflows.mdx`. `agno.run.workflow` events
- **medium**: Session-level workflow features: workflow DB, `session_state` shared across steps, run history, telemetry. Go has only the Storage interface (no implementation) and WorkflowSessionState is not exposed to steps. Partial. `workflows/running-workflows.mdx`. `agno.workflow.Workflow(db=..., session_state=...)`
- **low**: HITL pause on a Steps group. Missing. `workflows/hitl/steps.mdx`. `agno.workflow.steps.Steps`
- **low**: Early stop usage example. Missing. `workflows/usage/early-stop-workflow.mdx`. `agno.workflow.types.StepOutput.stop`
- **low**: WorkflowAgent basic example. Missing. `workflows/usage/basic-workflow-agent.mdx`. `agno.workflow.agent.WorkflowAgent`
- **low**: Router dynamic selector over step_choices. Partial. `workflows/usage/examples/router-choices/dynamic-selector.mdx`. `agno.workflow.router.Router`
- **low**: Router nested selector (list of steps as one choice). Partial. `workflows/usage/examples/router-choices/nested-selector.mdx`. `agno.workflow.router.Router`
- **low**: Router string selector over a choices list (equivalent exists via WithRoute names; page merged into branching-workflow). Partial. `workflows/usage/examples/router-choices/string-selector.mdx`. `agno.workflow.router.Router`
- **low**: Event storage (`store_events`) on the run output. Go `WithEventStorage` only skips events; StoreEvents is a TODO no-op. Partial. `workflows/usage/store-events-and-events-to-skip-in-a-workflow.mdx`. `agno.workflow.Workflow(store_events, events_to_skip)`
- **low**: Async execution and async streaming. Partial. `workflows/running-workflows.mdx`. `agno.workflow.Workflow.arun`
- **low**: Cancel a workflow run by run ID in the library (Go: context cancellation only). Partial. `workflows/usage/workflow-cancellation.mdx`. `agno.workflow.Workflow.cancel_run`

## Models

- **high**: AWS Bedrock tool calling (Converse toolConfig) and image/document input. Partial. `models/providers/cloud/aws-bedrock/usage/tool-use.mdx`. `agno.models.aws.AwsBedrock`
- **high**: Anthropic extended thinking, prompt caching, betas (code execution, web fetch/search, skills, context management, files API), native structured outputs / strict tools. Partial. `models/providers/native/anthropic/usage/prompt-caching.mdx`. `agno.models.anthropic.Claude`
- **high**: Gemini grounding/Google Search, URL context, file search, image generation/editing, Imagen tool, thinking budget, context caching, Files API/GCS/S3 uploads. Partial. `models/providers/native/google/usage/grounding.mdx`. `agno.models.google.Gemini`
- **high**: Ollama image input (vision models): the client never sends `Message.Images`. Partial. `models/providers/local/ollama/usage/image-agent.mdx`. `agno.models.ollama.Ollama`
- **medium**: Response caching (`cache_response`). Missing. `models/cache-response.mdx`. `agno.models.base.Model` cache_response
- **medium**: Claude on AWS Bedrock as a dedicated model. Partial. `models/providers/cloud/aws-claude/overview.mdx`. `agno.models.aws.Claude`
- **medium**: Azure AI Foundry model inference. Missing. `models/providers/cloud/azure-ai-foundry/overview.mdx`. `agno.models.azure.AzureAIFoundry`
- **medium**: Claude on Vertex AI. Missing. `models/providers/cloud/vertexai-claude/overview.mdx`. `agno.models.vertexai.Claude`
- **medium**: OpenAI audio output and image generation (`MessageResponse.AudioOutput` / `ImageOutput` never filled). Partial. `models/providers/native/openai/completion/usage/audio-output-agent.mdx`. `agno.models.openai.OpenAIChat`
- **medium**: OpenAI Responses built-in tools (web search, file search, code interpreter, image generation), deep research, background mode. Partial. `models/providers/native/openai/responses/usage/websearch-builtin-tool.mdx`. `agno.models.openai.OpenAIResponses`
- **medium**: Native structured-output modes per provider (Go agent OutputSchema is prompt-based only). Partial. `models/compatibility.mdx`. `agno.models.base` supports_native_structured_outputs
- **low**: xAI live search (`search_parameters`). Partial. `models/providers/native/xai/usage/live-search-agent.mdx`. `agno.models.xai.xAI`
- **low**: Groq transcription/translation agents and browser search. Partial. `models/providers/gateways/groq/usage/transcription-agent.mdx`. `agno.models.groq` / `agno.tools`
- **low**: Mistral native SDK client and OCR/document features. Partial. `models/providers/native/mistral/usage/image-ocr-with-structured-output.mdx`. `agno.models.mistral.MistralChat`
- **low**: Native Cohere v2 client (Go uses the compatibility endpoint). Partial. `models/providers/native/cohere/overview.mdx`. `agno.models.cohere.Cohere`
- **low**: In-process LiteLLM SDK model (Go only supports the proxy). Partial. `models/providers/gateways/litellm/overview.mdx`. `agno.models.litellm.LiteLLM`

## Tools and integrations

- **high**: HackerNews toolkit usable by an agent (`tools.HackerNewsTools` exists but does not implement `toolkit.Tool`). Partial. `tools/toolkits/search/hackernews.mdx`. `agno.tools.hackernews`
- **high**: Full DuckDuckGo web search (Go `DuckDuckGoTool` only hits the autocomplete endpoint; `DuckDuckGoTools` is not a `toolkit.Tool`). Partial. `tools/toolkits/search/duckduckgo.mdx`. `agno.tools.duckduckgo`
- **high**: GitHub toolkit usable by an agent (`tools.GitHubTool` lacks `GetDescriptionOfMethod`). Partial. `tools/toolkits/others/github.mdx`. `agno.tools.github`
- **high**: Exceptions that steer the run (RetryAgentRun / StopAgentRun): `exceptions.NewRetryAgentRun` / `NewStopAgentRun` exist but the agent loop never checks them. Partial. `tools/exceptions.mdx`. `agno.exceptions`
- **high**: Tool call limit: `AgentConfig.ToolCallLimit` is stored but never enforced. Partial. `tools/tool-call-limit.mdx`. `agno.agent` (tool_call_limit)
- **medium**: WebSearchTools (one search toolkit over several engines). Missing. `tools/toolkits/search/websearch.mdx`. `agno.tools.websearch`
- **medium**: WhatsApp toolkit (Go `WhatsAppTool` only simulates sending). Partial. `tools/toolkits/social/whatsapp.mdx`. `agno.tools.whatsapp`
- **medium**: Google Calendar toolkit (Go `GoogleCalendarTool` returns simulated events). Partial. `tools/toolkits/others/googlecalendar.mdx`. `agno.tools.googlecalendar`
- **medium**: Google Maps toolkit. Missing. `tools/toolkits/others/google-maps.mdx`. `agno.tools.google_maps`
- **medium**: Team-level tools: `TeamConfig.Tools` is accepted but the leader never uses it. Partial. `tools/usage/team-with-custom-tools.mdx`. `agno.team` (tools)
- **medium**: Discord bot interface (serve agents as a Discord bot). Missing. `integrations/discord/overview.mdx`. `agno.integrations.discord`
- **medium**: YFinance company info, fundamentals, news (`GetCompanyInfo` returns the quote only). Partial. `tools/toolkits/others/yfinance.mdx`. `agno.tools.yfinance`
- **medium**: Toolkit instructions added to the system prompt automatically (`AddInstructions` is never read by the agent). Partial. `tools/reasoning_tools/reasoning-tools.mdx`. `agno.tools.toolkit` (add_instructions)
- **low**: Google BigQuery toolkit. Missing. `tools/toolkits/database/google-bigquery.mdx`. `agno.tools.google_bigquery`
- **low**: Pandas toolkit. Missing. `tools/toolkits/database/pandas.mdx`. `agno.tools.pandas`
- **low**: Python code execution toolkit. Missing. `tools/toolkits/local/python.mdx`. `agno.tools.python`
- **low**: Azure OpenAI tools (image generation). Missing. `tools/toolkits/models/azure-openai.mdx`. `agno.tools.models.azure_openai`
- **low**: Gemini tools (image/video generation; Nano Banana covers Gemini images only). Partial. `tools/toolkits/models/gemini.mdx`. `agno.tools.models.gemini`
- **low**: Groq tools (transcription/translation/TTS). Missing. `tools/toolkits/models/groq.mdx`. `agno.tools.models.groq`
- **low**: Morph tools (code editing). Missing. `tools/toolkits/models/morph.mdx`. `agno.tools.models.morph`
- **low**: Nebius tools (image generation). Missing. `tools/toolkits/models/nebius.mdx`. `agno.tools.models.nebius`
- **low**: Composio tools. Missing. `tools/toolkits/others/composio.mdx`. `composio_agno`
- **low**: MLX Transcribe toolkit. Missing. `tools/toolkits/others/mlx-transcribe.mdx`. `agno.tools.mlx_transcribe`
- **low**: MoviePy video tools. Missing. `tools/toolkits/others/moviepy.mdx`. `agno.tools.moviepy_video`
- **low**: OpenCV tools. Missing. `tools/toolkits/others/opencv.mdx`. `agno.tools.opencv`
- **low**: Team usage examples with tools and tool hooks. Partial. `tools/usage/team-with-tool-hooks.mdx`. `agno.team`
- **low**: Async tools (Go tools may take a `context.Context` but receive `context.Background()`). Partial. `tools/async-tools.mdx`. `agno.tools` (async functions)
- **low**: Memori memory integration. Missing. `integrations/memory/memori.mdx`. `memori`
- **low**: Scenario testing integration. Missing. `integrations/testing/overview.mdx`. `scenario` (langwatch)
- **low**: Browserbase browser control (navigate, page content); Go only manages sessions. Partial. `tools/toolkits/web-scrape/browserbase.mdx`. `agno.tools.browserbase`
- **low**: YouTube captions and video data (Go only searches videos). Partial. `tools/toolkits/others/youtube.mdx`. `agno.tools.youtube`
- **low**: Crawl4AI integration (Go `Crawl4AITool` fetches and parses HTML itself). Partial. `tools/toolkits/web-scrape/crawl4ai.mdx`. `agno.tools.crawl4ai`
- **low**: Scavio TikTok and Instagram tools. Partial. `tools/toolkits/search/scavio.mdx`. `agno.tools.scavio`

## Knowledge

- **high**: Unified `Knowledge.insert` / `insert_many` API (path/url/text, reader and chunking_strategy wiring, include/exclude globs, skip_if_exists, metadata on load). Partial. `knowledge/concepts/filters/filtering-on-load.mdx`. `agno.knowledge.knowledge.Knowledge.insert`
- **high**: Agentic knowledge filters (the model chooses filters). Missing. `knowledge/concepts/filters/agentic-filtering.mdx`. `agno.agent.Agent.enable_agentic_knowledge_filters`
- **high**: Team-level knowledge and knowledge filters (TeamConfig has no Knowledge field). Partial. `knowledge/teams/team-with-knowledge.mdx`. `agno.team.Team.knowledge`
- **high**: Metadata persistence and filters on Weaviate, MongoDB, Redis, ClickHouse, SingleStore, SurrealDB, Milvus. Partial. `knowledge/concepts/filters/filtering-weaviate.mdx`. `agno.vectordb.*`
- **high**: Qdrant Cloud auth (API key, TLS) and full filter operators. Partial. `knowledge/vector-stores/qdrant/overview.mdx`. `agno.vectordb.qdrant.Qdrant(api_key, url)`
- **medium**: LanceDB vector store. Missing. `knowledge/vector-stores/lancedb/overview.mdx`. `agno.vectordb.lancedb`
- **medium**: Validation of invalid filter keys against known metadata. Missing. `knowledge/concepts/filters/filtering-with-invalid-keys.mdx`. `agno.knowledge.knowledge.Knowledge.validate_filters`
- **medium**: CSV URL reader and PDF URL reader with password. Partial. `knowledge/concepts/readers/csv-url-reader.mdx`. `agno.knowledge.reader.csv_reader.CSVUrlReader` / `pdf_reader.PDFUrlReader`
- **medium**: PDF password support (`PDFConfig.Password` is unused). Partial. `knowledge/concepts/readers/pdf-password-reader.mdx`. `agno.knowledge.reader.pdf_reader.PDFReader(password)`
- **medium**: WebsiteReader crawl depth / max_links (Go reads a single page). Partial. `knowledge/concepts/readers/website-reader.mdx`. `agno.knowledge.reader.website_reader.WebsiteReader`
- **medium**: Agent `knowledge_retriever` callable and `add_references` / `search_knowledge` toggles (Go always injects when Knowledge is set). Partial. `knowledge/concepts/search-and-retrieval/custom-retriever.mdx`. `agno.agent.Agent.knowledge_retriever`
- **medium**: Hybrid search on Chroma, Milvus, Weaviate, MongoDB, Redis and LanceDB equivalents. Partial. `knowledge/concepts/search-and-retrieval/hybrid-search.mdx`. `agno.vectordb.search.SearchType.hybrid`
- **medium**: Chroma v2 API and persistent client. Partial. `knowledge/vector-stores/chroma/overview.mdx`. `agno.vectordb.chroma.ChromaDb(persistent_client)`
- **medium**: ContentsDB on PostgreSQL/MySQL/SingleStore (sqlstore lacks `storage.Storage`). Partial. `knowledge/concepts/contents-db.mdx`. `agno.db.postgres.PostgresDb` (knowledge table)
- **medium**: Deleting content removes its vectors; LoadDocuments records ContentsDB rows. Partial. `knowledge/concepts/contents-db.mdx`. `agno.knowledge.knowledge.Knowledge.remove_content_by_id`
- **medium**: Exclude filters (`SearchFilters.Exclude` not applied). Partial. `knowledge/concepts/filters/advanced-filtering.mdx`. `agno.filters.NOT`
- **medium**: Chunking strategy configured on the knowledge base (Go chunks manually before LoadDocuments). Partial. `knowledge/concepts/chunking/overview.mdx`. `agno.knowledge.reader.Reader(chunking_strategy)`
- **low**: LangChain vector store adapter. Missing. `knowledge/vector-stores/langchain/overview.mdx`. `agno.vectordb.langchaindb`
- **low**: LlamaIndex vector store adapter. Missing. `knowledge/vector-stores/llamaindex/overview.mdx`. `agno.vectordb.llamaindex`
- **low**: Azure Cosmos DB MongoDB vCore vector store. Missing. `knowledge/vector-stores/azure_cosmos_mongodb/overview.mdx`. `agno.vectordb.mongodb` (cosmos_compatibility)
- **low**: Qdrant FastEmbed embedder. Missing. `knowledge/concepts/embedder/qdrant-fastembed/qdrant-fastembed.mdx`. `agno.knowledge.embedder.fastembed`
- **low**: Async readers and async knowledge APIs (Go is sync; goroutines only). Partial. `knowledge/concepts/readers/pdf-reader-async.mdx`. `agno.knowledge.reader.*.async_read`
- **low**: Reasoning agentic RAG (reasoning tools combined with knowledge). Partial. `knowledge/concepts/search-and-retrieval/agentic-rag-with-reasoning.mdx`. `agno.tools.reasoning` + `agno.tools.knowledge.KnowledgeTools`
- **low**: Knowledge protocol / content types abstraction. Missing. `knowledge/concepts/protocol/overview.mdx`. `agno.knowledge.protocol`

## Memory, sessions, state, history, learning, culture, compression

- **high**: Learning Machine stores (user profile, user memory, session context, entity memory, learned knowledge, decision log). Go has a different, heuristic Learning Loop (`agno/learning`), documented in learning/overview. Partial. `learning/stores/intro.mdx`. `agno.learn` (LearningMachine and its stores)
- **high**: Workflow session state shared with steps, condition evaluators and router selectors. Go saves WorkflowSessionState through Storage, but steps cannot read it and loadSession is never called. Partial. `state/workflows/overview.mdx`. `agno.workflow` session_state / `run_context.session_state`
- **high**: Workflow history (`add_workflow_history_to_steps`, history per step, history inside a function step). Missing. `history/workflow/overview.mdx`. `agno.workflow` add_workflow_history_to_steps
- **high**: Team history sent to the model (add_history_to_context, num_history_runs, member history, share_member_interactions, respond_directly with history). Partial. `history/team/overview.mdx`. `agno.team.Team(add_history_to_context, add_team_history_to_members, share_member_interactions)`
- **high**: Team session state (session_state, agentic state on teams, state in team instructions, change state on run). Missing. `state/team/overview.mdx`. `agno.team.Team(session_state, enable_agentic_state)`
- **medium**: Learning modes (always / agentic / propose). Missing. `learning/learning-modes.mdx`. `agno.learn` LearningMode
- **medium**: Workflow sessions (stored runs per workflow session, reload of state). Partial. `sessions/workflow-sessions.mdx`. `agno.workflow` WorkflowSession
- **medium**: Team agentic memory (memory tools on the leader) and team memories in the leader prompt; `TeamConfig.EnableAgenticMemory` has no effect. Partial. `memory/team/team-with-agentic-memory.mdx`. `agno.team.Team(enable_agentic_memory, add_memories_to_context)`
- **medium**: Team metrics (typed RunMetrics on team runs). Missing. `sessions/metrics/team.mdx`. `agno.metrics` on TeamRunOutput
- **medium**: Session metrics persisted with the session (`storage.AgentRun.Metrics` is always empty). Partial. `sessions/metrics/overview.mdx`. `agno` session_metrics / `agent.get_session_metrics`
- **medium**: Session state templating in instructions (`{key}` replaced from session_state). Missing. `state/agent/session-state-in-instructions.mdx`. `agno.agent` resolve_in_context
- **medium**: Tools that read and modify session state through the run context; Go only offers the state_manager toolkit. Partial. `state/agent/dynamic-session-state.mdx`. `agno.run.RunContext.session_state`
- **medium**: Searching previous sessions (search_session_history, num_history_sessions). Missing. `state/agent/last-n-session-messages.mdx`. `agno.agent.Agent(search_session_history, num_history_sessions)`
- **medium**: Memory databases besides SQLite (Postgres, MongoDB, Redis implementations of `memory.MemoryDatabase`). Partial. `memory/working-with-memories/postgres-memory.mdx`. `agno.db.postgres` / mongo / redis memory tables
- **medium**: Custom memory capture instructions for the memory manager (the extraction prompt is hardcoded in `memory.NewMemory`). Missing. `memory/working-with-memories/custom-memory-instructions.mdx`. `agno.memory.MemoryManager(memory_capture_instructions, additional_instructions)`
- **medium**: Per-run user ID for MemoryTools (tool calls get no run context; the user is fixed at creation). Partial. `memory/agent/agentic-memory.mdx`. `agno.tools.memory.MemoryTools` with `run_context.user_id`
- **medium**: Session summary added to the agent context; Go writes the summary every 5 runs but never reads it back. Partial. `sessions/session-summaries.mdx`. `agno.agent.Agent(add_session_summary_to_context)`, SessionSummaryManager
- **medium**: Session naming and session accessors on the agent (get_session_name, set_session_name, get_messages, get_chat_history, cache_session). Partial. `sessions/session-management.mdx`. `agno.agent.Agent.get_session` / `get_messages` / `get_chat_history`
- **medium**: Culture as shared, persisted organizational knowledge with model-driven extraction (Go CultureManager is an in-memory per-user profile; several methods are no-ops). Partial. `culture/overview.mdx`. `agno.culture.CultureManager`, CulturalKnowledge
- **low**: Custom learning schemas. Missing. `learning/custom-schemas.mdx`. `agno.learn`
- **low**: Workflow token/cost metrics (WorkflowMetrics and StepMetrics fields exist but are never filled). Partial. `sessions/metrics/workflow.mdx`. `agno.workflow` metrics
- **low**: Memory topics persisted on UserMemory (memorytools echoes topics but does not store them). Partial. `memory/agent/agentic-memory.mdx`. `agno.memory.UserMemory.topics`
- **low**: Storage control (store_media, store_tool_messages, store_history_messages; the AgentConfig fields are unused). Partial. `sessions/persisting-sessions/storage-control.mdx`. `agno.agent.Agent(store_media, store_tool_messages, store_history_messages)`
- **low**: Model-level token counting (tiktoken/tokenizers, tools and schema counted). Go only has the len/4 estimate in `agno/compaction` and a pluggable TokenCounter. Partial. `compression/token-counting.mdx`. `agno.utils.tokens` / `Model.count_tokens`
- **low**: Agent-level history access API (`agent.get_chat_history` / `get_messages`); Go has only storage.DB methods and the chat_history tool. Partial. `sessions/history-management.mdx`. `agno.agent.Agent.get_chat_history`

## Database

- **high**: Workflow persistence with a stock DB backend (no `agno/storage` backend implements workflow `v2.Storage`). Partial. `database/providers/*/usage/*-for-workflow.mdx`. `agno.db.*` (`Workflow(db=...)`)
- **high**: Team storage on SQL stores built on sqlstore (postgres.New, mysql.New, singlestore.New), in-memory and JSON: they do not implement `storage.Storage`, so they cannot be `TeamConfig.Storage`. Partial. `database/providers/postgres/usage/postgres-for-team.mdx`. `agno.db.postgres.PostgresDb` with `Team(db=...)`
- **medium**: Team history size control (`AddHistoryToMessages` / `NumHistoryRuns` unused; with Storage the team reloads its full history; no add_team_history_to_members). Partial. `database/chat-history.mdx`. `agno.team.Team(add_history_to_context, num_history_runs, add_team_history_to_members)`
- **medium**: Cross-session history search (search_session_history, num_history_sessions) and num_history_messages cap. Missing. `database/chat-history.mdx`. `agno.agent.Agent(search_session_history, num_history_sessions, num_history_messages)`
- **medium**: Agent session accessors (get_session, get_chat_history, get_session_messages, get_last_run_output); Go only exposes `GetStorage()` and raw storage.DB methods. Partial. `database/session-storage.mdx`. `agno.agent.Agent.get_session` / `get_chat_history`
- **medium**: Memories, evals, traces and cultural knowledge stored in the same DB object (Go memory uses its own manager/DB). Partial. `database/overview.mdx`. `agno.db.base.BaseDb`
- **medium**: Run metrics persisted by agents (`saveRun` stores an empty Metrics map, so CalculateMetrics counts zero tokens/cost). Partial. `database/metrics.mdx`. `agno.run.agent.RunOutput.metrics`
- **low**: Async DB classes (AsyncPostgresDb, AsyncSqliteDb, AsyncMongoDb, AsyncMySQLDb); Go uses goroutines with the sync backends. Missing. `database/providers/async-postgres/overview.mdx`. `agno.db.postgres.AsyncPostgresDb` and others
- **low**: Per-table selection (session/memory/metrics/eval/knowledge/traces tables); Go has one prefix/TableName per backend, and the SqliteStorage runs table is fixed to agent_runs. Partial. `database/providers/selecting-tables.mdx`. `agno.db.base.BaseDb(session_table=..., memory_table=...)`
- **low**: Session search and metrics on SqliteStorage and the JSON store (only via sqlstore over a sqlite `*sql.DB`). Partial. `database/providers/sqlite/overview.mdx`. `agno.db.sqlite.SqliteDb.search_sessions` / `calculate_metrics`

## AgentOS and deploy

Unported AgentOS, deploy and production pages were not deleted: they are still on the site with
their Python content (except `production/*`, which is not in the navigation). The entries below
mark them for porting.

- **high**: Persistent AgentOS database: `os.Database` has only `NewInMemoryDB`, so sessions, runs, memories, evals and metrics are lost on restart. Partial. `agent-os/overview.mdx`. `agno.os.AgentOS(db=...)` with `agno.db.*`
- **high**: The run endpoint does not report a HITL pause (no RunPaused event, no requirements/tools), so a REST client cannot learn the tool_call_id needed for `/continue`. Partial. `agent-os/usage/hitl.mdx`. `agno.os.routers.agents` (RunPaused event)
- **high**: Run endpoint fields session_state, dependencies, metadata, output_schema, knowledge_filters (Go reads only message, stream, session_id, user_id, background and media). Partial. `agent-os/api/usage.mdx`. `agno.os.routers.agents.create_agent_run`
- **medium**: Traces stored in the DB, `/traces`, `/traces/search`, `/trace_session_stats` routes, `setup_tracing(db=...)` (Go only exports an OTLP span per HTTP request). Partial. `agent-os/tracing/usage/basic-agent-tracing.mdx`. `agno.tracing`, `agno.os.routers.traces`
- **medium**: `GET /config` ignores AgentOSConfig (hardcoded quick prompts and domain names) and lists no teams or workflows; YAML config file loading. Partial. `agent-os/usage/extra-configuration.mdx`. `agno.os.config.AgentOSConfig`
- **medium**: Knowledge filters through the API: `/knowledge/search` accepts filters and search_type but ignores them; content list sort_by not applied. Partial. `agent-os/knowledge/filter-knowledge.mdx`. `agno.filters`, `agno.os.routers.knowledge`
- **medium**: Remote gateway: remote agents/teams/workflows served under the REST `/agents`, `/teams`, `/workflows` routes (`Protocols.Extra` only reaches A2A/AG-UI/MCP). Partial. `agent-os/remote-execution/gateway.mdx`. `agno.os.AgentOS(agents=[RemoteAgent])`
- **medium**: RemoteAgent as an AgentOS agent entry (REST). Partial. `agent-os/remote-execution/remote-agent.mdx`. `agno.agent.RemoteAgent`
- **medium**: RemoteTeam as a team member / AgentOS entry. Missing. `agent-os/remote-execution/remote-team.mdx`. `agno.team.RemoteTeam`
- **medium**: AgentOS client memory operations (Go `agentos.Client` has no memory methods). Missing. `agent-os/usage/client/memory-operations.mdx`. `agno.client.AgentOSClient` memory methods
- **medium**: AgentOS client knowledge search and content upload. Missing. `agent-os/usage/client/knowledge-search.mdx`. `agno.client.AgentOSClient` knowledge methods
- **medium**: Slack interface. Missing. `agent-os/interfaces/slack/introduction.mdx`. `agno.os.interfaces.slack`
- **medium**: WhatsApp interface. Missing. `agent-os/interfaces/whatsapp/introduction.mdx`. `agno.os.interfaces.whatsapp`
- **low**: RemoteWorkflow as a workflow / step. Missing. `agent-os/remote-execution/remote-workflow.mdx`. `agno.workflow.RemoteWorkflow`
- **low**: Remote execution usage examples (gateway, remote agent, remote team). Partial. `agent-os/usage/remote-execution/gateway.mdx`
- **low**: Global `run_hooks_in_background` flag on AgentOS (Go has only the per-hook `agent.BackgroundHook` wrapper). Partial. `agent-os/usage/background-hooks-global.mdx`. `agno.os.AgentOS(run_hooks_in_background=True)`
- **low**: Background hooks decorator example (merged into background-tasks/overview; page still Python). Partial. `agent-os/usage/background-hooks-decorator.mdx`. `agno.hooks.hook(run_in_background=True)`
- **low**: Background output evaluation example. Partial. `agent-os/usage/background-output-evaluation.mdx`
- **low**: Overriding built-in AgentOS routes (Gin panics on duplicate routes) and bringing your own base app. Partial. `agent-os/custom-fastapi/override-routes.mdx`. `agno.os.AgentOS(base_app=..., on_route_conflict=...)`
- **low**: Custom app usage example (covered by custom-fastapi/overview in Go; page still Python). Partial. `agent-os/usage/custom-fastapi.mdx`
- **low**: JWT claims injected into runs; usage examples for JWT, cookies, custom middleware, custom app with JWT (pages still Python). Partial. `agent-os/usage/middleware/jwt-middleware.mdx`. `agno.os.middleware.JWTMiddleware`
- **low**: RBAC usage examples (merged into security/rbac; pages still Python). Partial. `agent-os/usage/rbac/basic.mdx`
- **low**: AgentOS client usage examples (merged into client/agentos-client; pages still Python). Partial. `agent-os/usage/client/basic-client.mdx`
- **low**: A2A interface usage examples (merged into interfaces/a2a/introduction; pages still Python). Partial. `agent-os/usage/interfaces/a2a/basic.mdx`
- **low**: AG-UI interface usage examples (merged into interfaces/ag-ui/introduction; pages still Python). Partial. `agent-os/usage/interfaces/ag-ui/basic.mdx`
- **low**: Slack interface usage examples. Missing. `agent-os/usage/interfaces/slack/basic.mdx`
- **low**: WhatsApp interface usage examples. Missing. `agent-os/usage/interfaces/whatsapp/basic.mdx`
- **low**: Telegram and Discord interfaces. Missing. `deploy/interfaces/telegram/overview.mdx`. `agno.os.interfaces.telegram` / `discord`
- **low**: Deploy interface pages (slack, discord, whatsapp, mcp, ag-ui, index); ag-ui and mcp exist in Go and are documented under agent-os/. Partial. `deploy/interfaces.mdx`
- **low**: AgentOS Studio visual builder (agents, teams, workflows, CEL expressions); Go has only the `agno/registry` catalog (agent-os/registry). Missing. `agent-os/studio/introduction.mdx`. `agno.os` studio, `agno.registry`
- **low**: Studio registry page (replaced by agent-os/registry in Go; old page still Python). Partial. `agent-os/studio/registry.mdx`. `agno.registry.Registry`
- **low**: Database migration endpoints (`/databases/{db_id}/migrate`) and MigrationManager. Missing. `agent-os/usage/database-migrations.mdx`. `agno.db.migrations.MigrationManager`
- **low**: Deployment templates (Docker, Railway, AWS ECS via agent-infra) and their reference pages; Go deployment is covered only by deploy/introduction. Partial. `deploy/templates.mdx`. agno-infra templates
- **low**: AWS template configure/go-live/manage pages. Missing. `deploy/templates/aws/deploy.mdx`
- **low**: Pre-built solution templates Dash, Scout, Gcode. Missing. `deploy/templates/dash/overview.mdx`
- **low**: Pre-built apps catalog (agents, teams, workflows). Missing. `deploy/apps.mdx`
- **low**: Production section (overview, applications, interfaces, templates, customize-aws), a Python duplicate of deploy; not in docs.json. Missing. `production/overview.mdx`
- **low**: agno infra CLI (`ag infra up/down/patch`). Missing. `infra/overview.mdx`. agno-infra CLI

## Guardrails, HITL, reasoning, skills

- **high**: AgentOS approvals REST API (list/resolve approvals endpoints). Partial. `hitl/approval.mdx`. `agno.os` routers approvals (`/approvals`)
- **high**: `reasoning_content` / reasoning steps exposed on the agent RunResponse. Partial. `reasoning/usage/agents/capture-reasoning-content-cot.mdx`. `agno.run.agent.RunOutput.reasoning_content`
- **high**: Default chain-of-thought reasoning agent for non-reasoning models (`reasoning=True` with the main model, structured ReasoningSteps output). Partial. `reasoning/usage/agents/non-reasoning-model-cot.mdx`. `agno.reasoning.default`
- **medium**: `@tool(requires_confirmation=...)` on plain functions (`tools.NewToolFromFunction` has no HITL options). Partial. `hitl/user-confirmation.mdx`. `agno.tools.decorator.tool`
- **medium**: Team reasoning (`reasoning=True` on Team, ReasoningTools/KnowledgeTools at leader level). Missing. `reasoning/usage/agents/team-cot.mdx`. `agno.team.Team(reasoning=True)`
- **medium**: Reasoning summary from OpenAI Responses surfaced through the agent (only via direct `model.Invoke` ReasoningContent). Partial. `reasoning/usage/models/openai/reasoning-summary.mdx`. `agno.models.openai.OpenAIResponses(reasoning_summary)`
- **medium**: `reasoning_effort` for OpenAI Chat Completions (`models.WithReasoningEffort` is ignored by the chat client; only o1 gets a hardcoded medium). Partial. `reasoning/usage/models/openai/reasoning-effort.mdx`. `agno.models.openai.OpenAIChat(reasoning_effort)`
- **medium**: Ollama thinking capture (the client always sets Thinking to empty). Partial. `reasoning/usage/models/ollama/ollama.mdx`. `agno.models.ollama.Ollama` reasoning
- **medium**: Toolkit `add_instructions` honored by the agent (ReasoningTools, KnowledgeTools, UserControlFlowTools, UserFeedbackTools instructions must be added by hand). Partial. `reasoning/reasoning-tools.mdx`. `agno.tools.Toolkit(add_instructions=True)`
- **medium**: Per-run user_id/run_id passed to RateLimit/LoopDetection/SemanticSimilarity guardrails (they read keys from `AgentConfig.Context` only). Partial. `guardrails/included/runtime.mdx`. `agno.guardrails` (run_context)
- **low**: Agent HITL async variants (`arun` / `acontinue_run`); Go uses goroutines, pages merged. Partial. `hitl/usage/confirmation-required-async.mdx`. `agno.agent.Agent.acontinue_run`
- **low**: Toolkit-level `requires_confirmation_tools` / `external_execution_required_tools` lists (Go sets HITL per method with RegisterWithOptions). Partial. `hitl/usage/confirmation-required-toolkit.mdx`. `agno.tools.Toolkit(requires_confirmation_tools=...)`
- **low**: Groq / Azure OpenAI / Azure AI Foundry / xAI reasoning examples (reasoning_effort and reasoning_content capture not verified). Partial. `reasoning/usage/models/groq/groq.mdx`. `agno.models.groq`, `agno.models.azure`, `agno.models.xai`
- **low**: Async guardrail check (`async_check`) and BaseGuardrail reference page. Partial. `guardrails/overview.mdx`. `agno.guardrails.base.BaseGuardrail`

## Evals, tracing, observability, multimodal

- **high**: Agent-as-judge evals (custom criteria, binary/numeric scoring, batch, custom evaluator, use as post-hook). Missing. `evals/agent-as-judge/overview.mdx`. `agno.eval.agent_as_judge.AgentAsJudgeEval`
- **high**: Automatic tracing of agent/team/workflow runs, model calls and tool calls (agents emit no spans; the tracing package must be called manually). Partial. `tracing/overview.mdx`. `agno.tracing.setup_tracing` / openinference-instrumentation-agno
- **high**: Media output on RunResponse (images, audio, video, response_audio); no provider fills `MessageResponse.AudioOutput` / `ImageOutput`. Missing. `multimodal/agent/usage/image-output.mdx`. `RunOutput.images/audio/videos/response_audio`
- **medium**: Evals as agent/team post-hooks. Missing. `evals/agent-as-judge/usage/agent-as-judge-post-hook.mdx`. `agno.eval` (post_hooks)
- **medium**: Eval result logging to a database (Go only writes JSON files; AgentOS `/eval-runs` stores results). Partial. `evals/accuracy/usage/accuracy-db-logging.mdx`. `agno.eval` (db parameter)
- **medium**: Team evals: Team does not implement `eval.AgentRunner`; AgentOS `/eval-runs` rejects team_id. Partial. `evals/accuracy/usage/accuracy-with-teams.mdx`. `AccuracyEval(team=...)`
- **medium**: Storing traces in the agent database and trace query functions. Missing. `tracing/db-functions.mdx`. `agno.tracing` (db exporter), `db.get_traces` / `get_spans`
- **medium**: OpenInference / GenAI semantic convention attributes on spans. Partial. `observability/arize.mdx`. openinference-instrumentation-agno
- **medium**: Audio output / speech generation by the model (modalities audio). Missing. `multimodal/agent/usage/audio_output.mdx`. `OpenAIChat(modalities=['text','audio'])`
- **medium**: Media input for teams (Team.Run has no media options). Missing. `multimodal/team/overview.mdx`. `Team.run(images=..., audio=..., videos=..., files=...)`
- **medium**: Media passed to tools and tools returning media into the run. Missing. `multimodal/agent/usage/image-input-for-tool.mdx`. tool functions with images/files params, ToolResult media
- **medium**: Media input for the Ollama and AWS Bedrock native clients (the capabilities table says Vision but the clients never send media). Partial. `multimodal/overview.mdx`. `agno.models.ollama` / `aws`
- **low**: Async eval runs (`arun`). Missing. `evals/accuracy/usage/accuracy-async.mdx`. `AccuracyEval.arun` / `PerformanceEval.arun` / `ReliabilityEval.arun`
- **low**: Team and workflow tracing examples (only possible manually via AgentRun.TeamID/WorkflowID). Partial. `tracing/usage/basic-team-tracing.mdx`. `agno.tracing`
- **low**: Vendor-specific observability integrations (AgentOps, Atla, LangDB, LangSmith, Langtrace, LangWatch, Logfire, Maxim, MLflow, OpenLIT, Traceloop, Weave); only generic OTLP export exists. Partial. `observability/agentops.mdx`. openinference / vendor SDKs
- **low**: Anonymous usage telemetry and the AGNO_TELEMETRY switch (Go has none). Missing. `telemetry.mdx`. `agno.api` telemetry
- **low**: Image detail / high fidelity (`models.Image.Detail` exists but `agent.Image` has no Detail field). Partial. `multimodal/agent/usage/image-input-high-fidelity.mdx`. `Image(detail='high')`
- **low**: Audio streaming output. Missing. `multimodal/agent/usage/audio-streaming.mdx`. OpenAIChat audio stream

## Examples and reference

- **medium**: AgentOS approvals REST routes (`/approvals`, `/approvals/{id}/resolve`, `/approvals/count`, status). Partial. `reference-api/schema/approvals`. `agno.os.routers.approvals`
- **medium**: AgentOS traces REST routes (`/traces`, `/traces/{id}`, `/traces/search`, `/traces/filter-schema`, `/trace_session_stats`); scopes are defined in `agno/os/scopes.go` but there are no handlers. Partial. `reference-api/schema/traces`. `agno.os.routers.traces`
- **medium**: Database migrations: MigrationManager and `/databases/{db_id}/migrate`, `/databases/all/migrate`. Missing. `other/database-migrations.mdx`, `reference/storage/migrations.mdx`, `reference-api/schema/database`. `agno.db.migrations`
- **medium**: Slack and WhatsApp AgentOS interfaces (`/slack/events`, `/whatsapp/webhook`, `/whatsapp/status`). Missing. `reference-api/schema/slack`, `reference-api/schema/whatsapp`. `agno.os.interfaces.slack` / `whatsapp`
- **medium**: Knowledge remote content and sources routes (`/knowledge/remote-content`, `/knowledge/{id}/sources`, `/sources/{id}/files`). Partial. `reference-api/schema/knowledge`. `agno.os.routers.knowledge`
- **medium**: Native structured outputs / JSON mode chosen automatically by the agent (Go always puts the schema in the prompt; only manual `models.WithResponseFormat`). Partial. `faq/structured-outputs.mdx`. `agno.agent` output_schema + use_json_mode / structured_outputs
- **low**: Example categories with no Go cookbook counterpart: Python integrations (Discord/Slack/WhatsApp bots, observability vendors), components (config versioning), learning (Learning Machine), reasoning beyond `Agent.Reasoning` and ReasoningTools, most eval variants, AgentOS Slack/WhatsApp examples, the docs cookbook showcase apps. Partial. `examples/**` and `cookbook/**` (old Python pages). agno-python `cookbook/`
- **low**: Component configs/versioning routes (`/components`, `/components/{id}/configs...`). Missing. `reference-api/schema/components`. `agno.os.routers.components`
- **low**: Registry route `GET /registry` (Go has the `agno/registry` package but no route). Partial. `reference-api/schema/registry/list-registry.mdx`. `agno.os.routers.registry`
- **low**: A2A REST binding routes (`/a2a/{kind}/{id}/v1/message:send`, `message:stream`, `tasks:get`, `tasks:cancel`, `/a2a/message/send`); Go serves JSON-RPC at `POST /a2a/{kind}/{id}` and the agent cards only. Partial. `reference-api/schema/a2a`. `agno.os.interfaces.a2a`
- **low**: `POST /optimize-memories`. Missing. `reference-api/schema/memory/optimize-user-memories.mdx`. `agno.os.routers.memory`
- **low**: agno-infra CLI (`ag ws create/up/down/patch/restart/config/delete`). Missing. `reference/agno-infra/cli/ws`. `agno_infra`
- **low**: `@hook` / `@tool` decorators, RetryAgentRun and StopAgentRun as reference concepts (Go uses hook funcs, method options and `agno/exceptions`). Partial. `reference/hooks/hook-decorator.mdx`, `reference/tools/decorator.mdx`, `reference/tools/retry-agent-run.mdx`, `reference/tools/stop-agent-run.mdx`. `agno.tools.decorator`, `agno.exceptions`
- **low**: Reference pages for Go features that exist but were not rewritten (models, embedders, readers, chunking, storage backends, memory manager, compression manager, session summary manager, run context, tracing span/trace, team/workflow session, workflow run output). Partial. `reference/models`, `reference/knowledge`, `reference/storage`, `reference/memory`, `reference/compression`, `reference/session`, `reference/run`, `reference/tracing`
- **low**: Workflow v2: `*v2.Steps` is not accepted as a top-level workflow step nor inside Condition/Loop/Parallel/Router (only nested in another `*Steps`). Partial. `reference/workflows/steps-step.mdx` (merged into `reference/workflows/step.mdx`). `agno.workflow.steps.Steps`

## Found while documenting

Bugs and missing pieces in the Go code that the area writers found. None of them were fixed in
the code. Where they affect users, the pages say so in a Note or Warning.

### Core

1. `AgentConfig.Dependencies` and `AgentConfig.AddDependenciesToContext` are stored but never read; only the run options `WithDependencies` and `WithAddDependenciesToContext` work.
2. `InputSchema` given as a struct value panics when the input is a map, a JSON string or a different struct, because `validateInput` calls `reflect.Type.Elem()` on a struct type (affects cookbook/agents/input_and_output/input and both). Users must pass a pointer.
3. `OutputSchema` given as a pointer is filled in place and shared by every run: a data race under concurrent runs, although Agent is advertised as safe for concurrent use.
4. `PrintResponse` never stores the exchange (no history append, no saveRun, no memories), so multi-turn PrintResponse loops forget earlier turns.
5. `ShowToolsCall` only prints tool calls for the Anthropic and Ollama clients; the OpenAI chat client ignores it.
6. Knowledge results are cut to their first 200 characters when added to the system message (`prepareMessages`, agent.go around line 2520). This hurts RAG quality.
7. `SystemMessage` is silently ignored when `BuildContext` is true.
8. The `pattern` tag in `agent.ValidateInputSchema` is a no-op.
9. `AgentConfig.Role` is never added to the system message.
10. `RunStream` ignores media, dependencies, session state, OutputSchema, retries and knowledge filters.
11. Agent retries default to 0, so `DelayBetweenRetries` / `ExponentialBackoff` do nothing without `agent.WithRetries(n)`.
12. `AgentConfig.Storage` (deprecated) is never read: `NewAgent` only maps `config.DB`, so `Storage: db` persists nothing (cookbook/getting_started/06_agent_with_storage, 09_agent_session and cookbook/agents/session_state_example are affected). Fix: fall back to `config.Storage` when DB is nil.

### Teams

1. `team.NewTeam` panics when `TeamConfig.Context` is nil (`context.WithValue(nil, ...)`); `agent.NewAgent` defaults to Background instead.
2. Coordinate mode asks the leader for a plan, then discards it; every member runs in order with the full prompt.
3. TeamConfig fields stored but never read: Tools, AddHistoryToMessages, NumHistoryRuns, EnableAgenticMemory, Markdown, Stream, ShowToolCalls.
4. `loadSession` fills `t.messages` from storage, but nothing adds those messages to the prompts.
5. `RunStream` is not real streaming: it runs the whole team, then sends the answer in 50-character chunks with a 10 ms sleep.
6. Collaborate mode with `Async: true` skips conflict detection and does not handle member PAUSED responses.
7. The AgentOS team run handler uses `RunStreamWithOptions`, so a paused team run over HTTP is lost; `/teams/{id}/runs/{run_id}/resume` is event replay, not ContinueRun.
8. A team RunResponse has no member responses and no metrics.
9. Team does not satisfy `eval.AgentRunner` (Team.Run takes a string); the docs show an adapter.
10. On a team, `EnableUserMemories` means "write memories"; on an agent the same name means "read memories" and `EnableAgenticMemory` means "write". The naming is inconsistent and inverted compared with Python.

### Workflows

1. `*v2.Steps` (NewSteps/Sequential/Pipeline/TryAll) is not accepted by `Workflow.Run` or by Parallel/Condition/Loop/Router ("unsupported step type"). As a result `v2.NewFlow(...).Build()/Run()` in agno/workflow/v2/builder.go always fails, because Build wraps the steps in `Sequential()`. The separate agno/flow package works.
2. Parallel swallows member errors: with ContinueOnError false, a failing goroutine sends to `errorChan` (never read) and returns without a result, so the parallel succeeds and the failed member is silently missing (parallel.go Execute).
3. Agent/team step executors send `input.GetMessageAsString()` (the original workflow input) and use PreviousStepContent only when the message is empty, so chained agent steps do not see earlier outputs (step.go agentExecutor/teamExecutor).
4. In `executeInterfaceSequence`, StepStartedEvent is emitted after the step has run, right before StepCompleted.
5. Loop/Parallel/Condition/Router/Steps started/completed and loop-iteration events are declared but never emitted. StoreEvents is a TODO no-op.
6. `WebSocketHandler` only receives events when Stream is true; cookbook/workflow_prompt/websocket_streaming does not set WithStreaming, so it receives 0 events.
7. Streaming paths (RunWithStream and agent steps) bypass the step's retries and timeout. The chunk collector's select between contentChan and errChan can drop trailing chunks.
8. `w.stepOutputs` is never reset between runs of the same Workflow, so outputs of earlier runs leak into PreviousStepOutputs of later runs.
9. `flow.FlowBuilder.Step` ignores the NewStep error and appends a nil `*Step`, which panics at run time.
10. The library prints to stdout: "Retrying step ..." (step.go), "Resuming workflow ..." (workflow.go), "DEBUG: Agent execution failed" (agentExecutor).
11. A function step created without WithName is auto-named "ExecutorFunc", so unnamed steps collide in PreviousStepOutputs.
12. The default MaxRetries is 3 with 1s/2s/3s backoff, which surprises users when a step has side effects.
13. Workflow v2 `loadSession` is never called (workflow.go:1465), so WorkflowSessionState is saved but never restored. WorkflowMetrics and StepMetrics tokens and cost are never filled.

### Models

1. `models.DefaultOptions()` sets ID "gpt-4o", so constructors that start from it never reach their own default: `ollama.NewOllamaChat` (meant llama3.1:8b), `aws.New` (meant a Claude Bedrock ID), and vllm/openrouter send gpt-4o. The pages tell users to always pass `models.WithID`.
2. capabilities.go says aws and ollama accept vision/files, but the Bedrock clients (aws, aws/bedrock) and the Ollama client send text only. Bedrock has no tool calling: tools are silently dropped.
3. Nothing in the agent calls `CapabilitiesFor` / `UnsupportedMedia`.
4. `MessageResponse.AudioOutput` / `ImageOutput` are never filled.
5. `gemini.NewGemini` without WithID: `GetID()` returns "" while the client uses gemini-2.0-flash. Gemini reads only GEMINI_API_KEY, not GOOGLE_API_KEY.
6. Possible key leak (needs verification): `openai/client.NewClient` builds the openai-go client without an API-key option when the provider key is empty. The SDK then reads OPENAI_API_KEY, so an OpenAI key could be sent to third-party preset base URLs (cerebras, deepinfra and others) when their own key is unset.
7. `FallbackModel.InvokeStream` restarts on the fallback after partial chunks, so streaming callers can get duplicate output.
8. Only the OpenAI client sets `MessageResponse.Metrics`; other providers report zero tokens in RunMetrics.
9. The Ollama client always sets `Thinking: ""` (agno/models/ollama/client/client.go), so Ollama thinking never reaches RunResponse.
10. The OpenAI Responses reasoning summary goes into `MessageResponse.ReasoningContent`, but the agent only copies Thinking into RunResponse, so the summary is lost.
11. The openai/chat client ignores `models.WithReasoningEffort`; it only sets medium effort for model names containing "o1".
12. Tool descriptions sent to OpenAI: `tools.ConvertToTools` / `buildOpenAITools` use `tool.GetDescription()` (the toolkit description) for every method instead of the method description.

### Tools

1. `tools.NewHackerNewsTools` and `tools.NewDuckDuckGoTools` do not implement `toolkit.Tool` (Execute has signature `(ctx, map)` instead of `(string, json.RawMessage)`); `tools.GitHubTool` lacks `GetDescriptionOfMethod`. Use `tools.NewDuckDuckGoTool()` instead.
2. `tools.NewDuckDuckGoTool` calls duckduckgo.com/ac/ (autocomplete), so it returns suggestions, not search results.
3. `AgentConfig.ToolCallLimit` and `ToolChoice` are stored but never applied; `exceptions.AgentRunError` (Retry/Stop) is never checked by the agent; `TeamConfig.Tools` is never used.
4. GitTool and KubernetesOperationsTool have an empty toolkit Name, so their methods are exposed as "_GetStatus" and similar. KubernetesOperationsTool prints a Portuguese warning at construction when kubectl is missing. Several root tools have Portuguese method descriptions (git, kubernetes, docker_container_manager, api_client, whatsapp).
5. Simulated or mock root toolkits, left undocumented: WhatsAppTool, GoogleCalendarTool, SQLDatabaseTool, OSCommandExecutorTool, CodeAnalysisTool, DependencyInspectorTool, PerformanceProfilerTool, GoBuildTestTool, WebExtractorSummarizer, parts of CSVExcelParserTool and EnvironmentConfigTool. Also undocumented (in-memory or niche helpers): CacheManagerTool, MessageQueueManagerTool, MonitoringAlertsTool, TemporalPlanner, MultiAgentHandoff, SelfValidationGate, ContextAwareMemoryManager, DataInterpreterSafe, WebhookReceiverTool, DockerContainerManager, EchoTool.
6. AWSTools/AzureTools/GCPTools need an explicit `Connect(ctx...)` call (they do not use the ConnectableTool interface); cookbook/tools/new_features never calls Connect, so AWS calls would hit nil clients.
7. `Agent.AddTool` does not wrap new tools with ToolBeforeHooks/ToolAfterHooks/ToolGuardrails.
8. Toolkit `AddInstructions` / `Instructions` (reasoning, knowledge, memory, workflow, UserControlFlow, UserFeedback tools) are never added to the prompt by the agent; only fs instructions are. The docs tell users to pass `tk.Instructions` in AgentConfig.Instructions.
9. `MemoryTools.Instructions` are not added to the prompt automatically.

### Knowledge

1. The agent injects only the first 200 characters of each knowledge match (see Core 6).
2. knowledgetools `SearchKnowledge` marshals full Documents including Embeddings, which makes tool outputs very large.
3. `PDFKnowledgeBase.Search` passes nil filters. `PDFConfig.Password` is unused. PDF overlap is counted in words while ChunkSize is counted in characters.
4. Qdrant `convertCondition` supports only Equal/In/Range and silently drops other operators. QdrantConfig has no API key or TLS.
5. Most readers do not set `Document.ID`, and LoadDocuments does not generate IDs. pgvector Insert is a plain INSERT, so re-running `LoadDocuments(recreate=false)` with the same IDs hits duplicate keys; Upsert must be called directly.
6. `SearchFilters.Exclude` is ignored. `SearchWithFilterExpr` skips the reranker and query transformer.
7. Weaviate, MongoDB, Redis, ClickHouse, SingleStore, SurrealDB and Milvus do not persist metadata. Chroma uses the deprecated /api/v1. Pinecone Drop is a no-op. LightRAG `LoadDocuments(recreate=true)` wipes the server.
8. postgres/mysql/singlestore storage cannot be a ContentsDB. `NewBaseKnowledge` creates `<name>_knowledge.db` in the working directory as a side effect. LoadDocuments prints progress bars to stdout and only warns on Create failure.
9. pgvector always creates an HNSW index, so 4096-dimension embedders (the Nebius default) fail on pgvector.
10. AgenticChunking uses `context.Background()` and cannot be cancelled. SemanticChunking makes one embedding call per sentence.
11. The Cohere embedder uses InputType search_document for queries too.
12. The embedder package doc.go comments are in Portuguese.
13. `knowledge.NewPDFKnowledgeBase` creates its default contents DB with a random UUID on every start, so the knowledge db_id changes on each restart.

### Memory, sessions, learning, culture

1. agno/memory/memory.go:72: `Memory.UpdateMemory` calls `DB.GetUserMemories(ctx, "")`, so it never finds memories stored under a user and always returns "memory not found". The docs tell users to update through `DB.UpdateUserMemory`.
2. agno/agent/agent.go (~2449): the agent keeps the last 10 memories (`userMemories[len-10:]`), but memory/sqlite `GetUserMemories` orders by created_at DESC, so the 10 oldest memories are injected, not the newest.
3. agno/agent/agent.go (~2861): session summaries trigger on `len(session.runs)%5`, and runs are capped by NumHistoryRuns, so with NumHistoryRuns below 5 no summary is ever written. Summaries also need a DB, and the summary is never added back to the prompt.
4. agno/agent/agent.go (882-912): `saveSessionState` writes the in-memory map over `SessionData["session_state"]`. Calling SetSessionState in a new process before the session has loaded wipes the stored state.
5. Unused AgentConfig fields: StoreMedia, StoreToolMessages, StoreHistoryMessages, ReadChatHistory, EnableAgenticCulture, UpdateCulturalKnowledge, ReasoningPersistence.
6. agno/culture/manager.go: the cache is a plain map with no mutex (data race under concurrent runs); there is no DB persistence and ExtractCulturalInsights is a no-op.
7. agno/learning/write_gate.go: some regexes in raw strings use doubled backslashes (`\\s`, `\\.`, `\\b`), so the email, deep-path, Windows-path and customer_id patterns never match. The "now" entry in looksUnstable also matches words like "know".
8. `storage.AgentRun.Metrics` is always an empty map, so run metrics are not persisted and CalculateMetrics shows zero tokens and cost.
9. Only the model and compression_model types are recorded in RunMetrics; memory, summary, compaction and learning models are not tracked.

### Database

1. SqliteStorage needs a non-empty TableName and an explicit `CreateTables(ctx)`. Without them the agent only logs "failed to load session" and persists nothing. Several cookbooks skip one or both (06_agent_with_storage, agents/read_chat_history). Suggest defaulting TableName to agno_sessions and creating tables lazily.
2. sqlite `ensureDir` is a no-op, so a DBFile in a missing directory fails.
3. The SqliteStorage runs table is hard-coded to agent_runs, whatever TableName is.
4. `postgres.NewPostgresStorage` / PostgresStorage is a dead legacy type that implements neither storage.DB nor storage.Storage. The docs point to `postgres.New`.
5. The agent's `readOrCreateSession` always stores AgentID "default-agent", so metrics and search by agent_id cannot tell agents apart.
6. `kvstore.Store.DeleteSession` deletes from the current mode's collection, so a store in TeamMode deletes team sessions, not agent sessions.

### AgentOS

1. agno/os/handlers.go configHandler: `GET /config` is hardcoded. It ignores AgentOSConfig, always returns empty teams and workflows, and uses `agent.GetRole()` as the description.
2. agno/os/runs.go: a run on `POST /agents/{id}/runs` that pauses for HITL is reported as RunError when streaming (RunPausedError) or as COMPLETED when not, with no RunPaused event and no requirements.
3. agno/os/additional_handlers.go `searchKnowledgeHandler` accepts filters, search_type and vector_db_ids and ignores them. The content list ignores sort_by and sort_order (TODO).
4. `Serve()` calls `GetApp()` again and builds a new router, so routes added to the router from an earlier `GetApp()` are silently dropped.
5. AgentOSSettings replaces the defaults as a whole: passing Settings without Timeout gives no timeout, and without EnableCORS turns CORS off.
6. The OS Database interface has only the in-memory implementation.
7. The AgentOS never reads OS_SECURITY_KEY or JWT_VERIFICATION_KEY from the environment, unlike Python, and defaults to port 8080 (Python uses 7777).
8. agno/os/README.md is stale: wrong routes (/api/v1/...) and wrong field names.

### Guardrails, HITL, reasoning, skills

1. `Agent.Reason` and the default reasoning step read `resp.Messages[0].Thinking`, so a ReasoningModel that does not return its thinking adds empty steps. Its invoker ignores the messages it is given and re-runs the original prompt each time (up to ReasoningMaxSteps identical calls). It only runs when ReasoningModel is set, and a custom ReasoningAgent also needs ReasoningModel.
2. Skills: `SkillsUseAll` only bypasses `SkillsToUse` when Debug is true (`if config.SkillsUseAll && agent.debug`). The cookbook/agents/skills/custom-skills comment saying custom skills are always active is wrong: SkillsToUse filters every loaded skill.
3. RateLimitGuardrail, LoopDetectionGuardrail and SemanticSimilarityGuardrail read user_id and run_id from the agent's constructor context. The agent never sets them per run, so all runs share one counter; in InputGuardrails, LoopDetection then rejects every (N+1)th run of the agent.
4. ToolGuardrails receive `method_name` as the full model-facing name (for example `Files_Delete`), and `tool_name` is `Files.Files_Delete` (the toolkit name appears twice).

### Evals, tracing, multimodal

1. cookbook/eval/reliability/main.go expects tool name "Multiply", but `toolkit.Register` stores methods as `<toolkit Name>_<method>`, so the model calls "math_Multiply" and the eval always fails. Fix the cookbook.
2. cookbook/observability/main.go claims the framework creates spans for Run, Model Invoke and Tool Calls. It does not: neither agno/utils/telemetry nor agno/tracing is wired into agent/team/workflow; only AgentOS (Telemetry option) creates HTTP request spans.
3. Two overlapping tracing setups exist: agno/utils/telemetry (InitTracer, used by AgentOS) and agno/tracing (OTelTracer).
4. `models.CapabilitiesFor` reports Vision for ollama, aws and others, but those native clients never convert media; only openai/client (and the openai/like presets), openai/responses, anthropic and gemini/vertexai do.
5. `agent.Image` lacks Detail, so `models.Image.Detail` can never be set through `agent.WithImages`.
6. `AccuracyEval.Run` calls `Agent.Run(input)` without WithContext, so cancelling ctx does not stop the agent part.
