Type: <>c__DisplayClass1_0


	Generated Pseudocode:

	Declaring Type: ProjectM.ChunkPortalConversionSystem/<>c__DisplayClass1_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ChunkPortalConversionSystem/<>c__DisplayClass1_0
	System.Void <OnUpdate>b__0(Unity.Entities.Entity entity, ProjectM.ChunkPortalAuthoring portalComponent, ProjectM.PrefabGuidComponent prefabGuidComponent)
		ulong local4 = 0

		UnityEngine.GameObject gameObject = prefabGuidComponent.gameObject

		UnityEngine.SceneManagement.Scene scene = gameObject.scene

		System.String path = .path

		if (path != 0)
		    ProjectM.StaticTransformIndexConversion transformIndexingConversion = this.transformIndexingConversion

		    UnityEngine.GameObject gameObject2 = prefabGuidComponent.gameObject

		    System.Boolean boolean = transformIndexingConversion.TryGetStaticTransformIndex(gameObject2, local4) //(GameObject gameObject, StaticTransformIndex& transformIndex)

		    if (boolean == False)
                goto INSN_182B2003C
            endif

		    UnityEngine.Transform transform = portalComponent.transform
		    ProjectM.ChunkPortalConversionSystem <>4__this = this.<>4__this

		    Unity.Entities.Entity primaryEntity = <>4__this.GetPrimaryEntity(portalComponent) //(Component component)
		    ProjectM.GameObjectLookupConversionSystem gameObjectLookup = this.gameObjectLookup
		    ProjectM.ChunkPortalConversionSystem <>4__this2 = this.<>4__this
		    UnityEngine.GameObject terrain = gameObjectLookup.Terrain

		    Unity.Entities.Entity primaryEntity2 = <>4__this2.GetPrimaryEntity(terrain) //(Object uobject)
		    ProjectM.ChunkPortalConversionSystem <>4__this3 = this.<>4__this

		    Unity.Entities.Entity sceneSectionEntity = <>4__this3.GetSceneSectionEntity(primaryEntity) //(Entity entity)
		    ProjectM.GameObjectLookupConversionSystem gameObjectLookup2 = this.gameObjectLookup
		    ProjectM.ChunkPortalConversionSystem <>4__this4 = this.<>4__this

		    ProjectM.ConversionUtilities.DestroyEntityAndChildren(<>4__this4, gameObjectLookup2, transform) //(GameObjectConversionSystem conversionSystem, GameObjectLookupConversionSystem gameObjectLookup, Transform transform)
		    System.Int32 chunkPortalIndex = portalComponent.ChunkPortalIndex

		    if (chunkPortalIndex >= 4)
                goto INSN_182B1FFC2
            endif

		    System.Int32 guidHash = prefabGuidComponent.GuidHash
		    ProjectM.ChunkPortalConversionSystem <>4__this5 = this.<>4__this

		    Unity.Entities.EntityManager dstEntityManager = <>4__this5.DstEntityManager

		    ProjectM.ChunkPortalConversionSystem.AddPortal()
		    ProjectM.ChunkPortalConversionSystem <>4__this6 = this.<>4__this

		    Unity.Entities.EntityManager dstEntityManager2 = <>4__this6.DstEntityManager

		    ProjectM.ChunkPortalConversionSystem.AddPortal()
		endif
        
		return

		INSN_182B1FFC2:

		System.String string = System.String.Format("Portal Component with index {0} has a too large portal index! We unly support {1} portals for now!", path, local46) //(String format, Object arg0, Object arg1)

		UnityEngine.Debug.LogError(string, portalComponent) //(Object message, Object context)

		INSN_182B2003C:

		System.String name = prefabGuidComponent.name

		System.String string2 = System.String.Concat("BUG! Missing StaticTransformIndex for ChunkPortalAuthoring ", name) //(String str0, String str1)

		UnityEngine.Debug.LogError(string2) //(Object message)
		throw new System.NullReferenceException()


