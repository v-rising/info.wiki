Type: GameHelper


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.GameHelper
	static System.Void LaunchGame(ProjectM.GameConnect launchData)
		ulong local2 = 0
		ulong local3 = 0

		Unity.Entities.World world = ProjectM.WorldUtility.FindWorld("Default World", True) //(String name, Boolean includeInactive)

		Unity.Entities.EntityManager entityManager = world.EntityManager

		Unity.Entities.EntityManager entityManager2 = world.EntityManager
		System.Int32 1 = 1
		Unity.Entities.ComponentType[] local10 = new Unity.Entities.ComponentType[0]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.GameConnect>()
		local10[0] = componentType

		Unity.Entities.EntityQuery entityQuery = .CreateEntityQuery()

		Unity.Entities.EntityManager entityManager3 = world.EntityManager

		.DestroyEntity()

		Unity.Entities.Entity entity = .CreateEntity()

		System.Boolean boolean = .AddComponentData<ProjectM.GameConnect>()
		System.Int32 3 = 3

		ProjectM.UI.ViewManager.GoToView(3) //(ViewLocation view)
		ulong local22 = 0

		ProjectM.UI.ServerListSystem system = ProjectM.UI.ServerListSystem.GetSystem()

		if (system != 0)

		    system.StopRefresh()
		endif
        

		.Dispose()

		if (local14 != 0)
            goto INSN_182B89B73
        endif
		return
		throw new System.IndexOutOfRangeException()

		INSN_182B89B73:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.GameHelper
	static System.Void LaunchPasswordProtectedGame(ProjectM.PasswordGameConnect launchData)
		ulong local2 = 0
		ulong local3 = 0

		Unity.Entities.World world = ProjectM.WorldUtility.FindWorld("Default World", True) //(String name, Boolean includeInactive)

		Unity.Entities.EntityManager entityManager = world.EntityManager

		Unity.Entities.EntityManager entityManager2 = world.EntityManager
		System.Int32 1 = 1
		Unity.Entities.ComponentType[] local10 = new Unity.Entities.ComponentType[0]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.GameConnect>()
		local10[0] = componentType

		Unity.Entities.EntityQuery entityQuery = .CreateEntityQuery()

		Unity.Entities.EntityManager entityManager3 = world.EntityManager

		.DestroyEntity()

		Unity.Entities.Entity entity = .CreateEntity()

		System.Boolean boolean = .AddComponentData<ProjectM.PasswordGameConnect>()
		System.Int32 22 = 22

		ProjectM.UI.ViewManager.GoToView(22) //(ViewLocation view)

		.Dispose()

		if (local14 == 0)
		    return
		    throw new System.IndexOutOfRangeException()
		endif
        


