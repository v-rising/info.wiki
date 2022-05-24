Type: Rigidbone


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RagdollUtility/Rigidbone
	System.Void .ctor(UnityEngine.Rigidbody r)

		base..ctor()
		this.r = r

		UnityEngine.Transform transform = r.transform
		this.t = transform
		UnityEngine.Transform transform2 = this.t

		UnityEngine.Joint component = transform2.GetComponent<UnityEngine.Joint>()
		this.joint = component
		UnityEngine.Transform transform3 = this.t

		UnityEngine.Collider component2 = transform3.GetComponent<UnityEngine.Collider>()
		this.collider = component2
		UnityEngine.Joint joint = this.joint
		ulong local11 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(joint, local11) //(Object x, Object y)

		if (boolean != False)
		    UnityEngine.Joint joint2 = this.joint

		    UnityEngine.Rigidbody connectedBody = joint2.connectedBody
		    this.c = connectedBody
		    UnityEngine.Rigidbody rigidbody = this.c
		    ulong local18 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(rigidbody, local18) //(Object x, Object y)
		    this.updateAnchor = boolean2
		endif
        
		UnityEngine.Transform transform4 = this.t

		UnityEngine.Vector3 position = .position
		UnityEngine.Transform transform5 = this.t
		System.Single single = position.z
		this.lastPosition.z = single

		UnityEngine.Quaternion rotation = .rotation
		this.lastRotation = constant35
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RagdollUtility/Rigidbone
	System.Void RecordVelocity()
		UnityEngine.Transform transform = this.t

		UnityEngine.Vector3 position = .position
		System.Single single = this.lastPosition.z
		System.Single single2 = position.z
		UnityEngine.Transform transform2 = this.t
		this.deltaPosition.z = single2

		UnityEngine.Vector3 position2 = .position
		UnityEngine.Transform transform3 = this.t
		UnityEngine.Quaternion lastRotation = this.lastRotation
		System.Single single3 = position2.z
		this.lastPosition.z = single3

		UnityEngine.Quaternion rotation = .rotation

		UnityEngine.Quaternion quaternion = RootMotion.QuaTools.FromToRotation()
		UnityEngine.Transform transform4 = this.t
		this.deltaRotation = constant11

		UnityEngine.Quaternion rotation2 = .rotation
		ulong local20 = 0
		this.lastRotation = constant14

		System.Single deltaTime = UnityEngine.Time.deltaTime
		this.deltaTime = deltaTime
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RagdollUtility/Rigidbone
	System.Void WakeUp(System.Single velocityWeight, System.Single angularVelocityWeight)
		ulong local3 = 0

		if (this.updateAnchor != local3)
		    UnityEngine.Rigidbody rigidbody = this.c
		    UnityEngine.Joint joint = this.joint
		    UnityEngine.Transform transform = this.t

		    UnityEngine.Vector3 position = this.position

		    UnityEngine.Vector3 vector3 = this.InverseTransformPoint()

		    joint.set_connectedAnchor()
		endif
        
		UnityEngine.Rigidbody rigidbody2 = this.r
		ulong local17 = 0

		rigidbody2.isKinematic = local17

		if (rigidbody2 == 0)
            goto INSN_18451A401
        endif
		UnityEngine.Rigidbody rigidbody3 = this.r
		System.Single deltaTime = this.deltaTime
		velocityWeight = angularVelocityWeight

		rigidbody3.velocity = local17

		INSN_18451A401:

		if (rigidbody3 == 0)
            goto INSN_18451A4E4
        endif

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero

		UnityEngine.Quaternion.Internal_ToAxisAngleRad()
		System.Single local27 = deltaTime * 57.29578
		System.Single local28 = local27 * 0.017453292
		UnityEngine.Rigidbody rigidbody4 = this.r
		ulong local30 = 0

		System.Single maxAngularVelocity = rigidbody4.maxAngularVelocity
		angularVelocityWeight = maxAngularVelocity

		UnityEngine.Vector3 vector32 = UnityEngine.Vector3.ClampMagnitude()
		System.Single single = vector32.z

		rigidbody4.angularVelocity = local30

		INSN_18451A4E4:
		UnityEngine.Rigidbody rigidbody5 = this.r

		rigidbody5.WakeUp()
		return
		throw new System.NullReferenceException()


