# IFS 1.0.150 + PureTip Controller display 4.1.40 - bench checklist

1.0.150 contains everything in 1.0.149 (run `BENCH-TEST-1.0.149.md` first), plus the
PureTip Controller display choice. Use a real PureTip Controller station with high voltage, tip sensor,
prox sensor and the RS232 safety-loop plug. Windows PC, 4D USB programmer on the display.

## A. Install 4.1.40 from the app
1. Firmware screen -> display type "Universal Controller 4.1 (PureTip Controller)" -> choose
   **4.1.40 (new)** -> Flash. Expect: program flash OK, then "Card graphics" progress
   (about 11 minutes: writing then checking each file), then "ok".
2. The panel restarts on the PureTip Controller screens and reads FW 4.1.40.

## B. Safety, with HV connected (do these before any customer gets 4.1.40)
1. **Boot with prox enabled:** set prox mode on, power-cycle. Scope or meter the HV relay line:
   it must stay off for the whole boot.
2. **Safety loop:** unplug the RS232 safety-loop plug. Nothing may fire (tips, prox, Fire button,
   serial 'A'). Plug it back: the unit works again without a power cycle.
3. **Tips:** power-cycle, tips in -> plasma; tips out -> off within 1-2 s. Wait for idle, tips in
   again -> plasma fires again. Repeat 5 times.
4. **Fire / Stop:** Plasma Control -> Fire -> timed cycle with the pump running. Stop -> stops.
   Fire again -> fires.
5. **Automation (PLC) mode:** in automation mode the prox/PLC trigger fires, tips alone do not.
6. **Serial during a cycle:** with serial control on, start a tip cycle, send 'A' on the PLC port:
   it must be refused while the cycle runs.

## C. Going back
1. Firmware screen -> **4.1.39C (previous - use to go back)** -> Flash. Expect program flash only,
   no card step. Panel boots the old screens (not stuck on "Mounting...") and works as before.
2. Choose 4.1.40 again: the card step finds the graphics already there and skips them.

Report each line pass/fail. Release (pointing `latest.json` at 1.0.150) only after all pass.
