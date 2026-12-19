# Ollama Gateway

[Chinese edition](README.zh-CN.md)

Ollama Gateway is an asynchronous inference service written in Go. It queues requests, assigns each task to an idle Ollama worker that supports the requested model, and stores the result for later retrieval. Clients receive a task ID as soon as the gateway accepts a request.

[Quick start](#quick-start) · [Scheduling policies](#scheduling-policies) · [API](#api) · [Current limitations](#current-limitations)

## Scheduling overview

Teams that share GPUs can choose how the gateway allocates capacity. Both policies respect the model list configured for each worker. Running tasks continue to completion without preemption by newly queued requests.

| Policy | Queue organization | Selection rule |
| --- | --- | --- |
| Global greedy | One priority queue per model | Serve VIP requests first, then batch requests. Within each priority, serve the oldest request first. |
| Affinity stealing | One FIFO queue per owner and model | Serve each worker's own queues first, then allow idle workers to take eligible tasks from other owners. |

For example, a team with dedicated GPUs can use affinity mode to give its own requests priority while allowing idle workers to process another team's backlog for the same model.

## Quick start

### 1. Start the gateway

Run the following command from the repository root with Go 1.26 or later. The [default configuration](config.yaml) enables mock execution, so the example requires neither a GPU nor a running Ollama server.

```bash
go run ./cmd/server
```

### 2. Submit a task

In a second terminal, submit a request for a model assigned to `userA`. The scheduler reads the `X-Model` header. Ollama reads the `model` field in the JSON body. Use the same name in both locations, including the capitalization in `workers[].models`.

```bash
curl -X POST "http://localhost:1103/api/generate" \
  -H "Content-Type: application/json" \
  -H "X-User: userA" \
  -H "X-Model: Qwen3:30b-a3b-thinking-2507-q4_K_M" \
  -H "X-Request-ID: demo-001" \
  -d '{"model":"Qwen3:30b-a3b-thinking-2507-q4_K_M","prompt":"hello","stream":false}'
```

The gateway returns `202 Accepted` with task metadata. A queued task may have the following values.

```json
{
  "task_id": "demo-001",
  "status": "queued",
  "queue_position": 1
}
```

For each subsequent submission, change `X-Request-ID` or omit the header and use the generated `task_id` in the following queries.

### 3. Retrieve the status and result

```bash
curl "http://localhost:1103/api/task?id=demo-001"
curl "http://localhost:1103/api/task/result?id=demo-001"
```

The result endpoint returns `202 Accepted` while the task is queued or running. With the default settings, mock execution takes about 30 seconds after dispatch. Query the result again to see the selected worker ID in `mock_result`. With a live worker, the gateway returns the complete upstream response body.

Use the batch endpoint to retrieve status metadata for multiple task IDs in one request.

```bash
curl -X POST "http://localhost:1103/api/tasks/status" \
  -H "Content-Type: application/json" \
  -d '{"ids":["demo-001","demo-002"]}'
```

## Architecture

```text
Client
  |
  | POST /api/generate
  v
Gateway Handler
  |  validate the request, create TaskInfo, and enqueue Job
  v
Scheduler
  |  select a queued task and an eligible idle worker
  v
Execution Goroutine
  |  POST {worker.url}/api/generate
  v
Ollama Worker
  |  return the response through ResultCh
  v
Task Manager
  |  store status, timestamps, result, error, cancellation reason
  v
Client
  |  GET /api/task, GET /api/task/result, DELETE /api/task/cancel
```

The task manager retains completed, failed, and canceled tasks in memory. A periodic cleanup removes records that exceed the configured retention period. Clients can cancel a task while it remains in the queue.

## Scheduling policies

### Global greedy

Set `server.mode` to `"global"` to enable [global greedy scheduling](internal/policy/global.go).

For each idle worker, the scheduler compares the first task in each compatible model queue. It selects the highest-priority task and breaks ties by enqueue time. Separate queues prevent a request for a busy model from blocking requests that an idle worker can serve.

The header `X-Task-Type: batch` assigns the lower priority. The gateway treats any other value, including an omitted header, as VIP.

### Affinity stealing

Set `server.mode` to `"affinity"` to enable [affinity scheduling with work stealing](internal/policy/affinity.go).

At startup, the scheduler creates one queue per configured `(owner, model)` pair. An `owner` value of `shared` designates shared capacity. Each other value designates a specific owner.

**Request routing**

1. If the requester owns a worker that supports the model, the task enters the `(requester, model)` queue.
2. Otherwise, if a shared worker supports the model, the task enters the `(shared, model)` queue.
3. If neither route exists, the gateway rejects the request.

**Worker selection**

The scheduler first checks all idle workers for tasks in their own queues. A worker that supports several models takes the oldest eligible task across those queues. If no idle worker can serve its own queues, the scheduler considers work stealing.

| Idle worker | First choice | Eligible sources for work stealing |
| --- | --- | --- |
| Shared | Shared queues | Dedicated queues for supported models |
| Dedicated | Its owner's queues | Other owners' dedicated queues for supported models |

Dedicated workers cannot take tasks from shared queues. Affinity mode ignores `X-Task-Type` and orders each queue by enqueue time. Queue positions are local to each owner and model.

## Configuration

The server reads `config.yaml` from its working directory. The following example defines one shared worker and one dedicated worker.

```yaml
server:
  port: ":1103"
  mode: "affinity"              # "global" or "affinity"
  mock: true                    # simulate execution without Ollama
  mock_task_duration: 30        # seconds
  request_timeout: 30           # upstream Ollama request timeout, seconds
  max_request_body_mb: 10
  task_result_ttl: 3600         # seconds after a task finishes
  task_clean_interval: 600      # seconds between cleanup runs
  max_queue_size: 100

workers:
  - id: "qwen3:14b"
    url: "http://127.0.0.1:21434"
    owner: "shared"
    models: [ "qwen3:14b" ]

  - id: "thinking-userA"
    url: "http://127.0.0.1:11410"
    owner: "userA"
    models: [ "Qwen3:30b-a3b-thinking-2507-q4_K_M" ]
```

To use live workers, verify each worker's base URL and model list, set `server.mock` to `false`, and restart the gateway. The gateway forwards the original request body unchanged to the selected worker's `{url}/api/generate` endpoint.

## API

| Method and path | Behavior |
| --- | --- |
| `POST /api/generate` | Submits an inference task and returns `202 Accepted` with task metadata. |
| `GET /api/task?id=<task_id>` | Returns the task status, queue position, timestamps, and any error or cancellation reason. |
| `GET /api/task/result?id=<task_id>` | Returns the completed result, `202` while pending, `410` after cancellation, or `500` on failure. |
| `DELETE /api/task/cancel?id=<task_id>` | Cancels a queued task. Attempts to cancel a running task return `409`. |
| `GET /api/tasks` | Lists tasks. Use `?status=` to filter by status and `X-User` to filter by requester. |
| `POST /api/tasks/status` | Returns status metadata for multiple task IDs without the result bodies. |
| `GET /api/queue/status` | Reports queue length, worker counts, task counts, and the active policy. |

### Submission headers

| Header | Required | Behavior |
| --- | --- | --- |
| `X-User` | No | Identifies the requester for affinity routing and task listing. Defaults to `default`. |
| `X-Model` | Yes | Selects the configured model for scheduling. |
| `X-Task-Type` | No | Assigns lower priority to `batch` requests in global mode. Affinity mode ignores this header. |
| `X-Request-ID` | No | Supplies a client-defined task ID. The gateway generates an ID if omitted and returns `409` for a duplicate. |
| `X-Callback-URL` | No | Specifies a webhook to call after task completion or failure. |

## Admission control

Before adding a task to a queue, the gateway checks routing eligibility, body size, task ID uniqueness, and queue capacity. A full queue produces a `503 Service Unavailable` response with a `Retry-After` header.

## Development

Run the test suite from the repository root. The second command includes coverage information.

```bash
go test ./...
go test ./... -cover
```

### Project layout

```text
cmd/server/          process entry point and HTTP route registration
config/              YAML loading and validation
internal/gateway/    HTTP handlers, scheduler loop, task manager
internal/model/      task, worker, and job data structures
internal/policy/     global greedy and affinity stealing policies
internal/logger/     structured log helpers
```

## Current limitations

| Area | Limitation |
| --- | --- |
| State and availability | Restarting the gateway discards all task records, including queued and running tasks. The service has no persistent storage, leader election, or coordination between replicas. |
| Access control | The gateway has no built-in authentication or authorization. Use an external access control layer when required. The `X-User` header is a client-supplied routing value. |
| Resource accounting | The scheduler treats each worker as a single execution slot. It does not account for GPU memory, model residency, or the cost of loading and unloading models. |
| Response handling | The gateway buffers the entire upstream response and does not propagate the upstream HTTP status code. Inspect the result body for Ollama errors. |
| Monitoring | The gateway writes structured logs in the form `event=... key=value`. It has no dedicated metrics endpoint. |

## License

Ollama Gateway is distributed under the [MIT License](LICENSE).
