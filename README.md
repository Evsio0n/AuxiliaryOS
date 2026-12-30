[**Open prefilled pull request on GitHub**](https://github.com/AuxiliaryOS/AuxiliaryOS/compare/master...Evsio0n:AuxiliaryOS:ui/responsive-shell?expand=1&title=Adapt%20the%20boot%20menu%2C%20launcher%20and%20file%20manager%20to%20mobile%20and%20desktop%20layouts&body=%23%23%20Changes%0A%0A-%20Share%20responsive%20sizing%20and%20font%20resources%20across%20the%20GUI.%20Include%20IBM%20Plex%20Sans%20subsets%20and%20WenQuanYi%20Micro%20Hei%20Mono%20with%20license%20files.%0A-%20Adjust%20boot%20selection%2C%20launcher%20columns%2C%20navigation%20and%20session%20actions%20for%20portrait%20and%20landscape%20screens.%0A-%20Adapt%20the%20file%20manager%20toolbar%20and%20pane%20layout%20to%20window%20size.%0A-%20Allow%20up%20to%2020%20seconds%20for%20the%20first%20app%20frame%20so%20slow%20launches%20under%20emulation%20can%20complete.%0A-%20Preserve%20matching%20uncached%20PCI%20ECAM%20reservations%20on%20x86_64%20so%20VirtIO%20devices%20work%20under%20OVMF.%20This%20fix%20is%20isolated%20in%20the%20first%20commit.%0A%0A%23%23%20Verification%0A%0ABooted%20the%20full%20x86_64%20system%20with%20QEMU%20TCG%2C%20q35%2C%20OVMF%20and%20VirtIO%20GPU%20and%20input.%20Tested%20the%20boot%20menu%2C%20light%20and%20dark%20themes%2C%20power%20confirmation%20and%20cancellation%2C%20and%20boot%20manager%20rescan%20at%20430%20%C3%97%20955.%20Checked%20landscape%20navigation%20and%20the%20session%20dialog%20at%20955%20%C3%97%20430%20with%20mobile%20mode%20selected.%20At%201280%20%C3%97%20800%2C%20maximized%20Files%2C%20opened%20%2Fetc%2C%20swapped%20panes%20and%20restored%20the%20window.%0A%0A%23%23%20QEMU%20screenshots%0A%0A%7C%20Boot%20selection%20%7C%20Dark%20launcher%20%7C%20Light%20launcher%20%7C%0A%7C%20---%20%7C%20---%20%7C%20---%20%7C%0A%7C%20!%5BBoot%5D(https%3A%2F%2Fraw.githubusercontent.com%2FEvsio0n%2FAuxiliaryOS%2F2882c784690d3db505302f8188a9e554d6c4b53c%2F01-boot.png)%20%7C%20!%5BDark%5D(https%3A%2F%2Fraw.githubusercontent.com%2FEvsio0n%2FAuxiliaryOS%2F2882c784690d3db505302f8188a9e554d6c4b53c%2F02-home.png)%20%7C%20!%5BLight%5D(https%3A%2F%2Fraw.githubusercontent.com%2FEvsio0n%2FAuxiliaryOS%2F2882c784690d3db505302f8188a9e554d6c4b53c%2F03-light.png)%20%7C%0A%0A**Landscape%20mobile%20layout%20%C2%B7%20955%20%C3%97%20430**%0A%0A!%5BLandscape%5D(https%3A%2F%2Fraw.githubusercontent.com%2FEvsio0n%2FAuxiliaryOS%2F2882c784690d3db505302f8188a9e554d6c4b53c%2F12-landscape-light.png)%0A%0A%3Cdetails%3E%0A%3Csummary%3EPower%20menu%2C%20confirmation%20and%20cancellation%3C%2Fsummary%3E%0A%0A%7C%20Power%20menu%20%7C%20Confirm%20%7C%20Back%20%7C%0A%7C%20---%20%7C%20---%20%7C%20---%20%7C%0A%7C%20!%5BMenu%5D(https%3A%2F%2Fraw.githubusercontent.com%2FEvsio0n%2FAuxiliaryOS%2F2882c784690d3db505302f8188a9e554d6c4b53c%2F04-power.png)%20%7C%20!%5BConfirm%5D(https%3A%2F%2Fraw.githubusercontent.com%2FEvsio0n%2FAuxiliaryOS%2F2882c784690d3db505302f8188a9e554d6c4b53c%2F05-confirm.png)%20%7C%20!%5BBack%5D(https%3A%2F%2Fraw.githubusercontent.com%2FEvsio0n%2FAuxiliaryOS%2F2882c784690d3db505302f8188a9e554d6c4b53c%2F06-back.png)%20%7C%0A%0A%3C%2Fdetails%3E%0A%0A**Files%20on%20the%20desktop%20%C2%B7%201280%20%C3%97%20800**%0A%0A!%5BSplit%20view%5D(https%3A%2F%2Fraw.githubusercontent.com%2FEvsio0n%2FAuxiliaryOS%2F2882c784690d3db505302f8188a9e554d6c4b53c%2F16-split.png)%0A%0A%5BAll%2018%20original%20QEMU%20captures%5D(https%3A%2F%2Fgithub.com%2FEvsio0n%2FAuxiliaryOS%2Ftree%2F2882c784690d3db505302f8188a9e554d6c4b53c)%0A%0A%23%23%20Limitations%0A%0AFiles%20took%2019.6%20seconds%20to%20display%20its%20first%20frame%20with%20three%20concurrent%20TCG%20guests.%20The%20longer%20timeout%20leaves%20little%20margin%20under%20that%20load.%20Light%20mode%20required%20changing%20session%20preferences.%20External%20OS%20boot%20and%20physical%20ARM%20hardware%20remain%20untested.)

# Adapt the boot menu, launcher and file manager to mobile and desktop layouts

## Changes

- Share responsive sizing and font resources across the GUI. Include IBM Plex Sans subsets and WenQuanYi Micro Hei Mono with license files.
- Adjust boot selection, launcher columns, navigation and session actions for portrait and landscape screens.
- Adapt the file manager toolbar and pane layout to window size.
- Allow up to 20 seconds for the first app frame so slow launches under emulation can complete.
- Preserve matching uncached PCI ECAM reservations on x86_64 so VirtIO devices work under OVMF. This fix is isolated in the first commit.

## Verification

Booted the full x86_64 system with QEMU TCG, q35, OVMF and VirtIO GPU and input. Tested the boot menu, light and dark themes, power confirmation and cancellation, and boot manager rescan at 430 × 955. Checked landscape navigation and the session dialog at 955 × 430 with mobile mode selected. At 1280 × 800, maximized Files, opened /etc, swapped panes and restored the window.

## QEMU screenshots

| Boot selection | Dark launcher | Light launcher |
| --- | --- | --- |
| ![Boot](https://raw.githubusercontent.com/Evsio0n/AuxiliaryOS/2882c784690d3db505302f8188a9e554d6c4b53c/01-boot.png) | ![Dark](https://raw.githubusercontent.com/Evsio0n/AuxiliaryOS/2882c784690d3db505302f8188a9e554d6c4b53c/02-home.png) | ![Light](https://raw.githubusercontent.com/Evsio0n/AuxiliaryOS/2882c784690d3db505302f8188a9e554d6c4b53c/03-light.png) |

**Landscape mobile layout · 955 × 430**

![Landscape](https://raw.githubusercontent.com/Evsio0n/AuxiliaryOS/2882c784690d3db505302f8188a9e554d6c4b53c/12-landscape-light.png)

<details>
<summary>Power menu, confirmation and cancellation</summary>

| Power menu | Confirm | Back |
| --- | --- | --- |
| ![Menu](https://raw.githubusercontent.com/Evsio0n/AuxiliaryOS/2882c784690d3db505302f8188a9e554d6c4b53c/04-power.png) | ![Confirm](https://raw.githubusercontent.com/Evsio0n/AuxiliaryOS/2882c784690d3db505302f8188a9e554d6c4b53c/05-confirm.png) | ![Back](https://raw.githubusercontent.com/Evsio0n/AuxiliaryOS/2882c784690d3db505302f8188a9e554d6c4b53c/06-back.png) |

</details>

**Files on the desktop · 1280 × 800**

![Split view](https://raw.githubusercontent.com/Evsio0n/AuxiliaryOS/2882c784690d3db505302f8188a9e554d6c4b53c/16-split.png)

[All 18 original QEMU captures](https://github.com/Evsio0n/AuxiliaryOS/tree/2882c784690d3db505302f8188a9e554d6c4b53c)

## Limitations

Files took 19.6 seconds to display its first frame with three concurrent TCG guests. The longer timeout leaves little margin under that load. Light mode required changing session preferences. External OS boot and physical ARM hardware remain untested.
