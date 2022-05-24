Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_VisionRangeModification/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0

		game.SetComponentImmediate<ProjectM.Vision>()

		if (local2 != 0)

		    game.SetComponentImmediate<ProjectM.Vision>()

		    if (local2 != 0)

		        ProjectM.Gameplay.Scripting.Script_Buff_VisionRangeModification_DataServer component = game.GetComponent<ProjectM.Gameplay.Scripting.Script_Buff_VisionRangeModification_DataServer>()

		        ProjectM.Age component2 = game.GetComponent<ProjectM.Age>()

		        ProjectM.LifeTime component3 = game.GetComponent<ProjectM.LifeTime>()

		        [instruction error - managed method being called is null]

		        System.Single single = game.Evaluate()
		        ulong local12 = 0

		        System.Single single2 = local12.ApplyModification<System.Single, ProjectM.ModifiableFloat>()
		        //UNKNOWN CLASS OFFSET READ HERE

		        game.SetComponentImmediate<ProjectM.Vision>()

		        game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Buff_VisionRangeModification_DataServer>()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_VisionRangeModification/Server
	static System.Void Update(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0

		game.SetComponentImmediate<ProjectM.Vision>()

		if (local2 != 0)

		    game.SetComponentImmediate<ProjectM.Vision>()

		    if (local2 != 0)

		        ProjectM.Gameplay.Scripting.Script_Buff_VisionRangeModification_DataServer component = game.GetComponent<ProjectM.Gameplay.Scripting.Script_Buff_VisionRangeModification_DataServer>()

		        ProjectM.Age component2 = game.GetComponent<ProjectM.Age>()

		        ProjectM.LifeTime component3 = game.GetComponent<ProjectM.LifeTime>()

		        [instruction error - managed method being called is null]

		        System.Single single = game.Evaluate()

		        System.Boolean boolean = game.ModifyModification<System.Single, ProjectM.ModifiableFloat>()

		        game.SetComponentImmediate<ProjectM.Vision>()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_VisionRangeModification/Server
	static System.Void Destroy(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0

		game.SetComponentImmediate<ProjectM.Vision>()

		if (local2 != 0)

		    game.SetComponentImmediate<ProjectM.Vision>(local2, local2) //(Entity entity, T component)

		    if (local2 != 0)

		        ProjectM.Gameplay.Scripting.Script_Buff_VisionRangeModification_DataServer component = .GetComponent<ProjectM.Gameplay.Scripting.Script_Buff_VisionRangeModification_DataServer>()
		        System.Single minRange = component.MinRange

		        System.Boolean boolean = game.RemoveModification<ProjectM.ModifiableFloat>()

		        game.SetComponentImmediate<ProjectM.Vision>(local2, local2) //(Entity entity, T component)

		        game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Buff_VisionRangeModification_DataServer>()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_VisionRangeModification/Server
	System.Void .ctor()

		base..ctor()
		return


