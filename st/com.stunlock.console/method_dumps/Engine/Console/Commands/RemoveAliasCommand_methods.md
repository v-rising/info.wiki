Type: RemoveAliasCommand


	Generated Pseudocode:

	Declaring Type: Engine.Console.Commands.RemoveAliasCommand
	System.Void .ctor()
		System.Int32 1 = 1

		base..ctor("Console.RemoveAlias", 1) //(String command, Int32 argumentCount)
		ulong local2 = 0

		base.SetArgumentInfo()
		this.<Description>k__BackingField = "Removes target alias. Aliases can only be removed from their owner profile."



	Generated Pseudocode:

	Declaring Type: Engine.Console.Commands.RemoveAliasCommand
	System.Void UpdateRemovableAliases(Engine.Console.ConsoleProfile activeProfile)
		ulong local3 = 0
		ulong local5 = 0

		base.ClearSuggestions(local5) //(Int32 argumentIndex)
		System.Collections.Generic.List`1<Engine.Console.ConsoleAlias> _LocalAliases = activeProfile._LocalAliases

		if ("This is an alias for:
        " == 0)
            goto INSN_183DE6D8F
        endif

		if (local3 < "This is an alias for:
        ")
		    local3 += local3

		    if ( == IEnumerator`1)
                goto INSN_183DE6D78
            endif
		    local3 += 1
		endif
        
		  = local3.
		  = local3.
		ulong local11 = 0
		  = local3.

		System.String string = System.String.Concat()
		ulong local13 = 0

		base.AddSuggestion(local13, local11, string) //(Int32 argumentIndex, String argumentSuggestion, String customArgumentDescription)
		endwhile
    
		goto INSN_183DE6DD5
    
		local13 += local13
		string += 

		INSN_183DE6D8F:

		if (local8 == 0)
        goto INSN_183DE6DBC
    endif

		INSN_183DE6DBC:

		if (local14 != 0)
        goto INSN_183DE6DDB
    endif
		return
		throw new System.NullReferenceException()

		INSN_183DE6DD5:
		throw new System.NullReferenceException()

		INSN_183DE6DDB:



	Generated Pseudocode:

	Declaring Type: Engine.Console.Commands.RemoveAliasCommand
	System.Void ExecuteCommand(System.String fullCommand, System.String argumentString)
		Engine.Console.PublicInterface.ConsoleProfileHandler ProfileData = Engine.Console.StunConsole.<ProfileData>k__BackingField

		ProfileData.TryRemoveAlias(argumentString) //(String alias)
		return
		throw new System.NullReferenceException()


