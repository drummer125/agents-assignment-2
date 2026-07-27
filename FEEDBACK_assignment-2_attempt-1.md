## Grade: 100 / 100

**Assignment:** Google Workspace Assistant + GitHub MCP (ADK)  
**Attempt:** 1 of 2  ·  **Graded:** 2026-07-27  ·  Commit `cfd9e9c`

<!-- late-penalty:begin -->
### Late submission — penalty excused

This assignment was submitted **16.92 days late**. Course policy would normally deduct **5% per day** (a 84.6% deduction, which would have reduced this grade to 15.4/100).

**The instructor has excused the late penalty for this assignment under course policy.** No deduction has been applied, and the recorded grade is the full merit score of **100 / 100**.
<!-- late-penalty:end -->

### Score breakdown
| Criterion | Max | Earned | Notes |
|-----------|-----|--------|-------|
| tool_design | 18 | 18 | Five tools (list_upcoming_events, find_available_slots, create_event, check_conflicts, reschedule_event) collected into the calendar_tools list, well past the 3+ requirement. Every parameter is typed, and the docstrings carry explicit negative routing guidance — list_upcoming_events:73 says 'Do NOT use this tool when the user wants to find a specific free time slot (use find_available_slots)'. Helpers (_now_utc, _to_rfc3339, _summarize_event) are underscore-prefixed so they stay out of the tool surface. (`workspace_assistant/tools/calendar_tools.py:421`) |
| agent_instructions | 14 | 14 | SYSTEM_INSTRUCTION routes each intent to a named tool, mandates RFC 3339 with a stated default timezone and puts normalisation of 'tomorrow at 2pm' on the model, defines behaviour on error status, and sets a safety rule requiring confirmation before events with external attendees or before writing to public GitHub repos — while explicitly allowing read-only and personal operations to proceed, so the confirmation rule does not degrade the flow. (`workspace_assistant/agent.py:44`) |
| error_handling | 14 | 14 | Every tool wraps its API call and returns {status, message} on failure. Handlers are layered rather than blanket: HttpError is caught separately and surfaces e.reason, find_available_slots adds a ValueError arm at line 225 for malformed date input, and a final Exception arm catches the rest. The module docstring states the return convention up front. (`workspace_assistant/tools/calendar_tools.py:106`) |
| functionality | 14 | 14 | Calls are correct against the Google Calendar API via get_calendar_service(). list uses singleEvents=True together with orderBy='startTime' (the API requires the former for the latter to expand recurring events), the time window is built from timezone-aware UTC datetimes, and create_event sets sendUpdates='all' only when attendees are present so solo events do not trigger notification mail. maxResults is clamped to 50 by the tool itself — a conservative cap chosen by the student, not an API limit. (`workspace_assistant/tools/calendar_tools.py:94`) |
| code_quality | 10 | 10 | create_agent() wires the tools into an LlmAgent with the model from Settings. The codebase is sectioned with banner comments, every function is documented, and the sys.path shim at agent.py:28 is explained in the module docstring — it exists because ADK imports the module as a package while the test harness imports it top-level. (`workspace_assistant/agent.py:124`) |
| mcp_configured | 10 | 10 | get_github_mcp_toolset() returns an McpToolset over StdioConnectionParams wrapping StdioServerParameters for @modelcontextprotocol/server-github, with the PAT injected into the subprocess env. Attached to the agent at agent.py:138. A second file-driven variant (line 97) reads mcp_config.json and resolves ${VAR} placeholders. (`workspace_assistant/tools/mcp_tools.py:66`) |
| github_queries | 15 | 15 | GitHub capability is routed entirely through the MCP toolset rather than hand-rolled API calls, covering repos, issues, PRs, files, commits, branches and code search, and the reflection records a session in which the agent discovered and reported six PR/issue tools. The four-tool filter on the exported root_agent is a property of the bonus mechanism and is assessed there, not charged again here. (`workspace_assistant/tools/mcp_tools.py:144`) |
| mcp_error_handling | 5 | 5 | Missing-token handling checks both absence and the placeholder values shipped in .env.example (ghp_xxx / github_pat_xxx), then raises with the URL to generate a real token. The system instruction (agent.py:91) additionally tells the agent that MCP tools raise rather than return status dicts, and to report the failure instead of fabricating a result. (`workspace_assistant/tools/mcp_tools.py:53`) |
| _bonus_ | +25 | +24 | |
| Integrity deduction | — | 0 | Provided files unmodified |
| **Total** | **100** | **100** | |

### What went well
- The tool docstrings are written for the model rather than for a human reader, and it shows. Each one states when to use the tool and, crucially, when not to — workspace_assistant/tools/calendar_tools.py:73 names the two sibling tools that a given request should route to instead. That negative guidance is one of the most effective levers on tool-selection accuracy.
- The submission handles a broken requirement the right way. defer_loading=True does not exist on McpToolset in any google-adk release that could be checked; rather than fake it, silently skip it, or claim it worked, the student identified the gap, implemented the closest supported mechanism, measured the result, and stated the trade-off plainly in both the code and the reflection (mcp_tools.py:288). Documenting the limitation honestly is worth more than a passing screenshot would have been.
- Error handling is layered rather than uniform: HttpError is caught separately so the Google-supplied reason reaches the user, find_available_slots adds a ValueError arm for malformed dates, and a final catch-all prevents leaks. The system instruction then tells the agent what to do with a status of error, so the contract holds end to end.
- The reflection runs to 2,410 words against the rubric's 200-word minimum, including a debugging narrative about the ADK-versus-test-harness import contexts that led to the sys.path shim, and a token-comparison table with the method shown rather than a bare percentage.

### What to improve (actionable)
- The shipped root_agent advertises more than it can do. search_github_tools returns any of 21 catalogued tools, but the deferred toolset is filtered to four, so a model that follows your own discover-then-invoke instruction can be told merge_pull_request exists and then fail to call it. Since defer_loading is unavailable, the honest options are to filter search results to the callable set, or to have the catalogue entry say which tools require switching to the eager agent.
- workspace_assistant/tools/mcp_tools.py:351 executes get_github_mcp_toolset() at import time to build the module-level mcp_tools list. That raises ValueError on any import when the token is unset — including for someone running only the calendar half. Making it a factory call at agent-construction time, or wrapping it in a try, would keep an unconfigured GitHub setup from breaking Part 1.
- GITHUB_TOOLS_CATALOG (mcp_tools.py:144) is a hand-maintained copy of the server's tool list, so it will drift as @modelcontextprotocol/server-github changes. You note this is deliberate to avoid per-query latency; caching a live listing once per process would keep the speed and remove the drift.
- The keyword scorer at mcp_tools.py:277 matches with `t in h or h in t`, so short tokens match loosely — a query containing 'pr' also hits 'profile' and 'project'. Requiring exact token equality, or a minimum length before substring matching is allowed, would tighten discovery.
- Two docstrings still claim the shipped code uses defer_loading: the module header at workspace_assistant/agent.py:6 says create_agent_with_tool_search() 'uses defer_loading', and agent.py:153 describes '(c) a deferred McpToolset shell (defer_loading=True)'. Your account in mcp_tools.py:288 is the accurate one. Since a reader may open agent.py first, bring those two lines into line with it — the honest version is the more impressive one, and leaving the overclaim in place undercuts it.
- workspace_assistant/tools/calendar_tools.py:79 tells the model 'Values above 50 will be capped at 50 by the Google Calendar API'. That is not an API limit — events.list accepts maxResults up to 2500 and defaults to 250. The 50 is your own clamp at line 98, which is a sensible conservative default. Worth rewording to say so, because a docstring is what the model reads: as written it teaches the agent a constraint that does not exist, which could stop it asking for a larger page when a user genuinely wants one.

### Automated checks
- ✅ All required files implemented
- ✅ Provided files unmodified
- ✅ 0/0 output artifacts committed
- ✅ Reflection 2410 words

### Resubmission
You may resubmit **once**. Push fixes to this repo, then notify the instructor; we'll re-grade as **Attempt 2 (final)**. This is attempt 1 of 2.

---
*Graded automatically with Claude Code against the course rubric. Questions → contact the instructor.*
