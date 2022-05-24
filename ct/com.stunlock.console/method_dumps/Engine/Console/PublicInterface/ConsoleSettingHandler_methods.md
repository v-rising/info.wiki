Type: ConsoleSettingHandler


	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleSettingHandler
	System.Void add_SettingChanged(Engine.Console.PublicInterface.ConsoleSettingHandler/SettingChangedDelegate value)
		Engine.Console.PublicInterface.ConsoleSettingHandler/SettingChangedDelegate settingChanged = this.SettingChanged

		System.Delegate delegate = System.Delegate.Combine(settingChanged, value) //(Delegate a, Delegate b)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_1840B4703
            endif
		endif
        

		if (delegate == settingChanged)
		    return

		    INSN_1840B4703:



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleSettingHandler
	System.Void remove_SettingChanged(Engine.Console.PublicInterface.ConsoleSettingHandler/SettingChangedDelegate value)
		Engine.Console.PublicInterface.ConsoleSettingHandler/SettingChangedDelegate settingChanged = this.SettingChanged

		System.Delegate delegate = System.Delegate.Remove(settingChanged, value) //(Delegate source, Delegate value)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_1840B47F3
            endif
		endif
        

		if (delegate == settingChanged)
		    return

		    INSN_1840B47F3:



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleSettingHandler
	System.Collections.Generic.IEnumerable`1<Engine.Console.Settings.ConsoleSetting> get_Settings()
		System.Collections.Generic.Dictionary`2<System.String,Engine.Console.Settings.ConsoleSetting> _Settings = this._Settings

		System.Collections.Generic.Dictionary`2/ValueCollection<System.String,Engine.Console.Settings.ConsoleSetting> values = _Settings.Values
		return values
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleSettingHandler
	System.Boolean get_HasSettingManager()
		return 



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleSettingHandler
	Engine.Console.Settings.ISettingManager get_SettingManager()
		Engine.Console.Settings.ISettingManager _SettingManager = this._SettingManager
		return _SettingManager



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleSettingHandler
	System.Void SettingValueChanged(Engine.Console.Settings.ConsoleSetting setting, System.Object parsedValue)
		Engine.Console.PublicInterface.ConsoleSettingHandler/SettingChangedDelegate settingChanged = this.SettingChanged

		if (settingChanged != 0)

		    settingChanged.Invoke(setting, parsedValue) //(ConsoleSetting setting, Object newValue)
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleSettingHandler
	System.Void SetSettingCommandPrefix(System.String settingCommandPrefix)
		this._SettingCommandPrefix = settingCommandPrefix



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleSettingHandler
	System.Void InitializeCopyCommand(System.Action`1<System.String> copyToClipboardDelegate)
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField
		Engine.Console.Commands.CopyCommand copyCommand = new Engine.Console.Commands.CopyCommand()

		copyCommand..ctor("Copy", "", 1) //(String command, String description, Int32 argumentCount)
		copyCommand._CopyToClipboard = copyToClipboardDelegate

		copyCommand.SetArgumentInfo()
		copyCommand.<Description>k__BackingField = "Copies the output of the sub command."
		Engine.Console.ConsoleCommand/GetArgumentSuggestionsDelegate getArgumentSuggestionsDelegate = new Engine.Console.ConsoleCommand/GetArgumentSuggestionsDelegate()

		getArgumentSuggestionsDelegate..ctor(copyCommand, {'CustomArgumentSuggestionHandling' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ulong local13 = 0

		copyCommand.SetCustomArgumentHandling_DynamicFullyCustom(local13, getArgumentSuggestionsDelegate) //(Int32 argumentID, GetArgumentSuggestionsDelegate getArgumentSuggestions)

		Engine.Console.Commands.CopyCommand copyCommand2 = Commands.RegisterCommand<Engine.Console.Commands.CopyCommand>(copyCommand) //(ConsoleCommandType command)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleSettingHandler
	System.Void SetSettingManager(Engine.Console.Settings.ISettingManager customManager)
		ulong local3 = 0
		ulong local4 = 0
		this._SettingManager = customManager
		Engine.Console.Settings.ISettingManager _SettingManager = this._SettingManager
		System.Boolean local6 = _SettingManager != 0

		if (local6 != )

		    if (_SettingManager != 0)

		        if (this._ToggleSettingCommand == local4)
		            Engine.Console.Settings.ToggleSettingCommand toggleSettingCommand = new Engine.Console.Settings.ToggleSettingCommand()

		            toggleSettingCommand..ctor()
		            this._ToggleSettingCommand = toggleSettingCommand
		        endif
                
		        Engine.Console.Settings.ToggleSettingCommand _ToggleSettingCommand = this._ToggleSettingCommand

		        Engine.Console.Settings.ToggleSettingCommand toggleSettingCommand2 = local6.RegisterCommand<Engine.Console.Settings.ToggleSettingCommand>(_ToggleSettingCommand) //(ConsoleCommandType command)
		        System.Collections.Generic.Dictionary`2<System.String,Engine.Console.Settings.GenericSettingCommand> _SettingCommands = this._SettingCommands

		        System.Collections.Generic.Dictionary`2/ValueCollection<System.String,Engine.Console.Settings.GenericSettingCommand> values = _SettingCommands.Values

		        System.Collections.Generic.Dictionary`2/ValueCollection/Enumerator<TKey,TValue> enumerator = .GetEnumerator()

		        System.Boolean boolean = .MoveNext()

		        if (boolean == False)
                    goto INSN_1840B432C
                endif

		        Engine.Console.ConsoleCommand consoleCommand = boolean.RegisterCommand<Engine.Console.ConsoleCommand>(local3) //(ConsoleCommandType command)

		        INSN_1840B432C:
		        local4 += 1

		        .Dispose()

		        if (constant40 != 0)
                    goto INSN_1840B44AD
                endif

		        if (local4 == 0)
                    goto INSN_1840B4386
                endif
		        System.Int32 -1 = 4294967295

		        if ( == 213)
                    goto INSN_1840B448F
                endif
		    endif
            
		    Engine.Console.Settings.ToggleSettingCommand _ToggleSettingCommand2 = this._ToggleSettingCommand

		    local6.RemoveCommand(_ToggleSettingCommand2) //(ConsoleCommand command)
		    System.Collections.Generic.Dictionary`2<System.String,Engine.Console.Settings.GenericSettingCommand> _SettingCommands2 = this._SettingCommands

		    System.Collections.Generic.Dictionary`2/ValueCollection<System.String,Engine.Console.Settings.GenericSettingCommand> values2 = _SettingCommands2.Values

		    System.Collections.Generic.Dictionary`2/ValueCollection/Enumerator<TKey,TValue> enumerator2 = .GetEnumerator()

		    System.Boolean boolean2 = .MoveNext()

		    if (boolean2 == False)
                goto INSN_1840B4464
            endif

		    boolean2.RemoveCommand(local3) //(ConsoleCommand command)

		    INSN_1840B4464:

		    .Dispose()

		    if (constant68 != 0)
                goto INSN_1840B44D0
            endif
		endif
        
		return
		throw new System.NullReferenceException()

		INSN_1840B44AD:

		INSN_1840B44D0:



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleSettingHandler
	System.Void RegisterStringSetting(System.String settingName, System.String settingDescription, System.Boolean storeOnDisk, System.String defaultValue)
		Engine.Console.Settings.ConsoleSetting consoleSetting = new Engine.Console.Settings.ConsoleSetting()
		ulong local6 = 0

		consoleSetting..ctor()

		this.NewSetting(settingName, consoleSetting) //(String settingName, ConsoleSetting setting)
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleSettingHandler
	System.Void RegisterFloatSetting(System.String settingName, System.String settingDescription, System.Boolean storeOnDisk, System.Single defaultValue)
		Engine.Console.Settings.ConsoleSetting consoleSetting = new Engine.Console.Settings.ConsoleSetting()
		ulong local7 = 0

		consoleSetting..ctor()

		this.NewSetting(settingName, consoleSetting) //(String settingName, ConsoleSetting setting)
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleSettingHandler
	System.Void RegisterIntegerSetting(System.String settingName, System.String settingDescription, System.Boolean storeOnDisk, System.Int32 defaultValue)
		Engine.Console.Settings.ConsoleSetting consoleSetting = new Engine.Console.Settings.ConsoleSetting()
		ulong local7 = 0

		consoleSetting..ctor()

		this.NewSetting(settingName, consoleSetting) //(String settingName, ConsoleSetting setting)
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleSettingHandler
	System.Void RegisterBooleanSetting(System.String settingName, System.String settingDescription, System.Boolean storeOnDisk, System.Boolean defaultValue)

		if (constant1 == 0)
		endif
        
		Engine.Console.Settings.ConsoleSetting consoleSetting = new Engine.Console.Settings.ConsoleSetting()
		ulong local7 = 0

		consoleSetting..ctor()

		this.NewSetting(settingName, consoleSetting) //(String settingName, ConsoleSetting setting)
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleSettingHandler
	System.Void RegisterDoubleSetting(System.String settingName, System.String settingDescription, System.Boolean storeOnDisk, System.Double defaultValue)
		Engine.Console.Settings.ConsoleSetting consoleSetting = new Engine.Console.Settings.ConsoleSetting()
		ulong local6 = 0

		consoleSetting..ctor()

		this.NewSetting(settingName, consoleSetting) //(String settingName, ConsoleSetting setting)
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleSettingHandler
	System.Void RegisterStringSetting(System.String settingName, System.String settingDescription, System.Boolean storeOnDisk, System.String defaultValue, System.Action`1<Engine.Console.Settings.ConsoleSetting> settingChanged)
		Engine.Console.Settings.ConsoleSetting consoleSetting = new Engine.Console.Settings.ConsoleSetting()
		ulong local7 = 0

		consoleSetting..ctor()

		this.NewSetting(settingName, consoleSetting) //(String settingName, ConsoleSetting setting)
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleSettingHandler
	System.Void RegisterFloatSetting(System.String settingName, System.String settingDescription, System.Boolean storeOnDisk, System.Single defaultValue, System.Action`1<Engine.Console.Settings.ConsoleSetting> settingChanged)
		Engine.Console.Settings.ConsoleSetting consoleSetting = new Engine.Console.Settings.ConsoleSetting()

		consoleSetting..ctor()

		this.NewSetting(settingName, consoleSetting) //(String settingName, ConsoleSetting setting)
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleSettingHandler
	System.Void RegisterIntegerSetting(System.String settingName, System.String settingDescription, System.Boolean storeOnDisk, System.Int32 defaultValue, System.Action`1<Engine.Console.Settings.ConsoleSetting> settingChanged)
		Engine.Console.Settings.ConsoleSetting consoleSetting = new Engine.Console.Settings.ConsoleSetting()

		consoleSetting..ctor()

		this.NewSetting(settingName, consoleSetting) //(String settingName, ConsoleSetting setting)
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleSettingHandler
	System.Void RegisterBooleanSetting(System.String settingName, System.String settingDescription, System.Boolean storeOnDisk, System.Boolean defaultValue, System.Action`1<Engine.Console.Settings.ConsoleSetting> settingChanged)

		if (constant1 == 0)
		endif
        
		Engine.Console.Settings.ConsoleSetting consoleSetting = new Engine.Console.Settings.ConsoleSetting()

		consoleSetting..ctor()

		this.NewSetting(settingName, consoleSetting) //(String settingName, ConsoleSetting setting)
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleSettingHandler
	System.Void RegisterDoubleSetting(System.String settingName, System.String settingDescription, System.Boolean storeOnDisk, System.Double defaultValue, System.Action`1<Engine.Console.Settings.ConsoleSetting> settingChanged)
		Engine.Console.Settings.ConsoleSetting consoleSetting = new Engine.Console.Settings.ConsoleSetting()

		consoleSetting..ctor()

		this.NewSetting(settingName, consoleSetting) //(String settingName, ConsoleSetting setting)
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleSettingHandler
	System.Void NewSetting(System.String settingName, Engine.Console.Settings.ConsoleSetting setting)
		System.String _SettingCommandPrefix = this._SettingCommandPrefix
		Engine.Console.Settings.GenericSettingCommand genericSettingCommand = new Engine.Console.Settings.GenericSettingCommand()

		genericSettingCommand..ctor(_SettingCommandPrefix, setting) //(String settingCommandPrefix, ConsoleSetting setting)
		System.Collections.Generic.Dictionary`2<System.String,Engine.Console.Settings.ConsoleSetting> _Settings = this._Settings

		System.String string = settingName.ToLowerInvariant()
		throw new System.NullReferenceException()
		System.Collections.Generic.Dictionary`2<System.String,Engine.Console.Settings.GenericSettingCommand> _SettingCommands = this._SettingCommands

		System.String string2 = settingName.ToLowerInvariant()
		throw new System.NullReferenceException()

		if (this._SettingManager > 0)
		    Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField

		    Engine.Console.Settings.GenericSettingCommand genericSettingCommand2 = Commands.RegisterCommand<Engine.Console.Settings.GenericSettingCommand>(genericSettingCommand) //(ConsoleCommandType command)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleSettingHandler
	System.Boolean TryGetSetting(System.String settingName, Engine.Console.Settings.ConsoleSetting& setting)
		System.Collections.Generic.Dictionary`2<System.String,Engine.Console.Settings.ConsoleSetting> _Settings = this._Settings

		System.String string = settingName.ToLowerInvariant()

		System.Boolean boolean = _Settings.TryGetValue()
		return boolean
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleSettingHandler
	Engine.Console.Settings.ConsoleSetting GetSetting(System.String settingName)
		System.Collections.Generic.Dictionary`2<System.String,Engine.Console.Settings.ConsoleSetting> _Settings = this._Settings

		System.String string = settingName.ToLowerInvariant()

		System.Boolean boolean = _Settings.TryGetValue()
		return local3
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleSettingHandler
	System.Void .ctor()
		this._SettingCommandPrefix = ""
		System.Collections.Generic.Dictionary`2<System.String,Engine.Console.Settings.GenericSettingCommand> dictionary = new System.Collections.Generic.Dictionary`2<System.String,Engine.Console.Settings.GenericSettingCommand>()

		dictionary..ctor()
		this._SettingCommands = dictionary
		System.Collections.Generic.Dictionary`2<System.String,Engine.Console.Settings.ConsoleSetting> dictionary2 = new System.Collections.Generic.Dictionary`2<System.String,Engine.Console.Settings.ConsoleSetting>()

		dictionary2..ctor()
		this._Settings = dictionary2

		base..ctor()
		return


