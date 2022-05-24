Type: AxisTools


	Generated Pseudocode:

	Declaring Type: RootMotion.AxisTools
	static UnityEngine.Vector3 ToVector3(RootMotion.Axis axis)

		if (il2cppMethodInfo != 0)

		    if (il2cppMethodInfo != 1)

		        UnityEngine.Vector3 forward = UnityEngine.Vector3.forward
		    else

		        UnityEngine.Vector3 up = UnityEngine.Vector3.up
		    else

		        UnityEngine.Vector3 right = UnityEngine.Vector3.right
		    endif
            
		    System.Single single = right.z
		    axis. = single
		    return axis



	Generated Pseudocode:

	Declaring Type: RootMotion.AxisTools
	static RootMotion.Axis ToAxis(UnityEngine.Vector3 v)
		System.Single single = v.z

		if ( > )
		endif
        

		if ( <= )
            goto INSN_18516863C
        endif

		INSN_18516863C:
		return 2



	Generated Pseudocode:

	Declaring Type: RootMotion.AxisTools
	static RootMotion.Axis GetAxisToPoint(UnityEngine.Transform t, UnityEngine.Vector3 worldPosition)

		UnityEngine.Vector3 position = t.position

		UnityEngine.Quaternion rotation = t.rotation

		UnityEngine.Vector3 axisVectorToDirection = RootMotion.AxisTools.GetAxisVectorToDirection()

		UnityEngine.Vector3 right = UnityEngine.Vector3.right

		System.Boolean boolean = UnityEngine.Vector3.op_Equality()

		if (boolean == False)

		    UnityEngine.Vector3 up = UnityEngine.Vector3.up

		    System.Boolean boolean2 = UnityEngine.Vector3.op_Equality()
		    return boolean2
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.AxisTools
	static RootMotion.Axis GetAxisToDirection(UnityEngine.Transform t, UnityEngine.Vector3 direction)

		UnityEngine.Quaternion rotation = .rotation
		System.Single single = direction.z

		UnityEngine.Vector3 axisVectorToDirection = RootMotion.AxisTools.GetAxisVectorToDirection()
		System.Single single2 = axisVectorToDirection.z

		UnityEngine.Vector3 right = UnityEngine.Vector3.right
		System.Single single3 = right.z

		System.Boolean boolean = UnityEngine.Vector3.op_Equality()

		if (boolean == False)

		    UnityEngine.Vector3 up = UnityEngine.Vector3.up
		    System.Single single4 = up.z

		    System.Boolean boolean2 = UnityEngine.Vector3.op_Equality()
		    return boolean2
		endif
        
		ulong local19 = 0
		return local19
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.AxisTools
	static UnityEngine.Vector3 GetAxisVectorToPoint(UnityEngine.Transform t, UnityEngine.Vector3 worldPosition)

		UnityEngine.Vector3 position = .position
		System.Single single = position.z

		UnityEngine.Quaternion rotation = .rotation

		UnityEngine.Vector3 axisVectorToDirection = RootMotion.AxisTools.GetAxisVectorToDirection()
		System.Single single2 = axisVectorToDirection.z
		t. = single2
		return t
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.AxisTools
	static UnityEngine.Vector3 GetAxisVectorToDirection(UnityEngine.Transform t, UnityEngine.Vector3 direction)

		UnityEngine.Quaternion rotation = .rotation

		UnityEngine.Vector3 axisVectorToDirection = RootMotion.AxisTools.GetAxisVectorToDirection()
		System.Single single = axisVectorToDirection.z
		t. = single
		return t
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.AxisTools
	static UnityEngine.Vector3 GetAxisVectorToDirection(UnityEngine.Quaternion r, UnityEngine.Vector3 direction)

		UnityEngine.Vector3 normalized = r.normalized
		System.Single single = normalized.z
		il2cppMethodInfo. = single

		UnityEngine.Vector3 right = UnityEngine.Vector3.right
		ulong local7 = 0

		UnityEngine.Vector3 right2 = UnityEngine.Vector3.right

		UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply(r, local7) //(Quaternion rotation, Vector3 point)

		UnityEngine.Vector3 vector32 = UnityEngine.Vector3.Normalize()
		ulong local17 = 0
		ulong local18 = 0
		  =  * .

		UnityEngine.Vector3 up = UnityEngine.Vector3.up

		UnityEngine.Vector3 vector33 = UnityEngine.Quaternion.op_Multiply(r, local17) //(Quaternion rotation, Vector3 point)

		UnityEngine.Vector3 vector34 = UnityEngine.Vector3.Normalize()
		  = local18 * .

		if ( > )

		    UnityEngine.Vector3 up2 = UnityEngine.Vector3.up
		endif
        
		ulong local31 = 0

		UnityEngine.Vector3 forward = UnityEngine.Vector3.forward

		UnityEngine.Vector3 vector35 = UnityEngine.Quaternion.op_Multiply(r, local31) //(Quaternion rotation, Vector3 point)

		UnityEngine.Vector3 vector36 = UnityEngine.Vector3.Normalize()
		  = local18 * .

		if (local18 <= )
            goto INSN_18516847D
        endif

		if (local18 <= )
            goto INSN_18516847D
        endif

		UnityEngine.Vector3 forward2 = UnityEngine.Vector3.forward
		System.Single single2 = forward2.z

		INSN_18516847D:
		r.z = single2
		return r



	Generated Pseudocode:

	Declaring Type: RootMotion.AxisTools
	System.Void .ctor()

		base..ctor()
		return


