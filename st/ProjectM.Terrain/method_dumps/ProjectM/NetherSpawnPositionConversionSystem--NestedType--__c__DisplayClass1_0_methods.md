Type: <>c__DisplayClass1_0


	Generated Pseudocode:

	Declaring Type: ProjectM.NetherSpawnPositionConversionSystem/<>c__DisplayClass1_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.NetherSpawnPositionConversionSystem/<>c__DisplayClass1_0
	System.Void <OnUpdate>b__0(Unity.Entities.Entity entity, ProjectM.NetherSpawnPositionAuthoring spawnPositionComponent, ProjectM.PrefabGuidComponent prefabGuidComponent)
		ulong local4 = 0

		UnityEngine.GameObject gameObject = spawnPositionComponent.gameObject

		UnityEngine.SceneManagement.Scene scene = gameObject.scene

		System.String path = .path

		if (path != 0)
		    ProjectM.StaticTransformIndexConversion transformIndexingConversion = this.transformIndexingConversion

		    UnityEngine.GameObject gameObject2 = prefabGuidComponent.gameObject

		    System.Boolean boolean = transformIndexingConversion.TryGetStaticTransformIndex(gameObject2, local4) //(GameObject gameObject, StaticTransformIndex& transformIndex)

		    if (boolean == False)
                goto INSN_1811EEE59
            endif

		    UnityEngine.Transform transform = prefabGuidComponent.transform
		    ProjectM.NetherSpawnPositionConversionSystem <>4__this = this.<>4__this

		    Unity.Entities.Entity primaryEntity = <>4__this.GetPrimaryEntity(spawnPositionComponent) //(Component component)
		    ProjectM.GameObjectLookupConversionSystem gameObjectLookup = this.gameObjectLookup
		    ProjectM.NetherSpawnPositionConversionSystem <>4__this2 = this.<>4__this
		    UnityEngine.GameObject terrain = gameObjectLookup.Terrain

		    Unity.Entities.Entity primaryEntity2 = <>4__this2.GetPrimaryEntity(terrain) //(Object uobject)
		    ProjectM.NetherSpawnPositionConversionSystem <>4__this3 = this.<>4__this

		    Unity.Entities.Entity sceneSectionEntity = <>4__this3.GetSceneSectionEntity(primaryEntity) //(Entity entity)
		    ProjectM.GameObjectLookupConversionSystem gameObjectLookup2 = this.gameObjectLookup
		    ProjectM.NetherSpawnPositionConversionSystem <>4__this4 = this.<>4__this

		    ProjectM.ConversionUtilities.DestroyEntityAndChildren(<>4__this4, gameObjectLookup2, transform) //(GameObjectConversionSystem conversionSystem, GameObjectLookupConversionSystem gameObjectLookup, Transform transform)

		    System.Int32 guidHash = prefabGuidComponent.GuidHash
		    ProjectM.NetherSpawnPositionConversionSystem <>4__this5 = this.<>4__this

		    Unity.Entities.EntityManager dstEntityManager = <>4__this5.DstEntityManager

		    ProjectM.NetherSpawnPositionConversionSystem.AddSpawnPosition()
		    ProjectM.NetherSpawnPositionConversionSystem <>4__this6 = this.<>4__this

		    Unity.Entities.EntityManager dstEntityManager2 = <>4__this6.DstEntityManager

		    ProjectM.NetherSpawnPositionConversionSystem.AddSpawnPosition()
		endif
        
		return

		INSN_1811EEE59:

		System.String name = .name

		System.String string = System.String.Concat("BUG! Missing StaticTransformIndex for NetherSpawnPositionAuthoring ", name) //(String str0, String str1)

		UnityEngine.Debug.LogError(string) //(Object message)
		throw new System.NullReferenceException()


