Type: Constraints


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Constraints
	System.Boolean IsValid()
		UnityEngine.Transform transform = this.transform
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(transform, local3) //(Object x, Object y)
		return boolean



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Constraints
	System.Void Initiate(UnityEngine.Transform transform)
		this.transform = transform

		UnityEngine.Vector3 position = .position
		System.Single single = position.z
		this.position.z = single

		UnityEngine.Vector3 eulerAngles = .eulerAngles
		System.Single single2 = eulerAngles.z
		this.rotation.z = single2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Constraints
	System.Void Update()
		UnityEngine.Transform transform = this.transform
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(transform, local3) //(Object x, Object y)

		if (boolean != False)
		    UnityEngine.Transform target = this.target
		    ulong local7 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(target, local7) //(Object x, Object y)

		    if (boolean2 != False)
		        UnityEngine.Transform target2 = this.target

		        UnityEngine.Vector3 position = target.position
		        System.Single single = position.z
		        this.position.z = single
		    endif
            
		    UnityEngine.Transform transform2 = this.transform

		    UnityEngine.Vector3 position2 = target.position

		    transform2.set_position()
		    System.Single positionWeight = this.positionWeight
		    ulong local20 = 0

		    if (positionWeight <= local20)
                goto INSN_185178325
            endif
		    UnityEngine.Transform transform3 = this.transform

		    UnityEngine.Vector3 position3 = transform2.position
		    System.Single single2 = this.position.z
		    ulong local25 = 0
		    System.Single positionWeight2 = this.positionWeight

		    System.Single single3 = UnityEngine.Mathf.Clamp01(positionWeight2) //(Single value)

		    transform3.position = local25

		    INSN_185178325:
		    UnityEngine.Transform target3 = this.target
		    ulong local32 = 0

		    System.Boolean boolean3 = UnityEngine.Object.op_Inequality(target3, local32) //(Object x, Object y)

		    if (boolean3 == False)
                goto INSN_185178380
            endif
		    UnityEngine.Transform target4 = this.target

		    UnityEngine.Vector3 eulerAngles = target3.eulerAngles
		    System.Single single4 = eulerAngles.z
		    this.rotation.z = single4

		    INSN_185178380:
		    UnityEngine.Transform transform4 = this.transform

		    UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Euler()
		    UnityEngine.Transform transform5 = this.transform

		    UnityEngine.Quaternion rotation = target3.rotation

		    UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.op_Multiply()

		    transform4.set_rotation()
		    System.Single rotationWeight = this.rotationWeight

		    if (rotationWeight <= local20)
                goto INSN_18517848E
            endif
		    UnityEngine.Transform transform6 = this.transform

		    UnityEngine.Quaternion rotation2 = transform4.rotation

		    UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.Euler()

		    UnityEngine.Quaternion quaternion4 = UnityEngine.Quaternion.Slerp()

		    transform6.set_rotation()

		    INSN_18517848E:
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Constraints
	System.Void .ctor()

		base..ctor()
		return


