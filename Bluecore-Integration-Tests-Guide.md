<html><head></head><body>
<p>This page explains how to run integration tests locally and in GitHub Actions, including local code testing, remote branch testing, and dev-mode workflows for rapid iteration.</p>
<hr>
<h2>What this test runner does</h2>
<p>The main entrypoint is:</p>
<pre><code class="language-bash">./scripts/integration-tests.sh
</code></pre>
<p>It orchestrates:</p>
<ul>
<li>Docker Compose stack startup (API, Workflows, Marva, middleware, DB, Keycloak, etc.)</li>
<li>DB readiness + integration DB setup</li>
<li>bluecore-models migrations</li>
<li>pytest execution for <code>tests/integration</code></li>
</ul>
<hr>
<h2>Quick start</h2>
<p><strong>Run full integration suite (default behavior)</strong></p>
<pre><code class="language-bash">./scripts/integration-tests.sh
</code></pre>
<p><strong>Run one file only</strong></p>
<pre><code class="language-bash">./scripts/integration-tests.sh tests/integration/marva/test_health.py
</code></pre>

</code></pre>
<hr>
<h2>Mode overview</h2>

Mode | Command | Typical purpose
-- | -- | --
Standard | ./scripts/integration-tests.sh | Validate stack using default images + normal lifecycle
Ref-based | ./scripts/integration-tests.sh --api-ref <ref> ... | Test specific remote branches/tags from selected repos
Dev mode | ./scripts/integration-tests.sh --dev-mode ... | Rapid local iteration with live code mounts


<hr>
<h2>Ref-based testing (remote branch/tag code)</h2>
<p>Use ref flags to pull code from remote repos and build only those components:</p>
<pre><code class="language-bash">./scripts/integration-tests.sh --api-ref my-feature-branch
./scripts/integration-tests.sh --workflows-ref my-feature-branch
./scripts/integration-tests.sh --marva-ref my-feature-branch
./scripts/integration-tests.sh --models-ref v0.12.0
</code></pre>
<p>You can combine them:</p>
<pre><code class="language-bash">./scripts/integration-tests.sh \
  --api-ref api-branch \
  --workflows-ref wf-branch \
  --marva-ref marva-branch \
  --models-ref v0.12.0 \
  tests/integration/marva/test_health.py
</code></pre>
<h3>Important behavior</h3>
<ul>
<li><code>--api-ref</code> builds API from <code>external/bluecore_api</code></li>
<li><code>--workflows-ref</code> builds Workflows from <code>external/bluecore-workflows</code></li>
<li><code>--marva-ref</code> builds both Marva + marva-keycloak-middleware from <code>external/marva_editor</code></li>
<li><code>--models-ref</code> runs migrations from <code>external/bluecore-models</code></li>
</ul>
<hr>
<h2>Dev mode (rapid local development)</h2>
<p>Dev mode is designed for fast edit → rerun loops.</p>
<pre><code class="language-bash">./scripts/integration-tests.sh --dev-mode tests/integration/marva/test_health.py
</code></pre>
<h3>Dev-mode defaults</h3>
<ul>
<li>Keeps stack up between runs</li>
<li>Skips pull/reset by default</li>
<li>Builds local dev images by default</li>
<li>Uses live-code mounts (when dev override is active)</li>
</ul>
<h3>Stop and clean dev-mode stack</h3>
<pre><code class="language-bash">./scripts/integration-tests.sh --dev-mode-stop
</code></pre>
<hr>
<h2>Local code path control</h2>
<blockquote>
<p><strong>Important:</strong> If you want test runs to reflect your exact local checkout paths, set them explicitly.</p>
</blockquote>
<pre><code class="language-bash">LOCAL_BLUECORE_API_DIR=/path/to/bluecore_api \
LOCAL_BLUECORE_WORKFLOWS_DIR=/path/to/bluecore-workflows \
LOCAL_MARVA_DIR=/path/to/marva_editor \
./scripts/integration-tests.sh --dev-mode tests/integration/marva/test_health.py
</code></pre>
<p>If behavior looks stale, run <code>--dev-mode-stop</code> first, then rerun dev mode.</p>
<hr>
<h2>Common use-case scenarios</h2>
<p><strong>1. Validate everything quickly from defaults</strong></p>
<pre><code class="language-bash">./scripts/integration-tests.sh
</code></pre>
<p><strong>2. Test only Marva integration checks in dev loop</strong></p>
<pre><code class="language-bash">./scripts/integration-tests.sh --dev-mode tests/integration/marva/test_health.py
</code></pre>
<p><strong>3. Test API feature branch + Marva feature branch together</strong></p>
<pre><code class="language-bash">./scripts/integration-tests.sh \
  --api-ref my-api-branch \
  --marva-ref my-marva-branch \
  tests/integration/marva/test_health.py
</code></pre>
<p><strong>4. Pin models migrations to a release tag</strong></p>
<pre><code class="language-bash">./scripts/integration-tests.sh --models-ref v0.12.0
</code></pre>
<hr>
<h2>GitHub Actions usage</h2>
<p><a href="https://github.com/blue-core-lod/terraform/actions/workflows/bluecore-integration-test.yml" target="_blank">Use the manual workflow in Actions </a>
(<code>bluecore-integration-test.yml</code>) to run integration tests with selectable refs/images.</p>
<p>Typical manual inputs include:</p>
<ul>
<li><code>api_ref</code></li>
<li><code>workflows_ref</code></li>
<li><code>marva_ref</code></li>
<li><code>models_ref</code></li>
<li>Optional image overrides</li>
<li>Optional pytest target</li>
</ul>
<p>This enables branch-based integration validation without editing workflow code.</p>

<br/>
<h3>GitHub Actions Workflow Test Page</h3>
<img width="800" alt="test suite" src="https://github.com/user-attachments/assets/6ac135f0-432a-46f5-a2ea-c1e16996cbba" />

<hr>

<h2>Command reference</h2>
<pre><code>./scripts/integration-tests.sh [runner options] [pytest args]

Runner options:
  --dev-mode             Start/reuse dev stack with live mounts
  --dev-mode-stop        Tear down the dev-mode stack
  --api-ref &lt;ref&gt;        Build API from a specific branch/tag
  --workflows-ref &lt;ref&gt;  Build Workflows from a specific branch/tag
  --marva-ref &lt;ref&gt;      Build Marva + middleware from a specific branch/tag
  --models-ref &lt;ref&gt;     Run migrations from a specific branch/tag
  -h, --help             Show help
</code></pre></body></html>