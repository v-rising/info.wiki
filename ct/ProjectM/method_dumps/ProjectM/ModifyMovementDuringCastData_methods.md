Type: ModifyMovementDuringCastData


	Generated Pseudocode:

	Declaring Type: ProjectM.ModifyMovementDuringCastData
	System.Single get_TotalDuration()
		System.Single duration = this.Duration
		return duration



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifyMovementDuringCastData
	System.Single Evaluate(System.Single time, System.Single baseValue)
		System.Single inDuration = this.InDuration

		[instruction error - managed method being called is null]

		if ( == 0)

		    if (time > inDuration)
		    endif
            
		    time = inDuration
		endif
        

		[instruction error - managed method being called is null]
		ulong local6 = 0

		if ( != 0)
            goto INSN_1835C813F
        endif

		if (local6 <= time)
            goto INSN_1835C8142
        endif

		INSN_1835C813F:
		ulong local7 = 0

		INSN_1835C8142:
		System.Single inDuration2 = this.InDuration

		if (inDuration2 > local7)
            goto INSN_1835C819F
        endif
		time = inDuration2

		if (time > local7)
            goto INSN_1835C8196
        endif
		System.Single outDuration = this.OutDuration

		if (outDuration <= local6)
            goto INSN_1835C817E
        endif

		INSN_1835C817E:
		outDuration = baseValue
		System.Single local11 = outDuration * this.MovementSpeedMultiplier
		local11 = baseValue

		INSN_1835C8196:
		System.Single local12 = baseValue * this.MovementSpeedMultiplier
		local11 = local12

		INSN_1835C819F:

		if (inDuration2 <= local6)
            goto INSN_1835C81B3
        endif

		INSN_1835C81B3:
		local11 = local12
		System.Single local13 = local11 * this.MovementSpeedMultiplier
		return local13


