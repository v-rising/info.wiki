Type: RotationLimitAngle


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RotationLimitAngle
	System.Void OpenUserManual()

		if (constant1 == 0)
		endif
        

		UnityEngine.Application.OpenURL("http://www.root-motion.com/finalikdox/html/page14.html") //(String url)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RotationLimitAngle
	System.Void OpenScriptReference()

		UnityEngine.Application.OpenURL("http://www.root-motion.com/finalikdox/html/class_root_motion_1_1_final_i_k_1_1_rotation_limit_angle.html") //(String url)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RotationLimitAngle
	System.Void SupportGroup()

		UnityEngine.Application.OpenURL("https://groups.google.com/forum/#!forum/final-ik") //(String url)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RotationLimitAngle
	System.Void ASThread()

		UnityEngine.Application.OpenURL("http://forum.unity3d.com/threads/final-ik-full-body-ik-aim-look-at-fabrik-ccd-ik-1-0-released.222685/") //(String url)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RotationLimitAngle
	UnityEngine.Quaternion LimitRotation(UnityEngine.Quaternion rotation)
		  = rotation.

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero

		System.Boolean boolean = UnityEngine.Vector3.op_Equality()

		if (boolean == False)

		    UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity

		    System.Boolean boolean2 = UnityEngine.Quaternion.op_Equality()

		    if (boolean2 == False)
		          = rotation.
		          = rotation.

		        UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		          = rotation.

		        UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.FromToRotation()

		        UnityEngine.Quaternion identity2 = UnityEngine.Quaternion.identity
		          = rotation.

		        UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.RotateTowards()
		          = rotation.

		        UnityEngine.Vector3 vector32 = UnityEngine.Quaternion.op_Multiply()

		        UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.FromToRotation()

		        UnityEngine.Quaternion quaternion4 = UnityEngine.Quaternion.op_Multiply()
		    else
		    endif
            
		      = rotation.
		      = rotation.
		      = rotation.
		      = rotation.
		      = rotation.

		    UnityEngine.Quaternion quaternion5 = RootMotion.FinalIK.RotationLimit.LimitTwist()
		    this. = constant16
		    return this



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RotationLimitAngle
	UnityEngine.Quaternion LimitSwing(UnityEngine.Quaternion rotation)
		  = rotation.

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero

		System.Boolean boolean = UnityEngine.Vector3.op_Equality()

		if (boolean == False)

		    UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity

		    System.Boolean boolean2 = UnityEngine.Quaternion.op_Equality()

		    if (boolean2 == False)
		          = rotation.
		          = rotation.

		        UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		          = rotation.

		        UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.FromToRotation()

		        UnityEngine.Quaternion identity2 = UnityEngine.Quaternion.identity
		          = rotation.

		        UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.RotateTowards()
		          = rotation.

		        UnityEngine.Vector3 vector32 = UnityEngine.Quaternion.op_Multiply()

		        UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.FromToRotation()

		        UnityEngine.Quaternion quaternion4 = UnityEngine.Quaternion.op_Multiply()
		    else
		    endif
            
		    this. = constant14
		    return this



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RotationLimitAngle
	System.Void .ctor()
		this.limit = 45
		this.twistLimit = 180

		UnityEngine.Vector3 forward = UnityEngine.Vector3.forward
		System.Single single = forward.z
		this.axis.z = single

		base..ctor()
		return


