Type: InternalAttachTileModelData


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalAttachTileModelData
	System.String ToString()
		System.Object[] local1 = new System.Object[7]

		if (local1 != 0)

		    if (local1 == 0)
                goto INSN_1819611B1
            endif
		endif
        
		local1[0] = local1
		ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalOrExternalEntityId parentEntityAttachingTo = this.ParentEntityAttachingTo

		if (local1 == 0)
            goto INSN_181960FAB
        endif

		if (local1 == 0)
            goto INSN_1819611D1
        endif

		INSN_181960FAB:
		local1[1] = local1
		ProjectM.CastleBuilding.CastleBuildingAttachSettings attachSettings = this.AttachSettings
		System.Boolean restrictDismantleWhenAttached = this.AttachSettings.RestrictDismantleWhenAttached

		if (restrictDismantleWhenAttached == False)
            goto INSN_18196100E
        endif

		if (restrictDismantleWhenAttached == False)
            goto INSN_1819611F1
        endif

		INSN_18196100E:
		local1[2] = restrictDismantleWhenAttached
		ProjectM.Tiles.PlacementTypeData placementTypes = this.PlacementTypes
		ProjectM.Tiles.PlacementTypeFloorFlags floorFlags = this.PlacementTypes.FloorFlags

		if (restrictDismantleWhenAttached == False)
            goto INSN_18196106A
        endif

		if (restrictDismantleWhenAttached == False)
            goto INSN_181961211
        endif

		INSN_18196106A:
		local1[3] = restrictDismantleWhenAttached
		ProjectM.Tiles.PlacementTypeData attachTo = this.AttachTo
		ProjectM.Tiles.PlacementTypeFloorFlags floorFlags2 = this.AttachTo.FloorFlags

		if (restrictDismantleWhenAttached == False)
            goto INSN_1819610C6
        endif

		if (restrictDismantleWhenAttached == False)
            goto INSN_181961231
        endif

		INSN_1819610C6:
		local1[4] = restrictDismantleWhenAttached
		System.Boolean canceled = this.Canceled
		restrictDismantleWhenAttached = canceled

		if (canceled == False)
            goto INSN_18196111E
        endif

		if (canceled == False)
            goto INSN_181961251
        endif

		INSN_18196111E:
		local1[5] = restrictDismantleWhenAttached
		ProjectM.CastleBuilding.Placement.GetPlacementResult/AttachCancelReason attachCancelReason = this.AttachCancelReason

		if (attachCancelReason == 0)
            goto INSN_181961175
        endif

		if (attachCancelReason == 0)
            goto INSN_181961271
        endif

		INSN_181961175:
		local1[6] = attachCancelReason

		System.String string = System.String.Format("ChildEntityToAttach={0}
        ParentEntityAttachingTo={1}
        AttachSettings=[{2}]
        PlacementTypes={3}
        ChildEntityToAttach={4}
        Canceled={5}
        AttachCancelReason={6}", local1) //(String format, Object[] args)
		return string
		throw new System.NullReferenceException()

		INSN_1819611B1:

		INSN_1819611D1:

		INSN_1819611F1:

		INSN_181961211:

		INSN_181961231:

		INSN_181961251:

		INSN_181961271:


