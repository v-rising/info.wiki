Type: InternalTileModelDependency


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelDependency
	System.String ToString()
		System.Object[] local1 = new System.Object[4]

		if (local1 != 0)

		    if (local1 == 0)
                goto INSN_1819621C8
            endif
		endif
        
		local1[0] = local1
		System.Int32 dependentOnIndex = this.DependentOnIndex

		if (dependentOnIndex == 0)
            goto INSN_1819620EC
        endif

		if (dependentOnIndex == 0)
            goto INSN_1819621E8
        endif

		INSN_1819620EC:
		local1[1] = dependentOnIndex
		ProjectM.CastleBuilding.Placement.GetPlacementResult/DependencyReason dependencyReason = this.DependencyReason

		if (dependencyReason == 0)
            goto INSN_18196213D
        endif

		if (dependencyReason == 0)
            goto INSN_181962208
        endif

		INSN_18196213D:
		local1[2] = dependencyReason
		System.Boolean blockSpawnFromDependency = this.BlockSpawnFromDependency

		if (blockSpawnFromDependency == False)
            goto INSN_18196218F
        endif

		if (blockSpawnFromDependency == False)
            goto INSN_181962228
        endif

		INSN_18196218F:
		local1[3] = blockSpawnFromDependency

		System.String string = System.String.Format("Index={0}
        DependentOnIndex={1}
        DependencyReason={2}
        BlockSpawnFromDependency={3}", local1) //(String format, Object[] args)
		return string
		throw new System.NullReferenceException()

		INSN_1819621C8:

		INSN_1819621E8:

		INSN_181962208:

		INSN_181962228:


