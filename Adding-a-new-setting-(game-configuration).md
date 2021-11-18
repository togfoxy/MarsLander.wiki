Go to Menus.DrawSettingsMenu in menus.lua

Look for the second slab column in that procedure: `Slab.SetLayoutColumn(2)`

Copy and paste a checkbox for you to use as your checkbox. eg:

    if Slab.CheckBox(GAME_CONFIG.easyMode, "Easy mode") then

        GAME_CONFIG.easyMode= not GAME_CONFIG.easyMode

    end

Edit your checkbox text and GAME_CONFIG variable.

Determine where in the source code the new variable needs to be tested and impacting the game. eg:

    if GAME_CONFIG.easyMode and lander.money < 0 then

        lander.money = 0

    end

Test the new code and setting.

