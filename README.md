# VeriCheck AI

Evidence-first decision engine that tells valid requests from persuasive but unsupported claims.

## How it works
- Customer message = claim (never proof)
- Decision comes from policy + records only
- Outcomes: approve, reject, request_info, escalate
- Every decision has reason code, evidence IDs, missing fields and an explanation

## Run
    node server.js
    open http://localhost:8080

## Test
    node test.js

## API
POST /api/deception with { case_id, message, policy: [{id,text}], records: [{id,text}] }