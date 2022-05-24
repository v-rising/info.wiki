Type: ChunkRoadGraphEditorUtilities


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkRoadGraphEditorUtilities
	static ProjectM.Terrain.SerializedChunkRoadGraph ToSerializedNetwork(ProjectM.Terrain.ChunkRoadGraph_Editor graph, System.String ownerName)
		ulong local3 = 0
		ulong local4 = 0
		ProjectM.Terrain.SerializedChunkRoadGraph serializedChunkRoadGraph = new ProjectM.Terrain.SerializedChunkRoadGraph()

		serializedChunkRoadGraph..ctor()
		System.Collections.Generic.List`1<ProjectM.Terrain.SerializableChunkRoadNode> list = new System.Collections.Generic.List`1<ProjectM.Terrain.SerializableChunkRoadNode>()

		list..ctor()
		serializedChunkRoadGraph.Nodes = list
		System.Collections.Generic.Dictionary`2<ProjectM.Terrain.ChunkRoadNode_Editor,System.Int32> dictionary = new System.Collections.Generic.Dictionary`2<ProjectM.Terrain.ChunkRoadNode_Editor,System.Int32>()

		dictionary..ctor()
		System.Int64 local9 = 32
		System.Collections.Generic.List`1<ProjectM.Terrain.ChunkRoadNode_Editor> nodes = graph.Nodes
		System.Int32 _size = nodes._size

		if (local4 < _size)
		    ulong local12 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = nodes._items
		     local14 = _items[local9]
		    ProjectM.Terrain.SerializableChunkRoadNode serializableChunkRoadNode = new ProjectM.Terrain.SerializableChunkRoadNode()
		    ulong local16 = 0

		    serializableChunkRoadNode..ctor()
		      = .
		    serializableChunkRoadNode.Position.z = serializableChunkRoadNode
		      = .
		    serializableChunkRoadNode.Rotation = 
		      = .
		    serializableChunkRoadNode.WaitDuration = local16
		      = .
		    serializableChunkRoadNode.NodeType = serializableChunkRoadNode
		      = .
		    serializableChunkRoadNode.RoadType = local16
		      = .
		    serializableChunkRoadNode.BusStopName = local16
		      = .
		    serializableChunkRoadNode.BusStopGuid = 
		      = .
		    serializableChunkRoadNode.EdgeNodeId = serializableChunkRoadNode
		    System.Collections.Generic.List`1<ProjectM.Terrain.SerializableChunkRoadNode> nodes2 = serializedChunkRoadGraph.Nodes

		    nodes2.Add(serializableChunkRoadNode) //(T item)
		    throw new System.NullReferenceException()
		    local4 += 1
		    local9 += 8
		endif
        
		ulong local19 = 0
		System.Collections.Generic.List`1<ProjectM.Terrain.SerializableChunkRoadNode> nodes3 = serializedChunkRoadGraph.Nodes

		if (local19 >= )
            goto INSN_1832D935F
        endif
		System.Collections.Generic.List`1<ProjectM.Terrain.ChunkRoadNode_Editor> nodes4 = graph.Nodes
		ulong local22 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		System.Collections.Generic.List`1<ProjectM.Terrain.SerializableChunkRoadNode> nodes5 = serializedChunkRoadGraph.Nodes
		ulong local25 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		  = serializedChunkRoadGraph.

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean == False)
            goto INSN_1832D92D7
        endif

		System.Boolean boolean2 = dictionary.TryGetValue(local3, local4) //(TKey key, TValue& value)

		if (boolean2 == False)
            goto INSN_1832D927D
        endif
		  = nodes4.

		dictionary.Add(local4) //(T item)

		INSN_1832D927D:

		System.String string = System.String.Format()

		UnityEngine.Debug.LogError(string) //(Object message)

		INSN_1832D92D7:
		local4 += 1

		.Dispose()

		if (local4 != 0)
            goto INSN_1832D93AA
        endif

		if (local4 == 0)
            goto INSN_1832D9350
        endif
		System.Int32 -1 = 4294967295

		INSN_1832D9350:
		local19 += 1

		INSN_1832D935F:
		return serializedChunkRoadGraph
		throw new System.NullReferenceException()

		INSN_1832D93AA:



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkRoadGraphEditorUtilities
	static ProjectM.Terrain.ChunkRoadGraph_Editor FromSerializedNetwork(ProjectM.Terrain.TerrainTileMapData tileMap, ProjectM.Terrain.SerializedChunkRoadGraph serializedRoadGraph)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0
		ProjectM.Terrain.ChunkRoadGraph_Editor chunkRoadGraph_Editor = new ProjectM.Terrain.ChunkRoadGraph_Editor()

		chunkRoadGraph_Editor..ctor()

		if (serializedRoadGraph != 0)
		    System.Int64 local6 = 32
		    System.Collections.Generic.List`1<ProjectM.Terrain.SerializableChunkRoadNode> nodes = serializedRoadGraph.Nodes
		    System.Int32 _size = nodes._size

		    if (local3 < _size)
		        ulong local9 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items = nodes._items
		         local11 = _items[local6]
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		        ProjectM.Terrain.ChunkRoadNode_Editor chunkRoadNode_Editor = new ProjectM.Terrain.ChunkRoadNode_Editor()

		        chunkRoadNode_Editor..ctor()
		        System.Collections.Generic.List`1<ProjectM.Terrain.ChunkRoadNode_Editor> nodes2 = chunkRoadGraph_Editor.Nodes

		        nodes2.Add(chunkRoadNode_Editor) //(T item)
		        local3 += 1
		        local6 += 8
		    endif
            
		    ulong local15 = 0
		    System.Collections.Generic.List`1<ProjectM.Terrain.SerializableChunkRoadNode> nodes3 = serializedRoadGraph.Nodes

		    if (local15 >= )
                goto INSN_1832D85B4
            endif
		    System.Collections.Generic.List`1<ProjectM.Terrain.ChunkRoadNode_Editor> nodes4 = chunkRoadGraph_Editor.Nodes
		    ulong local18 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    System.Collections.Generic.List`1<ProjectM.Terrain.SerializableChunkRoadNode> nodes5 = serializedRoadGraph.Nodes
		    T[] _items2 = nodes4._items
		     local21 = _items2[local3]
		    ulong local22 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items3 = nodes5._items
		     local24 = _items3[local3]
		      = .

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean = .MoveNext()

		    if (boolean == False)
                goto INSN_1832D852C
            endif
		      = .
		    System.Collections.Generic.List`1<ProjectM.Terrain.ChunkRoadNode_Editor> nodes6 = chunkRoadGraph_Editor.Nodes

		    nodes5.Add()

		    INSN_1832D852C:
		    local3 += 1

		    .Dispose()

		    if (local3 != 0)
                goto INSN_1832D8619
            endif

		    if (local3 == 0)
                goto INSN_1832D85AC
            endif
		    System.Int32 -1 = 4294967295

		    INSN_1832D85AC:
		    local15 += 1
		endif
        

		ProjectM.Terrain.ChunkRoadGraphEditorUtilities.RefreshEdgeNodes()
		return chunkRoadGraph_Editor
		throw new System.NullReferenceException()

		INSN_1832D8619:



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkRoadGraphEditorUtilities
	static System.Void RefreshEdgeNodes(ProjectM.Terrain.TerrainTileMapData tileMap, ProjectM.Terrain.ChunkRoadGraph_Editor graph)
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(tileMap, local3) //(Object x, Object y)

		if (boolean == False)

		    if (graph != 0)
		        System.Collections.Generic.Dictionary`2<ProjectM.Terrain.ChunkEdgeNodeId,ProjectM.Terrain.ChunkRoadNode_Editor> dictionary = new System.Collections.Generic.Dictionary`2<ProjectM.Terrain.ChunkEdgeNodeId,ProjectM.Terrain.ChunkRoadNode_Editor>()

		        dictionary..ctor()
		        ulong local6 = 0
		        System.Int64 local7 = 32
		        System.Collections.Generic.List`1<ProjectM.Terrain.ChunkRoadNode_Editor> nodes = graph.Nodes
		        System.Int32 _size = nodes._size

		        if (local6 < _size)
		            ulong local10 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		            T[] _items = nodes._items
		             local12 = _items[local7]

		            if ("{il2cpp array field local12->}" == 1)
		                  = .
		                throw new System.NullReferenceException()

		                if (local13 == 0)
		                      = .
		                    throw new System.NullReferenceException()
		                    local6 += 1
		                    local7 += 8
		                endif
                        

		                UnityEngine.Debug.LogError("Encountered duplicated road graph nodes with the same edge node ID. This should not happen! Poke Zec") //(Object message)

		                graph.RemoveNode()
		            endif
                    
		            local6 += 1
		            local7 += 8
		        endif
                

		        System.Collections.Generic.Dictionary`2/KeyCollection<ProjectM.Terrain.ChunkEdgeNodeId,ProjectM.Terrain.ChunkRoadNode_Editor> keys = dictionary.Keys
		        System.Collections.Generic.HashSet`1<ProjectM.Terrain.ChunkEdgeNodeId> hashSet = new System.Collections.Generic.HashSet`1<ProjectM.Terrain.ChunkEdgeNodeId>()

		        hashSet..ctor(keys) //(IEnumerable`1 collection)

		        Unity.Mathematics.float4x4 worldTransformMatrix = ProjectM.Terrain.TerrainChunk.GetWorldTransformMatrix()
		        Unity.Mathematics.float4 float4 = worldTransformMatrix.c1
		        Unity.Mathematics.float4 float42 = worldTransformMatrix.c2

		        UnityEngine.Matrix4x4 matrix4x4 = Unity.Mathematics.float4x4.op_Implicit()
		        System.Single single = matrix4x4.m01
		        System.Single single2 = matrix4x4.m02
		          = keys.
		          = keys.
		          = keys.

		        ProjectM.Terrain.ChunkRoadGraphEditorUtilities.InsertMissingEdgeNodes()
		        System.Int32 90 = 90

		        Unity.Mathematics.float4x4 worldTransformMatrix2 = ProjectM.Terrain.TerrainChunk.GetWorldTransformMatrix()
		        Unity.Mathematics.float4 float43 = worldTransformMatrix2.c1
		        Unity.Mathematics.float4 float44 = worldTransformMatrix2.c2

		        UnityEngine.Matrix4x4 matrix4x42 = Unity.Mathematics.float4x4.op_Implicit()
		        System.Single single3 = matrix4x42.m01
		        System.Single single4 = matrix4x42.m02
		          = keys.
		          = keys.
		          = keys.

		        ProjectM.Terrain.ChunkRoadGraphEditorUtilities.InsertMissingEdgeNodes()

		        Unity.Mathematics.float4x4 worldTransformMatrix3 = ProjectM.Terrain.TerrainChunk.GetWorldTransformMatrix()
		        Unity.Mathematics.float4 float45 = worldTransformMatrix3.c1
		        Unity.Mathematics.float4 float46 = worldTransformMatrix3.c2

		        UnityEngine.Matrix4x4 matrix4x43 = Unity.Mathematics.float4x4.op_Implicit()
		        System.Single single5 = matrix4x43.m01
		        System.Single single6 = matrix4x43.m02
		          = keys.
		          = keys.
		          = keys.

		        ProjectM.Terrain.ChunkRoadGraphEditorUtilities.InsertMissingEdgeNodes()

		        Unity.Mathematics.float4x4 worldTransformMatrix4 = ProjectM.Terrain.TerrainChunk.GetWorldTransformMatrix()
		        Unity.Mathematics.float4 float47 = worldTransformMatrix4.c1
		        Unity.Mathematics.float4 float48 = worldTransformMatrix4.c2

		        UnityEngine.Matrix4x4 matrix4x44 = Unity.Mathematics.float4x4.op_Implicit()
		        System.Single single7 = matrix4x44.m01
		        System.Single single8 = matrix4x44.m02
		          = keys.
		          = keys.
		          = keys.

		        ProjectM.Terrain.ChunkRoadGraphEditorUtilities.InsertMissingEdgeNodes()

		        if ( <= local6)
                    goto INSN_1832D8E01
                endif
		        System.Collections.Generic.List`1<ProjectM.Terrain.ChunkRoadNode_Editor> nodes2 = graph.Nodes
		        System.Int32 _size2 = nodes2._size

		        if (local6 >= _size2)
                    goto INSN_1832D8E01
                endif
		        ulong local89 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items2 = nodes2._items
		         local91 = _items2[local7]

		        if ("{il2cpp array field local91->}" != 1)
                    goto INSN_1832D8DF9
                endif
		          = .

		        System.Boolean boolean2 = hashSet.Contains()

		        if (boolean2 == False)
                    goto INSN_1832D8DF9
                endif

		        graph.RemoveNode()

		        INSN_1832D8DF9:
		        local6 += 1
		        local7 += 8

		        INSN_1832D8E01:
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkRoadGraphEditorUtilities
	static System.Void InsertMissingEdgeNodes(ProjectM.Terrain.ChunkRoadGraph_Editor graph, System.Collections.Generic.Dictionary`2<ProjectM.Terrain.ChunkEdgeNodeId,ProjectM.Terrain.ChunkRoadNode_Editor> edgeNodes, System.Collections.Generic.HashSet`1<ProjectM.Terrain.ChunkEdgeNodeId> nodeIdsToValidate, ProjectM.Terrain.ChunkEdge edgeType, ProjectM.Terrain.ChunkEdgeTemplate edge, ProjectM.Terrain.ChunkEdgeDirection edgeDirection, UnityEngine.Matrix4x4 edgeOffsetMatrix, System.Collections.Generic.List`1<ProjectM.Terrain.ChunkEdgePathNode> customEdgePathNodes)

		if (Object == 253)
		    System.Boolean local8 =  == 0
		else
		endif
        

		System.Boolean boolean = UnityEngine.Object.op_Equality()

		if (boolean != False)
            goto INSN_1832D8713
        endif

		if (boolean == False)
            goto INSN_1832D877A
        endif
		  = boolean.

		INSN_1832D8713:

		if (constant16 == 0)
            goto INSN_1832D877A
        endif

		ProjectM.Terrain.ChunkRoadGraphEditorUtilities.AddEdgeNodes()

		INSN_1832D877A:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkRoadGraphEditorUtilities
	static System.Void AddEdgeNodes(ProjectM.Terrain.ChunkRoadGraph_Editor graph, System.Collections.Generic.Dictionary`2<ProjectM.Terrain.ChunkEdgeNodeId,ProjectM.Terrain.ChunkRoadNode_Editor> edgeNodes, System.Collections.Generic.HashSet`1<ProjectM.Terrain.ChunkEdgeNodeId> nodeIdsToValidate, ProjectM.Terrain.ChunkEdge edgeType, ProjectM.Terrain.ChunkEdgeDirection edgeDirection, UnityEngine.Matrix4x4 edgeOffsetMatrix, System.Collections.Generic.List`1<ProjectM.Terrain.ChunkEdgePathNode> edgePathNodes)
		ulong local7 = 0
		ulong local8 = 0

		if (local7 < "")
		    ulong local11 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()

		    UnityEngine.Vector3 vector3 = local11.MultiplyPoint()
		    System.Single single = vector3.z

		    System.Boolean boolean = nodeIdsToValidate.Remove(local8) //(T item)

		    System.Boolean boolean2 = edgeNodes.TryGetValue()

		    if (boolean2 == False)
		        ulong local17 = 0

		        [instruction error - managed method being called is null]
		        ProjectM.Terrain.ChunkRoadNode_Editor chunkRoadNode_Editor = new ProjectM.Terrain.ChunkRoadNode_Editor()

		        chunkRoadNode_Editor..ctor()
		          = single.

		        chunkRoadNode_Editor.Add(chunkRoadNode_Editor) //(T item)
		        throw new System.NullReferenceException()
		    endif
            
		    local9. = single
		    local9.m_value = local8
		    local8 += 1
		endif
        
		return
		throw new System.NullReferenceException()


