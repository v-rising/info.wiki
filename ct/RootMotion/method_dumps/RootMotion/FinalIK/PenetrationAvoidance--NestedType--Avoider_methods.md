Type: Avoider


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.PenetrationAvoidance/Avoider
	System.Void Solve(RootMotion.FinalIK.IKSolverFullBodyBiped solver, System.Single weight)

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		UnityEngine.Transform[] raycastFrom = this.raycastFrom
		ulong local6 = 0
		System.Single single = zero.z
		System.Int32 length = raycastFrom.Length

		if (local6 < length)
		    UnityEngine.Transform transform = raycastFrom[local6]

		    UnityEngine.Vector3 position = local6.position
		    UnityEngine.Transform raycastTo = this.raycastTo
		    System.Single single2 = position.z

		    UnityEngine.Vector3 position2 = local6.position
		    System.Single single3 = position2.z

		    UnityEngine.Vector3 vector3 = local6.Raycast()
		    System.Single single4 = vector3.z
		    local6 += 1
		endif
        
		this.offsetTarget.z = single

		System.Single sqrMagnitude = .sqrMagnitude

		System.Single sqrMagnitude2 = .sqrMagnitude

		if (sqrMagnitude <= sqrMagnitude2)
            goto INSN_185E59567
        endif

		INSN_185E59567:
		System.Single smoothTimeOut = this.smoothTimeOut
		System.Single single5 = this.offsetTarget.z

		UnityEngine.Vector3 vector32 = UnityEngine.Vector3.SmoothDamp()
		RootMotion.FinalIK.PenetrationAvoidance/Avoider/EffectorLink[] effectors = this.effectors
		System.Single single6 = vector32.z
		this.offset = single6
		System.Int32 length2 = effectors.Length

		if (local6 >= length2)
            goto INSN_185E59694
        endif
		RootMotion.FinalIK.PenetrationAvoidance/Avoider/EffectorLink effectorLink = effectors[local6]
		RootMotion.FinalIK.FullBodyBipedEffector effector = effectorLink.effector

		RootMotion.FinalIK.IKEffector effector2 = solver.GetEffector(effector) //(FullBodyBipedEffector effector)
		sqrMagnitude2 = smoothTimeOut
		System.Single single7 = effector2.positionOffset.z
		local6 += 1
		effector2.positionOffset.z = solver

		INSN_185E59694:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.PenetrationAvoidance/Avoider
	UnityEngine.Vector3 GetOffsetTarget(RootMotion.FinalIK.IKSolverFullBodyBiped solver)

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		UnityEngine.Vector3 iKPosition = solver.IKPosition
		ulong local5 = 0
		System.Single single = zero.z
		  = iKPosition.

		if (local5 < zero)

		    UnityEngine.Vector3 position = local5.position
		    System.Single single2 = solver.IKPosition.z
		    System.Single single3 = position.z

		    UnityEngine.Vector3 position2 = local5.position
		    System.Single single4 = position2.z

		    UnityEngine.Vector3 vector3 = local5.Raycast()
		    System.Single single5 = vector3.z
		    local5 += 1
		endif
        
		this. = single
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.PenetrationAvoidance/Avoider
	UnityEngine.Vector3 Raycast(UnityEngine.Vector3 from, UnityEngine.Vector3 to)
		System.Single single = to.z

		System.Single magnitude = .magnitude
		  = from.
		  = from.
		ulong local7 = 0

		if (local7 < )

		    [instruction error - managed method being called is null]
		    System.Single single2 = to.z

		    System.Boolean boolean = UnityEngine.Physics.SphereCast()
		else

		    [instruction error - managed method being called is null]
		    System.Single single3 = to.z

		    System.Boolean boolean2 = UnityEngine.Physics.Raycast()
		endif
        

		UnityEngine.Collider collider = single3.collider
		ulong local18 = 0

		System.Boolean boolean3 = UnityEngine.Object.op_Equality(collider, local18) //(Object x, Object y)

		if (boolean3 != False)
            goto INSN_185E5934E
        endif

		UnityEngine.Vector3 normalized = collider.normalized
		System.Single single4 = normalized.z

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		  = single4.

		UnityEngine.Vector3 vector3 = UnityEngine.Vector3.Project()

		INSN_185E5934E:

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		System.Single single5 = zero.z
		this. = single5
		return this



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.PenetrationAvoidance/Avoider
	System.Void .ctor()
		this.smoothTimeIn = 0.1
		this.smoothTimeOut = 0.3

		base..ctor()
		return


