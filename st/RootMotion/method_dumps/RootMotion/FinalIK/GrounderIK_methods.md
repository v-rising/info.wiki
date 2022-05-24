Type: GrounderIK


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GrounderIK
	System.Void OpenUserManual()

		UnityEngine.Application.OpenURL("http://www.root-motion.com/finalikdox/html/page9.html") //(String url)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GrounderIK
	System.Void OpenScriptReference()

		UnityEngine.Application.OpenURL("http://www.root-motion.com/finalikdox/html/class_root_motion_1_1_final_i_k_1_1_grounder_i_k.html") //(String url)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GrounderIK
	System.Void ResetPosition()
		RootMotion.FinalIK.Grounding solver = this.solver

		solver.Reset()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GrounderIK
	System.Boolean IsReadyToInitiate()
		UnityEngine.Transform pelvis = this.pelvis
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(pelvis, local3) //(Object x, Object y)

		if (boolean == False)
		    RootMotion.FinalIK.IK[] legs = this.legs

		    if (legs.Length != 0)
		        ulong local6 = 0
		        System.Int32 length = legs.Length

		        if (local6 >= length)
                    goto INSN_1839B008A
                endif
		        RootMotion.FinalIK.IK iK = legs[local6]
		        ulong local10 = 0

		        System.Boolean boolean2 = UnityEngine.Object.op_Equality(iK, local10) //(Object x, Object y)

		        if (boolean2 == False)

		            if (boolean2 != False)
                        goto INSN_1839B0081
                    endif

		            if (boolean2 != False)
                        goto INSN_1839B0078
                    endif

		            if (boolean2 == False)
		                local6 += 1
		            endif
                    

		            UnityEngine.Transform transform = base.transform
		            ulong local15 = 0

		            RootMotion.Warning.Log("GrounderIK does not support AimIK, use CCDIK, FABRIK, LimbIK or TrigonometricIK instead.", transform, local15) //(String message, Transform context, Boolean logInEditMode)
		        endif
                
		        ulong local16 = 0
		        return local16

		        INSN_1839B0078:

		        INSN_1839B0081:

		        INSN_1839B008A:
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GrounderIK
	System.Void OnDisable()

		if ( != 0)
		    RootMotion.FinalIK.IK[] legs = this.legs
		    ulong local2 = 0

		    while (local2 < legs.Length)
		        RootMotion.FinalIK.IK iK = legs[local2]
		        ulong local5 = 0

		        System.Boolean boolean = UnityEngine.Object.op_Inequality(iK, local5) //(Object x, Object y)

		        if (boolean != False)
		            RootMotion.FinalIK.IK[] legs2 = this.legs
		            RootMotion.FinalIK.IK iK2 = legs2[local2]

		            RootMotion.FinalIK.IKSolver iKSolver = iK2.GetIKSolver()
		            iKSolver.IKPositionWeight = local2
		        endif
                
		        RootMotion.FinalIK.IK[] legs3 = this.legs
		        local2 += 1
		    endwhile
            
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GrounderIK
	System.Void Update()
		System.Single weight = this.weight
		ulong local3 = 0
		ulong local4 = 0

		System.Single single = UnityEngine.Mathf.Clamp(weight, local3, 1) //(Single value, Single min, Single max)
		this.weight = single

		if (local4 < single)
		    this.solved = False

		    if ( == 0)

		        System.Boolean isReadyToInitiate = this.IsReadyToInitiate()

		        if (isReadyToInitiate == False)
                    goto INSN_1839B12A4
                endif

		        this.Initiate()
		    else
		        System.Single rootRotationWeight = this.rootRotationWeight
		        ulong local11 = 0

		        System.Single single2 = UnityEngine.Mathf.Clamp(rootRotationWeight, local11, 1) //(Single value, Single min, Single max)
		        this.rootRotationWeight = single2
		        System.Single rootRotationSpeed = this.rootRotationSpeed
		        ulong local15 = 0

		        System.Single single3 = UnityEngine.Mathf.Clamp(rootRotationSpeed, local15, rootRotationSpeed) //(Single value, Single min, Single max)
		        UnityEngine.Transform characterRoot = this.characterRoot
		        this.rootRotationSpeed = single3
		        ulong local19 = 0

		        System.Boolean boolean = UnityEngine.Object.op_Inequality(characterRoot, local19) //(Object x, Object y)

		        if (boolean != False)
		            System.Single rootRotationSpeed2 = this.rootRotationSpeed

		            if (rootRotationSpeed2 > local4)
		                System.Single rootRotationWeight2 = this.rootRotationWeight

		                if (rootRotationWeight2 > local4)
		                    RootMotion.FinalIK.Grounding solver = this.solver

		                    UnityEngine.Vector3 legsPlaneNormal = characterRoot.GetLegsPlaneNormal()
		                    ulong local26 = 0

		                    if (1 > this.rootRotationWeight)

		                        UnityEngine.Vector3 up = UnityEngine.Vector3.up

		                        UnityEngine.Vector3 vector3 = UnityEngine.Vector3.Slerp()
		                    endif
                            

		                    UnityEngine.Transform transform = base.transform

		                    UnityEngine.Vector3 up2 = this.up

		                    UnityEngine.Vector3 up3 = UnityEngine.Vector3.up

		                    UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.FromToRotation()
		                    UnityEngine.Transform characterRoot2 = this.characterRoot

		                    UnityEngine.Quaternion rotation = this.rotation

		                    UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.op_Multiply()

		                    UnityEngine.Transform transform2 = base.transform

		                    UnityEngine.Vector3 up4 = this.up

		                    UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.FromToRotation()
		                    UnityEngine.Transform characterRoot3 = this.characterRoot

		                    UnityEngine.Quaternion rotation2 = this.rotation

		                    UnityEngine.Quaternion quaternion4 = UnityEngine.Quaternion.op_Multiply()

		                    UnityEngine.Quaternion quaternion5 = UnityEngine.Quaternion.RotateTowards()
		                    UnityEngine.Rigidbody characterRootRigidbody = this.characterRootRigidbody
		                    ulong local65 = 0

		                    System.Boolean boolean2 = UnityEngine.Object.op_Equality(characterRootRigidbody, local65) //(Object x, Object y)
		                    UnityEngine.Transform characterRoot4 = this.characterRoot

		                    if (boolean2 != False)
                                goto INSN_1839B12C2
                            endif
		                    UnityEngine.Rigidbody characterRootRigidbody2 = this.characterRootRigidbody

		                    UnityEngine.Quaternion rotation3 = characterRootRigidbody.rotation
		                    ulong local71 = 0

		                    System.Single deltaTime = UnityEngine.Time.deltaTime

		                    UnityEngine.Quaternion quaternion6 = UnityEngine.Quaternion.Lerp()

		                    characterRootRigidbody2.MoveRotation()
		                endif
                        
		            endif
                    
		            return

		            INSN_1839B12C2:

		            UnityEngine.Quaternion rotation4 = characterRoot.rotation
		            ulong local78 = 0

		            System.Single deltaTime2 = UnityEngine.Time.deltaTime

		            UnityEngine.Quaternion quaternion7 = UnityEngine.Quaternion.Lerp()

		            .set_rotation()
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GrounderIK
	System.Void Initiate()
		RootMotion.FinalIK.IK[] legs = this.legs
		System.Int32 length = legs.Length
		UnityEngine.Transform[] local3 = new UnityEngine.Transform[length]
		this.feet = local3
		RootMotion.FinalIK.IK[] legs2 = this.legs
		System.Int32 length2 = legs2.Length
		UnityEngine.Quaternion[] local6 = new UnityEngine.Quaternion[length2]
		this.footRotations = local6
		UnityEngine.Transform[] feet = this.feet
		ulong local8 = 0
		ulong local9 = 0

		while (local8 < feet.Length)
		    UnityEngine.Quaternion[] footRotations = this.footRotations

		    UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity
		    local8 = local9
		    local9 += 1
		    local9 += 2
		    local9 += local9
		    footRotations.x = constant19
		    UnityEngine.Transform[] feet2 = this.feet
		    local8 = local9
		endwhile
        
		RootMotion.FinalIK.IK[] legs3 = this.legs
		ulong local15 = 0
		ulong local16 = 0

		if (local16 < legs3.Length)
		    RootMotion.FinalIK.IK local17 = legs3[]

		    RootMotion.FinalIK.IKSolver iKSolver = local17.GetIKSolver()

		    RootMotion.FinalIK.IKSolver/Point[] points = iKSolver.GetPoints()
		    UnityEngine.Transform[] feet3 = this.feet
		    System.Int32 length3 = points.Length
		    System.Int32 local22 = length3 - 1
		    RootMotion.FinalIK.IKSolver/Point point = points[local22]
		    UnityEngine.Transform transform = point.transform

		    if (transform != 0)

		        if (points == 0)
                    goto INSN_1839AFE34
                endif
		    endif
            
		    length3.m_value = transform
		    RootMotion.FinalIK.IK[] legs4 = this.legs
		    RootMotion.FinalIK.IK local26 = legs4[]

		    RootMotion.FinalIK.IKSolver iKSolver2 = local26.GetIKSolver()
		    RootMotion.FinalIK.IKSolver/UpdateDelegate updateDelegate = new RootMotion.FinalIK.IKSolver/UpdateDelegate()

		    updateDelegate..ctor(this, {'OnSolverUpdate' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    System.Delegate delegate = System.Delegate.Combine()

		    if (delegate == 0)
                goto INSN_1839AFBE3
            endif

		    if (delegate == 0)
                goto INSN_1839AFE60
            endif

		    INSN_1839AFBE3:
		    iKSolver2.OnPreUpdate = delegate
		    RootMotion.FinalIK.IK[] legs5 = this.legs
		    RootMotion.FinalIK.IK local34 = legs5[]

		    RootMotion.FinalIK.IKSolver iKSolver3 = local34.GetIKSolver()
		    RootMotion.FinalIK.IKSolver/UpdateDelegate updateDelegate2 = new RootMotion.FinalIK.IKSolver/UpdateDelegate()

		    updateDelegate2..ctor(this, {'OnPostSolverUpdate' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    System.Delegate delegate2 = System.Delegate.Combine()

		    if (delegate2 == 0)
                goto INSN_1839AFC81
            endif

		    if (delegate2 == 0)
                goto INSN_1839AFE44
            endif

		    INSN_1839AFC81:
		    iKSolver3.OnPostUpdate = delegate2
		    RootMotion.FinalIK.IK[] legs6 = this.legs
		    local15 += 1
		    local16 = local15

		    if (legs6 == 0)
		    endwhile
            
		    goto INSN_1839AFCA5
            
		else
		    UnityEngine.Transform pelvis = this.pelvis

		    UnityEngine.Vector3 localPosition = .localPosition
		    RootMotion.FinalIK.Grounding solver = this.solver
		    System.Single single = localPosition.z
		    this.animatedPelvisLocalPosition.z = single

		    UnityEngine.Transform transform2 = base.transform
		    UnityEngine.Transform[] feet4 = this.feet

		    solver.Initiate(transform2, feet4) //(Transform root, Transform[] feet)
		    RootMotion.FinalIK.IK[] legs7 = this.legs
		    ulong local52 = 0
		    ulong local53 = 0

		    if (local53 < legs7.Length)
		        RootMotion.FinalIK.IK iK = legs7[local52]

		        if (iK == 0)
		        else
		            //UNKNOWN CLASS OFFSET READ HERE
		            ulong local56 = 0

		            if (iK != 0)
		                RootMotion.FinalIK.Grounding solver2 = this.solver
		                RootMotion.FinalIK.Grounding/Leg[] legs8 = solver2.<legs>k__BackingField
		                RootMotion.FinalIK.Grounding/Leg leg = legs8[local52]
		                leg.invertFootCenter = True
		                RootMotion.FinalIK.IK[] legs9 = this.legs
		            endif
                    
		            local52 += 1
		            local53 = local52

		            if (legs9 == 0)
		            endwhile
                    
		            goto INSN_1839AFDCF
                    
		        else
		            UnityEngine.Transform characterRoot = this.characterRoot

		            UnityEngine.Rigidbody component = characterRoot.GetComponent<UnityEngine.Rigidbody>()
		            this.characterRootRigidbody = component
		            return
		        endif
                
		        throw new System.NullReferenceException()

		        INSN_1839AFE34:

		        INSN_1839AFE60:



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GrounderIK
	System.Void OnSolverUpdate()

		System.Boolean enabled = base.enabled

		if (enabled != False)
		    ulong local3 = 0
		    ulong local4 = 0

		    if (local3 < this.lastWeight)

		        if ( != local4)
		            RootMotion.FinalIK.IK[] legs = this.legs

		            while (local4 < legs.Length)
		                RootMotion.FinalIK.IK iK = legs[local4]
		                ulong local8 = 0

		                System.Boolean boolean = UnityEngine.Object.op_Inequality(iK, local8) //(Object x, Object y)

		                if (boolean != False)
		                    RootMotion.FinalIK.IK[] legs2 = this.legs
		                    RootMotion.FinalIK.IK iK2 = legs2[local4]

		                    RootMotion.FinalIK.IKSolver iKSolver = iK2.GetIKSolver()
		                    iKSolver.IKPositionWeight = local4
		                endif
                        
		                RootMotion.FinalIK.IK[] legs3 = this.legs
		                local4 += 1
		            endwhile
                    
		            System.Single weight = this.weight
		            this.lastWeight = weight

		            if (this.solved != local4)
                        goto INSN_1839B0979
                    endif
		            RootMotion.FinalIK.Grounder/GrounderDelegate onPreGrounder = this.OnPreGrounder

		            if (onPreGrounder == 0)
                        goto INSN_1839B07A7
                    endif

		            onPreGrounder.Invoke()

		            INSN_1839B07A7:
		            UnityEngine.Transform pelvis = this.pelvis

		            UnityEngine.Vector3 localPosition = .localPosition
		            System.Single single = this.solvedPelvisLocalPosition.z
		            System.Single single2 = localPosition.z

		            System.Boolean boolean2 = UnityEngine.Vector3.op_Inequality()
		            UnityEngine.Transform pelvis2 = this.pelvis

		            if (boolean2 != False)
                        goto INSN_1839B0831
                    endif
		            System.Single single3 = this.animatedPelvisLocalPosition.z

		            pelvis2.set_localPosition()

		            INSN_1839B0831:

		            UnityEngine.Vector3 localPosition2 = .localPosition
		            System.Single single4 = localPosition2.z
		            this.animatedPelvisLocalPosition.z = single4
		            RootMotion.FinalIK.Grounding solver = this.solver

		            solver.Update()
		            RootMotion.FinalIK.IK[] legs4 = this.legs

		            if (local4 < legs4.Length)

		                this.SetLegIK(local4) //(Int32 index)
		                RootMotion.FinalIK.IK[] legs5 = this.legs
		                local4 += 1

		                if (legs5 == 0)
		                endwhile
                        
		                goto INSN_1839B08A7
                        
		            else
		                UnityEngine.Transform pelvis3 = this.pelvis

		                UnityEngine.Vector3 position = .position
		                RootMotion.FinalIK.Grounding solver2 = this.solver
		                RootMotion.FinalIK.Grounding/Pelvis pelvis4 = solver2.<pelvis>k__BackingField
		                System.Single single5 = pelvis4.<IKOffset>k__BackingField.z
		                System.Single single6 = position.z

		                pelvis3.set_position()
		                RootMotion.FinalIK.Grounder/GrounderDelegate onPostGrounder = this.OnPostGrounder
		                this.solved = True
		                this.solvedFeet = local4

		                if (onPostGrounder != 0)

		                    onPostGrounder.Invoke()
		                endif
                        
		            endif
                    
		            return
		        endif
                
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GrounderIK
	System.Void SetLegIK(System.Int32 index)
		UnityEngine.Transform[] feet = this.feet
		UnityEngine.Quaternion[] footRotations = this.footRotations
		UnityEngine.Transform transform = feet[index]

		UnityEngine.Quaternion rotation = .rotation
		 += 
		footRotations.x = constant9
		RootMotion.FinalIK.IK[] legs = this.legs
		RootMotion.FinalIK.IK iK = legs[index]

		if (iK != 0)
		    //UNKNOWN CLASS OFFSET READ HERE

		    if ( == LegIK)
		    else
		        ulong local10 = 0
		    endif
            
		    ulong local11 = 0

		    if (iK == 0)
                goto INSN_1839B0D77
            endif

		    RootMotion.FinalIK.IKSolver iKSolver = iK.GetIKSolver()

		    UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity
		    RootMotion.FinalIK.Grounding solver = this.solver
		    RootMotion.FinalIK.Grounding/Leg[] legs2 = solver.<legs>k__BackingField
		    RootMotion.FinalIK.Grounding/Leg leg = legs2[index]
		    UnityEngine.Quaternion rotationOffset = leg.rotationOffset

		    UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Slerp()
		    UnityEngine.Quaternion[] footRotations2 = this.footRotations

		    UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.op_Multiply()
		    //UNKNOWN CLASS OFFSET READ HERE
		    //UNKNOWN CLASS OFFSET READ HERE

		    if ( != IKSolverLeg)
                goto INSN_1839B0C82
            endif

		    INSN_1839B0C82:
		    ulong local27 = 0
		    //UNKNOWN CLASS OFFSET READ HERE

		    if ( != IKSolverLeg)
                goto INSN_1839B0CAF
            endif

		    INSN_1839B0CAF:
		    ulong local29 = 0
		    iKSolver. = constant38
		    RootMotion.FinalIK.IK[] legs3 = this.legs
		    RootMotion.FinalIK.IK iK2 = legs3[index]

		    RootMotion.FinalIK.IKSolver iKSolver2 = iK2.GetIKSolver()
		    //UNKNOWN CLASS OFFSET READ HERE
		    //UNKNOWN CLASS OFFSET READ HERE

		    if ( != IKSolverLeg)
                goto INSN_1839B0D37
            endif

		    INSN_1839B0D37:
		    ulong local34 = 0
		    //UNKNOWN CLASS OFFSET READ HERE

		    if ( != IKSolverLeg)
                goto INSN_1839B0D64
            endif

		    INSN_1839B0D64:
		    ulong local36 = 0
		endif
        
		RootMotion.FinalIK.IK iK3 = legs[index]

		RootMotion.FinalIK.IKSolver iKSolver3 = iK3.GetIKSolver()
		RootMotion.FinalIK.Grounding solver2 = this.solver
		RootMotion.FinalIK.Grounding/Leg[] legs4 = solver2.<legs>k__BackingField
		RootMotion.FinalIK.Grounding/Leg leg2 = legs4[index]
		System.Single single = leg2.<IKPosition>k__BackingField.z
		iKSolver3.IKPosition.z = single
		RootMotion.FinalIK.IK[] legs5 = this.legs
		RootMotion.FinalIK.IK iK4 = legs5[index]

		RootMotion.FinalIK.IKSolver iKSolver4 = iK4.GetIKSolver()
		System.Single weight = this.weight
		iKSolver4.IKPositionWeight = weight
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GrounderIK
	System.Void OnPostSolverUpdate()
		ulong local1 = 0

		if (local1 < )

		    System.Boolean enabled = base.enabled

		    if (enabled != False)
		        System.Int32 solvedFeet = this.solvedFeet
		        UnityEngine.Transform[] feet = this.feet
		        solvedFeet += 1
		        this.solvedFeet = solvedFeet
		        ulong local6 = 0
		        this.solved = False

		        while (local6 < feet.Length)
		            UnityEngine.Transform transform = feet[local6]

		            UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity
		            RootMotion.FinalIK.Grounding solver = this.solver
		            RootMotion.FinalIK.Grounding/Leg[] legs = solver.<legs>k__BackingField
		            RootMotion.FinalIK.Grounding/Leg leg = legs[local6]
		            UnityEngine.Quaternion rotationOffset = leg.rotationOffset

		            UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Slerp()
		            UnityEngine.Quaternion[] footRotations = this.footRotations
		            System.Int32 2 = 2
		             += 2

		            UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.op_Multiply()

		            transform.set_rotation()
		            UnityEngine.Transform[] feet2 = this.feet
		            local6 += 1
		        endwhile
                
		        UnityEngine.Transform pelvis = this.pelvis

		        UnityEngine.Vector3 localPosition = .localPosition
		        System.Single single = localPosition.z
		        this.solvedPelvisLocalPosition.z = single
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GrounderIK
	System.Void OnDestroy()

		if ( != 0)
		    ulong local1 = 0
		    ulong local2 = 0
		    RootMotion.FinalIK.IK[] legs = this.legs
		    System.Int32 length = legs.Length

		    if (local1 < length)
		        RootMotion.FinalIK.IK iK = legs[local2]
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
                            goto INSN_1839B02BD
                        endif
		            endif
                    
		            iKSolver.OnPreUpdate = local14

		            RootMotion.FinalIK.IKSolver iKSolver2 = iK.GetIKSolver()
		            RootMotion.FinalIK.IKSolver/UpdateDelegate updateDelegate2 = new RootMotion.FinalIK.IKSolver/UpdateDelegate()

		            updateDelegate2..ctor(this, {'OnPostSolverUpdate' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		            System.Delegate delegate2 = System.Delegate.Remove(updateDelegate2, updateDelegate2) //(Delegate source, Delegate value)

		            if (delegate2 == 0)
                        goto INSN_1839B0278
                    endif

		            if (delegate2 == 0)
                        goto INSN_1839B02B1
                    endif

		            INSN_1839B0278:
		            iKSolver2.OnPostUpdate = delegate2
		        endif
                
		        local2 += 1
		    endif
            
		endif
        
		return

		INSN_1839B02B1:

		INSN_1839B02BD:



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GrounderIK
	System.Void .ctor()
		this.rootRotationSpeed = 5
		ulong local1 = 0
		this.maxRootRotationAngle = 45
		UnityEngine.Transform[] local2 = new UnityEngine.Transform[local1]
		this.feet = local2
		ulong local3 = 0
		UnityEngine.Quaternion[] local4 = new UnityEngine.Quaternion[local3]
		this.footRotations = local4

		base..ctor()
		return


