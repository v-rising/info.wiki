Type: V3Tools


	Generated Pseudocode:

	Declaring Type: RootMotion.V3Tools
	static UnityEngine.Vector3 Lerp(UnityEngine.Vector3 fromVector, UnityEngine.Vector3 toVector, System.Single weight)
		ulong local3 = 0

		if (local3 < )
		    System.Single single = toVector.z

		    System.Single single2 = UnityEngine.Mathf.Clamp01(local3) //(Single value)
		    fromVector.z = local7
		    return fromVector
		    fromVector.z = fromVector
		    return fromVector
		endif
        
		System.Single single3 = toVector.z
		fromVector.z = single3
		return fromVector



	Generated Pseudocode:

	Declaring Type: RootMotion.V3Tools
	static UnityEngine.Vector3 Slerp(UnityEngine.Vector3 fromVector, UnityEngine.Vector3 toVector, System.Single weight)
		ulong local3 = 0

		if (local3 < )
		    System.Single single = toVector.z

		    UnityEngine.Vector3 vector3 = UnityEngine.Vector3.Slerp()
		    System.Single single2 = vector3.z
		    fromVector.z = single2
		    return fromVector
		endif
        
		System.Single single3 = toVector.z
		fromVector.z = single3
		return fromVector



	Generated Pseudocode:

	Declaring Type: RootMotion.V3Tools
	static UnityEngine.Vector3 ExtractVertical(UnityEngine.Vector3 v, UnityEngine.Vector3 verticalAxis, System.Single weight)
		ulong local4 = 0

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		System.Single single = zero.z
		  = local4.

		UnityEngine.Vector3 vector3 = UnityEngine.Vector3.Project()
		System.Single single2 = vector3.z
		v.z = single2
		return v



	Generated Pseudocode:

	Declaring Type: RootMotion.V3Tools
	static UnityEngine.Vector3 ExtractHorizontal(UnityEngine.Vector3 v, UnityEngine.Vector3 normal, System.Single weight)
		ulong local3 = 0
		ulong local5 = 0

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		System.Single single = zero.z
		  = local5.

		[instruction error - managed method being called is null]
		System.Single single2 = normal.z

		UnityEngine.Vector3 vector3 = UnityEngine.Vector3.Project()
		System.Single single3 = vector3.z
		v.z = single3
		return v



	Generated Pseudocode:

	Declaring Type: RootMotion.V3Tools
	static UnityEngine.Vector3 ClampDirection(UnityEngine.Vector3 direction, UnityEngine.Vector3 normalDirection, System.Single clampWeight, System.Int32 clampSmoothing)
		ulong local4 = 0

		if (local4 < )
		    System.Single single = normalDirection.z

		    System.Single single2 = UnityEngine.Vector3.Angle()
		    System.Single local8 = single2 / 180

		    if ( > local4)
		        ulong local10 = 0

		        System.Single single3 = UnityEngine.Mathf.Clamp(1, local10, 1) //(Single value, Single min, Single max)
		    else
		    endif
            

		    if ( <= local4)
                goto INSN_184FF86A0
            endif
		    ulong local13 = 0

		    System.Single single4 = UnityEngine.Mathf.Clamp(1, local13, 1) //(Single value, Single min, Single max)

		    INSN_184FF86A0:

		    if (constant4 <= 0)
                goto INSN_184FF86F2
            endif

		    if (constant4 != 0)
                goto INSN_184FF86D0
            endif

		    INSN_184FF86F2:
		    System.Single single5 = normalDirection.z

		    UnityEngine.Vector3 vector3 = UnityEngine.Vector3.Slerp()
		else
		    System.Single single6 = normalDirection.z
		    direction.z = single6
		endif
        
		return direction



	Generated Pseudocode:

	Declaring Type: RootMotion.V3Tools
	static UnityEngine.Vector3 ClampDirection(UnityEngine.Vector3 direction, UnityEngine.Vector3 normalDirection, System.Single clampWeight, System.Int32 clampSmoothing, System.Boolean& changed)
		ulong local5 = 0

		if (local5 < )
		    System.Single single = normalDirection.z

		    System.Single single2 = UnityEngine.Vector3.Angle()
		    System.Single local9 = single2 / 180

		    if ( > local5)
		        ulong local11 = 0

		        System.Single single3 = UnityEngine.Mathf.Clamp(1, local11, 1) //(Single value, Single min, Single max)
		    else
		    endif
            

		    if ( <= local5)
                goto INSN_184FF8272
            endif
		    ulong local14 = 0

		    System.Single single4 = UnityEngine.Mathf.Clamp(1, local14, 1) //(Single value, Single min, Single max)

		    INSN_184FF8272:

		    if (constant5 <= 0)
                goto INSN_184FF82AA
            endif

		    if (constant5 != 0)
                goto INSN_184FF8290
            endif

		    INSN_184FF82AA:
		    System.Single single5 = normalDirection.z

		    UnityEngine.Vector3 vector3 = UnityEngine.Vector3.Slerp()
		else
		    System.Single single6 = normalDirection.z
		    direction.z = single6
		endif
        
		return direction



	Generated Pseudocode:

	Declaring Type: RootMotion.V3Tools
	static UnityEngine.Vector3 ClampDirection(UnityEngine.Vector3 direction, UnityEngine.Vector3 normalDirection, System.Single clampWeight, System.Int32 clampSmoothing, System.Single& clampValue)
		ulong local5 = 0

		if (local5 < )
		    System.Single single = normalDirection.z

		    System.Single single2 = UnityEngine.Vector3.Angle()
		    System.Single local9 = single2 / 180

		    if ( > local5)
		        ulong local11 = 0

		        System.Single single3 = UnityEngine.Mathf.Clamp(1, local11, 1) //(Single value, Single min, Single max)
		    else
		    endif
            

		    if ( <= local5)
                goto INSN_184FF8473
            endif
		    ulong local14 = 0

		    System.Single single4 = UnityEngine.Mathf.Clamp(1, local14, 1) //(Single value, Single min, Single max)

		    INSN_184FF8473:

		    if (constant5 <= 0)
                goto INSN_184FF84BC
            endif

		    if (constant5 != 0)
                goto INSN_184FF84A0
            endif

		    INSN_184FF84BC:
		    System.Single single5 = normalDirection.z

		    UnityEngine.Vector3 vector3 = UnityEngine.Vector3.Slerp()
		    System.Single single6 = vector3.z
		    direction.z = single6
		    return direction
		    System.Single single7 = normalDirection.z
		    direction.z = single7
		endif
        
		System.Single single8 = normalDirection.z
		direction.z = single8



	Generated Pseudocode:

	Declaring Type: RootMotion.V3Tools
	static UnityEngine.Vector3 LineToPlane(UnityEngine.Vector3 origin, UnityEngine.Vector3 direction, UnityEngine.Vector3 planeNormal, UnityEngine.Vector3 planePoint)
		System.Single single = direction.z
		  = single.
		  =  * .

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero

		UnityEngine.Vector3 normalized = origin.normalized
		  =  * .
		  =  * .
		  =  * .
		System.Single single2 = direction.z
		origin.z = single2
		return origin



	Generated Pseudocode:

	Declaring Type: RootMotion.V3Tools
	static UnityEngine.Vector3 PointToPlane(UnityEngine.Vector3 point, UnityEngine.Vector3 planePosition, UnityEngine.Vector3 planeNormal)
		ulong local3 = 0

		UnityEngine.Vector3 up = UnityEngine.Vector3.up

		System.Boolean boolean = UnityEngine.Vector3.op_Equality(point, local3) //(Vector3 lhs, Vector3 rhs)

		if (boolean == False)

		    [instruction error - managed method being called is null]

		    UnityEngine.Vector3 vector3 = UnityEngine.Vector3.Project(point, local3) //(Vector3 vector, Vector3 onNormal)
		else
		    System.Single single = planePosition.z
		endif
        
		point.z = single
		return point



	Generated Pseudocode:

	Declaring Type: RootMotion.V3Tools
	static UnityEngine.Vector3 TransformPointUnscaled(UnityEngine.Transform t, UnityEngine.Vector3 point)

		UnityEngine.Vector3 position = .position
		System.Single single = position.z

		UnityEngine.Quaternion rotation = .rotation

		UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		System.Single single2 = vector3.z
		t. = single
		return t
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.V3Tools
	static UnityEngine.Vector3 InverseTransformPointUnscaled(UnityEngine.Transform t, UnityEngine.Vector3 point)

		UnityEngine.Quaternion rotation = .rotation

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Inverse()

		UnityEngine.Vector3 position = .position
		System.Single single = position.z

		UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		System.Single single2 = vector3.z
		t. = single2
		return t
		throw new System.NullReferenceException()


