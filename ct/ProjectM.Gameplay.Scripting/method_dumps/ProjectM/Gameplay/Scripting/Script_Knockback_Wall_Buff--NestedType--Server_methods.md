Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Knockback_Wall_Buff/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.Script_Knockback_Wall_Buff_DataServer component = .GetComponent<ProjectM.Gameplay.Scripting.Script_Knockback_Wall_Buff_DataServer>()
		System.Single buffDuration = component.BuffDuration

		ProjectM.Buff component2 = .GetComponent<ProjectM.Buff>()

		Unity.Transforms.Translation component3 = .GetComponent<Unity.Transforms.Translation>()
		  = component3.

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Knockback_Wall_Buff_DataServer>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Knockback_Wall_Buff/Server
	static System.Void Update(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0

		System.ValueTuple`3<ProjectM.Dash,ProjectM.Gameplay.Scripting.Script_Knockback_Wall_Buff_DataServer,ProjectM.Buff> local4 = .GetComponents<ProjectM.Dash, ProjectM.Gameplay.Scripting.Script_Knockback_Wall_Buff_DataServer, ProjectM.Buff>()
		  = local4.
		  = local4.



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Knockback_Wall_Buff/Server
	System.Void .ctor()

		base..ctor()
		return


