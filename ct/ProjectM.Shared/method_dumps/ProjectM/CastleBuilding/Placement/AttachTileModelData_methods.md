Type: AttachTileModelData


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.AttachTileModelData
	System.String ToString()
		System.Object[] local1 = new System.Object[5]

		if (local1 != 0)

		    if (local1 == 0)
                goto INSN_1827AF75B
            endif
		endif
        
		local1[0] = local1
		ProjectM.CastleBuilding.Placement.PlacementEntityId parentEntityAttachingTo = this.ParentEntityAttachingTo

		if (local1 == 0)
            goto INSN_1827AF5FA
        endif

		if (local1 == 0)
            goto INSN_1827AF77B
        endif

		INSN_1827AF5FA:
		local1[1] = local1
		ProjectM.CastleBuilding.CastleBuildingAttachSettings attachSettings = this.AttachSettings
		System.Boolean restrictDismantleWhenAttached = this.AttachSettings.RestrictDismantleWhenAttached

		if (restrictDismantleWhenAttached == False)
            goto INSN_1827AF65D
        endif

		if (restrictDismantleWhenAttached == False)
            goto INSN_1827AF79B
        endif

		INSN_1827AF65D:
		local1[2] = restrictDismantleWhenAttached
		ProjectM.Tiles.PlacementTypeData placementTypes = this.PlacementTypes
		ProjectM.Tiles.PlacementTypeFloorFlags floorFlags = this.PlacementTypes.FloorFlags

		if (restrictDismantleWhenAttached == False)
            goto INSN_1827AF6B9
        endif

		if (restrictDismantleWhenAttached == False)
            goto INSN_1827AF7BB
        endif

		INSN_1827AF6B9:
		local1[3] = restrictDismantleWhenAttached
		ProjectM.Tiles.PlacementTypeData attachTo = this.AttachTo
		ProjectM.Tiles.PlacementTypeFloorFlags floorFlags2 = this.AttachTo.FloorFlags

		if (restrictDismantleWhenAttached == False)
            goto INSN_1827AF715
        endif

		if (restrictDismantleWhenAttached == False)
            goto INSN_1827AF7DB
        endif

		INSN_1827AF715:
		local1[4] = restrictDismantleWhenAttached

		System.String string = System.String.Format("ChildEntityToAttach={0}
        ParentEntityAttachingTo={1}
        AttachSettings=[{2}]
        PlacementTypes={3}
        ChildEntityToAttach={4}", local1) //(String format, Object[] args)
		return string
		throw new System.NullReferenceException()

		INSN_1827AF75B:

		INSN_1827AF77B:

		INSN_1827AF79B:

		INSN_1827AF7BB:

		INSN_1827AF7DB:


