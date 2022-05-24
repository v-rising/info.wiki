Type: ViewManager


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ViewManager
	static System.Void GoToView(ProjectM.UI.ViewLocation view)
		System.Int32 local1 = view.value__
		ulong local2 = 0

		ProjectM.UI.ViewManager.GoToView<ProjectM.UI.EmptyInitData>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ViewManager
	static System.Void GoToView(ProjectM.UI.ViewLocation view, System.Nullable`1<T> initData)
		System.Int32 local2 = view.value__
		ulong local3 = 0

		Unity.Entities.World world = ProjectM.WorldUtility.FindWorld("Default World", True) //(String name, Boolean includeInactive)

		Unity.Entities.EntityManager entityManager = world.EntityManager

		Unity.Entities.Entity entity = .CreateEntity()
		ulong local10 = 0

		System.Int64 workingSet = System.Environment.WorkingSet

		if ( != 0)

		    Unity.Entities.Entity entity2 = .CreateEntity()
		      = entity2.

		    [instruction error - managed method being called is null]

		    System.Boolean boolean = .AddComponentData<ProjectM.UI.NavigateToViewEvent>()
		endif
        

		System.Boolean boolean2 = .AddComponentData<ProjectM.UI.NavigateToViewEvent>()

		if (local2 != 2)
            goto INSN_18359C8BA
        endif
		ulong local17 = 0

		UnityEngine.SceneManagement.Scene activeScene = UnityEngine.SceneManagement.SceneManager.GetActiveScene()

		System.Int32 buildIndex = .buildIndex

		if (buildIndex == 0)
            goto INSN_18359C8BA
        endif
		ulong local22 = 0

		UnityEngine.SceneManagement.SceneManager.LoadScene(local22) //(Int32 sceneBuildIndex)

		INSN_18359C8BA:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ViewManager
	static ProjectM.UI.ViewLocation GetCurrentView()

		Unity.Entities.World world = ProjectM.WorldUtility.FindWorld("Default World", True) //(String name, Boolean includeInactive)

		ProjectM.UI.ViewLocationSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.UI.ViewLocationSystem>()
		ProjectM.UI.ViewLocation CurrentViewLocation = orCreateSystem.<CurrentViewLocation>k__BackingField
		return CurrentViewLocation
		throw new System.NullReferenceException()


