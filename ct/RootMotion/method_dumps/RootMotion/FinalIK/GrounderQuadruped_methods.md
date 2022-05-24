Type: GrounderQuadruped


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GrounderQuadruped
	System.Void OpenUserManual()

		UnityEngine.Application.OpenURL("http://www.root-motion.com/finalikdox/html/page9.html") //(String url)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GrounderQuadruped
	System.Void OpenScriptReference()

		UnityEngine.Application.OpenURL("http://www.root-motion.com/finalikdox/html/class_root_motion_1_1_final_i_k_1_1_grounder_quadruped.html") //(String url)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GrounderQuadruped
	System.Void ResetPosition()
		RootMotion.FinalIK.Grounding solver = this.solver

		solver.Reset()
		RootMotion.FinalIK.Grounding forelegSolver = this.forelegSolver

		forelegSolver.Reset()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GrounderQuadruped
	System.Boolean IsReadyToInitiate()
		UnityEngine.Transform pelvis = this.pelvis
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(pelvis, local3) //(Object x, Object y)

		if (boolean == False)
		    UnityEngine.Transform lastSpineBone = this.lastSpineBone
		    ulong local7 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(lastSpineBone, local7) //(Object x, Object y)

		    if (boolean2 == False)
		        RootMotion.FinalIK.IK[] legs = this.legs

		        if (legs.Length != 0)
		            RootMotion.FinalIK.IK[] forelegs = this.forelegs

		            if (forelegs.Length != 0)
		                UnityEngine.Transform characterRoot = this.characterRoot
		                ulong local13 = 0

		                System.Boolean boolean3 = UnityEngine.Object.op_Equality(characterRoot, local13) //(Object x, Object y)

		                if (boolean3 == False)
		                    RootMotion.FinalIK.IK[] legs2 = this.legs

		                    System.Boolean isReadyToInitiateLegs = this.IsReadyToInitiateLegs(legs2) //(IK[] ikComponents)

		                    if (isReadyToInitiateLegs != False)
		                        RootMotion.FinalIK.IK[] forelegs2 = this.forelegs

		                        System.Boolean isReadyToInitiateLegs2 = this.IsReadyToInitiateLegs(forelegs2) //(IK[] ikComponents)

		                        if (isReadyToInitiateLegs2 != False)
		                            return True
		                        endif
                                
		                        ulong local21 = 0
		                        return local21
		                        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GrounderQuadruped
	System.Boolean IsReadyToInitiateLegs(RootMotion.FinalIK.IK[] ikComponents)
		ulong local2 = 0
		System.Int32 length = ikComponents.Length

		if (local2 < length)
		    RootMotion.FinalIK.IK iK = ikComponents[local2]
		    ulong local6 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Equality(iK, local6) //(Object x, Object y)

		    if (boolean == False)

		        if (boolean != False)
                    goto INSN_1850D5CF1
                endif

		        if (boolean != False)
                    goto INSN_1850D5CE8
                endif

		        if (boolean == False)
		            local2 += 1
		        endif
                

		        UnityEngine.Transform transform = base.transform
		        ulong local11 = 0

		        RootMotion.Warning.Log("GrounderIK does not support AimIK, use CCDIK, FABRIK, LimbIK or TrigonometricIK instead.", transform, local11) //(String message, Transform context, Boolean logInEditMode)
		    endif
            
		    ulong local12 = 0
		    return local12

		    INSN_1850D5CE8:

		    INSN_1850D5CF1:
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GrounderQuadruped
	System.Void OnDisable()

		if ( != 0)
		    RootMotion.FinalIK.GrounderQuadruped/Foot[] feet = this.feet
		    ulong local2 = 0

		    while (local2 < feet.Length)
		        System.Int32 0 = 0
		        RootMotion.FinalIK.GrounderQuadruped/Foot foot = feet[]

		        if (foot != 0)
		            foot.rotation.w = local2
		        endif
                
		        RootMotion.FinalIK.GrounderQuadruped/Foot[] feet2 = this.feet
		        local2 += 1
		    endwhile
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GrounderQuadruped
	System.Void Update()
		System.Single weight = this.weight
		ulong local3 = 0
		ulong local4 = 0

		System.Single single = UnityEngine.Mathf.Clamp(weight, local3, 1) //(Single value, Single min, Single max)
		this.weight = single

		if (local4 < single)
		    this.solved = False

		    if ( == 0)
		        UnityEngine.Transform pelvis = this.pelvis
		        ulong local8 = 0

		        System.Boolean boolean = UnityEngine.Object.op_Equality(pelvis, local8) //(Object x, Object y)

		        if (boolean == False)
		            UnityEngine.Transform lastSpineBone = this.lastSpineBone
		            ulong local12 = 0

		            System.Boolean boolean2 = UnityEngine.Object.op_Equality(lastSpineBone, local12) //(Object x, Object y)

		            if (boolean2 == False)
		                RootMotion.FinalIK.IK[] legs = this.legs

		                if (legs.Length != 0)
		                    RootMotion.FinalIK.IK[] forelegs = this.forelegs

		                    if (forelegs.Length != 0)
		                        UnityEngine.Transform characterRoot = this.characterRoot
		                        ulong local18 = 0

		                        System.Boolean boolean3 = UnityEngine.Object.op_Equality(characterRoot, local18) //(Object x, Object y)

		                        if (boolean3 == False)
		                            RootMotion.FinalIK.IK[] legs2 = this.legs

		                            System.Boolean isReadyToInitiateLegs = this.IsReadyToInitiateLegs(legs2) //(IK[] ikComponents)

		                            if (isReadyToInitiateLegs != False)
		                                RootMotion.FinalIK.IK[] forelegs2 = this.forelegs

		                                System.Boolean isReadyToInitiateLegs2 = this.IsReadyToInitiateLegs(forelegs2) //(IK[] ikComponents)

		                                if (isReadyToInitiateLegs2 != False)

		                                    this.Initiate()
		                                endif
                                        
		                            endif
                                    
		                            return
		                            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GrounderQuadruped
	System.Void Initiate()
		RootMotion.FinalIK.IK[] legs = this.legs
		RootMotion.FinalIK.IK[] forelegs = this.forelegs
		System.Int32 length = forelegs.Length
		RootMotion.FinalIK.GrounderQuadruped/Foot[] local4 = new RootMotion.FinalIK.GrounderQuadruped/Foot[length]
		this.feet = local4
		ulong local6 = 0

		UnityEngine.Transform[] transformArray = this.InitiateFeet()
		RootMotion.FinalIK.IK[] legs2 = this.legs
		System.Int32 length2 = legs2.Length

		UnityEngine.Transform[] transformArray2 = this.InitiateFeet()
		UnityEngine.Transform pelvis = this.pelvis

		UnityEngine.Vector3 localPosition = .localPosition
		UnityEngine.Transform pelvis2 = this.pelvis
		System.Single single = localPosition.z
		this.animatedPelvisLocalPosition.z = single

		UnityEngine.Quaternion localRotation = .localRotation
		UnityEngine.Transform head = this.head
		this.animatedPelvisLocalRotation = constant17
		ulong local22 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(head, local22) //(Object x, Object y)

		if (boolean != False)
		    UnityEngine.Transform head2 = this.head

		    UnityEngine.Quaternion localRotation2 = .localRotation
		    this.animatedHeadLocalRotation = constant25
		endif
        
		UnityEngine.GameObject gameObject = new UnityEngine.GameObject()

		gameObject..ctor()

		UnityEngine.Transform transform = gameObject.transform
		this.forefeetRoot = transform
		UnityEngine.Transform forefeetRoot = this.forefeetRoot

		UnityEngine.Transform transform2 = base.transform

		forefeetRoot.parent = transform2
		UnityEngine.Transform forefeetRoot2 = this.forefeetRoot

		forefeetRoot2.name = "Forefeet Root"
		RootMotion.FinalIK.Grounding solver = this.solver

		UnityEngine.Transform transform3 = base.transform

		solver.Initiate(transform3, transformArray) //(Transform root, Transform[] feet)
		RootMotion.FinalIK.Grounding forelegSolver = this.forelegSolver
		UnityEngine.Transform forefeetRoot3 = this.forefeetRoot

		forelegSolver.Initiate(forefeetRoot3, transformArray2) //(Transform root, Transform[] feet)

		while (local6 < transformArray.Length)
		    RootMotion.FinalIK.Grounding solver2 = this.solver
		    RootMotion.FinalIK.Grounding/Leg[] legs3 = solver2.<legs>k__BackingField
		    RootMotion.FinalIK.Grounding/Leg leg = legs3[local6]
		    System.Int32 0 = 0
		    forelegSolver.pelvisDamper = leg
		    local6 += 1
		endwhile
        

		while (local6 < transformArray2.Length)
		    RootMotion.FinalIK.IK[] legs4 = this.legs
		    RootMotion.FinalIK.Grounding forelegSolver2 = this.forelegSolver
		    RootMotion.FinalIK.Grounding/Leg[] legs5 = forelegSolver2.<legs>k__BackingField
		    RootMotion.FinalIK.Grounding/Leg leg2 = legs5[local6]
		    System.Int32 length3 = legs4.Length
		    length3 += local6
		    local6 = length3
		    System.Int32 0 = 0
		    local6 += 1
		endwhile
        
		UnityEngine.Transform characterRoot = this.characterRoot

		UnityEngine.Rigidbody component = characterRoot.GetComponent<UnityEngine.Rigidbody>()
		this.characterRootRigidbody = component
		this.<initiated>k__BackingField = True
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GrounderQuadruped
	UnityEngine.Transform[] InitiateFeet(RootMotion.FinalIK.IK[] ikComponents, RootMotion.FinalIK.GrounderQuadruped/Foot[]& f, System.Int32 indexOffset)
		System.Int32 length = ikComponents.Length
		UnityEngine.Transform[] local5 = new UnityEngine.Transform[length]
		ulong local6 = 0
		ulong local7 = 0
		System.Int32 length2 = ikComponents.Length

		if (local7 < length2)
		    RootMotion.FinalIK.IK local9 = ikComponents[]

		    RootMotion.FinalIK.IKSolver iKSolver = local9.GetIKSolver()

		    RootMotion.FinalIK.IKSolver/Point[] points = iKSolver.GetPoints()
		    RootMotion.FinalIK.IK local12 = ikComponents[]

		    RootMotion.FinalIK.IKSolver iKSolver2 = local12.GetIKSolver()
		    System.Int32 length3 = points.Length
		    System.Int32 local15 = length3 - 1
		    RootMotion.FinalIK.IKSolver/Point point = points[local15]
		    UnityEngine.Transform transform = point.transform
		    ulong local18 = 0

		    ..ctor(iKSolver2, transform) //(IKSolver solver, Transform transform)
		    indexOffset += local6
		     += 
		    RootMotion.FinalIK.IKSolver/Point local21 = points[]

		    if (local21 != 0)

		        if (indexOffset == 0)
                    goto INSN_1850D56CD
                endif
		    endif
            
		    RootMotion.FinalIK.IKSolver/UpdateDelegate updateDelegate = new RootMotion.FinalIK.IKSolver/UpdateDelegate()

		    updateDelegate..ctor()

		    System.Delegate delegate = System.Delegate.Combine()

		    if (delegate == 0)
                goto INSN_1850D55ED
            endif

		    if (delegate == 0)
                goto INSN_1850D56F9
            endif

		    INSN_1850D55ED:
		    RootMotion.FinalIK.IKSolver/UpdateDelegate updateDelegate2 = new RootMotion.FinalIK.IKSolver/UpdateDelegate()

		    updateDelegate2..ctor()

		    System.Delegate delegate2 = System.Delegate.Combine()

		    if (delegate2 == 0)
                goto INSN_1850D567C
            endif

		    if (delegate2 == 0)
                goto INSN_1850D56DD
            endif

		    INSN_1850D567C:
		    local6 += 1
		endif
        
		return local5
		throw new System.NullReferenceException()

		INSN_1850D56CD:

		INSN_1850D56F9:



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GrounderQuadruped
	System.Void LateUpdate()
		ulong local1 = 0

		if (local1 < )
		    System.Single rootRotationWeight = this.rootRotationWeight
		    ulong local4 = 0

		    System.Single single = UnityEngine.Mathf.Clamp(rootRotationWeight, local4, 1) //(Single value, Single min, Single max)
		    System.Single maxRootRotation = this.maxRootRotation
		    this.rootRotationWeight = single
		    System.Single minRootRotation = this.minRootRotation

		    System.Single single2 = UnityEngine.Mathf.Clamp(minRootRotation, -90, maxRootRotation) //(Single value, Single min, Single max)
		    this.minRootRotation = single2
		    System.Single maxRootRotation2 = this.maxRootRotation

		    System.Single single3 = UnityEngine.Mathf.Clamp(maxRootRotation2, single2, 90) //(Single value, Single min, Single max)
		    this.maxRootRotation = single3
		    System.Single rootRotationSpeed = this.rootRotationSpeed
		    ulong local15 = 0

		    System.Single single4 = UnityEngine.Mathf.Clamp(rootRotationSpeed, local15, rootRotationSpeed) //(Single value, Single min, Single max)
		    this.rootRotationSpeed = single4
		    System.Single maxLegOffset = this.maxLegOffset
		    ulong local19 = 0
		    rootRotationSpeed = maxLegOffset

		    System.Single single5 = UnityEngine.Mathf.Clamp(maxLegOffset, local19, rootRotationSpeed) //(Single value, Single min, Single max)
		    this.maxLegOffset = single5
		    System.Single maxForeLegOffset = this.maxForeLegOffset
		    ulong local23 = 0
		    rootRotationSpeed = maxForeLegOffset

		    System.Single single6 = UnityEngine.Mathf.Clamp(maxForeLegOffset, local23, rootRotationSpeed) //(Single value, Single min, Single max)
		    this.maxForeLegOffset = single6
		    ulong local26 = 0
		    System.Single maintainHeadRotationWeight = this.maintainHeadRotationWeight

		    System.Single single7 = UnityEngine.Mathf.Clamp(maintainHeadRotationWeight, local26, 1) //(Single value, Single min, Single max)
		    this.maintainHeadRotationWeight = single7

		    this.RootRotation()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GrounderQuadruped
	System.Void RootRotation()
		ulong local1 = 0
		ulong local2 = 0

		if (local2 < this.rootRotationWeight)

		    if (local2 < this.rootRotationSpeed)
		        RootMotion.FinalIK.Grounding solver = this.solver
		        solver.rotateSolver = True
		        RootMotion.FinalIK.Grounding forelegSolver = this.forelegSolver
		        forelegSolver.rotateSolver = True
		        UnityEngine.Transform characterRoot = this.characterRoot

		        UnityEngine.Vector3 forward = .forward

		        [instruction error - managed method being called is null]

		        UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.LookRotation()
		        RootMotion.FinalIK.Grounding forelegSolver2 = this.forelegSolver
		        System.Int32 m_Collider = forelegSolver2.<rootHit>k__BackingField.m_Collider

		        [instruction error - managed method being called is null]
		          = m_Collider.
		        RootMotion.FinalIK.Grounding solver2 = this.solver
		        System.Int32 m_Collider2 = solver2.<rootHit>k__BackingField.m_Collider

		        [instruction error - managed method being called is null]
		          = m_Collider2.

		        UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.Inverse()

		        UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		        System.Single local29 =  * 57.29578
		        System.Single maxRootRotation = this.maxRootRotation
		        System.Single minRootRotation = this.minRootRotation
		        System.Single local33 = local29 * this.rootRotationWeight

		        System.Single single = UnityEngine.Mathf.Clamp(local33, minRootRotation, maxRootRotation) //(Single value, Single min, Single max)
		        ulong local36 = 0

		        System.Single deltaTime = UnityEngine.Time.deltaTime
		        System.Single rootRotationSpeed = this.rootRotationSpeed
		        minRootRotation = single
		        deltaTime = local35

		        System.Single single2 = UnityEngine.Mathf.Lerp(deltaTime, minRootRotation, rootRotationSpeed) //(Single a, Single b, Single t)
		        UnityEngine.Rigidbody characterRootRigidbody = this.characterRootRigidbody
		        this.angle = single2
		        ulong local43 = 0

		        System.Boolean boolean = UnityEngine.Object.op_Equality(characterRootRigidbody, local43) //(Object x, Object y)
		        UnityEngine.Transform characterRoot2 = this.characterRoot

		        if (boolean != False)
                    goto INSN_1850D719D
                endif
		        UnityEngine.Rigidbody characterRootRigidbody2 = this.characterRootRigidbody

		        UnityEngine.Quaternion rotation = characterRootRigidbody.rotation
		        UnityEngine.Transform characterRoot3 = this.characterRoot

		        UnityEngine.Vector3 right = characterRootRigidbody.right
		        minRootRotation = local50

		        UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.AngleAxis()

		        UnityEngine.Quaternion quaternion4 = UnityEngine.Quaternion.op_Multiply()

		        UnityEngine.Quaternion quaternion5 = UnityEngine.Quaternion.Slerp()

		        characterRootRigidbody2.MoveRotation()
		    endif
            
		    return

		    INSN_1850D719D:

		    UnityEngine.Quaternion rotation2 = .rotation

		    UnityEngine.Vector3 right2 = .right

		    UnityEngine.Quaternion quaternion6 = UnityEngine.Quaternion.AngleAxis()

		    UnityEngine.Quaternion quaternion7 = UnityEngine.Quaternion.op_Multiply()

		    UnityEngine.Quaternion quaternion8 = UnityEngine.Quaternion.Slerp()

		    .set_rotation()
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GrounderQuadruped
	System.Void OnSolverUpdate()

		System.Boolean enabled = base.enabled

		if (enabled != False)
		    ulong local3 = 0
		    ulong local4 = 0

		    if (local3 < this.lastWeight)

		        if ( != local4)
		            RootMotion.FinalIK.GrounderQuadruped/Foot[] feet = this.feet

		            while (local4 < feet.Length)
		                System.Int32 0 = 0
		                RootMotion.FinalIK.GrounderQuadruped/Foot foot = feet[]

		                if (foot != 0)
		                    foot.rotation.w = local4
		                endif
                        
		                RootMotion.FinalIK.GrounderQuadruped/Foot[] feet2 = this.feet
		                local4 += 1
		            endwhile
                    
		            System.Single weight = this.weight
		            this.lastWeight = weight

		            if (this.solved != local4)
                        goto INSN_1850D6BBF
                    endif
		            RootMotion.FinalIK.Grounder/GrounderDelegate onPreGrounder = this.OnPreGrounder

		            if (onPreGrounder == 0)
                        goto INSN_1850D649D
                    endif

		            onPreGrounder.Invoke()

		            INSN_1850D649D:
		            UnityEngine.Transform pelvis = this.pelvis

		            UnityEngine.Vector3 localPosition = onPreGrounder.localPosition
		            System.Single single = this.solvedPelvisLocalPosition.z

		            System.Boolean boolean = UnityEngine.Vector3.op_Inequality()
		            UnityEngine.Transform pelvis2 = this.pelvis

		            if (boolean != False)
                        goto INSN_1850D6520
                    endif

		            pelvis2.set_localPosition()

		            INSN_1850D6520:

		            UnityEngine.Vector3 localPosition2 = pelvis2.localPosition
		            System.Single single2 = localPosition2.z
		            this.animatedPelvisLocalPosition.z = single2
		            UnityEngine.Transform pelvis3 = this.pelvis

		            UnityEngine.Quaternion localRotation = pelvis2.localRotation

		            System.Boolean boolean2 = UnityEngine.Quaternion.op_Inequality()
		            UnityEngine.Transform pelvis4 = this.pelvis

		            if (boolean2 != False)
                        goto INSN_1850D65B2
                    endif

		            pelvis4.set_localRotation()

		            INSN_1850D65B2:

		            UnityEngine.Quaternion localRotation2 = pelvis4.localRotation
		            this.animatedPelvisLocalRotation = constant21
		            UnityEngine.Transform head = this.head
		            ulong local37 = 0

		            System.Boolean boolean3 = UnityEngine.Object.op_Inequality(head, local37) //(Object x, Object y)

		            if (boolean3 == False)
                        goto INSN_1850D669B
                    endif
		            UnityEngine.Transform head2 = this.head

		            UnityEngine.Quaternion localRotation3 = head.localRotation

		            System.Boolean boolean4 = UnityEngine.Quaternion.op_Inequality()
		            UnityEngine.Transform head3 = this.head

		            if (boolean4 != False)
                        goto INSN_1850D6679
                    endif

		            head3.set_localRotation()

		            INSN_1850D6679:

		            UnityEngine.Quaternion localRotation4 = head3.localRotation
		            this.animatedHeadLocalRotation = constant32

		            INSN_1850D669B:
		            RootMotion.FinalIK.GrounderQuadruped/Foot[] feet3 = this.feet

		            while (local4 < feet3.Length)
		                System.Int32 0 = 0

		                UnityEngine.Quaternion rotation = local4.rotation
		                local4 += 1
		                feet3[2] = constant37
		                RootMotion.FinalIK.GrounderQuadruped/Foot[] feet4 = this.feet

		                if (feet4 == 0)
		                endwhile
                        
		                goto INSN_1850D6716
                        

		                INSN_1850D6716:
		                UnityEngine.Transform head4 = this.head
		                ulong local56 = 0

		                System.Boolean boolean5 = UnityEngine.Object.op_Inequality(head4, local56) //(Object x, Object y)

		                if (boolean5 == False)
                            goto INSN_1850D6772
                        endif
		                UnityEngine.Transform head5 = this.head

		                UnityEngine.Quaternion rotation2 = head4.rotation
		                this.headRotation = constant45

		                INSN_1850D6772:

		                this.UpdateForefeetRoot()
		                RootMotion.FinalIK.Grounding solver = this.solver

		                solver.Update()
		                RootMotion.FinalIK.Grounding forelegSolver = this.forelegSolver

		                forelegSolver.Update()
		                UnityEngine.Transform pelvis5 = this.pelvis

		                UnityEngine.Vector3 position = forelegSolver.position
		                RootMotion.FinalIK.Grounding solver2 = this.solver
		                RootMotion.FinalIK.Grounding/Pelvis pelvis6 = solver2.<pelvis>k__BackingField

		                pelvis5.set_position()
		                UnityEngine.Transform lastSpineBone = this.lastSpineBone

		                UnityEngine.Vector3 position2 = pelvis5.position
		                UnityEngine.Transform pelvis7 = this.pelvis

		                UnityEngine.Vector3 position3 = pelvis5.position
		                UnityEngine.Transform lastSpineBone2 = this.lastSpineBone

		                UnityEngine.Vector3 position4 = pelvis5.position
		                RootMotion.FinalIK.Grounding forelegSolver2 = this.forelegSolver
		                UnityEngine.Transform root = forelegSolver2.<root>k__BackingField

		                UnityEngine.Vector3 up = pelvis5.up
		                RootMotion.FinalIK.Grounding forelegSolver3 = this.forelegSolver
		                RootMotion.FinalIK.Grounding/Pelvis pelvis8 = forelegSolver3.<pelvis>k__BackingField
		                System.Single heightOffset = pelvis8.<heightOffset>k__BackingField

		                System.Single single3 = UnityEngine.Mathf.Clamp(heightOffset, -Infinity, local3) //(Single value, Single min, Single max)
		                RootMotion.FinalIK.Grounding solver3 = this.solver
		                UnityEngine.Transform root2 = solver3.<root>k__BackingField

		                UnityEngine.Vector3 up2 = pelvis5.up
		                RootMotion.FinalIK.Grounding solver4 = this.solver
		                RootMotion.FinalIK.Grounding/Pelvis pelvis9 = solver4.<pelvis>k__BackingField
		                UnityEngine.Transform pelvis10 = this.pelvis

		                UnityEngine.Vector3 position5 = solver4.position

		                UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.FromToRotation()
		                UnityEngine.Transform pelvis11 = this.pelvis

		                UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity

		                UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.Slerp()
		                UnityEngine.Transform pelvis12 = this.pelvis

		                UnityEngine.Quaternion rotation3 = solver4.rotation

		                UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.op_Multiply()

		                pelvis11.set_rotation()
		                RootMotion.FinalIK.GrounderQuadruped/Foot[] feet5 = this.feet

		                while (local4 < feet5.Length)
		                    System.Int32 0 = 0

		                    if (local4 < 2)
		                    else
		                    endif
                            
		                    RootMotion.FinalIK.GrounderQuadruped/Foot foot2 = feet5[]

		                    this.SetFootIK()
		                    RootMotion.FinalIK.GrounderQuadruped/Foot[] feet6 = this.feet
		                    local4 += 1

		                    if (feet6 == 0)
		                    endwhile
                            
		                    goto INSN_1850D6BA1
                            

		                    INSN_1850D6BA1:
		                    RootMotion.FinalIK.Grounder/GrounderDelegate onPostGrounder = this.OnPostGrounder
		                    this.solved = True
		                    this.solvedFeet = local4

		                    if (onPostGrounder == 0)
                                goto INSN_1850D6BBF
                            endif

		                    onPostGrounder.Invoke()
		                endif
                        
		            endif
                    
		            return
		            throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GrounderQuadruped
	System.Void UpdateForefeetRoot()

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		ulong local4 = 0
		RootMotion.FinalIK.Grounding forelegSolver = this.forelegSolver
		RootMotion.FinalIK.Grounding/Leg[] legs = forelegSolver.<legs>k__BackingField

		if (local4 < legs.Length)
		    RootMotion.FinalIK.Grounding/Leg[] legs2 = forelegSolver.<legs>k__BackingField
		    RootMotion.FinalIK.Grounding/Leg leg = legs2[local4]
		    UnityEngine.Transform transform = leg.<transform>k__BackingField

		    UnityEngine.Vector3 position = legs2.position
		    local4 += 1
		    RootMotion.FinalIK.Grounding forelegSolver2 = this.forelegSolver
		endif
        
		RootMotion.FinalIK.IK[] forelegs = this.forelegs

		UnityEngine.Transform transform2 = base.transform

		UnityEngine.Vector3 position2 = this.position

		UnityEngine.Transform transform3 = base.transform

		UnityEngine.Vector3 up = this.up

		[instruction error - managed method being called is null]
		UnityEngine.Transform forefeetRoot = this.forefeetRoot

		UnityEngine.Transform transform4 = base.transform

		UnityEngine.Vector3 position3 = this.position

		UnityEngine.Vector3 normalized = this.normalized
		ulong local35 = 0
		System.Single single = normalized.z

		System.Single magnitude = this.magnitude

		forefeetRoot.position = local35
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GrounderQuadruped
	System.Void SetFootIK(RootMotion.FinalIK.GrounderQuadruped/Foot foot, System.Single maxOffset)

		UnityEngine.Vector3 position = this.position

		UnityEngine.Vector3 position2 = this.position

		UnityEngine.Vector3 vector3 = UnityEngine.Vector3.ClampMagnitude()
		System.Single single = vector3.z
		this.weight = single
		System.Single weight = this.weight
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GrounderQuadruped
	System.Void OnPostSolverUpdate()
		ulong local1 = 0

		if (local1 < )

		    System.Boolean enabled = base.enabled

		    if (enabled != False)
		        System.Int32 solvedFeet = this.solvedFeet
		        RootMotion.FinalIK.GrounderQuadruped/Foot[] feet = this.feet
		        solvedFeet += 1
		        this.solvedFeet = solvedFeet
		        ulong local6 = 0

		        while (local6 < feet.Length)
		            System.Int32 0 = 0
		            ulong local7 = 0

		            UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity
		            RootMotion.FinalIK.GrounderQuadruped/Foot[] feet2 = this.feet
		              = local7.

		            UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Slerp()
		            RootMotion.FinalIK.GrounderQuadruped/Foot[] feet3 = this.feet

		            UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.op_Multiply()

		            feet3.rotation = local7
		            RootMotion.FinalIK.GrounderQuadruped/Foot[] feet4 = this.feet
		            local6 += 1
		        endwhile
                
		        UnityEngine.Transform head = this.head
		        ulong local19 = 0

		        System.Boolean boolean = UnityEngine.Object.op_Inequality(head, local19) //(Object x, Object y)

		        if (boolean == False)
                    goto INSN_1850D6268
                endif
		        UnityEngine.Transform head2 = this.head

		        UnityEngine.Quaternion rotation = head.rotation
		        System.Single weight = this.weight
		        System.Single local26 = weight * this.maintainHeadRotationWeight

		        UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.Lerp()

		        head2.set_rotation()

		        INSN_1850D6268:
		        UnityEngine.Transform pelvis = this.pelvis

		        UnityEngine.Vector3 localPosition = head2.localPosition
		        UnityEngine.Transform pelvis2 = this.pelvis
		        System.Single single = localPosition.z
		        this.solvedPelvisLocalPosition.z = single

		        UnityEngine.Quaternion localRotation = head2.localRotation
		        UnityEngine.Transform head3 = this.head
		        this.solvedPelvisLocalRotation = constant28
		        ulong local38 = 0

		        System.Boolean boolean2 = UnityEngine.Object.op_Inequality(head3, local38) //(Object x, Object y)

		        if (boolean2 == False)
                    goto INSN_1850D6311
                endif
		        UnityEngine.Transform head4 = this.head

		        UnityEngine.Quaternion localRotation2 = head3.localRotation
		        this.solvedHeadLocalRotation = constant35

		        INSN_1850D6311:
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GrounderQuadruped
	System.Void OnDestroy()

		if ( != 0)
		    RootMotion.FinalIK.IK[] legs = this.legs

		    this.DestroyLegs(legs) //(IK[] ikComponents)
		    RootMotion.FinalIK.IK[] forelegs = this.forelegs

		    this.DestroyLegs(forelegs) //(IK[] ikComponents)
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GrounderQuadruped
	System.Void DestroyLegs(RootMotion.FinalIK.IK[] ikComponents)
		ulong local2 = 0
		ulong local3 = 0
		System.Int32 length = ikComponents.Length

		if (local3 < length)
		    RootMotion.FinalIK.IK iK = ikComponents[local2]
		    ulong local7 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Inequality(iK, local7) //(Object x, Object y)

		    if (boolean != False)

		        RootMotion.FinalIK.IKSolver iKSolver = iK.GetIKSolver()
		        RootMotion.FinalIK.IKSolver/UpdateDelegate updateDelegate = new RootMotion.FinalIK.IKSolver/UpdateDelegate()

		        updateDelegate..ctor(this, {'OnSolverUpdate' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		        System.Delegate delegate = System.Delegate.Remove(updateDelegate, updateDelegate) //(Delegate source, Delegate value)
		        ulong local14 = 0

		        if (delegate != 0)

		            if (delegate == 0)
                        goto INSN_1850D5314
                    endif
		        endif
                
		        iKSolver.OnPreUpdate = local14

		        RootMotion.FinalIK.IKSolver iKSolver2 = iK.GetIKSolver()
		        RootMotion.FinalIK.IKSolver/UpdateDelegate updateDelegate2 = new RootMotion.FinalIK.IKSolver/UpdateDelegate()

		        updateDelegate2..ctor(this, {'OnPostSolverUpdate' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		        System.Delegate delegate2 = System.Delegate.Remove(updateDelegate2, updateDelegate2) //(Delegate source, Delegate value)

		        if (delegate2 == 0)
                    goto INSN_1850D52D6
                endif

		        if (delegate2 == 0)
                    goto INSN_1850D5308
                endif

		        INSN_1850D52D6:
		        iKSolver2.OnPostUpdate = delegate2
		    endif
            
		    local2 += 1
		endif
        
		return

		INSN_1850D5308:

		INSN_1850D5314:



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GrounderQuadruped
	System.Void .ctor()
		RootMotion.FinalIK.Grounding grounding = new RootMotion.FinalIK.Grounding()
		grounding.maxStep = 0.5
		grounding.footSpeed = 2.5
		grounding.footRadius = 0.15
		grounding.prediction = 0.05
		grounding.footRotationWeight = 1
		grounding.footRotationSpeed = 7
		grounding.maxFootRotationAngle = 45
		grounding.pelvisSpeed = 5
		grounding.lowerPelvisWeight = 1
		grounding.rootSphereCastRadius = 0.1
		grounding.overstepFallsDown = True
		grounding.quality = 2

		grounding..ctor()
		this.forelegSolver = grounding
		this.rootRotationWeight = 0.5
		this.minRootRotation = -25
		this.maxRootRotation = 45
		this.rootRotationSpeed = 5
		this.maxLegOffset = 0.5
		this.maxForeLegOffset = 0.5
		this.maintainHeadRotationWeight = 0.5

		UnityEngine.Vector3 down = UnityEngine.Vector3.down
		ulong local5 = 0
		System.Single single = down.z
		this.gravity.z = single
		RootMotion.FinalIK.GrounderQuadruped/Foot[] local7 = new RootMotion.FinalIK.GrounderQuadruped/Foot[local5]
		this.feet = local7

		base..ctor()
		return


