# hanger 
Hangar — deploy your apps, own your stack.
idea 

frontend:   tanstack router + tanstack query  ✓
api:        hono on bun                       ✓ (drop convex, this covers it)
auth:       betterauth                        ✓
db:         postgres + drizzle                (add drizzle, fits this stack perfectly)
realtime:   SSE or websockets via hono        (log streaming, live status — no extra dep)