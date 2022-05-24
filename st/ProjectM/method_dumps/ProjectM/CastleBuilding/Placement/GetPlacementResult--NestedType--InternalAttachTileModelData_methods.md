Type: InternalAttachTileModelData


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalAttachTileModelData
	System.String ToString()
		System.Object[] local1 = new System.Object[7]

		if (local1 != 0)

		    if (local1 == 0)
                goto INSN_184676331
            endif
		endif
        
		local1[0] = local1
		ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalOrExternalEntityId parentEntityAttachingTo = this.ParentEntityAttachingTo

		if (local1 == 0)
            goto INSN_18467612B
        endif

		if (local1 == 0)
            goto INSN_184676351
        endif

		INSN_18467612B:
		local1[1] = local1
		ProjectM.CastleBuilding.CastleBuildingAttachSettings attachSettings = this.AttachSettings
		System.Boolean restrictDismantleWhenAttached = this.AttachSettings.RestrictDismantleWhenAttached

		if (restrictDismantleWhenAttached == False)
            goto INSN_18467618E
        endif

		if (restrictDismantleWhenAttached == False)
            goto INSN_184676371
        endif

		INSN_18467618E:
		local1[2] = restrictDismantleWhenAttached
		ProjectM.Tiles.PlacementTypeData placementTypes = this.PlacementTypes
		ProjectM.Tiles.PlacementTypeFloorFlags floorFlags = this.PlacementTypes.FloorFlags

		if (restrictDismantleWhenAttached == False)
            goto INSN_1846761EA
        endif

		if (restrictDismantleWhenAttached == False)
            goto INSN_184676391
        endif

		INSN_1846761EA:
		local1[3] = restrictDismantleWhenAttached
		ProjectM.Tiles.PlacementTypeData attachTo = this.AttachTo
		ProjectM.Tiles.PlacementTypeFloorFlags floorFlags2 = this.AttachTo.FloorFlags

		if (restrictDismantleWhenAttached == False)
            goto INSN_184676246
        endif

		if (restrictDismantleWhenAttached == False)
            goto INSN_1846763B1
        endif

		INSN_184676246:
		local1[4] = restrictDismantleWhenAttached
		System.Boolean canceled = this.Canceled
		restrictDismantleWhenAttached = canceled

		if (canceled == False)
            goto INSN_18467629E
        endif

		if (canceled == False)
            goto INSN_1846763D1
        endif

		INSN_18467629E:
		local1[5] = restrictDismantleWhenAttached
		ProjectM.CastleBuilding.Placement.GetPlacementResult/AttachCancelReason attachCancelReason = this.AttachCancelReason

		if (attachCancelReason == 0)
            goto INSN_1846762F5
        endif

		if (attachCancelReason == 0)
            goto INSN_1846763F1
        endif

		INSN_1846762F5:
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

		INSN_184676331:

		INSN_184676351:

		INSN_184676371:

		INSN_184676391:

		INSN_1846763B1:

		INSN_1846763D1:

		INSN_1846763F1:


