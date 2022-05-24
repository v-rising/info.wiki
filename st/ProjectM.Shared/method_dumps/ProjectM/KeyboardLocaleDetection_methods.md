Type: KeyboardLocaleDetection


	Generated Pseudocode:

	Declaring Type: ProjectM.KeyboardLocaleDetection
	static System.Void .cctor()
		System.Collections.Generic.Dictionary`2<System.Int32,System.String> dictionary = new System.Collections.Generic.Dictionary`2<System.Int32,System.String>()

		dictionary..ctor()
		ProjectM.KeyboardLocaleDetection._Locales = dictionary
		. = 4294967295
		 += 16
		System.Collections.Generic.Dictionary`2<System.Int32,System.String> _Locales = ProjectM.KeyboardLocaleDetection._Locales
		throw new System.NullReferenceException()
		System.Collections.Generic.Dictionary`2<System.Int32,System.String> _Locales2 = ProjectM.KeyboardLocaleDetection._Locales
		throw new System.NullReferenceException()
		System.Collections.Generic.Dictionary`2<System.Int32,System.String> _Locales3 = ProjectM.KeyboardLocaleDetection._Locales
		throw new System.NullReferenceException()
		System.Collections.Generic.Dictionary`2<System.Int32,System.String> _Locales4 = ProjectM.KeyboardLocaleDetection._Locales
		throw new System.NullReferenceException()
		System.Collections.Generic.Dictionary`2<System.Int32,System.String> _Locales5 = ProjectM.KeyboardLocaleDetection._Locales
		throw new System.NullReferenceException()
		System.Collections.Generic.Dictionary`2<System.Int32,System.String> _Locales6 = ProjectM.KeyboardLocaleDetection._Locales
		throw new System.NullReferenceException()
		System.Collections.Generic.Dictionary`2<System.Int32,System.String> _Locales7 = ProjectM.KeyboardLocaleDetection._Locales
		throw new System.NullReferenceException()
		System.Collections.Generic.Dictionary`2<System.Int32,System.String> _Locales8 = ProjectM.KeyboardLocaleDetection._Locales
		throw new System.NullReferenceException()
		System.Collections.Generic.Dictionary`2<System.Int32,System.String> _Locales9 = ProjectM.KeyboardLocaleDetection._Locales
		throw new System.NullReferenceException()
		System.Collections.Generic.Dictionary`2<System.Int32,System.String> _Locales10 = ProjectM.KeyboardLocaleDetection._Locales
		throw new System.NullReferenceException()
		System.Collections.Generic.Dictionary`2<System.Int32,System.String> _Locales11 = ProjectM.KeyboardLocaleDetection._Locales
		throw new System.NullReferenceException()
		System.Collections.Generic.Dictionary`2<System.Int32,System.String> _Locales12 = ProjectM.KeyboardLocaleDetection._Locales
		throw new System.NullReferenceException()
		System.Collections.Generic.Dictionary`2<System.Int32,System.String> _Locales13 = ProjectM.KeyboardLocaleDetection._Locales
		throw new System.NullReferenceException()

		System.Boolean boolean = System.IO.File.Exists("KeyboardLocaleSkipPInvokes") //(String path)
		System.Boolean local43 = boolean == False
		ProjectM.KeyboardLocaleDetection._UsePInvokes = local43

		System.String string = System.String.Format("UsePInvokes: {0}", local45) //(String format, Object arg0)

		UnityEngine.Debug.Log(string) //(Object message)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.KeyboardLocaleDetection
	static System.IntPtr GetForegroundWindow()
		ulong local4 = 0
		return local4



	Generated Pseudocode:

	Declaring Type: ProjectM.KeyboardLocaleDetection
	static System.UInt32 GetWindowThreadProcessId(System.IntPtr hwnd, System.IntPtr proccess)
		return constant5



	Generated Pseudocode:

	Declaring Type: ProjectM.KeyboardLocaleDetection
	static System.IntPtr GetKeyboardLayout(System.UInt32 thread)
		return constant5



	Generated Pseudocode:

	Declaring Type: ProjectM.KeyboardLocaleDetection
	static System.Int32 GetKeyNameText(System.Int32 lParam, System.Text.StringBuilder lpString, System.Int32 cchSize)
		. = 10
		. = 15
		return constant4



	Generated Pseudocode:

	Declaring Type: ProjectM.KeyboardLocaleDetection
	static System.String GetKeyboardLayoutName()
		ulong local2 = 0

		System.Int32 currentKeyboardLayout = ProjectM.KeyboardLocaleDetection.GetCurrentKeyboardLayout()
		ProjectM.KeyboardLocaleDetection._LastKeyboardLayout = currentKeyboardLayout
		 += 16
		ProjectM.KeyboardLocaleDetection._Locales = "QWERTY"
		System.Text.StringBuilder stringBuilder = new System.Text.StringBuilder()

		stringBuilder..ctor()
		System.Int64 local6 = 16

		while (local6 <= 21)

		    System.String keyName = ProjectM.KeyboardLocaleDetection.GetKeyName(local6) //(Byte key)

		    System.Text.StringBuilder stringBuilder2 = stringBuilder.Append(keyName) //(String value)
		    local6 += 1
		endwhile
        

		System.String string = stringBuilder.ToString()
		 += 16
		ProjectM.KeyboardLocaleDetection._Locales = string
		System.String _LastKeyboardLocaleName = ProjectM.KeyboardLocaleDetection._LastKeyboardLocaleName
		return _LastKeyboardLocaleName
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.KeyboardLocaleDetection
	static System.Int32 GetCurrentKeyboardLayout()
		. = 18446744073709551614
		ulong local0 = 0

		[instruction error - managed method being called is null]
		return 0x409



	Generated Pseudocode:

	Declaring Type: ProjectM.KeyboardLocaleDetection
	static System.String GetKeyName(System.Byte key)
		return ""
		System.Text.StringBuilder stringBuilder = new System.Text.StringBuilder()
		System.Int32 20 = 20

		stringBuilder..ctor(20) //(Int32 capacity)

		System.Int32 capacity = stringBuilder.Capacity

		stringBuilder.GetObjectData()
		return constant29
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.KeyboardLocaleDetection
	static ProjectM.KeyboardLocale GetCurrentKeyboardLocale()
		ulong local0 = 0

		System.Int32 currentKeyboardLayout = ProjectM.KeyboardLocaleDetection.GetCurrentKeyboardLayout()
		ulong local2 = 0

		System.String keyboardLayoutName = ProjectM.KeyboardLocaleDetection.GetKeyboardLayoutName()

		System.Boolean boolean = System.String.Equals(keyboardLayoutName, "AZERTY") //(String a, String b)

		if (boolean == False)

		    System.Boolean boolean2 = System.String.Equals(keyboardLayoutName, "QWERTZ") //(String a, String b)
		    System.Boolean local9 = boolean2 != False
		    boolean2 = local9
		    return boolean2
		endif
        
		return 2



	Generated Pseudocode:

	Declaring Type: ProjectM.KeyboardLocaleDetection
	static UnityEngine.KeyCode LocalizeKeyCode(UnityEngine.KeyCode key)
		System.Int32 local1 = key.value__
		ulong local2 = 0

		ProjectM.KeyboardLocale currentKeyboardLocale = ProjectM.KeyboardLocaleDetection.GetCurrentKeyboardLocale()

		if (currentKeyboardLocale != 2)

		    if (currentKeyboardLocale == 1)

		        if (local1 != 121)

		            if (local1 == 122)
		                System.Int32 local4 = local1 - 1
		                return local4
		            endif
                    

		            if (local1 == 113)
                        goto INSN_180DA6E73
                    endif

		            if (local1 == 97)
                        goto INSN_180DA6E68
                    endif

		            if (local1 == 119)
                        goto INSN_180DA6E5D
                    endif

		            if (local1 == 122)
                        goto INSN_180DA6E52
                    endif
		        endif
                
		        return local1

		        INSN_180DA6E52:
		        return 119
		    endif
            
		    return 122

		    INSN_180DA6E68:
		    return 113

		    INSN_180DA6E73:
		    return 97



	Generated Pseudocode:

	Declaring Type: ProjectM.KeyboardLocaleDetection
	static UnityEngine.KeyCode LocalizeKeyCode(ProjectM.KeyboardLocale locale, UnityEngine.KeyCode key)

		if (locale != 2)

		    if (locale == 1)

		        if (key != 121)

		            if (key == 122)
		                return 
		            endif
                    

		            if (key == 113)
                        goto INSN_180DA6EC1
                    endif

		            if (key == 97)
                        goto INSN_180DA6EBB
                    endif

		            if (key == 119)
                        goto INSN_180DA6EB5
                    endif

		            if (key == 122)
                        goto INSN_180DA6EAF
                    endif
		        endif
                
		        System.Int32 local2 = key.value__
		        return local2

		        INSN_180DA6EAF:
		        return 119
		    endif
            
		    return 122

		    INSN_180DA6EBB:
		    return 113

		    INSN_180DA6EC1:
		    return 97



	Generated Pseudocode:

	Declaring Type: ProjectM.KeyboardLocaleDetection
	static System.String LocalizeKeyString(System.String keyName)
		ulong local1 = 0

		ProjectM.KeyboardLocale currentKeyboardLocale = ProjectM.KeyboardLocaleDetection.GetCurrentKeyboardLocale()

		if (currentKeyboardLocale != 2)

		    if (currentKeyboardLocale == 1)

		        System.Boolean boolean = System.String.Equals(keyName, "Y") //(String a, String b)

		        if (boolean != False)
                    goto INSN_180DA700F
                endif

		        System.Boolean boolean2 = System.String.Equals(keyName, "Z") //(String a, String b)

		        if (boolean2 != False)
		            return "Y"
		        endif
                

		        System.Boolean boolean3 = System.String.Equals(keyName, "Q") //(String a, String b)

		        if (boolean3 != False)
                    goto INSN_180DA7029
                endif

		        System.Boolean boolean4 = System.String.Equals(keyName, "A") //(String a, String b)

		        if (boolean4 != False)
                    goto INSN_180DA701C
                endif

		        System.Boolean boolean5 = System.String.Equals(keyName, "W") //(String a, String b)

		        if (boolean5 != False)
                    goto INSN_180DA700F
                endif

		        System.Boolean boolean6 = System.String.Equals(keyName, "Z") //(String a, String b)

		        if (boolean6 != False)
                    goto INSN_180DA7002
                endif
		    endif
            
		    return keyName

		    INSN_180DA7002:
		    return "W"

		    INSN_180DA700F:
		    return "Z"

		    INSN_180DA701C:
		    return "Q"

		    INSN_180DA7029:
		    return "A"


