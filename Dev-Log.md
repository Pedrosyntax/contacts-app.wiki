I started by choosing the scenario: a contacts app that needs fast searching by name and phone number, so I identified that I needed:
- a hash mao for O(1) phone lookups
- a trie for prefix name search
- a simple contact class

I created the contact class to hold name and phone number, simple but important for clean structure.

The most complex part was to code TrieNode, Trie, insert() for adding names and search_prefix() for prefix searching.

