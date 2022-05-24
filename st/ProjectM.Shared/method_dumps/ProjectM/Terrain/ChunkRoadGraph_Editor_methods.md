Type: ChunkRoadGraph_Editor


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkRoadGraph_Editor
	System.Boolean TryGetBusStop(ProjectM.AssetGuid busStopGuid, ProjectM.Terrain.ChunkRoadNode_Editor& busStop)
		System.Collections.Generic.List`1<ProjectM.Terrain.ChunkRoadNode_Editor> nodes = this.Nodes
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 32 = 32

		while (local5 < )
		    ulong local6 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = nodes._items
		     local8 = _items[]

		    if ("{il2cpp array field local8->}" == 2)
		          = .

		        System.Boolean boolean = ProjectM.AssetGuid.op_Equality()

		        if (boolean != False)
                    goto INSN_1813BD153
                endif
		    endif
            
		    System.Collections.Generic.List`1<ProjectM.Terrain.ChunkRoadNode_Editor> nodes2 = this.Nodes
		    local4 += 1
		     += 8
		    local5 = local4
		endwhile
        
		goto INSN_1813BD17C
        
		busStop. = nodes2
		System.Int64 local13 = 1
		return local13

		INSN_1813BD17C:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkRoadGraph_Editor
	ProjectM.Terrain.ChunkRoadNode_Editor NewNode(UnityEngine.Vector3 position, ProjectM.Terrain.ChunkRoadNodeType nodeType, ProjectM.Terrain.RoadTypeAsset roadType)
		ProjectM.Terrain.ChunkRoadNode_Editor chunkRoadNode_Editor = new ProjectM.Terrain.ChunkRoadNode_Editor()
		Unity.Mathematics.quaternion identity = Unity.Mathematics.quaternion.identity
		chunkRoadNode_Editor.Rotation = identity
		System.Collections.Generic.List`1<ProjectM.Terrain.ChunkRoadNode_Editor> list = new System.Collections.Generic.List`1<ProjectM.Terrain.ChunkRoadNode_Editor>()

		list..ctor()
		chunkRoadNode_Editor.Neighbours = list

		chunkRoadNode_Editor..ctor()
		System.Single single = position.z
		chunkRoadNode_Editor.Position.z = single
		chunkRoadNode_Editor.RoadType = roadType
		ProjectM.Terrain.ChunkRoadNodeType _NodeType = chunkRoadNode_Editor._NodeType

		if (_NodeType != nodeType)
		    ProjectM.Terrain.ChunkRoadNodeType _NodeType2 = chunkRoadNode_Editor._NodeType

		    if (_NodeType2 == constant31)
		        chunkRoadNode_Editor.BusStopName = ""

		        [instruction error - managed method being called is null]
		        chunkRoadNode_Editor._BusStopGuid = constant35
		    endif
            

		    if (_NodeType2 != constant36)
                goto INSN_1813BCDC8
            endif

		    UnityEngine.Debug.LogError("We don't allow unbinding or removing edge nodes!") //(Object message)

		    INSN_1813BCDC8:
		    chunkRoadNode_Editor._NodeType = nodeType

		    if (nodeType != constant43)
                goto INSN_1813BCE30
            endif
		    chunkRoadNode_Editor.BusStopName = "NewBusStop"

		    System.Guid guid = System.Guid.NewGuid()

		    ProjectM.AssetGuid assetGuid = ProjectM.AssetGuid.FromGuid()
		    chunkRoadNode_Editor._BusStopGuid = constant55
		endif
        
		System.Collections.Generic.List`1<ProjectM.Terrain.ChunkRoadNode_Editor> nodes = this.Nodes

		nodes.Add(chunkRoadNode_Editor) //(T item)
		return chunkRoadNode_Editor
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkRoadGraph_Editor
	System.Void RemoveNode(ProjectM.Terrain.ChunkRoadNode_Editor instance, System.Boolean allowEdgeNodeRemoval)
		System.Collections.Generic.List`1<ProjectM.Terrain.ChunkRoadNode_Editor> nodes = this.Nodes

		System.Boolean boolean = nodes.Remove(instance) //(T item)

		if (boolean != False)

		    instance.UnbindNodeTypeFields(allowEdgeNodeRemoval) //(Boolean allowEdgeNodeRemoval)
		    System.Collections.Generic.List`1<ProjectM.Terrain.ChunkRoadNode_Editor> neighbours = instance.Neighbours
		    System.Int32 _size = neighbours._size

		    if (_size > 0)

		        if (_size == 0)
		            ulong local8 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        endif
                
		        T[] _items = neighbours._items
		        T local10 = _items[0]
		        System.Collections.Generic.List`1<ProjectM.Terrain.ChunkRoadNode_Editor> neighbours2 = instance.Neighbours

		        System.Boolean boolean2 = neighbours2.Remove()

		        if (boolean2 != False)
		              = .

		            System.Boolean boolean3 = neighbours2.Remove(instance) //(T item)
		        endif
                
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkRoadGraph_Editor
	System.Void RemoveAllNeighbours(ProjectM.Terrain.ChunkRoadNode_Editor instance)
		System.Collections.Generic.List`1<ProjectM.Terrain.ChunkRoadNode_Editor> neighbours = instance.Neighbours
		System.Int32 _size = neighbours._size

		if (_size > 0)

		    if (_size == 0)
		        ulong local4 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    endif
            
		    T[] _items = neighbours._items
		    T local6 = _items[0]
		    System.Collections.Generic.List`1<ProjectM.Terrain.ChunkRoadNode_Editor> neighbours2 = instance.Neighbours

		    System.Boolean boolean = neighbours2.Remove()

		    if (boolean != False)
		          = .

		        System.Boolean boolean2 = neighbours2.Remove(instance) //(T item)
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkRoadGraph_Editor
	System.Void .ctor()
		System.Collections.Generic.List`1<ProjectM.Terrain.ChunkRoadNode_Editor> list = new System.Collections.Generic.List`1<ProjectM.Terrain.ChunkRoadNode_Editor>()

		list..ctor()
		this.Nodes = list

		base..ctor()
		return


