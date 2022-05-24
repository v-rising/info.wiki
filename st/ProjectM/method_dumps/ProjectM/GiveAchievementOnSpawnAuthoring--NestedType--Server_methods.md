Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.GiveAchievementOnSpawnAuthoring/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0
		ulong local3 = 0

		ProjectM.PrefabGUID component = game.GetComponent<ProjectM.PrefabGUID>()
		System.Int32 local5 = component.GuidHash

		System.Boolean boolean = game.TryGetComponent<ProjectM.UserOwner>()

		if (boolean == False)

		    System.Boolean boolean2 = game.TryGetComponent<ProjectM.EntityOwner>()

		    if (boolean2 != False)

		        System.Boolean boolean3 = game.TryGetComponent<ProjectM.ControlledBy>(local3, local3) //(Entity entity, T& component)

		        if (boolean3 != False)
		        else

		            System.Boolean boolean4 = game.TryGetComponent<ProjectM.EntityCreator>()

		            if (boolean4 == False)
                        goto INSN_18467A8F4
                    endif

		            System.Boolean boolean5 = game.TryGetComponent<ProjectM.ControlledBy>()

		            if (boolean5 == False)
                        goto INSN_18467A8F4
                    endif
		        else
		        endif
                

		        ProjectM.GiveAchievementOnSpawnAuthoring/Server.CompleteAchievement()

		        INSN_18467A8F4:
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.GiveAchievementOnSpawnAuthoring/Server
	static System.Void CompleteAchievement(ProjectM.Scripting.ServerGameManager game, ProjectM.PrefabGUID prefabGuid, Unity.Entities.Entity owner, ProjectM.Scripting.SelfServer self)
		System.Int32 local4 = prefabGuid.GuidHash
		ulong local5 = 0
		Unity.Entities.EntityManager _EntityManager = game._EntityManager
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.ProgressAchievementEventV2>()
		local7[0] = componentType

		Unity.Entities.Entity entity = .CreateEntity(local7) //(ComponentType[] types)

		game.SetComponentImmediate<ProjectM.ProgressAchievementEventV2>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.GiveAchievementOnSpawnAuthoring/Server
	System.Void .ctor()

		base..ctor()
		return


