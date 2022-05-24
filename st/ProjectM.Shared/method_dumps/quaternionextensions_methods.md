Type: quaternionextensions


	Generated Pseudocode:

	Declaring Type: quaternionextensions
	static Unity.Mathematics.quaternion RotateTowards(Unity.Mathematics.quaternion from, Unity.Mathematics.quaternion to, System.Single maxDegreesDelta)

		[instruction error - managed method being called is null]

		if ( == 0)

		    if (1 <= local4)
		    endif
            
		    ulong local5 = 0
		    ulong local6 = 0
		    System.Single local7 = local5 * 57.295776

		    [instruction error - managed method being called is null]

		    if (Math != 0)
                goto INSN_18068AA00
            endif

		    if ( <= 1)
                goto INSN_18068AA03
            endif

		    INSN_18068AA00:

		    INSN_18068AA03:
		    from.value = local6
		    return from



	Generated Pseudocode:

	Declaring Type: quaternionextensions
	static System.Single Angle(Unity.Mathematics.quaternion a, Unity.Mathematics.quaternion b)

		[instruction error - managed method being called is null]

		if ( == 0)

		    if (1 > local3)
		    endif
            
		endif
        
		System.Single local4 = local3 * 57.295776
		return local4



	Generated Pseudocode:

	Declaring Type: quaternionextensions
	static Unity.Mathematics.float3 GetForward(Unity.Mathematics.quaternion& quaternion)
		  = .
		  =  * .
		  =  * .
		  =  * .
		  = local1 * .
		  = .
		quaternion. = local1
		return quaternion



	Generated Pseudocode:

	Declaring Type: quaternionextensions
	static Unity.Mathematics.float3 GetBackward(Unity.Mathematics.quaternion& quaternion)
		  = .
		  =  * .
		  =  * .
		  =  * .
		  = local1 * .
		  = .
		quaternion. = local1
		return quaternion



	Generated Pseudocode:

	Declaring Type: quaternionextensions
	static Unity.Mathematics.float3 GetRight(Unity.Mathematics.quaternion& quaternion)
		  = .
		  =  * .
		  =  * .
		  =  * .
		  = local1 * .
		  = .
		quaternion. = local1
		return quaternion



	Generated Pseudocode:

	Declaring Type: quaternionextensions
	static Unity.Mathematics.float3 GetLeft(Unity.Mathematics.quaternion& quaternion)
		  = .
		  =  * .
		  =  * .
		  =  * .
		  = local1 * .
		  = .
		quaternion. = local1
		return quaternion



	Generated Pseudocode:

	Declaring Type: quaternionextensions
	static Unity.Mathematics.float3 GetUp(Unity.Mathematics.quaternion& quaternion)
		  = .
		  =  * .
		  =  * .
		  =  * .
		  = local1 * .
		  = .
		quaternion. = local1
		return quaternion



	Generated Pseudocode:

	Declaring Type: quaternionextensions
	static Unity.Mathematics.float3 GetDown(Unity.Mathematics.quaternion& quaternion)
		  = .
		  =  * .
		  =  * .
		  =  * .
		  = local1 * .
		  = .
		quaternion. = local1
		return quaternion



	Generated Pseudocode:

	Declaring Type: quaternionextensions
	static Unity.Mathematics.float3 GetEulerAngles(Unity.Mathematics.quaternion& rotation)
		System.Single local1 =  * 0.4995

		if ( <= local1)
		    System.Single local2 =  * -0.4995

		    if (local2 <= )
		        ulong local3 = 0
		        ulong local4 = 0
		        ulong local5 = 0
		        ulong local6 = 0

		        if (local6 > local5)

		            if (local6 <= local5)
		            endif
                    

		            if (local6 <= local3)
                        goto INSN_18079650C
                    endif

		            if (local6 > local3)
                        goto INSN_180796501
                    endif

		            INSN_18079650C:

		            if (local6 <= local4)
                        goto INSN_180796539
                    endif

		            if (local6 > local4)
                        goto INSN_180796530
                    endif

		            INSN_180796539:
		        else
		            ulong local7 = 0
		            ulong local8 = 0

		            if (local8 > local7)

		                if (local8 <= local7)
		                else
		                    ulong local11 = 0
		                    ulong local12 = 0

		                    if (local12 > local11)

		                        if (local12 <= local11)
		                        endif
                                
		                    endif
                            
		                    rotation. = local13
		                    return rotation



	Generated Pseudocode:

	Declaring Type: quaternionextensions
	static Unity.Mathematics.float3 NormalizeAngles(Unity.Mathematics.float3 angles)
		ulong local1 = 0

		if (local1 > )

		    if (local1 <= )
		    endif
            

		    if (local1 <= )
                goto INSN_180796EC9
            endif

		    if (local1 > )
                goto INSN_180796EC0
            endif

		    INSN_180796EC9:

		    if (local1 <= constant3)
                goto INSN_180796F09
            endif

		    if (local1 > constant3)
                goto INSN_180796F00
            endif

		    INSN_180796F09:
		    il2cppMethodInfo. = 0
		    angles.z = 
		    return angles



	Generated Pseudocode:

	Declaring Type: quaternionextensions
	static System.Single NormalizeAngle(System.Single angle)

		if (angle > 6.2831854820251465)

		    if (angle <= 6.2831854820251465)
		    endif
            
		    ulong local1 = 0

		    if (local1 <= angle)
                goto INSN_180796E4F
            endif

		    if (local1 > angle)
                goto INSN_180796E46
            endif

		    INSN_180796E4F:
		    return angle



	Generated Pseudocode:

	Declaring Type: quaternionextensions
	static System.Single SqrMagnitude(Unity.Mathematics.float2 vector)
		return constant1



	Generated Pseudocode:

	Declaring Type: quaternionextensions
	static System.Single Angle(Unity.Mathematics.float2 from, Unity.Mathematics.float2 to)
		ulong local2 = 0
		  =  * .
		  =  * .

		[instruction error - managed method being called is null]

		if (Math == 0)
		endif
        

		[instruction error - managed method being called is null]

		if (Math != 0)
            goto INSN_180795E8D
        endif

		INSN_180795E8D:
		System.Single local5 =  * 57.295776
		ulong local6 = 0
		return local6


