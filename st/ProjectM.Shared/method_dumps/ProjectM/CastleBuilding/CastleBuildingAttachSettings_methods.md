Type: CastleBuildingAttachSettings


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingAttachSettings
	static ProjectM.CastleBuilding.CastleBuildingAttachSettings Default()
		il2cppMethodInfo. = local0
		il2cppMethodInfo. = local1
		return il2cppMethodInfo



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingAttachSettings
	System.String ToString()
		System.Object[] local1 = new System.Object[6]

		if (local1 != 0)

		    if (local1 == 0)
                goto INSN_180FBDD97
            endif
		endif
        
		local1[0] = local1
		System.Boolean destroyWithParentWhenAttached = this.DestroyWithParentWhenAttached

		if (destroyWithParentWhenAttached == False)
            goto INSN_180FBDC16
        endif

		if (destroyWithParentWhenAttached == False)
            goto INSN_180FBDDB7
        endif

		INSN_180FBDC16:
		local1[1] = destroyWithParentWhenAttached
		System.Boolean linkDestroyToParentWhenAttached = this.LinkDestroyToParentWhenAttached
		destroyWithParentWhenAttached = linkDestroyToParentWhenAttached

		if (linkDestroyToParentWhenAttached == False)
            goto INSN_180FBDC68
        endif

		if (linkDestroyToParentWhenAttached == False)
            goto INSN_180FBDDD7
        endif

		INSN_180FBDC68:
		local1[2] = destroyWithParentWhenAttached
		System.Boolean restrictMoveWhenAttached = this.RestrictMoveWhenAttached
		destroyWithParentWhenAttached = restrictMoveWhenAttached

		if (restrictMoveWhenAttached == False)
            goto INSN_180FBDCBA
        endif

		if (restrictMoveWhenAttached == False)
            goto INSN_180FBDDF7
        endif

		INSN_180FBDCBA:
		local1[3] = destroyWithParentWhenAttached
		System.Boolean restrictDismantleWhenAttached = this.RestrictDismantleWhenAttached
		destroyWithParentWhenAttached = restrictDismantleWhenAttached

		if (restrictDismantleWhenAttached == False)
            goto INSN_180FBDD0C
        endif

		if (restrictDismantleWhenAttached == False)
            goto INSN_180FBDE17
        endif

		INSN_180FBDD0C:
		local1[4] = destroyWithParentWhenAttached
		System.Boolean moveWithParentAlsoMovesOtherParents = this.MoveWithParentAlsoMovesOtherParents
		destroyWithParentWhenAttached = moveWithParentAlsoMovesOtherParents

		if (moveWithParentAlsoMovesOtherParents == False)
            goto INSN_180FBDD5E
        endif

		if (moveWithParentAlsoMovesOtherParents == False)
            goto INSN_180FBDE37
        endif

		INSN_180FBDD5E:
		local1[5] = destroyWithParentWhenAttached

		System.String string = System.String.Format("MoveWith={0}, 
        DestroyWith={1}, 
        LinkDestroy={2}, 
        RestrictMove={3}, 
        RestrictDistmantle={4}, 
        AlsoMovesOtherParents={5}", local1) //(String format, Object[] args)
		return string
		throw new System.NullReferenceException()

		INSN_180FBDD97:

		INSN_180FBDDB7:

		INSN_180FBDDD7:

		INSN_180FBDDF7:

		INSN_180FBDE17:

		INSN_180FBDE37:


