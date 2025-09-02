# Chapter 8: Command Execution Pipeline


<think>
Okay, let me start by understanding what the user is asking for. They want a chapter on a Command Execution Pipeline, specifically using the Power-Outlet Perl module examples provided. The user has given several files, including Perl modules and a CGI script, and wants a chapter that explains how to use these components to solve a specific use case.

First, I need to figure out the main problem this abstraction solves. The examples show different ways to control power outlets via HTTP, CLI, or Perl scripts. The central use case might be automating device control, like turning off a Christmas tree light via a web interface. 

I should start by outlining the chapter structure. The user mentioned a transition from the previous chapter, but since this is the first chapter, I'll skip that. The motivation should explain how these tools allow users to manage devices remotely. 

Breaking down the concepts: the Power-Outlet module abstracts device control, the CGI script provides a web interface, and the CLI tool offers command-line access. Each part needs to be explained simply. 

For the use case, I'll take the example of a Christmas tree light. The user can send a command via a web interface, which the CGI script processes using the Perl module to control the device. 

I need to explain each component step-by-step. The CGI script receives a request, parses the parameters, and uses the Perl module to execute the command. The Perl module handles the specific device protocol, like HTTP requests to the device's IP.

Including code examples is crucial. I'll show a simple CGI script snippet, a Perl module snippet, and a CLI example. Each code block should be under 10 lines and have explanations. 

The internal implementation should walk through the flow: HTTP request to CGI, parsing the name and action, invoking the Perl module, and returning the response. A sequence diagram might help visualize this flow with participants like the User, Web Server, CGI Script, Perl Module, and the Device.

I should also mention the configuration file, power-outlet.ini, explaining how sections define device types and settings. This ties everything together, showing how the abstraction is configured.

Finally, conclude by summarizing the chapter and linking to the next chapter, which might cover advanced topics or other integrations. The tone needs to be welcoming, avoiding jargon, and using analogies to make it relatable for beginners.
</think>

# Chapter 8: Command Execution Pipeline for Power Outlet Control

## Transition from Previous Chapter
If you've already explored how Perl modules abstract device communication in [Chapter 7](chapter7.md), now we'll see how to turn those abstractions into real-world automation using command pipelines.

## Why This Matters: Remote Device Control
Imagine you're at a party and want to turn off a Christmas tree light remotely. Instead of running to the switch, you could use a web interface to send a command. That's exactly what our Power-Outlet tools enable - turning abstract Perl modules into actionable commands.

## Core Concepts Breakdown
1. **CLI Tool**: `power-outlet` - Command-line interface to send "ON/OFF/QUERY" commands
2. **Web Service**: `power-outlet-json.cgi` - HTTP API for Node-RED integration
3. **Perl Module**: `Power::Outlet` - Abstracts device communication protocols

## Example Use Case: Christmas Tree Light Control
Let's say you have a smart light bulb at IP `192.168.1.100` called "Christmas Tree". Here's how our system works:

### 1. Configuration File
```ini
[Christmas Tree]
type=iBoot
host=192.168.1.100
```

### 2. CLI Command
```bash
power-outlet --name "Christmas Tree" --action off
```

### 3. Web Request
```
GET /power-outlet/power-outlet-json.cgi?name=Christmas+Tree&action=off
```

## How It Works Step-by-Step
```mermaid
sequenceDiagram
    participant User
    participant WebServer
    participant CGI Script
    participant Perl Module
    participant PowerOutlet

    User->>WebServer: HTTP GET request
    WebServer->>CGI Script: Serve script
    CGI Script->>Perl Module: Execute command
    Perl Module->>PowerOutlet: Send HTTP request
    PowerOutlet-->>Perl Module: Receive response
    Perl Module-->>CGI Script: Return status
    CGI Script-->>User: JSON response
```

## Code Implementation
### 1. CGI Script Snippet
```perl
# power-outlet-json.cgi
use CGI;
my $q = CGI->new;
my $name = $q->param('name');
my $action = $q->param('action');

# Call Perl module
my $result = Power::Outlet->execute($name, $action);
print $q->header('application/json');
print to_json({ status => 'OK', state => $result });
```

### 2. Perl Module Snippet
```perl
# Power/Outlet.pm
sub execute {
    my ($self, $name, $action) = @_;
    # Find configuration
    my $config = get_config($name);
    
    # Execute command based on device type
    if ($config->{type} eq 'iBoot') {
        return iBoot::send_command($config, $action);
    } elsif ($config->{type} eq 'WeMo') {
        return WeMo::send_command($config, $action);
    }
    return 'ERROR';
}
```

## Internal Workflow
1. **User Request**: Sends HTTP GET with `name` and `action` parameters
2. **CGI Script**: Parses request and calls Perl module
3. **Perl Module**: 
   - Looks up device configuration
   - Calls appropriate device-specific code
   - Returns final state
4. **Response**: JSON with status and device state

## Configuration File Details
The `/etc/power-outlet.ini` file defines all devices:
```ini
[Lamp]
type=iBoot
host=192.168.1.100
port=80

[WeMo]
type=WeMo
host=192.168.1.200
```

## Next Steps
Now that we've built our command pipeline, let's explore how to monitor these commands in real-time in [Chapter 9](chapter9.md).

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)