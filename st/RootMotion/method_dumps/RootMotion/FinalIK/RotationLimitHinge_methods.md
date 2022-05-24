Type: RotationLimitHinge


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RotationLimitHinge
	System.Void OpenUserManual()

		UnityEngine.Application.OpenURL("http://www.root-motion.com/finalikdox/html/page14.html") //(String url)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RotationLimitHinge
	System.Void OpenScriptReference()

		UnityEngine.Application.OpenURL("http://www.root-motion.com/finalikdox/html/class_root_motion_1_1_final_i_k_1_1_rotation_limit_hinge.html") //(String url)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RotationLimitHinge
	System.Void SupportGroup()

		UnityEngine.Application.OpenURL("https://groups.google.com/forum/#!forum/final-ik") //(String url)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RotationLimitHinge
	System.Void ASThread()

		UnityEngine.Application.OpenURL("http://forum.unity3d.com/threads/final-ik-full-body-ik-aim-look-at-fabrik-ccd-ik-1-0-released.222685/") //(String url)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RotationLimitHinge
	UnityEngine.Quaternion LimitRotation(UnityEngine.Quaternion rotation)

		UnityEngine.Quaternion quaternion = .LimitHinge(rotation) //(Quaternion rotation)
		rotation. = constant4
		this. = constant6
		return this



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RotationLimitHinge
	UnityEngine.Quaternion LimitHinge(UnityEngine.Quaternion rotation)
		  = rotation.
		ulong local2 = 0
		  = rotation.

		if ( != 0)
		      = rotation.

		    UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.AngleAxis()
		else
		      = rotation.

		    UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()

		    UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.FromToRotation()

		    UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.op_Multiply()

		    if ( != 0)
		          = rotation.

		        UnityEngine.Quaternion quaternion4 = UnityEngine.Quaternion.Inverse()

		        UnityEngine.Quaternion quaternion5 = UnityEngine.Quaternion.op_Multiply()

		        UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity

		        [instruction error - managed method being called is null]
		        ulong local20 = 0

		        System.Boolean isEqualUsingDot = UnityEngine.Quaternion.IsEqualUsingDot()

		        if (isEqualUsingDot != False)
		        else
		            ulong local23 = 0
		            ulong local24 = 0

		            System.Single single = UnityEngine.Mathf.Min(local23, 1) //(Single a, Single b)
		            System.Single local26 = single * 57.29578
		        endif
                
		          = rotation.
		          = rotation.
		          = rotation.
		          = rotation.

		        UnityEngine.Vector3 vector32 = UnityEngine.Vector3.Cross()

		        UnityEngine.Vector3 vector33 = UnityEngine.Quaternion.op_Multiply()
		          =  * .

		        if ( <= local2)
                    goto INSN_18387CF39
                endif

		        INSN_18387CF39:
		          = rotation.
		          = rotation.
		          = rotation.

		        System.Single single2 = UnityEngine.Mathf.Clamp(1, 1, local24) //(Single value, Single min, Single max)
		          = rotation.
		        rotation. = single2

		        UnityEngine.Quaternion quaternion6 = UnityEngine.Quaternion.AngleAxis(single2, local20) //(Single angle, Vector3 axis)
		    endif
            
		endif
        
		this. = constant17
		return this



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RotationLimitHinge
	System.Void .ctor()
		this.useLimits = True
		this.min = -45
		this.max = 90

		UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity
		this.lastRotation = constant3

		UnityEngine.Vector3 forward = UnityEngine.Vector3.forward
		System.Single single = forward.z
		this.axis.z = single

		base..ctor()
		return


