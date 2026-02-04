
# Git Username Finder

## Overview
A tool to find and retrieve Git usernames from repositories.

## Installation
```bash
git clone <repository-url>
cd gitusernamefinder
pip install -r requirements.txt
```

## Usage
```python
from gitusernamefinder import UsernameFinder

finder = UsernameFinder()
usernames = finder.search(repo_url)
```

## Features
- Extract Git usernames from commits
- Search multiple repositories
- Export results to CSV/JSON

## Contributing
Pull requests welcome. Please follow the existing code style.

## License
MIT
