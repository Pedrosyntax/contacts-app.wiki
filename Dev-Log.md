Why did I choose these data structures
- Trie: Allows fast prefix searching
- Hash map: Gives instant lookup by phone number
- Contact class: Keeps data clean and organised 
These choices fits the scenario of a modern contact app which needs speed, clean organisation and efficient searching.

Overview of my code
contact.py - stores contact's name + phone number and makes it easier to expand later. example add emails.
trie.py - handles fast name search features
index.py - main contact index manager
tests.py - Helps prove the code works correctly

I started by choosing the scenario: a contacts app that needs fast searching by name and phone number, so I identified that I needed:
- a dictionary for fast phone lookups
- a trie for fast prefix name search
- a simple contact class - simple but important for clean structure

The most complex part was creating TrieNode structure, Trie, making insert() add characters step by step and implementing prefix search.

Understanding how the trie stores bame letter by letter was the part that took the most thinking but it improves search speed.

