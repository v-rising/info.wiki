Type: InternalDestroyTileModelData


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalDestroyTileModelData
	System.String ToString()
		System.Object[] local1 = new System.Object[6]

		if (local1 != 0)

		    if (local1 == 0)
                goto INSN_181961558
            endif
		endif
        
		local1[0] = local1
		ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalOrExternalEntityId entityCausedDestruction = this.EntityCausedDestruction

		if (local1 == 0)
            goto INSN_1819613AA
        endif

		if (local1 == 0)
            goto INSN_181961578
        endif

		INSN_1819613AA:
		local1[1] = local1
		ProjectM.Tiles.PlacementTypeData placementTypes = this.PlacementTypes
		ProjectM.Tiles.PlacementTypeFloorFlags floorFlags = this.PlacementTypes.FloorFlags

		if (local1 == 0)
            goto INSN_181961406
        endif

		if (local1 == 0)
            goto INSN_181961598
        endif

		INSN_181961406:
		local1[2] = local1
		ProjectM.Tiles.PlacementTypeData replaces = this.Replaces
		ProjectM.Tiles.PlacementTypeFloorFlags floorFlags2 = this.Replaces.FloorFlags

		if (local1 == 0)
            goto INSN_181961462
        endif

		if (local1 == 0)
            goto INSN_1819615B8
        endif

		INSN_181961462:
		local1[3] = local1
		System.Boolean isDismantlable = this.IsDismantlable

		if (isDismantlable == False)
            goto INSN_1819614BA
        endif

		if (isDismantlable == False)
            goto INSN_1819615D8
        endif

		INSN_1819614BA:
		local1[4] = isDismantlable
		System.Boolean canceled = this.Canceled

		if (canceled == False)
            goto INSN_181961512
        endif

		if (canceled == False)
            goto INSN_1819615F8
        endif

		INSN_181961512:
		local1[5] = canceled

		System.String string = System.String.Format("EntityToDestroy={0}
        EntityCausedDestruction={1}
        PlacementTypes={2}
        Replaces={3}
        IsDismantlable={4}
        Canceled={5}", local1) //(String format, Object[] args)
		return string
		throw new System.NullReferenceException()

		INSN_181961558:

		INSN_181961578:

		INSN_181961598:

		INSN_1819615B8:

		INSN_1819615D8:

		INSN_1819615F8:


