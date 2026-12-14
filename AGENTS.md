# OrbitWatch development instructions

The desktop UI is permanently frozen. Preserve its layout, panel dimensions and positions, typography, colours, spacing, controls, icons, animation, navigation, scrolling, legends, cards, globe and camera framing, robot placement, and interactions unless the user explicitly authorizes a desktop UI change.

Keep mobile UI changes within OrbitWatch's phone layout. Before changing shared frontend code or styles for a mobile repair, capture desktop baselines at 1366 × 768, 1600 × 900, and 1920 × 1080. Compare the same workflows and scene conditions after the repair. Correct any unintended desktop difference before release.

Internal, backend, performance, and security work may proceed when it preserves desktop presentation and interactions.

## Maintenance scope

OrbitWatch V6 completed its diploma submission and presentation. Maintain stability, security, availability, compatibility, and scientific accuracy. Treat dated development plans as historical records. Live Mode and Time Explorer are the two primary modes. Disaster Lab was permanently removed.

Use genuine sources and preserve provenance, timestamps, and unavailable states. Satellite positions are propagated from published elements. Time Explorer uses the newest valid archived epoch at or before the scene time, at most 24 hours old. Keep gaps unavailable and exclude current elements from historical propagation. Use exact published ERA5 weather when available and otherwise the nearest genuine snapshot, preserving its actual timestamp separately from the astronomical scene. Describe basemaps as reference imagery, disclose educational celestial approximations, and present Natural Events as informational reports.

## Production and data protection

Keep scientific provider acquisition bounded, cached, and shared through the backend. Permitted browser map and imagery delivery is separate. Preserve the existing free-tier infrastructure and at least 200 MB of free capacity in each Supabase quota, independently for PostgreSQL and object storage.

The independent ERA5 campaign has 227 approved seasonal timestamps from 1970 through 2026. Preserve its worker, configuration, accepted CDS jobs, timestamps, storage layout, existing data, and provider budgets. Avoid duplicate requests and protect the persisted resume state.

Use disposable databases, test accounts, and fixtures for routine verification. Obtain explicit authorization before touching production data, configuration, services, migrations, provider jobs, or storage. Keep credentials in private configuration and out of browser bundles, logs, and commits.

## Repository and references

Inspect Git status and compare local and remote `main` before editing. Preserve existing work and use fast-forward-only synchronization when the clean branch is behind. Production uses Cloudflare Pages for the frontend and GitHub Actions for EC2 backend releases. Review the enabled workflows before an authorized push. Use both the `[CF-Pages-Skip]` subject prefix and `[skip actions]` for documentation-only commits.

Use the [README](README.md) for the project overview and local setup, the current implementation and [deployment workflow](.github/workflows/deploy-backend.yml) for runtime behavior, and the [V6 release audit](docs/final-release-audit.md) for recorded verification. Consult [deployment and recovery](docs/DEPLOYMENT.md), [scientific accuracy](docs/scientific-accuracy-audit.md), [API usage](docs/API_USAGE.md), and [asset provenance](docs/ASSETS.md) before maintenance in those areas.
