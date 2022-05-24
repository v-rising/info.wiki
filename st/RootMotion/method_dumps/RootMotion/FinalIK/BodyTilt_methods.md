Type: BodyTilt


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.BodyTilt
	System.Void Start()

		base.Start()

		UnityEngine.Transform transform = base.transform

		UnityEngine.Vector3 forward = .forward
		System.Single single = forward.z
		this.lastForward.z = single
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.BodyTilt
	System.Void OnModifyOffset()
		ulong local3 = 0

		UnityEngine.Transform transform = base.transform

		UnityEngine.Vector3 forward = this.forward

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.FromToRotation()

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero

		UnityEngine.Quaternion.Internal_ToAxisAngleRad()
		System.Single local15 =  * 57.29578

		if ( > local3)
		endif
        
		System.Single tiltSensitivity = this.tiltSensitivity
		System.Single local18 = tiltSensitivity * 0.01

		System.Single deltaTime = base.deltaTime
		deltaTime = local18

		System.Single single = UnityEngine.Mathf.Clamp(deltaTime, -1, 1) //(Single value, Single min, Single max)

		System.Single deltaTime2 = base.deltaTime
		System.Single tiltSpeed = this.tiltSpeed
		deltaTime2 = local22

		System.Single single2 = UnityEngine.Mathf.Lerp(deltaTime2, single, tiltSpeed) //(Single a, Single b, Single t)
		RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK = this.ik
		this.tiltAngle = single2

		if (local3 > single2)
            goto INSN_183A49F98
        endif

		INSN_183A49F98:
		RootMotion.FinalIK.OffsetPose poseRight = this.poseRight
		RootMotion.FinalIK.IKSolverFullBodyBiped solver = fullBodyBipedIK.solver

		poseRight.Apply(solver, tiltSpeed) //(IKSolverFullBodyBiped solver, Single weight)

		UnityEngine.Transform transform2 = base.transform

		UnityEngine.Vector3 forward2 = this.forward
		System.Single single3 = forward2.z
		this.lastForward.z = single3
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.BodyTilt
	System.Void .ctor()
		this.tiltSpeed = 6
		this.tiltSensitivity = 0.07

		base..ctor()
		return


