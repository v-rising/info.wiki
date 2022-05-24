Type: DistanceJob


	Generated Pseudocode:

	Declaring Type: MagicaCloth.RestoreDistanceConstraint/DistanceJob
	System.Void Execute(System.Int32 index)
		Unity.Collections.NativeArray`1<Unity.Mathematics.float3> local2 = this.nextPosList
		ulong local3 = 0
		ulong local4 = 0
		Unity.Collections.NativeArray`1<Unity.Mathematics.float3> local5 = this.outNextPosList
		local5.m_Length = this
		Unity.Collections.NativeArray`1<MagicaCloth.PhysicsManagerParticleData/ParticleFlag> local6 = this.flagList

		System.Boolean local7 = this.IsValid()

		if (local7 != False)
		    ulong local8 = 0

		    System.Boolean local9 = this.IsFixed()

		    if (local9 == False)
		        Unity.Collections.NativeArray`1<System.Int32> local10 = this.teamIdList
		        System.Int64 local11 = this * 228
		          = local11.
		        this.frictionList = constant6
		          = local11.
		        this.frictionList = 
		          = local11.
		        this.frictionList = constant6
		          = local11.
		        this.frictionList = 
		          = local11.
		        this.frictionList = constant6
		          = local11.
		        this.frictionList = 
		        this.frictionList = constant6
		          = local11.
		        this.frictionList = constant6


