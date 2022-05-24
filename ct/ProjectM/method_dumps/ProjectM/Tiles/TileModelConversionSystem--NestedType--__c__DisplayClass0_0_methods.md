Type: <>c__DisplayClass0_0


	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileModelConversionSystem/<>c__DisplayClass0_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileModelConversionSystem/<>c__DisplayClass0_0
	System.Void <OnUpdate>b__0(ProjectM.Tiles.TileModelComponent tileModelComponent, ProjectM.PrefabGuidComponent prefabGuidComponent)

		if (constant1 == 0)
		endif
        
		ProjectM.Tiles.TileModelConversionSystem <>4__this = this.<>4__this

		Unity.Entities.Entity primaryEntity = <>4__this.GetPrimaryEntity(tileModelComponent) //(Component component)

		System.Int32 guidHash = prefabGuidComponent.GuidHash
		ProjectM.Tiles.TileModelConversionSystem <>4__this2 = this.<>4__this

		Unity.Entities.EntityManager dstEntityManager = <>4__this2.DstEntityManager

		System.Boolean boolean = .Exists(primaryEntity) //(Entity entity)

		if (boolean == False)
            goto INSN_181D05C34
        endif
		ProjectM.Tiles.TileModelConversionSystem <>4__this3 = this.<>4__this
		System.Collections.Generic.Dictionary`2<ProjectM.PrefabGUID,ProjectM.TileData> tileDataBlobCache = this.tileDataBlobCache

		ProjectM.TileData orCacheTileData = <>4__this3.GetOrCacheTileData()
		ProjectM.Tiles.TileModelConversionSystem <>4__this4 = this.<>4__this

		Unity.Entities.EntityManager dstEntityManager2 = <>4__this4.DstEntityManager

		ProjectM.Tiles.TileModelConversionSystem.AddTileDataEntityComponents(dstEntityManager2, primaryEntity, orCacheTileData) //(EntityManager entityManager, Entity entity, TileData tileData)
		return

		INSN_181D05C34:

		System.String string = tileModelComponent.ToString()

		System.String name = tileModelComponent.name

		System.String string2 = System.String.Concat("Entity does not exist for unity object ", string, ", ", name) //(String str0, String str1, String str2, String str3)

		UnityEngine.Debug.LogError(string2) //(Object message)
		throw new System.NullReferenceException()


