# Getting Started
## Setup
In order to run NGN, all that is needed is an environment capable of running Lua code. The main engine is written in standard Lua, with no external libraries necessary, but it can be run in any standard or non-standard Lua environment, provided the core functionality is unchanged.
## Code structure
NGN programs are, by default, structured similarly to Lua programs. This can be changed via modification or extension, but the standard setup is fairly simple. 
## Internals
NGN is not actually a full programming language - rather, it is an engine that can be used as the core for a programming language, with a sample set of rules, or framework, built around it. The stock framework is easy to learn and fairly multipurpose, but NGN's true strength is malleability; odds are, at some point, you will want to modify its behavior to suit your needs. The engine itself is under 100 lines long, and looks like this:

    function cl.parse(str, lvars, isSubParse)
        str = str .. "\n"
        lvars = lvars or {}
        while str:match("  ") do
            str = str:gsub("  ", " ")
        end
        str = str:gsub("%[#.-#%]", "")
        str = str:gsub("##.-\n", "")
        local pos = 1
        local p = true
        while (pos < #str) and p do
            if str:sub(pos, pos) == "\n" then
                cl.CurrentLine = cl.CurrentLine + 1
                cl.CurrentChar = 1
            else
                cl.CurrentChar = cl.CurrentChar + 1
            end
            local active = str:sub(pos, str:find("[^%w_]", pos) -1)
            if not isSubParse then
                cl.GLOBAL_POS = pos
                cl.PRIMARY_POS = pos
                cl.GLOBAL_SRC = str
            else
                cl.PRIMARY_POS = cl.GLOBAL_POS + pos
            end
            if str:sub(pos, pos):find("%s") then
                pos = pos + 1
            elseif str:sub(pos, pos) == "$" then
                for i, v in pairs(cl.ops) do
                    if str:find(v, pos) == pos then
                        local opStr = trim(str:sub(pos, str:find(";", pos + 1)))
                        cl.opProc[i](lvars, opStr:match(cl.ops[i]))
                        pos = str:find(";", pos + 1) + 1
                    end
                end
            elseif cl.key[active] and cl.proc[active] and str:find(cl.key[active], pos-1) == pos then
                local b, e = str:find(cl.key[active], pos-1)
                cl.proc[active](lvars or {}, str:match(cl.key[active], pos-1))
                pos = pos + e - b
            elseif cl.func[active] then
                local argStr = (str:match("%b()", pos):sub(2, -2) .. ","):gsub(",%s+", ",")
                local args = cl.getArgsFromString(argStr, lvars)
                cl.func[active](lvars, unpack(args))
                pos = str:find("%)%s-;", pos+1) + 1
            else
                local r, match = -1, ""
                for i, v in pairs(cl.key) do
                    local b, e = str:find(v, pos-1)
                    if (b == pos) and e then
                        if (cl.rank[i] or 0) > r then
                            r = cl.rank[i]
                            match = i
                        end
                    end
                end
                if r == -1 then
                    -- clError("Unexpected symbol " .. active)
                    pos = pos + 1
                else
                    --print("match")
                    local b, e = str:find(cl.key[match], pos-1)
                    if cl.proc[match] then cl.proc[match](lvars or {}, str:match(cl.key[match], pos-1)) end
                    pos = pos + e - b
                    match = true
                end
            end
        end
    end
It relies on various other items in the `cl` table to dictate its top-level behavior - to modify the language syntax and rules, modify or add rules to `cl.key`, `cl.proc` and `cl.rank`. To modify the internal behavior of the language, you can modify the engine itself. The language is similar to a car - from the outside it looks simple but the engine itself seems much more complicated at first glance. However, also like a car engine, the code at the core of NGN is fairly simply designed, and can be easily modified by a reasonably experienced coder.