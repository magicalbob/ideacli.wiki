
# Ideacli
## Overview
Ideacli is a command-line tool for managing idea responses from language models. It helps developers and creators organize, store, and interact with AI-generated code and content in a structured way. The tool provides a streamlined workflow for turning AI assistance into actionable projects.
## Features

* Store and Organize Ideas: Save LLM-generated responses with unique IDs for easy reference
* Extract Code: Automatically extract code samples from idea responses into actual files
* Manage Multiple Ideas: Keep track of various project ideas in a centralized repository
* Incremental Updates: Add to existing ideas without losing previous content

## Installation

### Clone the repository
```bash
git clone https://github.com/yourusername/ideacli.git
```
### Install the package
```bash
cd ideacli
pip install -e .
```
> Use `pip install -e ".[dev]"` to install dev tools

## Basic Usage
### Initialize Repository
```bash
ideacli init
```
### Add
```bash
ideacli add
```
If run standalone like that it will work like this:
```bash
ideacli add --path ~/Documents/src/ideacli

Subject: new idea

Body (end with CTRL+D on empty line):

something ace

[main 3aa60bc] Add idea: 0a572617 - new idea

4 files changed, 141 insertions(+), 39 deletions(-)

create mode 100644 conversations/0a572617.json

delete mode 100644 conversations/3e297623.json

delete mode 100644 conversations/78bf49da.json

create mode 100644 conversations/d56ab4cf.json

Copied to clipboard!

Idea 'new idea' saved as 0a572617 and committed.
```
The id it creates will be put in your clipboard for future use.
> If run in a pipeline `ideacli` will take the first line as the Subject, and the ramaining input as the body
### Enquire
Ask a language model for an idea and copy the response to your clipboard.
```bash
ideacli enquire --prompt "do something awesome" --id <unique_id>
```
The prompt will be placed in your paste buffer for submission to an LLM of your choosing. Once you have a JSON response from that LLM use `update` to continue the workflow.
> If the idea does not include any files then the workflow will be `enquire` -> `update` -> done, but if the idea includes files the 1st response from the LLM is likely to be a list of file to interrogate - so workflow will have 2 update phases.
### Update
Save the response to your ideas repository:
```bash
ideacli update --id <unique_id>
```
This reads the JSON response from your clipboard and stores it in your ideas repository.
### List Files
See what files are included in an idea:
```bash
ideacli files --id <unique_id>
```
### Extract Files
Extract the files from an idea to create actual project files:
```bash
ideacli extract --id <unique_id>
```
## Workflow Example

Plan a new project feature:
```bash
ideacli init --path myproject
```
Add a new idea:
```bash
ideacli add
```
This will store the idea and put the `<unique_id>` for it in your paste buffer.
Ask an AI assistant to create a new feature:
```
ideacli enquire --prompt 'add this to that' --id <unique_id>`
```
This will place a JSON request in your clipboard for passing to an LLM. Put the LLM's response in your paste buffer then save the response:
```bash
ideacli update --id <unique_id>
```
Check what files will be created:
```bash
ideacli files --id <unique_id>
```
Extract the files to your project:
```bash
ideacli extract --id <unique_id>
```
Iterate and improve.
Get more suggestions from AI
Update the same idea ID to merge new files with existing ones
## Architecture
Ideacli stores ideas as JSON files in a designated repository directory. Each idea has a unique ID and can contain:

Subject: A brief title describing the idea
Body: The full prompt or request
Response: The LLM's response, including:

Approaches: Different ways to solve the problem
Files: Code files that implement the solution
Conclusion: A summary of the solution

This structure ensures ideas are well-organized and easily accessible.
## Tips and Best Practices

Use Descriptive IDs: Choose meaningful IDs for your ideas to make them easier to remember
Incremental Development: Add to existing ideas rather than creating new ones for every iteration
Combine with Version Control: Use ideacli alongside git to track the evolution of your projects
Save Prompts: Keep your original prompts in the idea record for future reference

## Contributing
Contributions are welcome! Please feel free to submit a Pull Request.
