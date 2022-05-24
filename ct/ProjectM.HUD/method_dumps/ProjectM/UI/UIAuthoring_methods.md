Type: UIAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UIAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.UI.SpawnUIPrefabOnLoad spawnUIPrefabOnLoad = new ProjectM.UI.SpawnUIPrefabOnLoad()

		spawnUIPrefabOnLoad..ctor()
		ProjectM.UI.UIPrefabReference referencePrefab = this.ReferencePrefab

		UnityEngine.GameObject gameObject = referencePrefab.gameObject
		spawnUIPrefabOnLoad.ReferencePrefab = gameObject

		Unity.Entities.EntityManagerManagedComponentExtensions.AddComponentData<ProjectM.UI.SpawnUIPrefabOnLoad>(dstManager, entity, spawnUIPrefabOnLoad) //(EntityManager manager, Entity entity, T componentData)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UIAuthoring
	System.Void .ctor()

		base..ctor()
		return


