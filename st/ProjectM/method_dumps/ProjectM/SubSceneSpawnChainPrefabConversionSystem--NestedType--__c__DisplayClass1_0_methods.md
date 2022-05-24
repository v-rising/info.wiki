Type: <>c__DisplayClass1_0


	Generated Pseudocode:

	Declaring Type: ProjectM.SubSceneSpawnChainPrefabConversionSystem/<>c__DisplayClass1_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SubSceneSpawnChainPrefabConversionSystem/<>c__DisplayClass1_0
	System.Void <OnUpdate>b__0(Unity.Entities.Entity entity, ProjectM.RandomizedSpawnChainAuthoring randomizedSpawnChainAuthoring, ProjectM.PrefabGuidComponent prefabGuidComponent)

		UnityEngine.GameObject gameObject = prefabGuidComponent.gameObject

		UnityEngine.SceneManagement.Scene scene = gameObject.scene

		System.String path = gameObject.path

		if (path != 0)
		    ProjectM.StaticTransformIndexConversion transformIndexingConversion = this.transformIndexingConversion

		    UnityEngine.GameObject gameObject2 = prefabGuidComponent.gameObject

		    System.Boolean boolean = transformIndexingConversion.TryGetStaticTransformIndex()

		    if (boolean == False)
                goto INSN_1847CB57A
            endif
		    ProjectM.SubSceneSpawnChainPrefabConversionSystem <>4__this = this.<>4__this
		    ProjectM.GameObjectLookupConversionSystem gameObjectLookup = this.gameObjectLookup

		    UnityEngine.Transform transform = prefabGuidComponent.transform

		    ProjectM.ConversionUtilities.DestroyEntityAndChildren(<>4__this, gameObjectLookup, transform) //(GameObjectConversionSystem conversionSystem, GameObjectLookupConversionSystem gameObjectLookup, Transform transform)
		    ProjectM.GameObjectLookupConversionSystem gameObjectLookup2 = this.gameObjectLookup
		    ProjectM.SubSceneSpawnChainPrefabConversionSystem <>4__this2 = this.<>4__this
		    UnityEngine.GameObject terrain = gameObjectLookup2.Terrain

		    Unity.Entities.Entity entity = <>4__this2.CreateAdditionalEntity(terrain) //(Object uobject)
		    ProjectM.SubSceneSpawnChainPrefabConversionSystem <>4__this3 = this.<>4__this

		    Unity.Entities.EntityManager dstEntityManager = <>4__this3.DstEntityManager
		    ulong local29 = 0

		    System.Boolean boolean2 = <>4__this3.AddComponentData<ProjectM.Terrain.TerrainChunk>(entity, local29) //(Entity entity, T componentData)
		    ProjectM.SubSceneSpawnChainPrefabConversionSystem <>4__this4 = this.<>4__this

		    Unity.Entities.EntityManager dstEntityManager2 = <>4__this4.DstEntityManager

		    System.Int32 guidHash = prefabGuidComponent.GuidHash

		    System.Boolean boolean3 = prefabGuidComponent.AddComponentData<ProjectM.SubSceneSpawnChainPrefab>(entity, local29) //(Entity entity, T componentData)
		    ProjectM.SubSceneSpawnChainPrefabConversionSystem <>4__this5 = this.<>4__this

		    Unity.Entities.EntityManager dstEntityManager3 = <>4__this5.DstEntityManager

		    UnityEngine.Transform transform2 = randomizedSpawnChainAuthoring.transform

		    UnityEngine.Vector3 position = randomizedSpawnChainAuthoring.position
		    ulong local44 = 0
		    System.Single single = position.z

		    [instruction error - managed method being called is null]
		      = single.

		    System.Boolean boolean4 = randomizedSpawnChainAuthoring.AddComponentData<Unity.Transforms.Translation>(entity, local44) //(Entity entity, T componentData)
		    ProjectM.SubSceneSpawnChainPrefabConversionSystem <>4__this6 = this.<>4__this

		    Unity.Entities.EntityManager dstEntityManager4 = <>4__this6.DstEntityManager

		    UnityEngine.Transform transform3 = randomizedSpawnChainAuthoring.transform

		    UnityEngine.Quaternion rotation = randomizedSpawnChainAuthoring.rotation
		    ulong local54 = 0

		    [instruction error - managed method being called is null]

		    System.Boolean boolean5 = .AddComponentData<Unity.Transforms.Rotation>(entity, local54) //(Entity entity, T componentData)
		    ProjectM.SubSceneSpawnChainPrefabConversionSystem <>4__this7 = this.<>4__this

		    Unity.Entities.EntityManager dstEntityManager5 = <>4__this7.DstEntityManager

		    System.Boolean boolean6 = <>4__this7.AddComponentData<ProjectM.StaticTransformIndex>(entity, local54) //(Entity entity, T componentData)
		    ProjectM.SubSceneSpawnChainPrefabConversionSystem <>4__this8 = this.<>4__this

		    Unity.Entities.EntityManager dstEntityManager6 = <>4__this8.DstEntityManager

		    System.Boolean boolean7 = <>4__this8.AddComponent<Unity.Entities.Prefab>(entity) //(Entity entity)
		    ProjectM.SubSceneSpawnChainPrefabConversionSystem <>4__this9 = this.<>4__this

		    Unity.Entities.EntityManager dstEntityManager7 = <>4__this9.DstEntityManager

		    System.Boolean boolean8 = <>4__this9.AddComponent<ProjectM.PersistenceV2/StoreSubSceneEntity>(entity) //(Entity entity)
		endif
        
		return

		INSN_1847CB57A:

		System.String name = gameObject.name

		System.String string = System.String.Concat("BUG! Missing StaticTransformIndex for RandomizedSpawnChainAuthoring ", name) //(String str0, String str1)

		UnityEngine.Debug.LogError(string) //(Object message)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SubSceneSpawnChainPrefabConversionSystem/<>c__DisplayClass1_0
	System.Void <OnUpdate>b__1(Unity.Entities.Entity entity, ProjectM.SpawnChainAuthoring spawnChainAuthoring, ProjectM.PrefabGuidComponent prefabGuidComponent)

		UnityEngine.GameObject gameObject = prefabGuidComponent.gameObject

		UnityEngine.SceneManagement.Scene scene = gameObject.scene

		System.String path = gameObject.path

		if (path != 0)
		    ProjectM.StaticTransformIndexConversion transformIndexingConversion = this.transformIndexingConversion

		    UnityEngine.GameObject gameObject2 = prefabGuidComponent.gameObject

		    System.Boolean boolean = transformIndexingConversion.TryGetStaticTransformIndex()

		    if (boolean == False)
                goto INSN_1847CB98A
            endif
		    ProjectM.SubSceneSpawnChainPrefabConversionSystem <>4__this = this.<>4__this
		    ProjectM.GameObjectLookupConversionSystem gameObjectLookup = this.gameObjectLookup

		    UnityEngine.Transform transform = prefabGuidComponent.transform

		    ProjectM.ConversionUtilities.DestroyEntityAndChildren(<>4__this, gameObjectLookup, transform) //(GameObjectConversionSystem conversionSystem, GameObjectLookupConversionSystem gameObjectLookup, Transform transform)
		    ProjectM.GameObjectLookupConversionSystem gameObjectLookup2 = this.gameObjectLookup
		    ProjectM.SubSceneSpawnChainPrefabConversionSystem <>4__this2 = this.<>4__this
		    UnityEngine.GameObject terrain = gameObjectLookup2.Terrain

		    Unity.Entities.Entity entity = <>4__this2.CreateAdditionalEntity(terrain) //(Object uobject)
		    ProjectM.SubSceneSpawnChainPrefabConversionSystem <>4__this3 = this.<>4__this

		    Unity.Entities.EntityManager dstEntityManager = <>4__this3.DstEntityManager
		    ulong local29 = 0

		    System.Boolean boolean2 = <>4__this3.AddComponentData<ProjectM.Terrain.TerrainChunk>(entity, local29) //(Entity entity, T componentData)
		    ProjectM.SubSceneSpawnChainPrefabConversionSystem <>4__this4 = this.<>4__this

		    Unity.Entities.EntityManager dstEntityManager2 = <>4__this4.DstEntityManager

		    System.Int32 guidHash = prefabGuidComponent.GuidHash

		    System.Boolean boolean3 = prefabGuidComponent.AddComponentData<ProjectM.SubSceneSpawnChainPrefab>(entity, local29) //(Entity entity, T componentData)
		    ProjectM.SubSceneSpawnChainPrefabConversionSystem <>4__this5 = this.<>4__this

		    Unity.Entities.EntityManager dstEntityManager3 = <>4__this5.DstEntityManager

		    UnityEngine.Transform transform2 = spawnChainAuthoring.transform

		    UnityEngine.Vector3 position = spawnChainAuthoring.position
		    ulong local44 = 0
		    System.Single single = position.z

		    [instruction error - managed method being called is null]
		      = single.

		    System.Boolean boolean4 = spawnChainAuthoring.AddComponentData<Unity.Transforms.Translation>(entity, local44) //(Entity entity, T componentData)
		    ProjectM.SubSceneSpawnChainPrefabConversionSystem <>4__this6 = this.<>4__this

		    Unity.Entities.EntityManager dstEntityManager4 = <>4__this6.DstEntityManager

		    UnityEngine.Transform transform3 = spawnChainAuthoring.transform

		    UnityEngine.Quaternion rotation = spawnChainAuthoring.rotation
		    ulong local54 = 0

		    [instruction error - managed method being called is null]

		    System.Boolean boolean5 = .AddComponentData<Unity.Transforms.Rotation>(entity, local54) //(Entity entity, T componentData)
		    ProjectM.SubSceneSpawnChainPrefabConversionSystem <>4__this7 = this.<>4__this

		    Unity.Entities.EntityManager dstEntityManager5 = <>4__this7.DstEntityManager

		    System.Boolean boolean6 = <>4__this7.AddComponentData<ProjectM.StaticTransformIndex>(entity, local54) //(Entity entity, T componentData)
		    ProjectM.SubSceneSpawnChainPrefabConversionSystem <>4__this8 = this.<>4__this

		    Unity.Entities.EntityManager dstEntityManager6 = <>4__this8.DstEntityManager

		    System.Boolean boolean7 = <>4__this8.AddComponent<Unity.Entities.Prefab>(entity) //(Entity entity)
		    ProjectM.SubSceneSpawnChainPrefabConversionSystem <>4__this9 = this.<>4__this

		    Unity.Entities.EntityManager dstEntityManager7 = <>4__this9.DstEntityManager

		    System.Boolean boolean8 = <>4__this9.AddComponent<ProjectM.PersistenceV2/StoreSubSceneEntity>(entity) //(Entity entity)
		endif
        
		return

		INSN_1847CB98A:

		System.String name = gameObject.name

		System.String string = System.String.Concat("BUG! Missing StaticTransformIndex for SpawnChainAuthoring ", name) //(String str0, String str1)

		UnityEngine.Debug.LogError(string) //(Object message)
		throw new System.NullReferenceException()


