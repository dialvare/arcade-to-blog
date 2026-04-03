# Arcade to Blog Converter

A Claude Code skill that transforms Arcade RTFD walkthroughs into professional blog posts with strategically selected screenshots.

## Overview

This skill converts interactive Arcade demo RTFD files (macOS Rich Text Format Directory with step-by-step walkthroughs and embedded screenshots) into narrative blog posts with carefully curated images. Perfect for creating developer content from product demonstrations.

## Features

- **Automated RTFD parsing** - Extracts text and images from Arcade RTFD directories
- **Intelligent image selection** - Chooses 1 relevant screenshot per section (3-7 total)
- **Thematic grouping** - Organizes steps into 3-7 logical sections based on content
- **Automatic URL extraction** - Extracts Arcade demo URL from RTFD HYPERLINK field
- **Arcade embed integration** - Adds interactive demo iframe to blog conclusion
- **Clean output structure** - Generates organized directories with blog.md and images/
- **Descriptive naming** - Auto-generates folder names from content (e.g., `blog-openshift-lightspeed`)

## Installation

1. Clone this repository:
```bash
git clone https://github.com/yourusername/rh-blog-validator.git
cd rh-blog-validator
```

2. The skill is located at `.claude/skills/arcade-to-blog.md` and will be automatically available in Claude Code when you're in this directory.

## Usage

Activate the skill using any of these trigger phrases in Claude Code:

- "convert arcade to blog"
- "arcade to blog"
- "arcade rtfd to blog"

### Example Session

```
You: Convert this Arcade to a blog post
Claude: [Activates arcade-to-blog skill]
        [Locates .rtfd directory in current folder]
        [Extracts Arcade URL from RTFD HYPERLINK field]
        [Parses steps and groups them into thematic sections]
        [Selects relevant screenshots for each section]
        [Generates blog post with embedded Arcade demo]
        
        ✓ Blog generated: output/blog-openshift-lightspeed/
```

## Input Requirements

- **Arcade RTFD directory** (`.rtfd`) containing:
  - `TXT.rtf` file with step-by-step walkthrough text
  - Image files named like `N__#$!@%!#__image-transform.jpg`
  - HYPERLINK field with Arcade demo URL (auto-extracted for iframe embed)

## Output Structure

The skill generates a complete blog package:

```
output/blog-{descriptive-name}/
├── blog.md                    # Main blog post in Markdown
├── README.md                  # Generation summary and metadata
└── images/
    ├── section-1-{topic}.jpg  # Screenshot for section 1
    ├── section-2-{topic}.jpg  # Screenshot for section 2
    └── ...                    # One image per section
```

### Example Output

For "Red Hat OpenShift Lightspeed" demo:
```
output/blog-openshift-lightspeed/
├── blog.md
├── README.md
└── images/
    ├── section-1-natural-language.jpg
    ├── section-2-troubleshooting.jpg
    ├── section-3-yaml-management.jpg
    ├── section-4-byok.jpg
    ├── section-5-cluster-introspection.jpg
    ├── section-6-virtualization.jpg
    └── section-7-mcp-servers.jpg
```

## Blog Structure

Generated blog posts include:

1. **Title and introduction** - Engaging overview of the technology
2. **3-7 thematic sections** - Grouped by functionality/feature area (adaptive to content length)
3. **Strategic screenshots** - One relevant image per section
4. **Descriptive captions** - Alt text and explanatory captions
5. **Interactive conclusion** - Embedded Arcade demo iframe with auto-extracted URL
6. **Resource links** - Product pages and documentation

## Image Selection Strategy

The skill intelligently selects screenshots based on:

- **Relevance** - Images that best represent section content
- **Quality** - Clear, data-populated screens over empty forms
- **Action** - Features in use rather than navigation steps
- **Impact** - Results/output over input forms

## Folder Naming

Folders are auto-generated from Arcade titles using smart extraction:

| Arcade Title | Generated Folder |
|--------------|------------------|
| Interactive walkthrough: Red Hat OpenShift Lightspeed | `blog-openshift-lightspeed` |
| Red Hat Advanced Cluster Security Overview | `blog-rhacs-security` |
| OpenShift Virtualization Deep Dive | `blog-virtualization` |
| Getting Started with Ansible Automation Platform | `blog-ansible-platform` |

## Format Support

- **Default output**: Markdown (.md)
- **Alternative format**: AsciiDoc (.adoc) on request

## Use Cases

- Converting product demos to developer blog posts
- Creating visual tutorials from Arcade RTFD walkthroughs
- Generating Red Hat Developer blog content
- Transforming interactive demos into written documentation

## Best Practices

1. **Ensure RTFD is in working directory** before running the skill
2. **Verify RTFD contains HYPERLINK field** with Arcade URL for auto-extraction
3. **Review generated sections** to ensure thematic grouping makes sense (3-7 sections)
4. **Verify image selection** represents key features effectively
5. **Check folder naming** is appropriate for your content
6. **Customize as needed** - Generated content is a starting point

## Requirements

- Claude Code CLI, desktop app, or IDE extension
- Arcade RTFD directory (demo walkthrough export from macOS)

## Contributing

Contributions are welcome! Please feel free to submit issues or pull requests.

## License

[Add your license here]

## Related

- [Claude Code Documentation](https://github.com/anthropics/claude-code)
- [Red Hat Developers](https://developers.redhat.com/)
- [Arcade Demo Platform](https://www.arcade.software/)

---

**Note**: This skill is designed for Red Hat content but can be adapted for other product demonstrations with similar RTFD structures (macOS Rich Text Format Directory with embedded images).
