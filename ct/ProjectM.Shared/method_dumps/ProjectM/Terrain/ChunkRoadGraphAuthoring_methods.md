Type: ChunkRoadGraphAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkRoadGraphAuthoring
	static Unity.Collections.NativeHashMap`2<System.Byte,ProjectM.Terrain.RoadTypeSettings> GetRoadTypeSettings(ProjectM.Terrain.SerializedChunkRoadGraph serializedGraph, Unity.Collections.Allocator allocator)
		ulong local2 = 0
		System.Int32 10 = 10

		..ctor()
		ulong local3 = 0
		System.Int32 32 = 32
		  = allocator.

		if (local3 < constant14)
		    ulong local4 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()

		    System.Boolean boolean = .ContainsKey()

		    if (boolean == False)

		        .set_Item()
		    endif
            
		    local3 += 1
		     += 8
		endif
        
		serializedGraph. = local2
		return serializedGraph
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkRoadGraphAuthoring
	static ProjectM.Terrain.ChunkRoadGraph ConvertBlobAsset(ProjectM.Terrain.SerializedChunkRoadGraph serializedGraph, Unity.Collections.Allocator tempAllocator)
		. = 18446744073709551614
		System.Int32 local2 = tempAllocator.value__
		ulong local3 = 0
		ulong local4 = 0
		System.Collections.Generic.List`1<ProjectM.Terrain.SerializableChunkRoadNode> nodes = serializedGraph.Nodes
		System.Int32 _size = nodes._size
		System.Boolean local7 = _size < 0xFFFF

		UnityEngine.Debug.Assert(local7) //(Boolean condition)

		..ctor()

		ProjectM.Terrain.ChunkRoadGraphBlob chunkRoadGraphBlob = .ConstructRoot<ProjectM.Terrain.ChunkRoadGraphBlob>()
		System.Collections.Generic.List`1<ProjectM.Terrain.SerializableChunkRoadNode> nodes2 = serializedGraph.Nodes
		System.Int32 _size2 = nodes2._size

		Unity.Entities.BlobBuilderArray`1<ProjectM.Terrain.ChunkRoadGraphBlob/Node> blobBuilderArray = .Allocate<ProjectM.Terrain.ChunkRoadGraphBlob/Node>()

		if (local4 < _size2)
		    System.Collections.Generic.List`1<ProjectM.Terrain.SerializableChunkRoadNode> nodes3 = serializedGraph.Nodes
		    ulong local18 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = nodes3._items
		    T t = _items[local4]

		    ProjectM.Terrain.ChunkRoadGraphBlob/Node item = .Item
		      = .
		      = local4.

		    Unity.Entities.BlobBuilderArray`1<System.UInt16> blobBuilderArray2 = .Allocate<System.UInt16>()
		    ulong local25 = 0
		      = .

		    if (local25 < )

		        System.UInt16 item2 = .Item
		          = .
		        item2.m_value = item2
		        local25 += 1
		    endif
            
		      = .
		    item.NodeType = local25
		      = .
		      = local25.
		    item.NodeRoadType = local25
		      = .

		    [instruction error - managed method being called is null]
		      = local25.
		    item. = local25
		      = .
		    item.Rotation = constant44
		      = .
		    ulong local29 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Inequality(local25, local29) //(Object x, Object y)

		    if (boolean == False)
                goto INSN_182D1DA93
            endif
		      = .
		      = boolean.

		    INSN_182D1DA93:
		    ulong local31 = 0
		    item.WaitDuration = local31
		      = .

		    if (boolean == True)
                goto INSN_182D1DAC8
            endif

		    if (boolean != True)
                goto INSN_182D1DACF
            endif
		    local4 += 1
		    local4 += 1

		    INSN_182D1DAC8:

		    INSN_182D1DACF:
		    local4 += 1
		endif
        

		Unity.Entities.BlobBuilderArray`1<ProjectM.Terrain.ChunkRoadGraphBlob/EdgeNode> blobBuilderArray3 = .Allocate<ProjectM.Terrain.ChunkRoadGraphBlob/EdgeNode>()
		ulong local35 = 0

		if (local35 >= _size2)
            goto INSN_182D1DB8C
        endif
		System.Collections.Generic.List`1<ProjectM.Terrain.SerializableChunkRoadNode> nodes4 = serializedGraph.Nodes
		ulong local37 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items2 = nodes4._items
		T t2 = _items2[local35]

		if ( != 1)
            goto INSN_182D1DB87
        endif

		ProjectM.Terrain.ChunkRoadGraphBlob/EdgeNode item3 = .Item
		  = .
		item3.NodeId = local34
		item3.NodeIndex = local35
		local35 += 1

		INSN_182D1DB87:
		local35 += 1

		INSN_182D1DB8C:

		Unity.Entities.BlobBuilderArray`1<ProjectM.Terrain.ChunkRoadGraphBlob/BusStopNode> blobBuilderArray4 = .Allocate<ProjectM.Terrain.ChunkRoadGraphBlob/BusStopNode>()

		if (local35 >= _size2)
            goto INSN_182D1DC3C
        endif
		System.Collections.Generic.List`1<ProjectM.Terrain.SerializableChunkRoadNode> nodes5 = serializedGraph.Nodes
		ulong local45 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items3 = nodes5._items
		T t3 = _items3[local35]

		if ( != 2)
            goto INSN_182D1DC37
        endif

		ProjectM.Terrain.ChunkRoadGraphBlob/BusStopNode item4 = .Item
		  = .
		item4.Guid = constant77
		item4.NodeIndex = local35
		local35 += 1

		INSN_182D1DC37:
		local35 += 1

		INSN_182D1DC3C:

		Unity.Entities.BlobAssetReference`1<ProjectM.Terrain.ChunkRoadGraphBlob> blobAssetReference = .CreateBlobAssetReference<ProjectM.Terrain.ChunkRoadGraphBlob>()

		.Dispose()

		if (local51 != 0)
            goto INSN_182D1DCFB
        endif
		return blobAssetReference
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_182D1DCFB:


