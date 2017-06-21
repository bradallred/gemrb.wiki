## phase 1 (BG2 "testable")
- Finish wiring up TextArea with ScrollView (in progress)
    - will fix dialog/select options

- Update Map controls (should have a partial stash from before)

- Fix Inventory (haven't even looked yet, but I remember breaking it)

- Fix cursors (gemecontrol and inventory). easy to do; the groundwork is done, just need to add a few function calls mostly.

- presumably some minor bits that crop up

## phase 2 (update other game GUI scripts)
- MessageWindow.py is a big one, might be able to separate out some BG2 bits into a shared script

- Things that reference optionwin/actionwin/portwin

- other things that crop up

## phase 3 (SDL2)
- strip out touch input code

- update SDL2 driver for drawing

- implement touch events in EventManager and View classes

- relay touch input from SDL to EventManager

- no ideas yet how to fix opengl driver.

## phase 4 (merge)
- fix the remaining outstanding issues/bugs

## phase 5 (future niceties that are now possible)
- editable text areas working again

- removal/refactor of `Interface::HandleEvents`
    - most of this is simply wastefully (and expensively) redrawing everything because previously we had a single window buffer and had to do so
    
    - event callbacks can now be used for some things that weren't possible before

- reduction on get/setvar in GUIScript
    - our callbacks get the control/value passed in, so lookup is moot there

- cleanup some unnecessary GUIScript logic and/or consolidate some scripts
    - previously we had to do various checks on gametype simply because window/control ids differed
      if we assign aliases (all at once in some kind of window load handler) to these windows/controls
      much of that logic can be reduced and shared



