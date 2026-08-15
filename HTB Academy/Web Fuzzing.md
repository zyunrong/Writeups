# Web Fuzzing Skills Assessment
1. [Description](https://github.com/zyunrong/Writeups/blob/main/HTB%20Academy/Web%20Fuzzing.md#description)
2. [Walkthrough](https://github.com/zyunrong/Writeups/blob/main/HTB%20Academy/Web%20Fuzzing.md#walkthrough)

## Description
```
To complete this Skills Assessment, you will need to apply the multitude of tools and techniques showcased throughout this module. 
All fuzzing can be completed using the common.txt SecLists Wordlist, found at /usr/share/seclists/Discovery/Web-Content on Pwnbox, or via the SecLists GitHub.

Question:
After completing all steps in the assessment, you will be presented with a page that contains a flag in the format of HTB{...}. What is that flag?
```

## Walkthrough
On reading the description, the only information we are provided is the target, and that all fuzzing can be completed using the common.txt SecLists Wordlist.

As such, I used ffuf to begin fuzzing the target with the following flags

```-e .php,.html,.txt,.bak,.js``` To append these extensions onto the wordlist to fuzz for them

```--recursion``` To recursively fuzz any sub-directories found

This is the command that is ran

```ffuf -w /usr/share/seclists/Discovery/Web-Content/common.txt -u http://154.57.164.82:31763/FUZZ -e .php,.html,.txt,.bak,.js --recursion```

We first find an admin directory and a new fuzz job is started using ```--recursion```

<img width="876" height="49" alt="image" src="https://github.com/user-attachments/assets/ba97790c-fd6a-42b9-8381-c0d9fe2e9a8e" />

Upon fuzzing the the admin directory, we managed to find a panel.php as the ```-e``` appended the extension ```.php``` onto the wordlist

<img width="931" height="46" alt="image" src="https://github.com/user-attachments/assets/d38bafc9-01b1-4a83-94b1-50a1c2bf2e78" />

When visiting the webpage, we see that it requires a parameter ```accessID``` to be set

<img width="606" height="71" alt="image" src="https://github.com/user-attachments/assets/411d837e-2ef0-4671-b4f2-8305e598b792" />

As such, we can try to fuzz the parameter ```accessID``` to try and find one that will get us access

```ffuf -w /usr/share/seclists/Discovery/Web-Content/common.txt -u http://154.57.164.82:31763/admin/panel.php?accessID=FUZZ -fw 8```

```-fw 8``` to filter out responses matching 8 words, that contains the invalid parameter response ```Invalid parameter, please ensure accessID is set correctly```

We found that when accessID=getaccess, it returns a different response

<img width="1402" height="575" alt="image" src="https://github.com/user-attachments/assets/2705b1aa-8416-4539-8b90-42961531b3e6" />

When visiting the page with accessID=getaccess, it tells us to headover to ```fuzzing_fun.htb``` vhost

<img width="775" height="75" alt="image" src="https://github.com/user-attachments/assets/a719e6bb-fd10-49e2-8d97-64ec39be2e3e" />

As such, we have to add the line ```<IP> fuzzing_fun.htb``` to the file ```/etc/hosts``` to ensure that it is routed properly to the vhost ```fuzzing_fun.htb```

<img width="689" height="271" alt="image" src="https://github.com/user-attachments/assets/0c10e902-e782-4da6-b621-8ab85d2f91c5" />

Now, we can repeat the fuzzing process using the new url ```fuzzing_fun.htb```

```ffuf -w /usr/share/seclists/Discovery/Web-Content/common.txt -u http://fuzzing_fun.htb:31763/FUZZ -e .php,.html,.txt,.bak,.js --recursion```

However, there were nothing that could be found apart from the ```index.php``` which serves the default webpage

<img width="983" height="518" alt="image" src="https://github.com/user-attachments/assets/eace7fba-33a9-4781-b10e-abfa137b2338" />

As such, I visited the webpage and got a clue that the next starting point is in the ```godeep``` folder, which may or may not be on this vhost

<img width="1085" height="97" alt="image" src="https://github.com/user-attachments/assets/451462f6-2da3-4efa-a312-5e2bd06bc93d" />

Since the folder is not on this vhost, it means that it probably belongs to another vhost, and we need to fuzz to find the new vhost

<img width="827" height="242" alt="image" src="https://github.com/user-attachments/assets/61cc4b2b-e62a-4901-aff4-dcbf3f103ddb" />

To fuzz the vhosts, I used gobuster and ```grep -v "40"``` to filter out responses with ```Status: 403``` or ```Status: 400```

```gobuster vhost -w /usr/share/seclists/Discovery/Web-Content/common.txt -u http://fuzzing_fun.htb:31763 --append-domain | grep -v "40"```

We found a hidden vhost ```hidden.fuzzing_fun.htb``` which likely has the ```godeep``` folder previously mentioned

<img width="1437" height="458" alt="image" src="https://github.com/user-attachments/assets/46a39316-6142-4665-9982-df4e04f40941" />

Since `hidden.fuzzing_fun.htb` is a vhost, we have to add the line ```<IP> hidden.fuzzing_fun.htb``` to the file ```/etc/hosts```

<img width="844" height="270" alt="image" src="https://github.com/user-attachments/assets/7fff528b-09c4-45de-abda-ba5c5c78f407" />

When we visit the godeep folder, it tells us to keep going, which likely means the flag is hidden deeper in the directories

<img width="685" height="71" alt="image" src="https://github.com/user-attachments/assets/5db99497-6be0-4e48-b1c1-4562119b6068" />

And so, we start the fuzzing process again from the `godeep` folder

`ffuf -w /usr/share/seclists/Discovery/Web-Content/common.txt -u http://hidden.fuzzing_fun.htb:31763/godeep/FUZZ -e .php,.html,.txt,.bak,.js --recursion`

After the fuzzing is completed, we found the folders `/godeep/stoneedge/bbclone/typo3`
<img width="972" height="50" alt="image" src="https://github.com/user-attachments/assets/2ac6917f-99b6-4096-ab17-36aaf88c4c46" />
<img width="1055" height="54" alt="image" src="https://github.com/user-attachments/assets/03a9eac9-43a8-4e16-b039-8fe13c99d801" />
<img width="1118" height="60" alt="image" src="https://github.com/user-attachments/assets/21b01a28-24fc-4c3e-90f1-d5951e11f7ac" />

And visiting it, we find the flag

<img width="920" height="70" alt="image" src="https://github.com/user-attachments/assets/d4fb9d70-b3a9-4c54-8655-69d6143dd414" />


