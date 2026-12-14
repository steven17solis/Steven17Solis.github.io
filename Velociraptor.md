# Velociraptor DFIR Cheat Sheet

Velociraptor is an advanced open-source DFIR and endpoint monitoring tool. It uses VQL (Velociraptor Query Language) to collect artifacts from endpoints at scale, enabling rapid triage, threat hunting, and incident response.

> [!IMPORTANT]
> Velociraptor runs on **Windows, Linux, and macOS** (single binary, no dependencies).
> Deployment modes: client-server (scalable), instant (local GUI), or standalone CLI.
> Download from [GitHub releases](https://github.com/Velocidex/velociraptor/releases).

## Installation and Deployment

```bash
# Download single binary (no install needed)
chmod +x velociraptor-linux-amd64                                              # Linux
./velociraptor-linux-amd64 gui                                                 # Instant mode (local GUI)

# Windows
velociraptor.exe gui                                                           # Instant mode (opens browser)
```

## Server Deployment (Client-Server Mode)

```bash
# Generate server and client configs interactively
velociraptor config generate -i                                                # Interactive config wizard

# Generate configs non-interactively
velociraptor config generate --merge '{"autocert_domain":"velociraptor.example.com"}'

# Start server (frontend)
velociraptor frontend -v --config server.config.yaml                           # Start server

# Start server as service
velociraptor service install --config server.config.yaml                       # Install as service (Windows)
velociraptor --config server.config.yaml debian server --binary velociraptor   # Create .deb package

# Create client packages
velociraptor config repack --exe velociraptor client.config.yaml output.exe    # Repack client binary
velociraptor --config server.config.yaml debian client --binary velociraptor   # Client .deb package
velociraptor --config server.config.yaml rpm client --binary velociraptor      # Client .rpm package
```

## Client Deployment

```bash
# Run client
velociraptor client -v --config client.config.yaml                             # Start client

# Install as service
velociraptor service install --config client.config.yaml                       # Windows service
```

## Instant Velociraptor (Single-Machine Analysis)

```bash
velociraptor gui                                                               # Launch local GUI + server
# Opens browser at https://127.0.0.1:8889
# Instant mode collects from the local machine only
# No config files needed — auto-generates temporary certs
```

## VQL — Velociraptor Query Language

```sql
-- Basic VQL structure
SELECT * FROM info()                                                           -- System info
SELECT * FROM pslist()                                                         -- List processes
SELECT * FROM netstat()                                                        -- Network connections
SELECT * FROM connections()                                                    -- Active connections

-- Filtering
SELECT Name, Pid, Ppid, CommandLine FROM pslist() WHERE Name =~ "cmd|powershell"
SELECT * FROM netstat() WHERE Status = "ESTABLISHED"
SELECT * FROM glob(globs="C:/Users/*/AppData/**/*.exe")                        -- File search

-- Aggregation
SELECT Name, count() AS Count FROM pslist() GROUP BY Name
SELECT *, timestamp(epoch=CreateTime) AS Created FROM pslist() ORDER BY Created
```

## CLI — Artifact Operations

```bash
# List available artifacts
velociraptor artifacts list                                                     # All artifacts
velociraptor artifacts list | grep -i windows                                  # Filter by name
velociraptor artifacts list --details Windows.System.Pslist                     # Show artifact details

# Show artifact definition
velociraptor artifacts show Windows.System.Pslist                               # YAML definition

# Collect artifacts locally (CLI mode)
velociraptor artifacts collect Windows.System.Pslist                            # Run artifact
velociraptor artifacts collect Windows.KapeFiles.Targets --args Target=_SANS_Triage
velociraptor artifacts collect Generic.Client.Info                              # Client system info
velociraptor artifacts collect Windows.Detection.Yara --args YaraRule="rule test { strings: \$a = \"malware\" condition: \$a }"
```

## CLI — Direct VQL Queries

```bash
# Run VQL from command line
velociraptor query "SELECT * FROM pslist()"                                    # Process list
velociraptor query "SELECT * FROM info()"                                      # System info
velociraptor query "SELECT Pid, Name, Username FROM pslist() WHERE Pid > 4"    # Filtered query
velociraptor query "SELECT * FROM netstat() WHERE Status = 'ESTABLISHED'"      # Active connections
velociraptor query "SELECT * FROM glob(globs='C:/Windows/System32/*.dll') LIMIT 10"

# Output formats
velociraptor query "SELECT * FROM pslist()" --format json                      # JSON output
velociraptor query "SELECT * FROM pslist()" --format csv                       # CSV output
```

## Key Artifacts — Windows

| Artifact | Description |
|----------|-------------|
| `Windows.System.Pslist` | Running processes |
| `Windows.System.Services` | Windows services |
| `Windows.System.TaskScheduler` | Scheduled tasks |
| `Windows.System.Drivers` | Loaded drivers |
| `Windows.Network.Netstat` | Network connections |
| `Windows.Network.ListeningPorts` | Listening ports |
| `Windows.Forensics.Timeline` | Filesystem timeline (NTFS) |
| `Windows.Forensics.Prefetch` | Prefetch file analysis |
| `Windows.Forensics.SRUM` | SRUM database analysis |
| `Windows.Forensics.Amcache` | Amcache entries |
| `Windows.Forensics.Shimcache` | AppCompatCache entries |
| `Windows.Forensics.UserAccessLogging` | User access logging |
| `Windows.EventLogs.Evtx` | Parse event logs with VQL |
| `Windows.Detection.Yara` | YARA scanning on files/memory |
| `Windows.KapeFiles.Targets` | KAPE-compatible target collection |
| `Windows.Persistence.PermanentWMIEvents` | WMI persistence |
| `Windows.Registry.NTUser` | User registry hive analysis |
| `Windows.Detection.Malfind` | Process injection detection |

## Key Artifacts — Linux

| Artifact | Description |
|----------|-------------|
| `Linux.Sys.Pslist` | Running processes |
| `Linux.Sys.Maps` | Process memory maps |
| `Linux.Sys.Crontab` | Cron jobs |
| `Linux.Network.Netstat` | Network connections |
| `Linux.Forensics.Journal` | Systemd journal entries |
| `Linux.Detection.Yara` | YARA scanning |
| `Linux.Sys.LastUserLogin` | Last login records |
| `Linux.Ssh.AuthorizedKeys` | SSH authorized keys |

## Hunt Management (Web GUI)

```text
1. Create Hunt          → Hunt Manager → New Hunt → Select artifact
2. Configure Parameters → Set artifact parameters, timeouts, resource limits
3. Launch Hunt          → Targets: specific labels, all clients, or OS-based
4. Monitor Progress     → Hunt dashboard shows collection status per client
5. Review Results       → Click hunt → Notebooks for analysis → Export
```

## Offline Collector (No Server Required)

```bash
# Create a self-contained offline collector
velociraptor collector create --config collector.config.yaml \
  --output collector.exe \
  --artifacts Windows.KapeFiles.Targets,Windows.System.Pslist

# Run on target (produces a ZIP)
collector.exe                                                                  # Runs and outputs ZIP
# Import ZIP into Velociraptor server or analyze directly
```

## Server API / Automation

```bash
# API client operations (requires API config)
velociraptor --api_config api.config.yaml query "SELECT * FROM clients()"      # List clients
velociraptor --api_config api.config.yaml query "SELECT * FROM hunts()"        # List hunts
velociraptor --api_config api.config.yaml query \
  "SELECT collect_client(client_id='C.xxxx', artifacts='Windows.System.Pslist') FROM scope()"
```

## Common VQL Functions

| Function | Description |
|----------|-------------|
| `pslist()` | List processes |
| `netstat()` | Network connections |
| `glob(globs=...)` | File search with pattern |
| `info()` | System information |
| `stat(filename=...)` | File metadata |
| `read_file(filename=..., length=...)` | Read file content |
| `parse_evtx(filename=...)` | Parse Windows event log |
| `parse_pe(file=...)` | Parse PE header |
| `yara(rules=..., files=...)` | YARA scan |
| `hash(path=...)` | File hash (MD5, SHA1, SHA256) |
| `upload(file=...)` | Upload file to server |
| `timestamp(epoch=...)` | Convert epoch to time |

---

## Common Workflow

```text
1. Deploy server        → velociraptor config generate -i + frontend
2. Deploy clients       → Repack binary with client config
3. Triage endpoint      → Hunt → Windows.KapeFiles.Targets + Pslist + Netstat
4. Hunt across fleet    → Hunt Manager → Select artifact → Launch
5. Analyze results      → VQL notebooks → Filter → Export
6. Offline collection   → Build collector → Deploy → Import ZIP
```

---

## Further Reading

- [Velociraptor Official Docs](https://docs.velociraptor.app/)
- [VQL Reference](https://docs.velociraptor.app/vql_reference/)
- [Velociraptor GitHub](https://github.com/Velocidex/velociraptor)
