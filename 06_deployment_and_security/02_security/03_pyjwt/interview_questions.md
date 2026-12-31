1. What does `jwt.encode` need to create a signed token?
2. Which arguments would you supply to `jwt.decode` to validate issuer and audience?
3. How would you represent an expiration time using timezone-aware Python datetimes?
4. What is the difference between requiring a claim and validating it when present?
5. How would you require a nonempty subject and organization identifier?
6. How would you configure acceptable algorithms in a shared verifier?
7. How should a FastAPI dependency handle an expired signature?
8. How would you distinguish a malformed token from a valid token lacking permissions?
9. How would you map validated claims to a typed user context?
10. What would you log when token validation fails?
11. How would you test expiration behavior without waiting for a real token to expire?
12. How would you confirm that two services agree on the token claims they require?
