# Research: swappable AI provider for Suggestions

Ticket: [#5](https://github.com/jim-at-jibba/music-tui/issues/5) · Researched 2026-12-17 · Map: [#1](https://github.com/jim-at-jibba/music-tui/issues/1)

## Question

How should Suggestions call an AI provider so the provider is easy to swap? Specifically:

- the Anthropic API's server-side web search tool from Go: official SDK, request shape, cost per search, rate limits
- structured (JSON) output for Tag values
- a minimal provider interface so OpenAI or a local model can be added later, and which of those lack web search

## Short answer

- **Write a small in-repo `Suggester` interface** (one method: Track in, Suggestion out) with one adapter per provider, each built on that provider's **official Go SDK**. Don't use a multi-provider library. The feature we need most is server-side web search, and every provider configures it differently. The multi-provider libraries either don't support Anthropic's web search or expose it only through provider-specific options, so swapping providers would still mean provider-specific code ([details](#multi-provider-go-libraries)).
- **The Anthropic adapter** uses `github.com/anthropics/anthropic-sdk-go/v2` (v2.24.0, Go 1.25+), the `web_search_20260318` server tool with `max_uses` around 5, and a **strict client tool `submit_suggestion`** to return the Tag values. Claude searches on Anthropic's servers, then calls `submit_suggestion`. Its `input` is the Suggestion, checked against the schema.
- **Cost:** about **$0.03–0.11 per Suggestion**, mostly the $10 per 1,000 searches fee, so **about $1.50–5 for the whole 45-Track Library**, depending on the model. Rate limits don't matter at this scale.
- **Web search support by provider:** Anthropic and OpenAI both run search on their servers, so the app does no searching itself. A local model (Ollama) has no built-in search. Its adapter must run the search loop in the app, or run without search and guess from the filename alone.

## Anthropic: server-side web search from Go

### SDK

- Official SDK: [`anthropics/anthropic-sdk-go`](https://github.com/anthropics/anthropic-sdk-go), import path `github.com/anthropics/anthropic-sdk-go/v2`. Latest release **v2.24.0** (2026-12-16). Requires **Go 1.25+** (README).
- Model constants: `anthropic.ModelClaudeHaiku5_5`, `ModelClaudeSonnet5_5`, `ModelClaudeOpus5_5` (`message.go`). Model IDs: `claude-haiku-5-5`, `claude-sonnet-5-5`, `claude-opus-5-5`.
- Web search tool params: `WebSearchTool20250305Param` and `WebSearchTool20260318Param`, with fields `MaxUses`, `AllowedDomains`, `BlockedDomains`, `AllowedCallers`, `UserLocation` (2025 version only), `CacheControl` and `Strict` (`message.go`).
- Usage reporting: `Usage.ServerToolUse.WebSearchRequests` gives the number of searches billed (`ServerToolUsage` in `message.go`). The app can use this to show a running cost.

### Tool versions

From the [web search tool docs](https://platform.claude.com/docs/en/agents-and-tools/tool-use/web-search-tool):

| Version | What it adds |
|---|---|
| `web_search_20250305` | Basic search. Every result goes into the context window. |
| `web_search_20260209` | **Dynamic filtering**: Claude writes code that filters results before they reach its context, which cuts input tokens. Available on Claude 4.6 and later models. |
| `web_search_20260318` | Adds `response_inclusion` (`"excluded"` drops raw result blocks that code execution already used from the response). |

Dynamic filtering runs through code execution, which the API sets up automatically. Code execution is free when used with `web_search_20260209` or later ([pricing](https://platform.claude.com/docs/en/about-claude/pricing#code-execution-tool)). If a model rejects it with a 400 error, set `allowed_callers: ["direct"]` to get the basic behaviour back ([server tools](https://platform.claude.com/docs/en/agents-and-tools/tool-use/server-tools#zdr-and-allowed-callers)).

### Request shape

From the [web search tool docs](https://platform.claude.com/docs/en/agents-and-tools/tool-use/web-search-tool):

```go
client := anthropic.NewClient() // reads ANTHROPIC_API_KEY from env

resp, err := client.Messages.New(ctx, anthropic.MessageNewParams{
	Model:     anthropic.ModelClaudeSonnet5_5,
	MaxTokens: 4096,
	System:    []anthropic.TextBlockParam{{Text: suggestSystemPrompt}},
	Messages: []anthropic.MessageParam{
		anthropic.NewUserMessage(anthropic.NewTextBlock(trackPrompt)), // filename, duration, current Tags
	},
	Tools: []anthropic.ToolUnionParam{
		{OfWebSearchTool20260318: &anthropic.WebSearchTool20260318Param{
			MaxUses: anthropic.Int(5),
		}},
		{OfTool: &submitSuggestionTool}, // strict client tool, see below
	},
})
```

JSON tool definition fields: `type`, `name: "web_search"`, `max_uses`, either `allowed_domains` or `blocked_domains` (sending both returns a 400), `user_location`, `allowed_callers`, and `response_inclusion` (20260318 only).

### Response and control flow

- The response `content` interleaves `text`, `server_tool_use` (the search query, with an id prefixed `srvtoolu_`) and `web_search_tool_result` (with `url`, `title`, `page_age` and an opaque `encrypted_content`) blocks. Final text carries `web_search_result_location` citations. Citations are always on for web search. ([docs](https://platform.claude.com/docs/en/agents-and-tools/tool-use/web-search-tool#response))
- **`pause_turn`:** the API can pause a long search turn. To continue, send the assistant content back unchanged with the same tools, and repeat until `stop_reason` is something else. Cap the number of loops. ([server tools](https://platform.claude.com/docs/en/agents-and-tools/tool-use/server-tools#the-server-side-loop-and-pause-turn)) The Go SDK's `response.ToParam()` converts a response into the assistant message for this.
- **Mixed tool calls:** if Claude calls `web_search` and a client tool such as `submit_suggestion` in the same parallel group, the API doesn't run the search and returns `stop_reason: "tool_use"` ([server tools](https://platform.claude.com/docs/en/agents-and-tools/tool-use/server-tools#mixing-server-tools-and-client-tools-in-one-turn)). For us that's acceptable: if `submit_suggestion` is present, take it. The system prompt should say to call it only after searching.
- **Search errors arrive inside a 200 response** as a `web_search_tool_result_error` with `error_code` set to `too_many_requests`, `invalid_tool_input`, `max_uses_exceeded`, `query_too_long`, `request_too_large` or `unavailable`. Failed searches are not billed. ([docs](https://platform.claude.com/docs/en/agents-and-tools/tool-use/web-search-tool#errors))
- Web search can be disabled for an organization in the Console. Requests then fail with a 400 `invalid_request_error`. The app should show this clearly, not as a generic failure.

### Cost per search

- **$10 per 1,000 searches** ($0.01 each), plus normal token prices. Search results count as input tokens. Each search counts as one use however many results it returns, and failed searches aren't billed. ([pricing](https://platform.claude.com/docs/en/about-claude/pricing#web-search-tool))
- Searches through the Batch API cost the same; tokens there are 50% off.

### Rate limits

Start tier, the lowest standard tier ([rate limits](https://platform.claude.com/docs/en/api/rate-limits)):

| Model | RPM | ITPM | OTPM |
|---|---|---|---|
| Claude Opus 5.5 | 4,000 | 2,000,000 | 400,000 |
| Claude Sonnet 5.5 | 4,000 | 2,000,000 | 400,000 |
| Claude Haiku 5.5 | 4,000 | 2,000,000 | 400,000 |

- Start tier caps spend at $500/month. Brand-new organizations may begin on a lower "Evaluation" tier.
- **Ramp limits:** a sudden burst can return a 429 with `error_code: "ramp_limit_exceeded"` even below these limits. If "suggest all" runs 45 Tracks, it should use small concurrency (2–4) and respect `retry-after`. The SDK retries 429s automatically.
- Web search has a separate organization-level throttle. The docs mention it for the Batch API and show its value only in the Console.
- None of this matters for a 45-Track personal Library.

## Structured output for Tag values

There are two ways to get typed Tag values, and both are generally available (no beta header).

1. **JSON outputs:** `output_config.format = {type: "json_schema", schema: …}`. In the Go SDK this is `OutputConfig: anthropic.OutputConfigParam{Format: anthropic.JSONOutputFormatParam{Schema: …}}`. The final text block is valid JSON for the schema. ([structured outputs](https://platform.claude.com/docs/en/build-with-claude/structured-outputs))
2. **Strict tool use:** a client tool with `strict: true`, whose `input` is checked against its `input_schema`. The docs say this can be combined with other tools and with JSON outputs ([structured outputs, "using both"](https://platform.claude.com/docs/en/build-with-claude/structured-outputs)).

**Recommendation: use a strict `submit_suggestion` tool.** Reasons:

- With web search the response has several text blocks: narration before searching, then text with citations. The docs say grammars apply only to "Claude's direct output, not to tool use calls, tool results". They don't say how JSON outputs behave on a turn that also contains server-tool calls and their always-on citations. Citations on user documents plus `output_config.format` is a documented 400 ([citations](https://platform.claude.com/docs/en/build-with-claude/citations)). Web search citations aren't mentioned either way. A tool call avoids the question, because the Suggestion is one `tool_use` block with an already-parsed `input`.
- Tool or function calling with a JSON schema also exists on OpenAI and Ollama, so every adapter can use the same pattern.
- Fallback: if a quick test shows `output_config.format` plus web search works cleanly, either approach is fine. The `Suggester` interface hides the choice.

Schema limits that matter here ([structured outputs › JSON Schema limitations](https://platform.claude.com/docs/en/build-with-claude/structured-outputs)):

- `additionalProperties: false` is required on objects.
- No `minimum`/`maximum`/`minLength`, so validate Year and Track number in Go.
- At most 24 optional properties and 16 union-typed (`["string","null"]`) properties per request.
- Make every field **required** and use `""` or `0` for "unknown". This avoids union types and fixes the property order.
- `enum` casing isn't guaranteed, so compare case-insensitively (only relevant if `confidence` is an enum).
- A schema's first use adds compile latency. Compiled schemas are cached for 24 hours.

Suggested schema. Artwork is left out: the model can't return image bytes, so artwork lookup is a separate question.

```json
{
  "type": "object",
  "properties": {
    "title":        {"type": "string"},
    "artist":       {"type": "string"},
    "album":        {"type": "string", "description": "Series or source, e.g. DnB360, Tiny Desk"},
    "album_artist": {"type": "string"},
    "genre":        {"type": "string"},
    "year":         {"type": "integer", "description": "0 if unknown"},
    "track_number": {"type": "integer", "description": "0 if unknown"},
    "confidence":   {"type": "string", "enum": ["high", "medium", "low"]},
    "notes":        {"type": "string", "description": "One or two sentences on what was found"},
    "sources":      {"type": "array", "items": {"type": "string", "format": "uri"}}
  },
  "required": ["title","artist","album","album_artist","genre","year","track_number","confidence","notes","sources"],
  "additionalProperties": false
}
```

The schema asks for `sources` URLs directly. The URLs could also be taken from the `web_search_result_location` citations, but a strict tool's input carries no citations.

## Rough cost per Suggestion (45-Track Library)

Assumptions per Suggestion:

- ~3 searches (the docs say single-fact queries "typically use 1–3")
- ~15k input tokens in total: system prompt, tool definitions, about 286 tokens of tool-use system prompt, and search results re-read across steps. The docs' single-search example used 6,039 input tokens. Dynamic filtering should bring this down.
- ~800 output tokens

Prices from [pricing](https://platform.claude.com/docs/en/about-claude/pricing).

| Model | Input $/MTok | Output $/MTok | Tokens | Searches | **≈ per Suggestion** | **≈ 45 Tracks** |
|---|---|---|---|---|---|---|
| `claude-haiku-5-5` | 0.10 | 0.50 | $0.002 | $0.03 | **$0.03** | **~$1.45** |
| `claude-sonnet-5-5` | 2 | 10 | $0.038 | $0.03 | **$0.07** | **~$3.05** |
| `claude-opus-5-5` | 4 | 20 | $0.076 | $0.03 | **$0.11** | **~$4.75** |

- Use 1–5 searches as the range: every Suggestion costs ±$0.02 from searches alone.
- The search fee is most of the cost on Haiku and about half on Sonnet. `max_uses` is the main control on cost.
- Re-running Suggestions after edits costs about the same each time. Prompt caching of the fixed system prompt and tools helps a little: cache reads are 0.05× input on Sonnet/Opus 5.5 and 0.1× on Haiku.
- **Default model: `claude-sonnet-5-5`, changeable in config.** For the whole Library the gap between models is only a few dollars, so pick on quality. A quick A/B on 5–10 real filenames with Haiku would settle whether the cheaper model is good enough.
- For comparison, OpenAI's web search also costs **$10 per 1,000 calls**, with search content billed at model rates ([OpenAI pricing](https://developers.openai.com/api/docs/pricing)). Costs would be similar.

## Other providers

| Provider | Search | How | Structured output |
|---|---|---|---|
| **Anthropic** | Server-side | `web_search_*` tool, the API runs it | Strict tool / `output_config.format` |
| **OpenAI** | Server-side | Responses API tool `{ "type": "web_search" }`; `filters.allowed_domains` (up to 100); `max_tool_calls`. Official Go SDK [`openai/openai-go`](https://github.com/openai/openai-go) (v4.12.0), built with `responses.ToolParamOfWebSearch(responses.WebSearchToolTypeWebSearch)`. ([guide](https://developers.openai.com/api/docs/guides/tools-web-search)) | Strict function tool or `text.format` json_schema (the web search guide doesn't say whether these combine; check when building that adapter) |
| **Ollama / local model** | **None built in** | Ollama's web search is a **hosted** API (`POST https://ollama.com/api/web_search`, needs an ollama.com account API key, max 10 results) that the **app must call** when the model asks. A fully local setup has no search unless the app adds its own client-side search tool (Ollama, Brave, etc.). ([Ollama docs](https://docs.ollama.com/capabilities/web-search)) | `format` / tool calling with a schema |

So "swap the provider" means two things:

1. Server-search providers (Anthropic, OpenAI) are a single API call: the adapter sends one request and reads the result.
2. Local models need a **client-side tool loop** in the adapter: model asks for `web_search` → app runs the search → sends results back → … → `submit_suggestion`. Write this loop only when a local adapter is actually built. A filename-only mode with no search is a cheap first local option.

## Multi-provider Go libraries

Checked 2026-12-17, by reading each repo's source on GitHub.

| Library | Activity | Anthropic server-side web search? |
|---|---|---|
| [`tmc/langchaingo`](https://github.com/tmc/langchaingo) v0.1.18 | Active, still 0.x | **No.** `WithWebSearch` / `WebSearchOptions` in `llms/options.go` is documented as "supported by OpenAI models like gpt-4o-search-preview". |
| [`cloudwego/eino`](https://github.com/cloudwego/eino) v0.9.24 + `eino-ext` | Active, 0.x | **Yes, but provider-specific.** `components/model/agenticclaude` declares `ServerToolNameWebSearch` and the result types as Claude-only extensions. |
| [`firebase/genkit`](https://github.com/firebase/genkit) Go v1.15.0 | Active | No web search support found in Go sources (code search for `WebSearch`). |
| [`mozilla-ai/any-llm-go`](https://github.com/mozilla-ai/any-llm-go) v0.10.0 | Small (163★) | No web search support found. |

These libraries unify plain chat and function calling. Our hard part is **server-side search, `pause_turn`, `encrypted_content` round-tripping and search-usage accounting**, and none of them hides that behind a common interface. Using one would add a large 0.x dependency and still need provider-specific code, and it would lag behind new tool versions: Anthropic shipped three web search versions in about a year, and the official SDK released v2.22 to v2.24 in a single week.

## Recommendation: minimal in-repo interface

```go
// package suggest

type Request struct {
	Path        string        // for logs only; never sent
	Filename    string        // base name, the main signal
	Duration    time.Duration
	CurrentTags Tags          // whatever is already embedded
	KnownAlbums []string      // existing Album values in the Library, for consistency
	KnownArtists []string
}

type Suggestion struct {
	Title, Artist, Album, AlbumArtist, Genre string
	Year, TrackNumber int  // 0 = unknown
	Confidence string      // high | medium | low
	Notes      string
	Sources    []string    // URLs
	Usage      Usage       // tokens + searches, for showing cost
}

type Suggester interface {
	Suggest(ctx context.Context, req Request) (Suggestion, error)
}
```

- **Registry and config:** `map[string]func(Config) (Suggester, error)` keyed by `provider = "anthropic" | "openai" | "ollama"`. Config fields: `provider`, `model`, `max_searches`, and optionally `allowed_domains`/`blocked_domains`. API keys come **only from the environment** (`ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, `OLLAMA_API_KEY`) and are never written to config or logs.
- **Shared parts** live outside the adapters: the system prompt, the JSON schema (written once as `json.RawMessage` so it serializes the same every time, which keeps prompt caching working; this is the SDK example's advice), and Go-side validation and normalization of years and track numbers.
- **Each adapter** (~150 lines): builds the request, loops on `pause_turn`, extracts the `submit_suggestion` input, and fills in `Usage`.
- **Testing:** a `fake` Suggester for TUI work and tests, plus one recorded-response test per adapter.
- **Bubble Tea:** call `Suggest` inside a `tea.Cmd` with a cancellable `context`. A Suggestion takes several seconds because of the searches, so show a spinner and let the user cancel.

## Open questions (candidate tickets)

1. **Artwork suggestions:** Artwork is an editable Tag, but the model can't return images. Should Suggestions include an artwork *URL* (e.g. from a source page) that the app downloads, keep the embedded YouTube-thumbnail PNG, or leave artwork out of AI entirely?
2. **"Suggest all" vs one at a time:** should the TUI offer bulk Suggestions for the whole Library (cost ≈ $1.50–5; concurrency and ramp limits; the Batch API halves token cost but is asynchronous), or only per Track?
3. **Suggestion consistency across the Library:** pass existing Album/Artist values in the prompt (as `KnownAlbums` above) so "DnB360" doesn't come back as "DnB 360"? This also decides what Library context leaves the machine.
4. **Privacy and what's sent:** only filename, duration and current Tags (proposed), never file contents or full paths? Worth stating in the spec.
5. **Spike to confirm:** one live call with Sonnet 5.5 and Haiku 5.5 on 5–10 real filenames, to check the token and search estimates, compare quality, and test whether `output_config.format` works cleanly with web search.

## Sources

- Anthropic, Web search tool: https://platform.claude.com/docs/en/agents-and-tools/tool-use/web-search-tool
- Anthropic, Server tools (pause_turn, allowed_callers, domain filtering): https://platform.claude.com/docs/en/agents-and-tools/tool-use/server-tools
- Anthropic, Structured outputs: https://platform.claude.com/docs/en/build-with-claude/structured-outputs
- Anthropic, Citations (incompatibility with structured outputs): https://platform.claude.com/docs/en/build-with-claude/citations
- Anthropic, Pricing: https://platform.claude.com/docs/en/about-claude/pricing
- Anthropic, Rate limits: https://platform.claude.com/docs/en/api/rate-limits
- anthropic-sdk-go v2.24.0 source (`message.go`, `examples/structured-outputs-raw`): https://github.com/anthropics/anthropic-sdk-go
- OpenAI, Web search guide: https://developers.openai.com/api/docs/guides/tools-web-search
- OpenAI, Pricing: https://developers.openai.com/api/docs/pricing
- Ollama, Web search: https://docs.ollama.com/capabilities/web-search
- langchaingo `llms/options.go`: https://github.com/tmc/langchaingo/blob/main/llms/options.go
- eino-ext `components/model/agenticclaude/consts.go`: https://github.com/cloudwego/eino-ext/blob/main/components/model/agenticclaude/consts.go
