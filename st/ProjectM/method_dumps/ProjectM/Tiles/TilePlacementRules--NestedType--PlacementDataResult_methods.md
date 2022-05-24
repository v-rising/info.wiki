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
                goto INSN_1847C9123
            endif
		endif
        
		local1[0] = local1
		System.Boolean isRestricted = this.IsRestricted

		if (isRestricted == False)
            goto INSN_1847C9046
        endif

		if (isRestricted == False)
            goto INSN_1847C9143
        endif

		INSN_1847C9046:
		local1[1] = isRestricted
		System.Boolean isReplacing = this.IsReplacing
		isRestricted = isReplacing

		if (isReplacing == False)
            goto INSN_1847C9098
        endif

		if (isReplacing == False)
            goto INSN_1847C9163
        endif

		INSN_1847C9098:
		local1[2] = isRestricted
		System.Boolean isAttachingTo = this.IsAttachingTo
		isRestricted = isAttachingTo

		if (isAttachingTo == False)
            goto INSN_1847C90EA
        endif

		if (isAttachingTo == False)
            goto INSN_1847C9183
        endif

		INSN_1847C90EA:
		local1[3] = isRestricted

		System.String string = System.String.Format("RequirementsMet={0}
        IsRestricted={1}
        IsReplacing={2}
        IsAttaching={3}", local1) //(String format, Object[] args)
		return string
		throw new System.NullReferenceException()

		INSN_1847C9123:

		INSN_1847C9143:

		INSN_1847C9163:

		INSN_1847C9183:


