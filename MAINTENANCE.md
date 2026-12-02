# Maintaining this profile

## Design

- `assets/header.svg` is the pixel-art name banner shown in the README. `assets/banner/<time>-<season>.svg` holds its twelve scenes (day, sunset, night × spring, summer, autumn, winter); `.github/workflows/banner-time.yml` copies the one for the current hour and month in Korea over `header.svg`. They are original drawings made of 3px cells (a lakeside with mountains, a forest and a cabin, mirrored in the water); the backdrop and the name are embedded raster images and the motion is CSS animation inside the SVG. They contain no script, remote font or external resource.
- `assets/cover-*.webp` are rendered from a local HTML layout with real service screens. Re-render and replace the files to change their copy; keep the alt text in the README in step with them.
- Stack badges come from shields.io. The project descriptions stay readable when a badge is unavailable.
- `projects/` contains personal case studies, not copies of the team source repositories.

## Activity

`.github/workflows/profile-activity.yml` generates the light/dark contribution SVGs daily and on manual dispatch. Its two actions are pinned to full commit SHAs. Only the refresh job has repository contents-write permission; it uses the repository's short-lived `GITHUB_TOKEN`, not a personal access token.

Run the workflow successfully before publishing a README that references `assets/activity-light.svg` and `assets/activity-dark.svg`. Keep the last successful output on refresh failure. Do not substitute another user's contribution graph or example data.

The solved.ac badge (mazassumnida) and the shields.io badges are the external image services in the README. A tier value is not hardcoded because it can change.

## Content

Personal implementation, team decisions and team awards are intentionally distinct. Update dates, roles and metrics from verified project records. Do not publish private contact data, certificate identifiers, source archives or secrets with this profile.

## References

- [snk](https://github.com/Platane/snk): contribution animation.
