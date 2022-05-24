Type: WindData


	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerWindData/WindData
	System.Boolean IsFlag(System.UInt32 flag)
		return 



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerWindData/WindData
	System.Void SetFlag(System.UInt32 flag, System.Boolean sw)
		System.UInt32 flag = this.flag

		if (sw == False)
		    this.flag = flag
		    return
		endif
        
		this.flag = flag
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerWindData/WindData
	System.Void SetEnable(System.Boolean sw)
		System.UInt32 flag = this.flag
		this.flag = flag
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerWindData/WindData
	System.Boolean IsActive()
		System.UInt32 flag = this.flag
		return flag


