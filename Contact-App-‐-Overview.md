This project is a simple contact management application that stores names and phone numbers and supports fast searching, it uses a trie for prefix searching and a hash map for instant lookup by phone number. The project was built in python.

Main features:
- Add a contact
- Search by phone number
- Search by exact name
- Search by prefix
- Duplicate phone number detection
- All data stored using Trie(prefix search) and Hash map (O(1) phone lookup)

Why did I choose these data structures
Trie - fast prefix searching
Hash map - instant lookup by phone number
I think it fits the scenario of a modern contact app needing speed

Overview of the code
contact.py - defines contact object
trie.py - handles prefix insertion + searching
index.py - main contact index manager
tests.py - 



