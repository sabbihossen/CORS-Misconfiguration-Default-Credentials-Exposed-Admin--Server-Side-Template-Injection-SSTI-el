# Server-Side Template Injection — ERB, Tornado, FreeMarker

## ERB
The report tested `<%= 7*7 %>` in a user-controlled `message` parameter through Burp Repeater. The response evaluated to `49`. The lab's predefined objective then demonstrated command execution in the PortSwigger environment.

## Tornado
The report changed a blog-post author display preference and tested `user.name}}{{7*7}}`. The rendered page displayed `49`. It then used a fresh CSRF token and the lab objective to demonstrate command execution in the Tornado/Python template context.

## FreeMarker
The report tested `${7*7}` in a product template preview and received `49`. The lab's documented FreeMarker Execute utility was then used to complete the exercise.

## Root cause
The common issue is treating untrusted input as template source or allowing untrusted template content to access powerful runtime functionality. The exact syntax and exploitation path differ by engine and context.

## Remediation
- Keep template source trusted and separate from user-controlled data.
- Use safe parameterized rendering.
- Escape output according to context.
- Restrict dangerous built-ins, object access, and reflection.
- Sandbox template execution where supported.
- Run the application with least privilege and patch template dependencies.
