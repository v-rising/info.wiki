Type: BlockSetData


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BlockSetData
	System.UInt16 get_BlockTypeCount()
		System.Collections.Generic.List`1<ProjectM.Terrain.PersistentTileType> persistentTilesByIndex = this.PersistentTilesByIndex

		if (persistentTilesByIndex != 0)
		    System.Int32 _size = persistentTilesByIndex._size
		    return _size
		endif
        
		return persistentTilesByIndex



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BlockSetData
	System.Boolean TryAssertOrFixValidness()
		return True



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BlockSetData
	System.Collections.Generic.List`1<System.String> GetStillImportingAssets()
		System.Collections.Generic.List`1<System.String> list = new System.Collections.Generic.List`1<System.String>()

		list..ctor()
		return list



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BlockSetData
	System.Void UpgradeOutdatedTileTypes()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BlockSetData
	System.Void .ctor()

		base..ctor()
		return


