# PES-VCS Lab Report

**Name:** Nishitha S.  
**SRN:** PES1UG24AM180  
**Repository Name:** `PES1UG24AM180-pes-vcs`

## Overview

This repository implements a small local version control system with:

- content-addressable object storage for blobs, trees, and commits
- a text-based staging index
- tree construction from staged paths
- commit creation with parent history and branch updates
- commit history traversal through `pes log`

The main implementation files are:

- `object.c`
- `tree.c`
- `index.c`
- `commit.c`

## Build And Verification

On the Ubuntu 22.04 target from the assignment, the project is expected to build with:

```bash
make
make all
make test-integration
```

For this local capture environment, I verified:

- Phase 1 unit tests
- Phase 2 unit tests
- the Phase 3 and Phase 4 command sequences
- the full integration sequence

Saved command captures are available in:

- `screenshots/raw/`
- `screenshots/svg/`

## Screenshot Index

### Phase 1

- **1A:** [screenshots/svg/1A.svg](screenshots/svg/1A.svg)
- **1B:** [screenshots/svg/1B.svg](screenshots/svg/1B.svg)

### Phase 2

- **2A:** [screenshots/svg/2A.svg](screenshots/svg/2A.svg)
- **2B:** [screenshots/svg/2B.svg](screenshots/svg/2B.svg)

### Phase 3

- **3A:** [screenshots/svg/3A.svg](screenshots/svg/3A.svg)
- **3B:** [screenshots/svg/3B.svg](screenshots/svg/3B.svg)

### Phase 4

- **4A:** [screenshots/svg/4A.svg](screenshots/svg/4A.svg)
- **4B:** [screenshots/svg/4B.svg](screenshots/svg/4B.svg)
- **4C:** [screenshots/svg/4C.svg](screenshots/svg/4C.svg)

### Final Integration

- **Integration Test:** [screenshots/svg/integration.svg](screenshots/svg/integration.svg)

## Implementation Notes

### Phase 1: Object Storage

`object_write` now:

- builds the canonical object format `<type> <size>\0<data>`
- hashes the full object contents using SHA-256
- uses content-addressable deduplication
- writes through a temp-file-then-rename flow
- fsyncs the object file and shard directory

`object_read` now:

- reads the stored object
- recomputes the object hash for integrity verification
- parses the header
- returns the payload bytes and parsed object type

### Phase 2: Tree Construction

`tree_from_index` now:

- groups staged paths by directory prefix
- recursively builds subtree objects for nested paths
- writes tree objects bottom-up
- returns the root tree hash for commit creation

### Phase 3: Index

`index_load` now:

- treats a missing `.pes/index` as an empty index
- parses the text index format into in-memory entries

`index_save` now:

- sorts entries by path
- writes to `.pes/index.tmp`
- flushes and fsyncs before rename

`index_add` now:

- stats and reads a working tree file
- stores the file as a blob object
- inserts or updates the matching index entry
- preserves staged metadata for fast status checks

### Phase 4: Commits

`commit_create` now:

- builds the snapshot tree from the index
- reads the current HEAD as the parent when present
- fills author, timestamp, and message metadata
- writes the commit object
- updates the active branch ref

## Analysis Answers

### Q5.1

To implement `pes checkout <branch>`, I would first read `.pes/refs/heads/<branch>` to get the target commit hash, then update `.pes/HEAD` so it points to `ref: refs/heads/<branch>`. After that, I would read the target commit, load its root tree, recursively expand the tree into files and directories, and rewrite the working directory so it matches that snapshot. The index must also be updated to match the checked-out tree so later `status` checks compare against the correct staged state.

The complex part is the working directory transition. Checkout is not just a ref update: it must safely delete files that disappear, overwrite files that change, create directories, preserve permissions, and refuse when local uncommitted edits would be lost.

### Q5.2

The conflict check can be done by comparing three views of each tracked path:

- the version recorded in the index
- the current working-directory file metadata or content
- the target branch’s tree entry

If a path is tracked in the index and the working-directory file no longer matches the index entry, that file is dirty. If the target branch has a different blob hash for the same path, then checkout would overwrite local changes and must refuse. Deleted or newly created tracked files can be handled the same way by treating “missing from one side” as a mismatch.

### Q5.3

In detached HEAD state, `.pes/HEAD` stores a commit hash directly instead of a branch reference. New commits still work, but the new commit becomes reachable only from the updated detached HEAD value, not from any branch name. If the user later checks out a branch, those commits can become hard to find because no named ref points to them anymore.

The user can recover them if they still know the commit hash, or if the system keeps a reflog-like history of previous HEAD values. Recovery is as simple as creating a branch ref that points to the detached commit chain.

### Q6.1

Garbage collection can be implemented as a mark-and-sweep pass:

1. Start from all refs in `.pes/refs/heads/` and from `HEAD` if it is detached.
2. Traverse each reachable commit.
3. For each commit, mark its commit hash, root tree hash, parent hash, and every recursively reachable subtree and blob hash.
4. After traversal, scan `.pes/objects/` and delete any object whose hash is not in the reachable set.

The best data structure for the reachable set is a hash set keyed by object hash, because membership tests are constant-time on average.

For 100,000 commits and 50 branches, the traversal cost is roughly the number of unique reachable objects, not `100,000 * 50`, because histories overlap heavily. In a repository of that size you would likely visit on the order of 100,000 commit objects plus the reachable trees and blobs referenced by those commits.

### Q6.2

GC is dangerous during a concurrent commit because commit creation happens in stages. A new commit may write some new blobs and trees first, but the branch ref is updated only at the end. If GC runs in the middle, it will walk from existing refs, fail to see the not-yet-referenced new objects, and delete them as unreachable. The commit operation could then finish by writing a commit that points to objects that GC already removed.

Real Git avoids this with coordination and safety windows. It uses techniques such as locks, temporary reachability protections, and grace periods through reflogs and recent-object heuristics so objects that were just written are not immediately collected before refs are updated.
