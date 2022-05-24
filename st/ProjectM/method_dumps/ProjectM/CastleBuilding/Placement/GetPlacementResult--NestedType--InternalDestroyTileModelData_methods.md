Type: InternalDestroyTileModelData


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalDestroyTileModelData
	System.String ToString()
		System.Object[] local1 = new System.Object[6]

		if (local1 != 0)

		    if (local1 == 0)
                goto INSN_1846766D8
            endif
		endif
        
		local1[0] = local1
		ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalOrExternalEntityId entityCausedDestruction = this.EntityCausedDestruction

		if (local1 == 0)
            goto INSN_18467652A
        endif

		if (local1 == 0)
            goto INSN_1846766F8
        endif

		INSN_18467652A:
		local1[1] = local1
		ProjectM.Tiles.PlacementTypeData placementTypes = this.PlacementTypes
		ProjectM.Tiles.PlacementTypeFloorFlags floorFlags = this.PlacementTypes.FloorFlags

		if (local1 == 0)
            goto INSN_184676586
        endif

		if (local1 == 0)
            goto INSN_184676718
        endif

		INSN_184676586:
		local1[2] = local1
		ProjectM.Tiles.PlacementTypeData replaces = this.Replaces
		ProjectM.Tiles.PlacementTypeFloorFlags floorFlags2 = this.Replaces.FloorFlags

		if (local1 == 0)
            goto INSN_1846765E2
        endif

		if (local1 == 0)
            goto INSN_184676738
        endif

		INSN_1846765E2:
		local1[3] = local1
		System.Boolean isDismantlable = this.IsDismantlable

		if (isDismantlable == False)
            goto INSN_18467663A
        endif

		if (isDismantlable == False)
            goto INSN_184676758
        endif

		INSN_18467663A:
		local1[4] = isDismantlable
		System.Boolean canceled = this.Canceled

		if (canceled == False)
            goto INSN_184676692
        endif

		if (canceled == False)
            goto INSN_184676778
        endif

		INSN_184676692:
		local1[5] = canceled

		System.String string = System.String.Format("EntityToDestroy={0}
        EntityCausedDestruction={1}
        PlacementTypes={2}
        Replaces={3}
        IsDismantlable={4}
        Canceled={5}", local1) //(String format, Object[] args)
		return string
		throw new System.NullReferenceException()

		INSN_1846766D8:

		INSN_1846766F8:

		INSN_184676718:

		INSN_184676738:

		INSN_184676758:

		INSN_184676778:


