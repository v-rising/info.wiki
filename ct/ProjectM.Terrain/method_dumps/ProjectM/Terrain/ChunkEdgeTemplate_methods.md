Type: ChunkEdgeTemplate


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkEdgeTemplate
	static ProjectM.Terrain.ChunkEdgeData GetEdgeFrom(ProjectM.Terrain.TerrainTileMapData chunkData, ProjectM.Terrain.ChunkEdge sourceEdge)
		ProjectM.Terrain.ChunkEdgeData chunkEdgeData = new ProjectM.Terrain.ChunkEdgeData()

		chunkEdgeData..ctor()
		System.Int64 local4 = 33
		System.UInt16[] local5 = new System.UInt16[33]
		chunkEdgeData.CornerTypes = local5
		System.Int64 local6 = 320
		System.Int32[] local7 = new System.Int32[320]
		chunkEdgeData.SurfaceControlColors = local7
		System.Int64 local8 = 320
		System.Int32[] local9 = new System.Int32[320]
		chunkEdgeData.SurfaceControlIndexes = local9
		System.Collections.Generic.List`1<ProjectM.Terrain.ChunkEdgePathNode> list = new System.Collections.Generic.List`1<ProjectM.Terrain.ChunkEdgePathNode>()

		list..ctor()
		chunkEdgeData.EdgePathNodes = list
		ulong local11 = 0
		System.UInt16[] cornerTypes = chunkData.CornerTypes
		System.UInt16[] cornerTypes2 = chunkEdgeData.CornerTypes
		local11 += 33
		local11 += 1
		System.UInt16 uInt16 = cornerTypes[local11]
		cornerTypes2[0] = uInt16
		endwhile
    
		goto INSN_1832D7274
    
		System.Int32[] surfaceControlColors = chunkData.SurfaceControlColors
		System.Int32[] surfaceControlColors2 = chunkEdgeData.SurfaceControlColors
		System.Int32 int32 = surfaceControlColors[local11]
		surfaceControlColors2[0] = int32
		System.Int32[] surfaceControlIndexes = chunkData.SurfaceControlIndexes
		System.Int32[] surfaceControlIndexes2 = chunkEdgeData.SurfaceControlIndexes
		System.Int32 int322 = surfaceControlIndexes[local11]
		local11 += 1
		local11 += 320
		surfaceControlIndexes2[0] = int322
		System.UInt16[] cornerTypes3 = chunkData.CornerTypes
		local11 += local11
		System.UInt16[] cornerTypes4 = chunkEdgeData.CornerTypes
		local11 += 1
		System.UInt16 uInt162 = cornerTypes3[local11]
		cornerTypes4[0] = uInt162
		endwhile

		goto INSN_1832D7274

		System.Int32[] surfaceControlColors3 = chunkData.SurfaceControlColors
		System.Int32 0 = 0
		System.Int32[] surfaceControlColors4 = chunkEdgeData.SurfaceControlColors
		System.Int32 int323 = surfaceControlColors3[]
		surfaceControlColors4[0] = int323
		System.Int32[] surfaceControlIndexes3 = chunkData.SurfaceControlIndexes
		System.Int32[] surfaceControlIndexes4 = chunkEdgeData.SurfaceControlIndexes
		System.Int32 int324 = surfaceControlIndexes3[]
		local11 += 1
		surfaceControlIndexes4[0] = int324
		return chunkEdgeData

		INSN_1832D7274:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkEdgeTemplate
	static System.Boolean IsEdgeSymmetric(ProjectM.Terrain.TerrainTileMapData chunkData, ProjectM.Terrain.ChunkEdge edge)
		ulong local2 = 0
		System.Int32 0x420 = 1056
		System.UInt16[] cornerTypes = chunkData.CornerTypes
		System.Int32 length = cornerTypes.Length
		System.UInt16 uInt16 = cornerTypes[]

		if ("{il2cpp array field local5->}" != uInt16)
            goto INSN_1832D75A1
        endif
		local2 += 1
		local2 += 33
		endwhile
    
		goto INSN_1832D75A5
    
		System.Int32[] surfaceControlColors = chunkData.SurfaceControlColors
		System.Int32 0x18EC0 = 102080
		System.Int32 length2 = surfaceControlColors.Length
		System.Int32 local10 = surfaceControlColors[local2]

		if ("{il2cpp array field local8->}" != local10)
        goto INSN_1832D75A1
    endif
		System.Int32[] surfaceControlIndexes = chunkData.SurfaceControlIndexes
		System.Int32 length3 = surfaceControlIndexes.Length
		System.Int32 local13 = surfaceControlIndexes[local2]

		if ("{il2cpp array field local11->}" != local13)
        goto INSN_1832D75A1
    endif
		local2 += 1
		local2 += 320
		endwhile

		goto INSN_1832D75A5

		System.UInt16[] cornerTypes2 = chunkData.CornerTypes
		System.Int32 length4 = cornerTypes2.Length
		System.Int32 0 = 0
		local2 -= local2
		local2 += 32
		System.UInt16 uInt162 = cornerTypes2[local2]

		if ("{il2cpp array field local14->}" != uInt162)
    goto INSN_1832D75A1
endif
		local2 += 1
		endwhile

		goto INSN_1832D75A5

		System.Int32[] surfaceControlColors2 = chunkData.SurfaceControlColors
		System.Int32 length5 = surfaceControlColors2.Length
		local2 += 319
		System.Int32 int32 = surfaceControlColors2[local2]

		if ("{il2cpp array field local18->}" != int32)
    goto INSN_1832D75A1
endif
		System.Int32[] surfaceControlIndexes2 = chunkData.SurfaceControlIndexes
		System.Int32 length6 = surfaceControlIndexes2.Length
		System.Int32 int322 = surfaceControlIndexes2[local2]

		if ("{il2cpp array field local22->}" != int322)
    goto INSN_1832D75A1
endif
		local2 += 1
		local2 -= local2
		endwhile

		goto INSN_1832D75A5

		System.Int64 local25 = 1
		return local25

		INSN_1832D75A1:

		INSN_1832D75A5:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkEdgeTemplate
	System.Void .ctor()

		base..ctor()
		return


