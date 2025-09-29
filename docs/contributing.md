# Contributing

Welcome! To keep the project healthy and maintainable, please follow these guidelines.

## Commit Messages
Use **Conventional Commits** format to maintain a clean, readable history:

**Format**: `<type>(<scope>): <description>`

**Types:**
- `feat`: new features
- `fix`: bug fixes  
- `docs`: documentation changes
- `style`: formatting, no code changes
- `refactor`: code restructuring without feature changes
- `test`: adding or updating tests
- `chore`: maintenance tasks, dependency updates

**Examples:**
```
feat(network): add TCP discovery mechanism
fix(compute): handle edge case in dataset splitting  
docs(getting-started): update installation instructions
refactor(worker): extract task execution into separate class
test(master): add integration tests for job scheduling
chore(ci): update GitHub Actions to use Node 18
```

**Guidelines:**
- Keep first line ≤ 50 characters
- Use present tense ("add" not "added")
- Don't capitalize first letter of description
- Include body for complex changes (after blank line)

## Development Workflow

### Branching Strategy
- `main`: stable releases only, protected branch
- `dev`: integration branch for ongoing development
- `feature/<name>`: individual features and improvements  
- `fix/<issue>`: bug fixes
- `docs/<topic>`: documentation updates

### Setting Up Development Environment
```bash
# Clone and set up
git clone https://github.com/fern4ndomartins/kirsh.git
cd kirsh

# Install development dependencies
pip install pre-commit clang-format
pre-commit install

# Set up build environment
mkdir build && cd build
cmake -DCMAKE_BUILD_TYPE=Debug ..
make -j$(nproc)
```

### Before Committing
1. **Run tests**: `ctest --output-on-failure`
2. **Check formatting**: `clang-format` should run via pre-commit
3. **Update docs** if you changed user-facing behavior
4. **Write atomic commits**: one logical change per commit

## Pull Request Process

### Before Opening PR
- [ ] Fork the repository
- [ ] Create feature branch from `dev`
- [ ] Make focused, incremental commits
- [ ] Write/update tests for new functionality
- [ ] Update documentation if needed
- [ ] Ensure CI passes locally

### PR Description Template
```markdown
## Summary
Brief description of changes and motivation.

## Changes Made
- List key changes
- Include any breaking changes
- Note new dependencies

## Testing
- [ ] Unit tests added/updated
- [ ] Integration tests pass
- [ ] Manual testing performed

## Documentation
- [ ] Updated relevant docs
- [ ] Added code comments for complex logic

## Checklist
- [ ] Follows coding standards
- [ ] No merge conflicts with target branch
- [ ] CI checks pass
```

### Review Process
- All PRs require at least one review
- Address review feedback promptly
- Keep PR scope focused and reviewable
- Be open to suggestions and iteration

## Code Standards

### C++ Guidelines
- Follow C++17 standards
- Use RAII principles
- Prefer smart pointers over raw pointers
- Keep functions focused and testable
- Use meaningful variable names
- Add Doxygen comments for public APIs

### Python Guidelines  
- Follow PEP 8 style guide
- Use type hints where appropriate
- Write docstrings for public functions
- Keep bindings thin - logic should be in C++

### Testing
- Write unit tests for new functionality
- Include integration tests for cross-component features
- Use descriptive test names that explain what's being tested
- Mock external dependencies appropriately

## Documentation Standards
- Keep README concise and up-to-date
- Use MkDocs format for detailed documentation
- Include code examples in docs
- Update API reference when adding public interfaces

## Getting Help
- Check existing GitHub issues before creating new ones
- Use discussions for questions and design proposals  
- Join development chat (link in README) for real-time help
- Tag maintainers if you need guidance on architectural decisions

## Code of Conduct
- Be respectful and inclusive
- Focus on constructive feedback
- Help newcomers learn the codebase
- Celebrate contributions of all sizes

Thank you for contributing to Kirsh! 🚀
