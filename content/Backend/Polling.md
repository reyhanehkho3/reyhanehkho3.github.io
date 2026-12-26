---
title: Polling
publish: true
date created: 2026-12-26
flashcards:
  q-7i6g: { nid: 1798292543491, hash: u92nbizm, sync: r6kauyre }
  q-sgxd: { nid: 1798292543555, hash: bwh8v46r, sync: usxx6nd4 }
  q-sc9u: { nid: 1798292543630, hash: sp8d47we, sync: gsymuteq }
---
## Polling #card

**Polling** is a technique where the frontend repeatedly asks the backend whether something has happened or whether a task has finished.

For example, when the backend is processing a video (which might take several minutes), instead of keeping the user waiting, the frontend can periodically check the processing status.
^q-7i6g

## How Polling Works #card

Imagine a user uploads a video.

1. Frontend uploads the video.
2. Backend accepts the video and starts processing it.
3. Backend returns a `jobId` to the frontend.
4. Frontend periodically sends requests asking for the job status.
5. Backend responds with the current status.
6. Once processing finishes, the frontend displays the result.

> [!example] Polling Flow
> ```text
> Frontend: Upload video (POST /api/videos)
> Backend:  Accepts video, starts processing, returns jobId: 123
>
> Frontend starts polling (e.g., every 3 seconds):
>   GET /api/jobs/123  →  processing
>   GET /api/jobs/123  →  completed
>
> Frontend displays the processed video
> ```
^q-sgxd

## Polling Code Example

A simplified JavaScript example:

```javascript
async function checkVideoStatus(jobId) {
  const response = await fetch(`/api/jobs/${jobId}`);

  const job = await response.json();

  if (job.status === "completed") {
    console.log("Video processing completed!");
    return;
  }

  if (job.status === "failed") {
    console.log("Video processing failed!");
    return;
  }

  // Check again after 3 seconds
  setTimeout(() => {
    checkVideoStatus(jobId);
  }, 3000);
}
```

The frontend keeps checking until the job is completed or fails.

Example backend responses:

**While processing:**

```json
{
  "jobId": "123",
  "status": "processing"
}
```

**After processing:**

```json
{
  "jobId": "123",
  "status": "completed",
  "videoUrl": "/videos/result.mp4"
}
```

## Polling vs. WebSocket vs. SSE #card

These are different ways for the frontend and backend to communicate.

| Technique | How it works |
| --- | --- |
| Polling | Frontend repeatedly asks the backend for updates. |
| WebSocket | Creates a persistent, two-way communication connection. |
| SSE | Backend sends updates to the frontend over a persistent connection. |
| Email | Backend sends an email when processing finishes. |

**The key difference:**

- Polling: "Are you finished? Are you finished? Are you finished?"
- WebSocket/SSE: "Tell me when you're finished."

Polling is simple to implement, but it can generate unnecessary HTTP requests when nothing has changed.

**Remember:** Polling doesn't mean the backend is continuously sending updates. It means the frontend periodically requests updates from the backend.

---
[[Backend]]
[[Frontend]]
[[HTTP]]
[[WebSocket]]
[[HTTP-SSE]]
[[JavaScript]]
^q-sc9u
