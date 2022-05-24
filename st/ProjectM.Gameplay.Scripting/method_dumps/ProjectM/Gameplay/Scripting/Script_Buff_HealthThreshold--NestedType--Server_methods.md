Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_HealthThreshold/Server
	static System.Void Update(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Buff_HealthThreshold_DataServer>()

		if (local2 != 0)

		    game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Buff_HealthThreshold_DataServer>()

		    if (local2 != 0)

		        [instruction error - managed method being called is null]
		        ulong local4 = 0

		        System.Boolean boolean = game.TryInstantiateBuffEntityImmediate()

		        if (boolean != False)

		            if (boolean == False)

		                System.Boolean boolean2 = game.TryInstantiateBuffEntityImmediate()

		                if (boolean2 == False)
                            goto INSN_18190C89C
                        endif
		            endif
                    

		            if (boolean != False)
                        goto INSN_18190C878
                    endif

		            System.Boolean boolean3 = game.TryInstantiateBuffEntityImmediate()

		            if (boolean3 == False)
                        goto INSN_18190C89C
                    endif

		            INSN_18190C878:

		            game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Buff_HealthThreshold_DataServer>()
		        endif
                
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_HealthThreshold/Server
	System.Void .ctor()

		base..ctor()
		return


