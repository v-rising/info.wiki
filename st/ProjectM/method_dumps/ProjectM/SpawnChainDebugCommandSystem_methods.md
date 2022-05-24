Type: SpawnChainDebugCommandSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainDebugCommandSystem
	System.Void OnCreateConsoleCommands()
		System.Action`1<System.Boolean> action = new System.Action`1<System.Boolean>()

		action..ctor(this, {'SpawnChainDebug' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand = base.RegisterCommand("spawnchaindebug", "Enable/disable spawn chain debugging.", action) //(String command, String commandDescription, Delegate commandDelegate)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainDebugCommandSystem
	System.Boolean Allowed()
		return True



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainDebugCommandSystem
	System.Void SpawnChainDebug(System.Boolean enable)

		System.Boolean boolean = base.HasSingleton<ProjectM.SpawnChainDebugEnabled>()

		if (enable == False)

		    if (boolean != False)

		        Unity.Entities.EntityManager entityManager = base.EntityManager

		        Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		        .DestroyEntity(singletonEntity) //(Entity entity)
		    endif
            
		    return
		endif
        

		if (boolean == False)
		    Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField

		    Commands.TryCommand("stundebug 1", True) //(String text, Boolean showInConsole)

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager
		    Unity.Entities.ComponentType[] local13 = new Unity.Entities.ComponentType[1]

		    Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.SpawnChainDebugEnabled>()
		    local13[0] = componentType

		    Unity.Entities.Entity entity = .CreateEntity(local13) //(ComponentType[] types)
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainDebugCommandSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainDebugCommandSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.ComponentType[] local2 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.SpawnChainDebugEnabled>()
		local2[0] = componentType

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_SpawnChainDebugEnabled_32 = constant12
		return
		throw new System.NullReferenceException()


