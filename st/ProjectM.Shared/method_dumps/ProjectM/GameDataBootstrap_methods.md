Type: GameDataBootstrap


	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataBootstrap
	Unity.Entities.World ConvertIntoPrefabWorldWithoutSubScenes(System.Boolean enableConvertOnDemand)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0
		Unity.Entities.World world = new Unity.Entities.World()

		world..ctor("PrefabWorld", 9) //(String name, WorldFlags flags)

		Unity.Entities.InitializationSystemGroup initializationSystemGroup = world.CreateSystem<Unity.Entities.InitializationSystemGroup>()

		ProjectM.RuntimeConversionSystem runtimeConversionSystem = world.CreateSystem<ProjectM.RuntimeConversionSystem>()

		world.Update()

		Unity.Entities.EntityManager entityManager = world.EntityManager
		System.Int32 1 = 1
		Unity.Entities.EntityQueryDesc[] local11 = new Unity.Entities.EntityQueryDesc[0]
		System.Int32 3 = 3

		Unity.Entities.EntityQueryDesc entityQueryDesc = SystemUtilities.CreateEntityQueryDesc()

		if (entityQueryDesc != 0)

		    if (entityQueryDesc == 0)
                goto INSN_184B1AA67
            endif
		endif
        
		local11[0] = entityQueryDesc

		Unity.Entities.EntityQuery entityQuery = .CreateEntityQuery()

		Unity.Entities.EntityManager entityManager2 = world.EntityManager

		.AddComponent<ProjectM.GameDataBootstrap/NonConvertedPrefabTag>()

		UnityEngine.Debug.LogError("We don't support conversion of GameData outside of the Editor") //(Object message)

		.Dispose()

		if (local16 != 0)
            goto INSN_184B1AA87
        endif
		return world
		throw new System.NullReferenceException()

		INSN_184B1AA67:

		INSN_184B1AA87:



	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataBootstrap
	System.Void CopyConvertedPrefabsIntoTargetWorld(Unity.Entities.World prefabConversionWorld, Unity.Entities.World targetWorld, System.Nullable`1<ProjectM.LoadToTargetWorld> simulatedLoadToWorld)

		if (prefabConversionWorld != 0)

		    UnityEngine.Debug.Log("GameDataBootstrap.CopyConvertedPrefabsIntoTargetWorld") //(Object message)

		    ProjectM.RuntimeConversionSystem existingSystem = targetWorld.GetExistingSystem<ProjectM.RuntimeConversionSystem>()
		      = simulatedLoadToWorld.

		    existingSystem.CopyConvertedPrefabsAndPostProcess()

		    if (constant17 == 0)
		        return
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		    endif
            
		endif
        
		System.Exception exception = new System.Exception()

		exception..ctor("prefabConversionWorld isn't initialized. NULL!") //(String message)



	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataBootstrap
	System.Void ConvertWithoutSubScenes(Unity.Entities.World targetWorld, System.Boolean enableConvertOnDemand, System.Boolean runPostProcessingAndMoveEntities)

		UnityEngine.Debug.LogError("We don't support conversion of GameData outside of the Editor") //(Object message)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataBootstrap
	static System.Void ConvertWithoutSubScenes(Unity.Entities.World targetWorld, ProjectM.WeakAssetReference`1<UnityEngine.GameObject> conversionPrefab)

		UnityEngine.Debug.LogError("ConvertWithoutSubScenes not available outside of the editor.") //(Object message)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataBootstrap
	System.Void WarmupSubScenes(ProjectM.SceneLoadSystem waitForSceneLoadSystem, System.Boolean useSubscenes)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0

		if (useSubscenes != False)
		    System.Collections.Generic.List`1<Unity.Scenes.SubScene> gameDataSubScenes = this.GameDataSubScenes

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean = .MoveNext()

		    if (boolean != False)
		        ulong local10 = 0

		        System.Boolean boolean2 = UnityEngine.Object.op_Equality(local3, local10) //(Object x, Object y)

		        if (boolean2 == False)

		            waitForSceneLoadSystem.WarmupSceneWithoutLoading(local3, "GameData", True) //(SubScene subScene, String tag, Boolean waitForSceneLoad)
		        endif
                

		        .Dispose()

		        if (local12 != 0)
                    goto INSN_184B1AE32
                endif
		    endif
            
		    return
		    throw new System.NullReferenceException()

		    INSN_184B1AE32:



	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataBootstrap
	System.Void .ctor()
		System.Collections.Generic.List`1<Unity.Scenes.SubScene> list = new System.Collections.Generic.List`1<Unity.Scenes.SubScene>()

		list..ctor()
		this.GameDataSubScenes = list

		base..ctor()
		return


