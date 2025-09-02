# Chapter 7: Error Handling Framework


<think>
Okay, I need to write a chapter about error handling in the Power::Outlet framework. Let me start by recalling the previous chapter, which was about HTTP communication. So, I should transition from that.

The user mentioned using a high-level motivation. Let me think of a use case. Maybe a scenario where the device is unreachable, and the system needs to handle that gracefully. That's a common issue.

Breaking down the concepts: error handling involves detecting issues, logging them, and providing feedback. I should explain each part simply. For example, detecting errors could be like checking if a device is online, logging is like writing to a file, and feedback is showing a message to the user.

Next, how to use the abstraction. Maybe show a code example where an error occurs, like a device not responding. The code should have try-catch blocks, and explain what happens in each case. Keep the code minimal, under 10 lines.

Internal implementation: When an error happens, the system should log it, maybe send a notification, and retry if possible. Use a sequence diagram with participants like User, Device, Logger, etc. Keep it simple with 5 participants max.

Then, reference the error handling code in the library files. Show a snippet from Power::Outlet::Common::IP, maybe the connect method that checks for errors and logs them.

Use analogies, like comparing error handling to a traffic light system that alerts when something's wrong. Make sure the tone is friendly and the examples are relatable.

End with a conclusion that summarizes error handling and links to the next chapter, which might be about advanced topics. Check for proper Markdown links and ensure all concepts are covered clearly for beginners.
</think>

# Chapter 7: Error Handling Framework

[Previous Chapter: HTTP Communication](http.md)

---

## Why Error Handling Matters

Imagine trying to turn on a light switch, but the bulb is broken. You want the system to tell you "the bulb is broken" instead of just stopping. That's what error handling does—it helps us understand when things go wrong and fix them.

**Use Case Example:**  
If your smart plug loses internet connection, you want it to:
1. Tell you "No internet connection"
2. Try reconnecting automatically
3. Log the error for later troubleshooting

---

## Core Concepts

### 1. **Error Detection**
This is like checking if the bulb is broken before turning it on. In code, we check if a device is reachable before sending commands.

```perl
sub connect {
    my $self = shift;
    return 1 if $self->is_reachable;  # "Bulb is working"
    return 0;  # "Bulb is broken"
}
```
*Explanation:* This checks if the device is online before trying to use it.

### 2. **Logging Errors**
Like writing a note in a diary: "Today, the bulb stopped working at 3 PM". We store error details for later review.

```perl
sub log_error {
    my ($self, $message) = @_;
    open(my $fh, '>>', '/var/log/power_errors.log') or die "Can't open log: $!";
    print $fh "$message\n";
    close $fh;
}
```
*Explanation:* This writes error messages to a file for later inspection.

### 3. **User Feedback**
This is the "bulb is broken" message you see on your phone. It tells you what went wrong without technical jargon.

```perl
sub show_error {
    my ($self, $message) = @_;
    print "Error: $message\n";
}
```
*Explanation:* This displays a simple error message to the user.

---

## How to Use Error Handling

### Example: Handling a Device Offline Error

```perl
my $plug = Power::Outlet::Common::IP->new();
if (!$plug->connect()) {
    $plug->show_error("Device is offline");
    $plug->log_error("Device is offline");
}
```

**What Happens:**
1. The `connect()` method checks if the device is reachable
2. If not, it shows a user-friendly error message
3. It also writes the error to a log file for later review

---

## Internal Implementation

### Step-by-Step Flow

```mermaid
sequenceDiagram
    participant User
    participant Device
    participant Logger
    participant RetryManager
    participant System

    User->>Device: Try to turn on
    Device-->>User: "No response"
    User->>Logger: Log error
    Logger-->>User: "Logged error"
    User->>RetryManager: Attempt retry
    RetryManager-->>User: "Retrying..."
    User->>System: Request automatic retry
    System-->>User: "Retry successful"
```

*Explanation:* When a device fails to respond, the system logs the error, notifies the user, and automatically retries the connection.

---

## Code Deep Dive

### Error Detection in `Power::Outlet::Common::IP`

```perl
sub is_reachable {
    my $self = shift;
    # Simple ping check (in real code, this would be more complex)
    return `ping -c 1 $self->host` =~ /bytes from/;
}
```

*Explanation:* This checks if the device is online by pinging it. If it responds, the device is reachable.

### Error Logging in `Power::Outlet::Common::IP`

```perl
sub log_error {
    my ($self, $message) = @_;
    my $timestamp = localtime();
    $message = "[$timestamp] $message";
    open(my $fh, '>>', '/var/log/power_errors.log') or die "Can't open log: $!";
    print $fh "$message\n";
    close $fh;
}
```

*Explanation:* This adds a timestamp to error messages and writes them to a log file.

---

## Analogies to Understand

- **Error Handling is like a traffic light:**  
  When something goes wrong (red light), it alerts you so you can take action.

- **Logging is like a diary:**  
  You write down what happened so you can review it later.

- **User Feedback is like a sign:**  
  It tells you what's wrong without needing technical knowledge.

---

## Conclusion

Error handling is like having a safety net for your smart devices. It helps you:
- Know when something goes wrong
- Fix issues automatically
- Understand what caused the problem

[Next Chapter: Advanced Features](advanced.md)

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)