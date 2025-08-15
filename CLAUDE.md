# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Python project for YouTube upload automation. The project uses a virtual environment located in the `venv/` directory with Python 3.10.8.

## Development Environment Setup

### Virtual Environment
- **Location**: `venv/` directory 
- **Python Version**: 3.10.8
- **Activation**: 
  - Windows: `venv\Scripts\activate`
  - Unix/MacOS: `source venv/bin/activate`

### Common Development Commands

Since this is a new project, here are the typical commands that will be needed:

#### Package Management
```bash
# Install dependencies (when requirements.txt exists)
pip install -r requirements.txt

# Install development dependencies (when requirements-dev.txt exists)
pip install -r requirements-dev.txt

# Install package in development mode
pip install -e .

# Generate requirements file
pip freeze > requirements.txt
```

#### Testing
```bash
# Run all tests (when using pytest)
pytest

# Run specific test file
pytest tests/test_filename.py

# Run with coverage
pytest --cov=src tests/
```

#### Code Quality
```bash
# Format code (when using black)
black .

# Lint code (when using flake8)
flake8 src tests

# Type checking (when using mypy)
mypy src
```

#### Running the Application
```bash
# Run main application (when main.py exists)
python main.py

# Run as module (when package structure exists)
python -m src.main
```

## Project Architecture Guidelines

Since this appears to be a YouTube upload automation project, the typical architecture should include:

### Core Components
- **Authentication Module**: Handle YouTube API authentication using OAuth2
- **Upload Module**: Core video upload functionality
- **Metadata Module**: Handle video title, description, tags, thumbnails
- **Configuration Module**: Manage API keys, upload settings, and project configuration
- **Logging Module**: Comprehensive logging for upload tracking and error handling

### Recommended Directory Structure
```
├── src/
│   ├── youtube_uploader/
│   │   ├── __init__.py
│   │   ├── auth.py          # YouTube API authentication
│   │   ├── uploader.py      # Main upload logic
│   │   ├── metadata.py      # Video metadata handling
│   │   └── config.py        # Configuration management
├── tests/
│   ├── __init__.py
│   └── test_*.py           # Test files
├── config/
│   ├── client_secrets.json # OAuth2 client configuration
│   └── settings.yaml       # Application settings
├── logs/                   # Application logs
├── requirements.txt
├── requirements-dev.txt
└── main.py                # Entry point
```

### Key Dependencies Expected
- **google-auth**: For YouTube API authentication
- **google-auth-oauthlib**: For OAuth2 flow
- **google-api-python-client**: YouTube Data API client
- **python-dotenv**: Environment variable management
- **PyYAML**: Configuration file handling
- **requests**: HTTP client for additional API calls

### Security Considerations
- Never commit `client_secrets.json` or API keys to version control
- Use environment variables or secure configuration files for sensitive data
- Implement proper error handling to avoid exposing sensitive information in logs
- Use token refresh mechanisms for long-running operations

### Testing Strategy
- Mock YouTube API calls in unit tests to avoid actual uploads during testing
- Create integration tests with test video files
- Implement rate limiting tests to ensure API quotas are respected
- Test error handling for common failure scenarios (network issues, quota exceeded, invalid files)

## Development Notes

### YouTube API Specifics
- The YouTube Data API v3 has strict quota limits - implement proper rate limiting
- Video uploads require specific scopes in OAuth2 authentication
- Large file uploads should use resumable upload protocol
- Consider implementing retry logic for failed uploads

### Error Handling Patterns
- Implement exponential backoff for API rate limit errors
- Handle network timeouts gracefully with retry mechanisms
- Log all upload attempts with detailed error information
- Provide clear user feedback for common error scenarios