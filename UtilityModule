local Utility = {}

local Players = game:GetService("Players")
local TweenService = game:GetService("TweenService")
local RunService = game:GetService("RunService")
local HttpService = game:GetService("HttpService")

-- Player

function Utility.GetCharacter(Player)
	return Player and Player.Character or nil
end

function Utility.GetHumanoid(Player)
	local Char = Utility.GetCharacter(Player)
	return Char and Char:FindFirstChildOfClass("Humanoid") or nil
end

function Utility.GetRootPart(Player)
	local Char = Utility.GetCharacter(Player)
	return Char and Char:FindFirstChild("HumanoidRootPart") or nil
end

function Utility.IsAlive(Player)
	local Humanoid = Utility.GetHumanoid(Player)
	return Humanoid and Humanoid.Health > 0 or false
end

function Utility.FindPlayer(Partial)
	Partial = Partial:lower()
	for _, Player in ipairs(Players:GetPlayers()) do
		if Player.Name:lower():sub(1, #Partial) == Partial then
			return Player
		end
	end
	return nil
end

function Utility.GetPlayerFromCharacter(Character)
	return Players:GetPlayerFromCharacter(Character)
end

-- Math

function Utility.Round(Number, Decimals)
	local Factor = 10 ^ (Decimals or 0)
	return math.round(Number * Factor) / Factor
end

function Utility.Lerp(A, B, T)
	return A + (B - A) * T
end

function Utility.Clamp(Value, Min, Max)
	return math.clamp(Value, Min, Max)
end

function Utility.RandomFloat(Min, Max)
	return Min + math.random() * (Max - Min)
end

function Utility.RandomInt(Min, Max)
	return math.random(Min, Max)
end

function Utility.Map(Value, InMin, InMax, OutMin, OutMax)
	return OutMin + ((Value - InMin) / (InMax - InMin)) * (OutMax - OutMin)
end

-- Tables

function Utility.TableContains(Table, Value)
	for _, V in ipairs(Table) do
		if V == Value then return true end
	end
	return false
end

function Utility.TableFind(Table, Value)
	for Index, V in ipairs(Table) do
		if V == Value then return Index end
	end
	return nil
end

function Utility.ShuffleTable(Table)
	local Result = table.clone(Table)
	for Index = #Result, 2, -1 do
		local RandomIndex = math.random(1, Index)
		Result[Index], Result[RandomIndex] = Result[RandomIndex], Result[Index]
	end
	return Result
end

function Utility.MergeTables(TableOne, TableTwo)
	local Result = table.clone(TableOne)
	for Key, Value in pairs(TableTwo) do
		Result[Key] = Value
	end
	return Result
end

function Utility.TableLength(Table)
	local Count = 0
	for _ in pairs(Table) do
		Count += 1
	end
	return Count
end

-- Strings

function Utility.Trim(Str)
	return Str:match("^%s*(.-)%s*$")
end

function Utility.StartsWith(Str, Prefix)
	return Str:sub(1, #Prefix) == Prefix
end

function Utility.EndsWith(Str, Suffix)
	return Str:sub(-#Suffix) == Suffix
end

function Utility.Split(Str, Separator)
	local Parts = {}
	for Part in Str:gmatch("[^" .. Separator .. "]+") do
		table.insert(Parts, Part)
	end
	return Parts
end

function Utility.Capitalize(Str)
	return Str:sub(1, 1):upper() .. Str:sub(2):lower()
end

function Utility.FormatNumber(Number)
	local Str = tostring(math.floor(Number))
	local Result = ""
	local Count = 0
	for Index = #Str, 1, -1 do
		Count += 1
		Result = Str:sub(Index, Index) .. Result
		if Count % 3 == 0 and Index ~= 1 then
			Result = "," .. Result
		end
	end
	return Result
end

function Utility.FormatTime(Seconds)
	local Minutes = math.floor(Seconds / 60)
	local Secs = math.floor(Seconds % 60)
	return string.format("%02d:%02d", Minutes, Secs)
end

-- CFrame / Vector3

function Utility.LerpCFrame(CFrameA, CFrameB, T)
	return CFrameA:Lerp(CFrameB, T)
end

function Utility.GetLookVector(Part)
	return Part.CFrame.LookVector
end

function Utility.FlatDistance(PositionA, PositionB)
	local Diff = PositionA - PositionB
	return Vector2.new(Diff.X, Diff.Z).Magnitude
end

function Utility.Distance(PositionA, PositionB)
	return (PositionA - PositionB).Magnitude
end

function Utility.MoveToward(Current, Target, MaxDelta)
	local Diff = Target - Current
	local Dist = Diff.Magnitude
	if Dist <= MaxDelta or Dist == 0 then
		return Target
	end
	return Current + (Diff / Dist) * MaxDelta
end

-- Tweening

function Utility.Tween(Instance, Properties, Duration, Style, Direction)
	Style = Style or Enum.EasingStyle.Quad
	Direction = Direction or Enum.EasingDirection.Out
	local Info = TweenInfo.new(Duration, Style, Direction)
	local TweenObj = TweenService:Create(Instance, Info, Properties)
	TweenObj:Play()
	return TweenObj
end

function Utility.TweenAsync(Instance, Properties, Duration, Style, Direction)
	local TweenObj = Utility.Tween(Instance, Properties, Duration, Style, Direction)
	local Completed = false
	TweenObj.Completed:Connect(function()
		Completed = true
	end)
	repeat task.wait() until Completed
end

-- Instances

function Utility.WaitForChildTimeout(Parent, Name, Timeout)
	local Start = os.clock()
	while not Parent:FindFirstChild(Name) do
		if os.clock() - Start >= (Timeout or 5) then
			return nil
		end
		task.wait()
	end
	return Parent:FindFirstChild(Name)
end

function Utility.DeepClone(Instance)
	return Instance:Clone()
end

function Utility.ClearChildren(Parent, ClassName)
	for _, Child in ipairs(Parent:GetChildren()) do
		if not ClassName or Child:IsA(ClassName) then
			Child:Destroy()
		end
	end
end

function Utility.GetAllDescendantsOfClass(Parent, ClassName)
	local Result = {}
	for _, Descendant in ipairs(Parent:GetDescendants()) do
		if Descendant:IsA(ClassName) then
			table.insert(Result, Descendant)
		end
	end
	return Result
end

-- Misc

function Utility.UUID()
	return HttpService:GenerateGUID(false)
end

function Utility.Debounce(Func, Cooldown)
	local LastCall = 0
	return function(...)
		local Now = os.clock()
		if Now - LastCall >= Cooldown then
			LastCall = Now
			return Func(...)
		end
	end
end

function Utility.SafeCall(Func, ...)
	local Success, Result = pcall(Func, ...)
	if not Success then
		warn("[Utility] SafeCall failed: " .. tostring(Result))
	end
	return Success, Result
end

function Utility.WaitUntil(Condition, Timeout)
	local Start = os.clock()
	while not Condition() do
		if Timeout and os.clock() - Start >= Timeout then
			return false
		end
		task.wait()
	end
	return true
end

function Utility.Retry(Func, MaxAttempts, Delay)
	MaxAttempts = MaxAttempts or 3
	Delay = Delay or 1
	for Attempt = 1, MaxAttempts do
		local Success, Result = pcall(Func)
		if Success then return Result end
		if Attempt < MaxAttempts then task.wait(Delay) end
	end
	return nil
end

return Utility
