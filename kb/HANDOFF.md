# Handoff

<!-- xs-status:start -->
Pipeline status (generated 2026-10-18T17:19:05.447740+00:00):

- **identity**: done
- **research**: done
- **assets**: done
- **spec**: done
- **template**: done
- **content**: done
- **reconstruct**: done
- **backend**: done
- **refine**: done
- **build**: done
- **first-publish**: done
- **first-live-slack**: done
- **infra**: done
- **review**: done
- **fixes**: done
- **recheck**: done
- **deploy**: todo: record verified deploy evidence
- **delivery**: todo: package the current library and record each part's verified Slack delivery to Abdul
- **final-handoff**: todo: blocked by deploy, delivery
<!-- xs-status:end -->

## Current checkpoint — October 18, 2026

Workflow: server-first (default). The coordinator accepted the fresh independent Sol High live recheck at `5b9be3670be8593835b3d82fe9a60cce2ed77449`: **67 pass cases, no new findings**. Astra's PA-LR-001 HTTPS-preserving bare-route redirects and PA-LR-002 authored HTTP404 recovery both passed on all three environments. The earlier broad review covered 72 cases. Current stage: Sol High final verification and delivery; coordinator acceptance remains separate.

- Production: https://polloamigo.xsolutionsmd.com
- Derek: https://d-polloamigo.xsolutionsmd.com
- Abdul: https://a-polloamigo.xsolutionsmd.com
- Repository: https://github.com/xsolutionsmd/pollo-amigo-tipicos-la-bendici

Production and both previews are independent managed Oracle runtimes. This handoff publishes documentation only; application, runtime, Dockerfile, server, deployment configuration and workflows remain unchanged from the reviewed revision. Final post-push branch/live verification and source-parity receipts are kept in the private company workspace, avoiding self-referential revision commits. Public legacy stage flags are supplemented by those private receipts; pending flags are not fabricated passes.

## Accepted design and content

Home `/`, Menu `/menu/`, Visit `/visit/` and the authored missing-page recovery preserve the accepted El Pastor design, actual company imagery, restrained consistent typography, square controls and no decorative numbering. Reference reconstruction used ordinary browser/developer-tools inspection with desktop/mobile evidence. The recorded REA tool limitation is historical; no repair, waiver or REA execution is claimed.

All 40 live-platform menu entries remain in six text-only categories (3/6/3/9/7/12), with existing DoorDash and Uber Eats destinations. The sourced identity is Pollo Amigo – Típicos la Bendición at 714 York Rd, Towson, 410-494-0061. This static site adds no custom checkout, payment or customer transaction. No sale, individual operator identity or owner-approved menu is established.

The quick final food-identity pass compared the existing item index, provenance, original contact sheets and actual rendered desktop/mobile crops. No concrete dish correction was needed. The library has 34 originals: 27 DoorDash, three Facebook, one Maps interior and three Restaurantguru menu graphics. There are 27 mapped food photos and 13 exact-photo gaps; all nine source families were checked with bounded, honestly recorded coverage. Concealed fillings, recipes, portions and side inclusions remain unproven. Salmon is not substituted for Fresh Salmon Filet. See [media](media.md).

The current media ZIP was delivered to Abdul through the established team channel and verified after reload; an authenticated download matched its exact 14,869,796 bytes and SHA-256. Detailed file/message receipts remain private. The canonical team URL directory already has the correct three short URLs; its matching persisted readback was reused without editing. The original first-live notification is retained and must not be resent. Final URL/message verification is recorded privately after the documentation release.

## Evidence and next action

Private evidence: `runs/live-review-r1.md` and `.json`, `runs/fixes-r1.md` and its release evidence, `runs/live-recheck-r1.md` and `.json`, `runs/infra-r1.md`, `runs/food-identity-final.json`, `runs/media-delivery.json`, `runs/handoff-final.md`, `runs/handoff-verification.json` and `runs/slack-site-links.json`. Media originals/index/CSV remain in the private asset library; public source contains only selected optimized copies and sourced facts. See [validation](../docs/VALIDATION.md).

Next: **Coordinator inspect and accept** final handoff from its actual private verification/delivery records. Then perform the required last scoped Derek-only menu-photo variation using accepted mapped dishes and one focused review/fix pass. Do not implement it during this handoff or merge it into main/Abdul. Main and Abdul's menu must remain text-only. The whole assignment is not complete until that later step is accepted.

Unknowns remain omitted: current in-store prices, individual operator name, holiday exceptions, six dated print-only dishes, ambiguous variants and 13 exact dish photos. No invented allergens, prices, ratings or operational promises.

## Cleanup

Retain the dedicated `polloamigo-build-20261018` builder/current cache, current correction check image, `app/node_modules` and `app/dist` for the immediate Derek-photo work; recheck after that variation. Preserve evidence, package, source and active managed runtime/recovery state. Own browser tabs close at handoff. The obsolete first-release archive remains intact because automatic approval review rejected its recycling; the private handoff records its exact path and 23,185,408-byte size for manual cleanup. Do not retry through another tool or shell. No global prune, gateway modification or unrelated cleanup.

## December 22, 2026 font delivery

Vite now fingerprints WOFF2 files in `app/src/fonts` and the preload URLs. Licenses remain in `app/public/fonts`. Latin, accented text, punctuation and all characters used on the pages were retained. Source Code Pro, where used, retains its full character set. Every built page matched the prior first viewport at 390 and 1440 CSS pixels in Chromium once fonts and images settled.

## December 22, 2026 hosting

The Roost preview is https://polloamigo-sandbox.xsolutionsmd.com. The dev branch stays in Git with its separate work. The hosting change is limited to disabling its runtime in `ops.yaml`. Check both sites after release.

## December 22, 2026 runtime revision

The final image now passes its build revision to the existing entrypoint. Roost still supplies GIT_SHA first. Verify the exact commit at /version.json in the container check and again on the live site. Site content and preview settings are unchanged.
