Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_ApplyBuffUnderThreeHealthThreshholds/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0

		ProjectM.Gameplay.Scripting.Script_ApplyBuffUnderThreeHealthThreshholds_DataServer component = .GetComponent<ProjectM.Gameplay.Scripting.Script_ApplyBuffUnderThreeHealthThreshholds_DataServer>()
		ProjectM.Scripting.ServerScriptMapper/StatChangeCallbackDelegate statChangeCallbackDelegate = new ProjectM.Scripting.ServerScriptMapper/StatChangeCallbackDelegate()
		ulong local7 = 0

		statChangeCallbackDelegate..ctor(local7, {'StatChange' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		ProjectM.Scripting.ListenerId listenerId = game.AddStatChangeListener()

		ProjectM.EntityCreator component2 = .GetComponent<ProjectM.EntityCreator>()
		  = component2.

		ProjectM.EntityOwner component3 = game.GetComponent<ProjectM.EntityOwner>()

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_ApplyBuffUnderThreeHealthThreshholds_DataServer>()

		if (component3 != 0)
		endif
        

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_ApplyBuffUnderThreeHealthThreshholds_DataServer>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_ApplyBuffUnderThreeHealthThreshholds/Server
	static System.Void StatChange(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.StatChangeEvent& statChangeEvent)
		ulong local3 = 0

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_ApplyBuffUnderThreeHealthThreshholds_DataServer>()

		if (local3 != 0)

		    game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_ApplyBuffUnderThreeHealthThreshholds_DataServer>()

		    if (local3 != 0)

		        if (statChangeEvent.StatType == 0)

		            [instruction error - managed method being called is null]
		            System.Single change = statChangeEvent.Change
		            ulong local6 = 0

		            if (local6 > change)
		                ulong local7 = 0

		                System.Boolean boolean = game.TryInstantiateBuffEntityImmediate()

		                if (boolean == False)
                            goto INSN_180D4AE1F
                        endif

		                if (boolean == False)

		                    System.Boolean boolean2 = game.TryInstantiateBuffEntityImmediate()

		                    if (boolean2 == False)
                                goto INSN_180D4AE1F
                            endif
		                endif
                        

		                if (boolean != False)
                            goto INSN_180D4ADD2
                        endif

		                System.Boolean boolean3 = game.TryInstantiateBuffEntityImmediate()

		                if (boolean3 == False)
                            goto INSN_180D4AE1F
                        endif
		            endif
                    

		            if (change <= local6)
                        goto INSN_180D4ADF1
                    endif

		            INSN_180D4ADF1:

		            game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_ApplyBuffUnderThreeHealthThreshholds_DataServer>()

		            INSN_180D4AE1F:
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_ApplyBuffUnderThreeHealthThreshholds/Server
	System.Void .ctor()

		base..ctor()
		return


