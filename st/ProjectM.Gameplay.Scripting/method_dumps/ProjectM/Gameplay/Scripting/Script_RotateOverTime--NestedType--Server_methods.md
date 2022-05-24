Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_RotateOverTime/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.RotateOverTimeData>()

		if (local2 != 0)

		    if (local2 == 2)
		        Unity.Mathematics.Random random = game.Random
		        System.UInt32 local4 = random.state
		        game.Random = local4

		        game.SetComponentImmediate<ProjectM.Gameplay.Scripting.RotateOverTimeData>()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_RotateOverTime/Server
	static System.Void Update(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0
		ulong local3 = 0

		game.SetComponentImmediate<Unity.Transforms.Rotation>()

		if (local2 != 0)

		    game.SetComponentImmediate<Unity.Transforms.Rotation>()

		    if (local2 != 0)

		        game.SetComponentImmediate<Unity.Transforms.Rotation>()

		        if (local2 != 0)
		            Unity.Mathematics.quaternion identity = Unity.Mathematics.quaternion.identity

		            game.SetComponentImmediate<Unity.Transforms.Rotation>()

		            if (constant27 != 0)

		                game.SetComponentImmediate<Unity.Transforms.Rotation>()

		                if (constant27 != 0)

		                    game.SetComponentImmediate<Unity.Transforms.Rotation>()

		                    if (constant27 != 0)
		                        ProjectM.CurveCollection curveCollection = game.CurveCollection

		                        ProjectM.Gameplay.Scripting.Script_RotateOverTime/Shared.UpdateRotation()

		                        game.SetComponentImmediate<Unity.Transforms.Rotation>()
		                    endif
                            

		                    game.SetComponentImmediate<Unity.Transforms.Rotation>()

		                    if (constant27 == 0)
                                goto INSN_181CED245
                            endif
		                    ProjectM.CurveCollection curveCollection2 = game.CurveCollection

		                    ProjectM.Gameplay.Scripting.Script_RotateOverTime/Shared.UpdateRotation()

		                    game.SetComponentImmediate<Unity.Transforms.Rotation>()

		                    INSN_181CED245:

		                    game.SetComponentImmediate<Unity.Transforms.Rotation>()

		                    if (constant27 == 0)
                                goto INSN_181CED310
                            endif

		                    game.SetComponentImmediate<Unity.Transforms.Rotation>()

		                    if (constant27 == 0)
                                goto INSN_181CED2DA
                            endif
		                    ProjectM.CurveCollection curveCollection3 = game.CurveCollection

		                    ProjectM.Gameplay.Scripting.Script_RotateOverTime/Shared.UpdateRotation()

		                    game.SetComponentImmediate<Unity.Transforms.Rotation>()

		                    INSN_181CED2DA:

		                    game.SetComponentImmediate<ProjectM.Gameplay.Scripting.RotateOverTimeData>()
		                endif
                        
		                return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_RotateOverTime/Server
	System.Void .ctor()

		base..ctor()
		return


