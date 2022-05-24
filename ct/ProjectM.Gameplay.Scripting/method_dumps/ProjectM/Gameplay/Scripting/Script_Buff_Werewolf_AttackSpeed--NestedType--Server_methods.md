Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_Werewolf_AttackSpeed/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.Script_Buff_Werewolf_AttackSpeed_DataServer component = game.GetComponent<ProjectM.Gameplay.Scripting.Script_Buff_Werewolf_AttackSpeed_DataServer>()

		Unity.Entities.Entity owner = game.GetOwner()
		System.Int64 local6 = 3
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

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Buff_Werewolf_AttackSpeed_DataServer>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_Werewolf_AttackSpeed/Server
	static System.Void Update(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.Script_Buff_Werewolf_AttackSpeed_DataServer component = game.GetComponent<ProjectM.Gameplay.Scripting.Script_Buff_Werewolf_AttackSpeed_DataServer>()

		ProjectM.Buff component2 = .GetComponent<ProjectM.Buff>()
		  = component2.
		  = component2.
		  = component2.
		  = component2.
		  = component2.
		  = component2.
		  = component2.
		System.Single local10 = component.AttackSpeedPerStack
		  = component2.
		  = component2.
		  = component2.
		  = component2.
		  = component2.
		  =  * .

		System.Boolean boolean = game.ModifyModification<System.Single, ProjectM.ModifiableFloat>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_Werewolf_AttackSpeed/Server
	static System.Void Destroy(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.Script_Buff_Werewolf_AttackSpeed_DataServer component = game.GetComponent<ProjectM.Gameplay.Scripting.Script_Buff_Werewolf_AttackSpeed_DataServer>()

		ProjectM.Buff component2 = .GetComponent<ProjectM.Buff>()
		  = component2.
		  = component2.
		  = component2.
		  = component2.
		  = component2.
		  = component2.
		  = component2.
		System.Single local9 = component.AttackSpeedPerStack
		  = component2.
		  = component2.
		  = component2.
		  = component2.
		  = component2.

		System.Boolean boolean = game.RemoveModification<ProjectM.ModifiableFloat>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_Werewolf_AttackSpeed/Server
	System.Void .ctor()

		base..ctor()
		return


