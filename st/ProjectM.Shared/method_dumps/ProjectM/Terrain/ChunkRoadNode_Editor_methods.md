Type: ChunkRoadNode_Editor


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkRoadNode_Editor
	ProjectM.Terrain.ChunkRoadNodeType get_NodeType()
		ProjectM.Terrain.ChunkRoadNodeType _NodeType = this._NodeType
		return _NodeType



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkRoadNode_Editor
	ProjectM.AssetGuid get_BusStopGuid()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkRoadNode_Editor
	ProjectM.Terrain.ChunkEdgeNodeId get_EdgeNodeId()
		ProjectM.Terrain.ChunkEdgeNodeId _EdgeNodeId = this._EdgeNodeId
		return _EdgeNodeId



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkRoadNode_Editor
	System.Void .ctor()
		Unity.Mathematics.quaternion identity = Unity.Mathematics.quaternion.identity
		this.Rotation = identity
		System.Collections.Generic.List`1<ProjectM.Terrain.ChunkRoadNode_Editor> list = new System.Collections.Generic.List`1<ProjectM.Terrain.ChunkRoadNode_Editor>()

		list..ctor()
		this.Neighbours = list

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkRoadNode_Editor
	System.Void .ctor(UnityEngine.Vector3 position, Unity.Mathematics.quaternion rotation, ProjectM.BasicTimerSettings waitDuration, ProjectM.Terrain.ChunkRoadNodeType nodeType, ProjectM.Terrain.RoadTypeAsset roadType, System.String busStopName, ProjectM.AssetGuid busStopGuid, ProjectM.Terrain.ChunkEdgeNodeId edgeNodeId)
		Unity.Mathematics.quaternion identity = Unity.Mathematics.quaternion.identity
		this.Rotation = identity
		System.Collections.Generic.List`1<ProjectM.Terrain.ChunkRoadNode_Editor> list = new System.Collections.Generic.List`1<ProjectM.Terrain.ChunkRoadNode_Editor>()

		list..ctor()
		this.Neighbours = list

		base..ctor()
		System.Single single = position.z
		this.Position.z = single
		this.WaitDuration = waitDuration
		this.Rotation = constant17
		this.RoadType = 0
		this._NodeType = 0
		this.BusStopName = 0
		this._EdgeNodeId = 0
		this._BusStopGuid = constant17
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkRoadNode_Editor
	System.Void ChangeNodeType(ProjectM.Terrain.ChunkRoadNodeType nodeType)
		ProjectM.Terrain.ChunkRoadNodeType _NodeType = this._NodeType

		if (_NodeType != nodeType)
		    ProjectM.Terrain.ChunkRoadNodeType _NodeType2 = this._NodeType

		    if (_NodeType2 == constant10)
		        this.BusStopName = ""

		        [instruction error - managed method being called is null]
		        this._BusStopGuid = constant14
		    endif
            

		    if (_NodeType2 != constant15)
                goto INSN_1813BD3BB
            endif

		    UnityEngine.Debug.LogError("We don't allow unbinding or removing edge nodes!") //(Object message)

		    INSN_1813BD3BB:
		    this._NodeType = nodeType

		    if (nodeType != constant22)
                goto INSN_1813BD423
            endif
		    this.BusStopName = "NewBusStop"

		    System.Guid guid = System.Guid.NewGuid()

		    ProjectM.AssetGuid assetGuid = ProjectM.AssetGuid.FromGuid()
		    this._BusStopGuid = constant34
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkRoadNode_Editor
	System.Void UnbindNodeTypeFields(System.Boolean allowEdgeNodeRemoval)
		ProjectM.Terrain.ChunkRoadNodeType _NodeType = this._NodeType

		if (_NodeType == constant6)
		    this.BusStopName = ""

		    [instruction error - managed method being called is null]
		    this._BusStopGuid = constant10
		endif
        

		if (_NodeType != constant11)
            goto INSN_1813BD56C
        endif

		if (allowEdgeNodeRemoval == False)
            goto INSN_1813BD540
        endif
		ulong local5 = 0
		this._EdgeNodeId = local5
		return

		INSN_1813BD540:

		UnityEngine.Debug.LogError("We don't allow unbinding or removing edge nodes!") //(Object message)

		INSN_1813BD56C:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkRoadNode_Editor
	System.Void AddNeighbour(ProjectM.Terrain.ChunkRoadNode_Editor other)

		if (this != other)
		    System.Collections.Generic.List`1<ProjectM.Terrain.ChunkRoadNode_Editor> neighbours = this.Neighbours

		    System.Boolean boolean = neighbours.Contains(other) //(T item)

		    if (boolean == False)
		        System.Collections.Generic.List`1<ProjectM.Terrain.ChunkRoadNode_Editor> neighbours2 = this.Neighbours

		        neighbours2.Add(other) //(T item)
		    endif
            
		    System.Collections.Generic.List`1<ProjectM.Terrain.ChunkRoadNode_Editor> neighbours3 = other.Neighbours

		    System.Boolean boolean2 = neighbours3.Contains(this) //(T item)

		    if (boolean2 != False)
                goto INSN_1813BD2CA
            endif
		    System.Collections.Generic.List`1<ProjectM.Terrain.ChunkRoadNode_Editor> neighbours4 = other.Neighbours

		    neighbours4.Add(this) //(T item)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkRoadNode_Editor
	System.Void RemoveNeighbour(ProjectM.Terrain.ChunkRoadNode_Editor neighbour)
		System.Collections.Generic.List`1<ProjectM.Terrain.ChunkRoadNode_Editor> neighbours = this.Neighbours

		System.Boolean boolean = neighbours.Remove(neighbour) //(T item)

		if (boolean != False)
		    System.Collections.Generic.List`1<ProjectM.Terrain.ChunkRoadNode_Editor> neighbours2 = neighbour.Neighbours

		    System.Boolean boolean2 = neighbours2.Remove(this) //(T item)
		endif
        
		return
		throw new System.NullReferenceException()


