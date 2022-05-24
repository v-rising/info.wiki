Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Unsteady/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.BloodBuff_Unsteady_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_Unsteady_DataShared>()
		ProjectM.ModificationId modificationId = component.ModificationId

		Unity.Entities.Entity owner = game.GetOwner()
		System.Int64 local6 = 3
		  = owner.
		game. = constant13
		  = owner.
		game. = 
		  = owner.
		game. = constant13
		  = owner.
		game. = 
		  = owner.
		game. = constant13
		  = owner.
		game. = 
		  = owner.
		game. = constant13
		game. = 
		  = owner.
		game.DependenciesInitialized = constant14
		  = owner.
		game. = 
		  = owner.
		game. = constant14
		  = owner.
		game. = 
		  = owner.
		  = owner.
		game. = constant14
		game. = 
		game. = owner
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

		System.Single single = .ApplyModification<System.Single, ProjectM.ModifiableFloat>()
		//UNKNOWN CLASS OFFSET READ HERE

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.BloodBuff_Unsteady_DataShared>()
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Unsteady/Server
	static System.Void Destroy(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.BloodBuff_Unsteady_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_Unsteady_DataShared>()
		ProjectM.ModificationId modificationId = component.ModificationId

		Unity.Entities.Entity owner = game.GetOwner()
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		System.Int32 local9 = modificationId.Id
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.

		System.Boolean boolean = game.RemoveModification<ProjectM.ModifiableFloat>()

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.BloodBuff_Unsteady_DataShared>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Unsteady/Server
	System.Void .ctor()

		base..ctor()
		return


