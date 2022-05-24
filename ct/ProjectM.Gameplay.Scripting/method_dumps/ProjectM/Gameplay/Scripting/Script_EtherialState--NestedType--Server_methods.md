Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_EtherialState/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.EtherialState_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.EtherialState_DataShared>()
		System.Boolean vulnerable = component.Vulnerable

		System.Boolean boolean = game.TryInstantiateBuffEntityImmediate()

		if (boolean != False)

		    game.SetComponentImmediate<ProjectM.Gameplay.Scripting.EtherialState_DataShared>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_EtherialState/Server
	static System.Void Update(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local3 = 0

		ProjectM.Gameplay.Scripting.EtherialState_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.EtherialState_DataShared>()
		System.Boolean vulnerable = component.Vulnerable

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.EtherialState_DataShared>()

		if (component != 0)
		    ulong local6 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (component != 0)
                goto INSN_1834571E1
            endif

		    System.Boolean isCasting = .IsCasting()

		    if (isCasting == False)
		    else

		        if (vulnerable != False)
                    goto INSN_1834571E1
                endif
		        ProjectM.Scripting.ServerScriptMapper/ScheduledFunctionDelegate scheduledFunctionDelegate = new ProjectM.Scripting.ServerScriptMapper/ScheduledFunctionDelegate()
		        ulong local13 = 0

		        scheduledFunctionDelegate..ctor(local13, {'TurnOffVulnerability' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		        game.ScheduleFunction()
		        ulong local14 = 0

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (scheduledFunctionDelegate != 0)

		            game.Destroy()
		        endif
                

		        System.Boolean boolean = game.TryInstantiateBuffEntityImmediate()

		        if (boolean == False)
                    goto INSN_1834571E1
                endif
		    endif
            
		endif
        

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.EtherialState_DataShared>()

		INSN_1834571E1:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_EtherialState/Server
	static System.Void TurnOffVulnerability(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.EtherialState_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.EtherialState_DataShared>()
		ulong local4 = 0
		System.Boolean vulnerable = component.Vulnerable

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (vulnerable != False)

		    game.Destroy()
		endif
        

		System.Boolean boolean = game.TryInstantiateBuffEntityImmediate()

		if (boolean == False)
            goto INSN_183453EAA
        endif

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.EtherialState_DataShared>()

		INSN_183453EAA:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_EtherialState/Server
	System.Void .ctor()

		base..ctor()
		return


