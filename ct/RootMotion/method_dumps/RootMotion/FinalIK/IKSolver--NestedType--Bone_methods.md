Type: Bone


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolver/Bone
	RootMotion.FinalIK.RotationLimit get_rotationLimit()

		if (this.isLimited != False)
		    RootMotion.FinalIK.RotationLimit _rotationLimit = this._rotationLimit
		    ulong local3 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Equality(_rotationLimit, local3) //(Object x, Object y)

		    if (boolean != False)
		        UnityEngine.Transform transform = this.transform

		        RootMotion.FinalIK.RotationLimit component = transform.GetComponent<RootMotion.FinalIK.RotationLimit>()
		        this._rotationLimit = component
		    endif
            
		    RootMotion.FinalIK.RotationLimit _rotationLimit2 = this._rotationLimit
		    ulong local9 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(_rotationLimit2, local9) //(Object x, Object y)
		    this.isLimited = boolean2
		    RootMotion.FinalIK.RotationLimit _rotationLimit3 = this._rotationLimit
		    return _rotationLimit3
		endif
        
		ulong local12 = 0
		return local12
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolver/Bone
	System.Void set_rotationLimit(RootMotion.FinalIK.RotationLimit value)
		this._rotationLimit = value
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(value, local3) //(Object x, Object y)
		this.isLimited = boolean
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolver/Bone
	System.Void Swing(UnityEngine.Vector3 swingTarget, System.Single weight)
		ulong local3 = 0

		if (local3 < weight)
		    UnityEngine.Transform transform = this.transform

		    UnityEngine.Quaternion rotation = this.rotation
		    System.Single single = this.axis.z

		    UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		    UnityEngine.Transform transform2 = this.transform

		    UnityEngine.Vector3 position = single.position

		    UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.FromToRotation()
		    UnityEngine.Transform transform3 = this.transform

		    if (weight < 1)

		        UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity

		        UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.Lerp()
		        UnityEngine.Transform transform4 = this.transform

		        UnityEngine.Quaternion rotation2 = single.rotation

		        UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.op_Multiply()
		    else

		        UnityEngine.Quaternion rotation3 = single.rotation

		        UnityEngine.Quaternion quaternion4 = UnityEngine.Quaternion.op_Multiply()
		    endif
            

		    transform3.set_rotation()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolver/Bone
	static System.Void SolverSwing(RootMotion.FinalIK.IKSolver/Bone[] bones, System.Int32 index, UnityEngine.Vector3 swingTarget, System.Single weight)
		ulong local4 = 0

		if (local4 < weight)
		    RootMotion.FinalIK.IKSolver/Bone bone = bones[index]

		    UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		    RootMotion.FinalIK.IKSolver/Bone bone2 = bones[index]

		    UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.FromToRotation()

		    if (weight < 1)
		        ulong local16 = 0
		        System.Int32 length = bones.Length

		        if (index >= length)
                    goto INSN_185101BEE
                endif
		        RootMotion.FinalIK.IKSolver/Bone bone3 = bones[index]

		        UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity

		        UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.Lerp()
		        RootMotion.FinalIK.IKSolver/Bone bone4 = bones[index]

		        UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.op_Multiply()
		        index += 1
		        bone3.solverRotation = constant10
		    endif
            
		    System.Int32 length2 = bones.Length

		    if (index >= length2)
                goto INSN_185101BEE
            endif
		    length2 = index
		    RootMotion.FinalIK.IKSolver/Bone bone5 = bones[length2]

		    UnityEngine.Quaternion quaternion4 = UnityEngine.Quaternion.op_Multiply()
		    index += 1
		    bone5.solverRotation = constant12

		    INSN_185101BEE:
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolver/Bone
	System.Void Swing2D(UnityEngine.Vector3 swingTarget, System.Single weight)
		ulong local3 = 0

		if (local3 < weight)
		    UnityEngine.Transform transform = this.transform

		    UnityEngine.Quaternion rotation = this.rotation
		    System.Single single = this.axis.z

		    UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		    UnityEngine.Transform transform2 = this.transform

		    UnityEngine.Vector3 position = single.position
		    UnityEngine.Transform transform3 = this.transform
		    System.Single local17 = weight * 57.29578
		    System.Single local18 = weight * 57.29578
		    weight = local17

		    System.Single single2 = UnityEngine.Mathf.DeltaAngle(local18, weight) //(Single current, Single target)
		    ulong local21 = 0

		    UnityEngine.Vector3 back = UnityEngine.Vector3.back
		    weight = single2

		    UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.AngleAxis(single2, local21) //(Single angle, Vector3 axis)
		    UnityEngine.Transform transform4 = this.transform

		    UnityEngine.Quaternion rotation2 = single.rotation

		    UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.op_Multiply()

		    transform3.set_rotation()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolver/Bone
	System.Void SetToSolverPosition()
		UnityEngine.Transform transform = this.transform
		System.Single single = this.solverPosition.z

		transform.set_position()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolver/Bone
	System.Void .ctor()

		UnityEngine.Vector3 right = UnityEngine.Vector3.right
		System.Single single = right.z
		this.isLimited = True
		this.axis.z = single
		this.weight = 1

		UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity
		this.solverRotation = constant4

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolver/Bone
	System.Void .ctor(UnityEngine.Transform transform)

		UnityEngine.Vector3 right = UnityEngine.Vector3.right
		System.Single single = right.z
		this.isLimited = True
		this.axis.z = single
		this.weight = 1

		UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity
		this.solverRotation = constant4

		base..ctor()
		this.transform = transform



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolver/Bone
	System.Void .ctor(UnityEngine.Transform transform, System.Single weight)

		UnityEngine.Vector3 right = UnityEngine.Vector3.right
		System.Single single = right.z
		this.isLimited = True
		this.axis.z = single
		this.weight = 1

		UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity
		this.solverRotation = constant4

		base..ctor()
		this.transform = transform
		this.weight = weight
		return


