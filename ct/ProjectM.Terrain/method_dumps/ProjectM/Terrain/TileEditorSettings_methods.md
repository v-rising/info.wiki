Type: TileEditorSettings


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TileEditorSettings
	System.Boolean TryGetTileType(System.String tileType, ProjectM.Terrain.TileEditorSettings/TileTypeConfig& baseTile)
		ProjectM.Terrain.TileEditorSettings/<>c__DisplayClass2_0 enumeratorInstance = new ProjectM.Terrain.TileEditorSettings/<>c__DisplayClass2_0()

		enumeratorInstance..ctor()
		enumeratorInstance.tileType = tileType

		if (this.TileTypeConfigs != 0)
		    System.String tileType = enumeratorInstance.tileType

		    [instruction error - managed method being called is null]

		    if (enumeratorInstance == 0)
		        System.Collections.Generic.List`1<ProjectM.Terrain.TileEditorSettings/TileTypeConfig> tileTypeConfigs = this.TileTypeConfigs
		        System.Func`2<ProjectM.Terrain.TileEditorSettings/TileTypeConfig,System.Boolean> func = new System.Func`2<ProjectM.Terrain.TileEditorSettings/TileTypeConfig,System.Boolean>()

		        func..ctor(enumeratorInstance, {'<TryGetTileType>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		        System.Collections.Generic.IEnumerable`1<ProjectM.Terrain.TileEditorSettings/TileTypeConfig> iEnumerable = System.Linq.Enumerable.Where<ProjectM.Terrain.TileEditorSettings/TileTypeConfig>(tileTypeConfigs, func) //(IEnumerable`1 source, Func`2 predicate)

		        System.Boolean boolean = System.Linq.Enumerable.Any<ProjectM.Terrain.TileEditorSettings/TileTypeConfig>(iEnumerable) //(IEnumerable`1 source)

		        if (boolean != False)

		            ProjectM.Terrain.TileEditorSettings/TileTypeConfig tileTypeConfig = System.Linq.Enumerable.First<ProjectM.Terrain.TileEditorSettings/TileTypeConfig>()
		            baseTile.EditorColor = constant24
		            return True
		        endif
                
		        ulong local13 = 0
		        baseTile.EditorColor = local13
		        baseTile. = local13
		        baseTile.TileType = local13
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TileEditorSettings
	System.Void .ctor()

		base..ctor()
		return


