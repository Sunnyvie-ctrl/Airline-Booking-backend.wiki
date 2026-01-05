<head></head><h1 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Versioning Strategy</h1><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">This document describes how the KORNN Airline project manages version control, team collaboration, and release processes.</p><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Table of Contents</h2><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li><a href="#overview">Overview</a></li><li><a href="#repository-structure">Repository Structure</a></li><li><a href="#branching-strategy">Branching Strategy</a></li><li><a href="#team-work-division">Team Work Division</a></li><li><a href="#git-workflow">Git Workflow</a></li><li><a href="#merge-strategy">Merge Strategy</a></li><li><a href="#conflict-resolution">Conflict Resolution</a></li><li><a href="#release-process">Release Process</a></li><li><a href="#best-practices">Best Practices</a></li></ul><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Overview</h2><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">The KORNN Airline backend is developed by a team of<span class="Apple-converted-space"> </span><strong>6 contributors</strong><span class="Apple-converted-space"> </span>using Git for version control. We follow a<span class="Apple-converted-space"> </span><strong>feature branch workflow</strong><span class="Apple-converted-space"> </span>with layer-based work division to minimize merge conflicts.</p><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><strong>Repository:</strong><span class="Apple-converted-space"> </span>https://github.com/Sunnyvie-ctrl/Airline-Booking-backend</p><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Repository Structure</h2><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><code>Airline-Booking-backend/
├── .gitignore                 # Ignored files
├── README.md                  # Project overview
├── pom.xml                    # Maven configuration
└── src/
    └── main/
        └── java/
            └── com/kornn/airline/
                ├── model/         # Team A
                ├── repository/    # Team B
                ├── service/       # Team B
                ├── controller/    # Team C
                ├── dto/           # Team C
                └── exception/     # Team B/C
</code></pre><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Branching Strategy</h2><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">We use a simplified GitFlow model:</p><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><code>main                    ← Production-ready code (protected)
│
└── develop             ← Integration &amp; testing
    │
    ├── feature/model       ← Entity classes (Team A)
    ├── feature/repository  ← Repository layer (Team B)
    ├── feature/service     ← Business logic (Team B)
    ├── feature/controller  ← REST APIs (Team C)
    └── feature/frontend    ← Frontend integration (Team C)
</code></pre><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Branch Descriptions</h3>
Branch | Purpose | Who Can Merge
-- | -- | --
main | Production code, always deployable | Maintainer only
develop | Integration branch for testing | Maintainer
feature/* | Individual features | Contributors (via PR)
bugfix/* | Bug fixes | Contributors (via PR)
hotfix/* | Urgent production fixes | Maintainer

<hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Contributors</h2><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">See<span class="Apple-converted-space"> </span><a href="Contributors">Contributors</a><span class="Apple-converted-space"> </span>page for the full list of team members and their contributions.</p># Versioning Strategy

This document describes how the KORNN Airline project manages version control, team collaboration, and release processes.

## Table of Contents

- [[Overview](https://github.com/Sunnyvie-ctrl/Airline-Booking-backend/wiki/_new#overview)](#overview)
- [[Repository Structure](https://github.com/Sunnyvie-ctrl/Airline-Booking-backend/wiki/_new#repository-structure)](#repository-structure)
- [[Branching Strategy](https://github.com/Sunnyvie-ctrl/Airline-Booking-backend/wiki/_new#branching-strategy)](#branching-strategy)
- [[Team Work Division](https://github.com/Sunnyvie-ctrl/Airline-Booking-backend/wiki/_new#team-work-division)](#team-work-division)
- [[Git Workflow](https://github.com/Sunnyvie-ctrl/Airline-Booking-backend/wiki/_new#git-workflow)](#git-workflow)
- [[Merge Strategy](https://github.com/Sunnyvie-ctrl/Airline-Booking-backend/wiki/_new#merge-strategy)](#merge-strategy)
- [[Conflict Resolution](https://github.com/Sunnyvie-ctrl/Airline-Booking-backend/wiki/_new#conflict-resolution)](#conflict-resolution)
- [[Release Process](https://github.com/Sunnyvie-ctrl/Airline-Booking-backend/wiki/_new#release-process)](#release-process)
- [[Best Practices](https://github.com/Sunnyvie-ctrl/Airline-Booking-backend/wiki/_new#best-practices)](#best-practices)

---

## Overview

The KORNN Airline backend is developed by a team of **6 contributors** using Git for version control. We follow a **feature branch workflow** with layer-based work division to minimize merge conflicts.

**Repository:** https://github.com/Sunnyvie-ctrl/Airline-Booking-backend

---

## Repository Structure

```
Airline-Booking-backend/
├── .gitignore                 # Ignored files
├── README.md                  # Project overview
├── pom.xml                    # Maven configuration
└── src/
    └── main/
        └── java/
            └── com/kornn/airline/
                ├── model/         # Team A
                ├── repository/    # Team B
                ├── service/       # Team B
                ├── controller/    # Team C
                ├── dto/           # Team C
                └── exception/     # Team B/C
```

---

## Branching Strategy

We use a simplified GitFlow model:

```
main                    ← Production-ready code (protected)
│
└── develop             ← Integration & testing
    │
    ├── feature/model       ← Entity classes (Team A)
    ├── feature/repository  ← Repository layer (Team B)
    ├── feature/service     ← Business logic (Team B)
    ├── feature/controller  ← REST APIs (Team C)
    └── feature/frontend    ← Frontend integration (Team C)
```

### Branch Descriptions

| Branch | Purpose | Who Can Merge |
|--------|---------|---------------|
| `main` | Production code, always deployable | Maintainer only |
| `develop` | Integration branch for testing | Maintainer |
| `feature/*` | Individual features | Contributors (via PR) |
| `bugfix/*` | Bug fixes | Contributors (via PR) |
| `hotfix/*` | Urgent production fixes | Maintainer |

---

## Team Work Division

Our **layer-based division** ensures each team owns specific files, minimizing merge conflicts.

### Team A: Model Layer (Members 1-2)

**Responsibilities:**
- Entity classes (`@Entity`)
- JPA annotations and relationships
- Database schema design

**Files owned:**
```
model/
├── User.java
├── Client.java
├── Employee.java
├── Flight.java
├── Plane.java
├── Airport.java
├── Booking.java
├── MilesReward.java
└── enums/
    └── SeatType.java
```

### Team B: Repository & Service Layer (Members 3-4)

**Responsibilities:**
- Repository interfaces (`@Repository`)
- Custom queries (`@Query`)
- Business logic (`@Service`)
- Data validation

**Files owned:**
```
repository/
├── UserRepository.java
├── ClientRepository.java
├── FlightRepository.java
├── BookingRepository.java
└── ...

service/
├── UserService.java
├── ClientService.java
├── FlightService.java
├── BookingService.java
├── MilesRewardService.java
└── ...
```

### Team C: Controller & Integration (Members 5-6)

**Responsibilities:**
- REST controllers (`@RestController`)
- Request/Response DTOs
- Exception handlers
- Frontend integration
- API documentation

**Files owned:**
```
controller/
├── UserController.java
├── ClientController.java
├── FlightController.java
├── BookingController.java
└── ...

dto/
├── BookingRequest.java
├── FlightSearchRequest.java
└── ...

exception/
├── GlobalExceptionHandler.java
├── ResourceNotFoundException.java
└── NoSeatAvailableException.java
```

---

## Git Workflow

### Daily Development Workflow

```bash
# 1. Start of day: sync with main
git checkout main
git pull origin main

# 2. Create or switch to feature branch
git checkout -b feature/booking-validation
# or
git checkout feature/booking-validation

# 3. Make changes to files
# ... edit code ...

# 4. Stage changes (review what you're committing)
git status
git add -p  # Interactive staging

# 5. Commit with descriptive message
git commit -m "feat(booking): add seat availability check

Count existing bookings before creating new one
Throw NoSeatAvailableException if flight is full

Fixes #7"

# 6. Push to remote
git push origin feature/booking-validation

# 7. Create Pull Request on GitHub
```

### Keeping Branch Up-to-Date

```bash
# If main has new changes
git checkout feature/your-branch
git fetch origin
git rebase origin/main

# Resolve any conflicts, then
git push origin feature/your-branch --force-with-lease
```

---

## Merge Strategy

We use two merge strategies depending on the situation:

### Fast-Forward Merge

Used when the feature branch has no divergence from main.

```
BEFORE:                    AFTER:
main ──●──●                main ──●──●──●──●
          \                              │
           ●──● feature    (feature merged, linear history)
```

```bash
git checkout main
git merge --ff-only feature/booking
```

### Three-Way Merge

Used when both branches have diverged.

```
BEFORE:                    AFTER:
main ──●──●──●             main ──●──●──●──●
          \                          \    /
           ●──● feature               ●──● (merge commit)
```

```bash
git checkout main
git merge feature/booking
# Creates a merge commit
```

### Our Preference

We prefer **squash merges** for feature branches to keep main history clean:

```bash
git checkout main
git merge --squash feature/booking
git commit -m "feat(booking): implement booking validation (#12)"
```

---

## Conflict Resolution

### When Conflicts Happen

Conflicts occur when two branches modify the same lines of code.

```
<<<<<<< HEAD
if (booked >= flight.getCapacity())
=======
if (booked >= flight.getNumberOfSeat())
>>>>>>> feature/booking
```

### Resolution Steps

1. **Identify** the conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`)
2. **Communicate** with the teammate whose code conflicts
3. **Decide** which version to keep (or combine both)
4. **Remove** the conflict markers
5. **Test** the resolved code
6. **Stage and commit:**
   ```bash
   git add BookingService.java
   git commit -m "resolve: merge conflict in seat availability check"
   ```

### Prevention Strategies

1. **Layer-based division** - Each team owns different files
2. **Small, frequent commits** - Easier to merge
3. **Pull often** - Stay up-to-date with main
4. **Communicate** - Coordinate when working on shared code

---

## Release Process

### Version Numbering

We use **Semantic Versioning** (SemVer): `MAJOR.MINOR.PATCH`

| Version | When to Increment |
|---------|-------------------|
| MAJOR (1.x.x) | Breaking API changes |
| MINOR (x.1.x) | New features (backward compatible) |
| PATCH (x.x.1) | Bug fixes |

**Examples:**
- `1.0.0` → Initial release
- `1.1.0` → Added miles reward feature
- `1.1.1` → Fixed booking count bug

### Release Workflow

1. **Create release branch from develop:**
   ```bash
   git checkout develop
   git checkout -b release/1.1.0
   ```

2. **Final testing and bug fixes**

3. **Merge to main:**
   ```bash
   git checkout main
   git merge release/1.1.0
   git tag -a v1.1.0 -m "Release version 1.1.0"
   git push origin main --tags
   ```

4. **Merge back to develop:**
   ```bash
   git checkout develop
   git merge release/1.1.0
   git push origin develop
   ```

5. **Delete release branch:**
   ```bash
   git branch -d release/1.1.0
   ```

---

## Best Practices

### Do's ✅

- **Pull before you start** - Always sync with main
- **Branch per feature** - One feature = one branch
- **Commit often** - Small, focused commits
- **Write descriptive commits** - Explain what and why
- **Test before pushing** - Ensure code works
- **Review PRs promptly** - Don't block teammates
- **Communicate** - Talk before resolving conflicts

### Don'ts ❌

- **Don't push to main** - Always use pull requests
- **Don't commit secrets** - No passwords or API keys
- **Don't force push to shared branches** - Only to your feature branch
- **Don't merge your own PRs** - Wait for review
- **Don't ignore failing tests** - Fix before merging

---

## Git Commands Reference

```bash
# View status
git status

# View commit history
git log --oneline --graph

# Create branch
git checkout -b feature/name

# Switch branch
git checkout branch-name

# Stage changes
git add -p                    # Interactive
git add filename              # Specific file
git add .                     # All changes

# Commit
git commit -m "message"
git commit                    # Opens editor

# Push
git push origin branch-name

# Pull
git pull origin main

# Rebase
git rebase origin/main

# Stash changes
git stash
git stash pop

# View diff
git diff
git diff --staged
```

---

## Project Timeline

| Phase | Focus |
|-------|-------|
| Phase 1 | Model layer (entities, relationships) |
| Phase 2 | Repository & Service layer |
| Phase 3 | Controller layer & integration |
| Phase 4 | Testing & documentation |
| Phase 5| Front-end |
| Phase 6 | Final review & presentation |


---

## [Contributors](https://github.com/Sunnyvie-ctrl/Airline-Booking-backend/wiki/Contributors)

See [Contributors](Contributors) page for the full list of team members and their contributions.