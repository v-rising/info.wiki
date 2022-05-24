Type: WorldBehaviour


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldBehaviour
	ProjectM.Terrain.WorldAsset GetWorldAssetInEditor()

		UnityEngine.Debug.LogError("GetWorldAssetInEditor() isn't accessable outside of editor! Find out what calls this method!") //(Object message)
		ulong local2 = 0
		return local2



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldBehaviour
	System.Void WarmupTerrain(ProjectM.SceneLoadSystem warmupSceneSystem)



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldBehaviour
	System.Void SetupTerrain(Unity.Entities.World world, ProjectM.LoadToTargetWorld loadToTargetWorld, System.Boolean loadViaSubScene, System.Boolean blockOnLoad)

		if (loadViaSubScene != False)

		    Unity.Scenes.SceneSystemGroup existingSystem = world.GetExistingSystem<Unity.Scenes.SceneSystemGroup>()

		    ProjectM.SceneLoadSystem existingSystem2 = world.GetExistingSystem<ProjectM.SceneLoadSystem>()

		    Unity.Entities.Entity entity = existingSystem2.LoadSceneAsync()

		    existingSystem.Update()

		    Unity.Entities.EntityManager entityManager = world.EntityManager

		    Unity.Entities.Entity entity2 = .CreateEntity()

		    Unity.Entities.EntityManager entityManager2 = world.EntityManager

		    System.Boolean boolean = .AddComponent<ProjectM.Terrain.WorldConfigSingleton>(entity2) //(Entity entity)
		    return
		    throw new System.NullReferenceException()
		endif
        
		System.Exception exception = new System.Exception()

		exception..ctor("SetupTerrain without using subscene loading is not supported outside of the editor!") //(String message)



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldBehaviour
	ProjectM.Terrain.Editor.EditorWorld get_EditorWorld()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldBehaviour
	System.Void .ctor()
		this.HideSubScenes = True

		base..ctor()
		return


