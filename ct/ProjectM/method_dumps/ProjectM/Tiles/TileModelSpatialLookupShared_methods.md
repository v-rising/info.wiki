Type: TileModelSpatialLookupShared


	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileModelSpatialLookupShared
	static Unity.Collections.NativeList`1<Unity.Entities.Entity> GetEntities(ProjectM.BoundsMinMax& bounds, ProjectM.TileType tileTypes, ProjectM.Tiles.SpatialLookupParams& lookupParams, Unity.Collections.Allocator allocator)
		ulong local4 = 0

		..ctor()

		ProjectM.Tiles.TileModelSpatialLookupShared.GetEntities()
		bounds.Min = local4
		return bounds



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileModelSpatialLookupShared
	static System.Void GetEntities(ProjectM.BoundsMinMax& bounds, ProjectM.TileType tileTypes, ProjectM.Tiles.SpatialLookupParams& lookupParams, Unity.Collections.NativeList`1<Unity.Entities.Entity> result, Unity.Collections.Allocator allocator)
		. = 18446744073709551614
		ulong local5 = 0
		ulong local6 = 0
		System.Int32 4 = 4

		..ctor()
		ulong local8 = 0

		ProjectM.Tiles.TileModelSpatialLookupShared.GetOverlappingCells()

		System.Int32 local9 = .Length

		if (local6 < local9)

		    ProjectM.Tiles.TileModelSpatialCell local10 = .Item
		    System.Int32 local11 = local10.Union
		    System.Int32 local13 = local10.Union

		    System.Boolean local14 = .ContainsKey(local13) //(TKey key)

		    if (local14 != False)

		        Unity.Collections.NativeMultiHashMap`2/Enumerator<TKey,TValue> local16 = .GetValuesForKey()
		          = local16.



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileModelSpatialLookupShared
	static System.Void GetEntitiesInCells(ProjectM.BoundsMinMax bounds, Unity.Collections.NativeMultiHashMap`2<ProjectM.Tiles.TileModelSpatialCell,Unity.Entities.Entity> lookupMap, Unity.Collections.NativeList`1<Unity.Entities.Entity> result, Unity.Collections.Allocator allocator)
		. = 18446744073709551614
		System.Int32 local4 = allocator.value__
		ulong local5 = 0
		ulong local6 = 0
		System.Int32 4 = 4

		..ctor()
		ulong local8 = 0

		ProjectM.Tiles.TileModelSpatialLookupShared.GetOverlappingCells()

		System.Int32 local9 = .Length

		if (local6 < local9)

		    ProjectM.Tiles.TileModelSpatialCell local10 = .Item
		    System.Int32 local11 = local10.Union
		    System.Int32 local12 = local10.Union

		    System.Boolean local13 = lookupMap.ContainsKey()

		    if (local13 != False)

		        Unity.Collections.NativeMultiHashMap`2/Enumerator<TKey,TValue> local14 = .GetValuesForKey(lookupMap) //(TKey key)
		          = local14.



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileModelSpatialLookupShared
	static System.Void GetOverlappingCells(ProjectM.BoundsMinMax bounds, Unity.Collections.NativeList`1<ProjectM.Tiles.TileModelSpatialCell> cells)
		ulong local2 = 0

		System.Boolean isEmpty = bounds.IsEmpty()

		if (isEmpty == False)
		    //Looks like there should be an integer division here but the divisor couldn't be resolved.
		    local8 += local8
		    System.UInt64 local10 = (System.UInt64) local6 / 40
		    local10 += local10
		    //Looks like there should be an integer division here but the divisor couldn't be resolved.
		    System.UInt64 local14 = (System.UInt64) constant8 / 40
		    local13 += local13
		    local14 += local14

		    cells.Add()
		    bounds += 1

		    if (local14 > local13)
		        local8 += 1

		        if (local14 > local13)
		        endif
                
		        return


