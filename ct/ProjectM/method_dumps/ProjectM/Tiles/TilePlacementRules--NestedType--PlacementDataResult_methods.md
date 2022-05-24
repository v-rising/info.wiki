Type: PlacementDataResult


	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TilePlacementRules/PlacementDataResult
	System.Boolean CanPlace()

		if (constant1 != 0)

		    if (this.IsRestricted == False)
		        return True
		    endif
            
		    ulong local1 = 0
		    return local1



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TilePlacementRules/PlacementDataResult
	System.String ToString()
		System.Object[] local1 = new System.Object[4]

		if (local1 != 0)

		    if (local1 == 0)
                goto INSN_181D03393
            endif
		endif
        
		local1[0] = local1
		System.Boolean isRestricted = this.IsRestricted

		if (isRestricted == False)
            goto INSN_181D032B6
        endif

		if (isRestricted == False)
            goto INSN_181D033B3
        endif

		INSN_181D032B6:
		local1[1] = isRestricted
		System.Boolean isReplacing = this.IsReplacing
		isRestricted = isReplacing

		if (isReplacing == False)
            goto INSN_181D03308
        endif

		if (isReplacing == False)
            goto INSN_181D033D3
        endif

		INSN_181D03308:
		local1[2] = isRestricted
		System.Boolean isAttachingTo = this.IsAttachingTo
		isRestricted = isAttachingTo

		if (isAttachingTo == False)
            goto INSN_181D0335A
        endif

		if (isAttachingTo == False)
            goto INSN_181D033F3
        endif

		INSN_181D0335A:
		local1[3] = isRestricted

		System.String string = System.String.Format("RequirementsMet={0}
        IsRestricted={1}
        IsReplacing={2}
        IsAttaching={3}", local1) //(String format, Object[] args)
		return string
		throw new System.NullReferenceException()

		INSN_181D03393:

		INSN_181D033B3:

		INSN_181D033D3:

		INSN_181D033F3:


