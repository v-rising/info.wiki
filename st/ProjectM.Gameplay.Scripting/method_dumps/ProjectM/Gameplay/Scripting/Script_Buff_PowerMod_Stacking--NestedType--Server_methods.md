Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_PowerMod_Stacking/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.Script_Buff_PowerMod_Stacking_DataServer component = .GetComponent<ProjectM.Gameplay.Scripting.Script_Buff_PowerMod_Stacking_DataServer>()

		Unity.Entities.Entity owner = game.GetOwner()
		System.Int64 local6 = 3
		  = owner.
		game. = constant15
		  = owner.
		game. = 
		  = owner.
		game. = constant15
		  = owner.
		game. = 
		  = owner.
		game. = constant15
		  = owner.
		game. = 
		  = owner.
		game. = constant15
		game. = 
		  = owner.
		game.DependenciesInitialized = constant16
		  = owner.
		game. = 
		  = owner.
		game. = constant16
		  = owner.
		game. = 
		  = owner.
		  = owner.
		game. = constant16
		game. = 
		game. = owner
		  = owner.
		game. = constant17
		  = owner.
		game. = 
		  = owner.
		game. = constant17
		  = owner.
		game. = 
		  = owner.
		game. = constant17
		  = owner.
		game. = 
		  = owner.
		game. = constant17
		game. = 
		  = owner.
		  = owner.
		game.DependenciesInitialized = constant18
		  = owner.
		game. = 
		  = owner.
		game. = constant18
		  = owner.
		game. = 
		  = owner.
		game. = constant18
		game. = 
		game. = local6

		System.Single single = .ApplyModification<System.Single, ProjectM.ModifiableFloat>()
		//UNKNOWN CLASS OFFSET READ HERE

		System.Single single2 = .ApplyModification<System.Single, ProjectM.ModifiableFloat>()
		//UNKNOWN CLASS OFFSET READ HERE

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Buff_PowerMod_Stacking_DataServer>()
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		game. = local4
		game. = 
		game. = local4
		game. = 
		game. = local4
		game. = 
		game. = local4
		game. = 
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		game.DependenciesInitialized = local4
		//UNKNOWN CLASS OFFSET READ HERE
		game. = 
		//UNKNOWN CLASS OFFSET READ HERE
		game. = local4
		game. = 
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		game. = local4
		game. = 
		game. = constant26
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_PowerMod_Stacking/Server
	static System.Void Update(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.Script_Buff_PowerMod_Stacking_DataServer component = .GetComponent<ProjectM.Gameplay.Scripting.Script_Buff_PowerMod_Stacking_DataServer>()

		ProjectM.Buff component2 = .GetComponent<ProjectM.Buff>()
		  = component2.
		  = component2.
		  = component2.
		  = component2.
		  = component2.
		  = component2.
		  = component2.
		  = component2.
		  = component2.
		  = component2.
		  = component2.
		  = component2.
		  =  * .

		System.Boolean boolean = game.ModifyModification<System.Single, ProjectM.ModifiableFloat>()
		  =  * .

		System.Boolean boolean2 = game.ModifyModification<System.Single, ProjectM.ModifiableFloat>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_PowerMod_Stacking/Server
	static System.Void Destroy(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.Script_Buff_PowerMod_Stacking_DataServer component = .GetComponent<ProjectM.Gameplay.Scripting.Script_Buff_PowerMod_Stacking_DataServer>()

		ProjectM.Buff component2 = .GetComponent<ProjectM.Buff>()
		  = component2.
		  = component2.
		  = component2.
		  = component2.
		  = component2.
		  = component2.
		  = component2.
		  = component2.
		  = component2.
		  = component2.
		  = component2.
		  = component2.

		System.Boolean boolean = game.RemoveModification<ProjectM.ModifiableFloat>()

		System.Boolean boolean2 = game.RemoveModification<ProjectM.ModifiableFloat>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_PowerMod_Stacking/Server
	System.Void .ctor()

		base..ctor()
		return


