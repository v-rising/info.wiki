Type: TileTypeLookup


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TileTypeLookup
	System.UInt16 get_IdCount()
		  = this.
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TileTypeLookup
	System.Void .ctor(System.Collections.Generic.List`1<ProjectM.Terrain.PersistentTileType> persistentTileTypeByIndex, Unity.Collections.Allocator allocator)
		System.Int32 local3 = allocator.value__
		ulong local4 = 0

		..ctor()
		ulong local7 = 0
		this.PersistentTileTypeByIndex = local4

		..ctor()
		ulong local9 = 0
		this.TypeToIndex = local7
		System.Int32 _size = persistentTileTypeByIndex._size

		if (local9 < _size)
		    ulong local11 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = persistentTileTypeByIndex._items
		    System.Int32 0 = 0
		    T t = _items[]

		    ProjectM.Terrain.BlockCornerConfiguration blockCornerConfiguration = .ToCornerConfig()
		    System.Int32 level = blockCornerConfiguration.Level
		    System.Int32 0 = 0

		    .set_Item(local7, local9) //(TKey key, TValue value)
		    local9 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TileTypeLookup
	System.Void Dispose()
		throw new System.MissingMethodException()

		.Dispose()
		return


