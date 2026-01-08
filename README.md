# supacli

Manage multiple local Supabase instances with unique port assignments.

## Problem

Running multiple Supabase projects locally requires either stopping one before starting another, or manually editing ports in each project's `config.toml`. This tool automates port assignment so all projects can run simultaneously.

## Prerequisites

- Python 3.6+
- [Supabase CLI](https://supabase.com/docs/guides/cli) installed
- Existing Supabase projects (initialized with `supabase init`)

## Installation

```bash
# Clone or copy the script
git clone <repo> ~/supacli

# Make executable
chmod +x ~/supacli/supacli

# Add to PATH (add to ~/.bashrc or ~/.zshrc)
export PATH="$HOME/supacli:$PATH"

# Or symlink to a directory already in PATH
ln -s ~/supacli/supacli /usr/local/bin/supacli
```

## Usage

### Register a project

```bash
supacli init myproject /path/to/project
```

This will:
1. Find `supabase/config.toml` in the project directory
2. Assign a unique port range (54321, 55321, 56321, ...)
3. Update the config.toml with the assigned ports
4. Store the mapping in `~/.supacli/config.json`

### List registered projects

```bash
supacli list
```

Output:
```
Name                 Base Port    API                       Studio
-------------------------------------------------------------------------------------
gw-backend           54321        http://127.0.0.1:54321    http://127.0.0.1:54323
contentbase          55321        http://127.0.0.1:55321    http://127.0.0.1:55323
```

### Get .env snippet

```bash
supacli env myproject
```

Output:
```
SUPABASE_URL=http://127.0.0.1:54321
SUPABASE_DB_URL=postgresql://postgres:postgres@127.0.0.1:54322/postgres
SUPABASE_STUDIO_URL=http://127.0.0.1:54323
SUPABASE_INBUCKET_URL=http://127.0.0.1:54324
```

### Remove a project

```bash
supacli remove myproject
```

Note: This only removes from registry. The config.toml ports remain unchanged.

## Port Scheme

Each project gets a base port, with services offset from it:

| Service | Offset | Example (base 54321) |
|---------|--------|---------------------|
| API | +0 | 54321 |
| Database | +1 | 54322 |
| Shadow DB | -1 | 54320 |
| Pooler | +8 | 54329 |
| Studio | +2 | 54323 |
| Inbucket | +3 | 54324 |
| Analytics | +6 | 54327 |

Projects are assigned base ports in increments of 1000:
- Project 1: 54321
- Project 2: 55321
- Project 3: 56321

## Configuration

All data stored in `~/.supacli/config.json`.

## License

MIT
