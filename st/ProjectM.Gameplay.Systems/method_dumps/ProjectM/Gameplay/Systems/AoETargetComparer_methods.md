Type: AoETargetComparer


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.AoETargetComparer
	System.Int32 Compare(ProjectM.Gameplay.Systems.AoETarget a, ProjectM.Gameplay.Systems.AoETarget b)

		if ( != 0)

		    if ( == 0)
                goto INSN_180ECA463
            endif
		endif
        

		if ( == 0)
            goto INSN_180ECA402
        endif

		if ( == 0)
            goto INSN_180ECA459
        endif

		INSN_180ECA402:

		System.Int32 int32 = .CompareTo()
		return int32

		INSN_180ECA459:
		return 1

		INSN_180ECA463:
		return -1


