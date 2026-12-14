# HashCat

HashCat is an in-depth tool that can easily crack hashed passwords through seven different possible methods of attack, for a large number of didfferent hashing algorithms.

### Synopsis: 
    Wordlist: hashcat -a 0 -m \{algorithm number\} \{Wordlist path\} \{target file or direct hash in quotes\}

### Options
    -a: Attack mode
        0 = Straight wordlist
        1 = Combination
        3 = Brute-force
        6 = Hybrid Wordlist + Mask
        7 = Hybrid Mask + Wordlist
    -m: Hash type
        0 = MD5
        Use man hashcat to view possible options, there's quite a few
    -o \<filename\>: Pipes cracked passwords to file
    --show: Shows the cracked hashes directly in output

### Wordlist
    You may use your own wordlists with HashCat, but on Kali or Parrot the wordlist is found in:
    /usr/share/wordlists/rockyou.txt

    If you have not previously used your current installation of Kali or Parrot, the file may be zipped (rockyou.txt.gz).
    To use the wordlist for the first time, run sudo gzip -d /usr/share/wordlists/rockyou.txt.gz

