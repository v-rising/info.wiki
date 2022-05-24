Type: QuaTools


	Generated Pseudocode:

	Declaring Type: RootMotion.QuaTools
	static UnityEngine.Quaternion Lerp(UnityEngine.Quaternion fromRotation, UnityEngine.Quaternion toRotation, System.Single weight)
		ulong local3 = 0

		if (local3 < )

		    UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Lerp()
		    fromRotation.x = constant6
		    return fromRotation
		endif
        
		fromRotation.x = constant7
		return fromRotation



	Generated Pseudocode:

	Declaring Type: RootMotion.QuaTools
	static UnityEngine.Quaternion Slerp(UnityEngine.Quaternion fromRotation, UnityEngine.Quaternion toRotation, System.Single weight)
		ulong local3 = 0

		if (local3 < )

		    UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Slerp()
		    fromRotation.x = constant6
		    return fromRotation
		endif
        
		fromRotation.x = constant7
		return fromRotation



	Generated Pseudocode:

	Declaring Type: RootMotion.QuaTools
	static UnityEngine.Quaternion LinearBlend(UnityEngine.Quaternion q, System.Single weight)
		ulong local2 = 0

		if (local2 < )

		    UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity

		    UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Lerp()
		else

		    UnityEngine.Quaternion identity2 = UnityEngine.Quaternion.identity
		    q.x = constant8
		endif
        
		return q



	Generated Pseudocode:

	Declaring Type: RootMotion.QuaTools
	static UnityEngine.Quaternion SphericalBlend(UnityEngine.Quaternion q, System.Single weight)
		ulong local2 = 0

		if (local2 < )

		    UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity

		    UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Slerp()
		else

		    UnityEngine.Quaternion identity2 = UnityEngine.Quaternion.identity
		    q.x = constant8
		endif
        
		return q



	Generated Pseudocode:

	Declaring Type: RootMotion.QuaTools
	static UnityEngine.Quaternion FromToAroundAxis(UnityEngine.Vector3 fromDirection, UnityEngine.Vector3 toDirection, UnityEngine.Vector3 axis)
		ulong local7 = 0

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.FromToRotation(fromDirection, toDirection) //(Vector3 fromDirection, Vector3 toDirection)

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero

		UnityEngine.Quaternion.Internal_ToAxisAngleRad()
		System.Single local13 =  * 57.29578
		  =  * .

		if (local7 > )
		endif
        

		UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.AngleAxis()
		fromDirection.x = constant5
		return fromDirection



	Generated Pseudocode:

	Declaring Type: RootMotion.QuaTools
	static UnityEngine.Quaternion RotationToLocalSpace(UnityEngine.Quaternion space, UnityEngine.Quaternion rotation)

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Inverse()

		UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.op_Multiply()

		UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.Inverse()
		space.x = constant13
		return space



	Generated Pseudocode:

	Declaring Type: RootMotion.QuaTools
	static UnityEngine.Quaternion FromToRotation(UnityEngine.Quaternion from, UnityEngine.Quaternion to)

		System.Boolean boolean = UnityEngine.Quaternion.op_Equality()

		if (boolean == False)

		    UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Inverse()

		    UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.op_Multiply()
		else

		    UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity
		endif
        
		from.x = constant15
		return from



	Generated Pseudocode:

	Declaring Type: RootMotion.QuaTools
	static UnityEngine.Vector3 GetAxis(UnityEngine.Vector3 v)

		UnityEngine.Vector3 right = UnityEngine.Vector3.right

		UnityEngine.Vector3 right2 = UnityEngine.Vector3.right
		ulong local8 = 0
		ulong local9 = 0
		  =  * .

		UnityEngine.Vector3 up = UnityEngine.Vector3.up
		  = local9 * .

		if (local9 > )

		    UnityEngine.Vector3 up2 = UnityEngine.Vector3.up
		endif
        

		UnityEngine.Vector3 forward = UnityEngine.Vector3.forward
		  = local9 * .
		ulong local20 = 0

		if (local20 <= )
            goto INSN_184FEF59D
        endif

		UnityEngine.Vector3 forward2 = UnityEngine.Vector3.forward
		System.Single single = forward2.z

		INSN_184FEF59D:

		if (1 == 0)
            goto INSN_184FEF5CD
        endif

		INSN_184FEF5CD:
		v.z = single
		return v



	Generated Pseudocode:

	Declaring Type: RootMotion.QuaTools
	static UnityEngine.Quaternion ClampRotation(UnityEngine.Quaternion rotation, System.Single clampWeight, System.Int32 clampSmoothing)
		ulong local3 = 0

		if (local3 < )

		    UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity

		    [instruction error - managed method being called is null]

		    System.Boolean isEqualUsingDot = UnityEngine.Quaternion.IsEqualUsingDot()
		    ulong local10 = 0

		    if (isEqualUsingDot == False)

		        System.Single single = UnityEngine.Mathf.Min(local10, 1) //(Single a, Single b)
		        System.Single local13 = single * 57.29578
		    endif
            
		    System.Single local14 = local10 / 180
		    ulong local16 = 0

		    System.Single single2 = UnityEngine.Mathf.Clamp(1, local16, 1) //(Single value, Single min, Single max)
		    ulong local19 = 0

		    System.Single single3 = UnityEngine.Mathf.Clamp(1, local19, 1) //(Single value, Single min, Single max)

		    if (il2cppMethodInfo <= 0)
                goto INSN_184FEF11A
            endif

		    if (il2cppMethodInfo != 0)
                goto INSN_184FEF100
            endif

		    INSN_184FEF11A:

		    UnityEngine.Quaternion identity2 = UnityEngine.Quaternion.identity

		    UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Slerp()
		    rotation.x = constant16
		    return rotation
		endif
        
		rotation.x = 

		UnityEngine.Quaternion identity3 = UnityEngine.Quaternion.identity
		rotation.x = constant20



	Generated Pseudocode:

	Declaring Type: RootMotion.QuaTools
	static System.Single ClampAngle(System.Single angle, System.Single clampWeight, System.Int32 clampSmoothing)

		if (clampWeight < 1)
		    ulong local3 = 0

		    if (local3 < clampWeight)
		        System.Single local6 = angle / 180
		        ulong local7 = 0

		        System.Single single = UnityEngine.Mathf.Clamp(1, local7, 1) //(Single value, Single min, Single max)
		        ulong local10 = 0

		        System.Single single2 = UnityEngine.Mathf.Clamp(1, local10, 1) //(Single value, Single min, Single max)

		        if (clampSmoothing > 0)

		            if (clampSmoothing == 0)
		            endif
                    

		            System.Single single3 = UnityEngine.Mathf.Lerp(local3, angle, single2) //(Single a, Single b, Single t)
		        endif
                
		        return angle
		    endif
            



	Generated Pseudocode:

	Declaring Type: RootMotion.QuaTools
	static UnityEngine.Quaternion MatchRotation(UnityEngine.Quaternion targetRotation, UnityEngine.Vector3 targetforwardAxis, UnityEngine.Vector3 targetUpAxis, UnityEngine.Vector3 forwardAxis, UnityEngine.Vector3 upAxis)

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.LookRotation()

		UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.LookRotation()

		UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.op_Multiply()

		UnityEngine.Quaternion quaternion4 = UnityEngine.Quaternion.Inverse(targetRotation) //(Quaternion rotation)

		UnityEngine.Quaternion quaternion5 = UnityEngine.Quaternion.op_Multiply()
		targetRotation.x = constant8
		return targetRotation



	Generated Pseudocode:

	Declaring Type: RootMotion.QuaTools
	static UnityEngine.Vector3 ToBiPolar(UnityEngine.Vector3 euler)
		euler.x = 
		euler.y = 
		euler.z = 0
		return euler



	Generated Pseudocode:

	Declaring Type: RootMotion.QuaTools
	static System.Single ToBiPolar(System.Single angle)

		if (angle < 180)
		    return angle
		endif
        
		return angle


