# AGENTS.md — sadisad GitHub Profile README

Public engineering profile rendered on `https://github.com/sadisad`.

## Accuracy & audit rules

- **Evidence over adjectives**: every project bullet, metric, and stack icon must be backed by a public repository or live artifact. Drop badges/icons with zero public evidence behind them (such as unused languages or fragile third-party stats counters).
- **Carry qualifiers into summaries**: when a project README qualifies metrics (e.g., LeafSentry's `model-level screening evidence, not Indonesian field-validated diagnosis`), keep that qualifier directly beside the numbers here too.
- **Anonymous link audit**: check every HTTP(S) URL in `README.md` with unauthenticated `curl -L` (`gh api` masks private repos as existing). Treat LinkedIn `999` as normal bot-wall; fix or remove any `404`/`402`/`000`.
- **GFM render & overflow check**: render via `gh api -X POST markdown -f mode=gfm -f context=sadisad/sadisad` and verify heading order, table count, loaded images, and `scrollWidth <= clientWidth` at both desktop (`1280px`) and mobile (`420px`) widths.
- **Authoritative remote readback**: verify pushed content via `gh api repos/sadisad/sadisad/contents/README.md` (decoded base64), not `raw.githubusercontent.com` CDN which lags after pushes.
- **Sync on downstream releases**: update version tags, new blog posts, and public case-study links here whenever flagship repos (`leafsentry-ai`, `citegate`, `deteksi-matajuling`) or `zulfikarirsyad.my.id` ship new releases.
