# Collaborative Music Playlist Manager

A C++ application for managing music playlists with collaborative features, sorting, playback controls, and undo/redo functionality.

## 🎯 Features

1. **Add Song** - Add a new song to the playlist
2. **Remove Song** - Remove a song by title
3. **Edit Song** - Modify song details
4. **Display Playlist** - Show all songs in the playlist
5. **Shuffle Playlist** - Randomize song order
6. **Sort Playlist** - Sort by title, artist, rating, or duration
7. **Undo** - Revert last operation
8. **Redo** - Restore undone operation
9. **Save Playlist** - Save to file (data/playlist.txt)
10. **Load Playlist** - Load from file
11. **Playback Controls** - Control music playback
12. **Start Collaborative Session (Demo)** - Simulate multi-user editing
13. **Exit** - Save and quit


## 📁 Project Structure

```
Collaborative Music Playlist \
├── include/
│   ├── BinarySearchTree.h     # BST implementation
│   ├── HashTable.h            # Hash table for O(1) lookups
|   ├── BinarySearchTree.h      # BST search
│   ├── CollaborationManager.h   # Collab edit
│   ├── Graph.h                 # Genre graph
│   ├── HashTable.h            # Song lookup
│   ├── HistoryManager.h       # Undo redo
│   ├── MaxHeap.h              # Top songs
│   ├── MusicLibrary.h         # Music lib
│   ├── MusicPlayer.h          # Player core
│   ├── NetworkStub.h          # Network mock
│   ├── PlaybackController.h   # Playback ctrl
│   ├── Playlist.h             # Linked list
│   ├── QueueAndStack.h        # Queue stack
│   ├── Song.h                 # Song info
│   ├── SortingAlgorithms.h    # Sort logic
│   ├── ThreadPool.h           # Thread pool
│   ├── User.h                 # User data
│   └── Utils.h                # Utilities
│
├── src/
│   ├── BinarySearchTree.cpp
│   ├── CollaborationManager.cpp
│   ├── Graph.cpp
│   ├── HashTable.cpp
│   ├── HistoryManager.cpp
│   ├── main.cpp
│   ├── MaxHeap.cpp
│   ├── MusicLibrary.cpp
│   ├── MusicPlayer.cpp
│   ├── NetworkStub.cpp
│   ├── PlaybackController.cpp
│   ├── Playlist.cpp
│   ├── Song.cpp
│   ├── SortingAlgorithms.cpp
│   ├── ThreadPool.cpp
│   ├── User.cpp
│   └── Utils.cpp
│   
├── data/
│   ├── playlist.txt            # Saved playlists
│   └── collab_log.txt          # Collaboration logs
|
├── COMMANDS.md             # CLI commands documentation
├── DSA_TOPICS.md           # Detailed DSA topic coverage
├── README.md               # Main documentation
└── Makefile                # Build configuration file

```
## 📚 Data Structures & Algorithms

### Data Structures Implemented

| Data Structure | Implementation | Usage |
|----------------|---------------|-------|
| **Singly Linked List** | Manual (Node-based) | Playlist song storage |
| **Stack** | Custom template | Undo/redo history |
| **Queue** | Custom template | Future use (task queue) |
| **Thread Pool** | Worker threads + task queue | Concurrent operations |

### Algorithms Implemented

| Algorithm | Type | Complexity | Usage |
|-----------|------|-----------|-------|
| **Bubble Sort** | Sorting | O(n²) time, O(1) space | Sort by title/artist/rating/duration |
| **Fisher-Yates Shuffle** | Randomization | O(n) time, O(1) space | Playlist shuffle |
| **Linked List Traversal** | Linear Search | O(n) time | Find/edit/remove songs |
| **Stack Push/Pop** | LIFO Operations | O(1) time | Undo/redo operations |
| **Deep Copy** | Cloning | O(n) time, O(n) space | Playlist snapshots |

## ⏱️ Time & Space Complexity

| Operation | Time Complexity | Space Complexity | Description |
|-----------|----------------|------------------|-------------|
| Add Song | O(n) | O(1) | Traverse to tail, add node |
| Remove Song | O(n) | O(1) | Search and delete node |
| Edit Song | O(n) | O(1) | Search and modify in-place |
| Find Song | O(n) | O(1) | Linear search by title |
| Sort Playlist | O(n²) | O(1) | Bubble sort (in-place) |
| Shuffle | O(n) | O(n) | Convert to array, shuffle, rebuild |
| Undo | O(n) | O(n) | Pop stack, copy playlist |
| Redo | O(n) | O(n) | Pop stack, copy playlist |
| Save to File | O(n) | O(n) | Iterate and write to CSV |
| Load from File | O(n) | O(n) | Read CSV, build linked list |
| Display | O(n) | O(1) | Traverse and print |

**Legend**: n = number of songs in playlist

## Compilation & Run Programm

```bash
g++ -std=c++17 -Wall -Wextra -I./include src/*.cpp -o playlist_manager.exe
```

```bash
.\playlist_manager.exe
```

## Data Storage

- Playlists are saved to: `data/playlist.txt`
- Collaboration logs: `data/collab_log.txt`

## YouTube link

- [DSA_Project](https://www.youtube.com/watch?v=pXBZUtY1KjM)

## 📄 Notes

- This version has been simplified to remove threading dependencies
- Compatible with MinGW GCC 6.3.0 and newer
- No external dependencies required