# rerun

A Rails learning project. Figuring it out.

## Getting Started

### Prerequisites

- [mise](https://mise.jdx.dev/) for Ruby version management
- Git

### Setup

1. Clone the repository:
```bash
git clone https://github.com/metcalfc/rerun.git
cd rerun
```

2. Install Ruby 3.4:
```bash
mise install
```

3. Install dependencies:
```bash
bundle install
```

4. Create the database:
```bash
bin/rails db:create
```

5. Start the development server:
```bash
bin/rails server
```

Visit [http://localhost:3000](http://localhost:3000)

## Development

### Running Tests

```bash
bin/rails test
```

### Database

- **Local development**: SQLite3
- **Production**: PostgreSQL (PlanetScale)

### Code Quality

```bash
bin/rubocop        # Check Ruby style
bin/brakeman       # Security scan
bin/bundler-audit  # Check gem vulnerabilities
```

## Stack

- Rails 8.1
- Ruby 3.4
- SQLite3 (dev/test)
- PostgreSQL (production)

## Design Notes

See [CLAUDE.md](CLAUDE.md) for design philosophy and guidelines.

## License

MIT
