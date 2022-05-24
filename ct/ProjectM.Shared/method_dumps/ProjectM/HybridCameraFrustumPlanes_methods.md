Type: HybridCameraFrustumPlanes


	Generated Pseudocode:

	Declaring Type: ProjectM.HybridCameraFrustumPlanes
	static System.Single DistanceToPlane(Unity.Mathematics.float4 vPlane, Unity.Mathematics.float3 vPoint)
		System.Single single = vPoint.z
		  =  * .
		return constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridCameraFrustumPlanes
	static System.Boolean IsSphereInsideFrustum(Unity.Collections.NativeArray`1<Unity.Mathematics.float4> vPlanes, Unity.Mathematics.float3 vCenter, System.Single fRadius)
		System.Single single = vCenter.z
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		  = fRadius * .
		fRadius = single

		[instruction error - managed method being called is null]

		if (single == 0)

		    if (single > )
		    endif
            
		endif
        
		//UNKNOWN CLASS OFFSET READ HERE
		System.Single single2 = vCenter.z
		fRadius = single
		single = fRadius
		  = single * .
		fRadius = single
		//UNKNOWN CLASS OFFSET READ HERE
		single = fRadius
		  = single * .

		[instruction error - managed method being called is null]

		if (single2 != 0)
            goto INSN_1833C8A10
        endif

		if (fRadius <= fRadius)
            goto INSN_1833C8A13
        endif

		INSN_1833C8A10:

		INSN_1833C8A13:
		System.Single single3 = vCenter.z
		fRadius = single
		single = fRadius
		  = single * .
		fRadius = single
		//UNKNOWN CLASS OFFSET READ HERE

		[instruction error - managed method being called is null]

		if (single3 != 0)
            goto INSN_1833C8AB8
        endif

		if (fRadius <= fRadius)
            goto INSN_1833C8ABC
        endif

		INSN_1833C8AB8:

		INSN_1833C8ABC:

		[instruction error - managed method being called is null]

		if (single3 != 0)
            goto INSN_1833C8AD0
        endif

		if (fRadius <= single)
            goto INSN_1833C8AD4
        endif

		INSN_1833C8AD0:
		fRadius = single

		INSN_1833C8AD4:

		[instruction error - managed method being called is null]

		if (single3 != 0)
            goto INSN_1833C8AE7
        endif

		if (fRadius <= fRadius)
            goto INSN_1833C8AEA
        endif

		INSN_1833C8AE7:

		INSN_1833C8AEA:
		ulong local11 = 0
		return single3


