Type: WorldRoadGraphBuilder


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldRoadGraphBuilder
	static ProjectM.Terrain.WorldRoadGraph BuildWorldRoadGraph(Unity.Collections.NativeArray`1<ProjectM.Terrain.WorldRoadGraphBuilder/ChunkRoadGraphInput> chunkGraphs, Unity.Collections.Allocator tempAllocator)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0

		ProjectM.Terrain.WorldRoadGraphBuilder/BuilderData builderData = ProjectM.Terrain.WorldRoadGraphBuilder/BuilderData.Allocate()
		Unity.Collections.NativeList`1<ProjectM.Terrain.WorldRoadGraphBuilder/BuilderData_BusStop> busStops = builderData.BusStops
		Unity.Collections.NativeList`1<System.Int32> neighbourBindings = builderData.NeighbourBindings
		Unity.Collections.NativeHashMap`2<ProjectM.Terrain.WorldRoadGraphBuilder/EdgeNodeKey,System.Int32> edgeNodes = builderData.EdgeNodes
		  = tempAllocator.

		if (constant35 > 0)
		    //UNKNOWN CLASS OFFSET READ HERE

		    System.Boolean isCreated = .IsCreated

		    if (isCreated != False)

		        ProjectM.Terrain.ChunkRoadGraphBlob value = .Value

		        [instruction error - managed method being called is null]
		        Unity.Entities.BlobArray`1<ProjectM.Terrain.ChunkRoadGraphBlob/BusStopNode> busStops2 = value.BusStops
		          = value.
		          = value.

		        System.Int32 length = .Length

		        if ( > local3)

		            ProjectM.Terrain.ChunkRoadGraphBlob/Node item = value.Item
		            System.Boolean local20 = item.NodeType == constant51

		            System.Int32 length2 = .Length
		              = item.

		            Unity.Mathematics.float4 float4 = Unity.Mathematics.math.mul()

		            Unity.Mathematics.quaternion rotation = MathExtensions.GetRotation()
		            Unity.Mathematics.quaternion rotation2 = item.Rotation

		            Unity.Mathematics.quaternion quaternion = Unity.Mathematics.math.mul()
		            System.Single waitDuration = item.WaitDuration
		            ProjectM.Terrain.RoadType nodeRoadType = item.NodeRoadType

		            .Add(local2) //(T& value)

		            if ( > local3)

		                System.UInt16 item2 = .Item
		                 += length

		                .Add()
		                local3 += 1
		            endif
                    

		            if (item.NodeType != constant74)
                        goto INSN_1827EAD9E
                    endif

		            .Add()

		            INSN_1827EAD9E:
		            local3 += 1
		        endif
                

		        if ( <= local3)
                    goto INSN_1827EB211
                endif

		        ProjectM.Terrain.ChunkRoadGraphBlob/EdgeNode item3 = .Item
		        System.UInt16 nodeIndex = item3.NodeIndex

		        ProjectM.Terrain.ChunkRoadGraphBlob/Node item4 = value.Item

		        ProjectM.Terrain.ChunkEdge chunkEdge = ProjectM.Terrain.ChunkEdgeUtilities.RotateChunkEdgeToWorldSpace()
		        System.UInt16 nodeIndex2 = item3.NodeIndex
		        nodeIndex2 += length
		          = item3.

		        .set_Item()

		        if (chunkEdge != constant85)
                    goto INSN_1827EAEC9
                endif
		        neighbourBindings -= local3

		        [instruction error - managed method being called is null]

		        INSN_1827EAEC9:

		        if (chunkEdge != constant87)
                    goto INSN_1827EAF28
                endif
		        neighbourBindings += local3

		        [instruction error - managed method being called is null]

		        INSN_1827EAF28:

		        if (chunkEdge != constant89)
                    goto INSN_1827EAF81
                endif
		        neighbourBindings -= local49

		        [instruction error - managed method being called is null]

		        INSN_1827EAF81:

		        if (chunkEdge != constant91)
                    goto INSN_1827EAFE2
                endif
		        neighbourBindings += 1
		        neighbourBindings += local52

		        [instruction error - managed method being called is null]

		        INSN_1827EAFE2:

		        System.Boolean boolean = .TryGetValue()

		        if (boolean == False)
                    goto INSN_1827EB200
                endif

		        T item5 = .Item
		          = .
		          = .
		          = .
		         += constant100

		        .set_Item()

		        T item6 = .Item
		          = .
		          = .
		          = .
		         += constant106

		        .set_Item()

		        .set_Item()

		        .set_Item()

		        INSN_1827EB200:
		        local3 += 1

		        INSN_1827EB211:

		        if ( <= local3)
                    goto INSN_1827EB27F
                endif

		        ProjectM.Terrain.ChunkRoadGraphBlob/BusStopNode item7 = .Item
		        System.UInt16 nodeIndex3 = item7.NodeIndex
		        nodeIndex3 += length

		        .Add()
		        local3 += 1
		    endif
            

		    if (local3 == )
		    endif
            

		    ..ctor()

		    ProjectM.Terrain.WorldRoadGraphBlob worldRoadGraphBlob = .ConstructRoot<ProjectM.Terrain.WorldRoadGraphBlob>()

		    System.Int32 length3 = .Length

		    Unity.Entities.BlobBuilderArray`1<ProjectM.Terrain.WorldRoadGraphBlob/Node> blobBuilderArray = .Allocate<ProjectM.Terrain.WorldRoadGraphBlob/Node>()

		    while (local3 < )

		        T item8 = .Item
		          = .
		          = .

		        ProjectM.Terrain.WorldRoadGraphBlob/Node item9 = .Item
		        Unity.Collections.LowLevel.Unsafe.UnsafeHashMap`2<TKey,TValue> local75 = edgeNodes.m_HashMapData

		        Unity.Entities.BlobBuilderArray`1<ProjectM.Terrain.WorldRoadGraphBlob/Neighbour> blobBuilderArray2 = .Allocate<ProjectM.Terrain.WorldRoadGraphBlob/Neighbour>()

		        while (local3 < edgeNodes)
		            edgeNodes += local3

		            System.Int32 item10 = .Item

		            if (item10 != -1)

		                T item11 = .Item
		                  = .
		                  = .

		                ProjectM.Terrain.WorldRoadGraphBlob/Neighbour item12 = .Item
		                item12.NodeIndex = item10
		                item12.WorldPos.z = 0

		                ProjectM.Terrain.RoadType edgeType = ProjectM.Terrain.RoadTypeAsset.GetEdgeType()
		                item12.RoadType = edgeType
		                ulong local84 = 0
		                item12.Distance = local84
		                local3 += 1
		            endwhile
                    
		            goto INSN_1827EB58C
                    

		            ProjectM.Terrain.WorldRoadGraphBlob/Neighbour item13 = .Item
		            ulong local86 = 0
		            item13.WorldPos = local86
		            item13.WorldPos.z = local86
		            item13.Distance = local3
		            local3 += 1

		            INSN_1827EB58C:
		            item9. = 0
		            item9.Rotation = 0
		            item9.PatrolWaitDuration = item8
		            local3 += 1
		        endwhile
                

		        Unity.Entities.BlobAssetReference`1<ProjectM.Terrain.WorldRoadGraphBlob> blobAssetReference = .CreateBlobAssetReference<ProjectM.Terrain.WorldRoadGraphBlob>()

		        System.Int32 length4 = .Length
		        ulong local90 = 0
		        System.Int32 4 = 4

		        ..ctor(length4, 4) //(Int32 capacity, Allocator allocator)

		        System.Int32 length5 = .Length

		        if (local3 >= length5)
                    goto INSN_1827EB6B4
                endif

		        T item14 = .Item
		          = .

		        .set_Item()
		        local3 += 1

		        INSN_1827EB6B4:

		        .Dispose()

		        .Dispose()

		        if (local96 != 0)
                    goto INSN_1827EB772
                endif
		        return constant191

		        INSN_1827EB772:


