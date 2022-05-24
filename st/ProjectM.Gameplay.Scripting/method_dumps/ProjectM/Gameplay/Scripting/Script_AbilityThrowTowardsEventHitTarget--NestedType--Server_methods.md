Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_AbilityThrowTowardsEventHitTarget/Server
	static System.Void OnHit(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.GameplayEvent& gameplayEvent)
		ulong local3 = 0
		ulong local4 = 0

		game.SetComponentImmediate<ProjectM.TargetAoE>()

		if (local3 != 0)

		    game.SetComponentImmediate<ProjectM.TargetAoE>(local4, local4) //(Entity entity, T component)

		    if (local3 != 0)

		        game.SetComponentImmediate<ProjectM.TargetAoE>()

		        if (local3 != 0)
		            ulong local5 = 0

		            Unity.Mathematics.Random random = ProjectM.RandomHelper.Create()
		            System.UInt32 local7 = random.state

		            if ( > local4)

		                Unity.Entities.Entity entity = game.InstantiateEntityImmediate()

		                game.SetComponentImmediate<ProjectM.TargetAoE>(entity, local3) //(Entity entity, T component)

		                if (entity != 0)
		                    System.Single single = gameplayEvent.Position.z

		                    game.SetComponentImmediate<ProjectM.TargetAoE>(entity, local3) //(Entity entity, T component)
		                endif
                        
		                local4 += 1
		            endif
                    
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_AbilityThrowTowardsEventHitTarget/Server
	System.Void .ctor()

		base..ctor()
		return


