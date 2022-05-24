Type: AttachTileModelData


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.AttachTileModelData
	System.String ToString()
		System.Object[] local1 = new System.Object[5]

		if (local1 != 0)

		    if (local1 == 0)
                goto INSN_180FB292B
            endif
		endif
        
		local1[0] = local1
		ProjectM.CastleBuilding.Placement.PlacementEntityId parentEntityAttachingTo = this.ParentEntityAttachingTo

		if (local1 == 0)
            goto INSN_180FB27CA
        endif

		if (local1 == 0)
            goto INSN_180FB294B
        endif

		INSN_180FB27CA:
		local1[1] = local1
		ProjectM.CastleBuilding.CastleBuildingAttachSettings attachSettings = this.AttachSettings
		System.Boolean restrictDismantleWhenAttached = this.AttachSettings.RestrictDismantleWhenAttached

		if (restrictDismantleWhenAttached == False)
            goto INSN_180FB282D
        endif

		if (restrictDismantleWhenAttached == False)
            goto INSN_180FB296B
        endif

		INSN_180FB282D:
		local1[2] = restrictDismantleWhenAttached
		ProjectM.Tiles.PlacementTypeData placementTypes = this.PlacementTypes
		ProjectM.Tiles.PlacementTypeFloorFlags floorFlags = this.PlacementTypes.FloorFlags

		if (restrictDismantleWhenAttached == False)
            goto INSN_180FB2889
        endif

		if (restrictDismantleWhenAttached == False)
            goto INSN_180FB298B
        endif

		INSN_180FB2889:
		local1[3] = restrictDismantleWhenAttached
		ProjectM.Tiles.PlacementTypeData attachTo = this.AttachTo
		ProjectM.Tiles.PlacementTypeFloorFlags floorFlags2 = this.AttachTo.FloorFlags

		if (restrictDismantleWhenAttached == False)
            goto INSN_180FB28E5
        endif

		if (restrictDismantleWhenAttached == False)
            goto INSN_180FB29AB
        endif

		INSN_180FB28E5:
		local1[4] = restrictDismantleWhenAttached

		System.String string = System.String.Format("ChildEntityToAttach={0}
        ParentEntityAttachingTo={1}
        AttachSettings=[{2}]
        PlacementTypes={3}
        ChildEntityToAttach={4}", local1) //(String format, Object[] args)
		return string
		throw new System.NullReferenceException()

		INSN_180FB292B:

		INSN_180FB294B:

		INSN_180FB296B:

		INSN_180FB298B:

		INSN_180FB29AB:


