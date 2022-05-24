Type: ConsoleCommandSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.ConsoleCommandSystem
	System.Void AddCommand(Engine.Console.ConsoleCommand command)
		System.Collections.Generic.List`1<Engine.Console.ConsoleCommand> _ConsoleCommands = this._ConsoleCommands

		_ConsoleCommands.Add(command) //(T item)

		if (this._WasAllowed != False)
		    Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField

		    Engine.Console.ConsoleCommand consoleCommand = Commands.RegisterCommand<Engine.Console.ConsoleCommand>(command) //(ConsoleCommandType command)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ConsoleCommandSystem
	Engine.Console.DefaultConsoleCommand RegisterCommand(System.String command, System.String commandDescription, System.Action commandDelegate)
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField

		Engine.Console.DefaultConsoleCommand command = Commands.GetCommand(command, commandDescription, commandDelegate) //(String command, String commandDescription, Action commandDelegate)

		this.AddCommand(command) //(ConsoleCommand command)
		return command
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ConsoleCommandSystem
	Engine.Console.DefaultConsoleCommand RegisterCommand(System.String command, System.String commandDescription, System.Delegate commandDelegate)
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField

		Engine.Console.DefaultConsoleCommand command = Commands.GetCommand(command, commandDescription, commandDelegate) //(String command, String commandDescription, Delegate commandDelegate)

		this.AddCommand(command) //(ConsoleCommand command)
		return command
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ConsoleCommandSystem
	ConsoleCommandType RegisterCommand(ConsoleCommandType command)

		this.AddCommand()
		return command
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ConsoleCommandSystem
	System.Void OnCreate()

		this.Initialize()

		System.Boolean boolean = this.Allowed()
		this._WasAllowed = boolean

		this.OnCreateConsoleCommands()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ConsoleCommandSystem
	System.Void OnDestroy()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0

		this.OnDestroyConsoleCommands()
		System.Collections.Generic.List`1<Engine.Console.ConsoleCommand> _ConsoleCommands = this._ConsoleCommands

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    boolean.RemoveCommand(local1) //(ConsoleCommand command)
		endif
        

		.Dispose()

		if (local9 != 0)
            goto INSN_1813C770B
        endif

		.Clear()
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1813C770B:



	Generated Pseudocode:

	Declaring Type: ProjectM.ConsoleCommandSystem
	System.Void OnDestroyConsoleCommands()



	Generated Pseudocode:

	Declaring Type: ProjectM.ConsoleCommandSystem
	System.Void OnUpdateConsoleCommands()



	Generated Pseudocode:

	Declaring Type: ProjectM.ConsoleCommandSystem
	System.Void Initialize()



	Generated Pseudocode:

	Declaring Type: ProjectM.ConsoleCommandSystem
	System.Void OnUpdate()
		ulong local2 = 0
		ulong local3 = 0

		System.Boolean boolean = this.Allowed()

		if (boolean != False)

		    this.OnUpdateConsoleCommands()
		endif
        

		if (boolean == this._WasAllowed)
            goto INSN_1813C79B4
        endif

		if (boolean == False)
            goto INSN_1813C78EF
        endif
		System.Collections.Generic.List`1<Engine.Console.ConsoleCommand> _ConsoleCommands = this._ConsoleCommands

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean2 = .MoveNext()

		if (boolean2 == False)
            goto INSN_1813C788C
        endif

		Engine.Console.ConsoleCommand consoleCommand = boolean2.RegisterCommand<Engine.Console.ConsoleCommand>(local2) //(ConsoleCommandType command)

		INSN_1813C788C:
		local3 += 1

		.Dispose()

		if (constant30 != 0)
            goto INSN_1813C79CF
        endif

		if (local3 == 0)
            goto INSN_1813C78EF
        endif
		System.Int32 -1 = 4294967295

		if ( == 146)
            goto INSN_1813C79B0
        endif

		INSN_1813C78EF:

		System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		System.Boolean boolean3 = .MoveNext()

		if (boolean3 == False)
            goto INSN_1813C7974
        endif

		boolean3.RemoveCommand(local2) //(ConsoleCommand command)

		INSN_1813C7974:

		.Dispose()

		if (constant51 != 0)
            goto INSN_1813C79E6
        endif

		INSN_1813C79B0:

		INSN_1813C79B4:
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1813C79CF:

		INSN_1813C79E6:



	Generated Pseudocode:

	Declaring Type: ProjectM.ConsoleCommandSystem
	System.Void .ctor()
		System.Collections.Generic.List`1<Engine.Console.ConsoleCommand> list = new System.Collections.Generic.List`1<Engine.Console.ConsoleCommand>()

		list..ctor()
		this._ConsoleCommands = list

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ConsoleCommandSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


