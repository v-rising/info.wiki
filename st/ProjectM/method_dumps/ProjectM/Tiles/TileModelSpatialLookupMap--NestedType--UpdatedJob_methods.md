Type: UpdatedJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileModelSpatialLookupMap/UpdatedJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		. = 18446744073709551614
		ulong local4 = 0
		ulong local5 = 0
		ulong local6 = 0
		System.Int32 constant22 = 1
		ulong local7 = 0

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("UpdateHashMapValue", {'constant22' (constant value of type System.UInt16)}, local6, local7) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		System.Int32 4 = 4
		System.Int32 2 = 2

		..ctor(4, 2) //(Int32 initialCapacity, Allocator allocator)
		ulong local9 = 0
		System.Int32 4 = 4
		System.Int32 2 = 2

		..ctor(4, 2) //(Int32 initialCapacity, Allocator allocator)

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .GetNativeArray()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.TilePosition> tilePositionType = this.TilePositionType

		Unity.Collections.NativeArray`1<ProjectM.TilePosition> nativeArray2 = .GetNativeArray<ProjectM.TilePosition>()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.TileModelSpatialData> spatialDataType = this.SpatialDataType

		Unity.Collections.NativeArray`1<ProjectM.TileModelSpatialData> nativeArray3 = .GetNativeArray<ProjectM.TileModelSpatialData>()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.TileBounds> tileBoundsType = this.TileBoundsType

		Unity.Collections.NativeArray`1<ProjectM.TileBounds> nativeArray4 = .GetNativeArray<ProjectM.TileBounds>()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.TileData> tileDataType = this.TileDataType

		Unity.Collections.NativeArray`1<ProjectM.TileData> nativeArray5 = .GetNativeArray<ProjectM.TileData>()

		while (local5 < )
		    System.Int32 0 = 0

		    ..ctor()

		    System.Boolean boolean = .Equals()

		    if (boolean == False)
		        local5 += local5

		        ProjectM.TileBlob value = .Value

		        ProjectM.BoundsMinMax boundsMinMax = ProjectM.TileBounds.LocalToWorldBounds()

		        ProjectM.TileBlob value2 = .Value
		        ProjectM.TileType tileTypes = value2.TileTypes

		        ProjectM.TileBlob value3 = .Value
		        ProjectM.TileType tileTypes2 = value3.TileTypes

		        .Clear()

		        .Clear()

		        ProjectM.Tiles.TileModelSpatialLookupShared.GetOverlappingCells()

		        ProjectM.Tiles.TileModelSpatialLookupShared.GetOverlappingCells(local4, local9) //(BoundsMinMax bounds, NativeList`1 cells)

		        Unity.Collections.NativeArray`1<T> nativeArray6 = .AsArray()

		        Unity.Collections.NativeArray`1<T> nativeArray7 = Unity.Collections.NativeList`1.op_Implicit()

		        System.Boolean boolean2 = Unity.Collections.NativeArrayExtensions.ArraysEqual<ProjectM.Tiles.TileModelSpatialCell>()

		        if (boolean2 != False)

		            System.Int32 length = .Length

		            if (local5 >= length)
                        goto INSN_1847D976E
                    endif

		            ProjectM.Tiles.TileModelSpatialCell item = .Item
		            System.Int32 local50 = item.Union

		            System.Boolean boolean3 = .TryGetFirstValue(local50, local4, local4) //(TKey key, TValue& item, NativeMultiHashMapIterator`1& it)

		            while (boolean3 != False)

		                System.Boolean boolean4 = .Equals()

		                if (boolean4 == False)

		                    System.Boolean boolean5 = .TryGetNextValue(local4, local4) //(TValue& item, NativeMultiHashMapIterator`1& it)
		                endwhile
                        
		                goto INSN_1847D9664
                        

		                System.Boolean boolean6 = .SetValue()

		                INSN_1847D9664:
		                local5 += 1
		            endif
                    

		            System.Int32 length2 = .Length

		            if (local5 >= length2)
                        goto INSN_1847D96EF
                    endif

		            ProjectM.Tiles.TileModelSpatialCell item2 = .Item
		            Unity.Collections.NativeMultiHashMap`2<ProjectM.Tiles.TileModelSpatialCell,ProjectM.Tiles.TileModelSpatialEntity> lookupMap = this.LookupMap
		            System.Int32 local59 = item2.Union

		            Unity.Collections.NativeHashMapExtensions.Remove<ProjectM.Tiles.TileModelSpatialCell, ProjectM.Tiles.TileModelSpatialEntity>()
		            local5 += 1

		            INSN_1847D96EF:

		            System.Int32 length3 = .Length

		            if (local5 >= length3)
                        goto INSN_1847D9776
                    endif

		            ProjectM.Tiles.TileModelSpatialCell item3 = .Item
		            System.Int32 local62 = item3.Union

		            .Add()
		            local5 += 1

		            INSN_1847D976E:

		            INSN_1847D9776:
		            System.Int32 0 = 0
		            local18. = local15
		        endif
                
		        local5 += 1
		    endwhile
            
		    local5 += 1

		    .Dispose()

		    if (constant122 != 0)
                goto INSN_1847D9853
            endif

		    if (local5 == 0)
                goto INSN_1847D97FD
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 659)
                goto INSN_1847D97FD
            endif

		    INSN_1847D97FD:

		    .Dispose()

		    if (constant129 != 0)
                goto INSN_1847D985E
            endif
		    return

		    INSN_1847D9853:

		    INSN_1847D985E:


