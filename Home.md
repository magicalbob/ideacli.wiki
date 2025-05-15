# Ideacli
## Overview
Ideacli is a command-line tool for managing idea responses from language models. It helps developers and creators organize, store, and interact with AI-generated code and content in a structured way. The tool provides a streamlined workflow for turning AI assistance into actionable projects.
## Features

* Store and Organize Ideas: Save LLM-generated responses with unique IDs for easy reference
* Extract Code: Automatically extract code samples from idea responses into actual files
* Manage Multiple Ideas: Keep track of various project ideas in a centralized repository
* Incremental Updates: Add to existing ideas without losing previous content

## Installation
bash# Clone the repository
git clone https://github.com/yourusername/ideacli.git

## Install the package
cd ideacli
pip install -e .

## Basic Usage
Initialize Repository
bashideacli init
## Enquire
Ask a language model for an idea and copy the response to your clipboard.
## Update
Save the response to your ideas repository:
bashideacli update --id <unique_id>
This reads the JSON response from your clipboard and stores it in your ideas repository.
## List Files
See what files are included in an idea:
bashideacli files --id <unique_id>
## Extract Files
Extract the files from an idea to create actual project files:
bashideacli extract --id <unique_id>
Workflow Example

Plan a new project feature
bashideacli init --path myproject

Ask an AI assistant to create this feature

Copy the JSON response to your clipboard

Save the response
bashideacli update --id feature123

Check what files will be created
bashideacli files --id feature123

Extract the files to your project
bashideacli extract --id feature123

Iterate and improve

Get more suggestions from AI
Update the same idea ID to merge new files with existing ones

bashideacli update --id feature123

## Architecture
Ideacli stores ideas as JSON files in a designated repository directory. Each idea has a unique ID and can contain:

Subject: A brief title describing the idea
Body: The full prompt or request
Response: The LLM's response, including:

Approaches: Different ways to solve the problem
Files: Code files that implement the solution
Conclusion: A summary of the solution

This structure ensures ideas are well-organized and easily accessible.
Tips and Best Practices

Use Descriptive IDs: Choose meaningful IDs for your ideas to make them easier to remember
Incremental Development: Add to existing ideas rather than creating new ones for every iteration
Combine with Version Control: Use ideacli alongside git to track the evolution of your projects
Save Prompts: Keep your original prompts in the idea record for future reference

## Contributing
Contributions are welcome! Please feel free to submit a Pull Request.