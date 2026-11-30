# Changelog

## [v0.2.2](https://github.com/runapi-ai/imagen-4-mcp/releases/tag/v0.2.2) - 2026-11-30

### Changed
- Use the shared Zod 4 schema builder from MCP core and remove the unused direct Zod dependency from this model server manifest. MCP core requires Zod 4.6.6 or newer. Zod 3.x has no patch for GHSA-mrhx-c7xc-m3w5.


## [v0.2.1](https://github.com/runapi-ai/imagen-4-mcp/releases/tag/v0.2.1) - 2026-10-22

### Fixed
- Upgrade @modelcontextprotocol/sdk to ^1.32.1 to address security advisories.
- Update @runapi.ai/mcp-core from 0.5.0 to 0.6.0.


## [v0.2.0](https://github.com/runapi-ai/imagen-4-mcp/releases/tag/v0.2.0) - 2026-09-30

### Changed
- Send tool arguments to the service without local model, enum, range, required-field, or cross-field validation. Tool descriptions still list declared types and known values.
  Migration: Invalid arguments now return the service's error, including its message, instead of a local tool-input rejection.
- Document the 1k output_resolution default for imagen-4-pro on remix_image.
- Depend on @runapi.ai/mcp-core 0.4.5 and send task creation and lookup to each tool's published route.


## [v0.1.9](https://github.com/runapi-ai/imagen-4-mcp/releases/tag/v0.1.9) - 2026-07-31

### Changed
- Resolve MCP prices from the RunAPI Price Schedule API instead of embedded package data.


## [v0.1.8](https://github.com/runapi-ai/imagen-4-mcp/releases/tag/v0.1.8) - 2026-07-20

### Fixed
- Require remix requests to contain between one and eight source images.


## [v0.1.7](https://github.com/runapi-ai/imagen-4-mcp/releases/tag/v0.1.7) - 2026-07-08

### Changed
- Refresh Imagen 4 MCP contract data for current RunAPI fields.

## [v0.1.6](https://github.com/runapi-ai/imagen-4-mcp/releases/tag/v0.1.6) - 2026-07-08

### Fixed
- Publish corrected MCP runtime metadata for the login release.

## [v0.1.5](https://github.com/runapi-ai/imagen-4-mcp/releases/tag/v0.1.5) - 2026-07-08

### Changed
- Publish MCP login onboarding, optional API key metadata, and the updated core dependency.

## [v0.1.4](https://github.com/runapi-ai/imagen-4-mcp/releases/tag/v0.1.4) - 2026-06-24

### Changed
- Publish MCP server v0.1.4.
- Pin the package to @runapi.ai/mcp-core v0.1.3.
- Refresh package and MCP Registry metadata for this release.

## [v0.1.3](https://github.com/runapi-ai/imagen-4-mcp/releases/tag/v0.1.3) - 2026-06-24

### Changed
- Refresh public README metadata for the focused Imagen 4 MCP package.

### Fixed
- Correct the GitHub repository badge URL so package README badges render cleanly on npm and GitHub.

## [v0.1.2](https://github.com/runapi-ai/imagen-4-mcp/releases/tag/v0.1.2) - 2026-06-24

### Changed
- Refresh the public README with focused install paths, model links, and agent prompt examples.
- Update npm and GitHub metadata for developer discovery.
- Keep server.json and packaged contract/pricing data aligned with the release artifact.

## [v0.1.1](https://github.com/runapi-ai/imagen-4-mcp/releases/tag/v0.1.1) - 2026-06-24

### Changed
- Distinct per-line README, npm keywords/description, and GitHub topics for Imagen 4 so the package is discoverable on its own name and capabilities. No tool, schema, or behavior changes.

## [v0.1.0](https://github.com/runapi-ai/imagen-4-mcp/releases/tag/v0.1.0) - 2026-06-24

### Added
- Initial release of the Imagen 4 MCP server: create tasks, poll their status, and check pricing for every Imagen 4 model with a single RunAPI API key.
