# *Celestial Uprising's Experimental Immutable Research OS*

## *Devious Bootc Image w/ ZFS & NVIDIA* *AOCC v6 + LTO* + *Lesbidoodle Rabbit Coven Magic* = *Lamuella*

## *The rabbits have been hard at work!* *Lamuella is returning to alpha state, for the best reasons possible:*

### *Alpha image in final testing stages --> release is imminent!*

*The vast majority of packages have already been compiled from source; with the AOCCv6 compiler where possible*
- *With a minimum optflag spec of:*
    - -march=znver3
    - -mtune=znver3
    - -O3
    - -flto=full
    - -zopt
    - -fuse-ld=lld
- *Addition common optflags where possible (so far):*
    - -fscalar-transform
    - -floop-transform
    - -faggressive-loop-transform
    - -fremap-arrays
    - -fstruct-layout=7
    - -fveclib=AMDLIBM
    - -l:libamdlibm.a
    - -fPIC

*Static Linking Policy:*
- *The general long-term build goal is static linking of all non-GCC dependencies*
- *Dynamic linking against the GCC/glibc runtime is fine as GCC runtimes are guaranteed:*
    - libc.so.6
    - libm.so.6
    - libgcc_s.so.1
    - libstdc++.so.6
*Dynamic linking is intended to be reserved for efficiency related to the core OS:*:
    - binaries should require as few runtime dependencies as possible
    - this project does not have binary size as a goal; however any useless bloat is unwanted
    - `project: Firefly` regulary rebuilds containerfiles as processes are refined

### OS Highlights
- *Description*
    - This is an experimental research operating system, intended to push the functional and performant boundaries of reasonably-purchasable hardware 
    - The Celestial Uprising team has modeled this Bootc Image Operating System on the general structure and security model of Fedora-Bootc:44
    - Using `Project Firefly` as a Repo for this OS, we are in the process of migrating to a fully source built system
    - *FUTURE:*
        - A kernel (with zfs & ryzenSMU built-in; and compiled by Project Firefly) is is coming very soon!!!
            - kernel w/ zfs builds ... needs integration and testing
            - kernel w/ zfs + ryzensmu not building successfully yet,... (get ready,...)
        - CharismaticLlama + CharismaticWhisper will come preinstalled soon, as well
        - PGO + BOLT on all packages after source migration has been completed
- *Packages*
    - *Elio* | rapid & beautiful rusty file-manager 
    - *Flyline* | bash plugin, cause thinking shouldn't require spelling degrees
    - *Corgi* | modern-day herdr & t-mux replacement with intense QoL improvements
    - *Tidemail* | beautiful tui mail client, compatible with gmail and 365
    - *Neovim* | cli Editor, with lazyvim preinstalled
    - *Siltide, Nvtop, Btop* | detailed insights for all type of hardware
    - *Pi-Bolt* | Pi harness; pre-compiled for maximum speed with functionally elegant plugins OOTB
    - *Tailscale* | wireguard infused protocol, vpn, secure access, and pseudo-local networking
    - *Kmon, Netop* | constructively useful administrative tools
    - *Pastel* | color picker, color-code converter, color-code look-up tool - all in the terminal
    - *Rhun* | IDE written in assembly, truly absurd speed in a slim footprint
    - *Kitty* | terminal emulator, preconfigured for Celestial-Uprising and assigned to `CapsLock+Enter`
    - *Zen-Browser* | lightweight, built on the Gecko Engine, compatible with Firefox accounts
    - *Niri* | rust built tiling window manager of the future
    - *Ironbar* | beautiful & rusty top-bar rebuilt by the Celestial Uprising team
    - *Rofi* | launcher, preconfigured for Celestial-Uprising and assigned to `CapsLock+d`

### Installation

    sudo bootc switch ghcr.io/celestial-uprising/lamuella:latest

## *The only zone on Ursa Minor Beta where it is always early evening, built exclusively for nightclubs.*

## *Celestial-Uprising is proudly built for all, by lesbidoodles and their coven of magical rabbits*

## *Acknowledgements*

To my wife: the love of my life- my savior and queen; who has provided all the carrots, hay, and cabbage a bunny could fit in her shnozz.

*Thank you, Ma'am!*
