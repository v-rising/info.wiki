Type: TileCastleAreaData


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/TileCastleAreaData
	System.String ToString()
		System.Object[] local1 = new System.Object[4]

		if (local1 != 0)

		    if (local1 == 0)
                goto INSN_18467B1C1
            endif
		endif
        
		local1[0] = local1
		ProjectM.Terrain.ChunkSceneType sceneType = this.ChunkId.SceneType

		if (sceneType == constant22)
            goto INSN_18467B0DB
        endif

		if (sceneType == constant24)
            goto INSN_18467B1E1
        endif

		INSN_18467B0DB:
		local1[1] = sceneType
		System.Byte castleAreaIndex = this.CastleAreaIndex

		if (castleAreaIndex == constant29)
            goto INSN_18467B12D
        endif

		if (castleAreaIndex == constant31)
            goto INSN_18467B201
        endif

		INSN_18467B12D:
		local1[2] = castleAreaIndex
		ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalOrExternalEntityId castleAreaParentTileModel = this.CastleAreaParentTileModel

		if (castleAreaIndex == constant36)
            goto INSN_18467B180
        endif

		if (castleAreaIndex == constant38)
            goto INSN_18467B221
        endif

		INSN_18467B180:
		local1[3] = castleAreaIndex

		System.String string = System.String.Format("FromChunk={0}
        ChunkId={1}
        CastleAreaIndex={2}
        CastleAreaParentTileModel={3}", local1) //(String format, Object[] args)
		return string
		throw new System.NullReferenceException()

		INSN_18467B1C1:

		INSN_18467B1E1:

		INSN_18467B201:

		INSN_18467B221:



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/TileCastleAreaData
	System.Boolean IsRoad()

		if (constant1 == 0)
		    ulong local1 = 0
		    return local1
		endif
        
		System.Boolean local2 = this.CastleAreaIndex == constant3
		return local2


