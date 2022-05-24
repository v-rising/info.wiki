Type: InternalTileModelDependency


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelDependency
	System.String ToString()
		System.Object[] local1 = new System.Object[4]

		if (local1 != 0)

		    if (local1 == 0)
                goto INSN_184677348
            endif
		endif
        
		local1[0] = local1
		System.Int32 dependentOnIndex = this.DependentOnIndex

		if (dependentOnIndex == 0)
            goto INSN_18467726C
        endif

		if (dependentOnIndex == 0)
            goto INSN_184677368
        endif

		INSN_18467726C:
		local1[1] = dependentOnIndex
		ProjectM.CastleBuilding.Placement.GetPlacementResult/DependencyReason dependencyReason = this.DependencyReason

		if (dependencyReason == 0)
            goto INSN_1846772BD
        endif

		if (dependencyReason == 0)
            goto INSN_184677388
        endif

		INSN_1846772BD:
		local1[2] = dependencyReason
		System.Boolean blockSpawnFromDependency = this.BlockSpawnFromDependency

		if (blockSpawnFromDependency == False)
            goto INSN_18467730F
        endif

		if (blockSpawnFromDependency == False)
            goto INSN_1846773A8
        endif

		INSN_18467730F:
		local1[3] = blockSpawnFromDependency

		System.String string = System.String.Format("Index={0}
        DependentOnIndex={1}
        DependencyReason={2}
        BlockSpawnFromDependency={3}", local1) //(String format, Object[] args)
		return string
		throw new System.NullReferenceException()

		INSN_184677348:

		INSN_184677368:

		INSN_184677388:

		INSN_1846773A8:


