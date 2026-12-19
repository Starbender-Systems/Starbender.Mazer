# Release notes

## 1.1.1 (unreleased)

This source checkout prepares Mazer **1.1.1**, advancing from **1.1.0** across all seven packages in the [package map](packages.md). Assembly and file versions advance to **1.1.1.0**. Package readmes, the consumer catalog, installation examples, and coding-agent guidance now use the same version.

All seven packages now target **.NET 11** instead of .NET 10. Retarget every consuming project to `net11.0`, install the .NET 11 SDK on build agents, and update deployed hosts to the ASP.NET Core 11 runtime. Applications that still target .NET 10 need a compatible earlier build. ABP **10.0.2** and MudBlazor **8.6.0** remain unchanged.

The theme packages use ASP.NET Core **11.0.1**. Align any direct references to Blazor, WebAssembly authentication, OpenID Connect, and WebUtilities in consuming applications. The demos use EF Core **11.0.1** for the SQL Server provider and tooling. No schema migration was added. The demo Moment update to **2.31.0** and the shared consumer plugin's Claude Code and Copilot support are described below.

When the selected build is available in your configured feed, align all directly referenced Mazer packages across server, client, and account/AuthServer projects to the same version. Development publishing uses versions such as `1.1.1-prerelease-<run>`. Rebuild and run the application's established checks, including any explicitly pinned assembly versions. See [installation](installation.md) for theme adoption and replacement.

Publication follows the existing development-to-main release process; this preparation does not establish package-feed availability. Bundle provenance records the source revision used for packaging. To recover from an application upgrade, restore its previous Mazer references and lockfiles together, then restore and rebuild.

## Consumer plugin 0.3.2 (unreleased)

The bundled guides and shared skill now specify .NET 11 as the minimum target for the current source. The consumer recipe checker also builds and runs on .NET 11.

## Consumer plugin 0.3.1 (unreleased)

The consumer bundle updates its source baseline, package catalog, installation examples, and shared skill to **Mazer 1.1.1**. Its version advances independently from **0.3.0 to 0.3.1** because the bundled guidance changed. Host metadata and the single shared skill structure are preserved. Historical host verification in [agent setup](agent-setup.md) used the 0.3.0 preview; it does not establish live client acceptance of 0.3.1.

## Consumer plugin 0.3.0 (unreleased)

The consumer bundle adds generated Claude Code plugin metadata and a marketplace shared by Claude Code and GitHub Copilot CLI. OpenAI/Codex packaging is preserved. All hosts use one skill and one set of recipes; Copilot IDE and cloud users can import that complete skill into their application's `.github/skills` directory. See [coding-agent setup](agent-setup.md) for installation and verification.

Host metadata is derived from the canonical plugin name, version, description, repository, author, and marketplace name. This release changes no Mazer packages or runtime contracts. Bundle tests cover extraction, host metadata, portable links, provenance hashes, and standalone repository-skill use; live host acceptance remains a separate check.

## 1.1.0 (unreleased)

The preceding minor-version preparation advanced the library from **1.0.4 to 1.1.0**. All seven packages in that preparation shared version **1.1.0**; assembly and file versions advanced to **1.1.0.0**. This note does not assert that packages or a release tag have been published.

The compatibility baseline remains **.NET 10**, **ABP 10.0.2**, and **MudBlazor 8.6.0**. This version preparation introduces no runtime API, module, theme-name, asset-path, database, or dependency-baseline changes. It aligns package metadata, NuGet readmes, catalog declarations, installation examples, and consumer guidance. Consumer plugin **0.2.2** carries the updated guidance and has its own version lifecycle.

### Upgrade and validation

After the selected 1.1.0 package build is available in your configured feed, align all directly referenced Mazer packages across server, client, and account/AuthServer projects. Use your existing central package-management or project-reference conventions and review regenerated lockfiles. Development publishing produces versions such as `1.1.0-prerelease-<run>`; use the actual available version consistently rather than assuming the stable package already exists.

For an application already using 1.0.4, this version bump alone requires no theme migration or database migration. Rebuild and run the application's established checks, especially when assembly versions are pinned explicitly. For adoption or replacing Basic Theme, LeptonX, or LeptonX Lite, follow the [canonical installation guide](installation.md).

Repository validation evaluates all package/assembly versions, compiles consumer examples, checks theme configuration/selection, and validates the catalog against a generated source inventory. Local package/preview assembly is separate from publication. Browser rendering and authentication still require the application's runtime acceptance checks; successful compilation does not establish them.

### Publication and recovery

Publication follows the existing development-to-main release process. Merging and publishing are separate authorized operations; preparing these files does not perform either operation. Bundle provenance records the actual source commit; the earlier implementation links in [source evidence](source-evidence.md) retain their historical 1.0.4 context.

To undo an application upgrade, restore its previous Mazer references/central versions and lockfiles together, then restore and rebuild. Do not overwrite an immutable published package or move an existing release tag.
