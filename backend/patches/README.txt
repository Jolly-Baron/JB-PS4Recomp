External patch XML files (shadPS4 / GoldHEN format) go here.

They are applied only to titles that have a built-in profile in
backend/scripts/patches.py (the GAMES table): the profile pins the app
version and eboot sha256, and external patches are layered on top of the
built-in ones. A game without a built-in profile runs unpatched, so drop a
profile in first if you want external patches to take effect for it.

Never put copyrighted game dumps or eboot.bin here.
