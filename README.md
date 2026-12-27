-- ===== SETTINGS =====
local KHU_1 = { "MaisonBrulee", "BureauDePoste", "MagasinGeneral",
    "GrandInn", "Boulangerie", "MaisonFiancee", "CavesFiancee", "Chapelle" }
local KHU_2 = { "Entrepot", "Cimetiere", "CabanesPecheurs", "Catacombes" }
local QUAI_GAN = 25 -- dodge when the monster is closer than this (studs)
local XA = 40 -- loot / come down only where the monster is farther than this
local CAO = 60 -- how high to fly while dodging
local KHU_ALL = { "Entrepot", "Cimetiere", "CabanesPecheurs", "Catacombes",
    "MaisonBrulee", "BureauDePoste", "MagasinGeneral", "GrandInn",
    "Boulangerie", "MaisonFiancee", "CavesFiancee", "Chapelle" }
-- words in the on-screen hint "SEARCH THE ... FOR" (order matters)
local GOI_Y = {
    { "LIGHTHOUSE", { "Lighthouse" } }, { "WAREHOUSE", { "Entrepot" } },
    { "FISHING", { "CabanesPecheurs" } }, { "CEMETERY", { "Cimetiere" } },
    { "GRAVEYARD", { "Cimetiere" } }, { "CATACOMB", { "Catacombes" } },
    { "CHAPEL", { "Chapelle" } }, { "CHURCH", { "Chapelle" } },
    { "CELLAR", { "CavesFiancee" } }, { "INN", { "GrandInn" } },
    { "STORE", { "MagasinGeneral" } }, { "POST", { "BureauDePoste" } },
    { "BAKERY", { "Boulangerie" } }, { "BURN", { "MaisonBrulee" } },
    { "HOUSE", { "MaisonFiancee", "CavesFiancee", "MaisonBrulee" } },
    { "VILLAGE", { "MaisonBrulee", "BureauDePoste", "MagasinGeneral",
        "GrandInn", "Boulangerie", "MaisonFiancee", "CavesFiancee",
        "Chapelle" } },
}
local FILE_DAO = "NanTP_dao.txt"
local FILE_X = "NanTP_x.txt"
local CHEST_CODE = "1928"
local FILE_HD = "NanTP_haidang.txt"
local BO_QUA = { Search = true, Open = true, Close = true, Hide = true }
-- =========================================

local Players = game:GetService("Players")
local UIS = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local plr = Players.LocalPlayer
local pg = plr:WaitForChild("PlayerGui")
if pg:FindFirstChild("NanTP") then pg.NanTP:Destroy() end

local gui = Instance.new("ScreenGui")
gui.Name = "NanTP"
gui.ResetOnSpawn = false
gui.DisplayOrder = 50
gui.Parent = pg

local log, xong, bo, daThay = {}, {}, {}, {}
local noiKet = {} -- connections to cut when the GUI is destroyed
local KIEU = { 2, 2, 3, 1 } -- try a real finger hold first
local ban, dung = false, false -- only one job at a time
local giaiDoan, lanGear = 1, 0
local coKhoa, coGear, daGat, daDao = false, false, false, false
local phanHoi, sot, tranh = 0, 0, 0 -- tranh: skipped because of the monster
local nutGD, trangThai, viTriHD, mucNhin, choDao, khung
local neBat, choX = true, nil
local dangTren, goiY, boGoiY, soLuc = false, nil, nil, 0
local setAuto, nutMenu = nil, {}
local BAT = { monsters = true, items = true, safe = true, places = true }

if isfile and isfile(FILE_HD) then
    local x, y, z = readfile(FILE_HD):match("([^,]+),([^,]+),([^,]+)")
    if x then viTriHD = Vector3.new(tonumber(x), tonumber(y), tonumber(z)) end
end

if isfile and isfile(FILE_DAO) then
    local n = {}
    for v in readfile(FILE_DAO):gmatch("[^,]+") do table.insert(n, tonumber(v)) end
    if #n == 6 then
        choDao = { pos = Vector3.new(n[1], n[2], n[3]),
            nhin = Vector3.new(n[4], n[5], n[6]) }
    end
end

if isfile and isfile(FILE_X) then
    local x, y, z = readfile(FILE_X):match("([^,]+),([^,]+),([^,]+)")
    if x then choX = Vector3.new(tonumber(x), tonumber(y), tonumber(z)) end
end

local function ghi(s)
    table.insert(log, s)
    print("[NanTP] " .. s)
end

local function bao(s)
    if trangThai then trangThai.Text = s end
    ghi(s)
end

local function hrp()
    local c = plr.Character
    return c and c:FindFirstChild("HumanoidRootPart")
end

local function ngung()
    return dung or not gui.Parent
end

-- point the camera at the target (prompts only work on screen)
pcall(function() RunService:UnbindFromRenderStep("NanCam") end)
RunService:BindToRenderStep("NanCam", Enum.RenderPriority.Camera.Value + 1, function()
    local r = mucNhin and hrp()
    if r then
        workspace.CurrentCamera.CFrame =
            CFrame.lookAt(r.Position + Vector3.new(0, 1.5, 0.3), mucNhin)
    end
end)

-- ===== MONSTER TRACKING =====
local safeParts, vet, hong = {}, {}, {}
local quaiDang = {} -- what is on screen right now
local lanXem = -10

-- only the drawn models: the hidden Minnie / Mickey / AnimTest ones are ignored
local TEN_QUAI = { Minnie = "MinnieVisual", Mickey = "MickeyVisual" }

local function giua(ds)
    table.sort(ds)
    return ds[math.floor((#ds + 1) / 2)]
end

-- middle of the visible body
local function xemQuai(m)
    local hien, x, y, z = {}, {}, {}, {}
    for _, p in ipairs(m:GetDescendants()) do
        if p:IsA("BasePart") and (p.Transparency or 0) < 1
            and (p.LocalTransparencyModifier or 0) < 1 then
            table.insert(hien, p)
            local q = p.Position
            table.insert(x, q.X)
            table.insert(y, q.Y)
            table.insert(z, q.Z)
        end
    end
    if #hien == 0 then return nil end
    local tam = Vector3.new(giua(x), giua(y), giua(z))
    local part, gan = nil, math.huge
    for _, p in ipairs(hien) do
        local d = (p.Position - tam).Magnitude
        if d < gan then part, gan = p, d end
    end
    return { tam = part.Position, part = part, model = m }
end

local function capNhatQuai()
    local gio = os.clock()
    if gio - lanXem < 0.08 then return end
    lanXem = gio
    for ai, ten in pairs(TEN_QUAI) do
        local m = workspace:FindFirstChild(ten)
        quaiDang[ai] = m and xemQuai(m) or nil
    end
end

-- flat distance from pos to the closest monster
local function quaiGanNhat(pos)
    capNhatQuai()
    local gan, o, ten = math.huge, nil, nil
    for _, c in pairs(quaiDang) do
        local q = c.tam
        if math.abs(q.Y - pos.Y) < 25 then
            local d = math.sqrt((q.X - pos.X) ^ 2 + (q.Z - pos.Z) ^ 2)
            if d < gan then gan, o, ten = d, q, c.model.Name end
        end
    end
    return gan, o, ten
end

local function trongSafe(pos)
    for part in pairs(safeParts) do
        local cf, co = part.CFrame, part.Size
        if part.Parent and cf and co then
            local a = cf:PointToObjectSpace(pos)
            if math.abs(a.X) <= co.X / 2 and math.abs(a.Y) <= co.Y / 2
                and math.abs(a.Z) <= co.Z / 2 then
                return true
            end
        end
    end
    return false
end

local function nguyHiem(pos)
    return neBat and quaiGanNhat(pos) < QUAI_GAN and not trongSafe(pos)
end

-- teleport and hold still; returns false (without going) if the monster is there
local function tp(pos, giay)
    local het = os.clock() + (giay or 0.8)
    repeat
        if ngung() then return false end
        if nguyHiem(pos) then task.wait(0.15) return false end
        if dangTren then
            if quaiGanNhat(pos) < XA then task.wait(0.15) return false end
            dangTren = false -- the new target is far from the monster
        end
        local r = hrp()
        if not r then return false end
        r.CFrame = CFrame.new(pos)
        r.AssemblyLinearVelocity = Vector3.zero
        task.wait()
    until os.clock() >= het
    return true
end

-- fixed targets (lever, gate, grave...): wait until the monster leaves
local function choQuaiDi(pos)
    local het = os.clock() + 30
    while neBat and not ngung() and os.clock() < het
        and quaiGanNhat(pos) < XA and not trongSafe(pos) do
        bao("Minnie is near the target, waiting")
        task.wait(0.5)
    end
end

local function viTri(p)
    local c = p.Parent
    if not c then return nil end
    if c:IsA("Attachment") then return c.WorldPosition end
    if c:IsA("BasePart") then return c.Position end
    if c:IsA("Model") then return c:GetPivot().Position end
    return nil
end

local function tamKhu(m)
    if m:IsA("PVInstance") then return m:GetPivot().Position end
    local x = m:FindFirstChildWhichIsA("BasePart", true)
    return x and x.Position
end

-- let the server see the new position (longer on slow internet)
local function choMang()
    local ok, ping = pcall(function() return plr:GetNetworkPing() end)
    return 0.45 + math.min(ok and ping or 0.15, 0.6) * 2
end

local LECH = {
    Vector3.new(0, 2.5, 0), Vector3.new(3, 1, 0), Vector3.new(-3, 1, 0),
    Vector3.new(0, 1, 3), Vector3.new(0, 1, -3),
}

-- press a prompt, holding long enough. true = accepted
local function bam(p, lech)
    local goc = viTri(p)
    if not goc then return false end
    local pos = goc + (lech or LECH[1])
    mucNhin = goc
    choQuaiDi(pos)
    if not tp(pos, choMang()) then return false end
    if not (p.Parent and p.Enabled) then return false end
    p.RequiresLineOfSight = false
    local ok = false
    local c = p.Triggered:Connect(function() ok = true end)
    if p.HoldDuration > 0 then
        p:InputHoldBegin()
        tp(pos, p.HoldDuration + 0.8)
        p:InputHoldEnd()
    end
    if not ok and not ngung() and p.Parent and p.Enabled then
        fireproximityprompt(p)
        tp(pos, p.HoldDuration + 0.5)
    end
    c:Disconnect()
    mucNhin = nil
    return ok or not p.Parent or not p.Enabled
end

-- open house and cabinet doors
local function moCua(goc, diem, banKinh)
    for _, p in ipairs(goc:GetDescendants()) do
        if ngung() then break end
        if p:IsA("ProximityPrompt") and p.ActionText == "Open" and p.Enabled then
            local v = viTri(p)
            if v and (not diem or (v - diem).Magnitude < banKinh) then
                mucNhin = v
                local tamNhin = p.RequiresLineOfSight
                p.RequiresLineOfSight = false
                for lan = 1, 2 do
                    if not tp(v + LECH[lan], choMang()) or p.ActionText ~= "Open"
                        or not p.Enabled then
                        break
                    end
                    fireproximityprompt(p)
                    tp(v + LECH[lan], 0.35)
                    if p.ActionText ~= "Open" then break end
                end
                p.RequiresLineOfSight = tamNhin
            end
        end
    end
    mucNhin = nil
end

-- ===== READ ON-SCREEN TEXT =====
local nhanKQ, doiChu, dangThay = {}, {}, {}

local function laKetQua(l)
    local s = l.Text:upper()
    return s:find("NOTHING HERE") ~= nil or s:find("YOU FOUND") ~= nil
end

local function dangHien(l)
    if l.TextTransparency > 0.6 then return false end
    local o = l
    while o and o:IsA("GuiObject") do
        if not o.Visible then return false end
        o = o.Parent
    end
    return o ~= nil
end

local function quetHien()
    for l in pairs(nhanKQ) do
        local h = laKetQua(l) and dangHien(l)
        if h and not dangThay[l] then phanHoi += 1 end
        dangThay[l] = h
    end
end

local function thayChu(mau)
    for _, l in ipairs(pg:GetDescendants()) do
        if l:IsA("TextLabel") and l.Text:upper():find(mau) and dangHien(l)
            and l:FindFirstAncestorWhichIsA("ScreenGui") ~= gui then
            return true
        end
    end
    return false
end

-- ===== JOBS =====
local function datGiaiDoan(n)
    giaiDoan = n
    if n == 1 then coKhoa, daGat, daDao = false, false, false end
    table.clear(xong)
    nutGD.Text = n == 1 and "1: KEY" or "2: GEARS"
    bao("Stage " .. n)
end

local function safeGan()
    local r = hrp()
    if not r then return nil end
    local tot, gan = nil, math.huge
    for _, v in ipairs(workspace:GetDescendants()) do
        if v.Name == "ZoneSure" then
            local part = v:IsA("BasePart") and v
                or v:FindFirstChildWhichIsA("BasePart", true)
            if part and (part.Position - r.Position).Magnitude < gan then
                tot, gan = part.Position, (part.Position - r.Position).Magnitude
            end
        end
    end
    return tot
end

-- ===== AUTO DODGE (always running) =====
local function capNhatSafe()
    for _, v in ipairs(workspace:GetDescendants()) do
        if v.Name == "ZoneSure" then
            local part = v:IsA("BasePart") and v
                or v:FindFirstChildWhichIsA("BasePart", true)
            if part then safeParts[part] = part.Position end
        end
    end
end

-- a known spot far from the monster
local function choXa(pos)
    local tot, gan = nil, math.huge
    local function xet(v)
        if quaiGanNhat(v) > XA and (v - pos).Magnitude < gan then
            tot, gan = v, (v - pos).Magnitude
        end
    end
    for _, v in pairs(safeParts) do xet(v) end
    for _, v in ipairs(vet) do xet(v) end
    return tot
end

local function dat(pos)
    local r = hrp()
    if r then
        r.CFrame = CFrame.new(pos)
        r.AssemblyLinearVelocity = Vector3.zero
    end
end

local san, choDat = nil, nil

local function xoaSan()
    if san then san:Destroy() san = nil end
end

-- invisible floor under the feet, follows you so you can keep walking
local function datSan(x, y, z)
    if not san or not san.Parent then
        san = Instance.new("Part")
        san.Name = "NanSan"
        san.Anchored = true
        san.Transparency = 1
        san.Size = Vector3.new(14, 1, 14)
        san.Parent = workspace
    end
    san.CFrame = CFrame.new(Vector3.new(x, y - 3.5, z))
end

-- ground under where you walked to, or the spot you left from
local function choHa(p)
    local ngangQua = Vector3.new(p.X - choDat.X, 0, p.Z - choDat.Z).Magnitude
    if ngangQua < 6 then return choDat end
    local kq
    pcall(function()
        local loc = RaycastParams.new()
        loc.FilterType = Enum.RaycastFilterType.Exclude
        loc.FilterDescendantsInstances = { plr.Character, san }
        local tia = workspace:Raycast(Vector3.new(p.X, choDat.Y + 6, p.Z),
            Vector3.new(0, -40, 0), loc)
        if tia then kq = tia.Position + Vector3.new(0, 3, 0) end
    end)
    return kq or choDat
end

local function haXuong()
    if dangTren and choDat then
        local r = hrp()
        if r then dat(choHa(r.Position)) end
    end
    dangTren = false
    xoaSan()
end

task.spawn(function()
    local dem, luc = 0, 0
    while gui.Parent do
        if dem % 30 == 0 then capNhatSafe() end
        dem += 1
        local r = hrp()
        if r and neBat and dangTren then
            local p = r.Position
            local cao = choDat.Y + CAO
            if p.Y < cao - 8 then
                p = Vector3.new(p.X, cao, p.Z)
                dat(p)
            end
            datSan(p.X, cao, p.Z)
            if os.clock() - luc > 1.5
                and quaiGanNhat(Vector3.new(p.X, choDat.Y, p.Z)) > XA then
                local xuong = choHa(p)
                if quaiGanNhat(xuong) > XA then
                    dat(xuong)
                    dangTren = false
                end
            end
            local xa = dangTren and ban and os.clock() - luc > 20
                and choXa(choDat)
            if xa then
                dat(xa)
                dangTren = false
            end
        elseif r and neBat then
            local d, _, ten = quaiGanNhat(r.Position)
            if d < QUAI_GAN and not trongSafe(r.Position) then
                choDat, luc, dangTren = r.Position, os.clock(), true
                datSan(choDat.X, choDat.Y + CAO, choDat.Z)
                dat(choDat + Vector3.new(0, CAO, 0))
                ghi("Dodge: " .. ten .. " at " .. math.floor(d))
                bao("Monster nearby, up in the air (you can walk)")
            elseif dem % 12 == 0 and d > XA then
                table.insert(vet, r.Position)
                if #vet > 60 then table.remove(vet, 1) end
            end
        elseif dangTren then
            haXuong()
        end
        if not dangTren then xoaSan() end
        task.wait(dangTren and 0 or 0.1)
    end
    xoaSan()
end)

local function lapGear()
    coGear = false
    bao("Going to the lighthouse to place the gear")
    local m = workspace:FindFirstChild("Lighthouse")
    if viTriHD then
        tp(viTriHD, 1.5)
    elseif m then
        local tam = tamKhu(m)
        if tam then tp(tam, 1.5) end
        m = workspace:FindFirstChild("Lighthouse")
    end
    local p = m and m:FindFirstChild("MecanismePrompt", true)
    if not p then
        local r = hrp()
        for _, q in ipairs(workspace:GetDescendants()) do
            if r and q:IsA("ProximityPrompt") and q.Enabled
                and not BO_QUA[q.ActionText] then
                local v = viTri(q)
                if v and (v - r.Position).Magnitude < 20 then p = q break end
            end
        end
    end
    if not p then bao("Gear slot not found, place it by hand") return end
    ghi("Gear prompt: " .. p.ActionText)
    bam(p)
    bao("Gear placed")
end

local function moCong()
    local m = workspace:FindFirstChild("GrilleSortie")
    if not m then bao("Gate not found") return end
    local p = m:FindFirstChild("ProximityPrompt", true)
    if not p then
        local tam = tamKhu(m)
        if tam then tp(tam + Vector3.new(0, 3, 0), 1.5) end
        p = m:FindFirstChild("ProximityPrompt", true)
    end
    if ngung() then return end
    if not p then
        if not m:FindFirstChild("Padlock")
            and m:FindFirstChildWhichIsA("BasePart", true) then
            bao("Gate is open")
            datGiaiDoan(2)
        else
            bao("Padlock not found")
        end
        return
    end
    bam(p)
    local het = os.clock() + 4
    while p.Parent and p.Enabled and os.clock() < het and not ngung() do
        task.wait(0.2)
    end
    if not p.Parent or not p.Enabled then
        datGiaiDoan(2)
    else
        bao("Gate still locked")
    end
end

local function gatCan()
    local m = workspace:FindFirstChild("PortailLevier")
    if not m then bao("Lever not found") return end
    local p = m:FindFirstChild("LeverPrompt", true)
    local goc = (p and viTri(p)) or tamKhu(m)
    bao("Going to the lever")
    if goc then tp(goc + LECH[1], 1.5) end
    p = m:FindFirstChild("LeverPrompt", true)
    if not p then bao("Lever not found") return end
    local het = os.clock() + 3
    while not p.Enabled and os.clock() < het and not ngung() do
        tp(viTri(p) + LECH[1], 0.3)
    end
    if not p.Enabled then
        bao("Lever prompt is off (already pulled?)")
        return
    end
    for i = 1, 3 do
        if ngung() then return end
        bao("Pulling lever, try " .. i .. " (hold still)")
        if bam(p, LECH[i]) then
            daGat = true
            bao("Lever pulled")
            return
        end
    end
    bao("Lever pull FAILED")
end

-- tap the screen to dig (touch first, mouse only if touch does nothing)
local function cham(kieu)
    local c = plr.Character
    local tool = c and c:FindFirstChildOfClass("Tool")
    if tool then tool:Activate() end
    local v = workspace.CurrentCamera.ViewportSize
    local x, y = v.X * 0.5, v.Y * 0.3
    local a, b = khung.AbsolutePosition, khung.AbsoluteSize
    if a and x > a.X - 10 and x < a.X + b.X + 10 then x = v.X * 0.25 end
    pcall(function()
        local vim = game:GetService("VirtualInputManager")
        if UIS.TouchEnabled and kieu == 1 then
            vim:SendTouchEvent(7, 0, x, y)
            task.wait(0.05)
            vim:SendTouchEvent(7, 2, x, y)
        else
            vim:SendMouseButtonEvent(x, y, 0, true, game, 0)
            task.wait(0.05)
            vim:SendMouseButtonEvent(x, y, 0, false, game, 0)
        end
    end)
end

-- a "Take" prompt that shows up after digging
local function nutLay(khu, g)
    for _, p in ipairs(khu:GetDescendants()) do
        if p:IsA("ProximityPrompt") and p.ActionText == "Take" and p.Enabled
            and p.Name ~= "PrisePelle" then
            local v = viTri(p)
            if v and (v - g).Magnitude < 15 then return p end
        end
    end
    return nil
end

-- the found map opens a popup with a CLOSE button
local function coPopup()
    for _, l in ipairs(pg:GetDescendants()) do
        if (l:IsA("TextButton") or l:IsA("TextLabel")) and l.Text == "CLOSE"
            and dangHien(l) then
            return true
        end
    end
    return false
end

-- returns "done", "tried" (tapped, not confirmed) or "none" (no TAP DIG here)
local function daoTai(cho, dat, soLan, khu, g)
    mucNhin = dat
    choQuaiDi(cho)
    if not tp(cho, 1.2) then return "none" end
    local het = os.clock() + 15
    while not ngung() and os.clock() < het and not thayChu("TAP%s+DIG")
        and not thayChu("LOOK AT THE GROUND") do
        trangThai.Text = "Tap the SHOVEL slot in your inventory"
        tp(cho, 0.5)
    end
    tp(cho, 0.6)
    if not thayChu("TAP%s+DIG") then return "none" end
    for l in pairs(doiChu) do l.Text = "" end
    quetHien()
    local truoc, mat, popupCu = phanHoi, 0, coPopup()
    bao("Digging")
    for i = 1, soLan do
        if ngung() then return "tried" end
        cham(i <= 10 and 1 or 2)
        if not tp(cho, 0.35) then return "tried" end
        quetHien()
        if phanHoi > truoc or coGear or nutLay(khu, g)
            or (not popupCu and coPopup()) then
            return "done"
        end
        if thayChu("TAP%s+DIG") then
            mat = 0
        else
            mat += 1
            if mat >= 3 then return "done" end
        end
    end
    return "tried"
end

local function ngang(h)
    local v = Vector3.new(h.X, 0, h.Z)
    if v.Magnitude < 0.1 then return nil end
    return v * (1 / v.Magnitude)
end

-- which way the front of the grave faces (nil if unknown)
local function matTruoc(mo, khu)
    local g = mo:GetPivot().Position
    local function mat(gd, part)
        local kq
        pcall(function()
            kq = ngang(part.CFrame:VectorToWorldSpace(
                Vector3.FromNormalId(gd.Face)))
        end)
        return kq
    end
    -- 1. the MICKEY writing on the stone
    for _, d in ipairs(khu:GetDescendants()) do
        if d:IsA("TextLabel") and d.Text:upper():find("MICKEY") then
            local sg = d:FindFirstAncestorWhichIsA("SurfaceGui")
            local part = sg and (sg.Adornee or sg.Parent)
            if part and (part.Position - g).Magnitude < 8 then
                local h = mat(sg, part)
                if h then return h, "writing" end
            end
        end
    end
    -- 2. a picture stuck on one face
    for _, d in ipairs(mo:GetDescendants()) do
        if (d:IsA("SurfaceGui") or d:IsA("Decal")) and d.Parent:IsA("BasePart") then
            local h = mat(d, d.Parent)
            if h then return h, "decal" end
        end
    end
    -- 3. flowers are laid in front of the stone
    local tong, so = Vector3.zero, 0
    for _, d in ipairs(khu:GetDescendants()) do
        local ten = d.Name:lower()
        if d:IsA("BasePart") and (ten:find("fleur") or ten:find("flower")
            or ten:find("bouquet")) and (d.Position - g).Magnitude < 9 then
            tong += d.Position - g
            so += 1
        end
    end
    if so > 0 and ngang(tong) then return ngang(tong), "flowers" end
    -- 4. everything else in the grave sits in front of the headstone
    local bia
    for _, d in ipairs(mo:GetDescendants()) do
        if d:IsA("BasePart") and d.Size
            and (not bia or d.Size.Y > bia.Size.Y) then
            bia = d
        end
    end
    if bia then
        tong, so = Vector3.zero, 0
        for _, d in ipairs(mo:GetDescendants()) do
            if d:IsA("BasePart") and d ~= bia then
                tong += d.Position - bia.Position
                so += 1
            end
        end
        if so > 0 and tong.Magnitude / so > 0.8 and ngang(tong) then
            return ngang(tong), "grave parts"
        end
    end
    return nil
end

local function layXeng()
    local nghiaDia = workspace:FindFirstChild("Cimetiere")
    if not nghiaDia then return end
    local xeng = nghiaDia:FindFirstChild("PrisePelle", true)
    if not xeng then
        local tam = tamKhu(nghiaDia)
        if tam then tp(tam + Vector3.new(0, 5, 0), 1.5) end
        xeng = nghiaDia:FindFirstChild("PrisePelle", true)
    end
    if xeng and xeng.Enabled then
        bao("Picking up the shovel")
        bam(xeng)
        task.wait(0.5)
    end
    local c = plr.Character
    local hum = c and c:FindFirstChildOfClass("Humanoid")
    local tui = plr:FindFirstChildOfClass("Backpack")
    if tui and hum then
        for _, t in ipairs(tui:GetChildren()) do
            local ten = t.Name:lower()
            if ten:find("pelle") or ten:find("shovel") then hum:EquipTool(t) end
        end
    end
end

-- dig once, in FRONT of the Mickey grave (never the back)
local function daoBanDo()
    daDao = true
    layXeng()
    local nghiaDia = workspace:FindFirstChild("Cimetiere")
    if not nghiaDia then bao("Graveyard not found") return end
    local tam = tamKhu(nghiaDia)
    if tam then tp(tam + Vector3.new(0, 5, 0), 1) end
    local mo = nghiaDia:FindFirstChild("Tombe_Mickey", true)
    if not mo then bao("Mickey grave not found") return end
    local g = mo:GetPivot().Position
    tp(g + Vector3.new(0, 4, 0), 1)
    local kq = "none"
    if choDao then
        local nhin = choDao.pos + Vector3.new(0, 1.5, 0) + choDao.nhin * 6
        kq = daoTai(choDao.pos, nhin, 25, nghiaDia, g)
    else
        local h, nguon = matTruoc(mo, nghiaDia)
        if h then
            ghi("Grave front found by: " .. nguon)
            local cho = g + h * 4 + Vector3.new(0, 1.5, 0)
            kq = daoTai(cho, g + h * 2.5 - Vector3.new(0, 2, 0), 25, nghiaDia, g)
        else
            for _, d in ipairs(mo:GetDescendants()) do
                ghi("Grave part: " .. d.ClassName .. " " .. d.Name)
            end
        end
    end
    local lay = nutLay(nghiaDia, g)
    if lay then bam(lay) end
    mucNhin = nil
    if ngung() then return end
    bao(kq == "done" and "Grave dug"
        or "No map? Stand in FRONT of MICKEY, press Save Grave Spot")
end

-- buried treasure chest at the X mark
local function daoRuong()
    local ruong = workspace:FindFirstChild("CoffreTresor")
    local khoa = ruong and ruong:FindFirstChild("CadenasPrompt", true)
    local x = choX or (khoa and viTri(khoa))
        or (ruong and ruong:GetPivot().Position)
    if not x then bao("Chest not found: stand on the X, press SAVE X SPOT") return end
    layXeng()
    ruong = workspace:FindFirstChild("CoffreTresor") or ruong
    local khu = ruong or workspace
    bao("Going to the X mark")
    local kq = "none"
    for _, lech in ipairs({ Vector3.new(0, 3.5, 0), Vector3.new(3, 3, 0),
        Vector3.new(-3, 3, 0), Vector3.new(0, 3, 3) }) do
        if ngung() then return end
        kq = daoTai(x + lech, x, 40, khu, x)
        if kq ~= "none" then break end
    end
    khoa = ruong and ruong:FindFirstChild("CadenasPrompt", true)
    if khoa and khoa.Enabled then bam(khoa) end
    mucNhin = nil
    if ngung() then return end
    bao(kq == "none" and ("No TAP DIG here. Chest code: " .. CHEST_CODE)
        or ("Chest code: " .. CHEST_CODE))
end

-- true ONLY when the game answered, nil when chased away
local function lucMot(p, lan)
    local goc = viTri(p)
    if not goc then return false end
    local pos = goc + LECH[lan % #LECH + 1]
    local kieu = KIEU[lan % #KIEU + 1]
    mucNhin = goc
    if not tp(pos, choMang()) then
        if ngung() or dangTren or nguyHiem(pos) then return nil end
        return false
    end
    if not (p.Parent and p.Enabled) then return true end
    local giay, tamNhin = p.HoldDuration, p.RequiresLineOfSight
    p.RequiresLineOfSight = false
    for l in pairs(doiChu) do l.Text = "" end
    quetHien()
    local truoc = phanHoi
    local function xongChua()
        return phanHoi > truoc or not p.Parent or not p.Enabled
    end
    if kieu == 1 then
        p.HoldDuration = 0
        fireproximityprompt(p)
    elseif kieu == 2 then
        p:InputHoldBegin()
        tp(pos, giay * 0.8)
        quetHien()
        truoc = phanHoi -- a late reply from the last spot does not count
        tp(pos, giay * 0.2 + 0.4)
        p:InputHoldEnd()
    else
        fireproximityprompt(p)
        tp(pos, giay)
    end
    local het = os.clock() + choMang() + 0.6
    while os.clock() < het and not xongChua() and not ngung() do
        tp(pos, 0.05)
        quetHien()
    end
    local ok = xongChua()
    p.HoldDuration, p.RequiresLineOfSight = giay, tamNhin
    return ok
end

local function lucTu(p)
    local batDau = os.clock()
    for lan = 0, 3 do
        if os.clock() - batDau > 14 then break end
        if ngung() then mucNhin = nil return end
        local kq = lucMot(p, lan)
        if kq == nil then tranh += 1 mucNhin = nil return end
        if kq then
            xong[p] = true
            soLuc += 1
            mucNhin = nil
            return
        end
        local v = viTri(p)
        if lan == 1 and v then moCua(workspace, v, 10) end
    end
    mucNhin = nil
    if ngung() then return end
    bo[p] = true -- try again later, but never more than twice in a row
    hong[p] = (hong[p] or 0) + 1
    sot += 1
    ghi("Missed: " .. p:GetFullName())
end

local function nutGanNhat(goc, tam, banKinh, cam)
    local r = hrp()
    if not r then return nil, 0 end
    local tot, gan, con = nil, math.huge, 0
    for _, p in ipairs(goc:GetDescendants()) do
        if p:IsA("ProximityPrompt") and p.ActionText == "Search"
            and p.Enabled and not xong[p] and not bo[p]
            and (hong[p] or 0) < 2 then
            local v = viTri(p)
            for _, m in ipairs(cam or {}) do
                if p:IsDescendantOf(m) then v = nil end
            end
            local sat = v and neBat and quaiGanNhat(v) < XA and not trongSafe(v)
            if sat then tranh += 1 end
            if v and not sat and (not tam or (v - tam).Magnitude < banKinh) then
                con += 1
                if (v - r.Position).Magnitude < gan then
                    tot, gan = p, (v - r.Position).Magnitude
                end
            end
        end
    end
    return tot, con
end

local function tenGoiY()
    return goiY and goiY.ten ~= boGoiY and goiY.ten or nil
end

local function datGoiY(ten)
    if goiY and goiY.ten == ten then return end
    for _, v in ipairs(GOI_Y) do
        if ten:find(v[1], 1, true) then
            goiY = { ten = ten, khu = v[2] }
            boGoiY = nil
            table.clear(xong) -- search again: things appear only when hinted
            table.clear(hong)
            bao("Hint: search the " .. ten)
            return
        end
    end
    ghi("Unknown hint: " .. ten)
end

local function docGoiY()
    for _, l in ipairs(pg:GetDescendants()) do
        if l:IsA("TextLabel") and l:FindFirstAncestorWhichIsA("ScreenGui") ~= gui then
            local ten = l.Text:upper():match("SEARCH THE (.-) FOR ")
            if ten and dangHien(l) then datGoiY(ten) end
        end
    end
end

local function canDung(gd, goi)
    return ngung() or giaiDoan ~= gd or (gd == 1 and coKhoa) or tenGoiY() ~= goi
end

local function lucKhu(ten)
    local gd, goi = giaiDoan, tenGoiY()
    local m = workspace:FindFirstChild(ten)
    local tam = m and tamKhu(m)
    if not tam or canDung(gd, goi) then return end
    bao("Going to " .. ten)
    tp(tam + Vector3.new(0, 5, 0), 1.5)
    moCua(m)
    local trong, dem = 0, 0
    table.clear(bo)
    while not canDung(gd, goi) do
        if coGear then lapGear() end
        local p, con = nutGanNhat(m)
        if p then
            trong = 0
            trangThai.Text = ten .. ": " .. con .. " left"
            lucTu(p)
            dem += 1
        else
            trong += 1
            if trong >= 2 then break end
            tp(tam + Vector3.new(0, 5, 0), 0.8)
            moCua(m)
        end
        docGoiY()
    end
    ghi(ten .. ": searched " .. dem)
end

-- anything the area list missed (cellars, sheds, other folders)
local function lucConSot(gd, goi)
    local cam = {}
    if gd == 1 then
        for _, ten in ipairs(KHU_2) do
            local m = workspace:FindFirstChild(ten)
            if m then table.insert(cam, m) end
        end
    end
    local dem = 0
    while not canDung(gd, goi) do
        if coGear then lapGear() end
        local p = nutGanNhat(workspace, nil, nil, cam)
        if not p then break end
        local v = viTri(p)
        if v then moCua(workspace, v, 12) end
        lucTu(p)
        dem += 1
        docGoiY()
    end
    if dem > 0 then ghi("Extra spots searched: " .. dem) end
end

local function auto()
    local vong, rong = 0, 0
    while not ngung() do
        docGoiY()
        local goi = tenGoiY()
        if giaiDoan == 1 and coKhoa then
            -- go to the gate only once we have the key
            moCong()
            if giaiDoan == 1 and not ngung() then task.wait(3) end
        else
            local gd = giaiDoan
            if gd == 2 then
                if not daGat then gatCan() end
                if not daDao then daoBanDo() end
                docGoiY()
                goi = tenGoiY()
            else
                table.clear(xong)
            end
            local ds = goi and goiY.khu or (gd == 1 and KHU_1 or KHU_ALL)
            local truoc = soLuc
            sot, tranh = 0, 0
            for _, ten in ipairs(ds) do
                if canDung(gd, goi) then break end
                if coGear then lapGear() end
                lucKhu(ten)
            end
            if not goi then lucConSot(gd, goi) end
            if coGear then lapGear() end
            task.wait(0.5)
            if soLuc == truoc and tranh == 0 then table.clear(hong) end
            if soLuc > truoc then
                vong, rong = 0, 0
            elseif giaiDoan == gd and tenGoiY() == goi and tranh == 0 then
                if goi then
                    -- hinted place is empty twice: stop trusting that hint
                    rong += 1
                    table.clear(xong)
                    if rong >= 2 then boGoiY, rong = goi, 0 end
                elseif gd == 2 then
                    vong += 1
                    table.clear(xong)
                    if vong >= 3 then break end
                    task.wait(2)
                end
            end
        end
    end
    if not ngung() then bao("Nothing left to search, missed " .. sot) end
end

local function lucDay()
    local r = hrp()
    if not r then return end
    local tam = r.Position
    moCua(workspace, tam, 60)
    table.clear(hong)
    table.clear(xong)
    table.clear(bo)
    while not ngung() do
        local p = nutGanNhat(workspace, tam, 80)
        if not p then break end
        lucTu(p)
        if coGear then lapGear() end
    end
    bao("Done searching around here")
end

local yeuCau = 0

local function chay(ham)
    yeuCau += 1
    local toi = yeuCau
    if ban then dung = true end
    task.spawn(function()
        while ban do task.wait(0.1) end
        if toi ~= yeuCau or not gui.Parent then return end
        ban, dung = true, false
        if ham == auto and setAuto then setAuto(true) end
        local ok, loi = pcall(ham)
        mucNhin = nil
        ban = false
        if setAuto then setAuto(false) end
        if not ok then bao("ERROR: " .. tostring(loi))
        elseif dung then bao("Stopped") end
    end)
end

local function batGear()
    if os.clock() - lanGear < 3 then return end
    lanGear = os.clock()
    ghi("Gear found")
    if ban then coGear = true else chay(lapGear) end
end

-- ===== GAME MESSAGES =====
local function xemChu(l)
    local sg = l:FindFirstAncestorWhichIsA("ScreenGui")
    if sg and (sg.Name == "NanTP" or sg.Name == "NanESP") then return end
    local goc = l.Text
    local s = goc:upper()
    if giaiDoan == 1 and (s:find("YOU FOUND A KEY")
        or s:find("VILLAGE KEY HAS BEEN FOUND")) then
        coKhoa = true
    end
    if s:find("YOU FOUND A GEAR") then batGear() end
    local ten = s:match("SEARCH THE (.-) FOR ")
    if ten then datGoiY(ten) end
    if goiY and s:find("NOTHING LEFT") and s:find(goiY.ten, 1, true) then
        goiY = nil
    end
    task.delay(0.3, function()
        if not gui.Parent or l.Text ~= goc or daThay[s] then return end
        if not goc:find("%a%a%a") then return end
        daThay[s] = true
        ghi("TEXT: " .. goc)
    end)
end

local function ganChu(l)
    if not l:IsA("TextLabel") then return end
    if laKetQua(l) then
        nhanKQ[l] = true
        dangThay[l] = dangHien(l)
    end
    l:GetPropertyChangedSignal("Text"):Connect(function()
        if not gui.Parent then return end
        if laKetQua(l) then
            nhanKQ[l], doiChu[l] = true, true
            phanHoi += 1
        end
        xemChu(l)
    end)
end
for _, v in ipairs(pg:GetDescendants()) do ganChu(v) end
noiKet[#noiKet + 1] = pg.DescendantAdded:Connect(function(v)
    ganChu(v)
    if gui.Parent and v:IsA("TextLabel") then
        if laKetQua(v) then phanHoi += 1 end
        xemChu(v)
    end
end)

-- ===== MENU =====
local function rgb(a, b, c) return Color3.fromRGB(a, b, c) end
local XANH, XAM, NEN = rgb(59, 130, 246), rgb(65, 70, 82), rgb(28, 30, 37)

local function tao(loai, cha, thuocTinh)
    local o = Instance.new(loai)
    for k, v in pairs(thuocTinh) do o[k] = v end
    o.Parent = cha
    return o
end

local function bo_goc(o, r)
    tao("UICorner", o, { CornerRadius = UDim.new(0, r or 8) })
end

local function chu(cha, loai, text, size)
    local o = tao(loai, cha, {
        Text = text, TextSize = size or 12, Font = Enum.Font.GothamMedium,
        TextColor3 = rgb(235, 240, 250), BackgroundColor3 = NEN,
        BorderSizePixel = 0,
    })
    return o
end

khung = tao("Frame", gui, {
    Size = UDim2.fromOffset(244, 268), Position = UDim2.new(0.46, 0, 0.12, 0),
    BackgroundColor3 = rgb(18, 19, 23), BorderSizePixel = 0, Active = true,
})
bo_goc(khung, 12)

local dau = chu(khung, "TextButton", "   NANESK // BASE", 13)
dau.Size = UDim2.new(1, 0, 0, 32)
dau.Font = Enum.Font.GothamBold
dau.TextXAlignment = Enum.TextXAlignment.Left
dau.AutoButtonColor = false
bo_goc(dau, 12)

local dong = chu(khung, "TextButton", "×", 16)
dong.Size = UDim2.fromOffset(24, 24)
dong.Position = UDim2.new(1, -28, 0, 4)
dong.BackgroundColor3 = rgb(190, 62, 74)
dong.ZIndex = 2
bo_goc(dong, 6)

trangThai = chu(khung, "TextLabel", "Ready", 11)
trangThai.Size = UDim2.new(1, -16, 0, 18)
trangThai.Position = UDim2.fromOffset(8, 34)
trangThai.BackgroundTransparency = 1
trangThai.TextColor3 = rgb(255, 220, 0)
trangThai.TextTruncate = Enum.TextTruncate.AtEnd

local trang, nutTab = {}, {}
local function moTab(ten)
    for k, v in pairs(trang) do
        v.Visible = k == ten
        nutTab[k].BackgroundColor3 = k == ten and XANH or NEN
    end
end
for i, ten in ipairs({ "Auto", "Item", "Teleport", "Esp" }) do
    local b = chu(khung, "TextButton", ten, 11)
    b.Size = UDim2.fromOffset(54, 26)
    b.Position = UDim2.fromOffset(8 + (i - 1) * 58, 54)
    bo_goc(b)
    nutTab[ten] = b
    local t = tao("ScrollingFrame", khung, {
        Size = UDim2.new(1, -16, 1, -92), Position = UDim2.fromOffset(8, 86),
        BackgroundTransparency = 1, BorderSizePixel = 0, ScrollBarThickness = 3,
        AutomaticCanvasSize = Enum.AutomaticSize.Y,
        CanvasSize = UDim2.new(0, 0, 0, 0),
    })
    tao("UIListLayout", t, {
        Padding = UDim.new(0, 5), SortOrder = Enum.SortOrder.LayoutOrder,
    })
    trang[ten] = t
    b.Activated:Connect(function() moTab(ten) end)
end

local thuTu = 0
local function nut(tab, text, ham)
    thuTu += 1
    local b = chu(trang[tab], "TextButton", text)
    b.Size = UDim2.new(1, -6, 0, 30)
    b.LayoutOrder = thuTu
    bo_goc(b)
    nutMenu[text] = function() ham(b) end
    b.Activated:Connect(nutMenu[text])
    return b
end

-- row with an on/off switch, returns a function that sets the switch
local function congTac(tab, text, batDau, ham)
    local trangThaiBat = batDau
    local hang = nut(tab, "  " .. text, function() end)
    hang.TextXAlignment = Enum.TextXAlignment.Left
    local ray = tao("Frame", hang, {
        Size = UDim2.fromOffset(36, 18), Position = UDim2.new(1, -44, 0.5, -9),
        BorderSizePixel = 0,
    })
    bo_goc(ray, 9)
    local num = tao("Frame", ray, {
        Size = UDim2.fromOffset(14, 14), BackgroundColor3 = rgb(255, 255, 255),
        BorderSizePixel = 0,
    })
    bo_goc(num, 7)
    local function dat_(v)
        trangThaiBat = v
        ray.BackgroundColor3 = v and rgb(52, 211, 153) or XAM
        num.Position = UDim2.fromOffset(v and 20 or 2, 2)
    end
    dat_(batDau)
    nutMenu[text] = function()
        dat_(not trangThaiBat)
        ham(trangThaiBat)
    end
    hang.Activated:Connect(nutMenu[text])
    return dat_
end

setAuto = congTac("Auto", "Auto Loot", false, function(bat)
    if not bat then
        yeuCau += 1
        dung = true
    else
        chay(auto)
    end
end)
congTac("Auto", "Dodge Monsters", true, function(bat) neBat = bat end)
nutGD = nut("Auto", "1: KEY", function()
    dung = true
    datGiaiDoan(giaiDoan == 1 and 2 or 1)
end)
nut("Auto", "Stop", function()
    yeuCau += 1
    dung = true
    mucNhin = nil
    setAuto(false)
    bao("Stopped")
end)
nut("Auto", "Copy Log", function()
    if setclipboard then
        setclipboard(table.concat(log, "\n"))
        bao("Log copied")
    end
end)

local ma = chu(trang.Item, "TextLabel", "Chest code: " .. CHEST_CODE, 13)
ma.Size = UDim2.new(1, -6, 0, 24)
ma.TextColor3 = rgb(255, 220, 0)
bo_goc(ma)
nut("Item", "Loot Here", function() chay(lucDay) end)
nut("Item", "Dig Grave", function() chay(daoBanDo) end)
nut("Item", "Dig Treasure", function() chay(daoRuong) end)
nut("Item", "Place Gear", function() chay(lapGear) end)
nut("Item", "Open Gate", function() chay(moCong) end)
nut("Item", "Pull Lever", function() chay(gatCan) end)

local function diToi(layDiem)
    chay(function()
        local x = layDiem()
        if not x then bao("Place not found") return end
        if not tp(x, 1.2) and not dung then
            bao("Monster is there, not going")
        end
    end)
end

-- a walkable spot inside an area: next to the prompt closest to its middle
local function diemKhu(ten)
    local m = workspace:FindFirstChild(ten)
    local tam = m and tamKhu(m)
    if not tam then return nil end
    local tot, gan = nil, math.huge
    for _, p in ipairs(m:GetDescendants()) do
        if p:IsA("ProximityPrompt") and p.ActionText ~= "Hide" then
            local v = viTri(p)
            if v and (v - tam).Magnitude < gan then
                tot, gan = v, (v - tam).Magnitude
            end
        end
    end
    return (tot or tam) + Vector3.new(0, 3, 0)
end

nut("Teleport", "TP Lighthouse (gears)", function()
    diToi(function()
        local p = workspace:FindFirstChild("MecanismePrompt", true)
        local v = p and viTri(p)
        return v and v + LECH[1] or viTriHD or diemKhu("Lighthouse")
    end)
end)
for _, noi in ipairs({
    { "Fishing Port", "CabanesPecheurs" }, { "Chapel", "Chapelle" },
    { "Cemetery", "Cimetiere" }, { "Warehouse", "Entrepot" },
    { "Catacombs", "Catacombes" }, { "Fiancee House", "MaisonFiancee" },
    { "Cellars", "CavesFiancee" }, { "Burnt House", "MaisonBrulee" },
    { "Post Office", "BureauDePoste" }, { "General Store", "MagasinGeneral" },
    { "Grand Inn", "GrandInn" }, { "Bakery", "Boulangerie" },
    { "Iron Gate", "GrilleSortie" }, { "Lever", "PortailLevier" },
    { "Boat", "ZoneEmbarquement" },
}) do
    nut("Teleport", "TP " .. noi[1], function()
        diToi(function() return diemKhu(noi[2]) end)
    end)
end
nut("Teleport", "TP Safe Zone", function() diToi(safeGan) end)
nut("Teleport", "Save Lighthouse Spot", function()
    local r = hrp()
    if not r then return end
    viTriHD = r.Position
    if writefile then
        writefile(FILE_HD, string.format("%f,%f,%f",
            viTriHD.X, viTriHD.Y, viTriHD.Z))
    end
    bao("Lighthouse spot saved")
end)
nut("Teleport", "Save Grave Spot", function()
    local r = hrp()
    if not r then return end
    local n = workspace.CurrentCamera.CFrame.LookVector
    choDao = { pos = r.Position, nhin = n }
    if writefile then
        writefile(FILE_DAO, string.format("%f,%f,%f,%f,%f,%f",
            r.Position.X, r.Position.Y, r.Position.Z, n.X, n.Y, n.Z))
    end
    bao("Grave spot saved")
end)
nut("Teleport", "Save X Spot", function()
    local r = hrp()
    if not r then return end
    choX = r.Position - Vector3.new(0, 3, 0)
    if writefile then
        writefile(FILE_X, string.format("%f,%f,%f", choX.X, choX.Y, choX.Z))
    end
    bao("X spot saved")
end)

local dangQuet = false
nut("Esp", "Scan Monsters", function()
    if dangQuet then return end
    dangQuet = true
    bao("Scanning for 3 seconds, keep still")
    task.spawn(function()
        local ok, loi = pcall(function()
            local truoc = {}
            for _, v in ipairs(workspace:GetDescendants()) do
                if v:IsA("BasePart") and (v.Transparency or 0) < 1
                    and not (plr.Character and v:IsDescendantOf(plr.Character)) then
                    truoc[v] = v.Position
                end
            end
            task.wait(3)
            ghi("--- MONSTER SCAN ---")
            for _, m in ipairs(workspace:GetDescendants()) do
                local t = m.Name:lower()
                if m:IsA("Model") and (t:find("minnie") or t:find("mickey"))
                    and not t:find("tombe") then
                    local c = xemQuai(m)
                    local r = hrp()
                    ghi(m:GetFullName() .. (c and r and " | visible, dist "
                        .. math.floor((c.tam - r.Position).Magnitude)
                        or " | hidden"))
                end
            end
            local dem = {}
            for v, cu in pairs(truoc) do
                if v.Parent and (v.Position - cu).Magnitude > 3 then
                    local goc = v
                    while goc.Parent and goc.Parent ~= workspace do
                        goc = goc.Parent
                    end
                    dem[goc.Name] = (dem[goc.Name] or 0) + 1
                end
            end
            for ten, so in pairs(dem) do
                ghi("Moving: " .. ten .. " (" .. so .. " parts)")
            end
            if setclipboard then setclipboard(table.concat(log, "\n")) end
            bao("Monster info copied")
        end)
        dangQuet = false
        if not ok then bao("Scan error: " .. tostring(loi)) end
    end)
end)
congTac("Esp", "Monsters", true, function(v) BAT.monsters = v end)
congTac("Esp", "Items & Chest", true, function(v) BAT.items = v end)
congTac("Esp", "Safe Zones", true, function(v) BAT.safe = v end)
congTac("Esp", "Lighthouse & Boat", true, function(v) BAT.places = v end)
moTab("Auto")

-- round N button shows / hides the window
local tron = chu(gui, "TextButton", "N", 20)
tron.Size = UDim2.fromOffset(44, 44)
tron.Position = UDim2.new(0, 80, 0.3, 0)
tron.Font = Enum.Font.GothamBold
tron.TextColor3 = rgb(96, 165, 250)
bo_goc(tron, 22)
local keoN, gocN, gocT, daKeo
tron.InputBegan:Connect(function(i)
    if i.UserInputType == Enum.UserInputType.Touch
        or i.UserInputType == Enum.UserInputType.MouseButton1 then
        keoN, gocN, gocT, daKeo = i, i.Position, tron.Position, false
    end
end)
tron.Activated:Connect(function()
    if not daKeo then khung.Visible = not khung.Visible end
end)

local function huy()
    yeuCau += 1
    dung, neBat, mucNhin = true, false, nil
    haXuong()
    pcall(function() RunService:UnbindFromRenderStep("NanCam") end)
    for _, c in ipairs(noiKet) do c:Disconnect() end
    gui:Destroy()
end
dong.Activated:Connect(huy)
local xoa = nut("Auto", "Destroy GUI", huy)
xoa.BackgroundColor3 = rgb(190, 62, 74)

local keo, gocCham, gocKhung
dau.InputBegan:Connect(function(i)
    if i.UserInputType == Enum.UserInputType.Touch
        or i.UserInputType == Enum.UserInputType.MouseButton1 then
        keo, gocCham, gocKhung = i, i.Position, khung.Position
    end
end)
noiKet[#noiKet + 1] = UIS.InputChanged:Connect(function(i)
    if keoN and (i == keoN or i.UserInputType == Enum.UserInputType.MouseMovement) then
        local d = i.Position - gocN
        if d.Magnitude > 8 then daKeo = true end
        if daKeo then
            tron.Position = UDim2.new(gocT.X.Scale, gocT.X.Offset + d.X,
                gocT.Y.Scale, gocT.Y.Offset + d.Y)
        end
    end
    if keo and (i == keo or i.UserInputType == Enum.UserInputType.MouseMovement) then
        local d = i.Position - gocCham
        khung.Position = UDim2.new(gocKhung.X.Scale, gocKhung.X.Offset + d.X,
            gocKhung.Y.Scale, gocKhung.Y.Offset + d.Y)
    end
end)
noiKet[#noiKet + 1] = UIS.InputEnded:Connect(function(i)
    if i == keoN or i.UserInputType == Enum.UserInputType.MouseButton1 then
        keoN = nil
    end
    if i == keo or i.UserInputType == Enum.UserInputType.MouseButton1 then
        keo = nil
    end
end)

-- ===== ESP =====
if pg:FindFirstChild("NanESP") then pg.NanESP:Destroy() end
local esp = gui -- same layout as NanESP, known to render
local nhan = {}

local function phanLoai(v)
    local cha = v.Parent
    -- the lighthouse label sits on the machine that takes the gears
    if v:FindFirstChild("MecanismePrompt") then
        return "places", "Lighthouse (gears)", rgb(80, 190, 255)
    end
    if v.Name == "ZoneSure" then return "safe", "Safe zone", rgb(60, 255, 100) end
    if cha == workspace then
        if v.Name == "CoffreTresor" then
            return "items", "Chest " .. CHEST_CODE, rgb(255, 220, 0)
        end
        if v.Name == "ZoneEmbarquement" then return "places", "Boat", rgb(255, 255, 255) end
    elseif cha and cha.Parent == workspace then
        if cha.Name == "DroppedKeys" then return "items", "Key", rgb(255, 220, 0) end
        if cha.Name == "PhotosAuSol" then return "items", "Photo", rgb(255, 220, 0) end
    end
    return nil
end

local nhanQuai = {}
local function espQuai()
    capNhatQuai()
    for _, ai in ipairs({ "Minnie", "Mickey" }) do
        local c, n = quaiDang[ai], nhanQuai[ai]
        if not n then
            local bb = tao("BillboardGui", esp, {
                AlwaysOnTop = true, Size = UDim2.fromOffset(150, 30),
            })
            local t = tao("TextLabel", bb, {
                Size = UDim2.fromScale(1, 1), BackgroundTransparency = 1,
                TextColor3 = rgb(255, 50, 50), TextStrokeTransparency = 0,
                TextSize = 14,
            })
            n = { bb = bb, t = t }
            nhanQuai[ai] = n
        end
        n.bb.Enabled = c ~= nil and BAT.monsters
        if c then
            n.bb.Adornee = c.part
            local r = hrp()
            local d = r and (c.tam - r.Position).Magnitude or 0
            n.t.Text = ai .. " [" .. math.floor(d) .. "m]"
        end
    end
end

local function quetEsp()
    for _, v in ipairs(workspace:GetDescendants()) do
        local loai, ten, mau = phanLoai(v)
        if loai and not nhan[v] then
            local bb = tao("BillboardGui", esp, {
                AlwaysOnTop = true, Size = UDim2.fromOffset(150, 30),
            })
            local t = tao("TextLabel", bb, {
                Size = UDim2.fromScale(1, 1), BackgroundTransparency = 1,
                TextColor3 = mau, TextStrokeTransparency = 0, TextSize = 14,
            })
            nhan[v] = { bb = bb, t = t, ten = ten, loai = loai }
        end
    end
end

task.spawn(function()
    local dem = 0
    while gui.Parent do
        if dem % 10 == 0 then quetEsp() end
        dem += 1
        espQuai()
        for v, n in pairs(nhan) do
            if not v:IsDescendantOf(workspace) then
                n.bb:Destroy()
                nhan[v] = nil
            else
                local part = (v:IsA("BasePart") or v:IsA("Attachment")) and v
                    or v:FindFirstChildWhichIsA("BasePart", true)
                n.bb.Enabled = part ~= nil and BAT[n.loai]
                if part then
                    n.bb.Adornee = part
                    local d = ((part:IsA("Attachment") and part.WorldPosition
                        or part.Position)
                        - workspace.CurrentCamera.CFrame.Position).Magnitude
                    n.t.Text = n.ten .. " [" .. math.floor(d) .. "m]"
                end
            end
        end
        task.wait(0.2)
    end
end)
