# DOCUMENTATION RULES

> **REFERENCE DOCUMENT** (not sacred, can be updated)
> Documentation standards

---

## Code Documentation

### Docstrings (Python)
```python
def parse_xml(content: str) -> dict:
    """
    Parse XML content and return structured data.
    
    Args:
        content: Raw XML string
    
    Returns:
        dict: Parsed XML as dictionary
    
    Raises:
        ValueError: If XML is malformed
    """
    pass
```

### JSDoc (TypeScript)
```typescript
/**
 * Parse XML content and return structured data.
 * 
 * @param {string} content - Raw XML string
 * @returns {Object} Parsed XML as object
 * @throws {Error} If XML is malformed
 */
function parseXml(content: string): object {
    // ...
}
```

---

## Project Documentation

### README
- Project description
- Quick start guide
- Installation instructions
- Link to full docs

### API Documentation
- Endpoint descriptions
- Request/response examples
- Error codes
- Authentication

### Architecture Documentation
- System design
- Data flow diagrams
- Component interactions
- Technology choices (link to ADRs)

---

EOF: 2026-06-30
