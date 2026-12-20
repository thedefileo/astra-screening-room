# Repo screening room

A one-page site that plays a reel of real demo clips from open-source tools for making video, 3D scenes and sound with code and AI agents. Under the reel, 49 repos are grouped by production stage, with stars, license, an install command and a short note for each. Visitors can build a stack and copy one prompt for their coding agent.

Curated by [@defileo](https://x.com/defileo).

## Files

| Path | What it is |
|---|---|
| `index.html` | The whole site: markup, styles, data and script in one file |
| `media/*.mp4` | Reel clips (`name.mp4`), small loops for cards (`name-s.mp4`) and extra clips (`x-*.mp4`) |
| `media/*.jpg` | Posters for the clips and the avatar |
| `media/*.woff2` | Fonts: Dela Gothic One and Onest (both SIL Open Font License) |
| `vercel.json` | Caching rules for Vercel |

## Edit the site

All repo data sits near the bottom of `index.html` in the `R` array. Each entry has the repo name, stars, license, description, install command and a tip. Edit a line, commit, and Vercel redeploys on its own.

To turn on the "paste the post link" gate, put your X post link in `const POST_URL = "";`.

## Credits

Every clip is a short excerpt from the README or release of the repo it shows, and every repo belongs to its authors. This site is not affiliated with any of them.

| Clip | Source |
|---|---|
| Watershed | [Leonxlnx/watershed](https://github.com/Leonxlnx/watershed) |
| Abyss-07 and Ashcroft scenes | [Tes-90/Cinematic-3D-Skill](https://github.com/Tes-90/Cinematic-3D-Skill) |
| Brand film | [systoai-design/astra-animation](https://github.com/systoai-design/astra-animation) |
| Shot recipes | [Vincentwei1021/video-shotcraft](https://github.com/Vincentwei1021/video-shotcraft) |
| Showcase preview | [JamesDimachkie/make-the-film](https://github.com/JamesDimachkie/make-the-film) |
| Style viewer | [petergpt/cpp-3d-styles](https://github.com/petergpt/cpp-3d-styles) |
| 3D characters | [Tencent-Hunyuan/Hunyuan3D-2](https://github.com/Tencent-Hunyuan/Hunyuan3D-2) |
| Cube template | [redotvideo/revideo](https://github.com/redotvideo/revideo) |
| Studio editor | [theatre-js/theatre](https://github.com/theatre-js/theatre) |
| Scene building in Unity | [CoplayDev/unity-mcp](https://github.com/CoplayDev/unity-mcp) |
| Image to 3D | [VAST-AI-Research/TripoSR](https://github.com/VAST-AI-Research/TripoSR) |
| Desktop studio | [nexu-io/open-design](https://github.com/nexu-io/open-design) |

If you are an author and want a clip changed or removed, message [@defileo](https://x.com/defileo) on X.
