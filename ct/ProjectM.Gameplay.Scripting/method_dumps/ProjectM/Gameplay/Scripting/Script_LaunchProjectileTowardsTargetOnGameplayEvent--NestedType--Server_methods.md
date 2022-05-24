Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_LaunchProjectileTowardsTargetOnGameplayEvent/Server
	static System.Void SpawnProjectileTowardsTarget(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.GameplayEvent& gameplayEvent)
		ulong local3 = 0

		game.SetComponentImmediate<Unity.Transforms.Rotation>()

		if (local3 != 0)

		    game.SetComponentImmediate<Unity.Transforms.Rotation>()

		    if (local3 != 0)

		        game.SetComponentImmediate<Unity.Transforms.Rotation>()

		        if (local3 != 0)

		            game.SetComponentImmediate<Unity.Transforms.Rotation>()

		            if (local3 != 0)

		                game.SetComponentImmediate<Unity.Transforms.Rotation>()

		                if (local3 != 0)

		                    Unity.Entities.Entity entity = game.InstantiateEntityImmediate()

		                    [instruction error - managed method being called is null]
		                      = entity.

		                    System.Boolean boolean = game.TryGetAimDirectionPlane()

		                    if (boolean == False)
		                    endif
                            
		                    ulong local12 = 0

		                    [instruction error - managed method being called is null]
		                      = boolean.

		                    Unity.Mathematics.quaternion quaternion = Unity.Mathematics.quaternion.LookRotation()

		                    game.SetComponentImmediate<Unity.Transforms.Rotation>(entity, local12) //(Entity entity, T component)

		                    if (quaternion == 0)
                                goto INSN_18344E827
                            endif

		                    game.SetComponentImmediate<Unity.Transforms.Rotation>(entity, local12) //(Entity entity, T component)
		                    quaternion += 1

		                    INSN_18344E827:

		                    game.SetComponentImmediate<ProjectM.Gameplay.Scripting.LaunchProjectileTowardsTargetOnGameplayEvent_DataServer>()
		                endif
                        
		                return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_LaunchProjectileTowardsTargetOnGameplayEvent/Server
	System.Void .ctor()

		base..ctor()
		return


