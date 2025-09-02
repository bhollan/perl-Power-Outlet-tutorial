# Chapter 1: Configuration Management


<think>
Okay, I need to write a chapter for the user's documentation. Let me start by understanding the requirements. The user provided several files related to Power::Outlet, including a configuration management module, a CGI script for JSON web service, and another CGI script for web control. The chapter should be titled "Chapter 1: Configuration Management" and start with a clear heading.

First, the chapter should explain the problem this abstraction solves. The central use case is managing multiple Power::Outlet devices through a centralized configuration file. The user wants to guide beginners through solving this use case. 

I need to break down the concepts into key parts. The main idea is using an INI file to define devices, their types, and settings. The Config::IniFiles module in Perl is used here. I should explain how the configuration file is structured, with sections for each device and parameters like type, host, port, etc.

Next, I should walk through how to use the abstraction. For example, creating a configuration file, defining sections, and then using the module to read and apply these settings. Provide example inputs and outputs. Maybe show a sample INI file and how the module parses it.

The internal implementation part needs a step-by-step explanation. Maybe a sequence diagram showing how the module reads the INI file, processes each section, and initializes the device objects. Then, reference the code in the Config.pm file, explaining how it loads the configuration and applies it to the devices.

I should also mention other chapters, like the CGI scripts for web control, linking to them appropriately. Use analogies, like comparing the INI file to a phone book where each entry is a device with its details.

Make sure the tone is welcoming and simple. Avoid complex code blocks; break them into smaller parts. Use comments in code examples to skip non-essential details. End with a conclusion that summarizes the chapter and links to the next chapter, which might be about the web interface or CGI scripts.

Check that all references to other chapters are correct, using the provided filenames and titles. Use mermaid diagrams if needed, but since the user mentioned using markdown, maybe a simple sequence diagram in text form. Wait, the user said to use mermaid diagrams, so I need to include those.

Wait, the user's instruction says to use mermaid diagrams for complex concepts. So I should create a mermaid sequence diagram showing the flow of reading the configuration file, processing each section, and initializing the devices. Participants could be the Config module, the INI file, the device objects, etc.

Also, ensure that each code block is under 10 lines. For example, showing the hash structure for a device, or the code that reads the INI file. Explain each part simply.

Finally, end the chapter with a conclusion linking to the next chapter, which might be about the web interface or CGI scripts. Make sure the transition is smooth and the user knows where to go next.
</think>

# Chapter 1: Configuration Management  

## 🧩 Why Configuration Management Matters  
Imagine you have 10 smart bulbs, 5 fans, and 3 TVs. Manually setting each device’s IP address, port, and password would be like writing a novel for every bulb! **Configuration management** solves this by letting you define all devices in one file—like a digital phone book.  

**Use Case**: You want to turn off all lights in your house with a single click. With configuration management, you can group devices (e.g., "Living Room") and control them together via a web app or script.  

---

## 📜 How It Works: The INI File  
The heart of this system is the `power-outlet.ini` file. It’s like a spreadsheet where each device is a row:  

```ini
[Lamp]
type=iBoot
host=192.168.1.100
port=80

[Fan]
type=WeMo
host=mywemo
groups=Outside
```  

### 🔍 Key Concepts  
1. **Sections**: Each device is a section (e.g., `[Lamp]`).  
2. **Parameters**: Values like `type`, `host`, or `groups` define how the device behaves.  
3. **Groups**: Devices can be grouped (e.g., `groups=Inside`) to control them together.  

> 💡 *Think of the INI file as a recipe. Each section is a dish, and parameters are ingredients.*  

---

## 🧠 Using the Abstraction: Example  
Here’s how the system reads the INI file and creates device objects:  

```perl
# Load configuration
my $config = Config::IniFiles->new(Files => 'power-outlet.ini');

# Iterate through sections
foreach my $section ($config->Sections) {
    my $type = $config->val($section, 'type');
    my $host = $config->val($section, 'host');
    # Create device object based on type
}
```  

### 📌 Example Output  
If the INI has a `[Lamp]` section with `type=iBoot`, the system creates an `iBoot` device object with the specified IP address.  

---

## 🧩 Internal Workflow: Step-by-Step  
Here’s what happens when you load the configuration:  

```mermaid
sequenceDiagram
    participant User
    participant ConfigLoader as "Config::IniFiles"
    participant LampDevice as "iBoot Device"
    
    User->>ConfigLoader: Load "power-outlet.ini"
    ConfigLoader->>LampDevice: Initialize with [Lamp] section
    LampDevice->>User: Return device object
```  

### 📁 Code in `Config.pm`  
The `Config.pm` file uses `Config::IniFiles` to parse the INI and create device objects. It’s like a factory that builds devices from the INI data.  

---

## 🚀 Next Steps  
This chapter shows how to organize devices with a single file. The next chapter will teach you how to **control these devices via a web browser** using the `power-outlet.cgi` script. [Next Chapter: Web Interface](web-interface.md)  

> 🌟 *With configuration management, you’ve turned your smart home into a well-organized library—ready for the next chapter!*

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)