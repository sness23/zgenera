# zgenera

Running Symbolics Genera -- the Lisp Machine operating system from the 1980s -- on modern Linux.

Genera is widely regarded as one of the best programming environments ever created. It ran on Symbolics hardware (3600, Ivory, XL series) and provided a fully integrated Lisp development system with a graphical UI, object-oriented programming (Flavors), a hypertext documentation browser (Document Examiner), email (Zmail), a powerful editor (Zmacs), and an inspector -- all written in Lisp, all the way down to the microcode.

This project uses [qemu-opengenera](https://github.com/li-yiyang/qemu-opengenera) to run Open Genera 2.0 inside a QEMU virtual machine. The VM runs Ubuntu 18.04 with a VNC server, the VLM (Virtual Lisp Machine) emulator, and Genera 8.5 world files -- all provisioned automatically via cloud-init.

## How It Works

The architecture is layered:

```
Host machine (Linux x86_64)
  └── QEMU VM (Ubuntu 18.04 Bionic)
        ├── VNC server (ratpoison window manager)
        ├── NFS server (Genera filesystem access)
        ├── inetd (time/daytime services for Genera's clock)
        └── VLM emulator (snap4 port by Brad Parker)
              └── Genera 8.5 OS
```

The VLM is a software implementation of the Symbolics Lisp Machine architecture. It was originally written for the DEC Alpha (the first commercially available 64-bit CPU -- Lisp Machines need 64-bit tagged pointers). Brad Parker ported it to x86_64 Linux. The version used here includes NFSv3 support from [jachemich.de](http://www.jachemich.de/vlm/genera.html).

Genera communicates with the host via:
- **NFS** for filesystem access (the entire VM root is exported)
- **TCP time/daytime** services for clock synchronization
- **X11** for display (rendered inside VNC via ratpoison)
- **TAP networking** (10.0.0.1 = host, 10.0.0.2 = Genera)

## Prerequisites

- QEMU (`qemu-system-x86_64`)
- `genisoimage` or `mkisofs` (for building the cloud-init ISO)
- A VNC client (e.g., Remmina, TigerVNC, RealVNC, or macOS Screen Sharing)
- Internet connection (first build downloads ~500MB of artifacts)

On Debian/Ubuntu:

```bash
sudo apt-get install qemu-system-x86 genisoimage
```

## Setup

### Build the VM (first time only)

This downloads the Ubuntu cloud image, Genera world files, and VLM binary, then boots the VM with cloud-init provisioning:

```bash
cd qemu-opengenera
make qemu-install
```

The first boot takes several minutes while cloud-init installs packages (NFS, VNC, networking tools) and configures everything. You'll see the Ubuntu kernel boot log scrolling in your terminal. Wait until cloud-init finishes and the VM is idle.

### Run Genera (subsequent launches)

```bash
cd qemu-opengenera
make run
```

### Connect via VNC

Open your VNC client and connect to:

```
vnc://localhost:5902
Password: genera
```

### SSH into the VM (for debugging)

```bash
ssh -p 2333 ubuntu@localhost
```

## First Boot Configuration

When you connect via VNC, you should see the Genera cold boot screen with "Symbolics Open Genera 2.0". If you only see a white screen with a black status bar, SSH into the VM and run `restart-genera`.

On a successful boot, configure the system:

```
login Lisp-Machine
define site MyLispMachine
```

Then:
1. Left-click the value of "Namespace Server Name" and change it to `genera`
2. Left-click the value of "Unix Host Name" and change it to `genera-host`
3. Left-click `<end> uses these values` (or press the End key)
4. If prompted, press Return to login anonymously
5. Type `:reset network`

You now have a working Genera environment.

## Using Genera

### Switching Applications

Press `F1` (Select) followed by a letter:

| Key | Application |
|-----|-------------|
| `D` | Document Examiner (hypertext documentation) |
| `E` | Zmacs (editor) |
| `L` | Lisp Listener (REPL) |
| `I` | Inspector |
| `C` | Converse (chat) |
| `M` | Zmail (email) |
| `N` | Notifications |
| `P` | Peek (system monitor) |
| `T` | Terminal |
| `X` | Flavor Examiner |
| `?` | Help |

### Keyboard Mapping

Genera's keyboard had many modifier keys. On a modern keyboard via VNC:

| Genera Key | Modern Key |
|------------|------------|
| Control | Control |
| Shift | Shift |
| Meta | Left Alt |
| Super | Right Alt |
| Symbol | Right Super |
| Select | F1 |
| Function | F3 |
| Suspend | F4 |
| Resume | F5 |
| Abort | F6 |
| Square | F7 |
| Help | F12 |
| Rubout | Delete (not Backspace) |

### VNC Window Manager (ratpoison)

The VNC session uses ratpoison, a keyboard-driven window manager:

| Keys | Window |
|------|--------|
| `C-t 0` | xterm |
| `C-t 1` | snap4/genera console |
| `C-t 2` | Genera cold boot console |
| `C-t 3` | Genera main screen (default) |
| `C-t ?` | ratpoison help |

### Getting to Documentation

1. Press `F1` then `D` to open the Document Examiner
2. Left-click "Genera User's Guide" in the Current Candidates list
3. Use the scroll bar: Left-click scrolls down, Right-click scrolls up, Middle-click jumps to position
4. To search: Left-click "Show Candidates" and type a topic

### Split Screen (Documentation + Listener)

1. Shift-Right-Click anywhere
2. Left-click Split Screen -> Existing Window -> Standard Document Examiner 1
3. Click Existing Window -> Dynamic Lisp Listener 1
4. Click Do It
5. Resize windows with Shift-Right-Click -> Shape or Expand

### Try It Out

Once logged in, try:

```
Edit Definition read-from-string
```

This pulls source code from the host over NFS. Edit the definition, then compile with `M-x Compile Changed Definitions`.

## Caveats

- **Save World does not work reliably.** The VLM's X11 implementation has a bug that causes hangs during world saves on modern X servers. Use QEMU snapshots instead.
- **Resolution is fixed at 1440x900** (configured in provisioning). The original Symbolics 3600 ran at 1150x900.
- **Not especially stable.** The README for qemu-opengenera describes it as "sufficient for the casual explorer."
- **The VLM must run as root** inside the VM.
- **NFSv2 only.** Genera's NFS client only speaks NFSv2 (the jachemich world adds NFSv3 support).

## Project Structure

```
zgenera/
└── qemu-opengenera/          # Cloned from github.com/li-yiyang/qemu-opengenera
    ├── Makefile               # Orchestrates download, ISO build, QEMU launch
    ├── provision.sh           # Cloud-init script (installs NFS, VNC, VLM)
    ├── user-data              # Cloud-init user-data (triggers provision.sh)
    ├── meta-data              # Cloud-init metadata
    ├── provisioning/          # Config files deployed into the VM
    │   ├── dotVLM             # VLM configuration (network, memory, world path)
    │   ├── exports            # NFS exports
    │   ├── hosts              # /etc/hosts for genera/genera-host
    │   ├── inetd.conf         # Time/daytime services
    │   ├── run-genera         # Start script
    │   ├── stop-genera        # Stop script
    │   ├── restart-genera     # Restart script
    │   ├── vncpasswd          # VNC password file
    │   └── vncxstartup        # VNC startup (launches ratpoison + genera)
    ├── snap4/                 # VLM emulator files
    │   ├── genera             # VLM binary (x86_64 Linux)
    │   ├── Genera-8-5.vlod    # Genera 8.5 world image (~59MB)
    │   └── VLM_debugger       # VLM debugger
    ├── img/
    │   ├── genera.img         # QEMU disk image (Ubuntu 18.04, 20GB)
    │   └── cidata.iso         # Cloud-init ISO
    ├── notes/                 # Reference materials
    │   ├── lispm.txt          # VLM on Linux guide (from cliki.net)
    │   ├── patrick-collison.txt  # Patrick Collison's setup notes
    │   └── org.advogato.org-johnw.txt  # John Wiegley's detailed guide
    ├── screenshots/           # Screenshots of Genera running
    ├── README.md              # Upstream README
    └── TOUR.md                # Quick tour of the Genera UI
```

## Background

### What Was a Lisp Machine?

Lisp Machines were special-purpose computers designed from the ground up to run Lisp efficiently. Built at MIT starting in the late 1970s, they featured:

- **Tagged architecture**: Every memory word carried a type tag, enabling hardware-level type checking and garbage collection
- **A complete Lisp operating system**: No Unix underneath -- the OS, compiler, editor, debugger, window system, and network stack were all written in Lisp
- **Incremental compilation**: Change a function, recompile just that function, and the running system picks it up immediately
- **The most advanced IDE of its era**: Source-level debugging, cross-referencing, online documentation with hyperlinks (years before the web), presentation-based I/O where displayed objects are clickable and inspectable

Two companies commercialized Lisp Machines: **Symbolics** (founded 1980) and **Lisp Machines Inc. (LMI)**. Symbolics produced the 3600 series and later the Ivory processor. Their operating system, **Genera**, is what we're running here.

### The VLM

When the writing was on the wall for custom Lisp hardware, Symbolics created the **Virtual Lisp Machine** -- a software emulator that could run Genera on commodity hardware. It was originally written for the DEC Alpha, which was the first 64-bit processor available (Lisp Machines needed 64-bit words for tagged pointers).

**Brad Parker** later ported the VLM to x86_64 Linux. This port, distributed as **snap4**, is what makes it possible to run Genera today. The world image used here comes from [jachemich.de](http://www.jachemich.de/vlm/genera.html), which added NFSv3 support.

### Why Genera Matters

As Patrick Collison wrote: "Genera is one of the best environments for writing code that's been created for any language." It represents a road not taken in computing -- a world where the entire system, from hardware to UI, was designed as a coherent whole rather than accumulated layers of abstraction. Exploring it today is both a retrocomputing adventure and a source of ideas for what programming environments could be.

## Resources

- [qemu-opengenera](https://github.com/li-yiyang/qemu-opengenera) -- the QEMU wrapper used here
- [vagrant-opengenera](https://github.com/ynniv/vagrant-opengenera) -- the original Vagrant-based approach
- [og2vlm](https://github.com/JMlisp/og2vlm) -- actively maintained Debian-focused project
- [hanshuebner/vlm](https://github.com/hanshuebner/vlm) -- VLM C source code
- [Running Open Genera 2.0 on Linux](https://archives.loomcom.com/genera/genera-install.html) -- detailed install guide
- [VLM on Linux](http://www.jachemich.de/vlm/genera.html) -- NFSv3-capable world image
- [Open Genera on Linux (gist)](https://gist.github.com/oubiwann/1e7aadfc22e3ae908921aeaccf27e82d) -- another setup guide
- [Symbolics documentation archive](http://www.textfiles.com/bitsavers/pdf/symbolics/) -- original manuals
- [CLiki: VLM on Linux](https://www.cliki.net/VLM_on_Linux) -- community wiki
