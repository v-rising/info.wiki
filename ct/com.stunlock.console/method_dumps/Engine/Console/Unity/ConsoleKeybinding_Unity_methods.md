Type: ConsoleKeybinding_Unity


	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.ConsoleKeybinding_Unity
	static System.Collections.Generic.IEnumerable`1<UnityEngine.KeyCode> GetKeysForModifier(Engine.Console.Unity.ConsoleKeybinding_Unity/KeyModifiers modifier)
		System.Int32 local1 = modifier.value__

		if (local1 != 0)

		    if (local1 != 0)

		        if (local1 != 0)

		            if (local1 == 1)
		                UnityEngine.KeyCode[] altKeys = Engine.Console.Unity.ConsoleKeybinding_Unity.AltKeys
		                return altKeys
		            endif
                    
		            UnityEngine.KeyCode[] controlKeys = Engine.Console.Unity.ConsoleKeybinding_Unity.ControlKeys
		            return controlKeys
		        endif
                
		        UnityEngine.KeyCode[] shiftKeys = Engine.Console.Unity.ConsoleKeybinding_Unity.ShiftKeys
		        return shiftKeys
		    endif
            
		    UnityEngine.KeyCode[] noneKeys = Engine.Console.Unity.ConsoleKeybinding_Unity.NoneKeys
		    return noneKeys



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.ConsoleKeybinding_Unity
	static System.Boolean IsModifier(UnityEngine.KeyCode key)
		System.Int32 local1 = key.value__
		UnityEngine.KeyCode[] shiftKeys = Engine.Console.Unity.ConsoleKeybinding_Unity.ShiftKeys

		System.Boolean boolean = System.Linq.Enumerable.Contains<UnityEngine.KeyCode>()

		if (boolean == False)
		    UnityEngine.KeyCode[] altKeys = Engine.Console.Unity.ConsoleKeybinding_Unity.AltKeys

		    System.Boolean boolean2 = System.Linq.Enumerable.Contains<UnityEngine.KeyCode>()

		    if (boolean2 == False)
		        UnityEngine.KeyCode[] controlKeys = Engine.Console.Unity.ConsoleKeybinding_Unity.ControlKeys

		        System.Boolean boolean3 = System.Linq.Enumerable.Contains<UnityEngine.KeyCode>()
		        return boolean3
		    endif
            
		    return True



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.ConsoleKeybinding_Unity
	static Engine.Console.GameEngineImplementation.IKeybinding TryCreateKeybinding(System.String keybindingString, System.String scriptToRun)
		System.Int64 local3 = 43

		System.Int32 int32 = keybindingString.IndexOf(local3) //(Char value)
		ulong local6 = 0
		System.Int32 m_stringLength = keybindingString.m_stringLength
		m_stringLength += 18446744073709551614
		ulong local9 = 0

		System.String string = keybindingString.Substring(local9, int32) //(Int32 startIndex, Int32 length)
		System.Int32 local11 = int32 + 1

		System.String string2 = keybindingString.Substring(local11) //(Int32 startIndex)

		if (string != 0)

		    System.Type typeFromHandle = System.Type.GetTypeFromHandle({'KeyModifiers' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		    System.Int64 local17 = 1

		    System.Object object = System.Enum.Parse(typeFromHandle, string, local17) //(Type enumType, String value, Boolean ignoreCase)
		    local19 = object
		    ulong local20 = 0
		    return local20
		endif
        

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'KeyCode' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		System.Int64 local24 = 1

		System.Object object2 = System.Enum.Parse(typeFromHandle2, string2, local24) //(Type enumType, String value, Boolean ignoreCase)
		local26 = object2

		if (local26 != 0)

		    if (local6 == 0)
                goto INSN_1840ACBFE
            endif
		    UnityEngine.KeyCode[] shiftKeys = Engine.Console.Unity.ConsoleKeybinding_Unity.ShiftKeys

		    System.Boolean boolean = System.Linq.Enumerable.Contains<UnityEngine.KeyCode>()

		    if (boolean == False)
		        UnityEngine.KeyCode[] altKeys = Engine.Console.Unity.ConsoleKeybinding_Unity.AltKeys

		        System.Boolean boolean2 = System.Linq.Enumerable.Contains<UnityEngine.KeyCode>()

		        if (boolean2 == False)
		            UnityEngine.KeyCode[] controlKeys = Engine.Console.Unity.ConsoleKeybinding_Unity.ControlKeys

		            System.Boolean boolean3 = System.Linq.Enumerable.Contains<UnityEngine.KeyCode>()

		            if (boolean3 == False)

		                INSN_1840ACBFE:
		                Engine.Console.Unity.ConsoleKeybinding_Unity consoleKeybinding_Unity = new Engine.Console.Unity.ConsoleKeybinding_Unity()

		                consoleKeybinding_Unity..ctor()
		                consoleKeybinding_Unity._Key = local26
		                consoleKeybinding_Unity._Modifier = local6
		                consoleKeybinding_Unity.<ScriptToRun>k__BackingField = scriptToRun

		                if (consoleKeybinding_Unity._Modifier == 0)
                            goto INSN_1840ACD17
                        endif
		                local35 = _Modifier

		                System.String string3 = local35.ToString()
		                local37 = local35
		                consoleKeybinding_Unity._Modifier = local37
		                local38 = _Key

		                System.String string4 = local38.ToString()
		                local40 = local38
		                consoleKeybinding_Unity._Key = local40

		                System.String string5 = System.String.Concat(string3, "+", string4) //(String str0, String str1, String str2)
		                consoleKeybinding_Unity.<KeybindingString>k__BackingField = string5

		                INSN_1840ACD17:
		                local43 = _Key

		                System.String string6 = local43.ToString()
		                local45 = local43
		                consoleKeybinding_Unity._Key = local45
		                consoleKeybinding_Unity.<KeybindingString>k__BackingField = string6
		                throw new System.NullReferenceException()
		                throw new System.NullReferenceException()
		                throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.ConsoleKeybinding_Unity
	System.String get_ScriptToRun()
		System.String ScriptToRun = this.<ScriptToRun>k__BackingField
		return ScriptToRun



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.ConsoleKeybinding_Unity
	System.Void set_ScriptToRun(System.String value)
		this.<ScriptToRun>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.ConsoleKeybinding_Unity
	System.String get_KeybindingString()
		System.String KeybindingString = this.<KeybindingString>k__BackingField
		return KeybindingString



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.ConsoleKeybinding_Unity
	System.Void set_KeybindingString(System.String value)
		this.<KeybindingString>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.ConsoleKeybinding_Unity
	System.Void add_OnExecuteKeybinding(System.Action`1<Engine.Console.GameEngineImplementation.IKeybinding> value)
		System.Action`1<Engine.Console.GameEngineImplementation.IKeybinding> onExecuteKeybinding = this.OnExecuteKeybinding

		System.Delegate delegate = System.Delegate.Combine(onExecuteKeybinding, value) //(Delegate a, Delegate b)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_1840AD183
            endif
		endif
        

		if (delegate == onExecuteKeybinding)
		    return

		    INSN_1840AD183:



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.ConsoleKeybinding_Unity
	System.Void remove_OnExecuteKeybinding(System.Action`1<Engine.Console.GameEngineImplementation.IKeybinding> value)
		System.Action`1<Engine.Console.GameEngineImplementation.IKeybinding> onExecuteKeybinding = this.OnExecuteKeybinding

		System.Delegate delegate = System.Delegate.Remove(onExecuteKeybinding, value) //(Delegate source, Delegate value)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_1840AD223
            endif
		endif
        

		if (delegate == onExecuteKeybinding)
		    return

		    INSN_1840AD223:



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.ConsoleKeybinding_Unity
	System.Void .ctor(Engine.Console.Unity.ConsoleKeybinding_Unity/KeyModifiers modifier, UnityEngine.KeyCode key, System.String scriptToRun)
		System.Int32 local4 = key.value__
		System.Int32 local5 = modifier.value__

		base..ctor()
		this.<ScriptToRun>k__BackingField = scriptToRun
		this._Key = local4
		this._Modifier = local5

		if (this._Modifier != 0)
		    local7 = _Modifier

		    System.String string = local7.ToString()
		    local9 = local7
		    this._Modifier = local9
		    local10 = _Key

		    System.String string2 = local10.ToString()
		    local13 = local10
		    this._Key = local13

		    System.String string3 = System.String.Concat(string, "+", string2) //(String str0, String str1, String str2)
		    this.<KeybindingString>k__BackingField = string3
		endif
        
		local15 = _Key

		System.String string4 = local15.ToString()
		local17 = local15
		this._Key = local17
		this.<KeybindingString>k__BackingField = string4
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.ConsoleKeybinding_Unity
	System.Void CheckIfPressed()
		ulong local2 = 0

		if (this.OnExecuteKeybinding != local2)
		    System.Int64 local3 = 1
		    Engine.Console.Unity.ConsoleKeybinding_Unity/KeyModifiers _Modifier = this._Modifier

		    if (_Modifier != 0)

		        if (_Modifier != 0)

		            if (_Modifier != 0)

		                if (_Modifier != 0)

		                    if (_Modifier == 1)
		                        UnityEngine.KeyCode[] altKeys = Engine.Console.Unity.ConsoleKeybinding_Unity.AltKeys
		                    else
		                        UnityEngine.KeyCode[] controlKeys = Engine.Console.Unity.ConsoleKeybinding_Unity.ControlKeys
		                    else
		                        UnityEngine.KeyCode[] shiftKeys = Engine.Console.Unity.ConsoleKeybinding_Unity.ShiftKeys
		                    else
		                        UnityEngine.KeyCode[] noneKeys = Engine.Console.Unity.ConsoleKeybinding_Unity.NoneKeys
		                    endif
                            

		                    if (constant39 == 0)
                                goto INSN_1840AC518
                            endif

		                    [instruction error - managed method being called is null]

		                    if (constant39 != 0)
		                    endwhile
                            
		                    goto INSN_1840AC594
                            
		                    System.Int64 local14 = 1

		                    INSN_1840AC518:

		                    if (local10 == 0)
                                goto INSN_1840AC550
                            endif

		                    INSN_1840AC550:

		                    if (local16 != 0)
                                goto INSN_1840AC59A
                            endif

		                    if (local14 == 0)
                                goto INSN_1840AC580
                            endif
		                endif
                        
		                UnityEngine.KeyCode _Key = this._Key

		                System.Boolean keyDownInt = UnityEngine.Input.GetKeyDownInt(_Key) //(KeyCode key)

		                if (keyDownInt == False)
                            goto INSN_1840AC580
                        endif
		                System.Action`1<Engine.Console.GameEngineImplementation.IKeybinding> onExecuteKeybinding = this.OnExecuteKeybinding

		                onExecuteKeybinding.Invoke(this) //(T obj)
		            endif
                    
		            return
		            throw new System.NullReferenceException()

		            INSN_1840AC594:
		            throw new System.NullReferenceException()

		            INSN_1840AC59A:



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.ConsoleKeybinding_Unity
	System.Boolean KeyCombinationEquals(Engine.Console.GameEngineImplementation.IKeybinding otherBinding)

		if (otherBinding != 0)
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local2 = 0

		    if (otherBinding != 0)
		        //UNKNOWN CLASS OFFSET READ HERE

		        if ( == ConsoleKeybinding_Unity)
		        else
		            ulong local4 = 0
		        endif
                
		          = otherBinding.

		        if (this._Modifier != local4)
                    goto INSN_1840AC88D
                endif
		          = otherBinding.
		        System.Boolean local5 = this.AltKeys == local4
		        return local5
		    endif
            
		    ulong local6 = 0
		    return local6
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.ConsoleKeybinding_Unity
	static System.Void .cctor()
		ulong local0 = 0
		UnityEngine.KeyCode[] local1 = new UnityEngine.KeyCode[local0]
		Engine.Console.Unity.ConsoleKeybinding_Unity.NoneKeys = local1
		System.Int64 local2 = 2
		UnityEngine.KeyCode[] local3 = new UnityEngine.KeyCode[2]
		local3[0] = 304
		local3[0] = 303
		 += 8
		Engine.Console.Unity.ConsoleKeybinding_Unity.NoneKeys = local3
		System.Int64 local4 = 2
		UnityEngine.KeyCode[] local5 = new UnityEngine.KeyCode[2]
		local5[0] = 308
		local5[0] = 307
		 += 16
		Engine.Console.Unity.ConsoleKeybinding_Unity.NoneKeys = local5
		System.Int64 local6 = 2
		UnityEngine.KeyCode[] local7 = new UnityEngine.KeyCode[2]
		local7[0] = 306
		local7[0] = 305
		 += 24
		Engine.Console.Unity.ConsoleKeybinding_Unity.NoneKeys = local7
		throw new System.NullReferenceException()


