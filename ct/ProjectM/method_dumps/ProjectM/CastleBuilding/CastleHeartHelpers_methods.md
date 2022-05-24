Type: CastleHeartHelpers


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleHeartHelpers
	static Unity.Collections.NativeList`1<Unity.Entities.Entity> GetConnectedTileModels(Unity.Entities.Entity castleHeart, Unity.Entities.EntityManager entityManager, Unity.Collections.Allocator allocator)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.CastleBuilding.CastleHeartConnection>()
		local5[0] = componentType

		Unity.Entities.EntityQuery entityQuery = .CreateEntityQuery()
		System.Int32 2 = 2

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()

		Unity.Collections.NativeArray`1<ProjectM.CastleBuilding.CastleHeartConnection> nativeArray2 = .ToComponentDataArray<ProjectM.CastleBuilding.CastleHeartConnection>()
		ulong local15 = 0

		..ctor()

		System.Boolean boolean = .HasComponent<ProjectM.CastleBuilding.CastleHeart>()

		if (boolean != False)

		    while (local4 < )
		        System.Int32 0 = 0

		        System.Boolean boolean2 = .TryGetSyncedEntity(local4) //(Entity& entity)

		        if (boolean2 != False)

		            [instruction error - managed method being called is null]

		            if (boolean2 == False)

		                .Add(local4) //(T& value)
		            endif
                    
		            local4 += 1
		        endwhile
                
		        local4 += 1
		    else
		    endif
            
		    throw new System.MissingMethodException()

		    if (local15 != 0)
                goto INSN_1823DCA9B
            endif

		    if (local22 == 0)
                goto INSN_1823DCA07
            endif
		    System.UInt32 local24 = local22 - 1

		    if ( != 192)
                goto INSN_1823DCA07
            endif

		    INSN_1823DCA07:
		    throw new System.MissingMethodException()

		    if (local15 != 0)
                goto INSN_1823DCAA6
            endif

		    if (local22 == 0)
                goto INSN_1823DCA3E
            endif
		    System.UInt32 local26 = local22 - 1

		    if ( != 192)
                goto INSN_1823DCA3E
            endif

		    INSN_1823DCA3E:

		    .Dispose()

		    if (local15 != 0)
                goto INSN_1823DCAB1
            endif
		    return constant52
		    throw new System.NullReferenceException()

		    INSN_1823DCA9B:

		    INSN_1823DCAA6:

		    INSN_1823DCAB1:



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleHeartHelpers
	static System.Int32 GetConnectedCastleFloors(Unity.Entities.Entity castleHeart, Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloor> getCastleFloor, Unity.Collections.Allocator allocator, System.Boolean includeHeart)
		System.Int32 local4 = allocator.value__
		ulong local5 = 0

		..ctor()
		Unity.Entities.LookupCache m_Cache = getCastleFloor.m_Cache

		ProjectM.CastleBuilding.CastleHeartHelpers.FindAllConnectedFloors()

		System.Int32 length = .Length
		System.Int32 local10 = length - 1

		if (includeHeart != False)
		    local10 = length
		endif
        

		.Dispose()
		length = local10
		return length



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleHeartHelpers
	static System.Void FindAllConnectedFloors(Unity.Entities.Entity floorEntity, Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloor> getCastleFloor, Unity.Collections.NativeList`1<Unity.Entities.Entity> result)
		ulong local3 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if ( == 0)

		    System.Boolean boolean = Unity.Collections.NativeArrayExtensions.Contains<Unity.Entities.Entity, Unity.Entities.Entity>()

		    if (boolean == False)

		        result.Add()

		        System.Boolean boolean2 = getCastleFloor.HasComponent()

		        if (boolean2 != False)

		            T item = .Item
		            ulong local9 = 0
		              = .
		              = .
		              = .

		            Unity.Entities.Entity neighbourFloor = .GetNeighbourFloor(local9) //(CardinalDirection direction)
		            Unity.Entities.LookupCache m_Cache = getCastleFloor.m_Cache

		            ProjectM.CastleBuilding.CastleHeartHelpers.FindAllConnectedFloors()
		            local9 += 1
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleHeartHelpers
	static System.Int32 GetConnectedCastleFloorsWithEntityManager(Unity.Entities.Entity castleHeart, Unity.Entities.EntityManager entityManager, Unity.Collections.Allocator allocator, System.Boolean includeHeart)
		System.Int32 local4 = allocator.value__
		ulong local5 = 0

		..ctor()

		ProjectM.CastleBuilding.CastleHeartHelpers.FindAllConnectedFloorsWithEntityManager(castleHeart, entityManager, local5) //(Entity floorEntity, EntityManager entityManager, NativeList`1 result)

		System.Int32 length = .Length
		System.Int32 local8 = length - 1

		if (includeHeart != False)
		    local8 = length
		endif
        

		.Dispose()
		length = local8
		return length



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleHeartHelpers
	static System.Void FindAllConnectedFloorsWithEntityManager(Unity.Entities.Entity floorEntity, Unity.Entities.EntityManager entityManager, Unity.Collections.NativeList`1<Unity.Entities.Entity> result)
		ulong local3 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if ( == 0)

		    System.Boolean boolean = Unity.Collections.NativeArrayExtensions.Contains<Unity.Entities.Entity, Unity.Entities.Entity>()

		    if (boolean == False)

		        result.Add()

		        System.Boolean boolean2 = .HasComponent<ProjectM.CastleBuilding.CastleFloor>()

		        if (boolean2 != False)

		            ProjectM.CastleBuilding.CastleFloor componentData = .GetComponentData<ProjectM.CastleBuilding.CastleFloor>()
		            ulong local9 = 0
		            Unity.Entities.Entity neighbourFloorEast = componentData.NeighbourFloorEast
		            Unity.Entities.Entity neighbourFloorWest = componentData.NeighbourFloorWest
		            Unity.Entities.Entity wallEast = componentData.WallEast

		            Unity.Entities.Entity neighbourFloor = .GetNeighbourFloor(local9) //(CardinalDirection direction)

		            ProjectM.CastleBuilding.CastleHeartHelpers.FindAllConnectedFloorsWithEntityManager()
		            local9 += 1
		        endif
                
		        return


