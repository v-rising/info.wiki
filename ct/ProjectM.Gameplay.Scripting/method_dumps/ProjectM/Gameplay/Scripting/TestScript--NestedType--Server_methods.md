Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.TestScript/Server
	static System.Void OnTick(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.GameplayEvent& gameplayEvent)
		ulong local3 = 0
		ulong local4 = 0
		ulong local5 = 0

		Unity.Mathematics.Random random = ProjectM.RandomHelper.Create()
		System.UInt32 local7 = random.state

		game.SetComponentImmediate<Unity.Transforms.Rotation>()

		if (random != 0)

		    game.SetComponentImmediate<Unity.Transforms.Rotation>()

		    if (random != 0)

		        game.SetComponentImmediate<Unity.Transforms.Rotation>()

		        if (random != 0)

		            game.SetComponentImmediate<Unity.Transforms.Rotation>()

		            if (random != 0)

		                System.Boolean boolean = game.TryGetAimDirectionPlane()

		                if (boolean == False)
		                endif
                        

		                Unity.Mathematics.quaternion quaternion = Unity.Mathematics.quaternion.LookRotation()

		                Unity.Mathematics.quaternion quaternion2 = Unity.Mathematics.quaternion.AxisAngle()
		                System.Single local21 = local3 * 0.5

		                Unity.Mathematics.quaternion quaternion3 = Unity.Mathematics.quaternion.AxisAngle()

		                Unity.Mathematics.quaternion quaternion4 = Unity.Mathematics.math.mul()

		                if (local3 <= 0)
                            goto INSN_183789251
                        endif

		                Unity.Entities.Entity entity = game.InstantiateEntityImmediate()

		                game.SetComponentImmediate<Unity.Transforms.Rotation>(entity, local3) //(Entity entity, T component)

		                if (entity == 0)
                            goto INSN_183789222
                        endif

		                game.SetComponentImmediate<Unity.Transforms.Rotation>()

		                INSN_183789222:

		                Unity.Mathematics.quaternion quaternion5 = Unity.Mathematics.math.mul()
		                local4 += 1

		                INSN_183789251:
		            endif
                    
		            return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.TestScript/Server
	System.Void .ctor()

		base..ctor()
		return


