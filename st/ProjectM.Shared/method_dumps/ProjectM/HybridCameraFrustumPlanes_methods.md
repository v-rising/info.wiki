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
            goto INSN_1818A1B50
        endif

		if (fRadius <= fRadius)
            goto INSN_1818A1B53
        endif

		INSN_1818A1B50:

		INSN_1818A1B53:
		System.Single single3 = vCenter.z
		fRadius = single
		single = fRadius
		  = single * .
		fRadius = single
		//UNKNOWN CLASS OFFSET READ HERE

		[instruction error - managed method being called is null]

		if (single3 != 0)
            goto INSN_1818A1BF8
        endif

		if (fRadius <= fRadius)
            goto INSN_1818A1BFC
        endif

		INSN_1818A1BF8:

		INSN_1818A1BFC:

		[instruction error - managed method being called is null]

		if (single3 != 0)
            goto INSN_1818A1C10
        endif

		if (fRadius <= single)
            goto INSN_1818A1C14
        endif

		INSN_1818A1C10:
		fRadius = single

		INSN_1818A1C14:

		[instruction error - managed method being called is null]

		if (single3 != 0)
            goto INSN_1818A1C27
        endif

		if (fRadius <= fRadius)
            goto INSN_1818A1C2A
        endif

		INSN_1818A1C27:

		INSN_1818A1C2A:
		ulong local11 = 0
		return single3


