Type: <>c


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayJoinMenuView/<>c
	static System.Void .cctor()
		ProjectM.UI.PlayJoinMenuView/<>c enumeratorInstance = new ProjectM.UI.PlayJoinMenuView/<>c()

		enumeratorInstance..ctor()
		ProjectM.UI.PlayJoinMenuView/<>c.<>9 = enumeratorInstance



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayJoinMenuView/<>c
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayJoinMenuView/<>c
	System.String <Awake>b__99_11(ProjectM.UI.PlayJoinMenuView/LatencySetting x)
		return constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayJoinMenuView/<>c
	System.Void <Awake>b__99_12()
		ulong local1 = 0

		Unity.Entities.World defaultWorld = ProjectM.WorldUtility.DefaultWorld

		ProjectM.UI.ServerListSystem existingSystem = defaultWorld.GetExistingSystem<ProjectM.UI.ServerListSystem>()

		System.Boolean isRefreshing = existingSystem.IsRefreshing()

		if (isRefreshing == False)
		    ulong local7 = 0

		    System.Boolean boolean = existingSystem.Refresh(True, local7) //(Boolean force, Boolean initialRefresh)
		    return
		endif
        

		existingSystem.StopRefresh()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayJoinMenuView/<>c
	System.Void <Awake>b__99_13()
		ulong local2 = 0

		..ctor(local3) //(T value)

		ProjectM.UI.ViewManager.GoToView<ProjectM.UI.PlayHostMenuView/InitData>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayJoinMenuView/<>c
	System.Void <Awake>b__99_14()
		ulong local1 = 0
		ulong local2 = 0

		..ctor(local2) //(T value)

		ProjectM.UI.ViewManager.GoToView<ProjectM.UI.PlayHostMenuView/InitData>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayJoinMenuView/<>c
	System.Void <Awake>b__99_15()
		ulong local1 = 0

		..ctor(local3) //(T value)

		ProjectM.UI.ViewManager.GoToView<ProjectM.UI.PlayJoinMenuView/InitData>()
		return


