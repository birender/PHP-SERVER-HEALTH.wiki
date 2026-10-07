<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>PHP Server Health</span></h1><p><strong><span>PHP Server Health</span></strong><span> is a lightweight Linux server health monitoring and performance-tuning CLI tool written in pure PHP.</span></p><p><span>It helps PHP developers and Linux administrators quickly inspect the health of a production server and identify potential PHP-FPM, Apache, PHP, and system-level performance issues.</span></p><h2><span>🚀 What Does It Do?</span></h2><p><span>PHP Server Health brings several common server checks into a single command:</span></p><pre><code><span>                    PHP Server Health
                           │
          ┌────────────────┼────────────────┐
          │                │                │
          ▼                ▼                ▼
       System             PHP           Services
          │                │                │
     ┌────┼────┐      ┌────┴────┐      ┌────┴────┐
     │    │    │      │         │      │         │
    CPU  RAM  Disk   PHP     OPcache  PHP-FPM  Apache
     │    │    │
     └────┴────┘
          │
          ▼
    Health Analysis
          │
          ▼
   Performance Tuning</span></code></pre><div><hr></div><h1><span>✨ Key Features</span></h1><h2><span>System Health</span></h2><ul><li><p><span>CPU information</span></p></li><li><p><span>CPU load</span></p></li><li><p><span>Memory usage</span></p></li><li><p><span>Swap usage</span></p></li><li><p><span>Disk usage</span></p></li><li><p><span>System uptime</span></p></li><li><p><span>Operating system information</span></p></li><li><p><span>Kernel information</span></p></li></ul><h2><span>PHP</span></h2><ul><li><p><span>PHP version</span></p></li><li><p><span>PHP configuration</span></p></li><li><p><span>PHP extensions</span></p></li><li><p><span>OPcache status</span></p></li><li><p><span>OPcache configuration</span></p></li></ul><h2><span>PHP-FPM</span></h2><ul><li><p><span>PHP-FPM service status</span></p></li><li><p><span>Worker configuration</span></p></li><li><p><span>Worker utilization</span></p></li><li><p><span>Average worker memory</span></p></li><li><p><span>Maximum worker memory</span></p></li><li><p><code><span>pm.max_children</span></code></p></li><li><p><code><span>pm.start_servers</span></code></p></li><li><p><code><span>pm.min_spare_servers</span></code></p></li><li><p><code><span>pm.max_spare_servers</span></code></p></li></ul><h2><span>Apache</span></h2><ul><li><p><span>Apache service status</span></p></li><li><p><span>Apache version</span></p></li><li><p><span>Apache MPM</span></p></li><li><p><code><span>MaxRequestWorkers</span></code></p></li><li><p><code><span>ThreadsPerChild</span></code></p></li><li><p><code><span>ServerLimit</span></code></p></li></ul><h2><span>Performance Tuning</span></h2><p><span>The tuning engine analyzes the server's:</span></p><ul><li><p><span>CPU capacity</span></p></li><li><p><span>Available memory</span></p></li><li><p><span>PHP-FPM worker memory</span></p></li><li><p><span>PHP-FPM configuration</span></p></li><li><p><span>Apache configuration</span></p></li></ul><p><span>and generates recommendations.</span></p><blockquote><p><span>[!IMPORTANT]</span><br><span>PHP Server Health provides recommendations. It does not automatically modify your production configuration.</span></p></blockquote><div><hr></div><h1><span>📦 Installation</span></h1><h2><span>Clone from GitHub</span></h2><pre><code><span>git clone https://github.com/birender/PHP-SERVER-HEALTH.git
cd PHP-SERVER-HEALTH</span></code></pre><p><span>Make the CLI executable:</span></p><pre><code><span>chmod +x bin/php-server-health</span></code></pre><p><span>Run:</span></p><pre><code><span>./bin/php-server-health</span></code></pre><h2><span>Global Installation</span></h2><p><span>If the installation script is available:</span></p><pre><code><span>sudo ./install.sh</span></code></pre><p><span>Then:</span></p><pre><code><span>php-server-health</span></code></pre><div><hr></div><h1><span>⚡ Quick Start</span></h1><p><span>Run the normal health check:</span></p><pre><code><span>php-server-health</span></code></pre><p><span>Run performance analysis:</span></p><pre><code><span>sudo php-server-health --tune</span></code></pre><p><span>Display help:</span></p><pre><code><span>php-server-health --help</span></code></pre><div><hr></div><h1><span>🔧 Performance Tuning</span></h1><p><span>The </span><code><span>--tune</span></code><span> command is one of the main features of PHP Server Health.</span></p><pre><code><span>sudo php-server-health --tune</span></code></pre><p><span>It analyzes the relationship between:</span></p><pre><code><span>CPU
 │
 ├── CPU cores
 │
 └── Load

Memory
 │
 ├── Available RAM
 │
 └── PHP-FPM Worker RSS

PHP-FPM
 │
 ├── max_children
 ├── start_servers
 ├── min_spare_servers
 └── max_spare_servers

Apache
 │
 ├── MaxRequestWorkers
 ├── ThreadsPerChild
 └── ServerLimit</span></code></pre><p><span>The result is a set of recommended values that can be reviewed before applying changes.</span></p><div><hr></div><h1><span>🛡️ Safety</span></h1><p><span>PHP Server Health is designed to be a diagnostic tool.</span></p><p><span>The tuning engine should not directly overwrite production configuration files.</span></p><p><span>Before applying any recommendation:</span></p><ol start="1"><li><p><span>Backup the configuration.</span></p></li><li><p><span>Review the recommended values.</span></p></li><li><p><span>Apply changes gradually.</span></p></li><li><p><span>Validate the configuration.</span></p></li><li><p><span>Reload the affected service.</span></p></li><li><p><span>Monitor the server.</span></p></li></ol><p><span>Example:</span></p><pre><code><span>sudo cp /etc/php/8.3/fpm/pool.d/www.conf \
        /etc/php/8.3/fpm/pool.d/www.conf.backup</span></code></pre><div><hr></div><h1><span>🖥️ Typical Production Stack</span></h1><p><span>PHP Server Health is particularly useful for servers running:</span></p><pre><code><span>Ubuntu / Debian
      │
      ▼
    Apache
      │
      ▼
   PHP-FPM
      │
      ▼
     PHP
      │
      ▼
    MySQL</span></code></pre><p><span>It can help investigate problems such as:</span></p><ul><li><p><span>High CPU</span></p></li><li><p><span>High RAM consumption</span></p></li><li><p><span>PHP-FPM worker saturation</span></p></li><li><p><span>Too few PHP-FPM workers</span></p></li><li><p><span>Too many PHP-FPM workers</span></p></li><li><p><span>Apache worker limitations</span></p></li><li><p><span>OPcache configuration issues</span></p></li><li><p><span>Low disk space</span></p></li><li><p><span>Swap pressure</span></p></li><li><p><span>Failed services</span></p></li></ul><div><hr></div><h1><span>📚 Documentation</span></h1>
Topic | Description
-- | --
Installation | Installing PHP Server Health
Quick Start | Run your first health check
Commands | CLI commands and options
Server Health Checks | Understanding health checks
PHP-FPM Tuning | PHP-FPM analysis and tuning
Apache Tuning | Apache performance analysis
Configuration | Configuration options
Troubleshooting | Common problems
Development | Development environment
Contributing | How to contribute
Roadmap | Planned features

<div><hr></div><h1><span>🏗️ Project Architecture</span></h1><pre><code><span>PHP-SERVER-HEALTH/
│
├── bin/
│   └── php-server-health
│
├── config/
│
├── src/
│   ├── System/
│   ├── PHP/
│   ├── PHPFPM/
│   ├── Apache/
│   └── ...
│
├── systemd/
│
├── install.sh
├── composer.json
├── LICENSE
└── README.md</span></code></pre><p><span>The application is designed around independent health-check modules so that additional checks can be added without rewriting the entire application.</span></p><div><hr></div><h1><span>🎯 Project Goals</span></h1><p><span>The long-term goal is to provide a practical command-line toolkit for PHP production environments.</span></p><p><span>Planned areas include:</span></p><ul><li><p><span>MySQL health</span></p></li><li><p><span>Network health</span></p></li><li><p><span>TCP connections</span></p></li><li><p><span>Port monitoring</span></p></li><li><p><span>PHP-FPM statistics</span></p></li><li><p><span>Apache statistics</span></p></li><li><p><span>Historical metrics</span></p></li><li><p><span>Health scoring</span></p></li><li><p><span>JSON output</span></p></li><li><p><span>CI/CD integration</span></p></li><li><p><span>Alerting</span></p></li><li><p><span>Web dashboard</span></p></li></ul><div><hr></div><h1><span>🤝 Contributing</span></h1><p><span>Contributions are welcome.</span></p><p><span>You can contribute by:</span></p><ul><li><p><span>Reporting bugs</span></p></li><li><p><span>Improving documentation</span></p></li><li><p><span>Adding health checks</span></p></li><li><p><span>Improving Linux compatibility</span></p></li><li><p><span>Improving tuning algorithms</span></p></li><li><p><span>Adding tests</span></p></li><li><p><span>Improving performance</span></p></li></ul><p><span>See the </span><a href="https://chatgpt.com/c/Contributing"><span>Contributing</span></a><span> page for details.</span></p><div><hr></div><h1><span>🔗 Links</span></h1><p><strong><span>GitHub Repository</span></strong></p><p><a href="https://github.com/birender/PHP-SERVER-HEALTH"><span>https://github.com/birender/PHP-SERVER-HEALTH</span></a></p><p><strong><span>Issues</span></strong></p><p><a href="https://github.com/birender/PHP-SERVER-HEALTH/issues"><span>https://github.com/birender/PHP-SERVER-HEALTH/issues</span></a></p><div><hr></div><h1><span>⭐ Support</span></h1><p><span>If PHP Server Health is useful to you:</span></p><p><span>⭐ Star the repository</span></p><p><span>🐛 Report bugs</span></p><p><span>💡 Suggest features</span></p><p><span>🤝 Contribute</span></p><div><hr></div><blockquote><p><strong><span>Know your server before your server tells you there is a problem.</span></strong></p></blockquote></body></html><!--EndFragment-->
</body>
</html># PHP Server Health

**PHP Server Health** is a lightweight Linux server health monitoring and performance-tuning CLI tool written in pure PHP.

It helps PHP developers and Linux administrators quickly inspect the health of a production server and identify potential PHP-FPM, Apache, PHP, and system-level performance issues.

## 🚀 What Does It Do?

PHP Server Health brings several common server checks into a single command:

```text
                    PHP Server Health
                           │
          ┌────────────────┼────────────────┐
          │                │                │
          ▼                ▼                ▼
       System             PHP           Services
          │                │                │
     ┌────┼────┐      ┌────┴────┐      ┌────┴────┐
     │    │    │      │         │      │         │
    CPU  RAM  Disk   PHP     OPcache  PHP-FPM  Apache
     │    │    │
     └────┴────┘
          │
          ▼
    Health Analysis
          │
          ▼
   Performance Tuning
```

---

# ✨ Key Features

## System Health

- CPU information
- CPU load
- Memory usage
- Swap usage
- Disk usage
- System uptime
- Operating system information
- Kernel information

## PHP

- PHP version
- PHP configuration
- PHP extensions
- OPcache status
- OPcache configuration

## PHP-FPM

- PHP-FPM service status
- Worker configuration
- Worker utilization
- Average worker memory
- Maximum worker memory
- `pm.max_children`
- `pm.start_servers`
- `pm.min_spare_servers`
- `pm.max_spare_servers`

## Apache

- Apache service status
- Apache version
- Apache MPM
- `MaxRequestWorkers`
- `ThreadsPerChild`
- `ServerLimit`

## Performance Tuning

The tuning engine analyzes the server's:

- CPU capacity
- Available memory
- PHP-FPM worker memory
- PHP-FPM configuration
- Apache configuration

and generates recommendations.

> [!IMPORTANT]
> PHP Server Health provides recommendations. It does not automatically modify your production configuration.

---

# 📦 Installation

## Clone from GitHub

```bash
git clone https://github.com/birender/PHP-SERVER-HEALTH.git
cd PHP-SERVER-HEALTH
```

Make the CLI executable:

```bash
chmod +x bin/php-server-health
```

Run:

```bash
./bin/php-server-health
```

## Global Installation

If the installation script is available:

```bash
sudo ./install.sh
```

Then:

```bash
php-server-health
```

---

# ⚡ Quick Start

Run the normal health check:

```bash
php-server-health
```

Run performance analysis:

```bash
sudo php-server-health --tune
```

Display help:

```bash
php-server-health --help
```

---

# 🔧 Performance Tuning

The `--tune` command is one of the main features of PHP Server Health.

```bash
sudo php-server-health --tune
```

It analyzes the relationship between:

```text
CPU
 │
 ├── CPU cores
 │
 └── Load

Memory
 │
 ├── Available RAM
 │
 └── PHP-FPM Worker RSS

PHP-FPM
 │
 ├── max_children
 ├── start_servers
 ├── min_spare_servers
 └── max_spare_servers

Apache
 │
 ├── MaxRequestWorkers
 ├── ThreadsPerChild
 └── ServerLimit
```

The result is a set of recommended values that can be reviewed before applying changes.

---

# 🛡️ Safety

PHP Server Health is designed to be a diagnostic tool.

The tuning engine should not directly overwrite production configuration files.

Before applying any recommendation:

1. Backup the configuration.
2. Review the recommended values.
3. Apply changes gradually.
4. Validate the configuration.
5. Reload the affected service.
6. Monitor the server.

Example:

```bash
sudo cp /etc/php/8.3/fpm/pool.d/www.conf \
        /etc/php/8.3/fpm/pool.d/www.conf.backup
```

---

# 🖥️ Typical Production Stack

PHP Server Health is particularly useful for servers running:

```text
Ubuntu / Debian
      │
      ▼
    Apache
      │
      ▼
   PHP-FPM
      │
      ▼
     PHP
      │
      ▼
    MySQL
```

It can help investigate problems such as:

- High CPU
- High RAM consumption
- PHP-FPM worker saturation
- Too few PHP-FPM workers
- Too many PHP-FPM workers
- Apache worker limitations
- OPcache configuration issues
- Low disk space
- Swap pressure
- Failed services

---

# 📚 Documentation

| Topic | Description |
|---|---|
| [[Installation](https://chatgpt.com/c/Installation)](Installation) | Installing PHP Server Health |
| [[Quick Start](https://chatgpt.com/c/Quick-Start)](Quick-Start) | Run your first health check |
| [[Commands](https://chatgpt.com/c/Commands)](Commands) | CLI commands and options |
| [[Server Health Checks](https://chatgpt.com/c/Server-Health-Checks)](Server-Health-Checks) | Understanding health checks |
| [[PHP-FPM Tuning](https://chatgpt.com/c/PHP-FPM-Tuning)](PHP-FPM-Tuning) | PHP-FPM analysis and tuning |
| [[Apache Tuning](https://chatgpt.com/c/Apache-Tuning)](Apache-Tuning) | Apache performance analysis |
| [[Configuration](https://chatgpt.com/c/Configuration)](Configuration) | Configuration options |
| [[Troubleshooting](https://chatgpt.com/c/Troubleshooting)](Troubleshooting) | Common problems |
| [[Development](https://chatgpt.com/c/Development)](Development) | Development environment |
| [[Contributing](https://chatgpt.com/c/Contributing)](Contributing) | How to contribute |
| [[Roadmap](https://chatgpt.com/c/Roadmap)](Roadmap) | Planned features |

---

# 🏗️ Project Architecture

```text
PHP-SERVER-HEALTH/
│
├── bin/
│   └── php-server-health
│
├── config/
│
├── src/
│   ├── System/
│   ├── PHP/
│   ├── PHPFPM/
│   ├── Apache/
│   └── ...
│
├── systemd/
│
├── install.sh
├── composer.json
├── LICENSE
└── README.md
```

The application is designed around independent health-check modules so that additional checks can be added without rewriting the entire application.

---

# 🎯 Project Goals

The long-term goal is to provide a practical command-line toolkit for PHP production environments.

Planned areas include:

- MySQL health
- Network health
- TCP connections
- Port monitoring
- PHP-FPM statistics
- Apache statistics
- Historical metrics
- Health scoring
- JSON output
- CI/CD integration
- Alerting
- Web dashboard

---

# 🤝 Contributing

Contributions are welcome.

You can contribute by:

- Reporting bugs
- Improving documentation
- Adding health checks
- Improving Linux compatibility
- Improving tuning algorithms
- Adding tests
- Improving performance

See the [[Contributing](https://chatgpt.com/c/Contributing)](Contributing) page for details.

---

# 🔗 Links

**GitHub Repository**

https://github.com/birender/PHP-SERVER-HEALTH

**Issues**

https://github.com/birender/PHP-SERVER-HEALTH/issues

---

# ⭐ Support

If PHP Server Health is useful to you:

⭐ Star the repository

🐛 Report bugs

💡 Suggest features

🤝 Contribute

---

> **Know your server before your server tells you there is a problem.**``