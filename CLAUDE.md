# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Liquid is a secure, non-evaling template engine written in Ruby and maintained by Shopify. The core design principles are:
- **Stateless**: Parse and render are separate steps - parse once, render many times with different data
- **Secure**: Templates cannot execute arbitrary code, designed for user-editable templates
- **Simple**: Clean, readable template syntax

## Development Commands

### Setup
```bash
bundle install
```

### Testing
```bash
# Run full test suite (tests + rubocop)
bundle exec rake

# Run only tests (includes both lax and strict parser modes)
bundle exec rake test

# Run only integration tests
bundle exec rake integration_test

# Run tests with specific error mode
LIQUID_PARSER_MODE=strict bundle exec rake base_test
LIQUID_PARSER_MODE=warn bundle exec rake base_test

# Run single test file
ruby -Ilib:test test/integration/template_test.rb

# Run single test method
ruby -Ilib:test test/integration/template_test.rb -n test_method_name
```

### Code Quality
```bash
# Run rubocop
bundle exec rake rubocop
```

### Performance
```bash
# Run benchmarks
bundle exec rake benchmark:run
bundle exec rake benchmark:lax
bundle exec rake benchmark:strict

# Run unit benchmarks
bundle exec rake benchmark:unit:all
bundle exec rake benchmark:unit:lexer

# Run profiler
bundle exec rake profile:run
bundle exec rake profile:strict

# Memory profiling
bundle exec rake memory_profile:run
```

### Other
```bash
# Interactive console
bundle exec rake console

# Build and install gem locally
bundle exec rake install
```

## Architecture

### Parse and Render Pipeline

The template lifecycle has two distinct phases:

1. **Parse Phase** (expensive, done once):
   - `Tokenizer` breaks source into tokens
   - `Lexer` identifies token types
   - `Parser` builds the parse tree
   - Returns a `Template` object with compiled `Document` root

2. **Render Phase** (fast, done many times):
   - `Context` manages variable scopes
   - `Document` tree is traversed
   - Output is generated

### Environment System

**Prefer Environments over global registration.** Environments provide scoped configuration and avoid conflicts:

```ruby
# Good: Scoped environment
user_env = Liquid::Environment.build do |env|
  env.register_tag("custom_tag", CustomTag)
  env.register_filter(CustomFilters)
  env.error_mode = :strict
end
template = Liquid::Template.parse(source, environment: user_env)

# Avoid: Global registration (deprecated)
Liquid::Template.register_tag("custom_tag", CustomTag)  # Deprecated
```

Environment attributes:
- `tags`: Available tags in templates
- `strainer_template`: Stores available filters
- `file_system`: Template file loading
- `error_mode`: `:lax`, `:warn`, or `:strict`
- `exception_renderer`: Custom exception handling
- `default_resource_limits`: Memory/rendering constraints

### Core Components

**lib/liquid/template.rb**
Main entry point. Handles parsing source into a compiled template and rendering with data.

**lib/liquid/environment.rb**
Container for all configuration: tags, filters, error modes, file system. Use `Environment.build` to create scoped environments.

**lib/liquid/context.rb**
Runtime variable scope manager. Maintains variable stack, resolves lookups, manages filters. Each render gets a fresh context.

**lib/liquid/parser.rb** + **lexer.rb** + **tokenizer.rb**
Parsing pipeline. Tokenizer splits source, Lexer categorizes tokens, Parser builds AST.

**lib/liquid/block_body.rb** + **document.rb**
AST nodes. Document is root, BlockBody manages lists of nodes (tags, variables, text).

**lib/liquid/tag.rb** + **lib/liquid/tags/***
Template control structures (`if`, `for`, `assign`, etc.). Inherit from `Tag` or `Block`.

**lib/liquid/standardfilters.rb**
Built-in filters (`upcase`, `sort`, `date`, etc.). Filters are modules with methods.

**lib/liquid/drop.rb**
Safe object wrapper. Expose Ruby objects to templates by inheriting from `Drop` - only explicitly defined methods are accessible.

**lib/liquid/variable.rb** + **variable_lookup.rb**
Variable resolution system. Handles lookups like `product.title` or `items[0]`.

**lib/liquid/strainer_template.rb**
Filter execution wrapper. Creates context-aware filter execution environment.

### Error Modes

Three error handling modes (set via `Environment#error_mode` or `parse` option):

- **`:lax`** - Silently ignores most invalid syntax (Liquid 2.5 behavior)
- **`:warn`** - Adds warnings to `template.warnings` but continues (default)
- **`:strict`** - Raises `SyntaxError` on invalid syntax

Tests run in both `:lax` and `:strict` modes to ensure compatibility.

### Testing

Tests use Minitest and are split into:
- **test/unit/** - Unit tests for individual components
- **test/integration/** - End-to-end template rendering tests

Key test helpers in `test/test_helper.rb`:
- `assert_template_result(expected, template, assigns)` - Test template output
- `assert_match_syntax_error(match, template)` - Test error handling
- `with_global_filter(filter)` - Temporarily register filter
- `with_error_mode(mode)` - Test with specific error mode

### Extension Points

**Custom Tags:**
```ruby
class CustomTag < Liquid::Tag
  def render(context)
    # Return rendered output
  end
end

env = Liquid::Environment.build do |e|
  e.register_tag("custom", CustomTag)
end
```

**Custom Filters:**
```ruby
module CustomFilters
  def reverse_words(input)
    input.split.reverse.join(' ')
  end
end

env = Liquid::Environment.build do |e|
  e.register_filter(CustomFilters)
end
```

**Custom Drops:**
```ruby
class ProductDrop < Liquid::Drop
  def initialize(product)
    @product = product
  end

  def title
    @product.title
  end
end
```

## Development Guidelines

### Performance-Critical Changes

Changes affecting performance-critical paths (parser, lexer, renderer) must include benchmarks. Run before/after comparisons:

```bash
bundle exec rake benchmark:run
bundle exec rake benchmark:unit:all
```

### Testing Requirements

- All code changes must include tests
- Tests must pass in both `:lax` and `:strict` error modes
- Integration tests for template-level behavior
- Unit tests for component-level behavior

### Code Style

Follow Rubocop configuration. Check with:
```bash
bundle exec rake rubocop
```

### Contributing

- Sign the [Shopify CLA](https://cla.shopify.com/)
- Include tests with all changes
- Include benchmarks for performance-sensitive changes
- Keep changes focused - prefer small, targeted PRs
- Don't introduce features that can be built as external filters/tags
