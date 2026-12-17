# Cyrenium Live

### Video meetings are the easy part. Building everything around them isn't.

**A production-deployed, self-hosted meeting platform built for a paid client — from scheduling and identity to real-time media, moderation, recordings, and attendance.**

[**Live platform**](https://meet.cyrenium.com) · **React + TypeScript** · **LiveKit** · **Docker / AWS EC2**

![Cyrenium Live dashboard displayed inside a laptop](screenshots/thumbnail-cyrenium-desk.jpg)

Most meeting demos stop when two people can see each other. **Cyrenium Live handles the full meeting lifecycle:** who can create a room, who can enter it, what hosts can control, what happens when someone disconnects, and what remains after the call ends.

## The experience

| Before | During | After |
| :--- | :--- | :--- |
| Instant and recurring meetings | Camera, microphone, chat and screen share | Private cloud recordings |
| Time-zone-aware scheduling and exceptions | Host moderation and participant controls | Signed playback links |
| Console-managed user accounts and guest invitations | Rejoin without ending the meeting | Attendance and connection-quality history |

### 01 / Schedule without fighting time zones

Recurring meetings retain their intended **local time across daylight-saving changes**. Hosts can reschedule or cancel an individual occurrence without rewriting the entire series.

![Meeting scheduling interface](screenshots/cyrenium-live-schedule.jpg)

### 02 / A meeting room built for actual use

LiveKit powers real-time audio/video, screen sharing and chat. Hosts can mute, microphone-lock or remove participants. **Leave** and **End for everyone** are deliberately separate actions; reconnection doesn't silently destroy a session.

![Live meeting with multiple participants](screenshots/cyrenium-live-in-call.jpg)

![Host moderation controls](screenshots/cyrenium-live-moderation.jpg)

[Recording controls](screenshots/cyrenium-live-host-controls.jpg) · [Chat](screenshots/cyrenium-live-call-chat.jpg) · [Meeting details](screenshots/cyrenium-live-call-details.jpg)

### 03 / The call ends. The data doesn't disappear.

Recordings are produced through **LiveKit Egress**, stored in **private S3-compatible object storage**, and played through short-lived signed URLs. Attendance consolidates reconnects and reports time present, participant role, attendance percentage and connection quality.

![Recording library](screenshots/cyrenium-live-recordings.jpg)

![Attendance report](screenshots/cyrenium-live-attendance.jpg)

## Under the hood

```text
React / TypeScript / Vite
          │
     nginx + API/BFF
          │
     Express / TypeScript ───── MongoDB + Redis
          │
   LiveKit + coturn/TURN ───── LiveKit Egress ───── Private S3
```

**Identity and access.** A privileged Console account manages user accounts; individual users can schedule and host their own meetings. Guests join by invitation without permanent accounts. Passwords use salted scrypt hashes, browser sessions use secure HttpOnly cookies, and ownership checks run server-side.

**Scheduling that respects reality.** IANA time zones, recurring occurrences and per-occurrence exceptions avoid the usual “weekly meeting moved by an hour” problem.

**Media that survives real networks.** Short-lived join credentials, TURN connectivity, explicit room lifecycle states and reconnect-aware attendance separate meeting continuity from a single WebSocket connection.

**Integration-ready boundaries.** A documented API, integration SDK and signed webhook delivery support connection to a larger product without making the video service depend on it.

**Operations, not just localhost.** Deployed with Docker Compose on AWS EC2, with nginx, MongoDB, Redis, LiveKit, coturn and Egress. Real end-to-end checks covered guest access, media connectivity, recording completion, private object storage and signed playback.

## A production lesson I won't forget

A severe slowdown wasn't caused by the meeting app itself: published UDP port ranges had spawned **298 Docker userland-proxy processes**, consuming roughly **1.5 GiB of combined RSS** on a small EC2 instance. Disabling the unnecessary proxy, bounding logs, and correcting restart behavior recovered the host **without removing features or migrating servers**.

The optimized deployment was measured at approximately **738 MiB RAM used while idle**, with recording successfully completing and resources returning toward baseline afterward. The frontend was also code-split, reducing initial JavaScript from **~837 KB to ~241 KB** before compression.

## Built and delivered

**My role:** Full-stack engineering, real-time media integration, deployment, debugging and production optimization for a paid client engagement.

**Delivered:** Web application, Console/User account flows, guest access, meeting and scheduling APIs, integration SDK, recording pipeline, attendance, deployment tooling and documentation.

> **Portfolio note:** Screenshots show the actual application with staged participants/sample records. This repository is a public case study; it is not a dump of private client infrastructure or credentials.
