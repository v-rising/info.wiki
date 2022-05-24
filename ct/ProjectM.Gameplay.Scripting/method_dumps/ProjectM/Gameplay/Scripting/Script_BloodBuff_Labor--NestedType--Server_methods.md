Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Labor/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.BloodBuff_Labor_DataShared component = game.GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_Labor_DataShared>()

		Unity.Entities.Entity owner = game.GetOwner()
		System.Int64 local5 = 3
		  = owner.
		game. = constant14
		  = owner.
		game. = 
		  = owner.
		game. = constant14
		  = owner.
		game. = 
		  = owner.
		game. = constant14
		  = owner.
		game. = 
		  = owner.
		game. = constant14
		game. = 
		  = owner.
		game.DependenciesInitialized = constant15
		  = owner.
		game. = 
		  = owner.
		game. = constant15
		  = owner.
		game. = 
		  = owner.
		  = owner.
		game. = constant15
		game. = 
		game. = owner

		ProjectM.Blood component2 = game.GetComponent<ProjectM.Blood>()
		System.Single local9 = local7 / 100
		  = local9 * .

		System.Single single = .ApplyModification<System.Single, ProjectM.ModifiableFloat>()
		System.Single _Value = component2.MaxBlood._Value

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.BloodBuff_Labor_DataShared>()
		  = _Value.
		game. = constant23
		  = _Value.
		game. = 
		  = _Value.
		game. = constant23
		  = _Value.
		game. = 
		  = _Value.
		game. = constant23
		  = _Value.
		game. = 
		  = _Value.
		game. = constant23
		game. = 
		  = _Value.
		game.DependenciesInitialized = constant24
		  = _Value.
		game. = 
		  = _Value.
		game. = constant24
		  = _Value.
		game. = 
		  = _Value.
		  = _Value.
		game. = constant24
		game. = 
		game. = _Value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Labor/Server
	static System.Void Destroy(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.BloodBuff_Labor_DataShared component = game.GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_Labor_DataShared>()

		Unity.Entities.Entity owner = game.GetOwner()
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.

		System.Boolean boolean = game.RemoveModification<ProjectM.ModifiableFloat>()

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.BloodBuff_Labor_DataShared>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Labor/Server
	System.Void .ctor()

		base..ctor()
		return


