# PadSense License Agreement

This license applies to the PadSense CE software and, unless a file states
otherwise, to all contents of this repository. Third-party components bundled
with or installed by PadSense are governed by their own licenses (see the
Third-party software section of the README and the THIRD-PARTY-NOTICES file
installed with the software).

---

PADSENSE END USER LICENSE AGREEMENT

This End User License Agreement ("Agreement") is between you ("you") and the
publisher of PadSense, Ninetail Development LLC ("Licensor"). By
installing or using PadSense (the "Software"), you accept this Agreement. If
you do not agree, do not install or use the Software.

**1. LICENSE GRANT.** Licensor grants you a personal, non-exclusive, non-transferable, revocable
license to install and use the Software, free of charge, on Windows devices
that you own or control, for personal, non-commercial purposes.

**2. RESTRICTIONS.** Except to the extent applicable law permits despite this limitation, you may
not: (a) copy the Software other than as reasonably necessary to use it;
(b) modify, adapt, translate, or create derivative works of the Software;
(c) reverse engineer, decompile, or disassemble the Software; (d) rent,
lease, lend, sell, sublicense, or redistribute the Software; (e) remove or
alter any proprietary notices; or (f) use the Software to violate any law or
any third party's terms of service.

**3. THIRD-PARTY COMPONENTS.** The installer bundles and installs third-party software that is NOT part of
the Software and is NOT licensed under this Agreement:

  - usbip-win2 (BSD 2-Clause)  https://github.com/vadimgrn/usbip-win2
  - HidHide    (MIT)           https://github.com/nefarius/HidHide
  - Microsoft Visual C++ Redistributable (Microsoft Software License Terms)

Those components are governed solely by their own licenses, reproduced in
THIRD-PARTY-NOTICES.txt installed alongside the Software. Nothing in this
Agreement restricts any rights those licenses grant you.

The Software also incorporates open-source code compiled into it, including
opus-pure (BSD 3-Clause) and Rust libraries under the MIT and Unicode
licenses, used under their permissive licenses; see THIRD-PARTY-NOTICES.txt
for the full notices.

**4. SYSTEM CHANGES.** The Software installs and relies on kernel-mode drivers (usbip-win2 and
HidHide). It also installs a helper service that runs with system
privileges: the service hides your physical controller from other
applications while a bridge is active and, when the installer has recorded
that a newer usbip-win2 driver is due, installs that driver the next time
Windows starts. If you choose, the Software starts when you sign in, through
an entry in your Windows startup list. The Software stores settings in the
Windows registry. The installer attempts to create a System Restore point
before making changes. The uninstaller reverses the changes it made and
removes the drivers only if PadSense installed them; an older usbip-win2
driver that cannot be removed safely while Windows is running is left
installed, and the uninstaller tells you so.

The Software can optionally serve your controller over a network so that
another device may attach it (the "remote bridging" feature). When you enable
this, the controller is exposed to other hosts on the network WITHOUT
authentication. You are solely responsible for the security of any network on
which you enable it, and you assume all risk arising from exposing your
controller in this way.

**5. ONLINE GAMES AND ANTI-CHEAT.** The Software presents a virtual (emulated) game controller to your system.
Some games, platforms, and anti-cheat systems restrict or penalize input
emulation. You are solely responsible for complying with the rules of any
game or service you use with the Software, and you assume all risk of
enforcement actions, including account suspensions or bans.

**6. NO AFFILIATION WITH SONY.** PadSense is an independent project. It is not affiliated with, endorsed by,
or sponsored by Sony Interactive Entertainment. "PlayStation" and
"DualSense" are trademarks of Sony Interactive Entertainment Inc. and are
used only to describe compatibility.

**7. FREE VERSION; UPDATES; DONATIONS.** This version of the Software is provided free of charge. Licensor may
release updates or paid editions under different terms and has no obligation
to provide updates, features, or support. Donations are voluntary and do not
purchase any product, service, or obligation.

**8. INTELLECTUAL PROPERTY.** The Software is licensed, not sold. Licensor retains all rights not
expressly granted in this Agreement. The "PadSense" name and associated
logos may not be used without permission.

**9. TERMINATION.** This Agreement terminates automatically if you breach it. Upon termination,
you must stop using and uninstall the Software. Sections 3, 5, 6, 8, and 10
through 13 survive termination.

**10. NO WARRANTY.** THE SOFTWARE IS PROVIDED "AS IS" AND "AS AVAILABLE", WITHOUT WARRANTY OF ANY
KIND, EXPRESS OR IMPLIED, INCLUDING WITHOUT LIMITATION ANY WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE, TITLE, AND
NON-INFRINGEMENT. LICENSOR DOES NOT WARRANT THAT THE SOFTWARE WILL BE
ERROR-FREE OR UNINTERRUPTED, OR THAT IT WILL WORK WITH ANY PARTICULAR GAME,
CONTROLLER, DRIVER, OR SYSTEM CONFIGURATION.

**11. LIMITATION OF LIABILITY.** TO THE MAXIMUM EXTENT PERMITTED BY LAW, LICENSOR SHALL NOT BE LIABLE FOR ANY
INDIRECT, INCIDENTAL, SPECIAL, CONSEQUENTIAL, OR PUNITIVE DAMAGES, OR FOR
ANY LOSS OF DATA, PROFITS, GAME PROGRESS, OR ACCOUNTS, ARISING OUT OF OR
RELATING TO THE SOFTWARE OR THIS AGREEMENT, EVEN IF ADVISED OF THE
POSSIBILITY OF SUCH DAMAGES. LICENSOR'S TOTAL AGGREGATE LIABILITY SHALL NOT
EXCEED THE AMOUNT YOU PAID FOR THE SOFTWARE (ZERO FOR THIS FREE VERSION) OR
TEN U.S. DOLLARS (US $10), WHICHEVER IS GREATER. SOME JURISDICTIONS DO NOT
ALLOW CERTAIN WARRANTY OR LIABILITY LIMITATIONS, SO PARTS OF SECTIONS 10 AND
11 MAY NOT APPLY TO YOU.

**12. GOVERNING LAW.** This Agreement is governed by the laws of the Commonwealth of Virginia, USA,
without regard to its conflict-of-laws rules.

**13. GENERAL.** This Agreement is the entire agreement between you and Licensor concerning
the Software and supersedes any prior communications. If any provision is
held unenforceable, the remainder remains in effect. A failure to enforce a
provision is not a waiver of it.

Contact: https://ko-fi.com/sundaymoments

Copyright (c) 2026 Ninetail Development LLC. All rights reserved.
