Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_ApplyBuffUnderThreeHealthThreshholdsDataCarrier/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.Script_ApplyBuffUnderThreeHealthThreshholdsDataCarrier_DataServer component = .GetComponent<ProjectM.Gameplay.Scripting.Script_ApplyBuffUnderThreeHealthThreshholdsDataCarrier_DataServer>()
		ProjectM.Scripting.ServerScriptMapper/StatChangeCallbackDelegate statChangeCallbackDelegate = new ProjectM.Scripting.ServerScriptMapper/StatChangeCallbackDelegate()
		ulong local6 = 0

		statChangeCallbackDelegate..ctor(local6, {'StatChange' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		ProjectM.Scripting.ListenerId listenerId = game.AddStatChangeListener()

		ProjectM.EntityCreator component2 = game.GetComponent<ProjectM.Gameplay.Scripting.Script_ApplyBuffUnderThreeHealthThreshholdsDataCarrier_DataServer>()

		if (component2 != 0)

		    ProjectM.EntityCreator component3 = game.GetComponent<ProjectM.EntityCreator>()
		      = component3.

		    ProjectM.EntityCreator component4 = game.GetComponent<ProjectM.EntityCreator>()

		    if (component4 != 0)

		        ProjectM.EntityCreator component5 = game.GetComponent<ProjectM.EntityCreator>()
		          = component5.

		        game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_ApplyBuffUnderThreeHealthThreshholdsDataCarrier_DataServer>()

		        if (component5 != 0)
		        endif
                

		        game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_ApplyBuffUnderThreeHealthThreshholdsDataCarrier_DataServer>()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_ApplyBuffUnderThreeHealthThreshholdsDataCarrier/Server
	static System.Void StatChange(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.StatChangeEvent& statChangeEvent)
		ulong local3 = 0

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_ApplyBuffUnderThreeHealthThreshholdsDataCarrier_DataServer>()

		if (local3 != 0)

		    game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_ApplyBuffUnderThreeHealthThreshholdsDataCarrier_DataServer>()

		    if (local3 != 0)

		        if (statChangeEvent.StatType == 0)

		            [instruction error - managed method being called is null]
		            System.Single change = statChangeEvent.Change
		            ulong local6 = 0

		            if (change > local6)

		                if ( != 0)
		                endif
                        

		                game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_ApplyBuffUnderThreeHealthThreshholdsDataCarrier_DataServer>()
		            endif
                    
		            return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_ApplyBuffUnderThreeHealthThreshholdsDataCarrier/Server
	System.Void .ctor()

		base..ctor()
		return


