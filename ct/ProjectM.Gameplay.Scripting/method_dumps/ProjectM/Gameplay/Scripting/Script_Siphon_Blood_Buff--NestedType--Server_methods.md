Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Siphon_Blood_Buff/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0

		ProjectM.Gameplay.Scripting.Script_Siphon_Blood_Buff_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.Script_Siphon_Blood_Buff_DataShared>()
		System.Boolean immaterialActive = component.ImmaterialActive

		Unity.Entities.Entity owner = game.GetOwner()

		ProjectM.Immaterial component2 = game.GetComponent<ProjectM.Immaterial>(owner) //(Entity entity)
		ProjectM.ModifiableBool local10 = component2.Value

		Unity.Entities.Entity owner2 = game.GetOwner()
		System.Boolean local14 = local10._BaseValue

		System.Boolean boolean = game.ApplyModification<System.Boolean, ProjectM.ModifiableBool>()

		Unity.Entities.Entity owner3 = game.GetOwner()

		game.SetComponentImmediate<ProjectM.Immaterial>()

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Siphon_Blood_Buff_DataShared>()
		ProjectM.Scripting.ServerScriptMapper/ScheduledFunctionDelegate scheduledFunctionDelegate = new ProjectM.Scripting.ServerScriptMapper/ScheduledFunctionDelegate()
		ulong local22 = 0

		scheduledFunctionDelegate..ctor(local22, {'RemoveImmaterialEffect' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		game.ScheduleFunction()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Siphon_Blood_Buff/Server
	static System.Void RemoveImmaterialEffect(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.Script_Siphon_Blood_Buff_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.Script_Siphon_Blood_Buff_DataShared>()
		System.Boolean immaterialActive = component.ImmaterialActive

		if (immaterialActive != False)

		    Unity.Entities.Entity owner = game.GetOwner()

		    ProjectM.Immaterial component2 = game.GetComponent<ProjectM.Immaterial>(owner) //(Entity entity)

		    Unity.Entities.Entity owner2 = game.GetOwner()

		    System.Boolean boolean = game.RemoveModification<ProjectM.ModifiableBool>()

		    Unity.Entities.Entity owner3 = game.GetOwner()

		    game.SetComponentImmediate<ProjectM.Immaterial>(owner3, component2) //(Entity entity, T component)

		    game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Siphon_Blood_Buff_DataShared>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Siphon_Blood_Buff/Server
	static System.Void Destroy(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.Script_Siphon_Blood_Buff_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.Script_Siphon_Blood_Buff_DataShared>()
		System.Boolean immaterialActive = component.ImmaterialActive

		if (immaterialActive != False)

		    Unity.Entities.Entity owner = game.GetOwner()

		    ProjectM.Immaterial component2 = game.GetComponent<ProjectM.Immaterial>(owner) //(Entity entity)

		    Unity.Entities.Entity owner2 = game.GetOwner()

		    System.Boolean boolean = game.RemoveModification<ProjectM.ModifiableBool>()

		    Unity.Entities.Entity owner3 = game.GetOwner()

		    game.SetComponentImmediate<ProjectM.Immaterial>(owner3, component2) //(Entity entity, T component)

		    game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Siphon_Blood_Buff_DataShared>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Siphon_Blood_Buff/Server
	System.Void .ctor()

		base..ctor()
		return


