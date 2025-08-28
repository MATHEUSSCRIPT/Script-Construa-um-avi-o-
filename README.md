--// Carregando Rayfield
local Rayfield = loadstring(game:HttpGet("https://sirius.menu/rayfield"))()

--// Criando Janela
local Window = Rayfield:CreateWindow({
   Name = "Avião Hub",
   LoadingTitle = "Carregando GUI",
   LoadingSubtitle = "by Matheus",
   ConfigurationSaving = {
      Enabled = true,
      FolderName = "AviaoHub",
      FileName = "Config"
   },
   KeySystem = false
})

--// Variáveis
local flyDistance = 1000
local flySpeed = 100

--// Aba Voo
local FlyTab = Window:CreateTab("✈️ Voo", 4483362458)

-- Slider Distância do Voo
FlyTab:CreateSlider({
   Name = "Distância do Voo",
   Range = {100, 10000},
   Increment = 100,
   Suffix = "Studs",
   CurrentValue = 1000,
   Callback = function(Value)
       flyDistance = Value
       Rayfield:Notify({
          Title = "Distância Ajustada",
          Content = "Nova distância: "..Value.." studs",
          Duration = 2
       })
   end
})

-- Botão Launch
FlyTab:CreateButton({
   Name = "🚀 Launch",
   Callback = function()
       local player = game.Players.LocalPlayer
       local char = player.Character
       if char and char:FindFirstChild("HumanoidRootPart") then
           char.HumanoidRootPart.CFrame = char.HumanoidRootPart.CFrame * CFrame.new(0,0,-flyDistance)
           Rayfield:Notify({
              Title = "Launch",
              Content = "Você voou "..flyDistance.." studs!",
              Duration = 2
           })
       end
   end
})

-- Slider Fly Speed
FlyTab:CreateSlider({
   Name = "Fly Speed",
   Range = {50, 1000},
   Increment = 50,
   Suffix = "Velocidade",
   CurrentValue = 100,
   Callback = function(Value)
       flySpeed = Value
       local player = game.Players.LocalPlayer
       local char = player.Character
       if char and char:FindFirstChild("Humanoid") then
           char.Humanoid.WalkSpeed = flySpeed
           Rayfield:Notify({
              Title = "Fly Speed",
              Content = "Velocidade ajustada para "..flySpeed,
              Duration = 2
           })
       end
   end
})

--// Aba Dinheiro
local MoneyTab = Window:CreateTab("💰 Dinheiro", 4483362458)

MoneyTab:CreateButton({
   Name = "Duplicar Dinheiro",
   Callback = function()
       local player = game.Players.LocalPlayer
       local stats = player:FindFirstChild("leaderstats")
       if stats and stats:FindFirstChild("Money") then
           stats.Money.Value = stats.Money.Value * 2
           Rayfield:Notify({
              Title = "Dinheiro Duplicado",
              Content = "Novo saldo: "..stats.Money.Value,
              Duration = 2
           })
       else
           Rayfield:Notify({
              Title = "Erro!",
              Content = "Não foi possível duplicar o dinheiro!",
              Duration = 2
           })
       end
   end
})
