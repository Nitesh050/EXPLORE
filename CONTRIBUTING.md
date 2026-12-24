# How to contribute to EXPLORE

`main` is protected. Nobody can push to it directly. Every change goes through a pull request (PR) that one teammate reviews and approves before it is merged.

## One-time setup

1. Accept the collaborator invite for `Nitesh050/EXPLORE` on GitHub.
2. Clone the repository:

   ```bash
   git clone https://github.com/Nitesh050/EXPLORE.git
   cd EXPLORE
   ```

## Workflow for every task

### 1. Start from an up-to-date `main`

```bash
git checkout main
git pull origin main
```

### 2. Create a branch for your task

Name the branch after the type of work and the WBS item it belongs to:

```bash
git checkout -b feature/4.1-user-management
```

| Prefix | Use for | Example |
|---|---|---|
| `feature/` | New module or functionality | `feature/4.6-booking-hold` |
| `fix/` | Bug fixes | `fix/4.7-duplicate-payment` |
| `docs/` | SRS, design and test documents | `docs/srs-draft` |
| `test/` | Tests only | `test/4.6-overbooking` |

### 3. Write code and commit

Make small commits with clear messages:

```bash
git add <files>
git commit -m "Add seat hold with 10-minute expiry"
```

Never commit passwords, API keys (including Razorpay keys) or `.env` files.

### 4. Push your branch

```bash
git push -u origin feature/4.1-user-management
```

### 5. Open a pull request

1. On GitHub, click **Compare & pull request** for your branch.
2. Base branch: `main`. Compare: your branch.
3. Title: what the PR does, e.g. `4.1 User Management: registration and login`.
4. Description: what changed, how you tested it, and which WBS item it covers.
5. Request a review from at least one teammate.

Tip: if your work is not finished but you want early feedback, open it as a **Draft pull request** and mark it **Ready for review** when done.

### 6. Review

- At least **1 approval** is required before merging.
- If the reviewer asks for changes, fix them on the same branch, then commit and push again. The PR updates automatically.
- When you review someone else's PR, check that the code works, is readable and matches the SRS.

### 7. Merge

Once approved:

1. Click **Squash and merge** on the PR.
2. Click **Delete branch**.
3. Update your local copy:

   ```bash
   git checkout main
   git pull origin main
   git branch -d feature/4.1-user-management
   ```

## If `main` changed while you were working

Bring the latest `main` into your branch before asking for review:

```bash
git checkout main
git pull origin main
git checkout feature/4.1-user-management
git merge main
```

Resolve any conflicts, commit, and push.

## Rules

- No direct pushes to `main`, no force-pushes, no deleting `main`.
- One task or module per branch. Keep PRs small enough to review.
- Do not approve your own work. Ask a teammate.
