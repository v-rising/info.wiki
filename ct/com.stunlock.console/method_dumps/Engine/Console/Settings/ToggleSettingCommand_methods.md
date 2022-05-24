Type: ToggleSettingCommand


	Generated Pseudocode:

	Declaring Type: Engine.Console.Settings.ToggleSettingCommand
	System.Void .ctor()
		ulong local1 = 0
		System.Int32 2 = 2

		base..ctor("ToggleSetting", "Toggles a setting. Primarily used for Aliases or Keybindings.", 2) //(String command, String description, Int32 argumentCount)
		Engine.Console.ConsoleCommand/GetArgumentSuggestionsDelegate getArgumentSuggestionsDelegate = new Engine.Console.ConsoleCommand/GetArgumentSuggestionsDelegate()
		getArgumentSuggestionsDelegate.method_ptr = CustomArgumentSuggestionHandling
		getArgumentSuggestionsDelegate.method = CustomArgumentSuggestionHandling
		getArgumentSuggestionsDelegate.m_target = this
		ulong local4 = 0

		base.SetCustomArgumentHandling_DynamicFullyCustom(local4, getArgumentSuggestionsDelegate) //(Int32 argumentID, GetArgumentSuggestionsDelegate getArgumentSuggestions)
		Engine.Console.ConsoleCommand/GetArgumentSuggestionsDelegate getArgumentSuggestionsDelegate2 = new Engine.Console.ConsoleCommand/GetArgumentSuggestionsDelegate()
		getArgumentSuggestionsDelegate2.method_ptr = CustomArgumentSuggestionHandling
		getArgumentSuggestionsDelegate2.method = CustomArgumentSuggestionHandling
		getArgumentSuggestionsDelegate2.m_target = this
		System.Int32 1 = 1

		base.SetCustomArgumentHandling_DynamicFullyCustom(1, getArgumentSuggestionsDelegate2) //(Int32 argumentID, GetArgumentSuggestionsDelegate getArgumentSuggestions)

		base.SetArgumentInfo()
		System.Int32 1 = 1

		base.SetArgumentInfo()
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.Settings.ToggleSettingCommand
	Engine.Console.ISuggestionCollection CustomArgumentSuggestionHandling(Engine.Console.ConsoleCommand/UserTextInput input, System.String& customArgumentDescription, System.Int32& argumentSuggestionOffset)
		. = 18446744073709551614
		ulong local4 = 0
		argumentSuggestionOffset.m_value = local4
		customArgumentDescription. = local4
		System.String currentArgumentInput = input.CurrentArgumentInput

		System.Collections.Generic.Dictionary`2/ValueCollection<TKey,TValue> values = .Values

		System.String string = System.Linq.Enumerable.FirstOrDefault<System.String>(values) //(IEnumerable`1 source)

		if (string == 0)
		endif
        

		System.String string2 = string.ToLowerInvariant()
		Engine.Console.SuggestionCollection suggestionCollection = new Engine.Console.SuggestionCollection()
		ulong local14 = 0
		System.Int32 1 = 1

		suggestionCollection..ctor(string2, 1, local14) //(String filterString, SuggestionFilter filterType, SuggestionSorter sortType)
		System.String currentArgumentInput2 = input.CurrentArgumentInput

		if (suggestionCollection._AddOrderTracker != local4)
            goto INSN_1856D1C2D
        endif
		Engine.Console.PublicInterface.ConsoleSettingHandler Settings = Engine.Console.StunConsole.<Settings>k__BackingField

		System.Collections.Generic.IEnumerable`1<Engine.Console.Settings.ConsoleSetting> settings = Settings.Settings

		System.Int32 int32 = System.Linq.Enumerable.Count<Engine.Console.Settings.ConsoleSetting>(settings) //(IEnumerable`1 source)

		if (int32 == 0)
            goto INSN_1856D1D8A
        endif

		System.Collections.Generic.IEnumerable`1<Engine.Console.Settings.ConsoleSetting> settings2 = int32.Settings

		if (settings2 == 0)
            goto INSN_1856D1B9E
        endif

		if (local4 < local25)
		    local4 += local4

		    if (local4 == local25)
                goto INSN_1856D1B84
            endif
		    local4 += 1
		endif
        
		  = settings2.
		  = settings2.
		ulong local27 = 0

		..ctor()

		suggestionCollection.AddSuggestion(local27) //(IConsoleSuggestion suggestion)
		endwhile
    
		goto INSN_1856D1F8E
    
		local27 += local27
		local27 += 312
		local27 += constant61

		INSN_1856D1B9E:
		local4 += 1
		ulong local31 = 0

		if (settings2 == 0)
        goto INSN_1856D1C02
    endif

		INSN_1856D1C02:

		if (local4 != 0)
        goto INSN_1856D1F94
    endif

		if (local4 == 0)
        goto INSN_1856D1C2D
    endif
		System.Int32 -1 = 4294967295

		if ( == 351)
        goto INSN_1856D1E27
    endif

		INSN_1856D1C2D:
		Engine.Console.PublicInterface.ConsoleSettingHandler Settings2 = Engine.Console.StunConsole.<Settings>k__BackingField

		System.Collections.Generic.IEnumerable`1<Engine.Console.Settings.ConsoleSetting> settings3 = Settings2.Settings

		if (settings3 == 0)
        goto INSN_1856D1DA0
    endif
		ulong local38 = 0
		  = settings3.

		System.String string3 = local38.ToLowerInvariant()

		System.Boolean boolean = System.String.Equals(string3, string2) //(String a, String b)

		if (boolean != False)
		endwhile
    
		goto INSN_1856D1FBC
    

		INSN_1856D1D8A:

		INSN_1856D1DA0:

		if (settings3 == 0)
        goto INSN_1856D1DF2
    endif

		INSN_1856D1DF2:

		if (local4 != 0)
        goto INSN_1856D1FC2
    endif

		if (settings3 != 0)
        goto INSN_1856D1E3D
    endif

		System.String string4 = System.String.Concat("No matching setting of name ", string, " found.") //(String str0, String str1, String str2)

		INSN_1856D1E27:
		return suggestionCollection

		INSN_1856D1E3D:
		System.Int64 local48 = 6
		System.String[] local49 = new System.String[6]
		local49[0] = "Setting "
		  = settings3.
		local49[1] = local4
		local49[2] = " is of type "
		  = settings3.

		System.String typeName = Engine.Console.Settings.SettingStorageTypeExtensions.GetTypeName()
		local49[3] = typeName
		local49[4] = ".
    Current Value: "

		System.String settingValueText = settings3.GetSettingValueText()
		local49[5] = settingValueText

		System.String string5 = System.String.Concat(local49) //(String[] values)
		throw new System.NullReferenceException()

		INSN_1856D1F94:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1856D1FC2:



	Generated Pseudocode:

	Declaring Type: Engine.Console.Settings.ToggleSettingCommand
	System.Void ExecuteCommand(System.String fullCommand, System.String argumentString)
		ulong local3 = 0
		Engine.Console.PublicInterface.ConsoleSettingHandler Settings = Engine.Console.StunConsole.<Settings>k__BackingField

		System.Boolean hasSettingManager = Settings.HasSettingManager

		if (hasSettingManager != False)

		    System.Collections.Generic.Dictionary`2<System.Int32,System.String> dictionary = base.SplitFullArgumentString(argumentString, True) //(String fullArgumentString, Boolean trimEndSpace)

		    System.Collections.Generic.Dictionary`2/ValueCollection<System.Int32,System.String> values = dictionary.Values
		    ulong local10 = 0

		    System.String string = System.Linq.Enumerable.ElementAtOrDefault<System.String>(values, local10) //(IEnumerable`1 source, Int32 index)

		    System.Collections.Generic.Dictionary`2/ValueCollection<System.Int32,System.String> values2 = dictionary.Values

		    System.String string2 = System.Linq.Enumerable.ElementAtOrDefault<System.String>(values2, 1) //(IEnumerable`1 source, Int32 index)

		    [instruction error - managed method being called is null]

		    if (string2 == 0)

		        System.Boolean boolean = string2.TryGetSetting(string, local3) //(String settingName, ConsoleSetting& setting)

		        if (boolean != False)

		            [instruction error - managed method being called is null]

		            if (boolean != False)
		            else

		                System.String string3 = string2.Trim()
		            endif
                    

		            System.String settingValueText = local3.GetSettingValueText()

		            if (local3 == 0)
                        goto INSN_1856D23D8
                    endif
		            System.Char[] local23 = new System.Char[1]
		            local23[0] = 32

		            System.String[] stringArray = string2.Split(local23, local3) //(Char[] separator, StringSplitOptions options)

		            System.String string4 = System.Linq.Enumerable.FirstOrDefault<System.String>(stringArray) //(IEnumerable`1 source)

		            while (local3 < stringArray.Length)

		                System.String string5 = settingValueText.ToLowerInvariant()
		                System.String string6 = stringArray[local3]

		                System.String string7 = string6.ToLowerInvariant()
		                local3 += 1

		                System.Boolean boolean2 = System.String.Equals(string5, string7) //(String a, String b)

		                if (boolean2 == False)
		                endwhile
                        
		                goto INSN_1856D2469
                        
		                System.String string8 = stringArray[local3]

		                INSN_1856D23D8:

		                if ( == 4)
                            goto INSN_1856D2433
                        endif

		                Engine.Console.StunConsole.Write("^rERROR>^0 No proper values supplied for target non-boolean setting. Please input a list of values to toggle between separated by space.") //(String message)
		                return

		                INSN_1856D2433:

		                System.String string9 = .ToLowerInvariant()

		                System.Boolean boolean3 = System.String.Equals(string9, "true") //(String a, String b)
		                string local40 = boolean3 != False ? "false" : "true"

		                INSN_1856D2469:

		                System.Boolean boolean4 = local3.TryParseAndSetSetting(local40, local3, local3) //(String unparsedValue, Object& parsedValue, String& errorMessage)

		                if (boolean4 != False)
                            goto INSN_1856D255D
                        endif

		                System.Object value = local3.GetValue()

		                Engine.Console.StunConsole.Write(local3) //(String message)
		                  = local3.

		                if (value != 0)
                            goto INSN_1856D2509
                        endif

		                INSN_1856D2509:

		                System.String string10 = value.ToString()

		                System.String string11 = System.String.Concat("^y", local3, "^0 is currently set to ^y", string10) //(String str0, String str1, String str2, String str3)

		                INSN_1856D255D:

		                if (local3 != 0)
                            goto INSN_1856D2570
                        endif

		                INSN_1856D2570:

		                System.String string12 = local3.ToString()
		                  = local3.

		                System.String string13 = System.String.Concat("^y", local3, "^0 was set to ^y", string12) //(String str0, String str1, String str2, String str3)

		                Engine.Console.StunConsole.Write(string13) //(String message)

		                string13.SettingValueChanged(local3, local3) //(ConsoleSetting setting, Object parsedValue)

		                local3.InvokeSettingChanged()
		            endif
                    
		        endif
                
		        throw new System.NullReferenceException()


