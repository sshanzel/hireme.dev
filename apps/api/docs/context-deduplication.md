# Context Deduplication for Bio Chat

Example implementation for tracking and excluding previously used stories/contexts in the bio chat to improve response variety.

## Option 1: Track Used Contexts

### 1. Update the search function to accept exclusions

```typescript
// search.ts
export async function searchProfile(
  query: string,
  userId: string,
  limit = 10,
  excludeStoryIds: string[] = [],
): Promise<ProfileSearchResult[]> {
  const queryVector = await fetchEmbedding(query);

  const excludeClause = excludeStoryIds.length > 0
    ? sql`AND si.story_id NOT IN (${sql.join(excludeStoryIds.map(id => sql`${id}`), sql`, `)})`
    : sql``;

  const results = await db.execute(sql`
    (SELECT
      'story' as type,
      si.id,
      si.story_id as "sourceId",
      si.chunk,
      si.metadata,
      1 - (si.vector <=> ${JSON.stringify(queryVector)}::vector) as similarity
    FROM story_index si
    INNER JOIN story s ON s.id = si.story_id
    WHERE s.user_id = ${userId} ${excludeClause})
    UNION ALL
    (SELECT
      'experience' as type,
      ei.id,
      ei.experience_id as "sourceId",
      ei.chunk,
      ei.metadata,
      1 - (ei.vector <=> ${JSON.stringify(queryVector)}::vector) as similarity
    FROM experience_index ei
    INNER JOIN experience e ON e.id = ei.experience_id
    WHERE e.user_id = ${userId})
    ORDER BY similarity DESC
    LIMIT ${limit}
  `);

  return results.rows as unknown as ProfileSearchResult[];
}
```

### 2. Track used story IDs in the chat session

```typescript
// bioChat.ts or wherever the chat session is managed
interface BioChatSession {
  userId: string;
  userName: string;
  events: ChatMessage[];
  usedStoryIds: Set<string>; // Track used stories
}

// After generating a response, extract and track which stories were used
function extractUsedStoryIds(context: ProfileSearchResult[]): string[] {
  return context
    .filter(c => c.type === 'story')
    .map(c => c.sourceId);
}

// In the chat handler
async function handleChat(session: BioChatSession, userMessage: string) {
  const relevantContext = await searchProfile(
    enrichedQuery,
    session.userId,
    10,
    Array.from(session.usedStoryIds), // Exclude previously used
  );

  // Generate response...

  // Track the stories used in this response
  const newStoryIds = extractUsedStoryIds(relevantContext);
  newStoryIds.forEach(id => session.usedStoryIds.add(id));
}
```

### 3. Alternative: Deprioritize instead of exclude

If you don't want to fully exclude, you can boost unused stories:

```typescript
// Fetch more results, then reorder
const allResults = await searchProfile(enrichedQuery, userId, 20);

// Sort: unused stories first, then by similarity
const reordered = allResults.sort((a, b) => {
  const aUsed = usedStoryIds.has(a.sourceId) ? 1 : 0;
  const bUsed = usedStoryIds.has(b.sourceId) ? 1 : 0;
  if (aUsed !== bUsed) return aUsed - bUsed; // Unused first
  return b.similarity - a.similarity; // Then by similarity
});

const relevantContext = reordered.slice(0, 10);
```

## Trade-offs

| Approach | Pros | Cons |
|----------|------|------|
| Exclude used stories | Forces variety | May miss highly relevant context |
| Deprioritize used | Balances variety + relevance | More complex |
| Prompt instruction only | Simple, no code changes | LLM may still repeat |

## When to Reset

Consider resetting `usedStoryIds` when:
- Conversation exceeds N messages (e.g., 10)
- User asks about a completely different topic
- Session expires/restarts
