# Codex 0.177.3 native integration

The Windows x64 npm binary pinned in release/windows-inputs.lock.json produced
the [schema excerpts](integration.json) via app-server generate-json-schema.
They cover the same Studio fields as [0.170.0](../0.170.0/README.md), including
the ChatGPT login variant and the userMessage variant of ThreadItem.

On 2026-12-12 the development build used the versioned local toolchain with an
isolated, signed-out CODEX_HOME. Studio initialized the native App Server and
read 12 visible models in pages of three. GPT-6.3-Astra advertised low, medium,
high, xhigh, max, ultra and persistent, plus the Fast tier priority. The
offscreen Panel consumed those rows and submitted gpt-6.3-astra, max and
priority to a test endpoint. A separate Bridge fixture checked turn/start on
a resumed thread with ultra and priority.

Signed-in availability, live inference, the Houdini GUI and installed builds
were not tested. The existing RC3 installer still uses 0.170.0.
