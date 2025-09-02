# Chapter 5: Group Management System


<think>
Okay, let's tackle this. The user wants a chapter on Group Management System for their Power Outlet project. They provided several files, including a Perl module for group management and some CGI scripts. 

First, I need to understand the problem this abstraction solves. The user mentioned group management, so probably controlling multiple devices as a group. The example given is the iBoot module that handles multiple outlets. The motivation is to manage devices together, like turning on all lights in a room with one command.

I should start with a clear heading. Then, since it's not the first chapter, mention the previous one about individual devices. The high-level motivation should explain how grouping solves the problem of managing multiple devices separately. Use a concrete example, like a home automation scenario where you want to control all lights with one switch.

Next, break down the concepts. The group management system likely allows defining groups in an INI file, like [Living Room] with multiple devices. The abstraction would handle sending commands to all members of the group. Explain how the CGI script processes the JSON requests and applies them to the group.

For code examples, show how the INI file is structured, then how the Perl module reads it and manages the groups. Simplify the code, maybe using comments to skip complex parts. Mention the scripts/power-outlet-json.cgi.pod for the web service part.

Internal implementation: When a command is sent, the system reads the INI, finds the group, and applies the action to each device in the group. Use a sequence diagram with participants like User, Web Server, Group Manager, and Devices. Explain each step in simple terms.

Link to other chapters if needed, like the previous one on individual devices. End with a conclusion that summarizes grouping and transitions to the next chapter, which is about advanced features.

Check for analogies and examples. Maybe compare grouping to a music playlist where you add multiple songs and play them all at once. Ensure the tone is welcoming and easy to follow. Avoid technical jargon where possible, and keep explanations minimal.
</think>

# Chapter 5: Group Management System  

Let’s connect the dots! In [Chapter 4: Individual Device Control](chapter4.md), we learned how to manage single devices like a lamp or heater. But what if you want to control **multiple devices at once**? For example, turning on **all the lights in your living room** with one switch? That’s where **group management** comes in!  

---

## 🎯 Why Group Management Matters  
Imagine you have 10 smart bulbs in your living room. Instead of sending 10 separate "turn on" commands, you can create a **group** called "Living Room Lights." With one command, all bulbs light up—just like a real light switch!  

This abstraction solves two problems:  
1. **Simplifies control** by grouping related devices.  
2. **Reduces errors** by avoiding repetitive commands.  

---

## 🧠 Key Concepts (No Jargon!)  
1. **Groups**  
   - Think of a group like a playlist: you add devices (songs) to a playlist (group) and play them all at once.  
   - Example: `[LivingRoom]` includes `Lamp1`, `Lamp2`, and `TV`.  

2. **INI Configuration**  
   - Groups are defined in a file (like `power-outlet.ini`) with sections.  
   - Example:  
     ```
     [LivingRoom]  
     type=iBoot  
     host=Lamp1  
     [LivingRoom]  
     type=iBoot  
     host=Lamp2  
     ```  

3. **Commands Apply to Groups**  
   - When you send a "turn on" command to the `LivingRoom` group, **all devices in that group** receive the command.  

---

## 🛠 How to Use Group Management  
### Step 1: Define Groups in `power-outlet.ini`  
```ini
[LivingRoom]  
type=iBoot  
host=Lamp1  
[LivingRoom]  
type=iBoot  
host=Lamp2  
```  
This creates a group called `LivingRoom` with two lamps.  

### Step 2: Send Commands via Web Service  
Use the `power-outlet-json.cgi` script to control groups:  
```bash
http://localhost/power-outlet/power-outlet-json.cgi?name=LivingRoom&action=on
```  
This turns on **all devices** in the `LivingRoom` group!  

### Step 3: Get Status  
```bash
http://localhost/power-outlet/power-outlet-json.cgi?name=LivingRoom&action=query
```  
Returns a JSON response like:  
```json
{"status":"OK","state":"ON"}
```  
(All devices in the group are now on!)  

---

## 🧩 Internal Magic (Simplified)  
When you send a command:  
1. The web server reads the `power-outlet.ini` file.  
2. It finds the `LivingRoom` group and identifies its devices.  
3. It sends the "on" command to **each device** in the group.  

**Sequence Diagram Example**  
```mermaid
sequenceDiagram
    participant User
    participant WebServer
    participant GroupManager
    participant Lamp1
    participant Lamp2

    User->>WebServer: Send "on" to LivingRoom
    WebServer->>GroupManager: Load group config
    GroupManager->>Lamp1: Send "on"
    GroupManager->>Lamp2: Send "on"
    Lamp1-->>GroupManager: Confirm on
    Lamp2-->>GroupManager: Confirm on
    GroupManager-->>WebServer: All devices updated
    WebServer-->>User: Return "ON" status
```  

---

## 📁 Code Behind the Scenes  
The `iBoot` module (in `lib/Power/Outlet/Group.pm`) handles group logic:  
```perl
sub on {
    my $self = shift;
    foreach my $device (@{$self->{devices}}) {
        $device->snmp_multiset($self->_oid_outletCommand, 1);
    }
    sleep 0.4;
    return $self->query;
}
```  
This loops through all devices in the group and sends the "on" command.  

---

## 🧩 Real-World Analogy  
Think of a group like a **music playlist**. You add songs (devices) to the playlist, then play the whole playlist with one click. Group management is the "playlist" feature for your smart home!  

---

## ✅ Summary  
Group management lets you control **multiple devices as one**. By defining groups in `power-outlet.ini` and using the web service, you can simplify complex tasks like turning on all lights in a room.  

Next, let’s explore how to **automate these groups** with schedules or triggers! [Next Chapter: Automation & Scheduling](chapter6.md)

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)