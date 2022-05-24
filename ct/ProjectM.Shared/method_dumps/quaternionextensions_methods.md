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
                goto INSN_181BB42C0
            endif

		    if ( <= 1)
                goto INSN_181BB42C3
            endif

		    INSN_181BB42C0:

		    INSN_181BB42C3:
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
                        goto INSN_181CFE5EC
                    endif

		            if (local6 > local3)
                        goto INSN_181CFE5E1
                    endif

		            INSN_181CFE5EC:

		            if (local6 <= local4)
                        goto INSN_181CFE619
                    endif

		            if (local6 > local4)
                        goto INSN_181CFE610
                    endif

		            INSN_181CFE619:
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
                goto INSN_181CFEFA9
            endif

		    if (local1 > )
                goto INSN_181CFEFA0
            endif

		    INSN_181CFEFA9:

		    if (local1 <= constant3)
                goto INSN_181CFEFE9
            endif

		    if (local1 > constant3)
                goto INSN_181CFEFE0
            endif

		    INSN_181CFEFE9:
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
                goto INSN_181CFEF2F
            endif

		    if (local1 > angle)
                goto INSN_181CFEF26
            endif

		    INSN_181CFEF2F:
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
            goto INSN_181CFDF6D
        endif

		INSN_181CFDF6D:
		System.Single local5 =  * 57.295776
		ulong local6 = 0
		return local6


