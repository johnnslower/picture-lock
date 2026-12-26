# picture-lock

Turns a picture into locked (encrypted) text, and the text back into the same picture.

1. Download `picture-lock.html` and open it in your browser.
2. Type your key.
3. Choose a picture to get the locked text, or paste locked text to get the picture back.

The same key locks and unlocks. It is never saved. If you lose it, the picture cannot be recovered.
Use a long key that is hard to guess. AES-256-GCM, key derived with PBKDF2.
