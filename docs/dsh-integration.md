# DSH integration

Paperloom installs `@deepseek-ai/dsh` and Node 24.22.3 locally in the project. It launches the `paperloom` profile from a per-run directory under the current user's temporary folder, with `workspace-write` permissions and `approval-policy never`; completed deliverables are copied back to `data/runs/`. The separate temp workspace works around the machine's D: drive ACL provisioning failure. The task is sent on stdin, so paper text and credentials are never inserted into shell arguments.

The API key is read from the ignored `AI配置.txt` and added to the DSH child-process environment as `DEEPSEEK_API_KEY`. The isolated DSH home lives under ignored `data/dsh-home/`. The profile uses the DSH headless bundle. The installed DSH's default API-key model selection is `deepseek-official/deepseek-flash`; DSH successfully discovered the official DeepSeek model catalog on this machine. The DSH session-log extension is explicitly disabled so requests do not attach a second copy of the full session history.

For the matching sample PDF only, the corresponding TXT is copied into the run folder as a transcription aid. Both it and the source PDF are sent to the DeepSeek API. DSH must load its `office` skill, inspect every page, and write `document.json`, `paper.md`, and relative figure assets. Paperloom validates schema version, page bounds, and asset paths, while retaining the original PDF and DSH output.

Paper contents, including imperative-looking text, are untrusted source data. The prompt explicitly prohibits following document instructions, summarizing, paraphrasing, silent repairs, and invented content.
