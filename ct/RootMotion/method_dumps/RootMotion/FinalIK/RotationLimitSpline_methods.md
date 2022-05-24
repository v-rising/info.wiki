Type: RotationLimitSpline


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RotationLimitSpline
	System.Void OpenUserManual()

		UnityEngine.Application.OpenURL("http://www.root-motion.com/finalikdox/html/page14.html") //(String url)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RotationLimitSpline
	System.Void OpenScriptReference()

		if (constant1 == 0)
		endif
        

		UnityEngine.Application.OpenURL("http://www.root-motion.com/finalikdox/html/class_root_motion_1_1_final_i_k_1_1_rotation_limit_spline.html") //(String url)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RotationLimitSpline
	System.Void SupportGroup()

		UnityEngine.Application.OpenURL("https://groups.google.com/forum/#!forum/final-ik") //(String url)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RotationLimitSpline
	System.Void ASThread()

		UnityEngine.Application.OpenURL("http://forum.unity3d.com/threads/final-ik-full-body-ik-aim-look-at-fabrik-ccd-ik-1-0-released.222685/") //(String url)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RotationLimitSpline
	System.Void SetSpline(UnityEngine.Keyframe[] keyframes)
		UnityEngine.AnimationCurve spline = this.spline

		spline.keys = keyframes
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RotationLimitSpline
	UnityEngine.Quaternion LimitRotation(UnityEngine.Quaternion rotation)

		UnityEngine.Quaternion quaternion = .LimitSwing(rotation) //(Quaternion rotation)
		  = rotation.
		  = rotation.
		  = rotation.
		  = rotation.
		  = rotation.

		UnityEngine.Quaternion quaternion2 = RootMotion.FinalIK.RotationLimit.LimitTwist()
		this. = constant10
		return this



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RotationLimitSpline
	UnityEngine.Quaternion LimitSwing(UnityEngine.Quaternion rotation)
		  = rotation.

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero

		System.Boolean boolean = UnityEngine.Vector3.op_Equality()

		if (boolean == False)

		    UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity

		    System.Boolean boolean2 = UnityEngine.Quaternion.op_Equality()

		    if (boolean2 == False)
		          = rotation.

		        UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		          = rotation.
		          = rotation.
		          = rotation.
		          = rotation.

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        System.Single single = UnityEngine.Vector3.Angle()
		          = rotation.
		          = rotation.
		          = rotation.
		          = rotation.

		        UnityEngine.Vector3 vector32 = UnityEngine.Vector3.Cross()
		          = single * .
		        ulong local21 = 0

		        if (local21 > )
		        endif
                
		          = rotation.

		        System.Single single2 = this.Evaluate(single) //(Single time)
		          = rotation.

		        UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.FromToRotation()

		        UnityEngine.Quaternion identity2 = UnityEngine.Quaternion.identity

		        UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.RotateTowards()
		          = rotation.

		        UnityEngine.Vector3 vector33 = UnityEngine.Quaternion.op_Multiply()

		        UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.FromToRotation()

		        UnityEngine.Quaternion quaternion4 = UnityEngine.Quaternion.op_Multiply()
		        this. = constant15
		        return this
		    endif
            
		    this. = constant17
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RotationLimitSpline
	System.Void .ctor()
		this.twistLimit = 180

		UnityEngine.Vector3 forward = UnityEngine.Vector3.forward
		System.Single single = forward.z
		this.axis.z = single

		base..ctor()
		return


