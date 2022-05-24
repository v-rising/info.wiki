Type: TriangleBendSumJob


	Generated Pseudocode:

	Declaring Type: MagicaCloth.TriangleBendConstraint/TriangleBendSumJob
	System.Void Execute(System.Int32 pindex)
		Unity.Collections.NativeArray`1<MagicaCloth.PhysicsManagerParticleData/ParticleFlag> local2 = this.flagList
		ulong local3 = 0
		ulong local4 = 0

		System.Boolean local5 = this.IsValid()

		if (local5 != False)
		    ulong local6 = 0

		    System.Boolean local7 = this.IsFixed()

		    if (local7 == False)
		        Unity.Collections.NativeArray`1<System.Int32> local8 = this.teamIdList
		        System.Int64 local9 = this * 228


