# gemini-cli-content-tool
# Gemini CLI Content Creator Extension

This project is a proposed extension for Gemini CLI that introduces structured, platform-aware content generation tools for creators.

## Features
- Generate YouTube scripts
- Generate TikTok hooks
- Generate Instagram captions
- Generate content ideas by niche

## Example Commands
gemini script youtube "how to stay productive"
gemini hook tiktok "morning routine"
gemini caption instagram "travel vlog"

## Goal
To simplify content creation workflows by integrating AI-powered tools directly into the command line.

def generate_script(topic):
    return f"This is a sample script about {topic}. Stay consistent and keep improving."

if __name__ == "__main__":
    topic = input("Enter topic: ")
    print(generate_script(topic))
