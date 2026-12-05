# Replicate: how to make this film again

For v0.6, as sent to Dinis on 3 Dec 2026. Pinned again for the version he signs. All paths are in SovereignWebsite/Site__Agent__Studio, branch dev.

1. **The version**: site/productions/higgsfield-showreel/v0.6/scenes.json at 41527dc (blocks, spans, narration, sources, `"player": 4`, voice speed 1.0).
2. **The scenes**, drawn by code, each a pure function of time: site/productions/lab/<id>/scene.js at
   - hf7-cover 486ee12, hf7-wall a5da529, hf7-plate-icons-lantern 8bf3d6e, hf7-story-posters 44641e6, hf7-mist 5b27a3f, hf7-words-clips 41527dc, hf7-look-retest 41527dc, hf7-end 4f1e03c.
3. **The pictures they use**: site/productions/lab/hf-assets/ at d6ccbe8 (web copies under 500 KB, manifest.json with each source and sha256); the originals in vault dc25nk5g.
4. **The player**: site/productions/assets/player4.js at e58cc9a (full bleed, captions, voice on the audio clock).
5. **The voice**: `python3 site/productions/_build/voice.py <version folder> <work folder>` (0d1aa19), Mistral voxtral-mini-tts-3, voice_3150, speed 1.0, lead 0.25 s and tail 0.7 s per line (the cover's lead set to 0.6 s by hand). Needs MISTRAL_API_KEY, never printed.
6. **The pages**: `python3 site/productions/_build/build.py` (f58b206) writes the version's page and manifest; it warns when a scene's length and its voice disagree.
7. **The checks**: `node site/productions/_build/frames.js higgsfield-showreel v0.6 <out> 8770` (review frames at 30, 60 and 93% of each block), `node site/productions/_build/margins.js higgsfield-showreel v0.6` (empty margins), `bash tools/check.sh --fast`; serve site/ on port 8770 first.
8. **The recording**: the player records the canvas and the voice in the browser; Dinis records the version he signs (no agent renders it).
9. **The Higgsfield tests themselves**: prompts/higgsfield/ (briefs and batch as sent); run through higgsfield.c's desk, judged in its ledger.
