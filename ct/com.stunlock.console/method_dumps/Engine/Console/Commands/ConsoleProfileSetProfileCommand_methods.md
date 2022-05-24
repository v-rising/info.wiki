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

		if (constant12 == 0)
		endif
        
		Engine.Console.PublicInterface.ConsoleProfileHandler ProfileData = Engine.Console.StunConsole.<ProfileData>k__BackingField

		System.Boolean boolean = ProfileData.TryChangeProfile(argumentString) //(String profileName)

		if (boolean != False)
            goto INSN_1840AFD1D
        endif

		Engine.Console.StunConsole.Write("^rERROR>^0 Failed to change Console Profile.") //(String message)
		return

		INSN_1840AFD1D:

		if (constant36 != 0)
            goto INSN_1840AFD68
        endif

		INSN_1840AFD68:
		Engine.Console.PublicInterface.ConsoleProfileHandler ProfileData2 = Engine.Console.StunConsole.<ProfileData>k__BackingField
		Engine.Console.ConsoleProfile _ActiveProfile = ProfileData2._ActiveProfile

		if (_ActiveProfile == 0)
            goto INSN_1840AFDA9
        endif

		_ActiveProfile.PrintProfileInfo()

		INSN_1840AFDA9:

		Engine.Console.StunConsole.Write("Successfully changed Console Profile.") //(String message)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Commands.ConsoleProfileSetProfileCommand
	System.Void GetProfileNameSuggestions(Engine.Console.ArgumentSuggestionCollection suggestions)
		. = 18446744073709551614
		ulong local2 = 0

		if (constant13 == local2)
		endif
        
		Engine.Console.PublicInterface.ConsoleProfileHandler/<GetProfileNameSuggestions>d__34 enumeratorInstance = new Engine.Console.PublicInterface.ConsoleProfileHandler/<GetProfileNameSuggestions>d__34()
		System.Int32 -2 = 4294967294

		enumeratorInstance..ctor(-2) //(Int32 <>1__state)

		if (enumeratorInstance == 0)
            goto INSN_1840B008E
        endif

		if (local2 < local7)
		    local2 += local2

		    if (local2 == local7)
                goto INSN_1840B0074
            endif
		    local2 += 1
		endif
        
		  = enumeratorInstance.
		Engine.Console.SuggestionCollection _Collection = suggestions._Collection
		Engine.Console.ConsoleCommand BoundCommand = suggestions.<BoundCommand>k__BackingField

		System.String string = enumeratorInstance.ToLowerInvariant()

		_Collection.AddSuggestion()
		endwhile
    
		goto INSN_1840B00EC
    
		string += string
		string += constant32

		INSN_1840B008E:

		if (enumeratorInstance == 0)
        goto INSN_1840B00BE
    endif

		INSN_1840B00BE:

		if (local16 != 0)
        goto INSN_1840B00F2
    endif
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1840B00EC:
		throw new System.NullReferenceException()

		INSN_1840B00F2:


