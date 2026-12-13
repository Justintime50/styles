# Websites & Infrastructure

- Site must have a `www.` alias configured
- Site must have `SSL` configured (eg: LetsEncrypt)
- Site must pass an `SSL cert test` with an `A` or better rating
- Site must pass a `speed test` check
- Site must pass a `compatibility test` check
- Site must have minified HTML, CSS, and JS where possible
- Configure databases with at least one main read/write node and multiple read-only replicas for scaling and failover. Applications read only from the replicas and write to the main node. Pull reporting and analytics from a dedicated replica so production data isn't affected
- Load balance services to at least 2 instances for each "container" so they stay available when one or more nodes fail
- Give services a healthcheck, and kill and automatically restart them when it fails, for automated recovery
