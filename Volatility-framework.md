Welcome to the commands wiki!
1. 1–30: Setup, Image Info & Framework Commands

1. vol.py --info – List every installed plugin + requirements
1. vol.py -f mem.raw windows.info – Basic OS version, build, architecture
1. vol.py -f mem.raw windows.info --verbose – Full automagic details + symbol tables
1. vol.py -f mem.raw linux.info – Linux equivalent (kernel version, distro)
1. vol.py -f mem.raw mac.info – macOS version & kernel info
1. vol.py --plugins – Show all plugins grouped by OS
1. vol.py -f mem.raw frameworkinfo.FrameworkInfo – Framework internals & layers
1. vol.py -f mem.raw windows.info --renderer=json > info.json – JSON output
1. vol.py -f mem.raw windows.info -o /dumps – Dump any extracted artifacts
1. vol.py -f mem.raw --symbol-table Win10x64_19041 windows.info – Force specific symbol table
1. 11–20: Repeat above with --quiet, --progress, --loglevel=DEBUG, for Linux/macOS, and with -o + renderer combinations (10 variations).
1. volshell -f mem.raw – Enter interactive Python shell (volshell)
1. volshell -f mem.raw --script myscript.py – Run custom script in volshell
1. vol.py -f mem.raw --parallelism=Multiprocessing windows.info – Multi-core speed
1. vol.py -f mem.raw --cache sqlite windows.info – Use SQLite symbol cache
1. vol.py -f mem.raw --config myconfig.json windows.info – Load custom config
1. 26–30: All above with different renderers (csv, treegrid, jsonlines) and for Linux/macOS images.

1. 31–70: Process Analysis (Windows – Most Used)

1. vol.py -f mem.raw windows.pslist – Fast PsActiveProcessHead list
1. vol.py -f mem.raw windows.pslist --pid 123 – Single process
1. vol.py -f mem.raw windows.pslist --name explorer.exe – Filter by name
1. vol.py -f mem.raw windows.pslist --dump -o processes – Dump all process memory
1. vol.py -f mem.raw windows.pstree – Process tree (parent/child)
1. vol.py -f mem.raw windows.psscan – Pool scanner (find hidden/terminated)
1. vol.py -f mem.raw windows.psxview – Cross-view (detect hidden processes)
1. vol.py -f mem.raw windows.pslist --renderer=csv > pslist.csv
1. vol.py -f mem.raw windows.cmdline – Command-line arguments
1. vol.py -f mem.raw windows.cmdline --pid 456
1. 41–50: All above + --verbose, --dump, JSON output, for suspicious PIDs only, combined with pstree, etc. (10 combos).
1. vol.py -f mem.raw windows.dlllist – Loaded DLLs per process
1. vol.py -f mem.raw windows.dlllist --pid 789 --dump -o dlls
1. vol.py -f mem.raw windows.handles – Open handles (files, registry, mutex)
1. vol.py -f mem.raw windows.handles --pid 123 --type File
1. vol.py -f mem.raw windows.envars – Environment variables
1. vol.py -f mem.raw windows.privileges – Token privileges
1. vol.py -f mem.raw windows.threads – Thread list
1. vol.py -f mem.raw windows.suspended_threads – Suspended threads (red flag)
1. vol.py -f mem.raw windows.joblinks – Job objects
1. 60–70: All above with filters, dump, different renderers, cross-view with psxview.

1. 71–100: Network & Socket Analysis

1. vol.py -f mem.raw windows.netscan – Network connections (TCP/UDP)
1. vol.py -f mem.raw windows.netscan --pid 123
1. vol.py -f mem.raw windows.netscan --renderer=json
1. vol.py -f mem.raw linux.netstat – Linux sockets
1. vol.py -f mem.raw mac.netstat – macOS sockets
1. vol.py -f mem.raw linux.sockscan – Socket scanner (hidden)
1. vol.py -f mem.raw windows.netscan --dump -o sockets
1. 78–90: All above + filters, JSON/CSV, Linux/macOS equivalents, combined with pslist.
1. vol.py -f mem.raw linux.sockstat – Socket statistics
1. vol.py -f mem.raw mac.ifconfig – Network interfaces
1. 93–100: Advanced combos (netscan + handles + cmdline for C2 detection).

1. 101–130: File System, Handles & Dumping

1. vol.py -f mem.raw windows.filescan – File objects in memory
1. vol.py -f mem.raw windows.filescan --name *.exe
1. vol.py -f mem.raw windows.dumpfiles --pid 456 -o extracted – Dump open files
1. vol.py -f mem.raw windows.mftscan – NTFS MFT parser (including ADS)
1. vol.py -f mem.raw linux.lsof – Open files (like lsof)
1. vol.py -f mem.raw linux.pagecache.Files – Page cache files
1. vol.py -f mem.raw mac.list_files – macOS file listing
1. 108–120: All above + regex, dump-dir, JSON, Linux/macOS.
1. vol.py -f mem.raw windows.memmap – Process memory map
1. vol.py -f mem.raw windows.vadinfo – VAD tree details
1. 123–130: Advanced dump + filter combos.

1. 131–170: Malware Detection & Injection (The Goldmine)

1. vol.py -f mem.raw windows.malfind – Injected code detector
1. vol.py -f mem.raw windows.malfind --dump -o malware
1. vol.py -f mem.raw windows.malfind --pid 789
1. vol.py -f mem.raw windows.yarascan --yara-rule rule.yar
1. vol.py -f mem.raw windows.vadyarascan --yara-rule rule.yar
1. vol.py -f mem.raw windows.hollowprocesses – Process hollowing
1. vol.py -f mem.raw windows.ldrmodules – DLL injection / unlinked
1. vol.py -f mem.raw windows.psxview – Hidden process cross-view
1. vol.py -f mem.raw linux.malfind – Linux injection
1. vol.py -f mem.raw mac.malfind – macOS injection
1. 141–160: All above + custom YARA rules, dump, JSON, combined with netscan/cmdline (20 combos for real hunting).
1. vol.py -f mem.raw windows.suspicious_threads
1. vol.py -f mem.raw windows.direct_system_calls
1. vol.py -f mem.raw windows.indirect_system_calls
1. vol.py -f mem.raw linux.hidden_modules
1. 165–170: Rootkit & anti-forensic detection combos.

1. 171–200: Registry, Credentials & Kernel

1. vol.py -f mem.raw windows.registry.hivelist – Registry hives
1. vol.py -f mem.raw windows.registry.printkey --key "Software\Microsoft\Windows\CurrentVersion\Run"
1. vol.py -f mem.raw windows.hashdump – SAM password hashes
1. vol.py -f mem.raw windows.lsadump – LSA secrets
1. vol.py -f mem.raw windows.userassist – UserAssist MRU
1. vol.py -f mem.raw windows.scheduled_tasks – Scheduled tasks
1. vol.py -f mem.raw windows.modules – Loaded kernel modules
1. vol.py -f mem.raw windows.driverscan – Driver objects
1. vol.py -f mem.raw windows.ssdt – System Service Dispatch Table
1. vol.py -f mem.raw linux.lsmod – Linux kernel modules
1. 181–200: All above + dump, specific keys, timeline, Linux/macOS equivalents (20 combos).

1. 201–230: Advanced Output, Timeline & Logging Mastery

1. vol.py -f mem.raw windows.pslist --renderer=json > pslist.json
1. vol.py -f mem.raw windows.pslist --renderer=csv > pslist.csv
1. vol.py -f mem.raw windows.netscan --output=treegrid
1. vol.py -f mem.raw --timeline windows.pslist windows.netscan windows.filescan (multi-plugin timeline)
1. 205–220: Every major plugin with every renderer + append-output + logging variations.
1. vol.py -f mem.raw windows.strings – Extract all strings
1. vol.py -f mem.raw linux.bash – Bash history
1. vol.py -f mem.raw windows.timeliner (if available) or manual timeline combos.
1. 224–230: Logging + quiet + parallel + cache variations.

1. 231–260: Linux & macOS Deep Dive + Cross-Platform
1. 231–245: Linux equivalents of all major Windows commands (pslist → psscan → lsof → malfind → kallsyms → ebpf → netfilter hooks).
1. 246–260: macOS equivalents (pslist → netstat → bash → malfind → kauth_listeners → trustedbsd).
1. 261–280+: Ultimate Nuclear Combos & Pro Tips

1. vol.py -f mem.raw windows.pslist windows.netscan windows.malfind --renderer=json > full.json (multi-plugin)
1. vol.py -f mem.raw windows.malfind --yara-rule suspicious.yar --dump -o IOCs
1. vol.py -f mem.raw --parallelism=Multiprocessing windows.psscan windows.filescan windows.yarascan
1. 264–280: 17 more insane combos (process + network + injection + registry + dump everything) + volshel one-liners + resume-style scripting tips.

Pro Tips & Edge Cases (2026)

Large dumps (>16GB): Use --parallelism=Threading or add --cache.
Smearing / inconsistent dumps: Prefer psscan over pslist, poolscanner.
Encrypted memory: Use windows.truecrypt or BitLocker plugins.
Resume / scripting: Pipe to jq or write Python wrapper.
Fast triage: windows.info + pslist + netscan + malfind (under 2 min).
Detection evasion: Modern EDR hides in userland – use psxview, ldrmodules, hollowprocesses.
Output overload: Always use --renderer=csv or json + | head -n 50.