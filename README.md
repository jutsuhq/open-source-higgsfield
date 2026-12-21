# Open Source Higgsfield [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

There are 139 open-source Higgsfield AI alternatives in this list: 129 GitHub projects from ComfyUI's #OpenSourceHiggsfield challenge (October 2026), 16 of them prize winners, and 10 older ones. They cover character swap, effects, camera re-shoots, films and full studios.

This is an unofficial community list. It is not affiliated with or endorsed by Higgsfield or Comfy.

## From the maintainers

Open-source tools by [Jutsu Studio](https://jutsustudio.com/) for Higgsfield and AI video, by task:

- **Higgsfield desktop app for Mac:** [Jutsu Studio](https://github.com/jutsuhq/jutsu-studio), a native macOS app and AI video generator for 14 Higgsfield models, with a bundled MCP server for Claude Code.
- **Higgsfield desktop app for Windows and Linux:** [Jutsu Studio for Windows and Linux](https://github.com/jutsuhq/higgsfield-desktop).
- **Higgsfield app for iPhone and iPad:** [Jutsu for iPhone](https://github.com/jutsuhq/jutsu-studio-ios).
- **MCP server for AI video generation:** [AI Media Router](https://github.com/jutsuhq/ai-media-router), Seedance, Kling, Veo, Wan and FLUX across 40+ providers with your own keys.
- **Higgsfield API tools:** [Higgsfield Gateway](https://github.com/jutsuhq/higgsfield-gateway), a Cloudflare Workers gateway with spending caps, signed webhooks and a typed client.
- **Claude Code skill for Seedance 2.5 prompts:** [Higgsfield Seedance Prompt Skill](https://github.com/jutsuhq/higgsfield-seedance-prompt-skill).
- **Character swap:** [Swapjutsu](https://github.com/jutsuhq/swapjutsu-seedance-character-swap) on a Mac, [Kawarimi](https://github.com/jutsuhq/kawarimi-local-character-swap) locally on an NVIDIA GPU (Windows and Linux).
- **Faceless short videos on a Mac:** [Content Factory](https://github.com/jutsuhq/content-factory).
- **AI video and image API prices:** [ai-media-api-prices](https://github.com/jutsuhq/ai-media-api-prices), updated daily.

## At a glance

| | |
| --- | --- |
| Projects | 139: 129 from the challenge, 10 older |
| Prize winners | 16, Best Overall: [ComfyUI Panorama Stickers](https://github.com/nomadoor/ComfyUI-Panorama-Stickers) ([Winners](#winners)) |
| Most starred challenge project | [OPENjutsu](https://github.com/D3voz/openjutsu), ★ 2,944 |
| Licenses | MIT 80, Apache-2.0 24, GPL-3.0 16, AGPL-3.0 10, none 9 |
| Stars and licenses as of | 2026-12-21 |
| Machine-readable data | [data/projects.json](data/projects.json) |
| Rebuild | `node scripts/build.mjs` |
| List license | CC0 1.0 |
| Website | [jutsustudio.com/open-source-higgsfield](https://jutsustudio.com/open-source-higgsfield/), the same list by category |

## By category

| Category | Projects | Most starred |
| --- | --- | --- |
| [Character swap (Openjutsu)](#character-swap-openjutsu) | 15 | [OPENjutsu](https://github.com/D3voz/openjutsu), ★ 2,944 |
| [All-in-one studios](#all-in-one-studios) | 30 | [Freefield](https://github.com/neuregex/freefield), ★ 2,284 |
| [Effects and VFX](#effects-and-vfx) | 19 | [Paint a Plate](https://github.com/AInVFX/ainvfx-paintaplate), ★ 303 |
| [Camera, reshoot and previs](#camera-reshoot-and-previs) | 17 | [ComfyUI Panorama Stickers](https://github.com/nomadoor/ComfyUI-Panorama-Stickers), ★ 403 |
| [Films, music videos and stories](#films-music-videos-and-stories) | 22 | [Imagination Studio](https://github.com/Keys-Wasserman/Imagination-Studio-by-keys-Wasserman), ★ 1,399 |
| [Ads and UGC](#ads-and-ugc) | 6 | [Chuck S.I.](https://github.com/ChuckGPTX/massless), ★ 42 |
| [Characters and datasets](#characters-and-datasets) | 5 | [ZenTrainer](https://github.com/Nynxz/ZenTrainer), ★ 121 |
| [Canvases, front ends and tools](#canvases-front-ends-and-tools) | 15 | [ComfyArt](https://github.com/jtydhr88/ComfyArt), ★ 729 |
| [Beyond the challenge](#beyond-the-challenge) | 10 | [Open-Generative-AI](https://github.com/Anil-matcha/Open-Generative-AI), ★ 39,617 |

## The challenge

- **October 16, 2026.** ComfyUI announced the [#OpenSourceHiggsfield challenge](https://comfy.org/open-source-higgsfield/): "Higgsfield promised to open-source their entire platform. They didn't." Comfy and its partners, including NVIDIA, RunPod and MiniMax, put up $25,000 in prizes for open-source builds on the Comfy Developer Platform. The suggested tracks were Cinematic Studio, Re-shoot a video and Openjutsu (swap a character in a video).
- **October 26.** The Comfy team released its own entry, [OPENjutsu](https://github.com/D3voz/openjutsu), an open-source Genjutsu-style character swap, and the clonable [comfy-openjutsu](https://github.com/Comfy-Org/comfy-openjutsu) app template.
- **October 28.** Builder Night in San Francisco.
- **October 29.** ComfyUI [said](https://x.com/ComfyUI/status/2115928993623109648) Higgsfield had sent it a cease and desist asking it to shut the challenge down.
- **October 30.** Submission deadline.
- **November 10.** Comfy [announced the winners](https://comfy.org/open-source-higgsfield/). Best Overall and $10,000 went to [ComfyUI Panorama Stickers](https://github.com/nomadoor/ComfyUI-Panorama-Stickers). See [Winners](#winners).

Entries were found through the #OpenSourceHiggsfield tag on X and through GitHub search. Empty repositories, clones of other entries and private placeholders are left out.

## Winners

Prizes as listed on [Comfy's winners page](https://comfy.org/open-source-higgsfield/), November 10, 2026. The category winners each got a GeForce RTX 5090; the ten honorable mentions got $250 in Comfy Credits each.

| Project | Prize | What it does | Stars |
| --- | --- | --- | --- |
| [ComfyUI Panorama Stickers](https://github.com/nomadoor/ComfyUI-Panorama-Stickers) | Best Overall ($10,000) | Place images, videos and 3D in a 360° panorama, shoot it from any viewpoint with keyframed cameras, fix the shot with an image model and put it back. | 403 |
| [Blocksfield](https://github.com/Hcoder10/blocksfield) | Most Innovative | Open-source Higgsfield Games: type a pitch, get a playable three.js browser game or a Roblox place; local open-weights models code it and ComfyUI makes the art, music and sound on one RTX 5090. | 69 |
| [Imagination Studio](https://github.com/Keys-Wasserman/Imagination-Studio-by-keys-Wasserman) | Most Viral | Local film studio for Windows, Mac and NVIDIA Linux: plan a film like a crew, generate pictures, video with sound, voices and music, then edit and export. | 1,399 |
| [Paint a Plate](https://github.com/AInVFX/ainvfx-paintaplate) | Open Weights Only; VFX Workflow Built with LTX bonus | Paint on the first frame of a VFX plate to erase, add or relight, and the edit carries through the shot; paint smoke and fire on a blank plate. Exports in the plate's own format, open weights only. | 303 |
| [ComfyArt](https://github.com/jtydhr88/ComfyArt) | Built with FLUX bonus ($1,000 in credits) | Free design canvas on your own ComfyUI: an infinite tldraw canvas with a design agent; image, video, audio and 3D run locally. | 729 |
| [CreativeField](https://github.com/rhymeas/Creativefield) | Built with FLUX bonus ($500 in credits) | Creative studio on ComfyUI: keyframe animation, grey-block scenes made real, character swap, video with sound, pictures, 3D and an AI photo editor. Local or on your Comfy credits. | 92 |
| [Genobi](https://github.com/koshimazaki/genobi) | Built with FLUX bonus ($250 in credits); Honorable mention | Voice-first video studio you direct by talking or through your own agent: scene building, sound, generation and editing in one project, local or cloud models. | 34 |
| [H3 Motion](https://github.com/PxTicks/h3-motion) | Built with MiniMax H3 bonus ($1,000 in credits); Honorable mention | Lift a subject out of a photo and drag it along a path into motion, or mask part of a video and change what happens inside; MiniMax H3 animates it with sound, open weights only. | 183 |
| [Freefield](https://github.com/neuregex/freefield) | Honorable mention | Higgsfield-style studio of image, video, VFX and audio apps, each one a ComfyUI workflow on open weights in its own folder; runs on Modal or your own GPU. | 2,284 |
| [Henge](https://github.com/alisson-anjos/Henge) | Honorable mention | Video studio on ComfyUI and MiniMax H3: character swap, motion transfer, head swap and sharpening from one guide video and a few pictures, locally or on RunPod. | 165 |
| [Reshoot 4D](https://github.com/itsmetamike/reshoot-4d) | Honorable mention | Reshoot any video in 4D: capture the person and scene, set a new camera path in a 4D editor inside ComfyUI, and LTX re-renders the shot. Local, open weights. | 141 |
| [Sonder Editor](https://github.com/SonderSaid/ComfyUI-Sonder-Editor) | Honorable mention | Timeline video editor for ComfyUI: arrange scenes, prompts, keyframes and references, generate any range with your own workflow and compare takes. | 65 |
| [SpEdE](https://github.com/Burgstall-labs/ComfyUI-SpEdE) | Honorable mention | Click an object in a Gaussian splat, then remove, replace or restyle it. | 47 |
| [OneShot MV](https://github.com/VisualFrisson/ComfyUI-OneShotMV) | Honorable mention | A song and one line about its world in, a lip-synced music video out: it invents the cast, plans the cut by the song's energy and renders every shot locally. | 41 |
| [H3 Audio Retake Studio](https://github.com/Nebuluss/H3-AudioRetake-studio) | Honorable mention | Audio and lip-sync retake studio: select a passage on the waveform, make or import new speech, repair the mouth with MiniMax H3 and export the full video. | 34 |
| [MAX EDITOR](https://github.com/xentome/EDITS-WITH-AI) | Honorable mention | Music-video edits made shot by shot with MiniMax H3 on your own PC (tested on a 12 GB RTX 3060), with an MCP agent that marks every change it makes. | 22 |

## Most starred

| Project | What it does | Stars | License |
| --- | --- | --- | --- |
| [OPENjutsu](https://github.com/D3voz/openjutsu) | The Comfy team's open-source Genjutsu-style character and object swap: drop a video and a photo, press Generate. Also changes hair or clothes, removes objects or moves the person to a new place. | 2,944 | MIT |
| [Freefield](https://github.com/neuregex/freefield) | Higgsfield-style studio of image, video, VFX and audio apps, each one a ComfyUI workflow on open weights in its own folder; runs on Modal or your own GPU. | 2,284 | MIT |
| [Imagination Studio](https://github.com/Keys-Wasserman/Imagination-Studio-by-keys-Wasserman) | Local film studio for Windows, Mac and NVIDIA Linux: plan a film like a crew, generate pictures, video with sound, voices and music, then edit and export. | 1,399 | Apache-2.0 |
| [NodeTool](https://github.com/nodetool-ai/nodetool) | Desktop AI studio for macOS, Windows and Linux: an agent turns one sentence into a storyboarded short film on a timeline where any shot can be redone, on your own API keys or local models. | 731 | AGPL-3.0 |
| [ComfyArt](https://github.com/jtydhr88/ComfyArt) | Free design canvas on your own ComfyUI: an infinite tldraw canvas with a design agent; image, video, audio and 3D run locally. | 729 | GPL-3.0 |
| [ComfyUI Panorama Stickers](https://github.com/nomadoor/ComfyUI-Panorama-Stickers) | Place images, videos and 3D in a 360° panorama, shoot it from any viewpoint with keyframed cameras, fix the shot with an image model and put it back. | 403 | MIT |
| [Paint a Plate](https://github.com/AInVFX/ainvfx-paintaplate) | Paint on the first frame of a VFX plate to erase, add or relight, and the edit carries through the shot; paint smoke and fire on a blank plate. Exports in the plate's own format, open weights only. | 303 | Apache-2.0 |
| [Fuobe](https://github.com/workingprototype/Fuobe) | Creative studio on ComfyUI with 108 camera motions, 255 effects and 132 one-click apps for images, video, 3D and audio, on open weights on your own GPU or with your own fal or Replicate key. | 281 | MIT |
| [H3 Continuity](https://github.com/KadoBOT/ComfyUI-H3-Continuity-Studio) | ComfyUI node pack and timeline studio for multi-shot MiniMax H3 video: visual memory across scenes and angles, story writing, and non-destructive fixes to any range of a rendered clip. | 242 | MIT |
| [OpenField](https://github.com/wexloops/openfield) | Studio for video, stills and 3D on your own GPU: every app is a ComfyUI workflow with a screen on top, open weights only. | 237 | none |
| [IV Studio](https://github.com/hollisorg/iv-studio) | Free desktop app for Windows, Mac and Linux that makes short films with MiniMax H3 on your own ComfyUI: recurring actors with a face and voice, quick previews, music, dialogue and a final cut. RunPod, Modal or Comfy Cloud if you lack a GPU. | 206 | MIT |
| [Open Source Canvas](https://github.com/raph651/open-source-canvas) | Node canvas that runs ComfyUI workflows. | 196 | MIT |
| [H3 Motion](https://github.com/PxTicks/h3-motion) | Lift a subject out of a photo and drag it along a path into motion, or mask part of a video and change what happens inside; MiniMax H3 animates it with sound, open weights only. | 183 | AGPL-3.0 |
| [MiniMaxH3-Studio](https://github.com/rookiestar28/MiniMaxH3-Studio) | MiniMax H3 studio in a ComfyUI sidebar: build an inspectable prompt, generate clips with the official H3 workflows, plan a longer video and cut it in a built-in editor. | 176 | Apache-2.0 |
| [comfy-openjutsu](https://github.com/Comfy-Org/comfy-openjutsu) | Official clonable character-swap app and development guide from Comfy: upload a clip and a character image, get a 5 to 15 second part back with the character in it. | 174 | MIT |

## Contents

- [Winners](#winners)
- [Character swap (Openjutsu)](#character-swap-openjutsu)
- [All-in-one studios](#all-in-one-studios)
- [Effects and VFX](#effects-and-vfx)
- [Camera, reshoot and previs](#camera-reshoot-and-previs)
- [Films, music videos and stories](#films-music-videos-and-stories)
- [Ads and UGC](#ads-and-ugc)
- [Characters and datasets](#characters-and-datasets)
- [Canvases, front ends and tools](#canvases-front-ends-and-tools)
- [Beyond the challenge](#beyond-the-challenge)
- [Contributing](#contributing)

## Character swap (Openjutsu)

Open-source takes on Higgsfield Genjutsu: replace the person in a video with a character from one image and keep the camera, motion and sound.

- [OPENjutsu](https://github.com/D3voz/openjutsu) - The Comfy team's open-source Genjutsu-style character and object swap: drop a video and a photo, press Generate. Also changes hair or clothes, removes objects or moves the person to a new place. ★ 2,944 · MIT · [launch post](https://x.com/Devozikjr/status/2115078855321141502)
- [comfy-openjutsu](https://github.com/Comfy-Org/comfy-openjutsu) - Official clonable character-swap app and development guide from Comfy: upload a clip and a character image, get a 5 to 15 second part back with the character in it. ★ 174 · MIT
- [Henge](https://github.com/alisson-anjos/Henge) - Video studio on ComfyUI and MiniMax H3: character swap, motion transfer, head swap and sharpening from one guide video and a few pictures, locally or on RunPod. 🏆 Honorable mention · ★ 165 · MIT
- [Body Double](https://github.com/lucataco/open-source-higgsfield) - Same take, new cast: swaps the actors in a clip with open-weights models only. ★ 81 · Apache-2.0 · [launch post](https://x.com/lucataco/status/2116050693601558608)
- [H3 Recast](https://github.com/Bambushu/h3-recast) - Swaps up to three people in an existing clip in one pass with MiniMax H3 and a BFS LoRA, keeping the motion, set and audio; optional FaceRefine lip pass, 16 GB VRAM and 64 GB RAM. ★ 63 · MIT · [launch post](https://www.reddit.com/r/comfyui/comments/1x9n0dl/h3_recast_swap_up_to_3_people_in_a_clip_in_one/)
- [OpenCast Studio](https://github.com/akatz-labs/opencast-studio) - App for character reference sheets, character swaps and motion transfer on your own workstation or a GPU machine over SSH, with its own Krea 2 LoRA for portraits. ★ 42 · MIT
- [Open Jutsu Studio](https://github.com/lvsas/OpenJutsuStudio) - Video studio that puts your characters into real footage on your own ComfyUI, reopens an H3 take to continue the story and exports a vertical before/after reel. ★ 21 · Apache-2.0 · [launch post](https://www.reddit.com/r/comfyui/comments/1xjette/open_jutsu_studio_put_your_characters_into_real/)
- [Swapjutsu](https://github.com/jutsuhq/swapjutsu-seedance-character-swap) - Free Mac app that swaps a character into any video: prepares the clip on the Mac with Vision, Core ML and MLX, then renders on Seedance 2.5 through Comfy or on your own ComfyUI with Wan 2.2 Animate. ★ 16 · MIT · [launch post](https://x.com/itsnex1s/status/2112238675396354545)
- [openjutsu (SydFloyd)](https://github.com/SydFloyd/openjutsu) - Genjutsu alternative on ComfyUI with open-weights models only. ★ 11 · Apache-2.0
- [ComfyUI H3 one-click swap](https://github.com/D3voz/comfyui-h3-oneclick-swap) - ComfyUI nodes for MiniMax H3 character and object swaps with tracked-person matching. ★ 8 · MIT
- [Kagami](https://github.com/demoncase/kagami) - Open-source version of Higgsfield Genjutsu. ★ 7 · MIT · [launch post](https://x.com/demoncase/status/2114914686663598506)
- [OpenJutsu (fetchloom)](https://github.com/fetchloom/OpenJutsu) - Web-based video-to-video studio inspired by Genjutsu, self-hostable, with motion transfer. ★ 2 · MIT
- [openjutsu-cat](https://github.com/SvetimFM/openjutsu-cat) - Openjutsu-style motion transfer driven by depth performances from a Kinect or any video. ★ 1 · MIT
- [OSH Character Studio](https://github.com/LLannnn/OSHCharacterStudio) - ComfyUI replacement for Genjutsu character work. ★ 1 · GPL-3.0
- [Utsushi](https://github.com/regiellis/utsushi) - Video studio for your own ComfyUI, written in Go: motion transfer, object swap and style. ★ 1 · MIT

## All-in-one studios

Higgsfield-style apps with many tools behind one screen: effects, camera moves, characters and editing, on your own GPU or Comfy Cloud.

- [Freefield](https://github.com/neuregex/freefield) - Higgsfield-style studio of image, video, VFX and audio apps, each one a ComfyUI workflow on open weights in its own folder; runs on Modal or your own GPU. 🏆 Honorable mention · ★ 2,284 · MIT
- [NodeTool](https://github.com/nodetool-ai/nodetool) - Desktop AI studio for macOS, Windows and Linux: an agent turns one sentence into a storyboarded short film on a timeline where any shot can be redone, on your own API keys or local models. ★ 731 · AGPL-3.0
- [Fuobe](https://github.com/workingprototype/Fuobe) - Creative studio on ComfyUI with 108 camera motions, 255 effects and 132 one-click apps for images, video, 3D and audio, on open weights on your own GPU or with your own fal or Replicate key. ★ 281 · MIT
- [OpenField](https://github.com/wexloops/openfield) - Studio for video, stills and 3D on your own GPU: every app is a ComfyUI workflow with a screen on top, open weights only. ★ 237 · no license · [launch post](https://x.com/strangelooptv/status/2115577068541125062)
- [OpenKatana](https://github.com/rk0neki/OpenKatana) - Agent-driven video editing with a studio UI, ComfyUI Apps, a CLI and an MCP server. ★ 110 · Apache-2.0 · [launch post](https://x.com/rk0neki/status/2113466389545841002)
- [CreatorOS Studio](https://github.com/thePloggy/CreatorOS-Studio) - Self-hosted studio for one recurring character, from a one-line brief to a finished reel: camera moves, effects, talking avatars, motion transfer and a video editor. ★ 103 · Apache-2.0
- [CreativeField](https://github.com/rhymeas/Creativefield) - Creative studio on ComfyUI: keyframe animation, grey-block scenes made real, character swap, video with sound, pictures, 3D and an AI photo editor. Local or on your Comfy credits. 🏆 Built with FLUX bonus ($500 in credits) · ★ 92 · GPL-3.0
- [Blocksfield](https://github.com/Hcoder10/blocksfield) - Open-source Higgsfield Games: type a pitch, get a playable three.js browser game or a Roblox place; local open-weights models code it and ComfyUI makes the art, music and sound on one RTX 5090. 🏆 Most Innovative · ★ 69 · MIT
- [agentY](https://github.com/szprivate/agentY) - AI agent inside ComfyUI: describe the result and it picks or builds the workflow, runs it and puts the output on your canvas; any LLM, fully local with Ollama, plus a built-in image, video and 3D viewer, Atlas worlds and Gaussian splats. ★ 55 · MIT · [launch post](https://youtu.be/4vtsBWx3Q9k)
- [Backlot](https://github.com/Arfolomew/backlot) - Open-source Higgsfield that runs on a 16 GB card with local open-weights video. ★ 50 · MIT · [launch post](https://x.com/Arfolomew/status/2112257381589491971)
- [MOGFIELD](https://github.com/Trenchplanet/mogfield) - Simple all-in-one video and image studio: add a video or a few pictures, pick a look, press Generate. Runs on Comfy Cloud with a Comfy API key or on your own ComfyUI. ★ 39 · MIT
- [Genobi](https://github.com/koshimazaki/genobi) - Voice-first video studio you direct by talking or through your own agent: scene building, sound, generation and editing in one project, local or cloud models. 🏆 Built with FLUX bonus ($250 in credits); Honorable mention · ★ 34 · MIT
- [Director's Cut](https://github.com/leonardofrito/Directors-Cut) - Local asset library and reference-to-video studio for ComfyUI. ★ 26 · MIT · [launch post](https://x.com/oLeonardoFrito/status/2114819677386088802)
- [EasyComfee](https://github.com/sintetizacom/easycomfee) - Higgsfield-style studio on ComfyUI: image, video and LTX VFX. ★ 26 · MIT · [launch post](https://x.com/sintetizacom/status/2115884037902393594)
- [Aftertake](https://github.com/ItsSNOWMOBILE/aftertake) - Local video studio on open-weight models and native ComfyUI workflows: generate shots, recast characters, paint effects onto real footage and cut the film, with Comfy Cloud optional per studio. ★ 24 · MIT
- [OpenSourceHiggsfield](https://github.com/kevin9327/OpenSourceHiggsfield) - Three-in-one cinema and video studio on open weights. ★ 17 · MIT
- [Cheapsfield](https://github.com/dougliell/Cheapsfield) - Fully local, open-weights creative studio for Windows with Higgsfield-style apps. ★ 11 · Apache-2.0
- [MarcoStudio](https://github.com/NeoMarcoPolo/marcostudio) - 13 image and video tools on your own ComfyUI with open-weights models. ★ 10 · MIT
- [Comfield](https://github.com/synthetic-ape/comfield) - Higgsfield-style creative studio for AI images and video on ComfyUI. ★ 8 · MIT · [launch post](https://x.com/synthetic_ape/status/2111116405890330982)
- [Opensfield](https://github.com/codyclack/opensfield) - Higgsfield rebuilt on ComfyUI: 146 tools in one app. ★ 7 · MIT
- [Rosesfield](https://github.com/rossaai/rosesfield) - Open-source Higgsfield alternative on ComfyUI with 25+ apps for image and video. ★ 7 · MIT
- [CineStudio](https://github.com/MachineLearningAmateur/cinestudio) - Scene control for renders made with LTX 2.5 on ComfyUI. ★ 5 · MIT · [launch post](https://x.com/matongzhan/status/2116050590874861729)
- [FrameForge Studio](https://github.com/RahmelJackson/frameforge-studio) - Creative studio inspired by Higgsfield, powered by ComfyUI workflows. ★ 5 · MIT · [launch post](https://x.com/Rahmeljackson/status/2114708845754782072)
- [Haggs](https://github.com/IBFolding/haggs) - Film studio on Comfy from script to screen, with every shot and its price in view. ★ 5 · MIT
- [Hildegard](https://github.com/Students-of-Local/hildegard) - AI studio on your own GPU: video, voice, characters and 3D. ★ 5 · AGPL-3.0
- [Hoodsfield AI](https://github.com/designn2future/hoodsfield-ai) - Local-first AI film studio on ComfyUI: idea in, finished video out. ★ 2 · Apache-2.0 · [launch post](https://x.com/Official_Marc_H/status/2115931696319098891)
- [Parametric Studio](https://github.com/parametricparadigm/ComfyUI_Parametric_Studio) - Local studio on ComfyUI spanning 82 open model families: guided forms, recipes and a crew of AI specialists, with the real graph behind every render shown in 3D. ★ 2 · AGPL-3.0 · [launch post](https://www.reddit.com/r/comfyui/comments/1xjg4vk/parametric_studio_every_open_model_one_studio/)
- [Susano](https://github.com/norioversoul/susano) - Open-weights studio on ComfyUI with Openjutsu, Tsukuyomi, Cinematic and Influencer apps. ★ 2 · MIT
- [Darius](https://github.com/Niutonian/Comfyui_Darius_OS) - ComfyUI workspace with a hosted interactive demo. ★ 1 · no license · [launch post](https://x.com/niutonian/status/2115458064937578621)
- [Vision Orchestrator](https://github.com/stellartune-studio/vision-orchestrator) - Chat with an LLM as the director while it grows a production blueprint: story, characters, materials, shots. ★ 1 · no license · [launch post](https://x.com/StellartuneCore/status/2116083086421319846)

## Effects and VFX

One-tap viral effects and plate-preserving VFX, the open version of Higgsfield presets.

- [Paint a Plate](https://github.com/AInVFX/ainvfx-paintaplate) - Paint on the first frame of a VFX plate to erase, add or relight, and the edit carries through the shot; paint smoke and fire on a blank plate. Exports in the plate's own format, open weights only. 🏆 Open Weights Only; VFX Workflow Built with LTX bonus · ★ 303 · Apache-2.0
- [H3 Motion](https://github.com/PxTicks/h3-motion) - Lift a subject out of a photo and drag it along a path into motion, or mask part of a video and change what happens inside; MiniMax H3 animates it with sound, open weights only. 🏆 Built with MiniMax H3 bonus ($1,000 in credits); Honorable mention · ★ 183 · AGPL-3.0
- [Tessera](https://github.com/hashu786/ComfyUI-Tessera) - Video upscaler for ComfyUI on MiniMax H3: refines a clip tile by tile into 2K, 4K or 8K on one consumer GPU at any length. ★ 122 · MIT
- [Comfy Pro Alpha Generator](https://github.com/rik-python/ComfyUI-Comfy-Pro-Alpha-Generator) - One ComfyUI node for VFX roto: click a subject, get a production alpha matte with clean hair and motion-blur edges. SAM3 picks what to matte, LTX-2.5 generates the edge. Native 4K, EXR out. ★ 64 · GPL-3.0 · [launch post](https://www.linkedin.com/feed/update/urn:li:activity:7521344537626312706/)
- [MatteDesk](https://github.com/fishfinger44/MatteDesk) - Local matte and roto tool for Windows and NVIDIA: repairs damaged plate frames and cuts out several objects across a whole shot with SAM3, MatAnyone2 and LTX-2.5 Alpha Gen, with export to Nuke and After Effects. ★ 58 · GPL-3.0
- [SpEdE](https://github.com/Burgstall-labs/ComfyUI-SpEdE) - Click an object in a Gaussian splat, then remove, replace or restyle it. 🏆 Honorable mention · ★ 47 · AGPL-3.0 · [launch post](https://x.com/TheBurgstall/status/2115895644426834025)
- [Seam](https://github.com/jdnichollsc/seam) - Two shots in, one AI transition out: smoke, water and more. ★ 29 · MIT · [launch post](https://x.com/jdnichollsc/status/2116019265275150774)
- [KESHIKI VFX Studio](https://github.com/pavlovfilmdirector/ComfyUI-VFX-Suite) - Local VFX studio inside ComfyUI on open weights: masks, depth, pose and camera track from your footage, 3D blocking, new backgrounds and characters with LTX-2.5, then composite, relight and dub. Tuned for 24 GB of VRAM. ★ 25 · GPL-3.0
- [Element Forge](https://github.com/Zitroffi/comfyui-element-forge) - AI VFX elements for your own footage: LTX-2.5 generates fire, lightning, smoke or particles, then Element Forge tracks, lights and layers them into the shot so they stay editable. ★ 18 · MIT · [launch post](https://www.reddit.com/r/comfyui/comments/1xjj8t8/element_forge_editable_ai_vfx_for_real_footage/)
- [FreeField](https://github.com/phatstraws/freefield) - Higgsfield-style viral effects as ComfyUI workflows: one photo in, one shareable clip out. ★ 14 · MIT · [launch post](https://x.com/droppedmyza/status/2113669761762726058)
- [Pickups](https://github.com/thekhoma/pickups) - Video app on top of ComfyUI: pick a shot and change the weather, the lighting or what is in the frame. ★ 12 · MIT
- [PlateLock](https://github.com/TusharTechs/platelock) - Plate-preserving generative VFX: add the effect, keep the original shot. ★ 7 · MIT
- [LiDAR Lab](https://github.com/chinesepowered/hack-comfy) - LiDAR scan, clones, vanish and bullet-time effects that run on a laptop CPU. ★ 5 · Apache-2.0 · [launch post](https://x.com/ChinesePowered/status/2115643778866483208)
- [Earthfall](https://github.com/jamiejk/earthfall) - Higgsfield's Earth Zoom as an open app: pick a landmark, add a portrait, get a ten-second dive from orbit through cloud to that person. ★ 4 · GPL-3.0 · [launch post](https://x.com/jamie_jk/status/2116104753834803415)
- [MOTNGRFX](https://github.com/okkazoo/MOTNGRFX) - Node pack and browser app that turns a song, a few images or a short brief into a kinetic-type motion graphic, with 3D type landing on the beat, on open weights. ★ 4 · Apache-2.0 · [launch post](https://x.com/OKKazooo/status/2116165296981688625)
- [Forkfield](https://github.com/marciano71/forkfield) - Fork any video: Higgsfield-style effects where every clip keeps its recipe. ★ 3 · MIT
- [One-take VFX](https://github.com/Kainotomic/one-take-vfx) - Add disintegrate, levitate, fire, portal or time-freeze to a phone clip with LTX 2.5. ★ 3 · MIT · [launch post](https://x.com/apple_techie/status/2115988400557981807)
- [Conjure](https://github.com/Orazen/conjure) - One photo, one tap, a whole VFX shot: gold statue, inflate, disintegrate, earth zoom-out on FLUX and LTX. ★ 2 · no license · [launch post](https://x.com/sudotarunai/status/2114782959060595110)
- [FXjutsu](https://github.com/audriu/fxjutsu) - Higgsfield-style VFX presets on your own footage with LTX-2.5. ★ 2 · no license

## Camera, reshoot and previs

Re-shoot a clip from a new angle, plan camera moves in 3D, or check that a render followed the move.

- [ComfyUI Panorama Stickers](https://github.com/nomadoor/ComfyUI-Panorama-Stickers) - Place images, videos and 3D in a 360° panorama, shoot it from any viewpoint with keyframed cameras, fix the shot with an image model and put it back. 🏆 Best Overall ($10,000) · ★ 403 · MIT
- [Reshoot 4D](https://github.com/itsmetamike/reshoot-4d) - Reshoot any video in 4D: capture the person and scene, set a new camera path in a 4D editor inside ComfyUI, and LTX re-renders the shot. Local, open weights. 🏆 Honorable mention · ★ 141 · AGPL-3.0
- [Motion Previs Studio](https://github.com/navarisun1982/comfyui-motion-previs-studio) - 3D camera, character and motion previs, an open take on Higgsfield 3D. ★ 82 · MIT
- [ReAngle](https://github.com/Tekholms-LW/ReAngle) - Re-shoot any video from a new camera angle with ComfyUI and LTX-2.5. ★ 28 · Apache-2.0
- [360 Scout to Film](https://github.com/Alvinvision/360-Scout-to-Film-Consistency) - Camera-controlled 360 location references and multi-shot video inside ComfyUI. ★ 8 · MIT
- [Open Higgsfield Reshoot](https://github.com/pyoonpyoon/open-higgsfield) - A 3D virtual film set that re-shoots any photo from a new angle. ★ 7 · MIT
- [One-shot Multicam](https://github.com/apsolut/one-shot-multicam) - Turn one selfie video into a multi-camera edit. ★ 5 · MIT · [launch post](https://x.com/apsolut/status/2115181931788935556)
- [TimeFlight](https://github.com/EmmanuelRiveros/TimeFlight) - Drone flights over real places that go back in time, from open geodata. ★ 5 · Apache-2.0
- [Hero Frame Rig](https://github.com/metababe-eth/hero-frame-rig) - Change the focus of any clip after it is made. ★ 4 · Apache-2.0 · [launch post](https://x.com/metababa_eth/status/2115097941488615565)
- [Motion Guard](https://github.com/junco3/motion-guard) - Checks AI video against its 3D motion reference before an expensive upscale. ★ 2 · Apache-2.0
- [Open Cinema](https://github.com/LaytonGott/open-cinema) - Direct a shot, then change the lens afterwards: LTX-2 video plus physically based depth of field. ★ 2 · GPL-3.0
- [previz2shot](https://github.com/MVOlekhno/previz2shot) - Blender grey playblast to a finished shot with FLUX.2 Klein and LTX-2.5. ★ 2 · MIT · [launch post](https://x.com/MaksimOlekhno/status/2115477011305058334)
- [Shot Board](https://github.com/kyungmin-cho/shot-board) - Write one scene, get six shots, pick a hero take and redraw the cuts from it. ★ 2 · MIT · [launch post](https://x.com/arcsolve_ai/status/2115962151626313766)
- [Comfy Dial](https://github.com/ylchen333/comfy-dial) - Draw a camera move in 3D; it renders takes, measures the camera each one used and regenerates only the part that drifted. ★ 1 · MIT
- [Shot Director](https://github.com/bolttmade/shot-director) - Free previs, then one real render: a camera-move studio for Comfy. ★ 1 · MIT
- [ShotCheck](https://github.com/soft-jelly/shotcheck) - CPU-only camera-motion checker: match, mismatch or inconclusive. ★ 1 · MIT · [launch post](https://x.com/shotcheck_dev/status/2116061588457443645)
- [Toybox Director](https://github.com/mahdi-salmanzade/toybox-director) - Block a shot with toys on a 3D stage, then render it with open-weights LTX. ★ 1 · MIT · [launch post](https://x.com/MahdiSPHP/status/2115900815995183196)

## Films, music videos and stories

From a logline, a song or a document to a finished video.

- [Imagination Studio](https://github.com/Keys-Wasserman/Imagination-Studio-by-keys-Wasserman) - Local film studio for Windows, Mac and NVIDIA Linux: plan a film like a crew, generate pictures, video with sound, voices and music, then edit and export. 🏆 Most Viral · ★ 1,399 · Apache-2.0
- [H3 Continuity](https://github.com/KadoBOT/ComfyUI-H3-Continuity-Studio) - ComfyUI node pack and timeline studio for multi-shot MiniMax H3 video: visual memory across scenes and angles, story writing, and non-destructive fixes to any range of a rendered clip. ★ 242 · MIT
- [IV Studio](https://github.com/hollisorg/iv-studio) - Free desktop app for Windows, Mac and Linux that makes short films with MiniMax H3 on your own ComfyUI: recurring actors with a face and voice, quick previews, music, dialogue and a final cut. RunPod, Modal or Comfy Cloud if you lack a GPU. ★ 206 · MIT
- [MiniMaxH3-Studio](https://github.com/rookiestar28/MiniMaxH3-Studio) - MiniMax H3 studio in a ComfyUI sidebar: build an inspectable prompt, generate clips with the official H3 workflows, plan a longer video and cut it in a built-in editor. ★ 176 · Apache-2.0
- [H3MD Director](https://github.com/1113800942/comfy-h3md-director) - ComfyUI nodes for long MiniMax H3 video, 2+ minutes at 1080p in one run: a visual shot planner, seamless long takes, motion copy and redrawing only the few seconds that went wrong. ★ 83 · AGPL-3.0
- [Frameforge](https://github.com/spacesimeco-hue/Chain-Motion-AI-Video-Editor) - Local browser studio for scene-based films on ComfyUI and MiniMax H3: organize references, generate and compare takes, connect motion between segments and export the finished film. ★ 53 · Apache-2.0
- [Picky](https://github.com/chenthedesignmaker/ComfyUI-Picky) - Render a shot ten ways and keep the one you love. ★ 47 · GPL-3.0 · [launch post](https://x.com/DesignMakerChen/status/2115981756948164708)
- [Open Cinema Studio](https://github.com/afj176/open-cinema-studio) - Open-weights take on cinema studio apps on ComfyUI: describe the world and the lead, plan shots by size, camera move and look, and it casts, frames, renders LTX video with sound and cuts the film. ★ 44 · MIT
- [OneShot MV](https://github.com/VisualFrisson/ComfyUI-OneShotMV) - A song and one line about its world in, a lip-synced music video out: it invents the cast, plans the cut by the song's energy and renders every shot locally. 🏆 Honorable mention · ★ 41 · MIT
- [NovaField](https://github.com/KantLex/NovaField) - Film studio in the browser on top of ComfyUI: write a shot, frame it, render, grade, check and cut it into a film. Builds and validates every graph for you; runs on your GPU or Comfy Cloud. ★ 28 · AGPL-3.0
- [Kinoloom](https://github.com/harlixay7/Kinoloom) - Local film studio for one Windows PC with an 8 GB NVIDIA card and 64 GB of RAM: write the story, cast the people, render shots with LTX-2.5, MiniMax H3 and Qwen-Image, and join short clips into long takes. ★ 27 · MIT
- [Mondo Music Video](https://github.com/hodgemann/mondo-music-video) - Music-video studio with an actor protocol and optional MCP tools. ★ 23 · Apache-2.0 · [launch post](https://x.com/mann_hodge/status/2115910199978709476)
- [MAX EDITOR](https://github.com/xentome/EDITS-WITH-AI) - Music-video edits made shot by shot with MiniMax H3 on your own PC (tested on a 12 GB RTX 3060), with an MCP agent that marks every change it makes. 🏆 Honorable mention · ★ 22 · Apache-2.0
- [seriesmith](https://github.com/bgstratt/seriesmith) - A series config and markdown episode scripts in, finished episodes out: any shot on any model, on your own GPU or on Comfy's cloud. ★ 9 · MIT
- [OpenReel](https://github.com/smithysw7/openreel) - One logline in, a character-consistent short film out. ★ 4 · MIT · [launch post](https://x.com/ChigoQI/status/2114360365467480182)
- [Oneliner](https://github.com/thaohienhomes/oneliner) - Type one line, get a cinematic trailer on Comfy Cloud, LTX and ffmpeg. ★ 3 · MIT
- [Xenoform](https://github.com/tysonfarrington-cmyk/xenoform) - Song in, music video out, on your own GPU with open weights. ★ 3 · MIT · [launch post](https://x.com/tysostudio/status/2116015118178009491)
- [Hero's Journey](https://github.com/spiritform/herosjourney) - The monomyth as a generative experience starring you. ★ 2 · MIT · [launch post](https://x.com/spiritform/status/2115674848630591970)
- [LeafReel](https://github.com/Editorenbici/leafreel) - Any document into a narrated explainer video in 8 visual styles. ★ 2 · Apache-2.0 · [launch post](https://x.com/EditorEnBici/status/2115458693860933941)
- [Storyboard Studio](https://github.com/DialloWill/storyboard-studio) - Open rebuild of Higgsfield Cinema Studio for music-video storyboards. ★ 2 · MIT
- [Cat Tapes](https://github.com/Nemont3/cat-tapes) - Lo-fi VHS cat home videos made locally with LTX. ★ 1 · MIT
- [Crew Cut](https://github.com/GiveMePrompts/crew-cut) - A party game that makes a movie: phones become characters, friends direct scenes. ★ 0 · MIT

## Ads and UGC

Product ads, UGC-style clips and personalized spots.

- [Chuck S.I.](https://github.com/ChuckGPTX/massless) - Free creative suite for marketing: one product photo in, ads, motion clips, mockups and social posts out, with 58 one-tap presets that render in the browser and open-weight models for video. ★ 42 · MIT
- [Open Ads Studio](https://github.com/jhoard/open-ads-studio) - Open-weights rebuild of Higgsfield Ads Studio with label-exact, compliance-checked product shots. ★ 8 · Apache-2.0
- [ComfyField](https://github.com/ergophobian/comfyfield) - Insert your product into proven viral short-form formats and post on schedule. ★ 6 · MIT · [launch post](https://x.com/indefatigabile/status/2116060732353863810)
- [Reelmatch](https://github.com/vidyabharadwaj03/reelmatch) - Describe a campaign, drop in photos, get a UGC-style ad draft. ★ 3 · MIT
- [Open Ad Studio](https://github.com/moonz-1/open-ad-studio) - Open-source AI creative agency on ComfyUI. ★ 2 · MIT
- [Urban Cuts](https://github.com/jk-automations/urban-cuts) - ComfyUI App Mode clone of Higgsfield Urban Cuts: a photo plus outfits or products. ★ 2 · Apache-2.0

## Characters and datasets

Lock a character look, build LoRA datasets, keep identities consistent.

- [ZenTrainer](https://github.com/Nynxz/ZenTrainer) - Trains LoRAs for characters, styles and video inside ComfyUI on NVIDIA or AMD, with live previews: FLUX, Qwen Image, SDXL, MiniMax H3 and more, and the result shows up in ComfyUI's LoRA loaders. ★ 121 · MIT
- [comfyui-sameface](https://github.com/fixed-42/comfyui-sameface) - Custom node that measures where an image edit moved the parts of a face and moves them back, on open weights. ★ 15 · no license
- [Boson](https://github.com/0xMisterBailey/Boson) - Your taste as plain files in git that every next generation reads. ★ 3 · MIT
- [Character Lock](https://github.com/ZhuEvgeny/Character-lock-comfy) - One reference image in, a locked character look out. ★ 2 · MIT · [launch post](https://x.com/xx0618/status/2116021940309672166)
- [Soul Person Enhance](https://github.com/Soussa4535/SoulPersonEnhance) - Enhance each person in a photo separately, or only the ones you pick. ★ 2 · AGPL-3.0 · [launch post](https://x.com/Soussa_3d/status/2116049274685313503)

## Canvases, front ends and tools

Node canvases, web UIs and helpers that put a friendlier face on ComfyUI.

- [ComfyArt](https://github.com/jtydhr88/ComfyArt) - Free design canvas on your own ComfyUI: an infinite tldraw canvas with a design agent; image, video, audio and 3D run locally. 🏆 Built with FLUX bonus ($1,000 in credits) · ★ 729 · GPL-3.0 · [launch post](https://x.com/jtydhr88/status/2114927438518219073)
- [Open Source Canvas](https://github.com/raph651/open-source-canvas) - Node canvas that runs ComfyUI workflows. ★ 196 · MIT · [launch post](https://x.com/RaphaelLiu10/status/2115913910075449637)
- [ComfyUI-Continuity](https://github.com/roadmaus/ComfyUI-Continuity) - One node for AI video and stills: write a prompt, attach media with @ and press Render; six model families, all local through ComfyUI core. ★ 169 · MIT
- [DEAS](https://github.com/darksidewalker/DEAS) - Rust and Tauri desktop app for ComfyUI: images with LoRA sets and SAM masking, MiniMax H3 video and music, a prompt forge and model browser in one window, no JSON or browser tabs. ★ 83 · GPL-3.0
- [Sonder Editor](https://github.com/SonderSaid/ComfyUI-Sonder-Editor) - Timeline video editor for ComfyUI: arrange scenes, prompts, keyframes and references, generate any range with your own workflow and compare takes. 🏆 Honorable mention · ★ 65 · GPL-3.0
- [H3 Audio Retake Studio](https://github.com/Nebuluss/H3-AudioRetake-studio) - Audio and lip-sync retake studio: select a passage on the waveform, make or import new speech, repair the mouth with MiniMax H3 and export the full video. 🏆 Honorable mention · ★ 34 · MIT
- [KubaNodes](https://github.com/kubakubkub/ComfyUI_KubaNodes) - Visual toolset for pictures made of parts: projection mapping with regions, per-region diffusion, a director window, and video and 3D scene tools. ★ 18 · GPL-3.0
- [ComfyUI-Spool](https://github.com/doubletwisted/ComfyUI-Spool) - Video timeline for ComfyUI: queue workflows per clip, review the generated takes and assemble a sequence. ★ 15 · GPL-3.0
- [Freavy](https://github.com/FrameDeptCo/freavy) - Local-first node canvas for AI image and video on ComfyUI. ★ 10 · MIT
- [Justae Flow](https://github.com/HomoLapis/justae-flow) - ComfyUI inside the open-source EffectCraft editor. ★ 8 · GPL-3.0
- [openfield (Blender MCP)](https://github.com/obaidiDev/openfield) - The Higgsfield Blender MCP stack made local-first with a self-hosted gateway. ★ 5 · GPL-3.0
- [RenderRepo](https://github.com/crystalattice/CBI_RenderRepo) - Local-first package manager for ComfyUI workflows: discover, inspect, install and open workflows while reusing the models and nodes you already have. ★ 3 · GPL-3.0 · [launch post](https://www.reddit.com/r/comfyui/comments/1xfkqzq/my_entry_for_comfys_open_source_higgsfield/)
- [Ask Higgsy](https://github.com/mhaihq/hana-comfy-hack) - Video-call a small animated guide that helps you pick the right model. ★ 2 · MIT · [launch post](https://x.com/Hello_Sinha/status/2115965713789935964)
- [FrameCommander](https://github.com/welski3/framecommander) - Web UI for MiniMax H3 video through ComfyUI workflows on RunningHub. ★ 2 · MIT · [launch post](https://x.com/itswelski/status/2116007537149710584)
- [Open Studio for Affinity](https://github.com/viriato68/open-studio-for-affinity) - Local AI editing inside Affinity, powered by ComfyUI. ★ 1 · MIT

## Beyond the challenge

Older open-source Higgsfield alternatives on GitHub, most of them cloud front ends that need someone's API key.

- [Open-Generative-AI](https://github.com/Anil-matcha/Open-Generative-AI) - Formerly Open-Higgsfield-AI. The biggest web and desktop studio; cloud models through Muapi.ai. ★ 39,617 · MIT
- [open-higgsfield](https://github.com/wide-trace/open-higgsfield) - Next.js web app with a hosted demo; needs a platform API key. ★ 11,803 · no license
- [HeliosGen](https://github.com/SegFault42/HeliosGen) - Tauri desktop app with a Mac build; generations through kie.ai. ★ 3,473 · no license
- [LTX Desktop](https://github.com/Lightricks/LTX-Desktop) - Lightricks' own desktop app for running LTX video models locally. ★ 2,550 · Apache-2.0
- [BeatDesign](https://github.com/BeatAPI/BeatDesign) - Local web workspace on Node.js; generations through BeatAPI. ★ 403 · Apache-2.0
- [Open-Higgsfield (TechBeme)](https://github.com/TechBeme/open-higgsfield) - Self-hosted multi-provider image and video studio on your own Magnific, Google AI Studio, Vertex AI, Vercel AI Gateway or Runware accounts; the hosted site is a preview only. ★ 174 · MIT
- [Kawarimi](https://github.com/jutsuhq/kawarimi-local-character-swap) - Local character swap for Windows and Linux on Wan 2.2 Animate through ComfyUI. Made by the maintainers of this list. ★ 14 · MIT
- [Jutsu Studio for Windows and Linux](https://github.com/jutsuhq/higgsfield-desktop) - Higgsfield desktop app for Windows and Linux on Tauri: Seedance, Kling, Genjutsu and the other models with your own account or API key, a queue that runs in the background and a library on your disk. Made by the maintainers of this list. ★ 9 · MIT
- [higgsfree](https://github.com/l-portet/higgsfree) - Next.js web studio with a hosted site: Veo, Kling, Seedance, Nano Banana Pro and more on your own OpenRouter, fal or kie.ai key, at provider price. Keys and library stay in the browser. ★ 5 · no license
- [Looptake](https://github.com/loruorg/looptake) - Open-source AI video studio with every Higgsfield feature: a production goes from a one-line brief to script, storyboard, shots, sound and edit, with the same characters in every shot. Self-host it with Docker on your own provider keys or local models through ComfyUI; Looptake Cloud is the hosted version. ★ 2 · AGPL-3.0

## Contributing

Missing a project? Open a pull request that adds it to [projects.json](projects.json) with a one-line summary, then run `node scripts/build.mjs` to refresh the stats and this README. Projects need a public repository with a README.

See also [Awesome Higgsfield](https://github.com/jutsuhq/awesome-higgsfield) for SDKs, MCP servers and agent skills built on Higgsfield itself.

Maintained by [Jutsu Studio](https://jutsustudio.com/), the open-source Higgsfield desktop app for Mac ([GitHub](https://github.com/jutsuhq/jutsu-studio)) and for [Windows and Linux](https://github.com/jutsuhq/higgsfield-desktop).

## License

[CC0 1.0](LICENSE). To the extent possible under law, the maintainers waive all copyright to this list.
