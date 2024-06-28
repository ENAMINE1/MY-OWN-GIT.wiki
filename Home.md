Welcome to the MY-OWN-GIT wiki!
# MY OWN GIT - Containerized Environment Setup 🚀

Welcome to the **MY OWN GIT** project! This project mimics some features of Git to help you understand how this marvelous technology works behind the scenes.

If you're intrigued by the inner workings of Git, this repo is for you. We hope you learn something new! ✨

The tool includes several commands such as `init`, `add`, `commit`, and `clone`.

Here is an in-depth guide on the internals of the `.git` folder: [What is in that .git directory? 🤯](https://link.to/guide). It's recommended to go through this blog to understand the internal workings of the `.git` folder.

Folder structure till now.
```
.
├── CMakeCache.txt
├── cmake_install.cmake
├── CMakeLists.txt
├── Dockerfile
├── git_clone_completion.sh
├── LICENSE.md
├── Makefile
├── readme.md
├── src
│   ├── CPP
│   │   ├── cat_file.cpp
│   │   ├── commit_tree.cpp
│   │   ├── git_add.cpp
│   │   ├── git_init.cpp
│   │   ├── hash_object.cpp
│   │   ├── ls_tree.cpp
│   │   ├── main.cpp
│   │   ├── utils.cpp
│   │   └── write_tree.cpp
│   └── Headers
│       ├── cat_file.h
│       ├── commit_tree.h
│       ├── git_add.h
│       ├── git_init.h
│       ├── hash_object.h
│       ├── ls_tree.h
│       └── write_tree.h
│       ├── utils.h
│
└── Welcome.txt
```

# Completed Features ✅

The following features have been successfully implemented in the MY OWN GIT project:

1. **ls-tree**: List the contents of a tree object.
2. **cat-file**: Provide content or type and size information for repository objects.
3. **init**: Initialize a new repository.
4. **hash-object**: Compute the object ID and optionally create a blob from a file.
5. **write-tree**: Write the current index to the repository.
6. **commit-tree**: Create a new commit object.

These features form the core functionalities of our git_2.0 tool. We appreciate any feedback or suggestions for improvement. Thank you for your contributions!