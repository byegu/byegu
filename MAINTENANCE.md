# Maintaining this profile

## Design

- `assets/hero-light.svg` and `assets/hero-dark.svg` are the README header. The headline and the note are embedded raster images; the three check marks are SVG paths drawn with a CSS animation. They contain no script, remote font or external resource. Update both themes together.
- `assets/cover-*.webp` and `assets/stack.webp` are rendered from a local HTML layout (IBM Plex Sans KR, Nanum Pen Script) with real service screens. Re-render and replace the files to change their copy; keep the alt text in the README in step with them.
- The stack board uses Devicon and Simple Icons marks. Sources and licenses are recorded in `assets/STACK-ICONS-LICENSE.md`.
- The README uses native Markdown/HTML for project descriptions and links, so the profile stays readable when an image is unavailable.
- `projects/` contains personal case studies, not copies of the team source repositories.

## Activity

`.github/workflows/profile-activity.yml` generates the light/dark contribution SVGs daily and on manual dispatch. Its two actions are pinned to full commit SHAs. Only the refresh job has repository contents-write permission; it uses the repository's short-lived `GITHUB_TOKEN`, not a personal access token.

Run the workflow successfully before publishing a README that references `assets/activity-light.svg` and `assets/activity-dark.svg`. Keep the last successful output on refresh failure. Do not substitute another user's contribution graph or example data.

The solved.ac badge is the only external image-generation service in the README. Its direct profile link remains available independently. A tier value is not hardcoded because it can change.

## Content

Personal implementation, team decisions and team awards are intentionally distinct. Update dates, roles and metrics from verified project records. Do not publish private contact data, certificate identifiers, source archives or secrets with this profile.

## References

- [snk](https://github.com/Platane/snk): contribution animation.
