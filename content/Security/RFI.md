---
title: RFI
publish: true
date created: 2026-12-21
---
# **Remote File Inclusion (RFI)**

**Remote File Inclusion (RFI)** is a web application vulnerability that occurs when an application allows an attacker to include or load a file from an external server.

If the application executes the included file, an attacker may be able to run malicious code on the target server.

In simple terms, an attacker tricks an application into loading a file from an external location that the attacker controls.

## **1. How does RFI work?**

Imagine a website that loads different pages based on a URL parameter.

For example:

```
https://example.com/index.php?page=home
```

The application uses the `page` parameter to decide which file to load.

A vulnerable implementation might look like this:

```
<?php
$page = $_GET['page'];
include($page);
?>
```

The application loads whatever file is specified by the user.

An attacker could change the URL to point to a file hosted on an external server.

If the application allows this and executes the included file, malicious code could run on the server.

## **2. Why is RFI dangerous?**

Depending on the application and server configuration, a successful RFI attack could allow an attacker to:

- Execute malicious code on the server.
    
- Steal sensitive information.
    
- Modify application files.
    
- Gain unauthorized access to the server.
    
- Compromise the application.
    

## **3. How can developers prevent RFI?**

Some common protection mechanisms include:

- **Input Validation:** Never trust file paths or URLs provided by users.
    
- **Allowlisting:** Only allow predefined files instead of accepting arbitrary file paths.
    
- **Disable Remote Includes:** Disable remote file inclusion features when they are not needed.
    
- **Least Privilege:** Run the application with limited permissions.
    
- **Secure Configuration:** Configure the server and programming language to prevent unsafe file inclusion.
    

For example, instead of accepting an arbitrary file path:

```
<?php
$allowedPages = [
    'home' => 'home.php',
    'about' => 'about.php',
    'contact' => 'contact.php'
];

$page = $_GET['page'] ?? 'home';

if (array_key_exists($page, $allowedPages)) {
    include($allowedPages[$page]);
}
?>
```

The application only loads files from its predefined allowlist.

## **4. RFI vs LFI**

RFI and LFI (Local File Inclusion) are related vulnerabilities.

|Feature|RFI|LFI|
|---|---|---|
|Full name|Remote File Inclusion|Local File Inclusion|
|File location|External server|Local server|
|Main vulnerability|Loading an external file|Accessing unintended local files|
|Potential impact|Remote code execution|Sensitive file disclosure or potentially code execution|

**Example:**

- RFI: The application loads a file from another server.
    
- LFI: The application unintentionally loads a sensitive local file from its own server.
    

## **5. Important Things to Remember**

- RFI is a type of security vulnerability.
    
- It happens when user-controlled input determines which external file an application loads.
    
- It can potentially lead to Remote Code Execution (RCE).
    
- Input validation and allowlisting help prevent it.
    
- RFI is particularly associated with insecure file inclusion in applications using PHP.
    

**Simple way to remember:**

RFI happens when an application trusts a user-provided external file location and loads that file, potentially allowing an attacker to execute malicious code on the server.