Type: InternalTileModelBounds


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelBounds
	System.String ToString()
		System.Object[] local1 = new System.Object[4]

		if (local1 != 0)

		    if (local1 == 0)
                goto INSN_181961F6D
            endif
		endif
        
		local1[0] = local1
		ProjectM.Tiles.TileRotation tileRotation = this.TileRotation

		if (tileRotation == constant21)
            goto INSN_181961E86
        endif

		if (tileRotation == constant23)
            goto INSN_181961F8D
        endif

		INSN_181961E86:
		local1[1] = tileRotation
		ProjectM.BoundsMinMax localBounds = this.LocalBounds

		if (tileRotation == constant28)
            goto INSN_181961ED9
        endif

		if (tileRotation == constant30)
            goto INSN_181961FAD
        endif

		INSN_181961ED9:
		local1[2] = tileRotation
		ProjectM.BoundsMinMax worldBounds = this.WorldBounds

		if (tileRotation == constant35)
            goto INSN_181961F2C
        endif

		if (tileRotation == constant37)
            goto INSN_181961FCD
        endif

		INSN_181961F2C:
		local1[3] = tileRotation

		System.String string = System.String.Format("TilePosition={0}
        TileRotation={1}
        LocalBounds={2}
        WorldBounds={3}", local1) //(String format, Object[] args)
		return string
		throw new System.NullReferenceException()

		INSN_181961F6D:

		INSN_181961F8D:

		INSN_181961FAD:

		INSN_181961FCD:


