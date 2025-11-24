-- GUI simples
local ScreenGui = Instance.new("ScreenGui", game.CoreGui)
local Botao = Instance.new("TextButton", ScreenGui)

Botao.Size = UDim2.new(0, 200, 0, 55)
Botao.Position = UDim2.new(0.05, 0, 0.3, 0)
Botao.BackgroundColor3 = Color3.fromRGB(0, 170, 0) -- VERDE
Botao.TextColor3 = Color3.new(1, 1, 1)
Botao.Text = "Auto farlends - By Efraim"
Botao.TextScaled = true
Botao.BorderSizePixel = 0
Botao.Draggable = true

local ativo = false

-- Lista das coordenadas
local coords = {
    Vector3.new(-2451, -116, 1803),
    Vector3.new(-2430, -116, 1783),
    Vector3.new(-2412, -116, 1803),
    Vector3.new(-2431, -116, 1822),
    Vector3.new(-2392, -116, 1888),
    Vector3.new(-2371, -116, 1908),
    Vector3.new(-2372, -116, 1869),
    Vector3.new(-2351, -116, 1889),
}

-- Botão liga/desliga
Botao.MouseButton1Click:Connect(function()
    ativo = not ativo
    Botao.Text = ativo and "Auto farlends ON - By Efraim" or "Auto farlends - By Efraim"
end)

-- Loop do teleporte
task.spawn(function()
    while true do
        if ativo then
            local player = game.Players.LocalPlayer
            local char = player.Character or player.CharacterAdded:Wait()
            local hrp = char:FindFirstChild("HumanoidRootPart")

            if hrp then
                for _, pos in ipairs(coords) do
                    if not ativo then break end
                    
                    hrp.CFrame = CFrame.new(pos)
                    task.wait(1) -- 1 segundo por teleporte
                end
            end
        end

        task.wait(0.1)
    end
end)
