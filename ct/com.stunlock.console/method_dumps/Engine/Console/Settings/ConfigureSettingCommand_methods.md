Type: ConfigureSettingCommand


	Generated Pseudocode:

	Declaring Type: Engine.Console.Settings.ConfigureSettingCommand
	System.Void .ctor()
		ulong local1 = 0
		System.Int32 2 = 2

		base..ctor("Config", "Configure a given setting value.", 2) //(String command, String description, Int32 argumentCount)
		Engine.Console.ConsoleCommand/GetArgumentSuggestionsDelegate getArgumentSuggestionsDelegate = new Engine.Console.ConsoleCommand/GetArgumentSuggestionsDelegate()

		getArgumentSuggestionsDelegate..ctor(this, {'CustomArgumentSuggestionHandling' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ulong local5 = 0

		base.SetCustomArgumentHandling_DynamicFullyCustom(local5, getArgumentSuggestionsDelegate) //(Int32 argumentID, GetArgumentSuggestionsDelegate getArgumentSuggestions)
		Engine.Console.ConsoleCommand/GetArgumentSuggestionsDelegate getArgumentSuggestionsDelegate2 = new Engine.Console.ConsoleCommand/GetArgumentSuggestionsDelegate()

		getArgumentSuggestionsDelegate2..ctor(this, {'CustomArgumentSuggestionHandling' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Int32 1 = 1

		base.SetCustomArgumentHandling_DynamicFullyCustom(1, getArgumentSuggestionsDelegate2) //(Int32 argumentID, GetArgumentSuggestionsDelegate getArgumentSuggestions)

		base.SetArgumentInfo()
		System.Int32 1 = 1

		base.SetArgumentInfo()
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.Settings.ConfigureSettingCommand
	Engine.Console.ISuggestionCollection CustomArgumentSuggestionHandling(Engine.Console.ConsoleCommand/UserTextInput input, System.String& customArgumentDescription, System.Int32& argumentSuggestionOffset)
		ulong local5 = 0
		argumentSuggestionOffset.m_value = local5
		customArgumentDescription. = local5
		System.String currentArgumentInput = input.CurrentArgumentInput

		System.Collections.Generic.Dictionary`2/ValueCollection<TKey,TValue> values = .Values

		System.String string = System.Linq.Enumerable.FirstOrDefault<System.String>(values) //(IEnumerable`1 source)

		if (string == 0)
		endif
        

		System.String string2 = string.ToLowerInvariant()
		ulong local15 = 0
		System.Int32 1 = 1

		Engine.Console.SuggestionCollection suggestionCollection = Engine.Console.SuggestionCollection.CreateWithFilter(string2, 1, local15) //(String filterString, SuggestionFilter filterType, SuggestionSorter sortType)
		System.String currentArgumentInput2 = input.CurrentArgumentInput

		if ( != local5)
            goto INSN_1840A24E7
        endif
		Engine.Console.PublicInterface.ConsoleSettingHandler Settings = Engine.Console.StunConsole.<Settings>k__BackingField
		System.Collections.Generic.Dictionary`2<System.String,Engine.Console.Settings.ConsoleSetting> _Settings = Settings._Settings

		System.Collections.Generic.Dictionary`2/ValueCollection<System.String,Engine.Console.Settings.ConsoleSetting> values2 = _Settings.Values

		System.Int32 int32 = System.Linq.Enumerable.Count<Engine.Console.Settings.ConsoleSetting>(values2) //(IEnumerable`1 source)

		if (int32 == 0)
            goto INSN_1840A24D0
        endif
		  = int32.

		System.Collections.Generic.Dictionary`2/ValueCollection<TKey,TValue> values3 = .Values

		if (values3 == 0)
            goto INSN_1840A2454
        endif

		if (local5 < local26)
		    local5 += local5

		    if (local5 == local26)
                goto INSN_1840A243A
            endif
		    local5 += 1
		endif
        
		  = values3.
		  = values3.

		System.String string3 = int32.ToLowerInvariant()

		suggestionCollection.AddSuggestion()
		endwhile
    
		goto INSN_1840A2891
    
		string3 += string3
		string3 += constant66

		INSN_1840A2454:
		local5 += 1
		ulong local34 = 0

		if (values3 == 0)
        goto INSN_1840A24AB
    endif

		INSN_1840A24AB:

		if (local5 != 0)
        goto INSN_1840A2897
    endif

		if (local5 == 0)
        goto INSN_1840A24EA
    endif
		System.Int32 -1 = 4294967295

		if ( == 351)
        goto INSN_1840A26E6
    endif

		INSN_1840A24D0:

		INSN_1840A24E7:

		INSN_1840A24EA:
		Engine.Console.PublicInterface.ConsoleSettingHandler Settings2 = Engine.Console.StunConsole.<Settings>k__BackingField
		System.Collections.Generic.Dictionary`2<System.String,Engine.Console.Settings.ConsoleSetting> _Settings2 = Settings2._Settings

		System.Collections.Generic.Dictionary`2/ValueCollection<System.String,Engine.Console.Settings.ConsoleSetting> values4 = _Settings2.Values

		if (values4 == 0)
        goto INSN_1840A266E
    endif
		ulong local41 = 0
		  = values4.

		System.String string4 = local41.ToLowerInvariant()

		System.Boolean boolean = System.String.Equals(string4, string2) //(String a, String b)

		if (boolean != False)
		endwhile
    
		goto INSN_1840A28CA
    

		INSN_1840A266E:

		if (values4 == 0)
        goto INSN_1840A26AE
    endif

		INSN_1840A26AE:

		if (local5 != 0)
        goto INSN_1840A28D0
    endif

		if (values4 != 0)
        goto INSN_1840A26FE
    endif

		System.String string5 = System.String.Concat("No matching setting of name ", string, " found.") //(String str0, String str1, String str2)

		INSN_1840A26E6:
		return suggestionCollection

		INSN_1840A26FE:
		System.Int64 local51 = 6
		System.String[] local52 = new System.String[6]
		local52[0] = "Setting "
		  = values4.
		local52[1] = values4
		local52[2] = " is of type "
		System.Collections.Generic.Dictionary`2<TKey,TValue> dictionary = values4.dictionary

		System.String typeName = Engine.Console.Settings.SettingStorageTypeExtensions.GetTypeName()
		local52[3] = typeName
		local52[4] = ".
    Current Value: "

		System.Object value = values4.GetValue()

		if (value != 0)
        goto INSN_1840A282F
    endif

		INSN_1840A282F:

		System.String string6 = value.ToString()
		local52[5] = string6

		System.String string7 = System.String.Concat(local52) //(String[] values)
		throw new System.NullReferenceException()

		INSN_1840A2897:

		INSN_1840A28D0:



	Generated Pseudocode:

	Declaring Type: Engine.Console.Settings.ConfigureSettingCommand
	System.Void ExecuteCommand(System.String fullCommand, System.String argumentString)
		ulong local3 = 0
		Engine.Console.PublicInterface.ConsoleSettingHandler Settings = Engine.Console.StunConsole.<Settings>k__BackingField

		if (Settings._SettingManager > local3)

		    System.Collections.Generic.Dictionary`2<System.Int32,System.String> dictionary = base.SplitFullArgumentString(argumentString, True) //(String fullArgumentString, Boolean trimEndSpace)

		    System.Collections.Generic.Dictionary`2/ValueCollection<System.Int32,System.String> values = dictionary.Values
		    ulong local8 = 0

		    System.String string = System.Linq.Enumerable.ElementAtOrDefault<System.String>(values, local8) //(IEnumerable`1 source, Int32 index)

		    System.Collections.Generic.Dictionary`2/ValueCollection<System.Int32,System.String> values2 = dictionary.Values

		    System.String string2 = System.Linq.Enumerable.ElementAtOrDefault<System.String>(values2, 1) //(IEnumerable`1 source, Int32 index)

		    [instruction error - managed method being called is null]

		    if (string2 == 0)
		          = string2.

		        System.String string3 = string.ToLowerInvariant()

		        System.Boolean boolean = string2.TryGetValue(string3, local3) //(TKey key, TValue& value)

		        if (boolean != False)

		            System.Boolean boolean2 = local3.TryParseAndSetSetting(string2, local3, local3) //(String unparsedValue, Object& parsedValue, String& errorMessage)

		            if (boolean2 == False)

		                System.Object value = local3.GetValue()

		                Engine.Console.StunConsole.Write(local3) //(String message)
		                  = local3.

		                if (value == 0)
		                else

		                    System.String string4 = value.ToString()
		                endif
                        

		                System.String string5 = System.String.Concat("^y", local3, "^0 is currently set to ^y", string4) //(String str0, String str1, String str2, String str3)

		                Engine.Console.StunConsole.Write(string5) //(String message)
		                return
		            endif
                    

		            if (local3 != 0)
                        goto INSN_1840A2CC4
                    endif

		            INSN_1840A2CC4:

		            System.String string6 = local3.ToString()
		              = local3.

		            System.String string7 = System.String.Concat("^y", local3, "^0 was set to ^y", string6) //(String str0, String str1, String str2, String str3)

		            Engine.Console.StunConsole.Write(string7) //(String message)
		            ulong local27 = 0
		              = string7.

		            if (local27 == 0)
                        goto INSN_1840A2D57
                    endif

		            [instruction error - managed method being called is null]

		            INSN_1840A2D57:
		              = local3.

		            if (Invoke == 0)
                        goto INSN_1840A2C9B
                    endif

		            .Invoke(local3) //(T obj)
		        endif
                
		    endif
            
		    throw new System.NullReferenceException()


