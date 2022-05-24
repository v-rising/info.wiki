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
                goto INSN_1827BABA7
            endif
		endif
        
		local1[0] = local1
		System.Boolean destroyWithParentWhenAttached = this.DestroyWithParentWhenAttached

		if (destroyWithParentWhenAttached == False)
            goto INSN_1827BAA26
        endif

		if (destroyWithParentWhenAttached == False)
            goto INSN_1827BABC7
        endif

		INSN_1827BAA26:
		local1[1] = destroyWithParentWhenAttached
		System.Boolean linkDestroyToParentWhenAttached = this.LinkDestroyToParentWhenAttached
		destroyWithParentWhenAttached = linkDestroyToParentWhenAttached

		if (linkDestroyToParentWhenAttached == False)
            goto INSN_1827BAA78
        endif

		if (linkDestroyToParentWhenAttached == False)
            goto INSN_1827BABE7
        endif

		INSN_1827BAA78:
		local1[2] = destroyWithParentWhenAttached
		System.Boolean restrictMoveWhenAttached = this.RestrictMoveWhenAttached
		destroyWithParentWhenAttached = restrictMoveWhenAttached

		if (restrictMoveWhenAttached == False)
            goto INSN_1827BAACA
        endif

		if (restrictMoveWhenAttached == False)
            goto INSN_1827BAC07
        endif

		INSN_1827BAACA:
		local1[3] = destroyWithParentWhenAttached
		System.Boolean restrictDismantleWhenAttached = this.RestrictDismantleWhenAttached
		destroyWithParentWhenAttached = restrictDismantleWhenAttached

		if (restrictDismantleWhenAttached == False)
            goto INSN_1827BAB1C
        endif

		if (restrictDismantleWhenAttached == False)
            goto INSN_1827BAC27
        endif

		INSN_1827BAB1C:
		local1[4] = destroyWithParentWhenAttached
		System.Boolean moveWithParentAlsoMovesOtherParents = this.MoveWithParentAlsoMovesOtherParents
		destroyWithParentWhenAttached = moveWithParentAlsoMovesOtherParents

		if (moveWithParentAlsoMovesOtherParents == False)
            goto INSN_1827BAB6E
        endif

		if (moveWithParentAlsoMovesOtherParents == False)
            goto INSN_1827BAC47
        endif

		INSN_1827BAB6E:
		local1[5] = destroyWithParentWhenAttached

		System.String string = System.String.Format("MoveWith={0}, 
        DestroyWith={1}, 
        LinkDestroy={2}, 
        RestrictMove={3}, 
        RestrictDistmantle={4}, 
        AlsoMovesOtherParents={5}", local1) //(String format, Object[] args)
		return string
		throw new System.NullReferenceException()

		INSN_1827BABA7:

		INSN_1827BABC7:

		INSN_1827BABE7:

		INSN_1827BAC07:

		INSN_1827BAC27:

		INSN_1827BAC47:


