Type: HUDMenuManager


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.HUDMenuManager
	static System.Void ToggleMenu(Unity.Entities.World clientWorld, ProjectM.UI.HUDMenuType menu)
		System.Int32 local2 = menu.value__
		ulong local3 = 0

		ProjectM.UI.HUDMenuManager.ToggleMenu<ProjectM.UI.HUDMenuManager/EmptyInitData>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.HUDMenuManager
	static System.Void ToggleMenu(Unity.Entities.World clientWorld, ProjectM.UI.HUDMenuType menu, System.Nullable`1<T> initData)
		System.Int32 local3 = menu.value__

		ProjectM.UI.OpenHUDMenuSystem existingSystem = clientWorld.GetExistingSystem<ProjectM.UI.OpenHUDMenuSystem>()

		if (existingSystem.<CurrentMenuType>k__BackingField != local3)
		    return
		endif
        

		ProjectM.UI.HUDMenuManager.CloseMenu(clientWorld) //(World clientWorld)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.HUDMenuManager
	static System.Void ToggleDebugMenu(Unity.Entities.World clientWorld)

		Unity.Entities.EntityManager entityManager = clientWorld.EntityManager

		Unity.Entities.Entity entity = .CreateEntity()

		System.Boolean boolean = .AddComponent<ProjectM.UI.ToggleDebugMenuEvent>(entity) //(Entity entity)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.HUDMenuManager
	static System.Void GoToMenu(Unity.Entities.World clientWorld, ProjectM.UI.HUDMenuType menu)
		System.Int32 local2 = menu.value__
		ulong local3 = 0

		ProjectM.UI.HUDMenuManager.GoToMenu<ProjectM.UI.HUDMenuManager/EmptyInitData>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.HUDMenuManager
	static System.Void GoToMenu(Unity.Entities.World clientWorld, ProjectM.UI.HUDMenuType menu, System.Nullable`1<T> initData)
		System.Int32 local3 = menu.value__

		Unity.Entities.EntityManager entityManager = clientWorld.EntityManager

		Unity.Entities.Entity entity = .CreateEntity()
		ulong local9 = 0

		[instruction error - managed method being called is null]

		if ( != 0)

		    Unity.Entities.Entity entity2 = .CreateEntity()
		      = entity2.

		    [instruction error - managed method being called is null]
		    System.Int32 local12 = entity2.Index

		    System.Boolean boolean = .AddComponentData<ProjectM.UI.OpenMenuEvent>()
		endif
        

		System.Boolean boolean2 = .AddComponentData<ProjectM.UI.OpenMenuEvent>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.HUDMenuManager
	static System.Void GoToMenu(EntityCommandBufferSafe& ecb, ProjectM.UI.HUDMenuType menu, System.Nullable`1<T> initData)
		System.Int32 local3 = menu.value__

		Unity.Entities.Entity entity = ecb.CreateEntity()
		ulong local6 = 0

		[instruction error - managed method being called is null]

		if ( != 0)

		    Unity.Entities.Entity entity2 = ecb.CreateEntity()
		      = entity2.

		    [instruction error - managed method being called is null]

		    ecb.AssertEntitySpawnedWithinECB(entity2) //(Entity entity)
		      = initData.

		    [instruction error - managed method being called is null]
		endif
        

		ecb.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.HUDMenuManager
	static System.Void CloseMenu(EntityCommandBufferSafe& ecb)

		Unity.Entities.Entity entity = ecb.CreateEntity()
		ulong local3 = 0

		ecb.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.HUDMenuManager
	static System.Void CloseMenu(Unity.Entities.World clientWorld)

		Unity.Entities.EntityManager entityManager = clientWorld.EntityManager

		Unity.Entities.Entity entity = .CreateEntity()

		System.Boolean boolean = .AddComponentData<ProjectM.UI.OpenMenuEvent>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.HUDMenuManager
	static ProjectM.UI.HUDMenuType GetCurrentMenu(Unity.Entities.World clientWorld)

		ProjectM.UI.OpenHUDMenuSystem existingSystem = clientWorld.GetExistingSystem<ProjectM.UI.OpenHUDMenuSystem>()
		ProjectM.UI.HUDMenuType CurrentMenuType = existingSystem.<CurrentMenuType>k__BackingField
		return CurrentMenuType
		throw new System.NullReferenceException()


