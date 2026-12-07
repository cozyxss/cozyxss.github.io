---
no: 10
title: "Initial Access: searchsploit, Metasploit and Reverse Shells"
summary: "Turning the version you found during enumeration into real access: searching for exploits with searchsploit and Metasploit, the difference between an exploit and a payload, and the reverse shell idea that finally clicked."
section: pentest
series: Pentest Fundamentals
part: 1
tags: [pentest, tryhackme, metasploit, initial access]
---

During enumeration we found the open services, ports, and versions. Next is turning those into actual access.

## Searching for exploits: searchsploit and Metasploit

You take the version of the service you found and search `searchsploit [service name]`. This checks whether there's a known exploit or weakness for that version.

You can do the same thing directly in Metasploit. It lists both vulnerabilities and ready-made exploits. You open it with `msfconsole`, then use `search [service / version]` to look for an exploit against what you found.

## Exploit vs payload

I mixed these two up at first; they're actually separate things:

- **Exploit:** the method that abuses a vulnerability to open the door. The "this version has this bug, and if I trigger it like this I get in" part, i.e. the technique itself.
- **Payload:** the code that runs on the target once the door is open. The thing you actually want done, like getting a shell back.

Metasploit's classic analogy: **the exploit is the gun, the payload is the bullet.** The gun is the mechanism that delivers the bullet to the target; the bullet does the actual work. You can load different payloads onto the same exploit, like different bullets in the same gun.

## What is a reverse shell?

First, a **shell**: command-line access to a machine. If you have a shell on the target, you can run commands on it.

There are two ways:

- **Bind shell:** the target opens a port and waits, and you connect to it. The problem is that firewalls usually block incoming connections to the target.
- **Reverse shell:** the opposite. The target connects to you. You wait in a listener on your own machine, the exploit makes the target "go connect to this IP," the target calls back to you, and you get the shell over that connection.

Why reverse? Because firewalls usually allow outgoing connections but not incoming ones. So instead of knocking on the target's door (blocked), you make the target call you (allowed). Think of it like a phone: you call the target but it doesn't pick up; with a reverse shell you make the target call you, and once the line is open you give the orders.

The flow:

```
1. Your machine:     nc -lvnp 4444          (start listening)
2. Exploit + payload: make the target "connect to YOUR_IP:4444 and give a shell"
3. Target connects back ───►  now the commands you type run on the target
```

So the payload is often exactly this: "connect back and open a shell." The exploit opens the door, the payload starts the reverse shell, and you type commands at the target from your listener.

## Lesson learned

> Search the version you found during enumeration in `searchsploit` or Metasploit. The exploit opens the door, the payload runs on the inside, and that payload is often a reverse shell: you make the target connect back to you, because firewalls allow outgoing connections but not incoming ones.
