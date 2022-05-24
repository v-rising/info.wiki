Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_ToggleNearbyArmorRacks/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0

		Unity.Entities.Entity owner = game.GetOwner()

		Unity.Transforms.Translation component = .GetComponent<Unity.Transforms.Translation>()
		  = component.

		ProjectM.Gameplay.Scripting.Script_ToggleNearbyArmorRacks_DataShared component2 = game.GetComponent<ProjectM.Gameplay.Scripting.Script_ToggleNearbyArmorRacks_DataShared>()
		ulong local7 = 0

		Unity.Collections.NativeList`1<ProjectM.CastResult> nativeList = .OverlappingCircleSortedClosestFirst()

		System.Int32 length = .Length

		if (length > 0)

		    T item = .Item
		      = .

		    T item2 = .Item

		    System.Boolean boolean = game.TryGetComponent<ProjectM.AiPointOfInterest>()

		    if (boolean != False)

		        if (component2 == 0)

		            Unity.Collections.FixedString32 fixedString32 = Unity.Collections.FixedString32.op_Implicit()
		              = fixedString32.
		        else

		            Unity.Collections.FixedString32 fixedString322 = Unity.Collections.FixedString32.op_Implicit()
		              = fixedString322.
		        endif
                

		        ProjectM.Scripting.Game/SpawnChains.CreateTransitionEvent()
		    endif
            
		    local7 += 1

		    System.Int32 length2 = .Length
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_ToggleNearbyArmorRacks/Server
	System.Void .ctor()

		base..ctor()
		return


