# Contributing to HyperSync Core

Thank you for your interest in contributing to HyperSync! This guide explains how to contribute to the **Core tier** (open source) of HyperSync.

---

## Table of Contents

1. [Code of Conduct](#code-of-conduct)
2. [What Can I Contribute?](#what-can-i-contribute)
3. [Core Tier Boundaries](#core-tier-boundaries)
4. [Development Setup](#development-setup)
5. [Contribution Workflow](#contribution-workflow)
6. [Tier Promotion Process](#tier-promotion-process)
7. [Style Guidelines](#style-guidelines)
8. [Testing Requirements](#testing-requirements)
9. [Documentation](#documentation)

---

## Code of Conduct

This project follows a Code of Conduct. By participating, you agree to:
- Be respectful and inclusive
- Welcome newcomers
- Focus on constructive feedback
- Prioritize the community's best interests

---

## What Can I Contribute?

### ✅ ACCEPTED Contributions (Core Tier)

**Operations & Algorithms**:
- O(n) complexity geometric operations
- Basic hyperbolic geometry primitives
- Core linear algebra operations (vector/matrix)
- Graph Laplacian implementations
- Simple geodesic computations
- Fréchet mean algorithms
- Basic Ricci curvature (Ollivier/Forman)
- Schwarzschild/Kerr geometry foundations

**Code Improvements**:
- Bug fixes for Core tier code
- Performance optimizations (maintaining O(n) complexity)
- Memory usage improvements
- Code clarity and refactoring

**Documentation**:
- API documentation
- Usage examples
- Tutorials and guides
- Architecture explanations
- Comment improvements

**Tools & Infrastructure**:
- Development tool enhancements
- Build system improvements
- Testing infrastructure
- CI/CD pipeline improvements

**Tests**:
- Unit tests for Core operations
- Integration tests
- Performance benchmarks
- Edge case coverage

### ❌ NOT ACCEPTED (Higher Tiers - Proprietary)

**Operations**:
- ML/AI-enhanced operations
- Quantum computing integrations
- Advanced curvature flow (O(n²)+)
- Distributed system features
- Enterprise scaling features
- Category theory implementations

**Components**:
- Full MOM (Machine Orchestration Manager)
- Full HAW (Human Agent Workspace)
- Full ASCIF (Ethics/Safety framework)
- Full MXFY (Make X For Y)
- ML-powered search in SDL
- Advanced orchestration in PCT

---

## Core Tier Boundaries

### Inclusion Criteria

For an operation to be Core tier, it must meet **ALL** of these criteria:

1. **Complexity**: O(n) or better (O(1), O(log n))
2. **Foundational**: Essential for basic HyperSync functionality
3. **No ML/AI**: No machine learning dependencies
4. **No Distribution**: No distributed system requirements
5. **Geometric**: Related to geometric/manifold computing (for AGUA, PCT, SDL)

### Exclusion Criteria

Operations are **NOT** Core tier if they:

1. Have O(n log n)+ complexity
2. Require machine learning models
3. Need distributed consensus
4. Are enterprise-specific features
5. Involve UI/UX components
6. Use quantum computing
7. Require blockchain integration

### Validation

Use the **Tier Filter Tool** to validate your changes:

```bash
cd HyperSync/build/current/tools/tier-filter
python filter.py --verify-tier ../../../your-changes --tier core
```

---

## Development Setup

### Prerequisites

- Python 3.7+
- Git
- C compiler (for C reference implementations)
- WSL 2 (if on Windows)

### Clone Repository

```bash
git clone https://github.com/emstar-en/HyperSync.git
cd HyperSync
```

### Project Structure

```
HyperSync/
├── components/          # Component implementations
├── specifications/      # STUNIR specifications
│   └── core/           # Core tier specs only
├── tools/              # Development tools
├── workspace/          # Development workspace
└── docs/               # Documentation
```

### Verify Core Tier Only

```bash
cd tools/tier-filter
python filter.py --verify-tier ../../ --tier core
```

---

## Contribution Workflow

### 1. Create an Issue

Before starting work:
1. Check existing issues: https://github.com/emstar-en/HyperSync/issues
2. Create new issue describing:
   - Problem or feature
   - Proposed solution
   - Tier compliance (Core tier only)
   - Complexity analysis (must be O(n) or better)

### 2. Fork and Branch

```bash
# Fork on GitHub, then:
git clone https://github.com/YOUR-USERNAME/HyperSync.git
cd HyperSync
git checkout -b feature/your-feature-name
```

Branch naming:
- `feature/` - New features
- `fix/` - Bug fixes
- `docs/` - Documentation
- `perf/` - Performance improvements

### 3. Make Changes

**For Specifications**:
- Add to `specifications/core/`
- Include `"tier": "core"` in metadata
- Document complexity: `"complexity": "O(n)"`
- Add license: `"license": "Apache-2.0"`

**For Component Code**:
- Add to appropriate component subdirectory
- For partial components (AGUA, PCT, SDL):
  - Add to `specs/core/` or `reference/core/`
  - Update component `meta.json` with operation in `licensing.core_operations`

**For Tools**:
- All development tools are Core tier
- Follow existing tool structure

### 4. Add Tests

All contributions must include tests:

```python
# Example test structure
def test_frechet_mean_basic():
    """Test Fréchet mean on simple point set"""
    points = [...]
    result = frechet_mean(points)
    assert_close(result, expected)
    assert complexity_is_linear(frechet_mean)
```

### 5. Update Documentation

- Update relevant README files
- Add docstrings to functions
- Update API documentation
- Add usage examples

### 6. Verify Tier Compliance

```bash
# Validate your changes
cd tools/tier-filter
python filter.py --verify-tier ../../ --tier core

# Should output: ✅ Validation passed
```

### 7. Commit Changes

```bash
git add .
git commit -m "Add frechet_mean operation for point clouds

- Implements O(n) Riemannian center of mass
- Includes tests for hyperbolic space
- Adds documentation and examples
- Tier: Core (O(n) complexity)

Fixes #123"
```

Commit message format:
```
<type>: <short summary>

<detailed description>
- Bullet points
- Complexity analysis
- Tier information

Fixes #<issue-number>
```

Types: `feat`, `fix`, `docs`, `perf`, `refactor`, `test`, `chore`

### 8. Push and Create PR

```bash
git push origin feature/your-feature-name
```

Create Pull Request on GitHub with:
- Clear description
- Link to issue
- Tier compliance statement
- Complexity analysis
- Test results

---

## Tier Promotion Process

### Promoting Operations from Basic → Core

If you believe an operation should be promoted to Core tier:

#### 1. Create Promotion Proposal Issue

Include:
- **Operation name and current tier**
- **Complexity analysis**: Proof it's O(n) or better
- **Foundational nature**: Why it's essential
- **Dependencies**: Show no Basic+ dependencies
- **Use cases**: Demonstrate broad utility
- **Performance data**: Benchmarks

#### 2. Community Review

The proposal will be reviewed by:
- Core maintainers
- Community members
- Architecture team

Review criteria:
- ✅ Complexity is genuinely O(n) or better
- ✅ Operation is truly foundational
- ✅ No dependencies on higher tiers
- ✅ Broad community benefit
- ✅ Doesn't compromise higher tier value

#### 3. Architecture Review

If community approves:
- Architecture team reviews implementation
- Validates complexity claims
- Checks for tier boundary violations
- Ensures no proprietary dependencies

#### 4. Approval and Migration

If approved:
- Operation moved to `specifications/core/`
- Documentation updated
- Tests validated
- Added to `CORE_TIER_PROMOTIONS.md`
- Released in next Core tier version

**Timeline**: 2-4 weeks for full review process

---

## Style Guidelines

### Python Code

```python
def operation_name(param1: Type1, param2: Type2) -> ReturnType:
    """
    Brief description.
    
    Complexity: O(n)
    Tier: Core
    
    Args:
        param1: Description
        param2: Description
        
    Returns:
        Description
        
    Examples:
        >>> operation_name(arg1, arg2)
        expected_result
    """
    pass
```

**Standards**:
- Follow PEP 8
- Type hints required
- Docstrings required
- Max line length: 100 characters
- Use descriptive variable names

### C Code

```c
/**
 * Brief description.
 * 
 * Complexity: O(n)
 * Tier: Core
 * 
 * @param param1 Description
 * @param param2 Description
 * @return Description
 */
ReturnType operation_name(Type1 param1, Type2 param2) {
    // Implementation
}
```

**Standards**:
- Follow K&R style
- Doxygen comments
- No global variables
- Const-correct

### JSON Specifications

```json
{
  "metadata": {
    "function_name": "operation_name",
    "tier": "core",
    "complexity": "O(n)",
    "license": "Apache-2.0",
    "component": "agua",
    "version": "1.0.0"
  },
  "description": "Brief description",
  "inputs": [...],
  "outputs": [...],
  "examples": [...]
}
```

---

## Testing Requirements

### Unit Tests

**Required**:
- Test basic functionality
- Test edge cases
- Test error handling
- Test with different input sizes

**Example**:
```python
def test_geodesic_distance():
    # Basic case
    assert geodesic_distance(p1, p2) == expected
    
    # Edge case: same point
    assert geodesic_distance(p1, p1) == 0
    
    # Symmetry
    assert geodesic_distance(p1, p2) == geodesic_distance(p2, p1)
    
    # Complexity verification
    assert_complexity_is_linear(geodesic_distance)
```

### Performance Tests

**Required for new operations**:
```python
def test_performance():
    sizes = [100, 1000, 10000, 100000]
    times = []
    
    for n in sizes:
        data = generate_test_data(n)
        start = time.time()
        operation(data)
        times.append(time.time() - start)
    
    # Verify O(n) scaling
    assert_linear_scaling(sizes, times)
```

### Integration Tests

Test interaction with other Core tier operations:
```python
def test_integration():
    # Use multiple operations together
    points = [...]
    center = frechet_mean(points)
    distances = [geodesic_distance(p, center) for p in points]
    # Verify expected behavior
```

---

## Documentation

### API Documentation

All public functions must be documented:
- Brief description
- Complexity analysis
- Tier assignment
- Parameter descriptions
- Return value description
- Usage examples
- Error conditions

### Examples

Add examples to `examples/` directory:
```
examples/
├── geodesic-operations/
│   ├── README.md
│   ├── basic-usage.py
│   └── advanced-usage.py
└── frechet-mean/
    ├── README.md
    └── point-clouds.py
```

### Tutorials

Longer-form documentation:
- Explain concepts
- Provide context
- Multiple examples
- Common pitfalls
- Best practices

---

## Review Process

### PR Review Checklist

Before submitting, ensure:
- [ ] Code follows style guidelines
- [ ] All tests pass
- [ ] Tier validation passes
- [ ] Documentation updated
- [ ] Examples added
- [ ] Complexity verified
- [ ] No proprietary dependencies
- [ ] Commit messages clear
- [ ] PR description complete

### Review Timeline

- **Initial review**: 2-3 days
- **Feedback cycles**: 1-2 days per cycle
- **Final approval**: 1-2 days
- **Merge**: After all checks pass

---

## Questions?

- **GitHub Issues**: https://github.com/emstar-en/HyperSync/issues
- **Discussions**: https://github.com/emstar-en/HyperSync/discussions
- **Email**: opensource@hypersync.ai

---

## License

By contributing to HyperSync Core, you agree that your contributions will be licensed under the Apache License 2.0.

See [LICENSE](LICENSE) for full license text.

---

**Thank you for contributing to HyperSync!** 🎉
