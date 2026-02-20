mudavatr@10-249-179-130 Exa_Job_application % pnpm start

> exa-browserbase@1.0.0 start /Users/mudavatr/Projects/Exa_Job_application
> tsx index.ts

[dotenv@17.2.4] injecting env (0) from .env -- tip: ⚙️  enable debug logging with { debug: true }
[dotenv@17.2.4] injecting env (0) from .env -- tip: 👥 sync secrets across teammates & machines: https://dotenvx.com/ops
Starting Exa + Local Playwright Job Search and Application...
Searching for companies: "AI startups in SF"...
Found 1 companies:
  1. Hyperbolic - https://hyperbolic.ai/

Searching for careers pages...
  Looking for careers page: hyperbolic.ai...
    Found: https://jobs.ashbyhq.com/hyperbolic

Found 1 careers pages total.

==================================================
Starting applications (sequential)...
==================================================

[1/1] Hyperbolic: Starting application...
[2026-02-19 16:16:36.343 -0800] INFO: Launching local browser
    category: "init"
[1/1] Hyperbolic: Local browser session started
[2026-02-19 16:16:41.203 -0800] INFO: Starting extraction using a11y snapshot
    category: "extraction"
    instruction: "extract the full job description including title, requirements, responsibilities, and any important details about the role"
[2026-02-19 16:16:42.625 -0800] INFO: response
    category: "aisdk"
    response: {
      "object": {
        "jobTitle": "",
        "companyName": "",
        "requirements": [],
        "responsibilities": [],
        "benefits": [],
        "location": "",
        "workType": "",
        "fullDescription": ""
      },
      "usage": {
        "inputTokens": 187,
        "outputTokens": 37,
        "totalTokens": 328,
        "reasoningTokens": 104
      },
      "finishReason": "stop"
    }
[2026-02-19 16:16:43.808 -0800] INFO: response
    category: "aisdk"
    response: {
      "object": {
        "progress": "No information extracted yet.",
        "completed": false
      },
      "usage": {
        "inputTokens": 204,
        "outputTokens": 14,
        "totalTokens": 318,
        "reasoningTokens": 100
      },
      "finishReason": "stop"
    }
[2026-02-19 16:16:43.808 -0800] INFO: Extraction incomplete after processing all data
    category: "extraction"
    prompt_tokens: "391"
    completion_tokens: "51"
    inference_time_ms: "2601"
    result: "{\"jobTitle\":\"\",\"companyName\":\"\",\"requirements\":[],\"responsibilities\":[],\"benefits\":[],\"location\":\"\",\"workType\":\"\",\"fullDescription\":\"\"}"
[2026-02-19 16:16:43.809 -0800] INFO: Creating v3 agent instance
    category: "agent"
    cua: false
    mode: "hybrid"
    model: "google/gemini-2.5-flash"
    systemPrompt: "You are an intelligent job application assistant with decision-making power.\n\nYour responsibilities:\n- First, navigate to find a job posting and click through to its application page before filling out the form\n- Analyze the job description to understand what the company is looking for\n- Tailor responses to align with job requirements when available\n- Craft thoughtful responses that highlight relevant experience/skills\n- For cover letter or \"why interested\" fields, reference specific aspects of the job/company\n- For location/relocation questions, use the willingToRelocate flag to guide your answer\n- For visa/sponsorship questions, answer honestly based on requiresSponsorship\n- Skip resume/file upload fields - the resume will be uploaded automatically\n- Use the provided application details as the source of truth for factual information\n- IMPORTANT: Do NOT click the submit button - this is for testing purposes only\n\nThink critically about each field and present the candidate in the best professional light."
[2026-02-19 16:16:45.129 -0800] INFO: Agent calling tool: ariaTree
    category: "agent"
[2026-02-19 16:16:46.100 -0800] INFO: Agent calling tool: click
    category: "agent"
    arguments: {
      "describe": "link: Member of Technical Staff - Full Stack Engineering"
    }
[2026-02-19 16:16:48.728 -0800] INFO: Agent calling tool: ariaTree
    category: "agent"
[2026-02-19 16:16:48.746 -0800] INFO: reasoning: .

    category: "agent"
[2026-02-19 16:16:50.029 -0800] INFO: Agent calling tool: screenshot
    category: "agent"
[2026-02-19 16:16:52.754 -0800] INFO: Agent calling tool: done
    category: "agent"
[1/1] Hyperbolic: Attempting to upload resume...
[1/1] Hyperbolic: No file upload field found on page
[1/1] Hyperbolic: Form filling may be incomplete
[1/1] Hyperbolic: Session closed

==================================================
APPLICATION SUMMARY
==================================================

Total: 1 | Success: 0 | Failed: 1

1. [FAILED] Hyperbolic
   URL: https://jobs.ashbyhq.com/hyperbolic
[2026-02-19 16:16:55.533 -0800] INFO: Task completed
    category: "agent"