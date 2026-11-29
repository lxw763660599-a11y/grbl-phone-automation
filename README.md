# GRBL Phone Automation

**English** · [简体中文](README.zh-CN.md)

Tap a phone screen with a GRBL plotter's pen. A camera watches the screen, an AI or a YAML workflow plans normalized `u/v` targets, and a loopback-only HTTP/MCP service moves the pen.

No app to install, no ADB, no root, no iOS restrictions — it is a real physical touch, so it works on system dialogs and any third-party app.

> Windows only (tkinter console, CH340 serial, DirectShow/MSMF camera).
> The project started on a plotter whose firmware reports itself as `BtWriter`, which is why the source files and the portable executable keep that prefix.

## Why do it this way

- **Works across OSes**: Android, iOS, HarmonyOS — no debug authorization, no automation framework.
- **Never flagged as synthetic input**: to the phone it is an ordinary finger.
- **Can tap anything**: system prompts, notification shade, payment confirmations, any app.
- **The cost is speed**: roughly 1–3 s per touch depending on travel. Good for low-frequency, judgment-heavy automation; bad for bulk actions.

## How it works

```
        ┌──────────────┐  frames   ┌──────────────┐
        │    camera    │──────────▶│  AI / script │
        │ (iVCam, etc) │◀──────────│  plan a step │
        └──────┬───────┘  actions  └──────┬───────┘
               │                          │ normalized u/v
               │                          ▼
               │                  ┌──────────────┐
               │   park away      │ grbl_service │  127.0.0.1:8768
               ▼                  │ owns the port│
        ┌──────────────┐          └──────┬───────┘
        │  plotter pen │◀────────────────┘ G1 X/Y + Z press
        │ (GRBL/CH340) │
        └──────────────┘
```

1. The machine origin is the phone screen centre; every target is a screen fraction `u/v ∈ [0,1]`.
2. A calibrated affine matrix converts screen coordinates to machine XY, so the phone may sit at an angle.
3. Z only ever presses down; the pen is lifted by a spring, then logical Z is reset with `G92` (never send Z-up, it strips the gear).
4. After each action the head parks where it does not block the camera, and only then is a new frame pulled. **An API `ok` does not mean the tap landed** — always check the next frame.

## Requirements

- A GRBL plotter (developed and tested on a BtWriter / CH340 rig), travel ≥ 300×300 mm, Z travel about 9 mm.
- Phone clamped to the bed, screen centre roughly over the machine centre.
- A camera looking down at the screen: iVCam, DroidCam or a plain USB camera. Set its index in `tapper_config.json`.
- Python 3.10+.

## Quick start

```powershell
git clone https://github.com/lxw763660599-a11y/grbl-phone-automation.git
cd grbl-phone-automation
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

1. **Set up the rig.** The pen must reach every part of the screen, and the parked position must not block the camera. Nothing else may hold the serial port.
2. **Start the service.** Run `启动写字机控制服务.bat` (Windows: "start plotter control service") or `python grbl_service.py`. It binds `127.0.0.1:8768` only.
3. **Zero it.** In the console, put the pen tip on the screen centre and click "set current point as screen-centre zero", or run `python phone_tapper.py set-zero`. `status` must report `Idle` with `origin_valid: true`.
4. **Calibrate.** Open the console, open the sampling page served by `touch_server.py` in the phone browser, click "start / show markers", align the pen on each marker, tap and record, then fit and save after at least 3 non-collinear points.
5. **Try one tap.** `python phone_tapper.py tap 0.5 0.5`, then look at the camera frame to confirm where it landed.

```powershell
python phone_tapper.py status
python phone_tapper.py goto 0.5 0.5
python phone_tapper.py tap 0.5 0.5
python phone_tapper.py swipe 0.5 0.8 0.5 0.2
```

## Coordinates and calibration

- `u/v` are screen fractions, `(0,0)` top-left and `(1,1)` bottom-right. **Never use camera pixels as touch coordinates.**
- Calibration lives in `tapper_config.json` as `affine` (2×3 matrix) plus `screen_css_w/h` (the sampling page viewport). Uncalibrated rigs reject all touches.
- Sample points keep a 20 % margin from the screen edge; the border is extrapolated. Re-calibrate after changing phone, position or clamping.
- Contact depth differs across the screen. `z_contact_map` records `z_rest_mm` per `u/v` region — change one point at a time, never deepen without bound.
- The shipped `tapper_config.json` is an **uncalibrated template** (`affine: null`); you must calibrate before the first touch.

Reference accuracy from our 12-point fit: max error about 1.1 CSS px, 0.4 px on a centre re-check after reload.

## HTTP API

Loopback only, port `8768`.

| Method | Path | Notes |
|---|---|---|
| GET | `/health` | Build and feature flags |
| GET | `/api/status` | Grbl state, port, origin, travel and limit settings |
| GET | `/api/camera.jpg` | Latest frame; headers carry frame sequence, frame age and last action id |
| POST | `/api/tap` | `{"u":0.5,"v":0.5}` |
| POST | `/api/tap-sequence` | `{"points":[...]}`, up to 50 points, all validated up front, one park at the end |
| POST | `/api/swipe` | `{"u1":..,"v1":..,"u2":..,"v2":..,"duration_ms":600}` |
| POST | `/api/goto` | Lift-and-move to a screen coordinate |
| POST | `/api/stop` | Grbl feed hold |

The service **accepts no arbitrary G-code** — only the actions above, each checked against screen bounds, machine travel, Z travel and radius limits.

To type text, batch the on-screen keys into one `tap-sequence` and run it in a single pass. Parking after every keystroke is about ten times slower and changes the screen between keys.

## MCP: let an AI drive it

`phone_mcp_server.py` wraps everything into six tools. It only talks to `127.0.0.1:8768`; it never opens the serial port or emits G-code.

- `phone_status` — service, Grbl and origin check
- `phone_camera` — latest frame
- `phone_tap` / `phone_tap_sequence` / `phone_swipe` — action plus its matching fresh frame
- `phone_stop` — emergency feed hold

stdio config:

```json
{
  "mcpServers": {
    "grbl-phone": {
      "command": "python",
      "args": ["C:\\path\\to\\grbl-phone-automation\\phone_mcp_server.py"]
    }
  }
}
```

Streamable HTTP: `python phone_mcp_server.py --http` → `http://127.0.0.1:8769/mcp`.

## Fixed workflows and semi-auto AI

```powershell
# Replay a calibrated YAML with local OCR checkpoints
python workflow_runner.py run flows\wechat_nihao.yaml
# Outbound actions need explicit authorization
python workflow_runner.py run flows\wechat_nihao.yaml --approve-send
```

A workflow that sees a wrong title, keyboard, draft or post-send screen **stops and saves a screenshot** rather than guessing coordinates. The coordinates in `flows/` come from one specific rig and are structural examples only.

`ai-task` mode has the AI observe, plan, act, then re-check each step. It needs the optional `phone_automation` component (local GUI model + OCR + perspective correction), pointed at by an environment variable:

```powershell
$env:PHONE_AUTOMATION_HOME = "D:\path\to\phone_automation"
python workflow_runner.py ai-task "send 你好 in the current WeChat chat"
```

Without that component, fixed workflows, the GUI, the HTTP API and MCP all still work — only `ai-task` is unavailable.

## Portable build

```powershell
python -m PyInstaller --noconfirm --clean BtWriterPhone.spec
```

Or double-click `打包便携版.bat` ("build portable edition"). The output in `dist\BtWriterPhone\` copies to any Windows machine with no Python install; the target needs only the CH340 driver and a camera driver.

## Safety limits and known constraints

- Controller `$20/$21/$22` are all 0: **soft limits, hard limits and homing are all disabled.** The program relies on software bounds only, so you must zero it manually after every power-up.
- A serial dropout, Grbl alarm or service restart invalidates the origin; nothing homes automatically.
- Screen targets are limited to a 120 mm radius, the camera park point to 145 mm, pre-origin jogging to 30 mm. Anything beyond is refused.
- Spring-return pen: never hand-write a Z-up command, it strips the gear.
- Desktop icons may sit in edit mode; a slow press is read as a long-press. Plain taps use `z_down_feed: 1200`.
- A swipe must start XY **together with** the Z press, otherwise the start point is held about a second and the phone reads a long-press.
- Duplicate icons (two "WeChat" entries), global-search entry points and keyboard layout switches are common traps — verify the page title or content after every action.
- The camera can be owned by one process at a time; while the service holds it, nothing else (including a second service instance) can open it.
- Touch rate is low. Continuous pressing heats the tip and wears it down; this is not a bulk-tapping rig.

## Layout

```
grbl-phone-automation/
├─ grbl_service.py          # resident service: serial + motion + mapping + HTTP
├─ phone_camera.py          # camera backend (swappable)
├─ phone_tapper_gui.py      # tkinter console
├─ phone_tapper.py          # CLI
├─ touch_server.py          # touch sampling page (calibration)
├─ auto_calib.py            # automatic calibration (optional component)
├─ pressure_calib.py        # Z contact-depth calibration
├─ enable_speed_profile.py  # switch to the faster profile
├─ test_speed_profile.py    # offline regression + timing
├─ workflow_runner.py       # YAML workflows / semi-auto AI
├─ phone_mcp_server.py      # MCP adapter
├─ btwriter_app.py          # portable-edition entry point
├─ tapper_config.json       # device and calibration config (template)
├─ flows/                   # example workflow
└─ docs/FIELD-NOTES.md      # field notes from real failures
```

The launcher `.bat` files have Chinese names (they are Windows shortcuts for a Chinese-language workflow). Mapping:

| File | Meaning |
|---|---|
| `启动写字机控制服务.bat` | start the plotter control service |
| `启动手机触控界面.bat` | open the tkinter console |
| `启动手机MCP服务.bat` | serve MCP over Streamable HTTP on 8769 |
| `启动便携版.bat` | launch the packaged portable build |
| `打包便携版.bat` | build the portable edition |
| `启用加速.bat` | switch to the speed-v1 profile |
| `配置Codex MCP.bat` | write the MCP entry into Codex config |

## Contact

- Instagram: [liyuai68](https://www.instagram.com/liyuai68/)
- Douyin (TikTok China): 李玉ai
- WeChat: liyuweimeta

Issues and pull requests are welcome. For anything else, a DM works.

## License

MIT
