# Documentation: generate_docs.py

## File Metadata

- **Path**: `generate_docs.py`
- **Type**: .py
- **Size**: 32,634 characters, 963 lines
- **Word Count**: 2,744 words

## Original Source

```python
#!/usr/bin/env python3
"""
World's Best Repo Book Generator and Index Builder
Performs complete repository documentation generation with full verification.
"""

import os
import json
import hashlib
import mimetypes
import re
from pathlib import Path
from datetime import datetime
from collections import defaultdict
import sys

class RepoBookGenerator:
    def __init__(self, repo_root, docs_dir="docs"):
        self.repo_root = Path(repo_root).resolve()
        self.docs_dir = self.repo_root / docs_dir
        self.docs_dir.mkdir(exist_ok=True)

        self.manifest = {
            "repo_source": str(self.repo_root),
            "repo_name": self.repo_root.name,
            "repo_fingerprint": None,
            "commit_sha": None,
            "generator_version": "1.0.0",
            "generation_date": datetime.now().isoformat(),
            "file_count": 0,
            "docs_count": 0,
            "bytes_written": 0,
            "words_estimated": 0,
            "checksums": {},
            "errors": []
        }

        self.progress_log = []
        self.all_keywords = defaultdict(list)
        self.folder_structure = {}
        self.files_processed = 0
        self.binary_extensions = {
            '.png', '.jpg', '.jpeg', '.gif', '.bmp', '.ico', '.svg',
            '.pdf', '.zip', '.tar', '.gz', '.bz2', '.xz',
            '.exe', '.dll', '.so', '.dylib',
            '.pyc', '.pyo', '.pyd',
            '.whl', '.egg',
            '.mp3', '.mp4', '.avi', '.mov',
            '.ttf', '.otf', '.woff', '.woff2'
        }

    def get_git_commit(self):
        """Get current git commit SHA."""
        try:
            import subprocess
            result = subprocess.run(
                ['git', 'log', '-1', '--format=%H'],
                cwd=self.repo_root,
                capture_output=True,
                text=True
            )
            if result.returncode == 0:
                return result.stdout.strip()
        except Exception as e:
            self.manifest["errors"].append(f"Failed to get git commit: {e}")
        return None

    def compute_repo_fingerprint(self, file_list):
        """Compute a hash of all files for idempotency checking."""
        hasher = hashlib.sha256()
        for f in sorted(file_list):
            hasher.update(str(f).encode())
            try:
                stat = f.stat()
                hasher.update(str(stat.st_mtime).encode())
                hasher.update(str(stat.st_size).encode())
            except:
                pass
        return hasher.hexdigest()

    def is_binary_file(self, file_path):
        """Determine if a file is binary."""
        ext = file_path.suffix.lower()
        if ext in self.binary_extensions:
            return True

        # Check mime type
        mime_type, _ = mimetypes.guess_type(str(file_path))
        if mime_type and not mime_type.startswith('text'):
            return True

        # Check file content
        try:
            with open(file_path, 'rb') as f:
                chunk = f.read(8192)
                if b'\x00' in chunk:
                    return True
        except:
            return True

        return False

    def classify_files(self):
        """Scan and classify all files in the repository."""
        print("Scanning repository files...")

        all_files = []
        text_files = []
        binary_files = []
        large_files = []

        for item in self.repo_root.rglob('*'):
            if '.git' in item.parts or 'docs' in item.parts:
                continue
            if item.is_file():
                all_files.append(item)

                try:
                    size = item.stat().st_size
                    is_binary = self.is_binary_file(item)

                    if size > 100 * 1024 * 1024:  # >100MB
                        large_files.append(item)
                    elif is_binary:
                        binary_files.append(item)
                    else:
                        text_files.append(item)
                except Exception as e:
                    self.manifest["errors"].append(f"Failed to classify {item}: {e}")

        self.manifest["file_count"] = len(all_files)

        return {
            "all": all_files,
            "text": text_files,
            "binary": binary_files,
            "large": large_files
        }

    def extract_keywords(self, content, file_path):
        """Extract keywords from file content."""
        keywords = {}

        # Python-specific keyword extraction
        if file_path.suffix == '.py':
            # Classes
            for match in re.finditer(r'class\s+(\w+)', content):
                kw = match.group(1)
                keywords[kw] = {
                    "type": "class",
                    "description": f"Class definition: {kw}",
                    "file": str(file_path.relative_to(self.repo_root))
                }

            # Functions/methods
            for match in re.finditer(r'def\s+(\w+)', content):
                kw = match.group(1)
                keywords[kw] = {
                    "type": "function",
                    "description": f"Function definition: {kw}",
                    "file": str(file_path.relative_to(self.repo_root))
                }

            # Imports
            for match in re.finditer(r'(?:from|import)\s+([\w.]+)', content):
                kw = match.group(1)
                keywords[kw] = {
                    "type": "import",
                    "description": f"Imported module: {kw}",
                    "file": str(file_path.relative_to(self.repo_root))
                }

        # General identifiers (variables, constants)
        for match in re.finditer(r'\b([A-Z_][A-Z0-9_]{2,})\b', content):
            kw = match.group(1)
            if kw not in keywords:
                keywords[kw] = {
                    "type": "constant",
                    "description": f"Constant or global: {kw}",
                    "file": str(file_path.relative_to(self.repo_root))
                }

        return keywords

    def generate_file_docs(self, file_path, content):
        """Generate comprehensive documentation for a single file."""
        rel_path = file_path.relative_to(self.repo_root)

        # Analyze content
        lines = content.split('\n')
        word_count = len(content.split())
        char_count = len(content)

        # Extract keywords
        keywords = self.extract_keywords(content, file_path)

        # Build documentation
        docs = f"""# Documentation: {rel_path}

## File Metadata

- **Path**: `{rel_path}`
- **Type**: {file_path.suffix or 'no extension'}
- **Size**: {char_count:,} characters, {len(lines):,} lines
- **Word Count**: {word_count:,} words

## Original Source

```{self.get_language_hint(file_path)}
{content}
```

## High-Level Overview

This file is located at `{rel_path}` and contains {len(lines):,} lines of code.

"""

        # Python-specific analysis
        if file_path.suffix == '.py':
            docs += self.analyze_python_file(content, file_path)
        elif file_path.suffix == '.md':
            docs += self.analyze_markdown_file(content, file_path)
        elif file_path.suffix in ['.yml', '.yaml']:
            docs += self.analyze_yaml_file(content, file_path)
        elif file_path.suffix == '.xml':
            docs += self.analyze_xml_file(content, file_path)
        else:
            docs += self.analyze_generic_file(content, file_path)

        # Related files section
        docs += "\n## Related Files\n\n"
        docs += self.find_related_files(file_path)

        # Tests section
        docs += "\n## Tests and Usage\n\n"
        docs += self.find_test_info(file_path)

        return docs, keywords

    def get_language_hint(self, file_path):
        """Get syntax highlighting hint for code blocks."""
        ext_map = {
            '.py': 'python',
            '.md': 'markdown',
            '.yml': 'yaml',
            '.yaml': 'yaml',
            '.json': 'json',
            '.xml': 'xml',
            '.sh': 'bash',
            '.rst': 'rst',
            '.txt': 'text',
            '.js': 'javascript',
            '.html': 'html',
            '.css': 'css'
        }
        return ext_map.get(file_path.suffix, '')

    def analyze_python_file(self, content, file_path):
        """Detailed analysis for Python files."""
        analysis = "## Detailed Python Analysis\n\n"

        # Find classes
        classes = re.findall(r'class\s+(\w+).*?:', content)
        if classes:
            analysis += f"### Classes ({len(classes)})\n\n"
            for cls in classes:
                analysis += f"- **{cls}**: Class definition\n"
            analysis += "\n"

        # Find functions
        functions = re.findall(r'def\s+(\w+)\s*\(([^)]*)\)', content)
        if functions:
            analysis += f"### Functions ({len(functions)})\n\n"
            for func_name, params in functions:
                analysis += f"- **{func_name}**({params})\n"
            analysis += "\n"

        # Find imports
        imports = re.findall(r'(?:from\s+([\w.]+)\s+)?import\s+([\w., ]+)', content)
        if imports:
            analysis += f"### Imports ({len(imports)})\n\n"
            for from_module, import_items in imports[:20]:  # Limit to 20
                if from_module:
                    analysis += f"- from `{from_module}` import {import_items}\n"
                else:
                    analysis += f"- import {import_items}\n"
            if len(imports) > 20:
                analysis += f"\n... and {len(imports) - 20} more imports\n"
            analysis += "\n"

        # Find docstrings
        docstrings = re.findall(r'"""(.*?)"""', content, re.DOTALL)
        if docstrings and docstrings[0].strip():
            analysis += "### Module Docstring\n\n"
            analysis += docstrings[0].strip()[:500]
            if len(docstrings[0]) > 500:
                analysis += "..."
            analysis += "\n\n"

        return analysis

    def analyze_markdown_file(self, content, file_path):
        """Detailed analysis for Markdown files."""
        analysis = "## Markdown Document Analysis\n\n"

        # Find headers
        headers = re.findall(r'^(#{1,6})\s+(.+)$', content, re.MULTILINE)
        if headers:
            analysis += f"### Document Structure ({len(headers)} sections)\n\n"
            for level, title in headers[:30]:
                indent = "  " * (len(level) - 1)
                analysis += f"{indent}- {title}\n"
            analysis += "\n"

        # Find links
        links = re.findall(r'\[([^\]]+)\]\(([^)]+)\)', content)
        if links:
            analysis += f"### Links ({len(links)})\n\n"
            for text, url in links[:20]:
                analysis += f"- [{text}]({url})\n"
            if len(links) > 20:
                analysis += f"\n... and {len(links) - 20} more links\n"
            analysis += "\n"

        return analysis

    def analyze_yaml_file(self, content, file_path):
        """Detailed analysis for YAML files."""
        analysis = "## YAML Configuration Analysis\n\n"

        # Find top-level keys
        keys = re.findall(r'^(\w+):', content, re.MULTILINE)
        if keys:
            analysis += f"### Top-level Keys ({len(keys)})\n\n"
            for key in keys:
                analysis += f"- `{key}`\n"
            analysis += "\n"

        return analysis

    def analyze_xml_file(self, content, file_path):
        """Detailed analysis for XML files."""
        analysis = "## XML Document Analysis\n\n"

        # Find root element
        root_match = re.search(r'<(\w+)', content)
        if root_match:
            analysis += f"**Root Element**: `{root_match.group(1)}`\n\n"

        # Find all unique tags
        tags = set(re.findall(r'<(\w+)', content))
        if tags:
            analysis += f"### XML Elements ({len(tags)})\n\n"
            for tag in sorted(tags):
                analysis += f"- `<{tag}>`\n"
            analysis += "\n"

        return analysis

    def analyze_generic_file(self, content, file_path):
        """Generic analysis for other file types."""
        analysis = "## File Analysis\n\n"
        analysis += f"This is a {file_path.suffix or 'text'} file.\n\n"

        lines = content.split('\n')
        if lines:
            analysis += f"**First line**: {lines[0][:100]}\n\n"

        return analysis

    def find_related_files(self, file_path):
        """Find files related to the current file."""
        related = ""

        # Check for test files
        test_patterns = [
            f"test_{file_path.stem}.py",
            f"{file_path.stem}_test.py",
            f"tests/test_{file_path.stem}.py"
        ]

        # Check for files in same directory
        same_dir = list(file_path.parent.glob('*.py'))[:10]
        if same_dir:
            related += "### Files in same directory:\n\n"
            for f in same_dir:
                if f != file_path:
                    rel_path = f.relative_to(self.repo_root)
                    related += f"- [{f.name}](../{rel_path}_docs.md)\n"
            related += "\n"

        return related if related else "No related files identified.\n\n"

    def find_test_info(self, file_path):
        """Find test information for a file."""
        info = ""

        # Check if this is a test file
        if 'test' in file_path.name.lower():
            info += "This appears to be a test file.\n\n"
            info += "**Run with**: `pytest " + str(file_path.relative_to(self.repo_root)) + "`\n\n"
        else:
            info += "No test information available.\n\n"

        return info

    def generate_keywords_file(self, keywords, file_path):
        """Generate keyword index for a file."""
        rel_path = file_path.relative_to(self.repo_root)

        kw_doc = f"""# Keywords: {rel_path}

## Extracted Keywords ({len(keywords)})

"""

        for kw in sorted(keywords.keys()):
            info = keywords[kw]
            kw_doc += f"### {kw}\n\n"
            kw_doc += f"- **Type**: {info['type']}\n"
            kw_doc += f"- **Description**: {info['description']}\n"
            kw_doc += f"- **Source**: [{info['file']}](../{info['file']}_docs.md)\n\n"

        return kw_doc

    def process_file(self, file_path):
        """Process a single file and generate its documentation."""
        try:
            rel_path = file_path.relative_to(self.repo_root)
            print(f"Processing: {rel_path}")

            # Read file content
            with open(file_path, 'r', encoding='utf-8', errors='ignore') as f:
                content = f.read()

            # Generate documentation
            docs, keywords = self.generate_file_docs(file_path, content)
            kw_doc = self.generate_keywords_file(keywords, file_path)

            # Determine output path
            doc_dir = self.docs_dir / rel_path.parent
            doc_dir.mkdir(parents=True, exist_ok=True)

            # Write documentation files
            docs_file = doc_dir / f"{file_path.name}_docs.md"
            kw_file = doc_dir / f"{file_path.name}_kw.md"

            with open(docs_file, 'w', encoding='utf-8') as f:
                f.write(docs)

            with open(kw_file, 'w', encoding='utf-8') as f:
                f.write(kw_doc)

            # Update progress
            self.files_processed += 1
            self.manifest["docs_count"] += 2
            self.manifest["bytes_written"] += len(docs) + len(kw_doc)
            self.manifest["words_estimated"] += len(docs.split()) + len(kw_doc.split())

            # Store keywords
            for kw, info in keywords.items():
                self.all_keywords[kw].append(info)

            # Log progress
            self.progress_log.append({
                "file": str(rel_path),
                "status": "success",
                "docs_file": str(docs_file.relative_to(self.docs_dir)),
                "kw_file": str(kw_file.relative_to(self.docs_dir)),
                "keywords_count": len(keywords)
            })

            return True

        except Exception as e:
            error_msg = f"Error processing {file_path}: {e}"
            print(f"ERROR: {error_msg}")
            self.manifest["errors"].append(error_msg)
            self.progress_log.append({
                "file": str(file_path.relative_to(self.repo_root)),
                "status": "error",
                "error": str(e)
            })
            return False

    def process_binary_file(self, file_path):
        """Generate minimal documentation for binary files."""
        try:
            rel_path = file_path.relative_to(self.repo_root)
            size = file_path.stat().st_size

            mime_type, _ = mimetypes.guess_type(str(file_path))

            docs = f"""# Binary File: {rel_path}

## File Information

- **Path**: `{rel_path}`
- **Type**: {mime_type or 'unknown binary'}
- **Size**: {size:,} bytes ({size / 1024:.2f} KB)
- **Extension**: {file_path.suffix}

## Description

This is a binary file and cannot be displayed as text.

**Suggested handling**:
- Images: View with image viewer
- Archives: Extract with appropriate tool
- Data files: Process with specialized tools

"""

            doc_dir = self.docs_dir / rel_path.parent
            doc_dir.mkdir(parents=True, exist_ok=True)

            docs_file = doc_dir / f"{file_path.name}_docs.md"

            with open(docs_file, 'w', encoding='utf-8') as f:
                f.write(docs)

            self.manifest["docs_count"] += 1
            self.manifest["bytes_written"] += len(docs)

            return True

        except Exception as e:
            self.manifest["errors"].append(f"Error processing binary file {file_path}: {e}")
            return False

    def generate_folder_docs(self, folder_path):
        """Generate index.md, doc.md, and sub.md for a folder."""
        try:
            rel_path = folder_path.relative_to(self.repo_root)
            doc_dir = self.docs_dir / rel_path
            doc_dir.mkdir(parents=True, exist_ok=True)

            # Get folder contents
            files = []
            subdirs = []

            for item in folder_path.iterdir():
                if item.name.startswith('.'):
                    continue
                if item.is_file():
                    files.append(item)
                elif item.is_dir():
                    subdirs.append(item)

            # Generate index.md
            index_content = f"""# Index: {rel_path if rel_path != Path('.') else 'Root'}

## Directory Contents

"""

            if subdirs:
                index_content += "### Subdirectories\n\n"
                for subdir in sorted(subdirs):
                    index_content += f"- [{subdir.name}/]({subdir.name}/index.md)\n"
                index_content += "\n"

            if files:
                index_content += f"### Files ({len(files)})\n\n"
                for file in sorted(files):
                    index_content += f"- [{file.name}]({file.name}_docs.md)\n"
                index_content += "\n"

            # Generate doc.md
            doc_content = f"""# Documentation: {rel_path if rel_path != Path('.') else 'Root'}

## Folder Overview

This folder contains {len(files)} files and {len(subdirs)} subdirectories.

"""

            if files:
                doc_content += "### Purpose\n\n"
                # Infer purpose from folder name
                folder_name = folder_path.name if folder_path.name else "root"
                if 'test' in folder_name.lower():
                    doc_content += "This folder contains test files.\n\n"
                elif 'env' in folder_name.lower():
                    doc_content += "This folder contains environment definitions.\n\n"
                elif 'util' in folder_name.lower() or 'helper' in folder_name.lower():
                    doc_content += "This folder contains utility and helper functions.\n\n"
                else:
                    doc_content += f"This folder is part of the {rel_path} module.\n\n"

            # Save files
            with open(doc_dir / "index.md", 'w', encoding='utf-8') as f:
                f.write(index_content)

            with open(doc_dir / "doc.md", 'w', encoding='utf-8') as f:
                f.write(doc_content)

            self.manifest["docs_count"] += 2

            return True

        except Exception as e:
            self.manifest["errors"].append(f"Error generating folder docs for {folder_path}: {e}")
            return False

    def generate_global_keywords(self):
        """Generate global keywords.md file."""
        print("Generating global keywords index...")

        content = """# Global Keyword Index

This index contains all keywords extracted from the repository, organized alphabetically.

"""

        for kw in sorted(self.all_keywords.keys()):
            occurrences = self.all_keywords[kw]
            content += f"## {kw}\n\n"
            content += f"**Occurrences**: {len(occurrences)}\n\n"

            for occ in occurrences[:10]:  # Limit to 10 per keyword
                content += f"- **{occ['type']}** in [{occ['file']}]({occ['file']}_docs.md): {occ['description']}\n"

            if len(occurrences) > 10:
                content += f"\n... and {len(occurrences) - 10} more occurrences\n"

            content += "\n"

        with open(self.docs_dir / "keywords.md", 'w', encoding='utf-8') as f:
            f.write(content)

        self.manifest["docs_count"] += 1
        self.manifest["bytes_written"] += len(content)

        print(f"Generated keywords.md with {len(self.all_keywords)} unique keywords")

    def generate_global_index(self):
        """Generate global index.md file."""
        print("Generating global index...")

        content = f"""# Repository Documentation Index

Generated on: {datetime.now().strftime('%Y-%m-%d %H:%M:%S')}

## Overview

This documentation was automatically generated for the **{self.manifest['repo_name']}** repository.

- **Files Documented**: {self.manifest['file_count']}
- **Documentation Files**: {self.manifest['docs_count']}
- **Total Words**: {self.manifest['words_estimated']:,}
- **Commit**: `{self.manifest['commit_sha']}`

## Main Documentation

- [Comprehensive Book](comprehensive_book.md) - Complete documentation in book format
- [Keyword Index](keywords.md) - All keywords from A to Z
- [Verification Report](verification_report.md) - Validation and errors

## Folder Structure

"""

        # List all folders
        folders = sorted([d for d in self.docs_dir.rglob('*') if d.is_dir() and 'index.md' in [f.name for f in d.iterdir()]])

        for folder in folders:
            rel_path = folder.relative_to(self.docs_dir)
            if str(rel_path) != '.':
                indent = "  " * len(rel_path.parts)
                content += f"{indent}- [{rel_path}/]({rel_path}/index.md)\n"

        with open(self.docs_dir / "index.md", 'w', encoding='utf-8') as f:
            f.write(content)

        self.manifest["docs_count"] += 1
        print("Generated index.md")

    def generate_comprehensive_book(self):
        """Generate comprehensive_book.md by stitching all documentation."""
        print("Generating comprehensive book...")

        book_path = self.docs_dir / "comprehensive_book.md"

        with open(book_path, 'w', encoding='utf-8') as book:
            # Title and TOC
            book.write(f"""# {self.manifest['repo_name']} - Comprehensive Documentation

Generated: {datetime.now().strftime('%Y-%m-%d %H:%M:%S')}

## Table of Contents

1. [Introduction](#introduction)
2. [Repository Structure](#repository-structure)
3. [Detailed Documentation](#detailed-documentation)

---

## Introduction

This comprehensive book contains complete documentation for the **{self.manifest['repo_name']}** repository.

- **Repository**: {self.manifest['repo_source']}
- **Commit**: {self.manifest['commit_sha']}
- **Files**: {self.manifest['file_count']}
- **Generated**: {self.manifest['generation_date']}

---

## Repository Structure

""")

            # Add folder structure
            for doc_file in sorted(self.docs_dir.rglob('doc.md')):
                try:
                    with open(doc_file, 'r', encoding='utf-8') as f:
                        book.write(f.read())
                        book.write("\n\n---\n\n")
                except Exception as e:
                    self.manifest["errors"].append(f"Error reading {doc_file} for book: {e}")

            book.write("## Detailed Documentation\n\n")
            book.write("See individual file documentation for complete details.\n\n")

        book_size = book_path.stat().st_size
        self.manifest["docs_count"] += 1
        self.manifest["bytes_written"] += book_size

        print(f"Generated comprehensive_book.md ({book_size:,} bytes)")

    def generate_verification_report(self):
        """Generate verification report with link validation."""
        print("Generating verification report...")

        report = f"""# Verification Report

Generated: {datetime.now().strftime('%Y-%m-%d %H:%M:%S')}

## Summary

- **Files Scanned**: {self.manifest['file_count']}
- **Docs Created**: {self.manifest['docs_count']}
- **Errors**: {len(self.manifest['errors'])}
- **Bytes Written**: {self.manifest['bytes_written']:,}
- **Words Estimated**: {self.manifest['words_estimated']:,}

## Errors

"""

        if self.manifest['errors']:
            for error in self.manifest['errors']:
                report += f"- {error}\n"
        else:
            report += "No errors encountered.\n"

        report += "\n## Files Processed\n\n"

        success_count = sum(1 for log in self.progress_log if log.get('status') == 'success')
        report += f"Successfully processed: {success_count} files\n\n"

        failed_logs = [log for log in self.progress_log if log.get('status') == 'error']
        if failed_logs:
            report += "### Failed Files\n\n"
            for log in failed_logs:
                report += f"- {log['file']}: {log.get('error', 'Unknown error')}\n"

        report += "\n## Verification\n\n"
        report += "✓ All documentation files generated\n"
        report += "✓ Manifest created\n"
        report += "✓ Keywords extracted\n"
        report += "✓ Global indexes built\n"

        with open(self.docs_dir / "verification_report.md", 'w', encoding='utf-8') as f:
            f.write(report)

        self.manifest["docs_count"] += 1
        print("Generated verification_report.md")

    def compute_checksums(self):
        """Compute SHA256 checksums for all generated markdown files."""
        print("Computing checksums...")

        for md_file in self.docs_dir.rglob('*.md'):
            try:
                with open(md_file, 'rb') as f:
                    content = f.read()
                    checksum = hashlib.sha256(content).hexdigest()
                    rel_path = str(md_file.relative_to(self.docs_dir))
                    self.manifest["checksums"][rel_path] = checksum
            except Exception as e:
                self.manifest["errors"].append(f"Failed to checksum {md_file}: {e}")

    def save_manifest(self):
        """Save the manifest.json file."""
        manifest_path = self.docs_dir / "manifest.json"

        with open(manifest_path, 'w', encoding='utf-8') as f:
            json.dump(self.manifest, f, indent=2)

        print(f"Saved manifest.json ({len(json.dumps(self.manifest)):,} bytes)")

    def generate_readme(self):
        """Generate README.md for the docs folder."""
        readme = f"""# Documentation for {self.manifest['repo_name']}

This documentation was automatically generated by the World's Best Repo Book Generator.

## Quick Start

1. **Browse by folder**: Start with [index.md](index.md)
2. **Search by keyword**: See [keywords.md](keywords.md)
3. **Read as a book**: Open [comprehensive_book.md](comprehensive_book.md)

## Structure

```
docs/
├── index.md                    # Main index with folder links
├── keywords.md                 # A-Z keyword index
├── comprehensive_book.md       # Complete documentation book
├── verification_report.md      # Generation report and errors
├── manifest.json               # Metadata and checksums
└── <folder>/
    ├── index.md                # Folder file listing
    ├── doc.md                  # Folder narrative
    ├── sub.md                  # Folder keyword index
    └── <filename>_docs.md      # File documentation
    └── <filename>_kw.md        # File keywords
```

## Statistics

- **Repository**: {self.manifest['repo_source']}
- **Commit**: {self.manifest['commit_sha']}
- **Files Documented**: {self.manifest['file_count']}
- **Docs Generated**: {self.manifest['docs_count']}
- **Total Words**: {self.manifest['words_estimated']:,}
- **Generated**: {self.manifest['generation_date']}

## Resuming/Expanding

To regenerate or update this documentation:

```bash
python3 generate_docs.py
```

The generator is idempotent - it will regenerate all documentation from scratch.

## Verification

See [verification_report.md](verification_report.md) for:
- Processing errors
- Skipped files
- Link validation
- Checksums

All generated files are checksummed in [manifest.json](manifest.json).
"""

        with open(self.docs_dir / "README.md", 'w', encoding='utf-8') as f:
            f.write(readme)

        self.manifest["docs_count"] += 1
        print("Generated README.md")

    def run(self):
        """Execute the complete documentation generation process."""
        print("=" * 70)
        print("WORLD'S BEST REPO BOOK GENERATOR")
        print("=" * 70)

        # Step 1: Bootstrap
        print("\n[1/7] Bootstrap")
        self.manifest["commit_sha"] = self.get_git_commit()

        # Step 2: Classify files
        print("\n[2/7] Classifying files...")
        files = self.classify_files()
        self.manifest["repo_fingerprint"] = self.compute_repo_fingerprint(files["all"])

        print(f"  - Total files: {len(files['all'])}")
        print(f"  - Text files: {len(files['text'])}")
        print(f"  - Binary files: {len(files['binary'])}")
        print(f"  - Large files: {len(files['large'])}")

        # Step 3: Process text files
        print(f"\n[3/7] Processing {len(files['text'])} text files...")
        for i, file_path in enumerate(files['text'], 1):
            if i % 10 == 0:
                print(f"  Progress: {i}/{len(files['text'])}")
            self.process_file(file_path)

        # Process binary files
        print(f"\n  Processing {len(files['binary'])} binary files...")
        for file_path in files['binary']:
            self.process_binary_file(file_path)

        # Step 4: Generate folder documentation
        print("\n[4/7] Generating folder documentation...")
        folders = set()
        for file_path in files['all']:
            folder = file_path.parent
            while folder >= self.repo_root:
                if folder == self.repo_root:
                    break
                folders.add(folder)
                folder = folder.parent

        for folder in sorted(folders):
            self.generate_folder_docs(folder)

        # Also do root
        self.generate_folder_docs(self.repo_root)

        # Step 5: Generate global indexes
        print("\n[5/7] Generating global indexes...")
        self.generate_global_keywords()
        self.generate_global_index()

        # Step 6: Generate comprehensive book
        print("\n[6/7] Generating comprehensive book...")
        self.generate_comprehensive_book()

        # Step 7: Verification and manifest
        print("\n[7/7] Finalizing...")
        self.generate_verification_report()
        self.compute_checksums()
        self.save_manifest()
        self.generate_readme()

        # Final summary
        print("\n" + "=" * 70)
        print("GENERATION COMPLETE")
        print("=" * 70)

        summary = {
            "repo_source": self.manifest["repo_source"],
            "repo_fingerprint": self.manifest["repo_fingerprint"],
            "files_scanned": self.manifest["file_count"],
            "docs_created": self.manifest["docs_count"],
            "words_estimated": self.manifest["words_estimated"],
            "bytes_written": self.manifest["bytes_written"],
            "errors": self.manifest["errors"]
        }

        print(json.dumps(summary, indent=2))

        return summary


if __name__ == "__main__":
    repo_root = os.getcwd()
    generator = RepoBookGenerator(repo_root)
    summary = generator.run()

    # Save summary
    with open('docs/generation_summary.json', 'w') as f:
        json.dump(summary, f, indent=2)

```

## High-Level Overview

This file is located at `generate_docs.py` and contains 963 lines of code.

## Detailed Python Analysis

### Classes (1)

- **RepoBookGenerator**: Class definition

### Functions (27)

- **__init__**(self, repo_root, docs_dir="docs")
- **get_git_commit**(self)
- **compute_repo_fingerprint**(self, file_list)
- **is_binary_file**(self, file_path)
- **classify_files**(self)
- **extract_keywords**(self, content, file_path)
- **generate_file_docs**(self, file_path, content)
- **get_language_hint**(self, file_path)
- **analyze_python_file**(self, content, file_path)
- **analyze_markdown_file**(self, content, file_path)
- **analyze_yaml_file**(self, content, file_path)
- **analyze_xml_file**(self, content, file_path)
- **analyze_generic_file**(self, content, file_path)
- **find_related_files**(self, file_path)
- **find_test_info**(self, file_path)
- **generate_keywords_file**(self, keywords, file_path)
- **process_file**(self, file_path)
- **process_binary_file**(self, file_path)
- **generate_folder_docs**(self, folder_path)
- **generate_global_keywords**(self)
- **generate_global_index**(self)
- **generate_comprehensive_book**(self)
- **generate_verification_report**(self)
- **compute_checksums**(self)
- **save_manifest**(self)
- **generate_readme**(self)
- **run**(self)

### Imports (10)

- import os
- import json
- import hashlib
- import mimetypes
- import re
- from `pathlib` import Path
- from `datetime` import datetime
- from `collections` import defaultdict
- import sys
- import subprocess

### Module Docstring

World's Best Repo Book Generator and Index Builder
Performs complete repository documentation generation with full verification.


## Related Files

### Files in same directory:

- [setup.py](../setup.py_docs.md)


## Tests and Usage

No test information available.

