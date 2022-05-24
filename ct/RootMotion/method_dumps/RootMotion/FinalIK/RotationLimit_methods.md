Type: RotationLimit


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RotationLimit
	System.Void SetDefaultLocalRotation()

		UnityEngine.Transform transform = base.transform

		UnityEngine.Quaternion localRotation = .localRotation
		this.defaultLocalRotationSet = True
		this.<defaultLocalRotationOverride>k__BackingField = False
		this.defaultLocalRotation = constant3
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RotationLimit
	System.Void SetDefaultLocalRotation(UnityEngine.Quaternion localRotation)
		this.defaultLocalRotationSet = True
		this.<defaultLocalRotationOverride>k__BackingField = True
		this.defaultLocalRotation = constant1
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RotationLimit
	UnityEngine.Quaternion GetLimitedLocalRotation(UnityEngine.Quaternion localRotation, System.Boolean& changed)

		if ( == 0)

		    localRotation.Awake()
		endif
        
		  = localRotation.

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Inverse()

		UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.op_Multiply()

		System.Boolean boolean = .Equals(localRotation) //(Quaternion other)

		UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.Normalize()

		System.Boolean boolean2 = UnityEngine.Quaternion.op_Inequality()
		il2cppMethodInfo. = boolean2

		if (boolean2 == False)
            goto INSN_184FF5D5F
        endif
		  = localRotation.

		UnityEngine.Quaternion quaternion4 = UnityEngine.Quaternion.op_Multiply()

		INSN_184FF5D5F:
		this. = constant25
		return this



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RotationLimit
	System.Boolean Apply()

		UnityEngine.Transform transform = base.transform

		UnityEngine.Transform transform2 = base.transform

		UnityEngine.Quaternion localRotation = this.localRotation

		if (this.initiated == False)

		    this.Awake()
		endif
        

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Inverse()

		UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.op_Multiply()

		UnityEngine.Quaternion quaternion3 = this.LimitRotation()

		UnityEngine.Quaternion quaternion4 = UnityEngine.Quaternion.Normalize()

		System.Boolean boolean = UnityEngine.Quaternion.op_Inequality()

		if (boolean == False)
            goto INSN_184FF5AD6
        endif

		UnityEngine.Quaternion quaternion5 = UnityEngine.Quaternion.op_Multiply()

		INSN_184FF5AD6:

		transform.set_localRotation()
		return boolean
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RotationLimit
	System.Void Disable()

		if (this.initiated == False)

		    this.Awake()
		endif
        
		ulong local3 = 0

		base.enabled = local3
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RotationLimit
	UnityEngine.Vector3 get_secondaryAxis()
		this. = 
		this. = 
		this. = constant1
		return this



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RotationLimit
	UnityEngine.Vector3 get_crossAxis()

		UnityEngine.Vector3 vector3 = UnityEngine.Vector3.Cross()
		System.Single single = vector3.z
		this. = single
		return this



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RotationLimit
	System.Boolean get_defaultLocalRotationOverride()
		System.Boolean defaultLocalRotationOverride = this.<defaultLocalRotationOverride>k__BackingField
		return defaultLocalRotationOverride



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RotationLimit
	System.Void set_defaultLocalRotationOverride(System.Boolean value)
		this.<defaultLocalRotationOverride>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RotationLimit
	System.Void Awake()

		if (this.defaultLocalRotationSet == False)

		    UnityEngine.Transform transform = base.transform

		    UnityEngine.Quaternion localRotation = .localRotation
		    this.defaultLocalRotationSet = True
		    this.<defaultLocalRotationOverride>k__BackingField = False
		    this.defaultLocalRotation = constant8
		endif
        
		System.Single single = this.axis.z

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		System.Single single2 = zero.z

		System.Boolean boolean = UnityEngine.Vector3.op_Equality()

		if (boolean == False)
            goto INSN_184FF5C10
        endif

		UnityEngine.Debug.LogError("Axis is Vector3.zero.") //(Object message)

		INSN_184FF5C10:
		this.initiated = True
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RotationLimit
	System.Void LateUpdate()

		UnityEngine.Transform transform = base.transform

		UnityEngine.Transform transform2 = base.transform

		UnityEngine.Quaternion localRotation = this.localRotation

		if (this.initiated == False)

		    this.Awake()
		endif
        

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Inverse()

		UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.op_Multiply()

		UnityEngine.Quaternion quaternion3 = this.LimitRotation()

		UnityEngine.Quaternion quaternion4 = UnityEngine.Quaternion.Normalize()

		System.Boolean boolean = UnityEngine.Quaternion.op_Inequality()

		if (boolean == False)
            goto INSN_184FF5F3F
        endif

		UnityEngine.Quaternion quaternion5 = UnityEngine.Quaternion.op_Multiply()

		INSN_184FF5F3F:

		transform.set_localRotation()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RotationLimit
	System.Void LogWarning(System.String message)

		UnityEngine.Transform transform = base.transform
		ulong local5 = 0

		RootMotion.Warning.Log(message, transform, local5) //(String message, Transform context, Boolean logInEditMode)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RotationLimit
	static UnityEngine.Quaternion Limit1DOF(UnityEngine.Quaternion rotation, UnityEngine.Vector3 axis)

		UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		System.Single single = vector3.z

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.FromToRotation()

		UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.op_Multiply()
		rotation.x = constant14
		return rotation



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RotationLimit
	static UnityEngine.Quaternion LimitTwist(UnityEngine.Quaternion rotation, UnityEngine.Vector3 axis, UnityEngine.Vector3 orthoAxis, System.Single twistLimit)
		ulong local7 = 0

		System.Single single = UnityEngine.Mathf.Clamp()

		if (single < 180)

		    UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply(rotation, axis) //(Quaternion rotation, Vector3 point)

		    [instruction error - managed method being called is null]

		    UnityEngine.Vector3 vector32 = UnityEngine.Quaternion.op_Multiply(rotation, axis) //(Quaternion rotation, Vector3 point)

		    [instruction error - managed method being called is null]

		    UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.FromToRotation()

		    UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.op_Multiply()

		    if (local7 < single)
		        twistLimit = single

		        UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.RotateTowards()
		    endif
            
		else
		endif
        
		rotation.x = constant10
		return rotation



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RotationLimit
	static System.Single GetOrthogonalAngle(UnityEngine.Vector3 v1, UnityEngine.Vector3 v2, UnityEngine.Vector3 normal)

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		System.Single single = v2.z
		System.Single single2 = v1.z

		System.Single single3 = UnityEngine.Vector3.Angle()
		return single3



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RotationLimit
	System.Void .ctor()

		UnityEngine.Vector3 forward = UnityEngine.Vector3.forward
		System.Single single = forward.z
		this.axis.z = single

		base..ctor()
		return


