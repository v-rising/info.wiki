Type: AoETargetComparer


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.AoETargetComparer
	System.Int32 Compare(ProjectM.Gameplay.Systems.AoETarget a, ProjectM.Gameplay.Systems.AoETarget b)

		if ( != 0)

		    if ( == 0)
                goto INSN_1826F4D33
            endif
		endif
        

		if ( == 0)
            goto INSN_1826F4CD2
        endif

		if ( == 0)
            goto INSN_1826F4D29
        endif

		INSN_1826F4CD2:

		System.Int32 int32 = .CompareTo()
		return int32

		INSN_1826F4D29:
		return 1

		INSN_1826F4D33:
		return -1


