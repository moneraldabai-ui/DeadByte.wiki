 # DeadBYTE - Advanced File Management and System Control

  ![DeadBYTE Logo](https://raw.githubusercontent.com/moneraldabai-ui/DeadByte/m
  ain/src/assets/skull/skull.png)

  > **A powerful Windows utility for power users and system administrators**

  ---

  ## 📋 Table of Contents

  - [Overview](#overview)
  - [Features](#features)
  - [Installation](#installation)
  - [System Requirements](#system-requirements)
  - [Usage Guide](#usage-guide)
  - [FAQ](#faq)
  - [Troubleshooting](#troubleshooting)

  ---

  ## Overview

  **DeadBYTE** is a powerful desktop application built with Electron that
  provides comprehensive file management, system maintenance, and
  administrative control capabilities.

  Designed for power users and system administrators who need deep access to
  Windows system operations that standard tools don't provide.

  ### Why DeadBYTE?

  | Problem | DeadBYTE Solution |
  |---------|-------------------|
  | Files that won't delete | **Force Delete** - Removes locked files |
  | Unknown file permissions | **Permission Manager** - Full NTFS control |
  | Slow system performance | **Junk Cleaner** - Remove clutter |
  | Hidden processes | **Process Manager** - See and kill anything |
  | Startup bloat | **Startup Manager** - Take control |

  ---

  ## Features

  ### ��️ File Management

  | Feature | Description |
  |---------|-------------|
  | **File Browser** | Navigate and manage files across all drives with a
  modern interface |
  | **Force Delete** | Remove stubborn/locked files that standard deletion
  can't handle |
  | **Permission Management** | View and modify NTFS file/folder permissions |
  | **Ownership Control** | Take ownership of files and folders instantly |

  ### ⚡ System Control

  | Feature | Description |
  |---------|-------------|
  | **Process Manager** | View and terminate any running process |
  | **Service Manager** | Start, stop, and configure Windows services |
  | **Startup Manager** | Control programs that run at Windows startup |
  | **Real-time Monitoring** | Live CPU, RAM, and disk usage stats |

  ### 🧹 Maintenance

  | Feature | Description |
  |---------|-------------|
  | **Junk Cleaner** | Remove temporary files, cache, and system clutter |
  | **System Optimizer** | Boost system performance |
  | **Drive Analyzer** | Visualize disk usage and find large files |
  | **Auto Maintenance** | Schedule automatic cleanup tasks |

  ### 🔒 Security & Administration

  | Feature | Description |
  |---------|-------------|
  | **Admin Mode** | Full administrator privileges for system access |
  | **Operation Logging** | Track all operations for auditing |
  | **USB Detection** | Real-time monitoring of connected drives |
  | **Auto Updates** | Built-in update checker keeps you current |

  ---

  ## Installation

  ### Method 1: Installer (Recommended)

  1. Download the latest installer from
  [Releases](https://github.com/moneraldabai-ui/DeadByte/releases/latest)
  2. Run `DeadBYTE-x.x.x-win-x64.exe`
  3. Follow the installation wizard
  4. Launch from Desktop or Start Menu

  ### Method 2: Portable Version

  1. Download `DeadBYTE-x.x.x-Portable.exe` from
  [Releases](https://github.com/moneraldabai-ui/DeadByte/releases/latest)
  2. Run directly - no installation needed
  3. Can be run from USB drive

  ### Method 3: Build from Source

  ```bash
  git clone https://github.com/moneraldabai-ui/DeadByte.git
  cd DeadByte
  npm install
  npm start

  ---
  System Requirements
  ┌─────────────┬─────────────────────┐
  │ Requirement │       Minimum       │
  ├─────────────┼─────────────────────┤
  │ OS          │ Windows 10 (64-bit) │
  ├─────────────┼─────────────────────┤
  │ RAM         │ 4 GB                │
  ├─────────────┼─────────────────────┤
  │ Disk Space  │ 500 MB              │
  ├─────────────┼─────────────────────┤
  │ Privileges  │ Administrator       │
  └─────────────┴─────────────────────┘
  Recommended

  - Windows 11 (64-bit)
  - 8 GB RAM
  - SSD for best performance

  ---
  Usage Guide

  Force Deleting Files

  1. Navigate to Files tab
  2. Browse to the locked file
  3. Right-click → Force Delete
  4. Confirm the operation

  ⚠️ Warning: Force deleted files cannot be recovered from Recycle Bin

  Managing Permissions

  1. Select a file or folder
  2. Click Permissions button
  3. View current ACL entries
  4. Modify as needed
  5. Click Apply

  Cleaning Junk Files

  1. Go to Clean tab
  2. Select scan mode (Quick/Deep)
  3. Click Scan
  4. Review found items
  5. Click Clean to remove

  Managing Startup Programs

  1. Open Maintain → Startup
  2. View all startup entries
  3. Toggle ON/OFF as needed
  4. Changes take effect on next boot

  ---
  FAQ

  Is DeadBYTE safe to use?

  Yes! DeadBYTE is open-source and you can review all code on GitHub. It
  requires admin privileges because it performs system-level operations.

  Will this delete important system files?

  DeadBYTE includes safeguards against deleting critical Windows files.
  However, use Force Delete carefully - it can remove any file.

  Does it work on Windows 7/8?

  DeadBYTE is designed for Windows 10/11. Older versions may work but are not
  supported.

  Is it free?

  Yes, DeadBYTE is 100% free and open-source under the MIT License.

  How do I update?

  DeadBYTE checks for updates automatically. You can also manually check in
  Settings → Check for Updates.

  ---
  Troubleshooting

  App won't start

  1. Run as Administrator
  2. Check Windows Defender isn't blocking it
  3. Try the Portable version

  Force Delete not working

  1. Close any programs using the file
  2. Try ending related processes first
  3. Reboot and try immediately after

  High memory usage

  1. Close other applications
  2. Reduce scan depth in settings
  3. Restart the application

  Updates failing

  1. Check internet connection
  2. Disable VPN temporarily
  3. Download manually from GitHub Releases

  ---
  Support

  - Issues: https://github.com/moneraldabai-ui/DeadByte/issues
  - Email: moner.aldabai@gmail.com
  - GitHub: https://github.com/moneraldabai-ui

  ---
  Version: 1.0.2 | License: MIT | Author: M. O. N. E. R