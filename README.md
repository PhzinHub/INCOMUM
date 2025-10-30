if game.Placeld == 109983668079237 then
    name = "PHANTOM CLIENT"
    Discord = https://discord.gg/vsBkP36c9j
    Teleguiado = true 
    Antiban = true
    Antikick = true
    By = "Phantom Dev" 
    local  Library = loadstring(game:HttpGet("https://raw.githubusercontent.com/Phantom-Dev/Phantom-Client/main/UI-Library.lua"))()
    local Window = Library:CreateWindow(name)
    local Tab = Window:CreateTab("Main")
    Tab:CreateButton("Click Here To Join Discord", function()
        setclipboard(Discord)
    end)
    Tab:CreateToggle("Teleguiado", function(state)
        Teleguiado = state
    end)
    Tab:CreateToggle("Antiban", function(state)
        Antiban = state
    end)
    Tab:CreateToggle("Antikick", function(state)
        Antikick = state
    end)
    Tab:CreateLabel("By: "..By)
    key = "phantom123"# INCOMUM
