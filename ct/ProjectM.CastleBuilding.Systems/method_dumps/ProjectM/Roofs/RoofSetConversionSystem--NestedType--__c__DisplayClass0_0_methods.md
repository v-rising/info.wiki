Type: <>c__DisplayClass0_0


	Generated Pseudocode:

	Declaring Type: ProjectM.Roofs.RoofSetConversionSystem/<>c__DisplayClass0_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Roofs.RoofSetConversionSystem/<>c__DisplayClass0_0
	System.Void <OnUpdate>b__0(Unity.Entities.Entity entity, ProjectM.Roofs.RoofCategoryAuthoring category)
		ulong local3 = 0
		System.Collections.Generic.Dictionary`2<ProjectM.Roofs.RoofCategoryType,ProjectM.Roofs.RoofCategoryAuthoring> roofCategories = this.roofCategories
		ProjectM.Roofs.RoofCategoryType roofCategory = category.RoofCategory

		System.Boolean boolean = roofCategories.TryGetValue(roofCategory, local3) //(TKey key, TValue& value)

		if (boolean == False)
		    System.Collections.Generic.Dictionary`2<ProjectM.Roofs.RoofCategoryType,ProjectM.Roofs.RoofCategoryAuthoring> roofCategories2 = this.roofCategories
		    throw new System.NullReferenceException()
		    System.Collections.Generic.Dictionary`2<ProjectM.Roofs.RoofCategoryType,System.Collections.Generic.List`1<ProjectM.Roofs.RoofTileAuthoring>> roofTiles = this.roofTiles
		    System.Collections.Generic.List`1<ProjectM.Roofs.RoofTileAuthoring> list = new System.Collections.Generic.List`1<ProjectM.Roofs.RoofTileAuthoring>()

		    list..ctor()
		    throw new System.NullReferenceException()
		    return
		endif
        
		ProjectM.Roofs.RoofCategoryType roofCategory2 = category.RoofCategory

		System.String name = category.name

		System.String name2 = local3.name

		System.String string = System.String.Format("Double RoofCategory prefabs for category {0}. First: {1}, Other: {2}", roofCategory2, name, name2) //(String format, Object arg0, Object arg1, Object arg2)

		UnityEngine.Debug.LogError(string) //(Object message)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Roofs.RoofSetConversionSystem/<>c__DisplayClass0_0
	System.Void <OnUpdate>b__1(Unity.Entities.Entity entity, ProjectM.Roofs.RoofTileAuthoring roofTile)
		System.Collections.Generic.Dictionary`2<ProjectM.Roofs.RoofCategoryType,System.Collections.Generic.List`1<ProjectM.Roofs.RoofTileAuthoring>> roofTiles = this.roofTiles

		System.Boolean boolean = roofTiles.TryGetValue()

		if (boolean != False)

		    local3.Add(roofTile) //(T item)
		    return
		endif
        
		ProjectM.Roofs.RoofCategoryType roofCategory = roofTile.RoofCategory

		System.String name = roofTile.name

		System.String string = System.String.Format("RoofCategory {0} has prefabs, but no main category prefab. RoofTile Prefab: {1}", roofCategory, name) //(String format, Object arg0, Object arg1)

		UnityEngine.Debug.LogError(string) //(Object message)
		return
		throw new System.NullReferenceException()


