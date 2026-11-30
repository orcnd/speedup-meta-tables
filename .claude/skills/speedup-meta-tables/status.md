# Status

Updated 2026-11-30.

- Version: 0.1.2 prepared (GitHub v0.1.1 released 2026-11-26)
- Repository: github.com/orcnd/speedup-meta-tables (public), first commit 01a415d
- WordPress.org: approved 2026-11-30 (https://wordpress.org/plugins/speedup-meta-tables); 0.1.2 staged in `../speedup-meta-tables-svn`, not committed

## Done

- Lab engine (round 8) ported into the plugin, with automatic observe, build, rebuild and drop.
- PHPCS (WordPress, PHPCompatibilityWP) clean.
- Lab checks on the plugin: 154 captured queries 0 differences; WordPress-level test 855 comparisons 0 differences;
  race test 0 stale rows. Benchmark in `benchmarks/`.

## Open

- Not tested: a live site, multisite, persistent object cache, MariaDB, other plugins filtering `query`.
- `repair` command added after the WordPress-level test; tested only on the lab.
- No DB version routine yet: base tables are created on activation and before each build.

## Next

- Try it on a real store with real traffic and see what it learns.
