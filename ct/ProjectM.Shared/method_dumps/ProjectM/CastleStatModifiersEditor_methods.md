Type: CastleStatModifiersEditor


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleStatModifiersEditor
	System.Object Clone()

		System.Object object = base.MemberwiseClone()

		if (object == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local4 = 0
		endif
        
		ProjectM.RangePenalties pylonPenalties = this.PylonPenalties

		System.Object object2 = pylonPenalties.Clone()

		if (object2 != 0)
            goto INSN_1827BB684
        endif

		INSN_1827BB684:
		//UNKNOWN CLASS OFFSET READ HERE
		ulong local9 = 0
		pylonPenalties. = object2
		ProjectM.RangePenalties floorPenalties = this.FloorPenalties

		System.Object object3 = floorPenalties.Clone()

		if (object3 != 0)
            goto INSN_1827BB6EA
        endif

		INSN_1827BB6EA:
		//UNKNOWN CLASS OFFSET READ HERE
		ulong local13 = 0
		floorPenalties. = object3
		ProjectM.HeartLimits heartLimits = this.HeartLimits

		System.Object object4 = heartLimits.Clone()

		if (object4 == 0)
            goto INSN_1827BB77E
        endif
		//UNKNOWN CLASS OFFSET READ HERE
		ulong local17 = 0

		INSN_1827BB77E:
		heartLimits. = object4
		return object
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleStatModifiersEditor
	System.Void .ctor()

		base..ctor()
		return


