```lua
-- C8M3T GUI v2

local library = loadstring(game:HttpGet("https://raw.githubusercontent.com/xHeptc/Kavo-UI-Library/main/source.lua"))()

local window = library.CreateWindow({
    Name = "C8M3T GUI v2",
    LoadingTitle = "Loading UI...",
    IntroText = "Welcome to C8M3T GUI v2!",
    IntroIcon = "rbxassetid://4483345998",
    Theme = "Dark"
})

-- Set a Black and Red theme
window:SetTheme({
    BackgroundColor = Color3.fromRGB(30, 30, 30),  -- Dark Gray/Black
    TextColor = Color3.fromRGB(255, 255, 255),      -- White
    AccentColor = Color3.fromRGB(220, 0, 0),       -- Red
    ElementColor = Color3.fromRGB(45, 45, 45)       -- Slightly Lighter Gray
})

local codeTab = window:CreateTab("Code")
local scriptbloxTab = window:CreateTab("Scriptblox")

-- Code Tab
local codeSection = codeTab:CreateSection("Code Yourself")

local codeButton = codeSection:CreateButton("Open Code Editor")
codeButton.Callback = function()
    -- Implement a code editor here.  A simple prompt will do for demonstration.
    local code = game:GetService("UserInputService"):PromptForInput(
        "Enter your Lua code:",
        "Code Editor",
        "",
        false, -- hideCharacters
        function(input)
            -- Execute the code if the user provides input and doesn't cancel.
            if input and input ~= "" then
                local success, errorMessage = pcall(function()
                    loadstring(input)()
                end)

                if not success then
                    print("Error executing code: " .. errorMessage)
                    -- Optionally display the error to the user in a UI element.
                    library.Notification({
                        Title = "Error",
                        Content = "Error executing code: " .. errorMessage,
                        Duration = 5
                    })
                else
                    library.Notification({
                        Title = "Success",
                        Content = "Code executed successfully!",
                        Duration = 3
                    })
                end
            end
        end
    )
end

-- Scriptblox Tab
local scriptbloxSection = scriptbloxTab:CreateSection("Scriptblox Scripts")

local searchBox = scriptbloxSection:CreateTextBox("Search Scripts", "Enter script name...")

local executeButton = scriptbloxSection:CreateButton("Execute Script")

local scriptbloxScripts = {} -- Store fetched script data
local currentlyDisplayedScripts = {}

-- Add dropdown support
local scriptDropdown = scriptbloxSection:CreateDropdown("Select Script", {})

local function fetchScripts(query)
    local url = "https://scriptblox.com/api/scripts?query=" .. query
    local success, result = pcall(game.HttpGet, url)

    if success then
        local decodedResult = game.HttpService:JSONDecode(result)
        if decodedResult and decodedResult.data then
            scriptbloxScripts = decodedResult.data
            currentlyDisplayedScripts = scriptbloxScripts

            local dropdownOptions = {}
            for i, script in ipairs(scriptbloxScripts) do
                dropdownOptions[script.name] = i
            end
            scriptDropdown:Refresh(dropdownOptions)


            return true
        else
            library.Notification({
                Title = "Error",
                Content = "Failed to parse Scriptblox response.",
                Duration = 5
            })
            return false
        end
    else
        library.Notification({
            Title = "Error",
            Content = "Failed to fetch scripts from Scriptblox.",
            Duration = 5
        })
        return false
    end
end

local function executeSelectedScript(script)
    if script then
        local success, errorMessage = pcall(function()
            loadstring(game:HttpGet(script.rawUrl))()
        end)

        if not success then
            print("Error executing script: " .. errorMessage)
            library.Notification({
                Title = "Error",
                Content = "Error executing script: " .. errorMessage,
                Duration = 5
            })
        else
            library.Notification({
                Title = "Success",
                Content = "Script executed successfully!",
                Duration = 3
            })
        end
    else
        library.Notification({
            Title = "Error",
            Content = "No script selected.",
            Duration = 3
        })
    end
end

-- Load initial scripts (empty query)
fetchScripts("")

searchBox.Callback = function(text)
  fetchScripts(text)
  print("Searching for: ", text)
end


executeButton.Callback = function()
    local selectedScriptIndex = scriptDropdown.CurrentOption
    if selectedScriptIndex and scriptbloxScripts[selectedScriptIndex] then
        executeSelectedScript(scriptbloxScripts[selectedScriptIndex])
    else
        library.Notification({
            Title = "Error",
            Content = "No script selected or invalid selection.",
            Duration = 3
        })
    end
end
```
