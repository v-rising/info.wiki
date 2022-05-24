Type: ConsoleProfileHandler


	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleProfileHandler
	Engine.Console.ConsoleProfileUsage get_ProfileUsage()
		Engine.Console.ConsoleProfileUsage _ProfileUsage = this._ProfileUsage
		return _ProfileUsage



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleProfileHandler
	Engine.Console.KeybindingEnumerator GetActiveKeybindingsEnumerator()
		ulong local1 = 0
		this. = local1
		this. = local1
		this._ProfileUsage = local1
		this._DefaultProfileName = local1
		this._ActiveProfile = local1

		this..ctor()
		return this



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleProfileHandler
	System.Collections.Generic.IEnumerable`1<Engine.Console.ConsoleAlias> get_ActiveAliases()
		Engine.Console.ConsoleProfile _ActiveProfile = this._ActiveProfile

		if (_ActiveProfile == 0)
		    return Empty
		endif
        
		System.Collections.Generic.List`1<Engine.Console.ConsoleAlias> _LocalAndInheritedAliasCollection = _ActiveProfile._LocalAndInheritedAliasCollection
		return _LocalAndInheritedAliasCollection



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleProfileHandler
	System.Void Configure(System.String defaultProfileName, Engine.Console.ConsoleProfileUsage usage)
		System.Int32 local3 = usage.value__
		System.String _DefaultProfileName = this._DefaultProfileName
		ulong local6 = 0
		this._ProfileUsage = local3

		System.Boolean isValidFilename = this.IsValidFilename(_DefaultProfileName) //(String fileName)

		if (isValidFilename == False)

		    Engine.Console.StunConsole.Write("^rERROR>^0 Configuration Error. Invalid Default Profile Name supplied in configuration, defaulting to "Default"") //(String message)
		endif
        
		this._DefaultProfileName = defaultProfileName

		if (this._ProfileUsage == local6)
            goto INSN_1840AE2EA
        endif
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField
		Engine.Console.Commands.ConsoleProfileInfoCommand consoleProfileInfoCommand = new Engine.Console.Commands.ConsoleProfileInfoCommand()
		ulong local12 = 0

		consoleProfileInfoCommand..ctor("Console.ProfileInfo", "", local12) //(String command, String description, Int32 argumentCount)
		consoleProfileInfoCommand.<Description>k__BackingField = "Display info about the current console profile."

		Engine.Console.Commands.ConsoleProfileInfoCommand consoleProfileInfoCommand2 = Commands.RegisterCommand<Engine.Console.Commands.ConsoleProfileInfoCommand>(consoleProfileInfoCommand) //(ConsoleCommandType command)
		this._ConsoleProfileInfoCommand = consoleProfileInfoCommand2
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands2 = Engine.Console.StunConsole.<Commands>k__BackingField
		Engine.Console.Commands.KeybindingCreateBindingCommand keybindingCreateBindingCommand = new Engine.Console.Commands.KeybindingCreateBindingCommand()
		ulong local17 = 0

		keybindingCreateBindingCommand..ctor("Console.Bind", local17) //(String commandString, Boolean temporaryBindings)

		Engine.Console.Commands.KeybindingCreateBindingCommand keybindingCreateBindingCommand2 = Commands2.RegisterCommand<Engine.Console.Commands.KeybindingCreateBindingCommand>(keybindingCreateBindingCommand) //(ConsoleCommandType command)
		this._KeybindingCreateBindingCommand = keybindingCreateBindingCommand2
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands3 = Engine.Console.StunConsole.<Commands>k__BackingField
		Engine.Console.Commands.KeybindingCreateBindingCommand keybindingCreateBindingCommand3 = new Engine.Console.Commands.KeybindingCreateBindingCommand()

		keybindingCreateBindingCommand3..ctor("Console.TempBind", True) //(String commandString, Boolean temporaryBindings)

		Engine.Console.Commands.KeybindingCreateBindingCommand keybindingCreateBindingCommand4 = Commands3.RegisterCommand<Engine.Console.Commands.KeybindingCreateBindingCommand>(keybindingCreateBindingCommand3) //(ConsoleCommandType command)
		this._KeybindingCreateTempBindingCommand = keybindingCreateBindingCommand4
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands4 = Engine.Console.StunConsole.<Commands>k__BackingField
		Engine.Console.Commands.KeybindingUnbindCommand keybindingUnbindCommand = new Engine.Console.Commands.KeybindingUnbindCommand()

		keybindingUnbindCommand..ctor()

		Engine.Console.Commands.KeybindingUnbindCommand keybindingUnbindCommand2 = Commands4.RegisterCommand<Engine.Console.Commands.KeybindingUnbindCommand>(keybindingUnbindCommand) //(ConsoleCommandType command)
		this._KeybindingUnbindCommand = keybindingUnbindCommand2
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands5 = Engine.Console.StunConsole.<Commands>k__BackingField
		Engine.Console.Commands.KeybindingClearTempBindingsCommand keybindingClearTempBindingsCommand = new Engine.Console.Commands.KeybindingClearTempBindingsCommand()

		keybindingClearTempBindingsCommand..ctor()

		Engine.Console.Commands.KeybindingClearTempBindingsCommand keybindingClearTempBindingsCommand2 = Commands5.RegisterCommand<Engine.Console.Commands.KeybindingClearTempBindingsCommand>(keybindingClearTempBindingsCommand) //(ConsoleCommandType command)
		this._KeybindingClearTempBindingsCommand = keybindingClearTempBindingsCommand2
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands6 = Engine.Console.StunConsole.<Commands>k__BackingField
		Engine.Console.Commands.CreateAliasCommand createAliasCommand = new Engine.Console.Commands.CreateAliasCommand()

		createAliasCommand..ctor("Console.Alias", "", 2) //(String command, String description, Int32 argumentCount)

		createAliasCommand.SetArgumentInfo()

		createAliasCommand.SetArgumentInfo()
		createAliasCommand.<Description>k__BackingField = "Creates a custom alias for a console command."
		Engine.Console.ConsoleCommand/GetArgumentSuggestionsDelegate getArgumentSuggestionsDelegate = new Engine.Console.ConsoleCommand/GetArgumentSuggestionsDelegate()

		getArgumentSuggestionsDelegate..ctor(createAliasCommand, {'CustomArgumentSuggestionHandling' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Int32 1 = 1

		createAliasCommand.SetCustomArgumentHandling_DynamicFullyCustom(1, getArgumentSuggestionsDelegate) //(Int32 argumentID, GetArgumentSuggestionsDelegate getArgumentSuggestions)

		Engine.Console.Commands.CreateAliasCommand createAliasCommand2 = Commands6.RegisterCommand<Engine.Console.Commands.CreateAliasCommand>(createAliasCommand) //(ConsoleCommandType command)
		this._CreateAliasCommand = createAliasCommand2
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands7 = Engine.Console.StunConsole.<Commands>k__BackingField
		Engine.Console.Commands.RemoveAliasCommand removeAliasCommand = new Engine.Console.Commands.RemoveAliasCommand()

		removeAliasCommand..ctor()

		Engine.Console.Commands.RemoveAliasCommand removeAliasCommand2 = Commands7.RegisterCommand<Engine.Console.Commands.RemoveAliasCommand>(removeAliasCommand) //(ConsoleCommandType command)
		this._RemoveAliasCommand = removeAliasCommand2

		if (this._ProfileUsage != 2)
            goto INSN_1840ADF03
        endif
		Engine.Console.Commands.ConsoleProfileSetProfileCommand consoleProfileSetProfileCommand = new Engine.Console.Commands.ConsoleProfileSetProfileCommand()

		consoleProfileSetProfileCommand..ctor("Console.SetProfile", "", 1) //(String command, String description, Int32 argumentCount)

		consoleProfileSetProfileCommand.SetArgumentInfo()
		consoleProfileSetProfileCommand.<Description>k__BackingField = "Switch to another console profile (which contains keybindings and aliases)."
		System.Action`1<Engine.Console.ArgumentSuggestionCollection> action = new System.Action`1<Engine.Console.ArgumentSuggestionCollection>()

		action..ctor(consoleProfileSetProfileCommand, {'GetProfileNameSuggestions' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Collections.Generic.Dictionary`2<System.Int32,Engine.Console.ConsoleCommand/Argument> arguments = consoleProfileSetProfileCommand.Arguments

		System.Boolean boolean = arguments.TryGetValue()

		if (boolean == False)
            goto INSN_1840ADDD4
        endif

		arguments.SetSuggestionHandling_Dynamic(action) //(Action`1 getMethod)

		INSN_1840ADDD4:

		Engine.Console.Commands.ConsoleProfileSetProfileCommand consoleProfileSetProfileCommand2 = removeAliasCommand2.RegisterCommand<Engine.Console.Commands.ConsoleProfileSetProfileCommand>(consoleProfileSetProfileCommand) //(ConsoleCommandType command)
		this._ConsoleProfileSetProfileCommand = consoleProfileSetProfileCommand2
		Engine.Console.Commands.ConsoleProfileExtendCommand consoleProfileExtendCommand = new Engine.Console.Commands.ConsoleProfileExtendCommand()

		consoleProfileExtendCommand..ctor("Console.ExtendProfile", "", 1) //(String command, String description, Int32 argumentCount)

		consoleProfileExtendCommand.SetArgumentInfo()
		consoleProfileExtendCommand.<Description>k__BackingField = "Extends the current profile with the specified base profile.
        Extended profiles prioritize all bindings/aliases from themselves over the base profile."

		Engine.Console.Commands.ConsoleProfileExtendCommand consoleProfileExtendCommand2 = consoleProfileSetProfileCommand2.RegisterCommand<Engine.Console.Commands.ConsoleProfileExtendCommand>(consoleProfileExtendCommand) //(ConsoleCommandType command)
		this._ConsoleProfileExtendCommand = consoleProfileExtendCommand2

		INSN_1840ADF03:

		System.String string = this.ReadActiveConsoleProfile()

		System.Boolean boolean2 = this.TryChangeProfile("CommonProfileBase") //(String profileName)

		System.Boolean boolean3 = this.TryChangeProfile(string) //(String profileName)
		Engine.Console.ConsoleProfile _ActiveProfile = this._ActiveProfile

		this..ctor(_ActiveProfile) //(ConsoleProfile profile)

		System.Boolean boolean4 = this.MoveNext()

		if (boolean4 == False)
            goto INSN_1840ADF92
        endif

		System.Boolean boolean5 = this.MoveNext()

		if (boolean5 != False)
            goto INSN_1840ADF80
        endif

		INSN_1840ADF92:

		Engine.Console.StunConsole.Write("Console Storage Initialized.") //(String message)
		System.String[] local77 = new System.String[7]

		if ("Active Console Profile: " == 0)
            goto INSN_1840AE006
        endif

		if ("Active Console Profile: " == 0)
            goto INSN_1840AE732
        endif

		INSN_1840AE006:
		local77[0] = "Active Console Profile: "
		Engine.Console.ConsoleProfile _ActiveProfile2 = this._ActiveProfile

		if (_ActiveProfile2 == 0)
            goto INSN_1840AE04A
        endif

		INSN_1840AE04A:

		if ("<PROFILES DISABLED>" == 0)
            goto INSN_1840AE06E
        endif

		if ("<PROFILES DISABLED>" == 0)
            goto INSN_1840AE758
        endif

		INSN_1840AE06E:
		local77[1] = "<PROFILES DISABLED>"

		if (" (" == 0)
            goto INSN_1840AE0B2
        endif

		if (" (" == 0)
            goto INSN_1840AE778
        endif

		INSN_1840AE0B2:
		local77[2] = " ("

		System.String string2 = .ToString()

		if (string2 == 0)
            goto INSN_1840AE0F6
        endif

		if (string2 == 0)
            goto INSN_1840AE798
        endif

		INSN_1840AE0F6:
		local77[3] = string2

		if (" keybinds, " == 0)
            goto INSN_1840AE13A
        endif

		if (" keybinds, " == 0)
            goto INSN_1840AE7B8
        endif

		INSN_1840AE13A:
		local77[4] = " keybinds, "
		Engine.Console.ConsoleProfile _ActiveProfile3 = this._ActiveProfile

		if (_ActiveProfile3 != 0)
            goto INSN_1840AE209
        endif

		INSN_1840AE209:

		System.Int32 int32 = System.Linq.Enumerable.Count<Engine.Console.ConsoleAlias>()

		System.String string3 = .ToString()

		if (string3 == 0)
            goto INSN_1840AE247
        endif

		if (string3 == 0)
            goto INSN_1840AE7D8
        endif

		INSN_1840AE247:
		local77[5] = string3

		if (" aliases)." == 0)
            goto INSN_1840AE28B
        endif

		if (" aliases)." == 0)
            goto INSN_1840AE7F8
        endif

		INSN_1840AE28B:
		local77[6] = " aliases)."

		System.String string4 = System.String.Concat(local77) //(String[] values)

		Engine.Console.StunConsole.Write(string4) //(String message)

		Engine.Console.StunConsole.Write("Use the command ^yList^0 to list available console commands.") //(String message)

		Engine.Console.StunConsole.Write("") //(String message)
		return

		INSN_1840AE2EA:
		ulong local91 = 0
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands8 = Engine.Console.StunConsole.<Commands>k__BackingField
		  = string3.

		Commands8.RemoveCommand(local91) //(ConsoleCommand command)
		ulong local94 = 0
		string3. = local6
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands9 = Engine.Console.StunConsole.<Commands>k__BackingField
		  = string3.

		Commands9.RemoveCommand(local94) //(ConsoleCommand command)
		ulong local97 = 0
		string3. = local6
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands10 = Engine.Console.StunConsole.<Commands>k__BackingField
		  = string3.

		Commands10.RemoveCommand(local97) //(ConsoleCommand command)
		ulong local100 = 0
		string3. = local6
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands11 = Engine.Console.StunConsole.<Commands>k__BackingField
		  = string3.

		Commands11.RemoveCommand(local100) //(ConsoleCommand command)
		ulong local103 = 0
		string3. = local6
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands12 = Engine.Console.StunConsole.<Commands>k__BackingField
		  = string3.

		Commands12.RemoveCommand(local103) //(ConsoleCommand command)
		ulong local106 = 0
		string3. = local6
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands13 = Engine.Console.StunConsole.<Commands>k__BackingField
		  = string3.

		Commands13.RemoveCommand(local106) //(ConsoleCommand command)
		ulong local109 = 0
		string3. = local6
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands14 = Engine.Console.StunConsole.<Commands>k__BackingField
		  = string3.

		Commands14.RemoveCommand(local109) //(ConsoleCommand command)
		ulong local112 = 0
		string3. = local6
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands15 = Engine.Console.StunConsole.<Commands>k__BackingField
		  = string3.

		Commands15.RemoveCommand(local112) //(ConsoleCommand command)
		ulong local115 = 0
		string3. = local6
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands16 = Engine.Console.StunConsole.<Commands>k__BackingField
		  = string3.

		Commands16.RemoveCommand(local115) //(ConsoleCommand command)
		string3. = local6
		throw new System.NullReferenceException()

		INSN_1840AE732:

		INSN_1840AE758:

		INSN_1840AE778:

		INSN_1840AE798:

		INSN_1840AE7B8:

		INSN_1840AE7D8:

		INSN_1840AE7F8:



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleProfileHandler
	System.String ReadActiveConsoleProfile()
		System.String _DefaultProfileName = this._DefaultProfileName
		System.String ConsoleDataFolder = Engine.Console.StunConsole.<ConsoleDataFolder>k__BackingField

		System.String string = System.IO.Path.Combine(ConsoleDataFolder, "DefaultProfile") //(String path1, String path2)

		System.Boolean boolean = System.IO.File.Exists(string) //(String path)

		if (boolean != False)
		    System.IO.StreamReader streamReader = new System.IO.StreamReader()

		    streamReader..ctor(string) //(String path)

		    System.String string2 = streamReader.ReadLine()

		    streamReader.Close()

		    System.Boolean isValidFilename = this.IsValidFilename(string2) //(String fileName)

		    if (isValidFilename == False)
                goto INSN_1840AEB06
            endif
		endif
        
		return _DefaultProfileName

		INSN_1840AEB06:
		System.Exception exception = new System.Exception()

		exception..ctor()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleProfileHandler
	System.Void SaveActiveConsoleProfile(System.String profileName)
		System.String ConsoleDataFolder = Engine.Console.StunConsole.<ConsoleDataFolder>k__BackingField

		System.String string = System.IO.Path.Combine(ConsoleDataFolder, "DefaultProfile") //(String path1, String path2)
		System.IO.StreamWriter streamWriter = new System.IO.StreamWriter()
		ulong local8 = 0

		streamWriter..ctor(string, local8) //(String path, Boolean append)

		streamWriter.WriteLine(profileName) //(String value)

		streamWriter.Flush()

		streamWriter.Close()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleProfileHandler
	System.Void UpdateAliases()
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.List`1<Engine.Console.ConsoleCommand> _AliasCommands = this._AliasCommands

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		    ulong local8 = 0
		      = boolean.
		      = local2.

		    System.String string = local8.ToLowerInvariant()

		    System.Boolean boolean2 = local8.Remove(string) //(TKey key)
		endif
        
		local3 += 1

		.Dispose()

		if (constant35 != 0)
            goto INSN_1840AF8AD
        endif

		if (local3 == 0)
            goto INSN_1840AF720
        endif
		System.Int32 -1 = 4294967295

		INSN_1840AF720:

		.Clear()

		if (-1 != 0)
		    Engine.Console.Commands.RunAliasCommand runAliasCommand = new Engine.Console.Commands.RunAliasCommand()

		    runAliasCommand..ctor()

		    Engine.Console.Commands.RunAliasCommand runAliasCommand2 = runAliasCommand.RegisterCommand<Engine.Console.Commands.RunAliasCommand>(runAliasCommand) //(ConsoleCommandType command)

		    runAliasCommand.Add(runAliasCommand) //(T item)
		endwhile
        
		goto INSN_1840AF8C2
        

		if (local14 == 0)
            goto INSN_1840AF85F
        endif
		ulong local22 = 0

		INSN_1840AF85F:

		if (constant62 != 0)
            goto INSN_1840AF8C8
        endif

		local22.UpdateRemovableAliases()
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1840AF8AD:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1840AF8C2:
		throw new System.NullReferenceException()

		INSN_1840AF8C8:



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleProfileHandler
	System.Boolean TryChangeProfile(System.String profileName)

		if (this._ProfileUsage != 0)

		    System.Boolean isValidFilename = this.IsValidFilename(profileName) //(String fileName)

		    if (isValidFilename != False)
		        Engine.Console.ConsoleProfile _ActiveProfile = this._ActiveProfile

		        if (_ActiveProfile != 0)
		            System.Action action = new System.Action()

		            action..ctor(this, {'UpdateAliases' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		            System.Action activeAliasesUpdated = _ActiveProfile.ActiveAliasesUpdated

		            System.Delegate delegate = System.Delegate.Remove(activeAliasesUpdated, action) //(Delegate source, Delegate value)

		            if (delegate != 0)

		                if (delegate == 0)
                            goto INSN_1840AF2AB
                        endif
		            endif
                    

		            if (delegate == activeAliasesUpdated)
		            endif
                    
		            Engine.Console.ConsoleProfile consoleProfile = new Engine.Console.ConsoleProfile()

		            consoleProfile..ctor()
		            this._ActiveProfile = consoleProfile
		            Engine.Console.ConsoleProfile _ActiveProfile2 = this._ActiveProfile
		            System.Action action2 = new System.Action()

		            action2..ctor(this, {'UpdateAliases' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		            System.Action activeAliasesUpdated2 = _ActiveProfile2.ActiveAliasesUpdated

		            System.Delegate delegate2 = System.Delegate.Combine(activeAliasesUpdated2, action2) //(Delegate a, Delegate b)

		            if (delegate2 == 0)
                        goto INSN_1840AF1FF
                    endif

		            if (delegate2 == 0)
                        goto INSN_1840AF2B7
                    endif

		            INSN_1840AF1FF:

		            if (delegate2 != activeAliasesUpdated2)
                        goto INSN_1840AF1D0
                    endif

		            this.UpdateAliases()

		            this.SaveActiveConsoleProfile(profileName) //(String profileName)
		            return True
		        endif
                

		        System.String string = System.String.Concat("^rERROR>^0 Desired console profile name ^y'", profileName, "'^0 contains invalid characters for file names.") //(String str0, String str1, String str2)

		        Engine.Console.StunConsole.Write(string) //(String message)
		        ulong local26 = 0
		        return local26
		    endif
            
		    ulong local27 = 0
		    return local27

		    INSN_1840AF2AB:

		    INSN_1840AF2B7:



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleProfileHandler
	System.Boolean IsValidFilename(System.String fileName)

		[instruction error - managed method being called is null]

		if (Path != 0)
		    ulong local3 = 0
		    return local3
		endif
        
		ulong local4 = 0

		System.Char[] invalidFileNameChars = System.IO.Path.GetInvalidFileNameChars()

		System.Int32 int32 = fileName.IndexOfAny(invalidFileNameChars) //(Char[] anyOf)
		return int32
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleProfileHandler
	Engine.Console.ConsoleAlias TryCreateAlias(System.String alias, System.String command)
		Engine.Console.ConsoleProfile _ActiveProfile = this._ActiveProfile

		if (_ActiveProfile != 0)

		    Engine.Console.ConsoleAlias consoleAlias = _ActiveProfile.TryCreateAlias(alias, command) //(String alias, String command)
		    return consoleAlias
		endif
        
		ulong local6 = 0
		return local6



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleProfileHandler
	System.Void TryRemoveAlias(System.String alias)
		Engine.Console.ConsoleProfile _ActiveProfile = this._ActiveProfile

		if (_ActiveProfile != 0)

		    _ActiveProfile.TryRemoveAlias(alias) //(String aliasString)
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleProfileHandler
	System.Void PrintProfileInfo()
		Engine.Console.ConsoleProfile _ActiveProfile = this._ActiveProfile

		if (_ActiveProfile != 0)

		    _ActiveProfile.PrintProfileInfo()
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleProfileHandler
	System.Void SetProfileToExtend(System.String otherProfileName)
		Engine.Console.ConsoleProfile _ActiveProfile = this._ActiveProfile

		if (_ActiveProfile != 0)

		    _ActiveProfile.SetProfileToExtend(otherProfileName) //(String otherProfileName)
		    Engine.Console.ConsoleProfile _ActiveProfile2 = this._ActiveProfile
		    Engine.Console.ConsoleProfile _ProfileToExtend = _ActiveProfile2._ProfileToExtend

		    if (_ProfileToExtend != 0)

		        _ProfileToExtend.PrintProfileInfo()
		        System.String[] local7 = new System.String[5]

		        if ("Successfully extended " != 0)

		            if ("Successfully extended " == 0)
                        goto INSN_1840AEF42
                    endif
		        endif
                
		        local7[0] = "Successfully extended "
		        Engine.Console.ConsoleProfile _ActiveProfile3 = this._ActiveProfile
		        System.String _ProfileName = _ActiveProfile3._ProfileName

		        if (_ProfileName == 0)
                    goto INSN_1840AEE02
                endif

		        if ("Successfully extended " == 0)
                    goto INSN_1840AEF62
                endif

		        INSN_1840AEE02:
		        local7[1] = _ProfileName

		        if (" with " == 0)
                    goto INSN_1840AEE46
                endif

		        if (" with " == 0)
                    goto INSN_1840AEF82
                endif

		        INSN_1840AEE46:
		        local7[2] = " with "
		        Engine.Console.ConsoleProfile _ActiveProfile4 = this._ActiveProfile
		        Engine.Console.ConsoleProfile _ProfileToExtend2 = _ActiveProfile4._ProfileToExtend
		        System.String _ProfileName2 = _ProfileToExtend2._ProfileName

		        if (_ProfileName2 == 0)
                    goto INSN_1840AEE9A
                endif

		        if (" with " == 0)
                    goto INSN_1840AEFA2
                endif

		        INSN_1840AEE9A:
		        local7[3] = _ProfileName2

		        if ("." == 0)
                    goto INSN_1840AEEDE
                endif

		        if ("." == 0)
                    goto INSN_1840AEFC2
                endif

		        INSN_1840AEEDE:
		        local7[4] = "."

		        System.String string = System.String.Concat(local7) //(String[] values)

		        Engine.Console.StunConsole.Write(string) //(String message)
		    endif
            
		endif
        
		return
		throw new System.NullReferenceException()

		INSN_1840AEF42:

		INSN_1840AEF62:

		INSN_1840AEF82:

		INSN_1840AEFA2:

		INSN_1840AEFC2:



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleProfileHandler
	System.Boolean TryGetKeybinding(System.String keybindString, System.Boolean includeParentKeybinds, Engine.Console.GameEngineImplementation.IKeybinding& keybinding)
		Engine.Console.ConsoleProfile _ActiveProfile = this._ActiveProfile

		if (_ActiveProfile != 0)

		    System.Boolean boolean = _ActiveProfile.TryGetKeybinding(keybindString, includeParentKeybinds, keybinding) //(String keybindingString, Boolean includeParentKeybinds, IKeybinding& keybinding)
		else
		    ulong local8 = 0
		endif
        
		return local8



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleProfileHandler
	Engine.Console.GameEngineImplementation.IKeybinding TryCreateKeybinding(System.String keybindingString, System.String scriptToRun, System.Boolean temporary, System.Boolean overrideExisting)
		Engine.Console.ConsoleProfile _ActiveProfile = this._ActiveProfile

		if (_ActiveProfile != 0)

		    Engine.Console.GameEngineImplementation.IKeybinding iKeybinding = _ActiveProfile.TryCreateKeybinding()
		    return iKeybinding
		endif
        
		ulong local9 = 0
		return local9



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleProfileHandler
	System.Void ClearTemporaryKeybindings()
		Engine.Console.ConsoleProfile _ActiveProfile = this._ActiveProfile

		if (_ActiveProfile != 0)

		    _ActiveProfile.ClearTemporaryKeybindings()
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleProfileHandler
	System.Void TryRemoveKeybinding(System.String keybindingString)
		Engine.Console.ConsoleProfile _ActiveProfile = this._ActiveProfile

		if (_ActiveProfile != 0)

		    System.Boolean boolean = _ActiveProfile.TryUnregisterKeybinding()

		    if (boolean != False)
                goto INSN_1840AF491
            endif

		    System.String string = System.String.Concat("The keybinding ", keybindingString, " could not be found. Please verify and try again.") //(String str0, String str1, String str2)

		    Engine.Console.StunConsole.Write(string) //(String message)
		endif
        
		return

		INSN_1840AF491:

		.UpdateKeybindingList()

		.Save()

		System.String string2 = System.String.Concat()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleProfileHandler
	System.String get_ProfileName()
		Engine.Console.ConsoleProfile _ActiveProfile = this._ActiveProfile

		if (_ActiveProfile != 0)
		    System.String _ProfileName = _ActiveProfile._ProfileName
		    return _ProfileName
		endif
        
		return "<PROFILES DISABLED>"



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleProfileHandler
	System.Collections.Generic.IEnumerable`1<System.String> GetProfileNameSuggestions()
		Engine.Console.PublicInterface.ConsoleProfileHandler/<GetProfileNameSuggestions>d__34 enumeratorInstance = new Engine.Console.PublicInterface.ConsoleProfileHandler/<GetProfileNameSuggestions>d__34()
		System.Int32 -2 = 4294967294

		enumeratorInstance..ctor(-2) //(Int32 <>1__state)
		return enumeratorInstance



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleProfileHandler
	System.Void .ctor()
		this._DefaultProfileName = "Default"
		System.Collections.Generic.List`1<Engine.Console.ConsoleCommand> list = new System.Collections.Generic.List`1<Engine.Console.ConsoleCommand>()

		list..ctor()
		this._AliasCommands = list

		base..ctor()
		return


