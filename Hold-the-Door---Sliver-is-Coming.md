## Lab Overview

In this lab, we will learn how to configure our environment to start testing the work of a C2 Framework. The lab contains several tasks that will help you to understand C2 frameworks and how we can take advantage of their capabilities when conducting a red teaming or breach and attack simulation. The goal is to understand the different Tactics, Techniques, and Procedures (TTPs) used by threat actors so we can build better detection capabilities.


Objectives

In today’s hands-on labs, you will perform the following:

Task #1 — Working with Sliver

Task #2 — Creating and Using Implants

Task #3 — Interacting with Our Sessions

Task #4 — PPID Spoofing

Task #6 — Process Injection

Task #7 — Reflection

## Task 1 - Working with Sliver

**Installing sliver: **

```
sudo apt install sliver 
```

**NOTE:** IF this fails do the following

1. Go to this [source](https://unix.stackexchange.com/questions/421821/invalid-signature-for-kali-linux-repositories-the-following-signatures-were-i) and create finger print

2. then run ``` sudo apt --fix-broken install ```

3. Then try the install again (This could take awhile)

Starting sliver

```
sliver-server
```

enable multiplayer once in the sliver server

```
multiplayer
```

**Setting up a new client: **

Now if you go to another tab and run the Sliver client, it should not be able to connect to the server yet - We need to define a new operator:

```
sliver> new-operator -n forsec -l 192.168.56.50 #You can name the operator whatever you want but you what it to be your attacking machine (192.168.56.50)
```

This will create a save a new client config to a file location in which it will tell you

Now we want to import this client in a new terminal: 

```
sliver-client imporant /path/to/forsec_192.168.56.50.cfg
```
Now when we run the sliver client it will connect to the team server and you will see a welcome message: 

```
sliver-client
```

Check to make sure you do not have any sessions open: 

```
sliver> sessions
```

## Task 2 - Creating and Using Implants

**Creating a Session Implant**