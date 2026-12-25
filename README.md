# English Poster Studio

Design one English poster with all lettering and art generated together. The skill finds a palette online, inspects the draft and revises the whole page. It supports reference images, PNG delivery and an optional single-image PDF.

[Install through ChatGPT](https://chatgpt.com/?q=Install%20English%20Poster%20Studio%20from%20https%3A%2F%2Fgithub.com%2FShancypolo%2Fenglish-poster-studio%20verbatim%20using%20the%20Plugin%20Creator%20plugin.%20Follow%20README.md.%20Use%20only%20the%20cloud%20browser%20for%20GitHub.%20Do%20not%20control%20my%20browser%20or%20computer.%20After%20verified%20installation%2C%20return%20a%20prefilled%20ChatGPT%20link%20choosing%20English%20Poster%20Studio%20in%20the%20prompt.%20Say%3A%20Try%20creating%20a%20poster%20here.%20Remember%20to%20use%20this%20plugin%20the%20next%20time%20you%20create%20a%20poster.) · [Read the skill](SKILL.md)

Open the installation link and, if prompted, send the prefilled request in a ChatGPT session with Plugin Creator and cloud browsing available. The public skill becomes a private plugin in your own workspace. Your poster brief stays out of this repository.

The self-contained workflow includes reusable poster prompts, brief-specific inspiration research, typography and palette planning, and a visual proofing checklist. The references below are credits only. If the prompt is already running when the link opens, there is no need to send it twice.

## Installation instructions for the AI

1. Use the cloud browser for GitHub access. Do not operate the user's browser, desktop or computer. Use the Plugin Creator plugin and its cloud workspace for packaging. No local installation, GitHub credentials or API keys are needed.
2. Retrieve the complete [raw SKILL.md](https://raw.githubusercontent.com/Shancypolo/english-poster-studio/d1f2f5edb1b986aad6a1e643ff079d3f7d422246/SKILL.md) pinned to this release. A cached main-branch URL can return an older version. Use the original file bytes, including YAML front matter, whitespace and final newline. Do not use rendered HTML, paraphrase the skill or install the README. Verify SHA-256 against the value below. If the raw URL fails, is truncated or fails verification, use the cloud workspace to retrieve the repository archive or GitHub Contents API response and extract the original bytes. Stop if exact retrieval or verification is impossible.
3. Package the unchanged file at `skills/english-poster-studio/SKILL.md`. Add `skills/english-poster-studio/agents/openai.yaml` with the two lines shown below. Create the minimal plugin manifest using Plugin Creator's current requirements. Set the name to `english-poster-studio`, display name to English Poster Studio and version to 7.3.0 for a new install. Default prompt should explicitly invoke English Poster Studio and ask for a poster brief. Include no external app connection, MCP server, hooks or executable scripts.
4. Check for an existing matching private plugin, including an uninstalled one, before creating a duplicate. If identical, reuse it and reinstall if needed. Update only a verified earlier version of this same plugin when authorized. Preserve unrelated or customized plugins. Create a private plugin with Plugin Creator when needed. Read back the saved skill and verify its hash. Check installation status separately from package creation. If user activation is still required, provide the returned activation link and describe what remains. Never claim installation until confirmed.
5. After successful installation, return the two lines below. Use a host-provided plugin-selected composer link if the host supplies one with the same prefilled request. Otherwise use the link here, which explicitly chooses the plugin by name in the prompt. If a plugin chip is needed, also offer the installed plugin's Try in chat action. Do not invent URL parameters or claim a chip was selected without verification.

[Try creating a poster here.](https://chatgpt.com/?q=Use%20the%20English%20Poster%20Studio%20plugin%20to%20create%20a%20one-page%20English%20poster.%20Ask%20me%20for%20my%20brief.)  
Remember to use this plugin the next time you create a poster.

## Verification

SHA-256 of the raw skill file

```text
5460d00b73df2236cee7d8bb5c4c113bf5bfdfe5c90180d21a32167d48a1615d
```

Invocation policy

```yaml
policy:
  allow_implicit_invocation: false
```

## References

Techniques were drawn from Impeccable, No AI Design Slop, Game Visual QA, ImageGen and the following poster guides. These are background credits only. Keep them off the poster.

- [Venngage · poster](https://venngage.com/blog/make-poster-with-chatgpt/)
- [Ideogram](https://ideogram.ai/tools/ai-poster-generator/)
- [Fashion editorial](https://www.reddit.com/r/ChatGPT/comments/1xcm0bx/3_ways_to_use_gpt_image_25_for_fashion_poster/)
- [Der Bildgestalter](https://www.derbildgestalter.de/blog/ki-poster-erstellen/)
- [Stephano Brooke](https://stephanobrooke.ai/biblioteca/20-estilos-de-diseno-grafico-para-posters-con-chatgpt/)
- [AI2Face](https://ai2face.com/zh/blog/afisha-nejroset)
- [Lunart](https://lunart.app/ja/ai/poster-generator)
- [StudyAI](https://studyai.ru/plakat/)
- [Zyco Digital](https://zycodigital.com/blog/yapay-zeka-ile-afis-tasarimi/)
- [Vita su Marte](https://www.vitasumarte.com/2026/09/trasformare-foto-poster-illustrati-ai-prompt.html)
- [Kompozy](https://kompozy.io/guides/ai-generated-posters)
- [Venngage · design briefs](https://venngage.com/blog/graphic-design-ai-prompts/)
- [Linocut](https://linocut.ai/blogs/create-ai-posters-better-typography/)
- [Paper cut](https://www.reddit.com/r/PromptEngineering/comments/1w0i2cj/prompt_share_a_prompt_ive_been_using_to_turn/)
- [CapCut](https://www.capcut.com/ideas/ai-image/ai-image-for-typography-posters)
- [Pict AI](https://pict.ai/blog/how-to-create-poster-with-ai/)

Additional background on [composition](https://www.cooperhewitt.org/2015/02/05/cooper-hewitt-to-present-special-exhibition-how-posters-work/), [typography](https://practicaltypography.com/typography-in-ten-minutes.html), [color](https://color.adobe.com/create/color-wheel) and [contrast](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html).
