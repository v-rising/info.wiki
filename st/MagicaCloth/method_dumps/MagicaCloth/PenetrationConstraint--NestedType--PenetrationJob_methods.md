Type: PenetrationJob


	Generated Pseudocode:

	Declaring Type: MagicaCloth.PenetrationConstraint/PenetrationJob
	System.Void Execute(System.Int32 index)
		Unity.Collections.NativeArray`1<Unity.Mathematics.float3> local2 = this.nextPosList
		Unity.Collections.NativeArray`1<Unity.Mathematics.float3> local3 = this.outNextPosList
		local3.m_Length = this
		Unity.Collections.NativeArray`1<MagicaCloth.PhysicsManagerParticleData/ParticleFlag> local4 = this.flagList

		if (local4 > 1)

		    if (local4 <= 6)

		        if (local4 <= 16)
		            Unity.Collections.NativeArray`1<System.Int32> local5 = this.teamIdList
		            System.Int64 local6 = this * 228
		              = local6.
		            this.transformIndexList.m_Length = constant6
		              = local6.
		            this.transformIndexList.m_Length = 
		              = local6.
		            this.transformIndexList.m_Length = constant6
		              = local6.
		            this.transformIndexList.m_Length = 
		              = local6.
		            this.transformIndexList.m_Length = constant6
		              = local6.
		            this.transformIndexList.m_Length = 
		            this.transformIndexList.m_Length = constant6
		              = local6.
		            this.transformIndexList.m_Length = constant6



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PenetrationConstraint/PenetrationJob
	Unity.Mathematics.float3 InverseSpherePosition(MagicaCloth.PenetrationConstraint/PenetrationData& data, System.Single teamScale, Unity.Mathematics.float3 scaleDirection, System.Single distance, System.Int32 cindex, System.Single cr)
		  = data.
		 += constant1
		  = data.
		  = data.
		  =  * .
		  = data.
		  = local7 * .
		  =  * .
		this.groupList = local9
		return this



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PenetrationConstraint/PenetrationJob
	Unity.Mathematics.float3 InverseSpherePenetration(Unity.Mathematics.float3 c, System.Single cr, Unity.Mathematics.float3 nextpos)
		ulong local5 = 0

		if (local5 <= )
		else
		endif
        
		this.groupList = local7
		return this


