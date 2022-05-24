Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_DestroyBuffOnNoAbilityCharges/Server
	static System.Void Update(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0
		ulong local3 = 0

		System.Boolean boolean = game.TryGetBuffer<ProjectM.AbilityGroupSlotBuffer>()

		if (boolean != False)

		    System.Boolean boolean2 = game.TryGetBuffer<ProjectM.AbilityGroupSlotBuffer>()

		    if (boolean2 != False)

		        System.Boolean boolean3 = game.TryGetBuffer<ProjectM.AbilityGroupSlotBuffer>(local2, local2) //(Entity entity, DynamicBuffer`1& output)

		        T item = .Item
		          = .

		        ProjectM.AbilityGroupSlot component = .GetComponent<ProjectM.AbilityGroupSlot>()
		        Unity.Entities.Entity _Entity = component.StateEntity._Entity

		        System.Boolean boolean4 = game.TryGetBuffer<ProjectM.AbilityGroupSlotBuffer>(_Entity, local3) //(Entity entity, DynamicBuffer`1& output)

		        if (boolean4 != False)

		            if ( == 0)

		                game.Destroy()
		            endif
                    
		            return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_DestroyBuffOnNoAbilityCharges/Server
	System.Void .ctor()

		base..ctor()
		return


