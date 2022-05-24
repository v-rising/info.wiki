Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.GiveAchievementOnKillAuthoring/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ProjectM.Scripting.ServerScriptMapper/OnKillDelegate onKillDelegate = new ProjectM.Scripting.ServerScriptMapper/OnKillDelegate()
		ulong local4 = 0

		onKillDelegate..ctor(local4, {'OnKill' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		ProjectM.Scripting.ListenerId listenerId = game.AddOnKillListener()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GiveAchievementOnKillAuthoring/Server
	static System.Void OnKill(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, Unity.Entities.Entity killed, Unity.Entities.Entity killer, Unity.Entities.Entity source)
		ulong local5 = 0

		game.SetComponentImmediate<ProjectM.ProgressAchievementEventV2>(killer, local5) //(Entity entity, T component)

		if (local5 != 0)

		    ProjectM.PrefabGUID component = game.GetComponent<ProjectM.PrefabGUID>(killed) //(Entity entity)
		    System.Int32 local7 = component.GuidHash
		    Unity.Entities.EntityManager _EntityManager = game._EntityManager
		    Unity.Entities.ComponentType[] local9 = new Unity.Entities.ComponentType[1]

		    Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.ProgressAchievementEventV2>()
		    local9[0] = componentType

		    Unity.Entities.Entity entity = .CreateEntity(local9) //(ComponentType[] types)

		    game.SetComponentImmediate<ProjectM.ProgressAchievementEventV2>()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.GiveAchievementOnKillAuthoring/Server
	System.Void .ctor()

		base..ctor()
		return


