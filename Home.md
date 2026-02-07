# wArgs Community Wiki

Welcome to the wArgs community wiki! This is a collaborative space for tutorials, guides, and community-contributed resources.

## 📚 Official Documentation

For official documentation, please visit:
- **Documentation Site**: [https://cmoxiv.github.io/wArgs/](https://cmoxiv.github.io/wArgs/)
- **GitHub Repository**: [https://github.com/cmoxiv/wArgs](https://github.com/cmoxiv/wArgs)
- **ROADMAP**: [Feature Roadmap](https://github.com/cmoxiv/wArgs/blob/main/ROADMAP.md)

## 🎯 What's in the Wiki?

This wiki contains **community-contributed content** with working code examples and real CLI output.

### 📖 Tutorials (4 Available)

Step-by-step guides for building real-world CLIs with complete code and actual `--help` output:

- **[[Building a Database CLI]]** - PostgreSQL/MySQL admin tool with SQLAlchemy
  - Table inspection and schema viewing
  - Query execution and JSON export
  - Database backup and migrations
  - Full working code with real --help output

- **[[Building a File Manager CLI]]** - Complete file operations tool
  - List, search, find files with patterns
  - Copy, move, delete operations
  - Duplicate detection by content hash
  - Directory organization and batch renaming

- **[[Building a Web Scraper CLI]]** - Web scraping with BeautifulSoup
  - Page scraping with CSS selectors
  - Link and image extraction
  - Table data export to CSV
  - Pagination and rate limiting

- **[[Building a System Monitor CLI]]** - System monitoring with psutil
  - CPU, memory, disk monitoring
  - Process management
  - Network statistics
  - Alerts and logging

### 🔧 Integration Guides (2 Available)

Using wArgs with popular frameworks:

- **[[Django Management Commands]]** - Full Django integration
  - Type-safe command arguments
  - Database operations (export, migrate, seed)
  - Cache management
  - Best practices and testing

- **[[Flask CLI Integration]]** - Flask app commands
  - App context handling
  - Database initialization
  - Route inspection

### 🌟 Community Resources

- **[[Community Resources]]** - Plugins, articles, projects
  - Community plugins (submit yours!)
  - Blog posts and articles
  - Video tutorials
  - Projects using wArgs

## 🤝 Contributing to the Wiki

Want to add your own tutorial or guide?

1. **Read the guidelines**: [[Contributing to Wiki]]
2. **Use the templates**: Start with a template for consistency
3. **Test your code**: All examples must work
4. **Share your work**: Create a new page and add it to navigation

## 💬 Getting Help

- **Questions**: [GitHub Discussions](https://github.com/cmoxiv/wArgs/discussions)
- **Bugs**: [GitHub Issues](https://github.com/cmoxiv/wArgs/issues)
- **FAQ**: [Official FAQ](https://cmoxiv.github.io/wArgs/faq/)
- **Troubleshooting**: [Troubleshooting Guide](https://cmoxiv.github.io/wArgs/troubleshooting/)

## 🌟 Quick Start

New to wArgs? Start here:

```python
from wArgs import wArgs

@wArgs
def hello(name: str, greeting: str = "Hello"):
    """Greet someone."""
    print(f"{greeting}, {name}!")

if __name__ == "__main__":
    hello()
```

```bash
$ python hello.py --help
usage: hello.py [-h] --name NAME [--greeting GREETING]

Greet someone.

positional arguments:
  name
  greeting              (default: 'Hello')

$ python hello.py --name World --greeting Hi
Hi, World!
```

## 📝 Available Pages

### Tutorials
1. [[Building a Database CLI]] - PostgreSQL/MySQL with real --help output
2. [[Building a File Manager CLI]] - File operations with real --help output
3. [[Building a Web Scraper CLI]] - Web scraping with real --help output
4. [[Building a System Monitor CLI]] - System monitoring with real --help output

### Integration Guides
1. [[Django Management Commands]] - Django framework integration
2. [[Flask CLI Integration]] - Flask app integration

### Resources & Guides
1. [[Contributing to Wiki]] - Guidelines and templates
2. [[Community Resources]] - Plugins, articles, and projects

## 🚀 Coming Soon

Have expertise in these areas? **Contribute a tutorial!**

- FastAPI CLI Tools
- SQLAlchemy Schema Management
- Git Helper CLI
- DevOps Automation CLI
- Testing Framework CLI
- Pydantic Integration
- Case Studies and Real-World Examples

See [[Contributing to Wiki]] for templates and guidelines.

---

*This wiki is maintained by the wArgs community. All tutorials include working code examples with real `--help` output. For official documentation, visit the [docs site](https://cmoxiv.github.io/wArgs/).*

*Last updated: 2024-02-07*
