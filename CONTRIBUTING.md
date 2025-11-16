# Contributing to Adafruit Metro M4 GPT

Thank you for your interest in contributing to this project! This repository serves as an educational resource demonstrating the capabilities of the Adafruit Metro M4 (SAMD51) microcontroller.

## How to Contribute

### Reporting Issues

If you encounter bugs or have questions:
1. Check existing issues to avoid duplicates
2. Create a new issue with a clear title and description
3. Include relevant code snippets and error messages
4. Specify your Arduino IDE version and board configuration

### Suggesting New Examples

We welcome new examples that demonstrate SAMD51 features:
1. Ensure the example is well-documented
2. Follow the existing code style and structure
3. Place the example in the appropriate category folder
4. Include a brief description of what the example demonstrates

### Submitting Pull Requests

1. **Fork the repository** and create a new branch for your contribution
2. **Follow the project structure**:
   ```
   examples/
   ├── random-generation/    # TRNG and random number examples
   ├── signal-processing/    # FFT and signal analysis
   ├── security-crypto/      # Cryptographic operations
   ├── complexity-analysis/  # Kolmogorov complexity
   ├── statistical-models/   # Monte Carlo, HMM, etc.
   └── rtc/                  # Real-time clock examples
   ```
3. **Code quality guidelines**:
   - Use clear, descriptive variable names
   - Add comments explaining complex operations
   - Include setup instructions in comments
   - Test on actual Metro M4 hardware when possible
4. **Documentation**:
   - Update README.md if adding new categories
   - Add detailed comments in your code
   - Document hardware requirements
   - Include expected output examples
5. **Commit messages**:
   - Use clear, concise commit messages
   - Describe what changed and why
   - Reference related issues if applicable

### Code Style

- Follow Arduino coding conventions
- Use 2-space indentation
- Keep lines under 100 characters when practical
- Add file headers with description and author info

### Example File Header Template

```cpp
/*
 * Example Name
 *
 * Description: Brief description of what this example demonstrates
 *
 * Hardware: Adafruit Metro M4 (SAMD51)
 *
 * Features demonstrated:
 * - Feature 1
 * - Feature 2
 *
 * Author: Your Name
 * Date: YYYY-MM-DD
 * License: MIT
 */
```

## Areas for Contribution

We're particularly interested in examples covering:

### High Priority
- DMA (Direct Memory Access) operations
- GMAC (Ethernet MAC) networking examples
- EVSYS (Event System) demonstrations
- Advanced ICM (Integrity Check Monitor) usage
- Power management and sleep modes
- USB device/host implementations

### Documentation
- Improving existing documentation
- Adding performance benchmarks
- Creating tutorial-style guides
- Translating documentation

### Testing & Validation
- Verifying examples on different board revisions
- Adding test cases
- Documenting edge cases and limitations

## Code Review Process

1. All contributions will be reviewed for:
   - Code quality and documentation
   - Hardware compatibility
   - Educational value
   - Security implications (especially for crypto examples)

2. Reviewers may request changes or improvements

3. Once approved, contributions will be merged

## Security Considerations

When contributing cryptographic or security-related examples:
- Clearly mark examples as educational/demonstration only
- Never implement custom cryptography without expert review
- Document any security limitations
- Use hardware features (TRNG, ICM) appropriately
- Include warnings about production use

## Questions?

Feel free to:
- Open an issue for questions
- Reach out to maintainers
- Check existing documentation in the `docs/` folder

## License

By contributing to this project, you agree that your contributions will be licensed under the MIT License.

---

Thank you for helping make this educational resource better!
