# Models used

- **Higgsfield** (the subject of the film), through higgsfield.c's desk on account B, batch 1 and the retest, 29 Nov 2026. The tool asked for in each test is in prompts/higgsfield/batch-1.json and the briefs; what was actually run, its cost in credits and its verdict are in higgsfield.c's ledger (studio site/productions/higgsfield/ledger.json), which is the record, not this file.
- **Mistral voxtral-mini-tts-3**, voice voice_3150: the narration, the only use Dinis Cruz allowed for the Mistral key on this film. Use counted in ../film/mistral-usage.json.
- **Claude** (Anthropic) models: the film lead, the scene-smiths that wrote the code-drawn scenes, the critics and the synthetic viewers (briefs in prompts/sub-agents/). The production office (creative-director, design.c, c.maestro) reviewed as separate sessions.
- **Code**: three.js r187 (WebGL) in the browser draws every scene; the studio's player 4 plays them with the voice and captions.
