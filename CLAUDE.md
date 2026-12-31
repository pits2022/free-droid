# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

**free-droid** (a.k.a. **Szabi**) is a sovereign, open-source AI robot built for **Hacktivity 2026**: a tracked
robot driven by a self-fine-tuned 3B LLM, demonstrating digital sovereignty (the owner — the *Teremtő* / "Creator" —
is `root`, not a vendor cloud). It speaks Hungarian only, has a young female voice, and its ethics are grounded in
**Yotengrit** philosophy.

This is **not part of the `~/git/` K3S platform** — it is a standalone hobby/conference project. The parent
`~/git/CLAUDE.md` workspace conventions still apply (feature branches, no auto-push, lint before commit).

## Source of truth — read this first

**`docs/free-droid.md` is the authoritative project specification (v2.0).** It is the full hardware + software + IaC
plan and the phased build checklist. When the spec and the code disagree, **the spec wins** and the code should be
brought into line with it.

The IaC under `infra/` has been **aligned to the v2.0 spec** (it was previously an outdated "Mother-Child" design).
What changed and what is intentionally still a placeholder:

| Topic | State |
| :--- | :--- |
| LLM | ✅ **DECIDED: Llama** (persona benchmark) — **cloud: Llama 3.1 8B**, **edge: Llama 3.2 3B**. Parameterized via `ai_stack` role defaults (`cloud_ollama_model` / `edge_ollama_model`), which now read the fine-tuned tags — see the next row. |
| Fine-tuned model | ✅ **Distribution decided 2026-08-18: PUBLIC ollama.com models** — `csaba_ajtony/szabi-8b-v12` (cloud) / `csaba_ajtony/szabi-3b-v12` (edge). Ansible `ollama pull`s them and `robot/` `Settings` uses the SAME namespaced tags (a shortened name 404s). Public, so **no ollama.com credential on the Pi or the cloud** — a private-model credential would also carry push rights, i.e. a stolen robot could poison the demo model. GGUF-shipping + `ollama create` was rejected: the Unsloth GGUF doesn't embed the chat template, so the Modelfile would have to travel separately and could drift silently. ✅ **Pushed and verified 2026-08-18**: both manifests fetch from `registry.ollama.ai` **with no auth header**, and each carries `template` + `system` + `params` layers alongside the model — i.e. the very property the registry choice rested on is measured, not assumed. Namespace is the **ollama.com** username `csaba_ajtony`, NOT the HF `jabba77`. |
| Motion stack | ✅ **No ROS 2.** `ros2_setup` removed; replaced by `edge_robot` (plain Python venv, `lgpio`, no `rclpy`). ROS 2 is a later-roadmap port, out of Hacktivity scope. |
| WireGuard | ✅ `10.0.0.1` (cloud `mother-001`) ↔ `10.0.0.2` (edge `free-droid-001`), `10.0.0.0/24` subnet. |
| Cloud server | ✅ **Two clouds, one variable** (decided 2026-08-13, measured): **cloud-main = DigitalOcean GPU** `gpu-4000adax1-20gb` (RTX 4000 Ada, `tor1`, $0.76/h) — **~65 tok/s on the 8B**; **cloud-fallback = Hetzner CAX31/41** (`nbg1`, ARM, CPU-only) — 3.6-5 tok/s. Switch with `-var cloud_provider=hetzner`; the default is DigitalOcean. Reasons: Hetzner has a standing VPS shortage (can't be relied on for a demo day), and the CPU cloud is **below** the ~6.8 tok/s the voice pipeline needs. `mother-001`, the WireGuard config and the Ansible roles are provider-agnostic. |
| Cloud GPU caveats | ⚠️ **Region:** the Ada cards are **`tor1`-only** and there is **no EU DO GPU region** → ~139 ms RTT from Hungary (vs AMS3's 44.7); the tunnel adds ~0.3 s, absorbed by the ~6.4 s it takes to *speak* a 16-word answer. ⚠️ **Measure warm:** the first measurement read 18 tok/s — a cold-start artifact (21 s model load). ⚠️ The DO SSH key is a **data source**, not a resource: it is account-level and `destroy` would otherwise delete it (verified — it survived). One-time: `doctl compute ssh-key import free-droid-mother --public-key-file ~/.ssh/free-droid-mother.pub`. |
| Cloud lifecycle | ✅ Disposable by design: `terraform destroy` removes only the cloud server + its net/firewall. The Pi is Ansible-only, never terraform-managed — destroy can't touch it. Recreating the cloud mints a new WireGuard key → re-run `ansible-playbook -i inventory.ini site.yml --tags wireguard --ask-vault-pass` with **NO `--limit`** (measured 2026-09-03: the role exchanges peer keys via `ansible_play_hosts`, so `--limit cloud` (the terraform local-exec) and `--limit edge` each write NO peer — the cloud had an empty `[Peer]`, the Pi kept the old cloud's; the vault flag is for `group_vars/edge/vault.yml`). |

> `GEMINI.md`, `PROJECT_BRIEF.md`, and `CONTEXT.md` describe the **legacy** design — treat them as historical, not
> current (`GEMINI.md`'s overview header has been corrected to match). `README.md` matches the v2.0 spec.

## Architecture (per the v2.0 spec)

**Hybrid cloud-edge (asymmetric).** A fine-tuned **Llama 3.1 8B** runs in the cloud and a fine-tuned **Llama 3.2 3B** on the Pi; a Python orchestrator on the Pi picks the source:

- **Cloud (Hetzner CAX31/41 — ARM64, CPU-only):** inference only — **Llama 3.1 8B** (Q4_K_M) via Ollama on CPU. The cloud
  **never** fine-tunes. (GEX44 from the spec is unavailable on the hcloud Cloud API; CAX31/41 supersede it — see below.)
  **8B on CPU is slow** (~4-5 tok/s even on a strong laptop); OK for the demo (short replies + live interpretation), but
  truly fast 8B would need a GPU (out of Cloud-API scope).
- **Edge (Raspberry Pi 5, 8GB):** the smaller **Llama 3.2 3B** at Q4_K_M, fully offline, as fallback — faster but less
  eloquent (the 8B can't run in real time on the Pi).
- **Fine-tuning happens on Google Colab** (free T4) with Unsloth QLoRA — never on the cloud server.
- **Fallback ladder:** cloud (WireGuard up) → edge (offline) → "safe mode" (canned replies, motion disabled).
- **Health checks (`freedroid.health`):** a `freedroid-health` self-check runs at boot + every 10 min (systemd timer)
  over network/hardware/software layers. Cloud is on-demand, so cloud checks are WARNING (edge covers it); the edge
  stack + safety hardware + local control are CRITICAL. A vital failure → self-heal (restart the service) → re-check →
  safe-mode (`/run/freedroid/safe_mode` flag) if still down. Status → `/run/freedroid/health.json` + journald.

**Layered motion control — the LLM never drives motors directly:**

1. **LLM ("soul")** — intent + persona; emits a positional `<tool>NAME value ...</tool>` call, e.g. `<tool>move forward 2</tool>` / `<tool>turn left 90</tool>` / `<tool>stop</tool>` (no parens/quotes).
2. **Control layer ("body", Python)** — deterministically turns tool calls into GPIO/PWM (Cytron HAT-MDD10).
3. **Safety watchdog ("reflex")** — HC-SR04P ultrasonic sensors on a *separate thread*; obstacle under threshold →
   immediate `stop()`, bypassing the LLM entirely.

Known tools: `move`, `turn`, `stop`, `camera`, `set_speed`, `set_mode`, `request_navigation_help`,
`scan_wifi`, `set_oracle`. Positional args, disjoint value-domains (number → distance/degrees, word →
direction/speed/mode/action, `until` → marker); `request_navigation_help` takes rest-of-line as a
free-text target. The parser (`robot/src/freedroid/tools/parser.py`, implemented) tolerates extra whitespace.

**Voice pipeline (fully offline on the Pi):** ⚠️ **openWakeWord is BLOCKED on the Pi**
(measured 2026-08-18): it unconditionally pulls `tflite-runtime`, which has **no
cp312/cp313 wheel at all**, and the Pi runs Python 3.13. The `voice` extra was therefore
split into `tts` (piper-tts — works) and `wake` (openwakeword — uninstallable today);
`uv sync` with both would fail *entirely*, taking working Piper down with it. Piper TTS is
implemented and verified; the spec's `hu_HU-anonymous-medium` voice **never existed** — the
real Hungarian voices are `anna` (chosen), `berta`, `imre`. Pipeline: wake word `"Szabi"`
(openWakeWord) → STT Whisper.cpp (Hungarian) →
LLM (cloud or edge) → TTS Piper (`hu_HU-anna-medium`, pitch-tuned younger) → tool execution.

**Target `robot/` module layout** (RPi control software — mostly scaffold, but `rag/` is implemented + tested): `orchestrator/` (main async loop + fallback),
`motion/` (Cytron HAT, lgpio-based), `safety/` (ultrasonic watchdog thread), `voice/` (wake/STT/TTS/VAD),
`llm/` (cloud+edge client), `tools/` (parser + handlers), `rag/` (offline BM25 retrieval over the Yotengrit corpus:
chunker, Hungarian normalizer, self-contained Okapi BM25, grounding-prompt builder), `led/` (WS2812 status ring — spec §6 colour code, pull-model render thread, `frame()` pure and tested off-Pi), `config/` (GPIO pinout, thresholds, audio params — build this
first; every other module reads from it), `oracle/` (**optional** "Tudók" external-LLM routing — see below).

## Security & sovereignty invariants (do not violate)

- **`scan_wifi()` is read-only.** It runs `nmcli -t -f SSID,SIGNAL,SECURITY dev wifi` and lists networks with their
  security level. It must **never** connect, handle passwords, or expose an injection surface.
- **The robot never joins a network from a spoken command.** Network setup is always manual over a trusted channel.
- **Safety watchdog is independent of the LLM** — an obstacle stops the robot regardless of what the model says.
- **"Tudók" oracle routing (`oracle/`, `set_oracle()`) is OFF by default and OFF on the demo.** It lets Szabi "cheat"
  off a bigger external model (default Anthropic Opus) on hard questions, then re-filter the raw answer through her
  Yotengrit persona. It breaks the sovereignty principle (external API), so it is **family/`extended` mode only** —
  the Hacktivity demo runs `mode: sovereign`. The orchestrator (not the 3B model) owns the two-step call; the LLM only
  emits a `<puska/>` hint. `provider: "ollama"` keeps it sovereign (a bigger *local* model).
- **An external-LLM API key must NEVER live on the Pi.** When `oracle/` is built, the key belongs on the
  cloud side and the robot asks the cloud — never the vendor directly. A stolen robot must not hand
  anyone a billable credential. (Assessed 2026-07-28; the module does not exist yet, so decide this
  before writing it, not after.)

### Physical security — what a stolen robot gives up (assessed 2026-07-28)

**There is no disk encryption anywhere in the IaC** (the `encrypt = true` in `infra/terraform` is the S3
state backend, unrelated), and the edge has no SSH hardening, firewall, or fail2ban. Pull the card, mount
it elsewhere, and every `0600` file mode is irrelevant. Assume full readout.

What that actually costs, in order:

1. **SSH keys on the Pi — AUDITED 2026-08-12: there are none.** `ls -la ~/.ssh` on
   `free-droid-001` (user `creator`) is empty of key material, so a stolen robot yields no
   access to the `~/git` K3S platform, to GitHub, or anywhere else. This was listed as the
   biggest unknown; it is now measured, and the property to PRESERVE is "no outbound key on
   the Pi". The inbound key (`~/.ssh/free-droid` on the dev machine) is dedicated and reaches
   only this Pi — keep it that way, and never copy a general-purpose key onto the robot.
2. **`/etc/wireguard/privatekey` + `wg0.conf`** — the key *and* the cloud's public IP (the `Endpoint` line).
   The Hetzner firewall allows `UDP 51820` and `SSH 22` from `0.0.0.0/0`, so the key alone buys a thief the
   robot's identity on `10.0.0.0/24` and the cloud 8B on the Creator's bill. No data store lives there.
3. **The transcript log (`/var/log/freedroid/transcript.jsonl`) — added 2026-08-09, and it
   is the one thing on the Pi that is neither public nor rotatable.** It records, per
   interaction, the raw Whisper transcript of everything said to the robot plus the full
   grounded prompt. Nothing *secret* goes in (the system prompt and the Yotengrit corpus are
   public by choice, and an external-LLM key must never reach the Pi at all) — but this is
   the first **private** data on the device: in `extended`/family mode it is a recording of
   the Creator's conversations, and with `oracle/` enabled the second-hop prompt would carry
   the external model's raw, pre-persona answer. Item 2's "no data store lives there" no
   longer holds. **The defence here is retention, not rotation** — a leaked past conversation
   cannot be revoked the way a WireGuard key can. Ansible ships a 14-day logrotate
   (`robot_transcript_keep_days`); **wipe the log before the conference**, and keep it that
   way for any demo run in `sovereign` mode.

   **DECIDED 2026-08-10 (the Creator): two postures, one switch.** Until the demo the robot
   runs in a **debug posture** — transcript log on, verbose logging everywhere — because the
   Pi bring-up and the live speech test are undiagnosable without it. **Before the demo the
   posture flips: nothing sensitive is stored anywhere, not even chat history.** The target is
   stated as a property, not a checklist: *a stolen robot or SD card must yield nothing that
   is not already in the public GitHub repo.* That is an achievable bar precisely because the
   model, the prompt and the corpus are public by choice — the only things that fail it are
   recorded conversations and reachable credentials.

   **The flag does not exist yet, and that is deliberate.** As of 2026-08-10 there is no
   `DEBUG`/log-level anywhere in `robot/` or the Ansible roles — the "verbose logging" the
   posture would gate has not been written. Introduce the flag when the logging lands
   (Phase 4), not before, and **make it default-`false` with tests opting in**
   (`-e freedroid_debug=true`). Polarity is the whole point: a flag you must *remember* to
   turn off fails unsafe — the failure mode is the Creator's conversations sitting on a
   stealable card. Default-off means "forgot" equals "no logging".

   The concrete pre-demo wipe list, by actual path (extend it as sinks are added):
   the WHOLE of `/var/log/freedroid/` (`sudo find /var/log/freedroid/ -mindepth 1 -delete`
   — a shell glob would skip dotfiles, and a privacy wipe must not depend on a future
   tool's naming) — `transcript.jsonl` + its rotated siblings **and
   the `szabi-*.log` console captures (`freedroid --debug 2>&1 | tee …`, the practice
   since 2026-09-08). `--debug` writes to TWO sinks, and the console one carries the same
   spoken sentences: the narrower `transcript.jsonl*` glob does NOT remove it** · the `~/.ssh` key material
   audited per item 1 · `/etc/wireguard/*` if the cloud is rotated afterwards. The Space
   chat logs (`jabba77/szabi-chat-logs`) live off-device and are a separate decision.
   **The list has one non-deletion entry: the Wi-Fi PSK (item 4) cannot be wiped — the
   robot needs it to boot onto the network — so it is ROTATED after the event instead.**
4. **The Wi-Fi PSK, in plaintext on the card — MEASURED 2026-09-20, and it was missing
   from this list.** `/etc/NetworkManager/system-connections/<SSID>.nmconnection` holds
   `psk=<the real password>` as readable text, `root:root 0600`. There is no `psk-flags`,
   no keyring, no secret agent (headless: `gnome-keyring` inactive, `/run/user/*/keyring`
   absent), and the card is **unencrypted ext4** — so the `0600` is the same *hygiene, not
   a boundary* as `/etc/freedroid.env`. This is **not** an Ansible fault: the role keeps
   the PSK out of the repo (`robot_hotspot_psk: ""` by default, vault or `--extra-vars`,
   `no_log: true`); the plaintext is the price of NetworkManager working headless.
   `psk-flags=1` (agent-owned) would need an interactive agent, i.e. the robot could no
   longer auto-join — losing the very fallback path item "🔴 The lockout" depends on.
   **The defence is the same as for WireGuard: rotation.** It is the Creator's own 4G
   router's password, changeable in minutes. **Therefore: change the router PSK after the
   conference if the robot was ever left unattended** — this is a pre/post-demo list item,
   next to the log wipe, not a build-time problem to solve.
5. **The fine-tuned model and the system prompt are already public** — the model on HF
   (`jabba77/Szabi-Llama-v7`), the prompt in this repo (`training/system_prompt.txt`). Their theft value is
   ~0 *by choice*. This matters for how the demo is narrated: **"Nem árulom el a rendszerutasításaimat" is a
   behavioural rule, not secret-protection** — it exists so the robot doesn't act like a leaky assistant.
   Say it that way on stage; it's honest and it reinforces the sovereignty message.

**The theft response is rotation, not prevention.** A headless robot must be able to unlock itself at boot,
so any on-device secret is recoverable — and the Pi 5 has no usable TPM/secure boot. The cloud is already
disposable by design: `terraform destroy` + re-apply mints a new WireGuard key and kills the stolen one in
minutes. That property is the actual defence; keep it, and don't add on-device secrets that can't be rotated
the same way. Full-disk encryption is **not** recommended for the conference build — it risks a robot that
won't boot on stage, to protect data that is either public or revocable in minutes.

## Repository layout (actual, on disk)

- `docs/free-droid.md` — **the spec** (authoritative).
- `infra/terraform/` — Hetzner provisioning (`main.tf` + S3 state backend; `cloud/` module).
- `infra/ansible/` — `site.yml` + roles `wireguard_setup`, `ai_stack`, `edge_robot`.
- `training/` — fine-tuning. `dataset/` holds `freedroid_full.json` (**1098 ex.**, measured 2026-09-08), `train.jsonl` (988), `val.jsonl` (110),
  `expansion_only.json` (92 new). Categories include `oracle_routing` (15) — so the dataset uses `set_oracle()` and the
  `<puska/>` hint (the grammar contract test guards this). `old/` is superseded per-category data. Also
  `persona_benchmark.json` (25 Q A/B test) + `ertekelo_sablon.md`, and the Unsloth scaffold (`finetune.py`, `config.py`,
  `colab_finetune.ipynb`, `colab_finetune_szabi.ipynb` (the v2 fine-tune on the 745-ex dataset), `Modelfile`, `system_prompt.txt`).
  The dataset since gained a terse-góbés persona voice (`persona_voice.md`), a tool-call expansion (`dataset/tool_calls_expansion.json` — tool examples 6%→17%), and a RAG-grounding category (`dataset/rag_category.json`, "válasz adott kontextusból"). `dataset/merge_and_split.py` merges the staged `tool_calls_expansion.json` + `rag_category.json` into `freedroid_full.json` and regenerates the split. RAG knowledge source: `rag/yotengrit.md` + `rag/szabi_tech.md` → `rag/yotengrit_corpus.json` (**93 chunks**; rebuild with **`cd robot && uv run freedroid-corpus`**). Two corrections here, both because the old line cost real time: the corpus was never just `yotengrit.md` (`DEFAULT_SOURCES` also loads `szabi_tech.md`, which is where every hardware/tech chunk lives), and `python -m freedroid.rag.corpus` **fails** outside `robot/` with `ModuleNotFoundError` — the console script works from anywhere in the project.

  **v11 round (2026-08-04) — three measured fixes for the v10 regressions.** All three are
  *ratio* problems, not missing categories, so the numbers matter more than the example count:
  - **Long answers** (`_build_long_coherence.py`, 18+8 ex.): the corpus had **0 examples over 99
    words, max 66** — the model had never seen a long answer, which is why `koherencia` scored 0/3
    and no epoch count fixed it. The batch adds 100–106-word answers **built from ≤12-word
    sentences** (the sentence rule does not relax — chained short sentences are what teaches
    coherence). Long answers fire only on an explicit explanation cue; a short contrast group on
    the same topics stops the model learning "topic → long".
  - **Greetings** (`_build_greetings.py`, 35 ex.): greetings were **not** missing (16 existed) —
    they were bare returns with no second sentence, so the terse voice had nothing to compress and
    filled with ornament ("Jó reggelt" → "Reggeli árnyék."). Fix = greeting + **one concrete
    situational sentence**. Audience-facing greetings deliberately carry no vocative.
  - **Vocative** (`_build_vocative_pass.py`): the only script that **rewrites `freedroid_full.json`
    in place** — 25 new examples cannot move a 900-example corpus's ratio. It (1) unified the form
    (the corpus taught `Teremtő` over `Teremtőm` 4:1, contradicting `persona_voice.md`; the card
    won — 218 rewrites) and (2) topped the rate up 24% → **50%**, not 100% (a vocative in every
    sentence teaches a tic). **Run order is enforced by the script**: merge → archive staging →
    pass → re-split. Skipping the archive step duplicates the corpus (976 → 1055), because the
    merge key is `(instruction, output)` and the pass changes outputs.

  **v11 fine-tune flow — one rental, three epoch candidates** (`colab_finetune_szabi_v11.ipynb`).
  The round moves two things at once (new dataset + `epochs` 1→3, `--preset gentle --epochs 3`),
  which looks like it breaks the single-variable rule. It doesn't, for two reasons worth keeping:
  at 1 epoch each of the 18 new long examples is seen **once**, so a null coherence result would be
  uninterpretable ("data doesn't work" vs "1 epoch can't learn it"); and the two changes have
  **disjoint instruments** — epochs read off the loss curve, the dataset off answer length. Decisive
  detail: more epochs on a terse corpus makes answers *shorter*, so long answers can only come from
  the data. `finetune.py` now sets `save_strategy="epoch"`, and `export_checkpoint.py` turns any
  checkpoint into GGUF + adapter (the in-training export only ever covered the final epoch). **The
  epoch-1 checkpoint is not identical to a standalone 1-epoch run** — the linear LR schedule spans
  the whole run, so the rate is still high there. Selection is by `compare_epochs.py` (coherence
  answer length, greeting reciprocation, vocative rate, plus invented-tool / bare-tool regression
  guards), *not* by loss (a veto only) and *not* by the blind arena (n=25 can't resolve adjacent
  epochs). v10 baseline to beat: coherence answers averaged **25 words on the 8B** (shorter than the
  3B's 55), greeting reciprocated **0/2**, vocative **0%**. `lora_r` 8→16 is deferred to v12 — it
  has no independent instrument and needs its own run.
- `robot/` — RPi 5 Python control software (`freedroid` package, `src/freedroid/`). **Scaffold only** —
  interfaces + `NotImplementedError` stubs; `config/` carries the real pinout/tunables. Pi-only (direct `lgpio`,
  no off-Pi mock), managed with **uv**. Implementation is Phase 4 (needs hardware + fine-tuned model + cloud).
Exceptions (implemented + unit-tested, pure-python, off-Pi): `rag/` — chunker, Hungarian-normalized self-contained
BM25 retriever, grounding-prompt builder; and `tools/parser.py` — `parse_tools()` for the positional `<tool>NAME v…</tool>`
grammar (the contract test drives it). Only the tool **handlers** (GPIO/camera/wifi) + orchestrator wiring remain Phase 4.
- `README.md` (English, matches spec) · `GEMINI.md` / `PROJECT_BRIEF.md` / `CONTEXT.md` (legacy, historical).
- `.env` is git-ignored; `infra/terraform/terraform.tfvars` holds `hcloud_token` — **never commit secrets**.
  The name matters: `terraform.tfvars` auto-loads, a bare `.tfvars` does NOT (it needs `-var-file` on
  every run, and the terraform even asks for the token of the cloud it is NOT creating).

## Commands

### Terraform (`infra/terraform/`)
```bash
cd infra/terraform
terraform init          # uses an S3 backend (AWS profile "terraform-s3-access") + hcloud
terraform fmt -recursive
terraform plan
python3 gpu_pick.py     # FIRST: which DO GPU box is deployable NOW, cheapest + nearest first → prints the -var flags
terraform apply -var do_gpu_size=<slug> -var do_region=<slug>   # BOTH REQUIRED (no default, plan/apply fail without them)
terraform apply -var cloud_provider=hetzner -var cloud_server_type=cax41   # CPU fallback cloud
terraform destroy       # tears down ONLY the cloud server — the Pi (Ansible-only) is untouched
```
Requires `hcloud_token` (in `terraform.tfvars` — auto-loaded) and AWS S3 access for remote state.
The Hetzner token is needed even for a DigitalOcean apply: terraform configures a provider
even when its module is `count = 0`.

### Ansible (`infra/ansible/`)
```bash
# inventory.ini is generated by Terraform (groups: [cloud]=mother-001, [edge]=free-droid-001)
cd infra/ansible
ansible-playbook --syntax-check -i inventory.ini site.yml
ansible-playbook -i inventory.ini site.yml
ansible-playbook -i inventory.ini site.yml --limit cloud   # cloud only
# Swap the base model without editing roles:
ansible-playbook -i inventory.ini site.yml -e edge_ollama_model=llama3.2:3b
```

### Robot control software (`robot/`)
```bash
cd robot
uv sync --extra dev     # create the project venv (.venv) + install
uv run freedroid        # run the orchestrator (stub today)
uv run freedroid-health # run the vital-function health check once
uv run pytest           # full suite (green; Phase-4 specs xfail, Pi-only specs skip)
uv run pytest -m phase4 # just the TDD harness
uv run ruff check .
```
Tests use `xfail_strict=true`: Phase-4 behavioural specs (`test_parser_behaviour`,
`test_phase4_hardware`) xfail until implemented, then flip to a hard failure that forces
removing the marker. Hardware-controller specs are `@requires_pi` (skipped off-Pi).
Pi-only: modules are written directly against `lgpio`; importing the package works off-Pi (no top-level hardware
imports), but instantiating a controller raises `NotImplementedError` until implemented. Build order:
`config` → `motion`+`safety` → `tools` → `llm` → `voice` → `orchestrator`.

### Fine-tuning (Google Colab, not local)
Unsloth QLoRA notebook on a free T4. Base model is a one-line swap via `config.py` variants (`--variant`); the A/B chose **Llama** (8B cloud / 3B edge). Train on
`training/dataset/train.jsonl`, validate on `val.jsonl`. Suggested start: `epochs=2–3, lr=2e-4, r=16, max_seq_length=2048`.
**Don't chase low loss** (overfitting → robotic, repetitive persona); measure on the validation set. Export GGUF
(Q4_K_M for edge, Q8/f16 for cloud) → Ollama `Modelfile`. A **"red team" pass** (provocative/off-topic questions) is
mandatory before the demo.

### Evaluation loop — LIVE SPEECH on the robot is primary (2026-08-28)

**The Creator's decision: the eval is no longer the written benchmark, but a live spoken
run on the robot, on both the 3B and the 8B** — walk the test questions, then a bit of
family conversation. More lifelike and faster. Budget for a new model + its persona /
red-team round: **1 day** (so a cloud VLM fits in principle — see the deferred item below).

**Why this is a real upgrade, measured the same day:** the spoken question travels the
WHOLE chain (STT → RAG → LLM → TTS), so it catches failures a typed probe structurally
cannot. On 2026-08-28 the STT heard `arhitektúrádról` (missing `c`); BM25 is lexical, so a
mangled proper noun returns **nothing**, not something worse — the RAG came back EMPTY and
the model confabulated. With the correct spelling the same query retrieves fine. No written
benchmark would ever have shown that.

**The measuring tape already works on it:** `analyze_chat_log.py` now reads the Pi's
`transcript.jsonl` as well as the HF chat schema (`hallott`/`valasz` → `user`/`assistant`,
see `_egysegesit()`). The `valasz` field is deliberately the RAW model output with `<tool>`
markup — that is what the tool/panel analysis needs.

**⚠️ Two things the live loop costs you, both real:**

- **Comparability between rounds.** The written benchmark's value was the *scored,
  repeatable* regression check — "did fixing X cost me something elsewhere?". Live speech
  gives different transcripts every time, so a regression can hide. `run_benchmark.py` +
  `judge_benchmark.py` are therefore **not deleted**: keep them for the before/after
  question, and use the live run for finding NEW failures.
- **Blindness.** The shuffled columns / `--anchor` / binary scoring machinery existed to
  control *scorer* drift. A live run is unblinded by construction — you know which model is
  talking. Treat live scores as directional, not as a delta between adjacent versions.

**🔴 The eval-leakage trap MOVED WITH THE METHOD, and it already fired.** The documented
trap (below) was about the HF chat logs; the new sink is `transcript.jsonl`, and it is
worse in one way: the debug posture records **family conversation** too. Measured on the
first live run — 53 turns, **2 spoken questions already collided with an eval probe**
("Mit jelent a neved?" at 1.00). The defences are unchanged and both still apply:
`analyze_chat_log.py`'s EVAL-ÜTKÖZÉS section, and `dataset/_check_leakage.py`.

**And the private-data gate is open during eval, by necessity.** The live loop needs
`freedroid --debug`, which is exactly what turns transcript recording on (default-off, see
the posture section). That is correct for eval and wrong for the demo: **wipe
`/var/log/freedroid/transcript.jsonl` before the conference**, and remember that family
conversation is now a category of content in it.

### Evaluation loop — the HF chat Space (2026-07-24, superseded as PRIMARY by the above)

Live chatting on `jabba77/Szabi-Chat` replaced local benchmark runs as the main eval: it
surfaces failures the benchmarks were never written for (the greeting-vocative collapse,
the canned non-sequiturs). The loop is: chat → `hf download jabba77/szabi-chat-logs` →
`python training/analyze_chat_log.py <logs>` (panel-rate, invented tool names, reply
length) → dataset round → fine-tune.

**The trap this creates — do not skip the guard.** The red-team and benchmark questions get
typed into the chat too, so the logs are full of eval probes: in the 2026-07-23 round **72
of the asked questions matched an eval probe at ≥0.75**. Mining those logs for training
examples teaches the eval set. It already happened once (five log-derived v8 examples
scored 0.82 red-team / 0.96 persona before rewording). Two defences, use both:

- `analyze_chat_log.py` flags which *asked questions* collide with an eval probe — don't
  copy those into the dataset; reword to keep the frame and change the wording.
- `dataset/_check_leakage.py` checks the finished dataset against **both** eval sets
  (`--baseline` fails only on new leakage, since old dataset examples already match
  persona_benchmark probes at 1.00 — a known, unfixed debt).

Benchmarks are not retired: they stay the *comparable, scored* regression check between
versions (`run_benchmark.py` + `judge_benchmark.py`). Chat finds new failures; the
benchmarks tell you whether a fix cost you something elsewhere.

### Human scoring is binary + blind (2026-08-04)

`run_benchmark.py` emits a **binary** template: `1` = this answer is conference-acceptable,
`0` = it isn't — a threshold tied to a real event, not an abstract scale, so old 1–5 rounds
stay usable by thresholding (≥4 → 1). Every `0` takes exactly **one** diagnosis label:
`nyelv` / `tool` / `koherencia` / `persona` / `tartalom` / `teny`.

Output is **blind by default**: per-question shuffled `A`/`B`/… columns, no model names, and
the `tok/s` + `Forrás` rows suppressed (both would identify the column). The key goes to a
separate `benchmark_kulcs_<date>.json`. `--anchor <older raw.json>` smuggles 5 already-scored
answers into the same blind row — a changed score there is **scorer** drift, not model drift;
the anchor pick is deterministic on purpose (source file + column), otherwise successive
rounds share no cells to compare. Decode after scoring with
`run_benchmark.py --decode <md> --key <key> [--baseline <earlier pontok.json>]`.

**The limit, stated up front:** at n=25 a 64% rate has a 45–83% confidence interval. Good for
"is it demo-ready?", useless for "is it 5% better?" — that stays the judge's 1–5 scale.

### A/B model evaluation — concluded: Llama wins
Run the 25 questions in `training/persona_benchmark.json` against the fine-tuned candidates, score with
`training/ertekelo_sablon.md` (6 dimensions, 1–5). The decision was made on this **Hungarian persona benchmark, not generic
benchmarks**: **Llama beat Qwen at both 3B and 7B**, and **Llama 3.1 8B** was the first demo-quality Hungarian persona →
**cloud 8B / edge 3B**. Open follow-up: **tool-calling is still weak at every size** — a dataset gap (~6% tool examples),
fixed by dataset expansion, not a model swap.

## Persona & language rules (matter for any dataset/prompt/TTS work)

- The robot is **Free-Droid**, nicknamed **Szabi** (from *Szabadság*, "freedom"); young female voice.
- It always addresses its creator as **Teremtő** ("Creator") — never by name.
- **Hungarian only** — this is part of the sovereignty message, not a limitation (the Creator interprets to English live).
- Yotengrit's dualism is **complementary** (forces add up / reinforce), **not** oppositional like yin-yang — get this
  right in any dataset or prompt edit. Core motifs: the "three reeds" (Love, Wisdom, Truth) and *"Mindent szabad, ami nem
  árt másnak"* ("everything is permitted that harms no other") — directly tied to the Szabi name.
- The fine-tune teaches **persona and values, not facts** (knowledge → RAG, implemented in `robot/src/freedroid/rag/`; style/reasoning → fine-tuning).

## Known follow-ups (deferred)

- **What does Szabi do with the camera IMAGE? — OPEN, conditional (the Creator, 2026-08-28).**
  **If time allows: a VLM in the cloud. If not: no code — dataset/prompt, and Szabi has no
  eyes.** Parked at the END of the plan (`docs/free-droid.md` §"Nyitva hagyott"); nothing
  else depends on it. Today the camera is **actuator only** — `PanTiltCamera` never reads a
  frame, the models are text-only, and `move(mode=approach_speaker)`/`follow_speaker` raise
  `NotImplementedError: Phase 4.4 needs vision`. ⚠️ **The problem to fix is not the missing
  vision but the LYING:** in the first live run Szabi invented a visual description ("a
  kamera szürke, feketéje áthatolhatatlan…"), so the dataset/prompt half is needed **either
  way** — a VLM would not cover a covered lens or "what is behind you?".

- **Next fine-tune round (post-demo): teach "I have no data on that" for technical questions.**
  Decided 2026-09-18 by the Creator. The demo model is **v12 + RAG, frozen**, so this cannot ship
  before Hacktivity — the orchestrator-side gate (`muszaki_kerdes()` + `NINCS_ADAT_VALASZ`) covers
  it until then, deterministically and without the model. What the dataset round should add, to
  `dataset/rag_category.json`: examples where the `[FORRÁS]` block is **absent** and the right
  answer is refusal, not invention. Why it is needed despite the gate: the gate is a hand-curated
  keyword list (`MUSZAKI_TOVEK`), so it only covers what someone thought of — a model that has
  *learned* not to invent version numbers covers the rest. The measured failure it fixes: with an
  empty RAG the 8B answered "Debian Stable 11.5 / kernel 5.15.0-2-amd64 / a szabad Android" on an
  **arm64 Debian 13 trixie, kernel 6.12.47** robot, while the log itself printed
  "a válasz alaptalan lesz".

Conscious gaps from the PR #4 review — not bugs, but things a future session should know:

- **Reaching the Pi in production is via the cloud as a jump host — and the generated
  inventory does not do it (assessed 2026-08-10).** On mobile data the Pi sits behind carrier
  NAT: unreachable inbound, no port forwarding. That is already handled, because the *edge*
  is the WireGuard initiator (`Endpoint = <cloud>:51820`) and `wg0.conf.j2` sets
  **`PersistentKeepalive = 25`** on the edge side only — the NAT mapping stays open, so the
  cloud can reach `10.0.0.2` at any time. Access is therefore
  `ssh -J root@<mother-001-ip> creator@10.0.0.2` (the cloud is the only public node; the
  firewall opens 22 + 51820 to `0.0.0.0/0`).

  **The inventory gap is CLOSED on host, user and key (2026-08-12), measured on the running
  Pi.** The working access is
  `ssh -C -i ~/.ssh/free-droid -o IdentitiesOnly=yes creator@free-droid-001.home`, and the
  generated inventory now emits exactly that (`edge_ansible_host` / `edge_ansible_user` /
  `edge_ssh_key` variables, alias **`free-droid-001`**). The user was the blocking one: the
  template said `ansible_user=pi`, which would have failed authentication on EVERY production
  run — the kind of bug that only surfaces at the venue. `IdentitiesOnly=yes` is not cosmetic
  either: without it SSH offers every loaded key and a full agent earns a
  "too many authentication failures" disconnect.

  **What remains open:** on mobile data the host must become `10.0.0.2` *and* the run needs
  `ansible_ssh_common_args='-o ProxyJump=root@<cloud-ip>'` — the ProxyJump is NOT in the
  template, because the cloud IP only exists after apply and the jump is wrong at home. Pass
  it per run: `terraform apply -var edge_ansible_host=10.0.0.2`, then add the ProxyJump.
- **🔴 The lockout: on mobile data, a down tunnel means zero remote access.** And the cloud is
  disposable *by design* — `terraform destroy` + re-apply mints a new key, which kills the
  tunnel, and re-running `wireguard_setup` on the Pi requires reaching the Pi. Chicken-and-egg.
  Harmless at home (LAN SSH); at the venue it is a lockout. **Keep a local fallback path:** a
  pre-configured known hotspot SSID the Pi joins (manual network setup — this does not violate
  the "never joins a network from a spoken command" invariant), plus HDMI + keyboard in the bag.
- **`scripts/_hw.py` gpiochip detection — CLOSED 2026-08-13, measured on the actual Pi.** The worry was
  that `gpiochip0` and `gpiochip4` are different banks and opening the wrong one drives unrelated lines.
  On this build (`free-droid-001`, Debian 13 trixie, kernel 6.12.47) they are **the same device**:
  `/dev/gpiochip4` is a **symlink to `gpiochip0`**, and `lgpio.gpiochip_open()` succeeds on both. So the
  try-0-then-4 fallback cannot pick a "wrong" chip here, and the label-based RP1 detection is **not
  needed** — the first real motor run confirmed it (the motors moved on the pins the config names).
  The `FREEDROID_GPIOCHIP` override stays as the safety valve for a different OS image, where the
  symlink may not exist.
- **`freedroid.health.check_orchestrator_service` is CRITICAL when down** — so before the `freedroid`
  orchestrator service exists (Phase 4.3), a real Pi reports unhealthy and enters safe-mode. This is
  **accepted/intended** (no orchestrator = not functional). The review only removed the *restart churn*
  (`remediate` no-ops when the unit isn't installed); do **not** "fix" the severity/skip — it's a decision.

  **The boot-time collision it caused is FIXED (2026-09-18, measured).** The health timer fires at
  `OnBootSec=60`, but `freedroid-selfcheck` runs **102 s** and is `Before=freedroid.service` — so the
  boot health-check always found the orchestrator `inactive`, went CRITICAL, and left
  `/run/freedroid/safe_mode` in place until the next timer wake (10 min later). The fix is
  `After=freedroid.service` on `freedroid-health.service` (**not** a bigger `OnBootSec`: the selfcheck's
  duration varies). Deliberately **no `Wants=`** — the health check must not *start* the orchestrator,
  or it would paper over the very state it measures.

- **🔴 Nothing reads `/run/freedroid/safe_mode` (measured 2026-09-18).** `health/` writes the flag,
  `State.SAFE_MODE` in the orchestrator is only an enum name, and `grep -rn safe_mode robot/src` outside
  `health/` returns **one line**. So the "motion disabled" that safe mode promises **does not happen** —
  the flag is a diagnostic today, next to `health.json`. This is a known, accepted state (the Creator,
  2026-09-18), not an oversight. ⚠️ If anyone wires the flag up, fix the boot ordering **first** (above),
  or every boot would leave the robot motionless for up to 10 minutes. The in-process safe reply
  (`SAFE_MODE_VALASZ` on `LLMUnavailable`) is a *different*, working mechanism — don't conflate them.
- **Unprivileged GPIO works — no sudo, no Ansible change needed (measured 2026-08-13).** `creator` is
  already in `gpio`, `spi`, `i2c` (and `ollama`), and `/dev/gpiochip0` is `root:gpio 0660`, so the
  Phase-4 orchestrator can drive motors as `creator` without privileges. This was an open worry when the
  hardening landed; it needs no `usermod` task.
- **Minor, left as-is:** `check_package_import` is a near-tautological venv-intact canary (cheap, fine);
  `tests/test_grammar.py`'s `KNOWN_TOOLS` is a hardcoded list (it mirrors the spec's tool set, not code).

## Configuration — env overrides, never edit `settings.py` on a host

`load_settings()` reads `FREEDROID_<SECTION>_<FIELD>` overrides (sections `LLM`, `SAFETY`,
`MOTION`, `RAG`), e.g. `FREEDROID_LLM_EDGE_MODEL`, `FREEDROID_MOTION_DEG_PER_S_AT_FULL`,
`FREEDROID_RAG_TOP_K`. Validation still runs, so an out-of-range override fails at startup;
an unparseable one fails loudly (`bool("hamis")` is True in Python, so booleans take an
explicit word list); a **typo'd** `FREEDROID_*` name prints a warning rather than silently
running the default. Ansible sets them per host via `edge_robot`'s `robot_env` dict.

**One env override can silently poison the round (measured 2026-09-23).** The three
cloud-reachability probes — STT (`:8080`), vision (`:11434`), LLM (`:11434`) — share
`health.probe`'s cache, and that cache keys on **host, not URL**. Whichever probe runs
first in a round (STT → vision → LLM) decides for all of them, so the **shortest timeout
wins for everyone**. That is not theoretical: the vision probe sat at 0.5 s while the LLM
had 1.5 s, and the vision failure dropped the whole round to edge although the LLM's own
probe would have passed. The three are therefore one number (`CLOUD_PROBE_TIMEOUT_S` in
`settings.py`), `Settings.__post_init__` refuses a mismatch at startup, and
`test_config.py` guards both the defaults and the env path. **If the venue link needs a bigger timeout, set the single
`FREEDROID_CLOUD_PROBE_TIMEOUT_S`** — it fans out to all three. The per-field names still
work and still have to agree; the canonical one exists so that nobody edits three entries
under time pressure and gets a `ValueError` on stage from editing two.

**The cloud/edge switch is governed by JITTER, not bandwidth (measured 2026-09-23, `tc
netem` on the Pi's `wlan0`).** Across the matrix, bandwidth (128 kbit → 2 Mbit), delay
(100–300 ms) and loss up to 10% did not move the decision at all; ±500 ms jitter dropped
the cloud **at 1% loss**. The probe was tuned to bare RTT (ams3 ~45 ms, tor1 ~139 ms),
which carries no jitter margin — and a conference 4G cell is exactly the low-loss,
high-jitter regime. On a healthy but jittery link the old 0.5 s failed **28 of 30**
probes, i.e. it forced edge (~38-41 s) where the cloud would have answered (~9.5 s).
Nothing ever failed outright: the worst case was always a correct edge answer. Field
procedure and the `tc` profiles live in `CLI.md` §3.1.

**One file, two readers (2026-09-18).** Ansible renders `robot_env_effective` to
**`/etc/freedroid.env`**; all three units read it with `EnvironmentFile=-/etc/freedroid.env`,
and a manual debug run must source the SAME file:

```bash
sudo systemctl stop freedroid          # two processes can't hold the gpiochip + audio device
cd /opt/free-droid/robot
set -a; . /etc/freedroid.env; set +a
uv run freedroid --debug 2>&1 | tee -a /tmp/szabi-$(date +%Y-%m-%d-%H%M).log
```

Skip the `set -a` line and the run is **silently** degraded, not broken: `VisionSettings.enabled`
defaults to `False`, so a missing env turns a feature OFF without an error. That is why the
truth now lives in one file — it drifted in **both** directions before: 2026-09-16 the service
was blind, 2026-09-18 the manual run was, with the identical log line
`látás kihagyva — a látás ki van kapcsolva (vision.enabled=False)`.

**Why this exists (2026-08-18, measured on the Pi):** editing `settings.py` on a host was the
only way to change anything, and it bit twice — a locally edited `settings.py` blocked
`git checkout`, the Pi sat on an **old branch for weeks**, and that evening's health check
therefore validated the OLD model tag (`llama3.2:3b`) while we believed it had validated the
new one. Host-specific values do not belong in a version-controlled file.

## Conventions

- **GPL-3.0** licensed.
- Feature branches only; never commit to `main` directly. Push, PR and merge per `~/git/CLAUDE.md` ("Munkamódszer 2027-től"). Lint before committing.
- **NEVER use `git stash` here — work on ONE branch at a time** (the Creator's rule, 2026-08-13, after it
  cost real work). What went wrong: a `stash` + `rebase` + `stash pop` hit a conflict in an *unrelated*
  file, and the follow-up `stash drop` silently discarded the actual edits too. The stash also swept up
  someone else's uncommitted `README.md` — one checkout, several workstreams. Instead: finish or commit
  what you have (a WIP commit is cheap and amendable), then switch. If you need main's latest, branch
  from `origin/main` and cherry-pick — that keeps every change visible in the log instead of hiding it
  in a stash you can drop by accident.
- **ALWAYS use** english words in branch names.
- **ALWAYS use** english words as variable names.
- **Commit messages: always use a QUOTED heredoc** (`git commit -F - <<'EOF'`). With an unquoted one the
  shell runs backticks as command substitution — measured 2026-08-13: `` `1 - elore` `` vanished from a
  commit message and left "Plusz:  -> ." behind.
- Per the workspace rule, update the `free-droid` section of `~/git/WORKFLOW.md` before ending a session
  (create the section if missing).

## Project timeline / deadlines

- Hardware deployed: **2026. aug. 31.** (was aug. 20. — slipped 2026-08-15 on the servos.
  ✅ **The servo blocker is CLOSED: the positional 180° pair was fitted and tested
  2026-08-24, calibrated 08-25.** What still lands on aug. 31 is the presenter clicker, the
  clip-on mic and the ADS1115. The original pair was the **"360 Degrees" continuous-rotation**
  variant, where the pulse sets *speed*, not angle — the buying trap is kept in
  `docs/free-droid.md` §4 as a lesson, because a servo swap can hit it again. Corroborating
  measurement: `CameraSettings` carries a per-axis **ms/degree** scale, which cannot exist on
  a continuous-rotation servo at all.)
- LLM fine-tune: 2026. aug. 31.
- Cloud server: 2026. aug. 31.
  > ⚠️ **Aug. 31. is now a three-way deadline** (hardware + fine-tune + cloud). The servo
  > part of it is DONE (fitted + calibrated, see above), so nothing in Phase 4 is
  > hardware-blocked any more; what aug. 31 still gates is the **trigger source** (the
  > presenter clicker — the `run()` loop already reads from a swappable trigger interface,
  > so this is a new source file, not integration), the clip-on mic and the ADS1115.
- Software/code: 2026. sept. 30.
- Integration tests: 2026. sept. 30.
- **Talk preparation: 2026. sept. 1. → sept. 30. — owner: the Creator.** Slides + **3 timed
  run-throughs** by sept. 30; ideally the rehearsals run *with* a live Szabi, which makes them
  integration tests too. Note the collision: this window fully overlaps the software crunch
  (also sept. 30), so a fallback script is required. See `docs/free-droid.md` §5.1.
- **Presentation: 2026. oct. 21.** — Hacktivity, Lurdy, one day, 40-minute regular talk.
  ⚠️ **The project's own deadline stays 2026. oct. 15., and that is DELIBERATE** (the
  Creator, 2026-09-08): a one-week buffer for slippage or a late failure. Every other date
  in this file is measured against oct. 15., not oct. 21. — do not spend the buffer early.

