Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_SpawnThrowTowardsNearbyVampires/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.Script_SpawnThrowTowardsNearbyVampires_DataServer component = .GetComponent<ProjectM.Gameplay.Scripting.Script_SpawnThrowTowardsNearbyVampires_DataServer>()
		ProjectM.Scripting.HitFilter hitFilter = component.HitFilter
		ProjectM.Scripting.ServerScriptMapper/TriggerCallbackDelegate triggerCallbackDelegate = new ProjectM.Scripting.ServerScriptMapper/TriggerCallbackDelegate()
		ulong local6 = 0

		triggerCallbackDelegate..ctor(local6, {'TriggerHit' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ulong local7 = 0

		ProjectM.Scripting.TriggerId triggerId = ProjectM.Scripting.Game/Physics.CreateSphereTrigger()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_SpawnThrowTowardsNearbyVampires/Server
	static System.Void TriggerHit(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, Unity.Collections.NativeArray`1<ProjectM.Scripting.HitResult> hits)
		ulong local3 = 0

		ProjectM.Gameplay.Scripting.Script_SpawnThrowTowardsNearbyVampires_DataServer component = .GetComponent<ProjectM.Gameplay.Scripting.Script_SpawnThrowTowardsNearbyVampires_DataServer>()
		ProjectM.Scripting.HitFilter hitFilter = component.HitFilter
		ulong local7 = 0

		Unity.Mathematics.Random random = ProjectM.RandomHelper.Create()
		ulong local9 = 0
		System.Int32 m_Length = hits.m_Length

		if (m_Length > 0)
		    ulong local11 = 0
		    //UNKNOWN CLASS OFFSET READ HERE

		    Unity.Transforms.Translation component2 = game.GetComponent<ProjectM.Gameplay.Scripting.Script_SpawnThrowTowardsNearbyVampires_DataServer>()

		    if (component2 != 0)

		        ProjectM.PlayerCharacter component3 = game.GetComponent<ProjectM.Gameplay.Scripting.Script_SpawnThrowTowardsNearbyVampires_DataServer>()

		        if (component3 != 0)

		            Unity.Transforms.Translation component4 = game.GetComponent<Unity.Transforms.Translation>()
		              = component4.

		            game.SetComponentImmediate<Unity.Transforms.Translation>()

		            if (component4 != 0)
		                ulong local17 = 0

		                if (constant24 > 0)

		                    Unity.Entities.Entity entity = game.InstantiateEntityImmediate()

		                    game.SetComponentImmediate<Unity.Transforms.Translation>()

		                    if (entity != 0)

		                        Unity.Mathematics.float2 float2 = game.NextFloat2Direction()

		                        game.SetComponentImmediate<ProjectM.TargetAoE>()

		                        game.SetComponentImmediate<Unity.Transforms.Translation>()
		                        local9 += 1
		                    endif
                            
		                    local17 += 1
		                endif
                        
		            endif
                    
		        endif
                
		        local11 += 1
		         += 20
		    endif
            

		    game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_SpawnThrowTowardsNearbyVampires_DataServer>()
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_SpawnThrowTowardsNearbyVampires/Server
	System.Void .ctor()

		base..ctor()
		return


