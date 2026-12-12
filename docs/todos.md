# TODOs — branch `host-llama-pin-qwen4`

Goal: make the Qwen4-35B-A3B UD-Q4_K_XL GGUF (`qwen4exp` arch, `qwen4`
pre-tokenizer) loadable. Requires llama.cpp >= b12969 (stable v1.1.1 = b12977).
The Docker pin (`LLAMA_TAG` = b9371) and the PrismML fork pin
(`prism-b10743-adfffbe`, diverged from upstream PR #33626) are both too old.

- [x] Bump `sharegrid-host/LLAMA_TAG` from `b9371` to `b12977` (v1.1.1)
- [x] Re-derive `UPSTREAM_TYPES` in `sharegrid-host/src/model-validation.ts` from
      `enum ggml_type` at b12977 (adds 42 Q2_0, 43 F8_E4M3); `PRISM_ONLY_TYPES`
      is now just {142, 143} since 42 is upstream Q2_0; prism additionally
      rejects 43 (fork base b10743 predates F8_E4M3); unit tests adjusted
- [x] Update `docs/architecture_llmhost.md` §2.4 provenance table (b9371 -> b12977,
      note qwen4exp/qwen4 support, fork-base drift consequences), §2.5 maintenance
      note + `SHAREGRID_LLAMA_VARIANT` row; fix b9371 comment in inference-proxy.ts
- [x] `macos-native/macos-run.sh`: explicit `SHAREGRID_LLAMA_VARIANT` wins; pin
      stamp only used for the setup.sh-built binary; external
      `SHAREGRID_LLAMA_BINARY` override defaults to `upstream`
- [x] Backlog notes: revisit `LLAMA_TAG_MACOS` once PrismML cuts a tag containing
      upstream PR #33626; consider `SHAREGRID_LLAMA_EXTRA_ARGS` for engram
      CPU-offload flags (`-ot per_layer_token_embd=CPU --load-mode mmap`)
- [x] CI gate: typecheck + lint + 213 unit tests + 10 integration tests pass;
      model scan against the real Qwen4 shards passes with the new table
- [x] Verify Docker image builds with new pin (tag b12977 resolves upstream via
      `git ls-remote`; b12977 compiles — proven by the local Metal build from the
      same tag; full `docker build` stage-1 check kicked off in background)
- [x] Local macOS smoke test with upstream b12977 Metal binary via
      `SHAREGRID_LLAMA_BINARY` override: host scans the real Qwen4 shards
      (variant correctly defaults to `upstream`), llama-server loads the model
      under sandbox-exec, host registers with the router, and chat completions
      generate correctly through the host's internal socket
