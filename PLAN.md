## Solution plan

**Issue:** [`docker-compose.yml` doesn't set memory limits for the LLM proxy service, causing OOM kills on 8GB machines](https://github.com/ascherj/pathreview/issues/130)

### Understand

The development stack needs an OpenAI-compatible LLM gateway, but an unbounded proxy can consume memory needed by PostgreSQL, Redis, Chroma, Docker, and the host. The reproduction configuration intentionally leaves the proposed proxy limit disabled; it also currently nests `llm-proxy` under `vector-db`, so Compose rejects the file before the runtime behavior can be measured.

The actual issue behavior is a proxy container whose runtime memory limit is `0`, allowing it to exceed the intended development budget. The expected behavior is a valid top-level proxy service with a 512 MiB ceiling. On the documented minimum 8 GB host, this raises the stack's configured container limit total from 1.75 GiB to 2.25 GiB and leaves headroom within the recommended 4 GB Docker allocation.

### Map

- `docker-compose.yml`
  - Move `llm-proxy` to the top level of `services`.
  - Keep it behind the `llm` profile so the default mock setup remains keyless.
  - Enable matching `mem_limit` and `deploy.resources.limits.memory` values of `512M`.
  - Retain a local-only port binding, read-only config mount, and liveness check.
- `config/litellm.yaml`
  - Keep the stable `pathreview-default` alias and OpenRouter provider mapping.
  - Ensure provider credentials are read from the environment rather than committed.
- `.env.example`
  - Document the proxy variables without supplying real secrets.
- `core/config.py`
  - Retain only the provider-neutral URL, key, and model settings required to call the proxy.
  - Do not redesign the placeholder review-processing pipeline as part of this issue.
- `pyproject.toml`
  - Add PyYAML as an explicit development dependency for the configuration test.
- `tests/unit/test_compose_config.py` (new)
  - Parse the Compose file and assert that `llm-proxy` is a top-level service.
  - Assert that both memory-limit fields exist, are nonzero, and agree at `512M`.
- `docs/SETUP.md`
  - Document how to start the optional proxy, which environment variables it requires, the 512 MiB budget, and how to inspect the runtime limit.
- `JOURNAL.md`
  - Record the final plan link and verified before-and-after results.

### Plan

1. **Establish a valid reproduction baseline.** Add LiteLLM and run `docker compose --profile llm config` to confirm that the service model normalizes successfully.
2. **Reproduce the missing limit safely.** Start the proxy on an isolated 8 GB development VM, verify that `docker inspect` reports `HostConfig.Memory=0`, and use `docker stats` while a controlled process allocates 640 MiB inside the proxy container. Record that the proxy can exceed the proposed 512 MiB ceiling.
3. **Apply the bounded-memory fix.** Enable `mem_limit: 512M` and `deploy.resources.limits.memory: 512M`, recreate the proxy, and verify that Docker reports `HostConfig.Memory=536870912`.
4. **Add regression coverage.** Add PyYAML to the development dependencies and create a focused unit test that fails if the proxy is missing, nested under another service, has no memory limit, or has inconsistent limit values.
5. **Validate and document the result.** Repeat the controlled allocation and confirm that memory pressure is contained to the proxy while the other services remain healthy. Run Compose normalization, the focused test, `make test-unit`, and `make check`, then update `docs/SETUP.md` and `JOURNAL.md` with the verified commands and results.

The final committed Compose file must contain active limits; the unbounded version is only a temporary reproduction state and must not remain on the branch.

### Inputs & outputs

**Inputs**

- A host or disposable VM with the documented minimum 8 GB RAM and at least 4 GB assigned to Docker.
- `OPENROUTER_API_KEY` and `LITELLM_MASTER_KEY` supplied through `.env`.
- The `llm` Compose profile and `config/litellm.yaml`.
- A controlled 640 MiB allocation workload used only for before-and-after validation.

**Outputs**

- A valid `llm-proxy` Compose service that exposes an OpenAI-compatible endpoint on `127.0.0.1:4000`.
- A normalized Compose configuration with matching 512 MiB memory limits.
- A nonzero runtime limit of `536870912` bytes reported by Docker.
- Automated regression coverage for the service location and limit values.
- Setup documentation explaining startup, health checks, memory verification, and recovery after an OOM-contained test.

### Risks & unknowns

- Adding LiteLLM may be broader than the issue's intended scope because the upstream branch did not contain a proxy service. Confirm this interpretation with the maintainer before opening the final PR.
- `512M` is a budget hypothesis. Representative proxy startup and request traffic may show that it is too low; any increase must preserve headroom for the existing 1.75 GiB of limits and the 8 GB host.
- The current `main-stable` image tag moves over time. The implementation should pin a verified LiteLLM release tag or digest so memory measurements and rollbacks are reproducible.
- Some Compose runtimes treat the `deploy` section as optional. Matching `mem_limit` and deploy limits are planned so local Docker Compose enforces the ceiling while the file remains consistent with the repository convention.
- A real host-wide OOM test can destabilize the machine or lose data. Validation should stop after proving that the unbounded proxy exceeds 512 MiB and should be performed only in a disposable environment.
- The existing review service uses placeholder RAG generation, so routing the full application workflow through LiteLLM is outside this memory-limit fix.

### Edge cases

- The default stack must still start without provider keys when the `llm` profile is not enabled.
- Enabling the `llm` profile with missing or invalid keys should produce a clear unhealthy or request-failure state without exposing secrets.
- The liveness check must not make a billable provider request.
- The same 512 MiB limit must normalize and apply on Docker Desktop/WSL 2 and Linux Compose.
- Proxy startup must remain below the limit with enough headroom for a normal request; otherwise the budget must be adjusted and documented.
- When the proxy reaches its ceiling, PostgreSQL, Redis, and Chroma must remain healthy, and the proxy must be recoverable with `docker compose --profile llm up -d llm-proxy`.
- Configuration parsing or service nesting errors must fail the automated regression test before runtime testing begins.

### Definition of done

- `docker compose --profile llm config` succeeds and lists `llm-proxy` as a top-level service.
- The final runtime inspection reports `HostConfig.Memory=536870912`.
- The controlled before-and-after test demonstrates unbounded growth before the fix and containment after it.
- The Compose regression test, full unit suite, lint, formatting, and type checking pass.
- No real API keys are committed, and setup documentation reflects the final memory budget and commands.
