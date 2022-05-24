Type: TerrainTileMapData


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainTileMapData
	System.String get_ChunkName()
		System.String _ChunkName = this._ChunkName

		System.Boolean isNullOrEmpty = System.String.IsNullOrEmpty(_ChunkName) //(String value)

		if (isNullOrEmpty == False)
		    System.String _ChunkName2 = this._ChunkName
		    return _ChunkName2
		endif
        

		System.String name = base.name
		return name



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainTileMapData
	System.Void set_ChunkName(System.String value)
		this._ChunkName = value



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainTileMapData
	static ProjectM.Terrain.TerrainTileMapData/ApprovalState GetGameplayApprovalState(ProjectM.Terrain.TerrainTileMapData/ReadyStateEnum readyState)
		System.Int32 local1 = readyState.value__
		ulong local2 = 0
		ProjectM.Terrain.TerrainTileMapData/ReadyStateEnum[] gameplayStatesRequiredForApproval = ProjectM.Terrain.TerrainTileMapData.GameplayStatesRequiredForApproval

		if (local2 < gameplayStatesRequiredForApproval.Length)
		    ProjectM.Terrain.TerrainTileMapData/ReadyStateEnum[] gameplayStatesRequiredForApproval2 = ProjectM.Terrain.TerrainTileMapData.GameplayStatesRequiredForApproval
		    ProjectM.Terrain.TerrainTileMapData/ReadyStateEnum readyStateEnum = gameplayStatesRequiredForApproval2[local2]

		    System.Boolean boolean = .HasFlag(local2) //(Enum flag)

		    if (boolean != False)
		        local2 += 1
		    endif
            
		    return 2
		endif
        

		System.Boolean boolean2 = .HasFlag(local9) //(Enum flag)
		System.Boolean local12 = boolean2 == False
		boolean2 = local12
		return boolean2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainTileMapData
	static ProjectM.Terrain.TerrainTileMapData/ApprovalState GetArtApprovalState(ProjectM.Terrain.TerrainTileMapData/ReadyStateEnum readyState)
		System.Int32 local1 = readyState.value__
		ulong local2 = 0
		ProjectM.Terrain.TerrainTileMapData/ReadyStateEnum[] artStatesRequiredForApproval = ProjectM.Terrain.TerrainTileMapData.ArtStatesRequiredForApproval

		if (local2 < artStatesRequiredForApproval.Length)
		    ProjectM.Terrain.TerrainTileMapData/ReadyStateEnum[] artStatesRequiredForApproval2 = ProjectM.Terrain.TerrainTileMapData.ArtStatesRequiredForApproval
		    ProjectM.Terrain.TerrainTileMapData/ReadyStateEnum readyStateEnum = artStatesRequiredForApproval2[local2]

		    System.Boolean boolean = .HasFlag(local2) //(Enum flag)

		    if (boolean != False)
		        local2 += 1
		    endif
            
		    return 2
		endif
        

		System.Boolean boolean2 = .HasFlag(local9) //(Enum flag)
		System.Boolean local12 = boolean2 == False
		boolean2 = local12
		return boolean2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainTileMapData
	static ProjectM.Terrain.TerrainTileMapData/ApprovalState GetOverallApprovalState(ProjectM.Terrain.TerrainTileMapData/ReadyStateEnum readyState)
		ulong local2 = 0

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'ReadyStateEnum' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Array values = System.Enum.GetValues(typeFromHandle) //(Type enumType)
		System.Int64 local7 = 1

		System.Collections.IEnumerator enumerator = values.GetEnumerator()

		if (local2 < local10)
		    local2 += local2
		    local2 += 1
		endif
        
		  = enumerator.

		if (enumerator == 0)
            goto INSN_18111D063
        endif

		if (local2 >= local12)
            goto INSN_18111CF7B
        endif
		local2 += local2
		local2 += 1

		INSN_18111CF7B:
		  = local2.
		local14 = local2

		System.Boolean boolean = .HasFlag()

		if (local14 != 1)
		endwhile
        
		goto INSN_18111D10B
        
		 += constant32
		boolean += constant25
		 += constant32
		boolean += constant25

		INSN_18111D063:

		if (local2 == 0)
            goto INSN_18111D0B4
        endif

		INSN_18111D0B4:

		if (local18 != 0)
            goto INSN_18111D111
        endif

		if (local7 != 0)
            goto INSN_18111D0DD
        endif
		System.Int64 local21 = 2
		return local21

		INSN_18111D0DD:
		System.Int64 local22 = 1
		return local22
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_18111D10B:
		throw new System.NullReferenceException()

		INSN_18111D111:



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainTileMapData
	ProjectM.Terrain.ChunkRoadGraph_Editor CreateEditorRoadGraph()
		ProjectM.Terrain.SerializedChunkRoadGraph serializedRoadGraph = this.SerializedRoadGraph

		ProjectM.Terrain.ChunkRoadGraph_Editor chunkRoadGraph_Editor = ProjectM.Terrain.ChunkRoadGraphEditorUtilities.FromSerializedNetwork(this, serializedRoadGraph) //(TerrainTileMapData tileMap, SerializedChunkRoadGraph serializedRoadGraph)
		return chunkRoadGraph_Editor



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainTileMapData
	System.Void WriteRoadGraph(ProjectM.Terrain.ChunkRoadGraph_Editor pathGraph)

		if (pathGraph == 0)
		    ProjectM.Terrain.SerializedChunkRoadGraph serializedChunkRoadGraph = new ProjectM.Terrain.SerializedChunkRoadGraph()

		    serializedChunkRoadGraph..ctor()
		else

		    System.String name = base.name

		    ProjectM.Terrain.SerializedChunkRoadGraph serializedChunkRoadGraph2 = ProjectM.Terrain.ChunkRoadGraphEditorUtilities.ToSerializedNetwork(pathGraph, name) //(ChunkRoadGraph_Editor graph, String ownerName)
		endif
        
		this.SerializedRoadGraph = serializedChunkRoadGraph2



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainTileMapData
	System.Void .ctor()
		this.SceneType = 1

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainTileMapData
	static System.Void .cctor()
		System.Int64 local0 = 1
		ProjectM.Terrain.TerrainTileMapData/ReadyStateEnum[] local1 = new ProjectM.Terrain.TerrainTileMapData/ReadyStateEnum[1]
		local1[0] = 2
		ProjectM.Terrain.TerrainTileMapData.ArtStatesRequiredForApproval = local1
		System.Int64 local2 = 8
		ProjectM.Terrain.TerrainTileMapData/ReadyStateEnum[] local3 = new ProjectM.Terrain.TerrainTileMapData/ReadyStateEnum[8]

		local3 = new ProjectM.Terrain.TerrainTileMapData/ReadyStateEnum[] {4, 8, 16, 32, 64, 256, 512, 1024}
		 += 8
		ProjectM.Terrain.TerrainTileMapData.ArtStatesRequiredForApproval = local3
		throw new System.NullReferenceException()


