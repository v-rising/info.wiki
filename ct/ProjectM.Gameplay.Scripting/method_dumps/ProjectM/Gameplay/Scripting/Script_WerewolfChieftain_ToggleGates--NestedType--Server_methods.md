Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_WerewolfChieftain_ToggleGates/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0

		Unity.Entities.Entity owner = game.GetOwner()

		game.SetComponentImmediate<Unity.Transforms.Translation>(owner, local2) //(Entity entity, T component)

		if (owner != 0)

		    ProjectM.Gameplay.Scripting.Script_WerewolfChieftain_ToggleGates_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.Script_WerewolfChieftain_ToggleGates_DataShared>()
		    ulong local6 = 0
		    ProjectM.PrefabGUID minionSpawner = component.MinionSpawner

		    Unity.Collections.NativeList`1<ProjectM.CastResult> nativeList = .OverlappingCircleSortedClosestFirst()

		    System.Int32 length = .Length

		    if (length > 0)

		        T item = .Item
		          = .

		        T item2 = .Item

		        game.SetComponentImmediate<Unity.Transforms.Translation>()

		        if (item2 != 0)

		            if ( == 0)
		                System.Int32 local14 = minionSpawner.GuidHash

		                Unity.Entities.Entity entity = game.InstantiateEntityImmediate()

		                game.SetComponentImmediate<Unity.Transforms.Translation>()

		                if (entity != 0)

		                    game.SetComponentImmediate<Unity.Transforms.Translation>()
		                endif
                        

		                Unity.Collections.FixedString32 fixedString32 = Unity.Collections.FixedString32.op_Implicit()
		                  = fixedString32.
		            else

		                Unity.Collections.FixedString32 fixedString322 = Unity.Collections.FixedString32.op_Implicit()
		                  = fixedString322.
		            endif
                    

		            ProjectM.Scripting.Game/SpawnChains.CreateTransitionEvent()
		        endif
                
		        local6 += 1

		        System.Int32 length2 = .Length
		    endif
            
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_WerewolfChieftain_ToggleGates/Server
	System.Void .ctor()

		base..ctor()
		return


