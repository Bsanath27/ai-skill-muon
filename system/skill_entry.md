Input: Task or Ticket

Process:
1. Convert task → ticket (if needed)
2. Route using routing.md
3. Execute via agent
4. Evaluate output
5. Return JSON result

Output:
{ status, ticket_id, artifact, eval_score, feedback }
