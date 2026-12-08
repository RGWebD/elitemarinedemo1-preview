# Elite Marine demo: preview gate

Live:    https://rgwebd.github.io/elitemarinedemo1/          (RGWebD/elitemarinedemo1, Pages from /docs)
Preview: https://rgwebd.github.io/elitemarinedemo1-preview/  (RGWebD/elitemarinedemo1-preview, noindex)

Rule from Reese (Dec 7, 2026): no change goes live before he approves it.

1. Edit the generator in /workspace/lead15/gen.
2. `./publish_preview.sh "what changed"` → builds with EM_PREVIEW=1 (noindex on every page, robots Disallow, 404 paths retargeted) and pushes ONLY to the preview repo. Send Reese the preview link + screenshots.
3. After Reese says yes: `./promote_to_live.sh --approved-by-reese "what changed"` → tags the current live head `pre-YYYYMMDD-HHMM` (rollback point, pushed), rebuilds in live mode, checks no noindex leaked, publishes.
4. Rollback: `git -C deploy reset --hard <tag> && git -C deploy push -f origin HEAD:main` (confirm with Reese first: it rewrites the live branch).

`publish.sh` refuses to run without EM_APPROVED=reese (set only by promote_to_live.sh). The very first build was published with EM_FIRST_BUILD=1.
