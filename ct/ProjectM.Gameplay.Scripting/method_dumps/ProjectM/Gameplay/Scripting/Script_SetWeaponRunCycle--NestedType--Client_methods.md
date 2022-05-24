Type: Client


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_SetWeaponRunCycle/Client
	static System.Void Spawn(ProjectM.Scripting.ClientGameManager& game, ProjectM.Scripting.SelfClient& self)
		ulong local3 = 0

		ProjectM.Buff component = .GetComponent<ProjectM.Buff>()

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_SetWeaponRunCycle_DataClient>()

		if (component != 0)

		    ProjectM.Gameplay.Scripting.Script_SetWeaponRunCycle_DataClient component2 = game.GetComponent<ProjectM.Gameplay.Scripting.Script_SetWeaponRunCycle_DataClient>()

		    System.Int32 int32 = .ApplyModification<System.Int32, ProjectM.ModifiableInt>()
		      = int32.
		      = int32.
		      = int32.
		      = int32.
		      = int32.
		      = int32.
		      = int32.
		      = int32.
		      = int32.
		      = int32.
		      = int32.
		      = int32.
		      = int32.
		      = int32.

		    game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_SetWeaponRunCycle_DataClient>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_SetWeaponRunCycle/Client
	static System.Void Destroy(ProjectM.Scripting.ClientGameManager& game, ProjectM.Scripting.SelfClient& self)

		ProjectM.Gameplay.Scripting.Script_SetWeaponRunCycle_DataClient component = game.GetComponent<ProjectM.Gameplay.Scripting.Script_SetWeaponRunCycle_DataClient>()

		[instruction error - managed method being called is null]

		if (component == 0)

		    ProjectM.Buff component2 = .GetComponent<ProjectM.Buff>()

		    game.SetComponentImmediate<ProjectM.Equipment>()

		    if (component2 != 0)

		        System.Boolean boolean = game.RemoveModification<ProjectM.ModifiableInt>()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_SetWeaponRunCycle/Client
	System.Void .ctor()

		base..ctor()
		return


