## Milestone 1:
Gave you Git, GitHub and a tiny API with a /health endpoint. Every later automation fires off a Git event like a push or a pull request. Kubernetes will also call /health to ask your app whether it's alive. 

## Milestone 2:
Put the app in a Docker image and ran it with Postgres through Compose. An image is the app plus everything it needs, frozen. Kubernetes can't run source code, only images. You also kept the database password out of Git with ".env", which is the security habit that matters most. 

## Milestone 3:
Made GitHub do the checking. Every PR formats, builds, tests against a real Postgres and builds the image. Merging to main pushes a tagged image to GHCR, and the ruleset blocks anything that skipped the gate. That removes "I forgot to run the tests" and "which version is live?". The sha- tag answers the second question permanently. The solution-file bug you caught is the real lesson: a green check you've never seen go red proves nothing.