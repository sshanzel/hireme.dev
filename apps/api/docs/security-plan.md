# Security Hardening Plan

## Executive Summary

The application has solid foundational security (JWT, bcrypt, parameterized queries) but critical gaps in rate limiting and cost control make it vulnerable to abuse attacks. The biggest risk is **unbounded API costs** from public and authenticated endpoints without rate limits.

---

## Vulnerability Assessment

### Critical Vulnerabilities

| # | Vulnerability | Risk | Impact |
|---|---------------|------|--------|
| 1 | **Unlimited Public Bio Chat** | Critical | Attacker can run up $1000s in OpenAI costs without auth |
| 2 | **No Rate Limiting on Chat** | Critical | DOS via message spam, unbounded API costs |
| 3 | **No Rate Limiting on Auth** | High | Brute force attacks, email enumeration |
| 4 | **CV Upload Spam** | High | Parser API costs, storage exhaustion |
| 5 | **Email Enumeration** | Medium | Privacy leak via signup response codes |

### Current State (Updated)

| Endpoint | Auth Required | Rate Limited | Cost Risk |
|----------|---------------|--------------|-----------|
| `POST /auth/login` | No | ✅ 5/min | Low |
| `POST /auth/signup` | No | ✅ 5/min | Low |
| `POST /cv/upload` | Yes | ✅ 3/hour | Mitigated |
| `WS /ws/story-event` | Yes | Global only | Medium (OpenAI) |
| `WS /ws/coach` | Yes | Global only | Medium (OpenAI) |
| `WS /ws/bio/:id` | **No** | ✅ 5/min per IP | Mitigated |
| `GET /profile/public/:id` | No | ✅ Global 100/min | Low |

---

## Implementation Plan

### Phase 1: Global Rate Limiting (Critical)

**Install @fastify/rate-limit and configure:**

```typescript
// Default limits
- Global: 100 requests/minute per IP
- Auth endpoints: 5 requests/minute per IP
- File upload: 3 requests/hour per user
- WebSocket messages: 20/minute per user (authenticated), 5/minute (public)
```

**Files to modify:**
- `src/server.ts` - Add rate limit plugin
- `src/routes/auth/index.ts` - Stricter limits on login/signup
- `src/routes/cv/index.ts` - Limit uploads per user
- `src/routes/ws/*.ts` - Message rate limiting

### Phase 2: WebSocket Rate Limiting

**Implement per-user rate limiting for chat:**
- Story chat: 20 messages/minute
- Coach chat: 20 messages/minute
- Bio chat: 5 messages/minute per IP (not per connection)

**Use Redis or in-memory store with IP tracking, not just connection-based.**

### Phase 3: Anti-Enumeration

**Normalize auth error responses:**
- Don't reveal if email exists vs restricted
- Add small random delay to auth responses
- Return generic "Invalid credentials" for all login failures

### Phase 4: Cost Controls

**Add per-user quotas:**
- Daily OpenAI token limit per user
- CV uploads: 5/day
- Story/coaching sessions: 10/day

---

## Implementation Checklist

- [x] Install `@fastify/rate-limit`
- [x] Add global rate limiting middleware (100 req/min per IP)
- [x] Add stricter limits on auth endpoints (5 req/min)
- [x] Add per-user limits on CV upload (3/hour)
- [x] Implement IP-based rate limiting for public bio chat (5/min per IP, shared store)
- [x] Normalize error responses on auth endpoints (prevents email enumeration)
- [ ] Add request logging for security monitoring
- [x] Validate environment variables at startup

---

## Files Created/Modified

1. `src/server.ts` - ✅ Rate limit plugin registration, env var validation
2. `src/routes/auth/index.ts` - ✅ Stricter rate limits, normalized error responses
3. `src/routes/cv/index.ts` - ✅ Upload rate limiting (3/hour)
4. `src/services/bio/bioChat.ts` - ✅ IP-based rate limiting integration
5. `src/utils/ws-rate-limit.ts` - ✅ Created: Shared IP-based rate limit store for WebSockets

---

## Post-Implementation Verification

1. Test rate limits with rapid requests
2. Verify auth endpoints return consistent errors
3. Monitor OpenAI API usage
4. Test WebSocket rate limiting with multiple connections
5. Verify CV upload limits work
