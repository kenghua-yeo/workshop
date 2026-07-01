# Build & Deploy

## Build a single image

```
podman build -t quay.io/khyeo/adk-agent:v1 -f Containerfile .
podman login quay.io   # ensure write access
podman push quay.io/khyeo/adk-agent:v1
```

The image supports two run modes via the `RUN_MODE` environment variable:

| `RUN_MODE` | Behaviour |
|------------|-----------|
| `agent` (default) | Headless batch run — `adk_agent.py` |
| `web` | Flask web UI on port 8080 — `web_app.py` |

---

## Test locally with Podman

**1. Create volumes:**
```
podman volume create adk-agent-agent
podman volume create adk-agent-input
podman volume create adk-agent-output
```

**2. Export your API key:**
```
export ANTHROPIC_API_KEY="sk-ant-..."
```

**3a. Run as web UI:**
```
podman run --rm -it --name adk-agent \
  -p 8080:8080 \
  -e RUN_MODE=web \
  -e ANTHROPIC_API_KEY=$ANTHROPIC_API_KEY \
  -e API_PROVIDER=anthropic \
  -e MODEL=claude-haiku-4-5 \
  -v adk-agent-agent:/app/agent \
  -v adk-agent-input:/app/input \
  -v adk-agent-output:/app/output \
  quay.io/khyeo/adk-agent:v1
```
Then open http://localhost:8080 in your browser.

**3b. Run as headless agent:**
```
podman run --rm -it --name adk-agent \
  -e RUN_MODE=agent \
  -e ANTHROPIC_API_KEY=$ANTHROPIC_API_KEY \
  -e API_PROVIDER=anthropic \
  -e MODEL=claude-haiku-4-5 \
  -v adk-agent-agent:/app/agent \
  -v adk-agent-input:/app/input \
  -v adk-agent-output:/app/output \
  quay.io/khyeo/adk-agent:v1
```

---

## Copy files into a running container

```
# Using podman cp
podman cp myfile.txt adk-agent:/app/input/
podman cp ./my-job-files/. adk-agent:/app/input/

# Using oc cp (OpenShift)
oc get pods -l app=adk-agent
oc cp ./my-job-files/ <pod-name>:/app/input/
```

Since folders are backed by PVCs, files persist across pod restarts.
