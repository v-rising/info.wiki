Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_MultiShot_Cast/Server
	static System.Void MultiShotSpawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.AbilityCastEndedData& data)
		ulong local3 = 0
		ulong local4 = 0

		if (data.WasInterrupted == local3)

		    game.SetComponentImmediate<Unity.Transforms.Rotation>()

		    if (local3 != 0)

		        game.SetComponentImmediate<Unity.Transforms.Rotation>()

		        if (local3 != 0)

		            game.SetComponentImmediate<Unity.Transforms.Rotation>()

		            if (local3 != 0)

		                System.Boolean boolean = game.TryGetAimDirectionProjectile()

		                if (boolean == False)
		                endif
                        

		                game.SetComponentImmediate<Unity.Transforms.Rotation>()

		                if (boolean == False)
                            goto INSN_1819014EB
                        endif

		                Unity.Mathematics.quaternion quaternion = Unity.Mathematics.quaternion.LookRotation()

		                Unity.Mathematics.quaternion quaternion2 = Unity.Mathematics.quaternion.AxisAngle()
		                System.Single local16 = local3 * 0.5

		                Unity.Mathematics.quaternion quaternion3 = Unity.Mathematics.quaternion.AxisAngle()

		                Unity.Mathematics.quaternion quaternion4 = Unity.Mathematics.math.mul()

		                if (local3 <= 0)
                            goto INSN_1819014DA
                        endif

		                Unity.Entities.Entity entity = game.InstantiateEntityImmediate()

		                game.SetComponentImmediate<Unity.Transforms.Rotation>(entity, local3) //(Entity entity, T component)

		                if (entity == 0)
                            goto INSN_1819014A0
                        endif

		                game.SetComponentImmediate<Unity.Transforms.Rotation>(entity, local3) //(Entity entity, T component)

		                [instruction error - managed method being called is null]
		                ulong local31 = 0
		                  = entity.

		                [instruction error - managed method being called is null]
		                  = entity.

		                game.AddComponentData<ProjectM.AbilityOwner>(entity, local31) //(Entity entity, T componentData)

		                INSN_1819014A0:

		                Unity.Mathematics.quaternion quaternion5 = Unity.Mathematics.math.mul()
		                local4 += 1

		                INSN_1819014DA:

		                INSN_1819014EB:
		            endif
                    
		            return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_MultiShot_Cast/Server
	System.Void .ctor()

		base..ctor()
		return


