Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Warrior/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.BloodBuff_Warrior_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_Warrior_DataShared>()
		ProjectM.ModificationId physicalModificationId = component.PhysicalModificationId

		Unity.Entities.Entity owner = game.GetOwner()
		System.Int64 local6 = 3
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
		System.Single local9 = local8 / 100
		  = local9 * .

		System.Single single = .ApplyModification<System.Single, ProjectM.ModifiableFloat>()
		System.Single _Value = component2.MaxBlood._Value

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.BloodBuff_Warrior_DataShared>()
		  = _Value.
		game. = constant26
		  = _Value.
		game. = constant19
		  = _Value.
		game. = constant26
		  = _Value.
		game. = constant19
		  = _Value.
		game. = constant26
		  = _Value.
		game. = constant19
		  = _Value.
		game. = constant26
		game. = constant19
		  = _Value.
		game.DependenciesInitialized = constant27
		  = _Value.
		game. = constant19
		  = _Value.
		game. = constant27
		  = _Value.
		game. = constant19
		  = _Value.
		  = _Value.
		game. = constant27
		game. = constant19
		game. = _Value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Warrior/Server
	static System.Void Destroy(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.BloodBuff_Warrior_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_Warrior_DataShared>()
		ProjectM.ModificationId physicalModificationId = component.PhysicalModificationId

		Unity.Entities.Entity owner = game.GetOwner()
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		System.Int32 local9 = physicalModificationId.Id
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.

		System.Boolean boolean = game.RemoveModification<ProjectM.ModifiableFloat>()

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.BloodBuff_Warrior_DataShared>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Warrior/Server
	System.Void .ctor()

		base..ctor()
		return


