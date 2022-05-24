Type: SpringJob


	Generated Pseudocode:

	Declaring Type: MagicaCloth.SpringConstraint/SpringJob
	System.Void Execute(System.Int32 index)
		Unity.Collections.NativeArray`1<MagicaCloth.PhysicsManagerParticleData/ParticleFlag> local2 = this.flagList
		ulong local3 = 0

		System.Boolean local4 = this.IsValid()

		if (local4 != False)
		    ulong local5 = 0

		    System.Boolean local6 = this.IsFixed()

		    if (local6 == False)
		        Unity.Collections.NativeArray`1<System.Int32> local7 = this.teamIdList
		        System.Int64 local8 = this * 228


