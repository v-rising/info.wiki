Type: RunAliasCommand


	Generated Pseudocode:

	Declaring Type: Engine.Console.Commands.RunAliasCommand
	System.Void .ctor(Engine.Console.ConsoleAlias alias)
		ulong local2 = 0
		System.String alias = alias.Alias
		System.Int32 1 = 1

		base..ctor(alias, 1) //(String command, Int32 argumentCount)
		this._Alias = alias

		base.SetArgumentInfo()
		Engine.Console.ConsoleAlias _Alias = this._Alias
		System.String[] commands = _Alias.Commands

		if (commands.Length != 1)
		    System.String fullCommandString = _Alias.FullCommandString

		    System.String string = System.String.Concat("This Alias is bound to multiple commands:
            ", fullCommandString) //(String str0, String str1)
		    this.<Description>k__BackingField = string
		    return
		endif
        
		Engine.Console.ConsoleAlias _Alias2 = this._Alias
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField
		System.String[] commands2 = _Alias2.Commands
		System.String local16 = commands2[0]

		System.Boolean boolean = Commands.TryFindCommand(local16, local2, local2) //(String text, String& remainingArgumentString, ConsoleCommand& command)

		if (boolean != False)
            goto INSN_183DE75BC
        endif
		this.<Description>k__BackingField = "This is an alias for an unknown command."

		base.SetArgumentInfo()
		return

		INSN_183DE75BC:
		  = local2.
		this.<Description>k__BackingField = local2
		  = local2.

		base.ArgumentCount = local2

		while (local2 < )
		      = local2.

		    Engine.Console.ConsoleCommand/Argument item = local2.Item
		      = local2.

		    Engine.Console.ConsoleCommand/Argument item2 = local2.Item

		    base.SetArgumentInfo()
		    local2 += 1

		    if (local2 == 0)
		    endwhile
            
		    goto INSN_183DE74A4
            
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Commands.RunAliasCommand
	Engine.Console.ISuggestionCollection GetArgumentSuggestions(System.String fullArgumentString, System.String& customDefaultDescription, Engine.Console.ConsoleCommand/Argument& activeArgument, System.Int32& argumentSuggestionOffset)
		Engine.Console.ConsoleAlias _Alias = this._Alias
		ulong local6 = 0
		System.String[] commands = _Alias.Commands

		if (commands.Length != 1)

		    Engine.Console.ISuggestionCollection argumentSuggestions = base.GetArgumentSuggestions()
		    Engine.Console.ConsoleAlias _Alias2 = this._Alias
		    System.String fullCommandString = _Alias2.FullCommandString

		    System.String string = System.String.Concat("This Alias is bound to multiple commands:
            ", fullCommandString) //(String str0, String str1)
		    customDefaultDescription. = string
		else
		    System.String local14 = commands[0]
		    Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField

		    System.Boolean boolean = Commands.TryFindCommand(local14, local6, local6) //(String text, String& remainingArgumentString, ConsoleCommand& command)

		    if (boolean != False)

		        if (local6 != 0)
		            //UNKNOWN CLASS OFFSET READ HERE
		            ulong local18 = 0

		            if (local6 != 0)
                        goto INSN_183DE731D
                    endif
		        endif
                

		        [instruction error - managed method being called is null]

		        if (boolean != False)
                    goto INSN_183DE72EF
                endif

		        System.String string2 = System.String.Concat(local6, " ", fullArgumentString) //(String str0, String str1, String str2)

		        INSN_183DE72EF:
		    else

		        Engine.Console.ISuggestionCollection argumentSuggestions2 = base.GetArgumentSuggestions()
		    endif
            
		endif
        
		return argumentSuggestions2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Commands.RunAliasCommand
	System.Void ExecuteCommand(System.String fullCommand, System.String argumentString)
		Engine.Console.ConsoleAlias _Alias = this._Alias
		System.String[] commands = _Alias.Commands

		if (commands.Length != 1)
		    ulong local5 = 0
		    System.Int32 length = commands.Length

		    if (local5 >= length)
                goto INSN_183DE704B
            endif
		    System.String string = commands[local5]

		    local5.TryCommand(string, True) //(String text, Boolean showInConsole)
		    local5 += 1
		endif
        
		Engine.Console.ConsoleAlias _Alias2 = this._Alias
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField
		System.String[] commands2 = _Alias2.Commands
		System.String local14 = commands2[0]

		System.String string2 = System.String.Concat(local14, " ", argumentString) //(String str0, String str1, String str2)

		Commands.TryCommand(string2, True) //(String text, Boolean showInConsole)

		INSN_183DE704B:
		return
		throw new System.NullReferenceException()


