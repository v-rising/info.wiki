Type: Leg


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Grounding/Leg
	System.Boolean get_isGrounded()
		System.Boolean isGrounded = this.<isGrounded>k__BackingField
		return isGrounded



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Grounding/Leg
	System.Void set_isGrounded(System.Boolean value)
		this.<isGrounded>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Grounding/Leg
	UnityEngine.Vector3 get_IKPosition()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Grounding/Leg
	System.Void set_IKPosition(UnityEngine.Vector3 value)
		System.Single single = value.z
		this.<IKPosition>k__BackingField.z = single
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Grounding/Leg
	System.Boolean get_initiated()
		System.Boolean initiated = this.<initiated>k__BackingField
		return initiated



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Grounding/Leg
	System.Void set_initiated(System.Boolean value)
		this.<initiated>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Grounding/Leg
	System.Single get_heightFromGround()
		System.Single heightFromGround = this.<heightFromGround>k__BackingField
		return heightFromGround



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Grounding/Leg
	System.Void set_heightFromGround(System.Single value)
		this.<heightFromGround>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Grounding/Leg
	UnityEngine.Vector3 get_velocity()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Grounding/Leg
	System.Void set_velocity(UnityEngine.Vector3 value)
		System.Single single = value.z
		this.<velocity>k__BackingField.z = single
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Grounding/Leg
	UnityEngine.Transform get_transform()
		UnityEngine.Transform transform = this.<transform>k__BackingField
		return transform



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Grounding/Leg
	System.Void set_transform(UnityEngine.Transform value)
		this.<transform>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Grounding/Leg
	System.Single get_IKOffset()
		System.Single IKOffset = this.<IKOffset>k__BackingField
		return IKOffset



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Grounding/Leg
	System.Void set_IKOffset(System.Single value)
		this.<IKOffset>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Grounding/Leg
	UnityEngine.RaycastHit get_heelHit()
		this. = 
		this.<isGrounded>k__BackingField = 
		this.rotationOffset.z = 
		return this



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Grounding/Leg
	System.Void set_heelHit(UnityEngine.RaycastHit value)
		System.Int32 m_Collider = value.m_Collider
		System.Single single = value.m_Normal.y
		this.<heelHit>k__BackingField = constant1
		this.<heelHit>k__BackingField.m_Normal.y = single
		this.<heelHit>k__BackingField.m_Collider = m_Collider
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Grounding/Leg
	UnityEngine.RaycastHit get_capsuleHit()
		this. = 
		this.<isGrounded>k__BackingField = 
		this.rotationOffset.z = 
		return this



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Grounding/Leg
	System.Void set_capsuleHit(UnityEngine.RaycastHit value)
		System.Int32 m_Collider = value.m_Collider
		System.Single single = value.m_Normal.y
		this.<capsuleHit>k__BackingField = constant1
		this.<capsuleHit>k__BackingField.m_Normal.y = single
		this.<capsuleHit>k__BackingField.m_Collider = m_Collider
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Grounding/Leg
	UnityEngine.RaycastHit get_GetHitPoint()

		if ( != 2)
		    this. = 
		    this.<isGrounded>k__BackingField = 
		    this.rotationOffset.z = 
		    return this
		endif
        
		this. = 
		this.<isGrounded>k__BackingField = 
		this.rotationOffset.z = 
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Grounding/Leg
	System.Void SetFootPosition(UnityEngine.Vector3 position)
		System.Single single = position.z
		this.overrideFootPosition.z = single
		this.doOverrideFootPosition = True
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Grounding/Leg
	System.Void Initiate(RootMotion.FinalIK.Grounding grounding, UnityEngine.Transform transform)
		this.<initiated>k__BackingField = False
		this.grounding = grounding
		this.<transform>k__BackingField = transform

		UnityEngine.Vector3 up = UnityEngine.Vector3.up
		System.Single single = up.z
		this.up.z = single

		UnityEngine.Vector3 position = .position
		System.Single single2 = position.z
		this.<IKPosition>k__BackingField.z = single2

		UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity
		this.<initiated>k__BackingField = True
		this.rotationOffset = constant7
		UnityEngine.Transform transform = this.<transform>k__BackingField

		UnityEngine.Vector3 position2 = .position
		ulong local14 = 0
		System.Single single3 = position2.z
		this.lastPosition.z = single3

		System.Single deltaTime = UnityEngine.Time.deltaTime
		this.lastTime = deltaTime
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Grounding/Leg
	System.Void OnEnable()

		if (this.<initiated>k__BackingField != False)
		    UnityEngine.Transform transform = this.<transform>k__BackingField

		    UnityEngine.Vector3 position = .position
		    ulong local4 = 0
		    System.Single single = position.z
		    this.lastPosition.z = single

		    System.Single deltaTime = UnityEngine.Time.deltaTime
		    this.lastTime = deltaTime
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Grounding/Leg
	System.Void Reset()
		UnityEngine.Transform transform = this.<transform>k__BackingField

		UnityEngine.Vector3 position = .position
		ulong local4 = 0
		System.Single single = position.z
		this.lastPosition.z = single

		System.Single deltaTime = UnityEngine.Time.deltaTime
		UnityEngine.Transform transform2 = this.<transform>k__BackingField
		this.lastTime = deltaTime
		this.<IKOffset>k__BackingField = 0

		UnityEngine.Vector3 position2 = .position
		System.Single single2 = position2.z
		this.<IKPosition>k__BackingField.z = single2

		UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity
		this.rotationOffset = constant6
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Grounding/Leg
	System.Void Process()
		ulong local1 = 0

		if (this.<initiated>k__BackingField != local1)
		    RootMotion.FinalIK.Grounding grounding = this.grounding
		    ulong local3 = 0

		    if (local3 < grounding.maxStep)

		        if (this.doOverrideFootPosition != False)
		        else
		            UnityEngine.Transform transform = this.<transform>k__BackingField

		            UnityEngine.Vector3 position = .position
		            System.Single single = position.z
		        endif
                
		        ulong local9 = 0
		        this.transformPosition.z = single
		        this.doOverrideFootPosition = False

		        System.Single time = UnityEngine.Time.time
		        ulong local11 = 0
		        this.deltaTime = time

		        System.Single time2 = UnityEngine.Time.time
		        this.lastTime = time2

		        if (transform == 0)
                    goto INSN_185107CA3
                endif
		        RootMotion.FinalIK.Grounding grounding2 = this.grounding

		        UnityEngine.Vector3 up = .up
		        System.Single single2 = up.z
		        this.up.z = single2
		        System.Single single3 = this.lastPosition.z
		        System.Single single4 = this.transformPosition.z
		        this.<heightFromGround>k__BackingField = ∞
		        local13 = time2
		        RootMotion.FinalIK.Grounding grounding3 = this.grounding
		        single4 = time2
		        this.<velocity>k__BackingField.z = single4

		        UnityEngine.Vector3 vector3 = .Flatten()
		        RootMotion.FinalIK.Grounding grounding4 = this.grounding
		        System.Single single5 = vector3.z
		        this.<velocity>k__BackingField.z = single5
		        System.Single single6 = this.transformPosition.z
		        this.lastPosition.z = single6
		        System.Single single7 = this.<velocity>k__BackingField.z
		        ulong local29 = 0
		        grounding4.quality = local29
		        RootMotion.FinalIK.Grounding grounding5 = this.grounding
		        RootMotion.FinalIK.Grounding/Quality quality = grounding5.quality

		        if (quality == 0)
                    goto INSN_185107804
                endif

		        if (quality == 0)
                    goto INSN_18510733A
                endif

		        if (quality != 1)
                    goto INSN_18510795B
                endif

		        if (this.invertFootCenter == local29)
                    goto INSN_185107194
                endif

		        UnityEngine.Vector3 footCenterOffset = .GetFootCenterOffset()
		        System.Single single8 = footCenterOffset.z
		        local27 = single4
		        single4 = local27

		        INSN_185107194:

		        UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		        System.Single single9 = zero.z

		        UnityEngine.RaycastHit raycastHit = .GetRaycastHit()
		        this.<heelHit>k__BackingField = constant19
		        System.Single single10 = raycastHit.m_Normal.y
		        this.<heelHit>k__BackingField.m_Normal.y = single10
		        System.Int32 m_Collider = raycastHit.m_Collider
		        this.<heelHit>k__BackingField.m_Collider = m_Collider

		        UnityEngine.RaycastHit capsuleHit = .GetCapsuleHit()
		        this.<capsuleHit>k__BackingField = constant22
		        System.Single single11 = capsuleHit.m_Normal.y
		        this.<capsuleHit>k__BackingField.m_Normal.y = single11
		        System.Int32 m_Collider2 = capsuleHit.m_Collider
		        this.<capsuleHit>k__BackingField.m_Collider = m_Collider2
		        UnityEngine.RaycastHit capsuleHit2 = this.<capsuleHit>k__BackingField
		        System.Single single12 = this.<capsuleHit>k__BackingField.m_Normal.y

		        [instruction error - managed method being called is null]
		        UnityEngine.RaycastHit capsuleHit3 = this.<capsuleHit>k__BackingField
		        System.Single single13 = this.<capsuleHit>k__BackingField.m_Normal.y
		          = m_Collider2.
		        System.Int32 m_Collider3 = this.<capsuleHit>k__BackingField.m_Collider

		        [instruction error - managed method being called is null]
		        UnityEngine.RaycastHit heelHit = this.<heelHit>k__BackingField
		        System.Single single14 = this.<heelHit>k__BackingField.m_Normal.y
		          = m_Collider3.
		        System.Int32 m_Collider4 = this.<heelHit>k__BackingField.m_Collider

		        [instruction error - managed method being called is null]
		          = m_Collider4.

		        this.SetFootToPlane()

		        INSN_18510733A:

		        UnityEngine.Vector3 zero2 = UnityEngine.Vector3.zero
		        System.Single single15 = zero2.z

		        UnityEngine.RaycastHit raycastHit2 = .GetRaycastHit()
		        RootMotion.FinalIK.Grounding grounding6 = this.grounding
		        this.<heelHit>k__BackingField = constant32
		        System.Single single16 = raycastHit2.m_Normal.y
		        this.<heelHit>k__BackingField.m_Normal.y = single16
		        System.Int32 m_Collider5 = raycastHit2.m_Collider
		        this.<heelHit>k__BackingField.m_Collider = m_Collider5

		        UnityEngine.Vector3 footCenterOffset2 = .GetFootCenterOffset()
		        System.Single single17 = footCenterOffset2.z

		        if (this.invertFootCenter == local29)
                    goto INSN_1851073FE
                endif

		        INSN_1851073FE:
		        single17 = single4

		        UnityEngine.RaycastHit raycastHit3 = single17.GetRaycastHit()
		        RootMotion.FinalIK.Grounding grounding7 = this.grounding
		        UnityEngine.Transform root = grounding7.<root>k__BackingField

		        UnityEngine.Vector3 right = .right
		        RootMotion.FinalIK.Grounding grounding8 = this.grounding
		        System.Single single18 = right.z

		        UnityEngine.RaycastHit raycastHit4 = grounding8.GetRaycastHit()
		        System.Int32 m_Collider6 = raycastHit4.m_Collider

		        [instruction error - managed method being called is null]
		        UnityEngine.RaycastHit heelHit2 = this.<heelHit>k__BackingField
		        System.Single single19 = this.<heelHit>k__BackingField.m_Normal.y
		          = m_Collider6.
		        System.Int32 m_Collider7 = this.<heelHit>k__BackingField.m_Collider

		        [instruction error - managed method being called is null]
		        single7 = single4
		          = m_Collider7.

		        [instruction error - managed method being called is null]
		        UnityEngine.RaycastHit heelHit3 = this.<heelHit>k__BackingField
		        System.Single single20 = this.<heelHit>k__BackingField.m_Normal.y
		          = m_Collider7.
		        System.Int32 m_Collider8 = this.<heelHit>k__BackingField.m_Collider

		        [instruction error - managed method being called is null]
		          = m_Collider8.
		        single20 = single4

		        UnityEngine.Vector3 vector32 = UnityEngine.Vector3.Cross()

		        UnityEngine.Vector3 normalized = .normalized
		        System.Single single21 = this.up.z
		        single21 = local99
		        single4 = single7
		          = single21 * .

		        if (local3 <= single4)
                    goto INSN_185107749
                endif
		        single4 = single7
		        single20 = single7
		        single7 = single20

		        INSN_185107749:
		        UnityEngine.RaycastHit heelHit4 = this.<heelHit>k__BackingField
		        System.Int32 m_Collider9 = this.<heelHit>k__BackingField.m_Collider
		        System.Single single22 = this.<heelHit>k__BackingField.m_Normal.y

		        [instruction error - managed method being called is null]
		        UnityEngine.RaycastHit heelHit5 = this.<heelHit>k__BackingField
		        System.Single single23 = this.<heelHit>k__BackingField.m_Normal.y
		          = m_Collider9.
		        System.Int32 m_Collider10 = this.<heelHit>k__BackingField.m_Collider

		        [instruction error - managed method being called is null]
		          = m_Collider10.

		        this.SetFootToPlane()

		        INSN_185107804:

		        UnityEngine.RaycastHit raycastHit5 = this.GetRaycastHit()
		        System.Int32 m_Collider11 = raycastHit5.m_Collider

		        [instruction error - managed method being called is null]
		          = m_Collider11.

		        [instruction error - managed method being called is null]
		        System.Single single24 = this.up.z
		          = m_Collider11.
		        RootMotion.FinalIK.Grounding grounding9 = this.grounding

		        if (grounding9.quality == 2)
                    goto INSN_185107902
                endif
		        System.Single maxFootRotationAngle = grounding9.maxFootRotationAngle
		        System.Single deltaTime = this.deltaTime
		        System.Single local118 = maxFootRotationAngle * 0.017453292

		        UnityEngine.Vector3 vector33 = UnityEngine.Vector3.RotateTowards()
		        System.Single single25 = vector33.z

		        INSN_185107902:

		        UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.FromToRotation()
		        this.toHitNormal = constant75

		        System.Single heightFromGround = this.GetHeightFromGround()
		        this.<heightFromGround>k__BackingField = heightFromGround

		        INSN_18510795B:
		        RootMotion.FinalIK.Grounding grounding10 = this.grounding
		        System.Single maxStep = grounding10.maxStep
		        System.Single heightFromGround2 = this.<heightFromGround>k__BackingField
		        this.<isGrounded>k__BackingField = quaternion
		        System.Single maxStep2 = grounding10.maxStep
		        maxStep = maxStep2

		        System.Single single26 = UnityEngine.Mathf.Clamp(heightFromGround2, maxStep, maxStep2) //(Single value, Single min, Single max)
		        RootMotion.FinalIK.Grounding grounding11 = this.grounding
		        single4 = single26

		        System.Boolean rootGrounded = grounding11.rootGrounded

		        if (rootGrounded != False)
                    goto INSN_1851079BC
                endif
		        ulong local134 = 0

		        INSN_1851079BC:
		        RootMotion.FinalIK.Grounding grounding12 = this.grounding
		        System.Single footSpeed = grounding12.footSpeed
		        System.Single IKOffset = this.<IKOffset>k__BackingField
		        local118 = footSpeed

		        System.Single single27 = RootMotion.Interp.LerpValue(IKOffset, local134, footSpeed, local118) //(Single value, Single target, Single increaseSpeed, Single decreaseSpeed)
		        RootMotion.FinalIK.Grounding grounding13 = this.grounding
		        this.<IKOffset>k__BackingField = single27
		        System.Single footSpeed2 = grounding13.footSpeed
		        System.Single local142 = footSpeed2 * this.deltaTime

		        System.Single single28 = UnityEngine.Mathf.Lerp(single27, local134, local142) //(Single a, Single b, Single t)
		        RootMotion.FinalIK.Grounding grounding14 = this.grounding
		        System.Single single29 = this.transformPosition.z
		        this.<IKOffset>k__BackingField = single28
		        UnityEngine.Transform root2 = grounding14.<root>k__BackingField

		        UnityEngine.Vector3 position2 = .position
		        System.Single single30 = position2.z

		        System.Single verticalOffset = grounding14.GetVerticalOffset()
		        RootMotion.FinalIK.Grounding grounding15 = this.grounding
		        System.Single maxStep3 = grounding15.maxStep
		        verticalOffset = maxStep3
		        ulong local155 = 0

		        System.Single single31 = UnityEngine.Mathf.Clamp(verticalOffset, local155, maxStep3) //(Single value, Single min, Single max)
		        single31 = local157
		        maxStep3 = local157

		        System.Single single32 = UnityEngine.Mathf.Clamp(single31, single31, maxStep3) //(Single value, Single min, Single max)
		        RootMotion.FinalIK.Grounding grounding16 = this.grounding
		        this.<IKOffset>k__BackingField = single32
		        System.Single maxFootRotationAngle2 = grounding16.maxFootRotationAngle

		        if (local3 >= maxFootRotationAngle2)
                    goto INSN_185107B57
                endif

		        if (maxFootRotationAngle2 >= 180)
                    goto INSN_185107B4E
                endif

		        UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity
		        RootMotion.FinalIK.Grounding grounding17 = this.grounding
		        UnityEngine.Quaternion toHitNormal = this.toHitNormal

		        UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.RotateTowards()

		        INSN_185107B4E:

		        INSN_185107B57:

		        UnityEngine.Quaternion identity2 = UnityEngine.Quaternion.identity
		        RootMotion.FinalIK.Grounding grounding18 = this.grounding
		        System.Single footRotationSpeed = grounding18.footRotationSpeed
		        System.Single local174 = footRotationSpeed * this.deltaTime
		        UnityEngine.Quaternion quaternion3 = this.r

		        UnityEngine.Quaternion quaternion4 = UnityEngine.Quaternion.Slerp()
		        System.Single single33 = this.up.z
		        this.r = constant101
		        System.Single single34 = this.transformPosition.z
		        local78 = local174
		        maxStep3 = local174
		        single34 = local78
		        this.<IKPosition>k__BackingField.z = single34
		        RootMotion.FinalIK.Grounding grounding19 = this.grounding
		        System.Single footRotationWeight = grounding19.footRotationWeight

		        UnityEngine.Quaternion identity3 = UnityEngine.Quaternion.identity
		        UnityEngine.Quaternion quaternion5 = this.r
		        local174 = footRotationWeight

		        UnityEngine.Quaternion quaternion6 = UnityEngine.Quaternion.Slerp()
		        this.rotationOffset = constant107
		    endif
            
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Grounding/Leg
	System.Single get_stepHeightFromGround()
		RootMotion.FinalIK.Grounding grounding = this.grounding
		System.Single maxStep = grounding.maxStep
		System.Single heightFromGround = this.<heightFromGround>k__BackingField

		System.Single single = UnityEngine.Mathf.Clamp(heightFromGround, maxStep, maxStep) //(Single value, Single min, Single max)
		return single
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Grounding/Leg
	UnityEngine.RaycastHit GetCapsuleHit(UnityEngine.Vector3 offsetFromHeel)
		  = offsetFromHeel.

		UnityEngine.Vector3 footCenterOffset = .GetFootCenterOffset()
		System.Single single = footCenterOffset.z

		if (offsetFromHeel.backVector != 0)
		endif
        
		  = offsetFromHeel.
		  = offsetFromHeel.

		if ( != 0)
            goto INSN_185104DC8
        endif
		  = footCenterOffset.

		UnityEngine.Vector3 position = .position
		System.Single single2 = position.z

		INSN_185104DC8:
		  = single2.
		  = offsetFromHeel.

		[instruction error - managed method being called is null]
		  = offsetFromHeel.

		[instruction error - managed method being called is null]
		  = offsetFromHeel.
		  = offsetFromHeel.
		ulong local11 = 0
		  = offsetFromHeel.

		[instruction error - managed method being called is null]

		System.Boolean boolean = UnityEngine.Physics.CapsuleCast()

		if (boolean == False)
            goto INSN_1851050EC
        endif

		[instruction error - managed method being called is null]
		  = boolean.

		[instruction error - managed method being called is null]

		if (boolean == False)
            goto INSN_1851050EC
        endif
		  = offsetFromHeel.
		  = boolean.
		  = offsetFromHeel.

		[instruction error - managed method being called is null]
		  = offsetFromHeel.

		[instruction error - managed method being called is null]

		INSN_1851050EC:

		[instruction error - managed method being called is null]
		  = single.

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		System.Single single3 = zero.z

		System.Boolean boolean2 = UnityEngine.Vector3.op_Equality()

		if (boolean2 == False)
            goto INSN_185105275
        endif

		[instruction error - managed method being called is null]
		  = boolean2.

		UnityEngine.Vector3 zero2 = UnityEngine.Vector3.zero
		System.Single single4 = zero2.z

		System.Boolean boolean3 = UnityEngine.Vector3.op_Equality()

		if (boolean3 == False)
            goto INSN_185105275
        endif
		  = offsetFromHeel.

		if ( != 0)
            goto INSN_1851051F8
        endif
		  = boolean3.

		UnityEngine.Vector3 position2 = .position
		System.Single single5 = position2.z

		INSN_1851051F8:
		  = single5.
		  = offsetFromHeel.

		[instruction error - managed method being called is null]

		INSN_185105275:
		this. = single
		this.<isGrounded>k__BackingField = single
		this.rotationOffset.z = single
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Grounding/Leg
	UnityEngine.RaycastHit GetRaycastHit(UnityEngine.Vector3 offsetFromHeel)
		ulong local2 = 0
		  = offsetFromHeel.
		  = offsetFromHeel.

		if ( == 0)
		      = local2.

		    UnityEngine.Vector3 position = .position
		    System.Single single = position.z
		else
		      = local2.
		      = offsetFromHeel.
		endif
        

		[instruction error - managed method being called is null]
		  = offsetFromHeel.

		[instruction error - managed method being called is null]
		  = offsetFromHeel.
		ulong local8 = 0

		if (local8 >= )
            goto INSN_1851058F2
        endif
		  = offsetFromHeel.

		System.Int32 int32 = UnityEngine.LayerMask.op_Implicit(local2) //(LayerMask mask)

		System.Boolean boolean = UnityEngine.Physics.Raycast()

		[instruction error - managed method being called is null]
		  = boolean.

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		System.Single single2 = zero.z

		System.Boolean boolean2 = UnityEngine.Vector3.op_Equality()

		if (boolean2 == False)
            goto INSN_1851058F2
        endif

		[instruction error - managed method being called is null]
		  = boolean2.

		UnityEngine.Vector3 zero2 = UnityEngine.Vector3.zero
		System.Single single3 = zero2.z

		System.Boolean boolean3 = UnityEngine.Vector3.op_Equality()

		if (boolean3 == False)
            goto INSN_1851058F2
        endif
		  = offsetFromHeel.

		if ( != 0)
            goto INSN_185105872
        endif
		  = boolean3.

		UnityEngine.Vector3 position2 = .position
		System.Single single4 = position2.z

		INSN_185105872:
		  = single4.
		  = offsetFromHeel.

		[instruction error - managed method being called is null]

		INSN_1851058F2:
		this. = local2
		this.<isGrounded>k__BackingField = local2
		this.rotationOffset.z = local2
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Grounding/Leg
	UnityEngine.Vector3 RotateNormal(UnityEngine.Vector3 normal)
		  = normal.

		if ( != 2)
		      = normal.
		    System.Single local2 =  * 0.017453292
		      = normal.

		    UnityEngine.Vector3 vector3 = UnityEngine.Vector3.RotateTowards()
		    System.Single single = vector3.z
		    this. = single
		    return this
		endif
        
		this. = 
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Grounding/Leg
	System.Void SetFootToPoint(UnityEngine.Vector3 normal, UnityEngine.Vector3 point)
		RootMotion.FinalIK.Grounding grounding = this.grounding
		System.Single single = this.up.z

		if (grounding.quality != 2)
		    System.Single maxFootRotationAngle = grounding.maxFootRotationAngle
		    System.Single deltaTime = this.deltaTime
		    System.Single single2 = normal.z
		    System.Single local8 = maxFootRotationAngle * 0.017453292

		    UnityEngine.Vector3 vector3 = UnityEngine.Vector3.RotateTowards()
		else
		    System.Single single3 = normal.z
		endif
        

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.FromToRotation()
		System.Single single4 = point.z
		this.toHitNormal = constant11

		System.Single heightFromGround = this.GetHeightFromGround()
		this.<heightFromGround>k__BackingField = heightFromGround
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Grounding/Leg
	System.Void SetFootToPlane(UnityEngine.Vector3 planeNormal, UnityEngine.Vector3 planePoint, UnityEngine.Vector3 heelHitPoint)
		RootMotion.FinalIK.Grounding grounding = this.grounding

		if (grounding.quality != 2)
		    System.Single maxFootRotationAngle = grounding.maxFootRotationAngle
		    System.Single deltaTime = this.deltaTime
		    System.Single local8 = maxFootRotationAngle * 0.017453292

		    UnityEngine.Vector3 vector3 = UnityEngine.Vector3.RotateTowards()
		else
		endif
        

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.FromToRotation()
		RootMotion.FinalIK.Grounding grounding2 = this.grounding
		this.toHitNormal = constant4
		System.Single single = planePoint.z

		UnityEngine.Vector3 vector32 = RootMotion.V3Tools.LineToPlane()

		System.Single heightFromGround = this.GetHeightFromGround(planeNormal) //(Vector3 hitPoint)
		System.Single single2 = heelHitPoint.z
		this.<heightFromGround>k__BackingField = heightFromGround

		System.Single heightFromGround2 = this.GetHeightFromGround(planeNormal) //(Vector3 hitPoint)
		System.Single heightFromGround3 = this.<heightFromGround>k__BackingField

		System.Single single3 = UnityEngine.Mathf.Clamp(heightFromGround3, -Infinity, heightFromGround2) //(Single value, Single min, Single max)
		this.<heightFromGround>k__BackingField = single3
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Grounding/Leg
	System.Single GetHeightFromGround(UnityEngine.Vector3 hitPoint)
		RootMotion.FinalIK.Grounding grounding = this.grounding

		System.Single verticalOffset = grounding.GetVerticalOffset()
		RootMotion.FinalIK.Grounding grounding2 = this.grounding
		UnityEngine.Transform root = grounding2.<root>k__BackingField

		UnityEngine.Vector3 position = grounding.position
		RootMotion.FinalIK.Grounding grounding3 = this.grounding

		System.Single verticalOffset2 = grounding2.GetVerticalOffset()
		verticalOffset2 = verticalOffset
		return verticalOffset2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Grounding/Leg
	System.Void RotateFoot()
		RootMotion.FinalIK.Grounding grounding = this.grounding
		System.Single maxFootRotationAngle = grounding.maxFootRotationAngle
		ulong local3 = 0

		if (local3 < maxFootRotationAngle)

		    if (maxFootRotationAngle < 180)

		        UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity
		        RootMotion.FinalIK.Grounding grounding2 = this.grounding
		        UnityEngine.Quaternion toHitNormal = this.toHitNormal

		        UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.RotateTowards()
		    else
		    else

		        UnityEngine.Quaternion identity2 = UnityEngine.Quaternion.identity
		    endif
            
		endif
        
		RootMotion.FinalIK.Grounding grounding3 = this.grounding
		System.Single footRotationSpeed = grounding3.footRotationSpeed
		System.Single local17 = footRotationSpeed * this.deltaTime
		UnityEngine.Quaternion quaternion2 = this.r

		UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.Slerp()
		this.r = constant16
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Grounding/Leg
	UnityEngine.Quaternion GetRotationOffsetTarget()
		ulong local1 = 0

		if (local1 < )

		    UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity

		    UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.RotateTowards()
		    this. = constant10
		    return this
		    return constant11
		endif
        

		UnityEngine.Quaternion identity2 = UnityEngine.Quaternion.identity
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Grounding/Leg
	System.Single get_rootYOffset()
		RootMotion.FinalIK.Grounding grounding = this.grounding
		System.Single single = this.transformPosition.z
		UnityEngine.Transform root = grounding.<root>k__BackingField

		UnityEngine.Vector3 position = .position
		RootMotion.FinalIK.Grounding grounding2 = this.grounding
		System.Single single2 = this.up.z
		System.Single single3 = position.z

		System.Single verticalOffset = grounding.GetVerticalOffset()
		return verticalOffset
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Grounding/Leg
	System.Void .ctor()

		UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity
		this.rotationOffset = constant3

		UnityEngine.Vector3 up = UnityEngine.Vector3.up
		System.Single single = up.z
		this.up.z = single

		base..ctor()
		return


