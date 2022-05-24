Type: RangePenalties


	Generated Pseudocode:

	Declaring Type: ProjectM.RangePenalties
	System.Object Clone()

		System.Object object = base.MemberwiseClone()

		if (object == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local4 = 0
		endif
        
		ProjectM.CastlePenaltyRange range1 = this.Range1

		System.Object object2 = range1.Clone()

		if (object2 != 0)
            goto INSN_181208EB8
        endif

		INSN_181208EB8:
		//UNKNOWN CLASS OFFSET READ HERE
		ulong local9 = 0
		range1. = object2
		ProjectM.CastlePenaltyRange range2 = this.Range2

		System.Object object3 = range2.Clone()

		if (object3 != 0)
            goto INSN_181208F1E
        endif

		INSN_181208F1E:
		//UNKNOWN CLASS OFFSET READ HERE
		ulong local13 = 0
		range2. = object3
		ProjectM.CastlePenaltyRange range3 = this.Range3

		System.Object object4 = range3.Clone()

		if (object4 != 0)
            goto INSN_181208F84
        endif

		INSN_181208F84:
		//UNKNOWN CLASS OFFSET READ HERE
		ulong local17 = 0
		range3. = object4
		ProjectM.CastlePenaltyRange range4 = this.Range4

		System.Object object5 = range4.Clone()

		if (object5 != 0)
            goto INSN_181208FEA
        endif

		INSN_181208FEA:
		//UNKNOWN CLASS OFFSET READ HERE
		ulong local21 = 0
		range4. = object5
		ProjectM.CastlePenaltyRange range5 = this.Range5

		System.Object object6 = range5.Clone()

		if (object6 == 0)
            goto INSN_18120907E
        endif
		//UNKNOWN CLASS OFFSET READ HERE
		ulong local25 = 0

		INSN_18120907E:
		range5. = object6
		return object
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.RangePenalties
	System.Void .ctor()

		base..ctor()
		return


