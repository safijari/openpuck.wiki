# PS5 Console Mode Hardware (MAX3421E + Auth Adapter)

![Finished wiring: UHS mini v2.0 shield (left) to a V1940 Pro Micro nRF52840 (right)](images/ps5-mod-4-wiring.jpg)

**Capability:** Mode 13 ("PS5 console (auth adapter)") lets OpenPuck drive a real PS5. A PS5 only accepts third-party wired controllers that pass Sony's challenge/response check, and it rejects input reports that aren't signed. The firmware can't do either itself, so it borrows a licensed **P5General-class auth adapter** (tested: **P5 NEX Plus**, USB `2B81:0101`). The adapter plugs into a small MAX3421E USB-host board wired to the Pro Micro over SPI. The puck relays the console's auth challenge to the adapter, and every input report goes through the adapter to be signed. It's the same scheme as GP2040-CE's P5General mode. Protocol details are in [`docs/PS5_AUTH.md`](https://github.com/safijari/OpenPuck/blob/main/docs/PS5_AUTH.md).

**Why the extra board:** the nRF52840 has one USB controller, it can only act as a USB *device*, and it's already talking to the PS5. The adapter is also a USB device, so it needs a USB *host* to plug into. The MAX3421E provides one.

**Level of effort:** Basic soldering, plus two trace cuts with a hobby knife. You'll need a multimeter.

> [!TIP]
> **Don't want to cut traces?** Use the **Adafruit USB Host FeatherWing (#5858)** instead. It has its own 5 V booster for the USB-A port, so it needs no modification. Wire SCK/MOSI/MISO as below, its pin **10** (CS) to `024`, 3V to VCC, GND to GND, and its **USB** pin to RAW. Leave its RST unconnected: on that board, RST resets the Feather, not the MAX3421E. The rest of this page covers the cheap blue "USB Host Shield mini" clones, which need the mod.

**Bill of materials:**
| Qty | Part |
|---|---|
| 1 | Pro Micro nRF52840 running OpenPuck (shown: V1940 clone; nice!nano / SuperMini also work) |
| 1 | "USB Host Shield mini" MAX3421E board, 3.3 V (shown: **UHS mini v2.0** clone, e.g. GODIYMODULES on Amazon) |
| 1 | P5General-class PS5 auth adapter (tested: P5 NEX Plus) |
| ~30 cm | Thin hookup wire |
| — | Hobby knife, multimeter, soldering iron |

## Why the shield needs modifying

On these shields, the USB-A jack's 5 V line (VBUS) is tied to the board's **3.3 V rail**. As shipped, the adapter only gets 3.3 V. If you fed 5 V into it, the 5 V would back-feed into the MAX3421E and the Pro Micro's 3.3 V rail. The fix is to cut the jack's VBUS pin off the 3.3 V net, then feed it 5 V on its own.

On the **UHS mini v2.0** clone, that same 3.3 V trace also feeds the 2.2 kΩ (`2K2`, R5) pull-up on the chip's reset pin. So after the cut, **MAX_RST must be wired to VCC**. Without that wire, the chip sits in reset: it still answers on SPI, but its oscillator never starts, and the puck can't see the adapter.

## Step 1: Confirm the board needs the cut

![Continuity check between the VBUS pad and VCC](images/ps5-mod-1-probe.jpg)

With nothing powered, put the meter on continuity and probe the **VBUS** pad against **VCC**.

- **No beep:** your board doesn't tie them together. Skip to step 3 and feed 5 V into the VBUS pad.
- **Beep:** do step 2.

## Step 2: Isolate the jack's VBUS pin

![Back of the shield: jack pin A (VBUS) and the VBUS pad](images/ps5-mod-2-jack-pin.jpg)

1. **Find the jack's VBUS pin.** On the back, the USB-A jack has four small pins. Probe the **VBUS pad (B)** against the outer pin on its side, **jack pin A**. It should beep. The middle two pins are the data lines.

![Front of the shield: the two VBUS trace cuts, C and D](images/ps5-mod-3-cut.jpg)

2. **Cut the trace leaving pin A, in two places.** On the front, the trace runs from the jack down to the `2K2` resistor (R5).
   - **C:** cut it right next to the jack.
   - **D:** cut it again just below the fork under C, on the branch that runs down to the `2K2` resistor.

   For each cut, make two parallel knife scores about 1 mm apart and pick out the copper between them.
3. **Re-test: jack pin A to VCC must now be silent.** If it still beeps, there's another path. Cut every trace leaving pin A until pin A no longer beeps to VCC. Don't touch the traces around the 12 MHz crystal.
4. Afterwards the VBUS pad is usually left on the 3.3 V side, or floating. Don't use it.

> [!WARNING]
> Check with the meter after every cut. Jack pin A must be open to VCC before you ever put 5 V on it. Otherwise you feed 5 V straight into the nRF52840's 3.3 V rail.

## Step 3: Wire it up

Shield labels are on the back. On the V1940 Pro Micro, each label sits **below** its pad.

| UHS mini (back) | Pro Micro | Notes |
|---|---|---|
| CLK | `017` (D2) | |
| MOSI | `020` (D3) | |
| MISO | `022` (D4) | |
| SS (right column) | `024` (D5) | Not the inner-column SS |
| VCC | VCC (3.3 V) | |
| **MAX_RST** | VCC (3.3 V) | **Required** after the cut (see above) |
| GND | GND | Should beep to the jack's metal shell |
| **Jack pin A** | **RAW** (5 V) | Use the VBUS pad instead only if step 1 didn't beep |
| INT, GPX, VBUS pad | leave unconnected | The firmware polls the chip |

**5 V source:** the V1940's `RAW` pin is the USB-C 5 V after the input diode. Other boards (nice!nano, SuperMini) have no RAW pin. On those, tap 5 V at the USB-C connector or its diode instead. Their `B+` is the **battery** pin, not 5 V.

## Step 4: Check the rails before plugging in the adapter

Plug the puck into USB, with the adapter **not** connected, and measure to GND:

| Point | Expect |
|---|---|
| RAW | ~4.7–5 V |
| Jack pin A | ~5 V |
| Shield VCC | ~3.3 V |

Then unplug and check that **RAW to VCC is open**. If it beeps, stop: 5 V is reaching the 3.3 V rail.

## Step 5: Firmware and bring-up

1. Flash current OpenPuck firmware. Select **mode 13, "PS5 console (auth adapter)"** in the WebUSB panel.
   - Like the other clean PlayStation modes, mode 13 drops WebUSB.
   - To get back to the panel, hold all four back paddles + A on the controller, which returns to Steam mode.
2. Plug the adapter into the shield's USB-A jack. The puck starts the USB host about 3 s after boot. The LED shows the state:

| LED | Meaning |
|---|---|
| Even ~1 Hz blink | MAX3421E not running: no chip on SPI, or held in reset (check the MAX_RST wire) |
| Slow blink | Chip running, adapter not detected (check 5 V on jack pin A) |
| Solid | Adapter up and signing |

The P5 NEX's own LED blinks red until a host drives it, then turns green.

3. **Optional bench check without a PS5:** plug the puck into a computer and run `uv run --no-project --with hid tools/p5_check.py` from the repo. It should report the `Activtor` / `P5General` identity and a signed input stream.
4. Plug the puck into the PS5 and connect the Steam Controller. The console authenticates within a few seconds.

## Limits

- One puck plus one adapter gives you one controller. Each extra controller needs its own puck and adapter.
- A real DualSense can't stand in for the adapter. The PS5 checks an AES-CMAC on every input report, and a DualSense only signs its own physical input.
- Only `2B81:0101` adapters are recognised.
