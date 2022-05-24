Type: Grounding


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Grounding
	RootMotion.FinalIK.Grounding/Leg[] get_legs()
		RootMotion.FinalIK.Grounding/Leg[] legs = this.<legs>k__BackingField
		return legs



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Grounding
	System.Void set_legs(RootMotion.FinalIK.Grounding/Leg[] value)
		this.<legs>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Grounding
	RootMotion.FinalIK.Grounding/Pelvis get_pelvis()
		RootMotion.FinalIK.Grounding/Pelvis pelvis = this.<pelvis>k__BackingField
		return pelvis



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Grounding
	System.Void set_pelvis(RootMotion.FinalIK.Grounding/Pelvis value)
		this.<pelvis>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Grounding
	System.Boolean get_isGrounded()
		System.Boolean isGrounded = this.<isGrounded>k__BackingField
		return isGrounded



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Grounding
	System.Void set_isGrounded(System.Boolean value)
		this.<isGrounded>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Grounding
	UnityEngine.Transform get_root()
		UnityEngine.Transform root = this.<root>k__BackingField
		return root



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Grounding
	System.Void set_root(UnityEngine.Transform value)
		this.<root>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Grounding
	UnityEngine.RaycastHit get_rootHit()
		this. = 
		this.layers = 
		this.prediction = 
		return this



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Grounding
	System.Void set_rootHit(UnityEngine.RaycastHit value)
		System.Int32 m_Collider = value.m_Collider
		System.Single single = value.m_Normal.y
		this.<rootHit>k__BackingField = constant1
		this.<rootHit>k__BackingField.m_Normal.y = single
		this.<rootHit>k__BackingField.m_Collider = m_Collider
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Grounding
	System.Boolean get_rootGrounded()
		UnityEngine.RaycastHit rootHit = this.<rootHit>k__BackingField
		System.Int32 m_Collider = this.<rootHit>k__BackingField.m_Collider
		System.Single single = this.<rootHit>k__BackingField.m_Normal.y

		[instruction error - managed method being called is null]
		System.Single maxStep = this.maxStep
		return m_Collider



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Grounding
	UnityEngine.RaycastHit GetRootHit(System.Single maxDistanceMlp)
		ulong local3 = 0

		System.Boolean useRootRotation = this.useRootRotation

		if (useRootRotation != False)

		    UnityEngine.Vector3 up = .up
		else

		    UnityEngine.Vector3 up2 = UnityEngine.Vector3.up
		endif
        
		System.Single single = up2.z
		ulong local10 = 0

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		ulong local12 = 0
		ulong local13 = 0
		System.Single single2 = zero.z

		if (local13 >= single2)
            goto INSN_1839B59A9
        endif
		  = local13.

		UnityEngine.Vector3 position = local13.position
		System.Single single3 = position.z
		local12 += 1

		INSN_1839B59A9:

		[instruction error - managed method being called is null]
		  =  * .

		[instruction error - managed method being called is null]
		ulong local20 = 0

		if (local20 >= )
            goto INSN_1839B5CC4
        endif

		if ( != 2)
            goto INSN_1839B5C15
        endif

		if ( == 0)
            goto INSN_1839B5B5B
        endif

		UnityEngine.Vector3 up3 = local12.up
		System.Single single4 = up3.z

		UnityEngine.Vector3 up4 = UnityEngine.Vector3.up
		System.Single single5 = up4.z

		System.Boolean boolean = UnityEngine.Vector3.op_Equality()

		if (boolean != False)
            goto INSN_1839B5B5B
        endif

		UnityEngine.Vector3 up5 = .up

		INSN_1839B5B5B:

		UnityEngine.Vector3 up6 = UnityEngine.Vector3.up
		System.Single single6 = up6.z

		[instruction error - managed method being called is null]

		System.Boolean boolean2 = UnityEngine.Physics.SphereCast()

		INSN_1839B5C15:

		[instruction error - managed method being called is null]

		System.Boolean boolean3 = UnityEngine.Physics.Raycast()

		INSN_1839B5CC4:
		this. = 0
		this.layers = 0
		this.prediction = boolean3
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Grounding
	System.Boolean IsValid(System.String& errorMessage)
		UnityEngine.Transform root = this.<root>k__BackingField
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(root, local4) //(Object x, Object y)

		if (boolean == False)
		    RootMotion.FinalIK.Grounding/Leg[] legs = this.<legs>k__BackingField

		    if (legs != 0)

		        if (this.<pelvis>k__BackingField != 0)

		            if (legs.Length != 0)
		                return True
		            endif
                    
		            errorMessage. = "Grounding has 0 legs. Can't initiate Grounding."
		        else
		            errorMessage. = "Grounding pelvis is null. Can't initiate Grounding."
		        else
		            errorMessage. = "Grounding legs is null. Can't initiate Grounding."
		        else
		            errorMessage. = "Root transform is null. Can't initiate Grounding."
		        endif
                
		        ulong local7 = 0
		        return local7



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Grounding
	System.Void Initiate(UnityEngine.Transform root, UnityEngine.Transform[] feet)
		ulong local3 = 0
		this.<root>k__BackingField = root
		ulong local4 = 0
		this.initiated = local3
		this.<rootHit>k__BackingField = local4
		this.<rootHit>k__BackingField.m_Normal.y = local4
		this.<rootHit>k__BackingField.m_Collider = local4
		RootMotion.FinalIK.Grounding/Leg[] legs = this.<legs>k__BackingField

		if (legs == 0)
		    System.Int32 length = feet.Length
		    RootMotion.FinalIK.Grounding/Leg[] local7 = new RootMotion.FinalIK.Grounding/Leg[length]
		    this.<legs>k__BackingField = local7
		    RootMotion.FinalIK.Grounding/Leg[] legs2 = this.<legs>k__BackingField
		endif
        
		System.Int32 length2 = feet.Length

		if (legs.Length == length2)
            goto INSN_1839B5FCC
        endif
		RootMotion.FinalIK.Grounding/Leg[] local10 = new RootMotion.FinalIK.Grounding/Leg[length2]
		this.<legs>k__BackingField = local10

		INSN_1839B5FCC:

		while (local3 < feet.Length)
		    RootMotion.FinalIK.Grounding/Leg[] legs3 = this.<legs>k__BackingField

		    if ("{il2cpp array field local11->}" == local3)
		        RootMotion.FinalIK.Grounding/Leg leg = new RootMotion.FinalIK.Grounding/Leg()

		        leg..ctor()
		        throw new System.IndexOutOfRangeException()
		    endif
            
		    local3 += 1
		endwhile
        

		if (this.<pelvis>k__BackingField != local3)
            goto INSN_1839B6065
        endif
		RootMotion.FinalIK.Grounding/Pelvis pelvis = new RootMotion.FinalIK.Grounding/Pelvis()

		pelvis..ctor()
		this.<pelvis>k__BackingField = pelvis

		INSN_1839B6065:
		System.String empty = System.String.Empty
		UnityEngine.Transform root = this.<root>k__BackingField
		ulong local20 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(root, local20) //(Object x, Object y)

		if (boolean != False)
            goto INSN_1839B61C9
        endif
		RootMotion.FinalIK.Grounding/Leg[] legs4 = this.<legs>k__BackingField

		if (legs4 == 0)
            goto INSN_1839B61C0
        endif

		if (this.<pelvis>k__BackingField == local3)
            goto INSN_1839B61B7
        endif

		if (legs4.Length != local3)
            goto INSN_1839B6129
        endif

		INSN_1839B6129:
		ulong local23 = 0

		System.Boolean isPlaying = UnityEngine.Application.isPlaying

		if (isPlaying == False)
            goto INSN_1839B619C
        endif
		System.Int32 length3 = feet.Length

		if (local3 >= length3)
            goto INSN_1839B6180
        endif
		RootMotion.FinalIK.Grounding/Leg[] legs5 = this.<legs>k__BackingField
		RootMotion.FinalIK.Grounding/Leg leg2 = legs5[local3]
		UnityEngine.Transform transform = feet[local3]

		leg2.Initiate(this, transform) //(Grounding grounding, Transform transform)
		local3 += 1

		INSN_1839B6180:
		RootMotion.FinalIK.Grounding/Pelvis pelvis2 = this.<pelvis>k__BackingField

		pelvis2.Initiate(this) //(Grounding grounding)
		this.initiated = True

		INSN_1839B619C:
		return

		INSN_1839B61B7:

		INSN_1839B61C0:

		INSN_1839B61C9:

		RootMotion.Warning.Log()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Grounding
	System.Void Update()

		if (this.initiated != False)
		    UnityEngine.LayerMask layers = this.layers

		    System.Int32 int32 = UnityEngine.LayerMask.op_Implicit(layers) //(LayerMask mask)

		    if (int32 == 0)
		        UnityEngine.Transform root = this.<root>k__BackingField
		        ulong local6 = 0

		        RootMotion.Warning.Log("Grounding layers are set to nothing. Please add a ground layer.", root, local6) //(String message, Transform context, Boolean logInEditMode)
		    endif
            
		    System.Single maxStep = this.maxStep
		    ulong local9 = 0

		    System.Single single = UnityEngine.Mathf.Clamp(maxStep, local9, maxStep) //(Single value, Single min, Single max)
		    maxStep = single
		    this.maxStep = single
		    System.Single footRadius = this.footRadius

		    System.Single single2 = UnityEngine.Mathf.Clamp(footRadius, 9.999999747378752E-05, maxStep) //(Single value, Single min, Single max)
		    this.footRadius = single2
		    ulong local15 = 0
		    System.Single pelvisDamper = this.pelvisDamper

		    System.Single single3 = UnityEngine.Mathf.Clamp(pelvisDamper, local15, 1) //(Single value, Single min, Single max)
		    this.pelvisDamper = single3
		    System.Single rootSphereCastRadius = this.rootSphereCastRadius

		    System.Single single4 = UnityEngine.Mathf.Clamp(rootSphereCastRadius, 9.999999747378752E-05, rootSphereCastRadius) //(Single value, Single min, Single max)
		    this.rootSphereCastRadius = single4
		    ulong local22 = 0
		    System.Single maxFootRotationAngle = this.maxFootRotationAngle

		    System.Single single5 = UnityEngine.Mathf.Clamp(maxFootRotationAngle, local22, 90) //(Single value, Single min, Single max)
		    this.maxFootRotationAngle = single5
		    System.Single prediction = this.prediction
		    ulong local27 = 0

		    System.Single single6 = UnityEngine.Mathf.Clamp(prediction, local27, prediction) //(Single value, Single min, Single max)
		    this.prediction = single6
		    System.Single footSpeed = this.footSpeed
		    ulong local31 = 0
		    prediction = footSpeed

		    System.Single single7 = UnityEngine.Mathf.Clamp(footSpeed, local31, prediction) //(Single value, Single min, Single max)
		    this.footSpeed = single7

		    UnityEngine.RaycastHit rootHit = .GetRootHit(local31) //(Single maxDistanceMlp)
		    RootMotion.FinalIK.Grounding/Leg[] legs = this.<legs>k__BackingField
		    ulong local36 = 0
		    ulong local37 = 0
		    this.<rootHit>k__BackingField = constant14
		    System.Single single8 = rootHit.m_Normal.y
		    this.<rootHit>k__BackingField.m_Normal.y = single8
		    System.Int32 m_Collider = rootHit.m_Collider
		    this.<rootHit>k__BackingField.m_Collider = m_Collider
		    this.<isGrounded>k__BackingField = False
		    System.Int32 length = legs.Length

		    if (local37 >= length)
                goto INSN_1839B65FF
            endif
		    RootMotion.FinalIK.Grounding/Leg leg = legs[local36]

		    leg.Process()
		    System.Single IKOffset = leg.<IKOffset>k__BackingField

		    if (IKOffset <= -Infinity)
                goto INSN_1839B65E7
            endif

		    INSN_1839B65E7:

		    if (leg.<isGrounded>k__BackingField == False)
                goto INSN_1839B65F9
            endif
		    this.<isGrounded>k__BackingField = True

		    INSN_1839B65F9:
		    local36 += 1

		    INSN_1839B65FF:
		    RootMotion.FinalIK.Grounding/Pelvis pelvis = this.<pelvis>k__BackingField
		    System.Single local45 = IKOffset * this.liftPelvisWeight
		    System.Boolean isGrounded = this.<isGrounded>k__BackingField
		    System.Single local47 = IKOffset * this.lowerPelvisWeight
		    single8 = local47

		    pelvis.Process(single8, local45, isGrounded) //(Single lowestOffset, Single highestOffset, Boolean isGrounded)
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Grounding
	UnityEngine.Vector3 GetLegsPlaneNormal()
		ulong local1 = 0

		if ("{il2cpp array field il2cppMethodInfo->}" != local1)
		    ulong local2 = 0

		    System.Boolean useRootRotation = il2cppMethodInfo.useRootRotation

		    if (useRootRotation != False)

		        UnityEngine.Vector3 up = il2cppMethodInfo.up
		    else

		        UnityEngine.Vector3 up2 = UnityEngine.Vector3.up
		    endif
            
		    System.Single single = up2.z
		    ulong local9 = 0

		    while (local9 < up2.upVector)
		          = up2.

		        UnityEngine.Vector3 position = up2.position
		        System.Single single2 = position.z

		        UnityEngine.Vector3.OrthoNormalize2(local1, local1) //(Vector3& a, Vector3& b)

		        UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.FromToRotation(local1, local1) //(Vector3 fromDirection, Vector3 toDirection)

		        UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply(local1, local1) //(Quaternion rotation, Vector3 point)
		        local9 += 1
		        System.Single single3 = vector3.z
		    endwhile
            
		    this. = single3
		    return this
		endif
        

		UnityEngine.Vector3 up3 = UnityEngine.Vector3.up
		System.Single single4 = up3.z
		this. = single4
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Grounding
	System.Void Reset()
		ulong local1 = 0

		System.Boolean isPlaying = UnityEngine.Application.isPlaying

		if (isPlaying != False)
		    RootMotion.FinalIK.Grounding/Pelvis pelvis = this.<pelvis>k__BackingField

		    pelvis.Reset()
		    RootMotion.FinalIK.Grounding/Leg[] legs = this.<legs>k__BackingField
		    ulong local6 = 0
		    System.Int32 length = legs.Length

		    if (local6 < length)
		        RootMotion.FinalIK.Grounding/Leg leg = legs[local6]

		        leg.Reset()
		        local6 += 1
		    endif
            
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Grounding
	System.Void LogWarning(System.String message)
		UnityEngine.Transform root = this.<root>k__BackingField
		ulong local4 = 0

		RootMotion.Warning.Log(message, root, local4) //(String message, Transform context, Boolean logInEditMode)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Grounding
	UnityEngine.Vector3 get_up()
		ulong local1 = 0

		System.Boolean useRootRotation = il2cppMethodInfo.useRootRotation

		if (useRootRotation != False)

		    UnityEngine.Vector3 up = .up
		else

		    UnityEngine.Vector3 up2 = UnityEngine.Vector3.up
		endif
        
		System.Single single = up2.z
		this. = single
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Grounding
	System.Single GetVerticalOffset(UnityEngine.Vector3 p1, UnityEngine.Vector3 p2)

		System.Boolean useRootRotation = this.useRootRotation

		if (useRootRotation == False)
		    return 
		endif
        
		UnityEngine.Transform root = this.<root>k__BackingField

		UnityEngine.Quaternion rotation = this.rotation

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Inverse()
		System.Single single = p1.z

		UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Grounding
	UnityEngine.Vector3 Flatten(UnityEngine.Vector3 v)
		ulong local2 = 0
		ulong local3 = 0

		System.Boolean useRootRotation = v.useRootRotation

		if (useRootRotation == False)
		    il2cppMethodInfo. = 0
		    this. = useRootRotation
		    return this
		endif
        
		  = v.

		UnityEngine.Vector3 up = .up
		System.Single single = up.z

		[instruction error - managed method being called is null]

		UnityEngine.Vector3 vector3 = UnityEngine.Vector3.Project()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Grounding
	System.Boolean get_useRootRotation()

		if (this.rotateSolver != False)
		    UnityEngine.Transform root = this.<root>k__BackingField

		    UnityEngine.Vector3 up = .up
		    System.Single single = up.z

		    UnityEngine.Vector3 up2 = UnityEngine.Vector3.up
		    System.Single single2 = up2.z

		    System.Boolean boolean = UnityEngine.Vector3.op_Equality()

		    if (boolean == False)
		        return True
		    endif
            
		    ulong local10 = 0
		    return local10
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Grounding
	UnityEngine.Vector3 GetFootCenterOffset()

		UnityEngine.Vector3 forward = .forward
		System.Single single = forward.z

		UnityEngine.Vector3 forward2 = .forward
		System.Single single2 = forward2.z
		this. = single2
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Grounding
	System.Void .ctor()
		this.maxStep = 0.5
		this.footSpeed = 2.5
		this.footRadius = 0.15
		this.prediction = 0.05
		this.footRotationWeight = 1
		this.footRotationSpeed = 7
		this.maxFootRotationAngle = 45
		this.pelvisSpeed = 5
		this.lowerPelvisWeight = 1
		this.rootSphereCastRadius = 0.1
		this.overstepFallsDown = True
		this.quality = 2

		base..ctor()
		return


