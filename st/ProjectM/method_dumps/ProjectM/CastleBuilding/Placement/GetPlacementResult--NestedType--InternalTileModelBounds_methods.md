Type: InternalTileModelBounds


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelBounds
	System.String ToString()
		System.Object[] local1 = new System.Object[4]

		if (local1 != 0)

		    if (local1 == 0)
                goto INSN_1846770ED
            endif
		endif
        
		local1[0] = local1
		ProjectM.Tiles.TileRotation tileRotation = this.TileRotation

		if (tileRotation == constant21)
            goto INSN_184677006
        endif

		if (tileRotation == constant23)
            goto INSN_18467710D
        endif

		INSN_184677006:
		local1[1] = tileRotation
		ProjectM.BoundsMinMax localBounds = this.LocalBounds

		if (tileRotation == constant28)
            goto INSN_184677059
        endif

		if (tileRotation == constant30)
            goto INSN_18467712D
        endif

		INSN_184677059:
		local1[2] = tileRotation
		ProjectM.BoundsMinMax worldBounds = this.WorldBounds

		if (tileRotation == constant35)
            goto INSN_1846770AC
        endif

		if (tileRotation == constant37)
            goto INSN_18467714D
        endif

		INSN_1846770AC:
		local1[3] = tileRotation

		System.String string = System.String.Format("TilePosition={0}
        TileRotation={1}
        LocalBounds={2}
        WorldBounds={3}", local1) //(String format, Object[] args)
		return string
		throw new System.NullReferenceException()

		INSN_1846770ED:

		INSN_18467710D:

		INSN_18467712D:

		INSN_18467714D:


