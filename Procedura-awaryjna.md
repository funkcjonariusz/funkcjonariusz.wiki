## TODO: translate

## Kwestie prawne

Dla pewności: czy masz tytuł prawny do używania Funkcjonariusza? Zerknij na [tą stronę](https://github.com/funkcjonariusz/projekt/wiki/Kwestie-prawne), **zanim** możesz potrzebować poniższej procedury.

Czasami, nawet jeśli operacja, którą akurat prowadzisz, jest w pełni legalna, istnieją takie lub inne przesłanki, aby ukryć jej szczegóły. Nie wnikamy w to. Za pomocą Funkcjonariusza jest to możliwe, o ile przestrzegasz poniższej procedury i metod zapobiegania.

## Co jeśli zostanę złapany na gorącym uczynku?

1. Do whatever's possible to **either turn off the computer, or disconnect the USB drive with Drive Badger**.

Persistent partition is encrypted to protect exfiltrated data from being accessed by any third party person - but also to protect you from being proven guilty of data exfiltration, industrial espionage etc. **There is no way to distinguish between Drive Badger and ordinary Kali Linux, or to prove the fact of data exfiltration**, until:

- someone knows the proper LUKS password (remember about https://xkcd.com/538/)
- it is caught in the act (including after the attack has finished, but the computer is still working)
- you use the non-encrypted persistent partition (it is required for [some old platforms](https://github.com/drivebadger/drivebadger/wiki/LUKS-performance#list-of-hardware-found-problematic))

2. You will still need to find a good explanation, why you tried to run [Kali Linux](https://github.com/drivebadger/drivebadger/wiki/Kali-Linux) Live on someone's computer without even asking for permission.

## Metody zapobiegania wyciekom haseł

1. First of all, **use encrypted persistent partitions** where possible. Having some spare Drive Badger devices to handle old computers should be an exception - while in normal circumstances you should always encrypt everything.

2. Use different passwords:

- at least different for each human, that you want to give access - and different ones for any scripts, in which you plan to hardcode passwords
- preferably different for each single drive (if too complicated, try to use a password scheme for each drive, eg. `P0lic3Dr1v3S@msungG0ld`, `P0lic3Dr1v3S@msungR3d`, `P0lic3Dr1v3S@nd1skPr0`)
- remember that in LUKS you have 8 parallel password slots - so you can define different passwords for multiple operators working with the same drive

3. Use **good** passwords: strong, but easy to remember by attack operators.

4. Give passwords to people that you trust enough (in both their intentions, and their carefulness).

5. Use a password manager (eg. KeePass) to store passwords. Avoid writing them on paper - and if you have to, write password and other detail on separate papers.

6. Don't [make any labels](https://github.com/drivebadger/fieldmanual/wiki/Planning-the-big-attack#think-about-personal-security-avoid-leaving-traces) on your drives. 

7. When entering the password, make sure that noone is watching your keyboard.

8. Avoid USB hardware keyloggers: if possible, try to check the keyboard cable for any suspicious looking devices, eg. adapters, cable extensions that aren't justified by the distance between keyboard and computer. If you have doubts, disconnect the keyboard and use a different one.
