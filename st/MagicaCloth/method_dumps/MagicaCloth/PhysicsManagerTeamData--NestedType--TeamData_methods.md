Type: TeamData


	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerTeamData/TeamData
	System.Boolean IsActive()
		System.UInt32 flag = this.flag
		return flag



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerTeamData/TeamData
	System.Boolean IsRunning()
		System.Boolean local1 = this.updateCount > 0
		return local1



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerTeamData/TeamData
	System.Boolean IsUpdate(System.Int32 runCount)
		System.Boolean local2 = runCount < this.updateCount
		return local2



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerTeamData/TeamData
	System.Boolean IsInterpolate()
		return 



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerTeamData/TeamData
	System.Boolean IsPhysicsUpdate()
		return 



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerTeamData/TeamData
	System.Boolean IsFlag(System.UInt32 flag)
		return 



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerTeamData/TeamData
	System.Void SetFlag(System.UInt32 flag, System.Boolean sw)
		System.UInt32 flag = this.flag

		if (sw == False)
		    this.flag = flag
		    return
		endif
        
		this.flag = flag
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerTeamData/TeamData
	System.Boolean IsReset()
		return 



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerTeamData/TeamData
	System.Boolean IsPause()
		return 


