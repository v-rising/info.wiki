Type: <>c__DisplayClass15_0


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FullBlocksetDefinition/<>c__DisplayClass15_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FullBlocksetDefinition/<>c__DisplayClass15_0
	System.Boolean <Create>b__0(ProjectM.Terrain.PersistentTileType x)

		if (constant1 != 1)
		    ulong local2 = 0
		    return local2
		endif
        
		ProjectM.Terrain.BlockSetData blockSet = this.blockSet
		ProjectM.Terrain.BlocksetTileWithLevel defaultTileType = blockSet.DefaultTileType

		System.Boolean boolean = .Equals(defaultTileType) //(BlocksetTileWithLevel other)
		return boolean
		throw new System.NullReferenceException()


