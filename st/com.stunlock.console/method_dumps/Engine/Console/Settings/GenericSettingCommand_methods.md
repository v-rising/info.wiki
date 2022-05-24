Type: GenericSettingCommand


	Generated Pseudocode:

	Declaring Type: Engine.Console.Settings.GenericSettingCommand
	System.Void .ctor(System.String settingCommandPrefix, Engine.Console.Settings.ConsoleSetting setting)
		System.String _SettingName = setting._SettingName

		System.String string = System.String.Concat(settingCommandPrefix, _SettingName) //(String str0, String str1)
		Engine.Console.Settings.SettingStorageType _StorageType = setting._StorageType
		System.String _SettingDescription = setting._SettingDescription

		System.String typeName = Engine.Console.Settings.SettingStorageTypeExtensions.GetTypeName(_StorageType) //(SettingStorageType type)
		ulong local10 = 0

		System.String string2 = System.String.Concat(_SettingDescription, "
        (", typeName, " Setting)
        ") //(String str0, String str1, String str2, String str3)
		System.Int32 1 = 1

		base..ctor(string, string2, 1) //(String command, String description, Int32 argumentCount)
		this._Setting = setting
		Engine.Console.ConsoleCommand/GetArgumentSuggestionsDelegate getArgumentSuggestionsDelegate = new Engine.Console.ConsoleCommand/GetArgumentSuggestionsDelegate()
		getArgumentSuggestionsDelegate.method_ptr = CustomArgumentSuggestionHandling
		getArgumentSuggestionsDelegate.method = CustomArgumentSuggestionHandling
		getArgumentSuggestionsDelegate.m_target = this
		ulong local14 = 0

		base.SetCustomArgumentHandling_DynamicFullyCustom(local14, getArgumentSuggestionsDelegate) //(Int32 argumentID, GetArgumentSuggestionsDelegate getArgumentSuggestions)

		base.SetArgumentInfo()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Settings.GenericSettingCommand
	Engine.Console.ISuggestionCollection CustomArgumentSuggestionHandling(Engine.Console.ConsoleCommand/UserTextInput input, System.String& customArgumentDescription, System.Int32& argumentSuggestionOffset)
		ulong local4 = 0
		argumentSuggestionOffset.m_value = local4
		customArgumentDescription. = local4
		Engine.Console.Settings.ConsoleSetting _Setting = this._Setting
		Engine.Console.Settings.SettingStorageType _StorageType = _Setting._StorageType

		System.String typeName = Engine.Console.Settings.SettingStorageTypeExtensions.GetTypeName(_StorageType) //(SettingStorageType type)
		Engine.Console.Settings.ConsoleSetting _Setting2 = this._Setting

		System.String settingValueText = _Setting2.GetSettingValueText()

		System.String string = System.String.Concat("Setting Type: ", typeName, ", Current Setting Value: ", settingValueText) //(String str0, String str1, String str2, String str3)
		customArgumentDescription. = string
		Engine.Console.SuggestionCollection suggestionCollection = new Engine.Console.SuggestionCollection()
		ulong local15 = 0
		ulong local16 = 0

		suggestionCollection..ctor(local16, local15, 1) //(String filterString, SuggestionFilter filterType, SuggestionSorter sortType)
		return suggestionCollection
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Settings.GenericSettingCommand
	System.Void ExecuteCommand(System.String fullCommand, System.String argumentString)
		ulong local3 = 0
		Engine.Console.PublicInterface.ConsoleSettingHandler Settings = Engine.Console.StunConsole.<Settings>k__BackingField

		System.Boolean hasSettingManager = Settings.HasSettingManager

		if (hasSettingManager != False)

		    System.Collections.Generic.Dictionary`2<System.Int32,System.String> dictionary = base.SplitFullArgumentString(argumentString, True) //(String fullArgumentString, Boolean trimEndSpace)

		    System.Collections.Generic.Dictionary`2/ValueCollection<System.Int32,System.String> values = dictionary.Values
		    ulong local10 = 0

		    System.String string = System.Linq.Enumerable.ElementAtOrDefault<System.String>(values, local10) //(IEnumerable`1 source, Int32 index)

		    [instruction error - managed method being called is null]

		    if (string == 0)
		        Engine.Console.Settings.ConsoleSetting _Setting = this._Setting

		        System.Boolean boolean = _Setting.TryParseAndSetSetting(string, local3, local3) //(String unparsedValue, Object& parsedValue, String& errorMessage)

		        if (boolean != False)

		            if (local3 == 0)
		            else

		                System.String string2 = local3.ToString()
		            endif
                    
		            Engine.Console.Settings.ConsoleSetting _Setting2 = this._Setting
		            System.String _SettingName = _Setting2._SettingName

		            System.String string3 = System.String.Concat("^y", _SettingName, "^0 was set to ^y", string2) //(String str0, String str1, String str2, String str3)

		            Engine.Console.StunConsole.Write(string3) //(String message)
		            Engine.Console.Settings.ConsoleSetting _Setting3 = this._Setting

		            string3.SettingValueChanged(_Setting3, local3) //(ConsoleSetting setting, Object parsedValue)
		            Engine.Console.Settings.ConsoleSetting _Setting4 = this._Setting

		            _Setting4.InvokeSettingChanged()
		            return
		        endif
                

		        [instruction error - managed method being called is null]

		        if (string != 0)
                    goto INSN_183DE2222
                endif

		        Engine.Console.StunConsole.Write(local3) //(String message)

		        INSN_183DE2222:
		        Engine.Console.Settings.ConsoleSetting _Setting5 = this._Setting

		        System.Object value = _Setting5.GetValue()
		        Engine.Console.Settings.ConsoleSetting _Setting6 = this._Setting
		        System.String _SettingName2 = _Setting6._SettingName

		        if (value != 0)
                    goto INSN_183DE226B
                endif

		        INSN_183DE226B:

		        System.String string4 = value.ToString()

		        System.String string5 = System.String.Concat("^y", _SettingName2, "^0 is currently set to ^y", string4) //(String str0, String str1, String str2, String str3)

		        Engine.Console.StunConsole.Write(string5) //(String message)
		        return
		    endif
            
		    throw new System.NullReferenceException()


