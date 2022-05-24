Type: AimPrediction


	Generated Pseudocode:

	Declaring Type: ProjectM.AimPrediction
	static Unity.Mathematics.float2 FirstOrderIntercept(Unity.Mathematics.float2 shooterPosition, Unity.Mathematics.float2 shooterVelocity, System.Single shotSpeed, Unity.Mathematics.float2 targetPosition, Unity.Mathematics.float2 targetVelocity)

		System.Single single = ProjectM.AimPrediction.FirstOrderInterceptTime(shotSpeed, shooterVelocity, null) //(Single shotSpeed, float2 targetRelativePosition, float2 targetRelativeVelocity)
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.AimPrediction
	static System.Single FirstOrderInterceptTime(System.Single shotSpeed, Unity.Mathematics.float2 targetRelativePosition, Unity.Mathematics.float2 targetRelativeVelocity)
		ulong local3 = 0
		System.Single local4 =  * 4

		if ( <= local3)

		    if (local3 <= )
		        ulong local6 = 0

		        System.Single single = Unity.Mathematics.math.max(local4, local6) //(Single x, Single y)
		    else

		        if ( > local3)
                    goto INSN_1822C53A3
                endif
		        ulong local10 = 0

		        System.Single single2 = Unity.Mathematics.math.max(local4, local10) //(Single x, Single y)
		    endif
            
		    return single2

		    INSN_1822C53A3:

		    [instruction error - managed method being called is null]

		    if ( != 0)
                goto INSN_1822C53B9
            endif

		    if (constant3 > constant2)
                goto INSN_1822C53B9
            endif

		    INSN_1822C53B9:

		    if (constant3 <= constant5)
		        ulong local15 = 0

		        [instruction error - managed method being called is null]

		        if ( != 0)
                    goto INSN_1822C541F
                endif

		        if (constant7 <= local15)
                    goto INSN_1822C5422
                endif

		        INSN_1822C541F:

		        INSN_1822C5422:
		    endif
            


