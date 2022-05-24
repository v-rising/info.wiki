Type: PlayerInteractionSettings


	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerInteractionSettings
	ProjectM.PlayerInteractionSettings/StructData Convert()

		ProjectM.StartEndTimeData/StructData structData = .Convert()

		ProjectM.StartEndTimeData/StructData structData2 = .Convert()

		ProjectM.StartEndTimeData/StructData structData3 = .Convert()

		ProjectM.StartEndTimeData/StructData structData4 = .Convert()
		this. = local9
		this.TimeZone = structData4
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerInteractionSettings
	System.Object Clone()

		System.Object object = base.MemberwiseClone()

		if (object == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local4 = 0
		endif
        
		ProjectM.StartEndTimeData vSCastleWeekdayTime = this.VSCastleWeekdayTime

		System.Object object2 = vSCastleWeekdayTime.Clone()

		if (object2 != 0)
            goto INSN_1811FBA78
        endif

		INSN_1811FBA78:
		//UNKNOWN CLASS OFFSET READ HERE
		ulong local9 = 0
		vSCastleWeekdayTime. = object2
		ProjectM.StartEndTimeData vSCastleWeekendTime = this.VSCastleWeekendTime

		System.Object object3 = vSCastleWeekendTime.Clone()

		if (object3 != 0)
            goto INSN_1811FBADE
        endif

		INSN_1811FBADE:
		//UNKNOWN CLASS OFFSET READ HERE
		ulong local13 = 0
		vSCastleWeekendTime. = object3
		ProjectM.StartEndTimeData vSPlayerWeekdayTime = this.VSPlayerWeekdayTime

		System.Object object4 = vSPlayerWeekdayTime.Clone()

		if (object4 != 0)
            goto INSN_1811FBB44
        endif

		INSN_1811FBB44:
		//UNKNOWN CLASS OFFSET READ HERE
		ulong local17 = 0
		vSPlayerWeekdayTime. = object4
		ProjectM.StartEndTimeData vSPlayerWeekendTime = this.VSPlayerWeekendTime

		System.Object object5 = vSPlayerWeekendTime.Clone()

		if (object5 == 0)
            goto INSN_1811FBBD8
        endif
		//UNKNOWN CLASS OFFSET READ HERE
		ulong local21 = 0

		INSN_1811FBBD8:
		vSPlayerWeekendTime. = object5
		return object
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerInteractionSettings
	System.Void .ctor()

		base..ctor()
		return


