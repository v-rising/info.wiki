Type: ConsoleProfileSetProfileCommand


	Generated Pseudocode:

	Declaring Type: Engine.Console.Commands.ConsoleProfileSetProfileCommand
	System.Void .ctor()
		ulong local1 = 0
		System.Int32 1 = 1

		base..ctor("Console.SetProfile", "", 1) //(String command, String description, Int32 argumentCount)

		base.SetArgumentInfo()
		this.<Description>k__BackingField = "Switch to another console profile (which contains keybindings and aliases)."
		System.Action`1<Engine.Console.ArgumentSuggestionCollection> action = new System.Action`1<Engine.Console.ArgumentSuggestionCollection>()

		action..ctor(this, {'GetProfileNameSuggestions' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Collections.Generic.Dictionary`2<System.Int32,Engine.Console.ConsoleCommand/Argument> arguments = this.Arguments
		ulong local7 = 0

		System.Boolean boolean = arguments.TryGetValue(local7, local1) //(TKey key, TValue& value)

		if (boolean != False)

		    local1.SetSuggestionHandling_Dynamic(action) //(Action`1 getMethod)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Commands.ConsoleProfileSetProfileCommand
	System.Void ExecuteCommand(System.String fullCommand, System.String argumentString)

		if (constant1 == 0)
		endif
        
		Engine.Console.PublicInterface.ConsoleProfileHandler ProfileData = Engine.Console.StunConsole.<ProfileData>k__BackingField

		System.Boolean boolean = ProfileData.TryChangeProfile(argumentString) //(String profileName)

		if (boolean != False)
            goto INSN_182872C5D
        endif

		Engine.Console.StunConsole.Write("^rERROR>^0 Failed to change Console Profile.") //(String message)
		return

		INSN_182872C5D:
		Engine.Console.PublicInterface.ConsoleProfileHandler ProfileData2 = Engine.Console.StunConsole.<ProfileData>k__BackingField
		Engine.Console.ConsoleProfile _ActiveProfile = ProfileData2._ActiveProfile

		if (_ActiveProfile == 0)
            goto INSN_182872CE9
        endif

		_ActiveProfile.PrintProfileInfo()

		INSN_182872CE9:

		Engine.Console.StunConsole.Write("Successfully changed Console Profile.") //(String message)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Commands.ConsoleProfileSetProfileCommand
	System.Void GetProfileNameSuggestions(Engine.Console.ArgumentSuggestionCollection suggestions)
		. = 18446744073709551614
		ulong local2 = 0
		Engine.Console.PublicInterface.ConsoleProfileHandler/<GetProfileNameSuggestions>d__34 enumeratorInstance = new Engine.Console.PublicInterface.ConsoleProfileHandler/<GetProfileNameSuggestions>d__34()
		System.Int32 -2 = 4294967294

		enumeratorInstance..ctor(-2) //(Int32 <>1__state)

		if (enumeratorInstance == 0)
            goto INSN_182872FCE
        endif

		if (local2 < local7)
		    local2 += local2

		    if (local2 == local7)
                goto INSN_182872FB4
            endif
		    local2 += 1
		endif
        
		  = enumeratorInstance.
		Engine.Console.SuggestionCollection _Collection = suggestions._Collection
		Engine.Console.ConsoleCommand BoundCommand = suggestions.<BoundCommand>k__BackingField

		System.String string = enumeratorInstance.ToLowerInvariant()

		_Collection.AddSuggestion()
		endwhile
    
		goto INSN_18287302C
    
		string += string
		string += constant32

		INSN_182872FCE:

		if (enumeratorInstance == 0)
        goto INSN_182872FFE
    endif

		INSN_182872FFE:

		if (local16 != 0)
        goto INSN_182873032
    endif
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_18287302C:
		throw new System.NullReferenceException()

		INSN_182873032:


