Type: HeartLimits


	Generated Pseudocode:

	Declaring Type: ProjectM.HeartLimits
	System.Object Clone()

		System.Object object = base.MemberwiseClone()

		if (object == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local4 = 0
		endif
        
		ProjectM.HeartLevelLimit level1 = this.Level1

		System.Object object2 = level1.MemberwiseClone()

		if (object2 != 0)
            goto INSN_1833C5888
        endif

		INSN_1833C5888:
		//UNKNOWN CLASS OFFSET READ HERE
		ulong local9 = 0
		level1. = object2
		ProjectM.HeartLevelLimit level2 = this.Level2

		System.Object object3 = level2.MemberwiseClone()

		if (object3 != 0)
            goto INSN_1833C58EE
        endif

		INSN_1833C58EE:
		//UNKNOWN CLASS OFFSET READ HERE
		ulong local13 = 0
		level2. = object3
		ProjectM.HeartLevelLimit level3 = this.Level3

		System.Object object4 = level3.MemberwiseClone()

		if (object4 != 0)
            goto INSN_1833C5954
        endif

		INSN_1833C5954:
		//UNKNOWN CLASS OFFSET READ HERE
		ulong local17 = 0
		level3. = object4
		ProjectM.HeartLevelLimit level4 = this.Level4

		System.Object object5 = level4.MemberwiseClone()

		if (object5 == 0)
            goto INSN_1833C59E8
        endif
		//UNKNOWN CLASS OFFSET READ HERE
		ulong local21 = 0

		INSN_1833C59E8:
		level4. = object5
		return object
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.HeartLimits
	System.Void .ctor()

		base..ctor()
		return


