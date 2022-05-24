Type: GrounderFBBIK


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GrounderFBBIK
	System.Void OpenTutorial()

		UnityEngine.Application.OpenURL("https://www.youtube.com/watch?v=9MiZiaJorws&index=6&list=PLVxSIA1OaTOu8Nos3CalXbJ2DrKnntMv6") //(String url)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GrounderFBBIK
	System.Void OpenUserManual()

		UnityEngine.Application.OpenURL("http://www.root-motion.com/finalikdox/html/page9.html") //(String url)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GrounderFBBIK
	System.Void OpenScriptReference()

		UnityEngine.Application.OpenURL("http://www.root-motion.com/finalikdox/html/class_root_motion_1_1_final_i_k_1_1_grounder_f_b_b_i_k.html") //(String url)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GrounderFBBIK
	System.Void ResetPosition()
		RootMotion.FinalIK.Grounding solver = this.solver

		solver.Reset()

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		System.Single single = zero.z
		this.spineOffset.z = single
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GrounderFBBIK
	System.Boolean IsReadyToInitiate()
		RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK = this.ik
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(fullBodyBipedIK, local3) //(Object x, Object y)

		if (boolean == False)
		    RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK2 = this.ik
		    RootMotion.FinalIK.IKSolverFullBodyBiped solver = fullBodyBipedIK2.solver

		    if ( != 0)
		        return True
		    endif
            
		    ulong local7 = 0
		    return local7
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GrounderFBBIK
	System.Void Update()
		System.Single weight = this.weight
		ulong local3 = 0
		ulong local4 = 0
		this.firstSolve = True

		System.Single single = UnityEngine.Mathf.Clamp(weight, local3, 1) //(Single value, Single min, Single max)
		this.weight = single

		if (local4 < single)

		    if ( == 0)
		        RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK = this.ik
		        ulong local8 = 0

		        System.Boolean boolean = UnityEngine.Object.op_Equality(fullBodyBipedIK, local8) //(Object x, Object y)

		        if (boolean == False)
		            RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK2 = this.ik
		            RootMotion.FinalIK.IKSolverFullBodyBiped solver = fullBodyBipedIK2.solver

		            if ( != 0)

		                this.Initiate()
		                return
		            endif
                    
		            return
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GrounderFBBIK
	System.Void FixedUpdate()
		this.firstSolve = True
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GrounderFBBIK
	System.Void LateUpdate()
		this.firstSolve = True
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GrounderFBBIK
	System.Void Initiate()
		RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK = this.ik
		RootMotion.FinalIK.IKSolverFullBodyBiped solver = fullBodyBipedIK.solver

		RootMotion.FinalIK.IKMappingLimb leftLegMapping = solver.leftLegMapping
		leftLegMapping.maintainRotationWeight = 1
		RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK2 = this.ik
		RootMotion.FinalIK.IKSolverFullBodyBiped solver2 = fullBodyBipedIK2.solver

		RootMotion.FinalIK.IKMappingLimb rightLegMapping = solver2.rightLegMapping
		rightLegMapping.maintainRotationWeight = 1
		UnityEngine.Transform[] local9 = new UnityEngine.Transform[2]
		this.feet = local9
		RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK3 = this.ik
		UnityEngine.Transform[] feet = this.feet
		RootMotion.FinalIK.IKSolverFullBodyBiped solver3 = fullBodyBipedIK3.solver

		RootMotion.FinalIK.IKEffector leftFootEffector = solver3.leftFootEffector
		UnityEngine.Transform bone = leftFootEffector.bone

		if (bone != 0)

		    if (leftFootEffector == 0)
                goto INSN_1839AEC62
            endif
		endif
        
		feet[0] = bone
		RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK4 = this.ik
		UnityEngine.Transform[] feet2 = this.feet
		RootMotion.FinalIK.IKSolverFullBodyBiped solver4 = fullBodyBipedIK4.solver

		RootMotion.FinalIK.IKEffector rightFootEffector = solver4.rightFootEffector
		UnityEngine.Transform bone2 = rightFootEffector.bone

		if (bone2 == 0)
            goto INSN_1839AEB7D
        endif

		if (rightFootEffector == 0)
            goto INSN_1839AEC82
        endif

		INSN_1839AEB7D:
		feet2[1] = bone2
		RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK5 = this.ik
		RootMotion.FinalIK.IKSolverFullBodyBiped solver5 = fullBodyBipedIK5.solver
		RootMotion.FinalIK.IKSolver/UpdateDelegate onPreUpdate = solver5.OnPreUpdate
		RootMotion.FinalIK.IKSolver/UpdateDelegate updateDelegate = new RootMotion.FinalIK.IKSolver/UpdateDelegate()

		updateDelegate..ctor(this, {'OnSolverUpdate' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		System.Delegate delegate = System.Delegate.Combine(onPreUpdate, updateDelegate) //(Delegate a, Delegate b)

		if (delegate == 0)
            goto INSN_1839AEC08
        endif

		if (delegate == 0)
            goto INSN_1839AECA2
        endif

		INSN_1839AEC08:
		solver5.OnPreUpdate = delegate
		RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK6 = this.ik
		RootMotion.BipedReferences references = fullBodyBipedIK6.references
		RootMotion.FinalIK.Grounding solver6 = this.solver
		UnityEngine.Transform[] feet3 = this.feet
		UnityEngine.Transform root = references.root

		solver6.Initiate(root, feet3) //(Transform root, Transform[] feet)
		this.<initiated>k__BackingField = True
		return
		throw new System.NullReferenceException()

		INSN_1839AEC62:

		INSN_1839AEC82:

		INSN_1839AECA2:



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GrounderFBBIK
	System.Void OnSolverUpdate()

		if (this.firstSolve != False)
		    this.firstSolve = False

		    System.Boolean enabled = base.enabled

		    if (enabled != False)
		        ulong local3 = 0

		        if (local3 < )
		            RootMotion.FinalIK.Grounder/GrounderDelegate onPreGrounder = this.OnPreGrounder

		            if (onPreGrounder != 0)

		                onPreGrounder.Invoke()
		            endif
                    
		            RootMotion.FinalIK.Grounding solver = this.solver

		            solver.Update()
		            RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK = this.ik
		            RootMotion.BipedReferences references = fullBodyBipedIK.references
		            UnityEngine.Transform pelvis = references.pelvis

		            UnityEngine.Vector3 position = solver.position
		            RootMotion.FinalIK.Grounding solver2 = this.solver
		            RootMotion.FinalIK.Grounding/Pelvis pelvis2 = solver2.<pelvis>k__BackingField

		            pelvis.set_position()
		            RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK2 = this.ik
		            RootMotion.FinalIK.IKSolverFullBodyBiped solver3 = fullBodyBipedIK2.solver

		            RootMotion.FinalIK.IKEffector leftFootEffector = solver3.leftFootEffector
		            RootMotion.FinalIK.Grounding solver4 = this.solver
		            RootMotion.FinalIK.Grounding/Leg[] legs = solver4.<legs>k__BackingField
		            RootMotion.FinalIK.Grounding/Leg local25 = legs[0]

		            this.SetLegIK(leftFootEffector, local25) //(IKEffector effector, Leg leg)
		            RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK3 = this.ik
		            RootMotion.FinalIK.IKSolverFullBodyBiped solver5 = fullBodyBipedIK3.solver

		            RootMotion.FinalIK.IKEffector rightFootEffector = solver5.rightFootEffector
		            RootMotion.FinalIK.Grounding solver6 = this.solver
		            RootMotion.FinalIK.Grounding/Leg[] legs2 = solver6.<legs>k__BackingField
		            RootMotion.FinalIK.Grounding/Leg local33 = legs2[1]

		            this.SetLegIK(rightFootEffector, local33) //(IKEffector effector, Leg leg)

		            if (legs2.Length == 1)
                        goto INSN_1839AF483
                    endif
		            System.Single spineSpeed = this.spineSpeed
		            ulong local38 = 0

		            System.Single single = UnityEngine.Mathf.Clamp(spineSpeed, local38, spineSpeed) //(Single value, Single min, Single max)
		            this.spineSpeed = single

		            UnityEngine.Vector3 spineOffsetTarget = base.GetSpineOffsetTarget()
		            System.Single single2 = this.spineOffset.z
		            ulong local46 = 0

		            System.Single deltaTime = UnityEngine.Time.deltaTime
		            System.Single local48 = deltaTime * this.spineSpeed

		            System.Single single3 = UnityEngine.Mathf.Clamp01(local48) //(Single value)
		            this.spineOffset.z = single2
		            RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK4 = this.ik
		            RootMotion.BipedReferences references2 = fullBodyBipedIK4.references
		            UnityEngine.Transform root = references2.root

		            UnityEngine.Vector3 up = local46.up

		            System.Single magnitude = .magnitude
		            RootMotion.FinalIK.GrounderFBBIK/SpineEffector[] spine = this.spine
		            ulong local60 = 0

		            while (local60 < spine.Length)
		                RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK5 = this.ik
		                RootMotion.FinalIK.GrounderFBBIK/SpineEffector spineEffector = spine[local60]
		                RootMotion.FinalIK.IKSolverFullBodyBiped solver7 = fullBodyBipedIK5.solver
		                RootMotion.FinalIK.FullBodyBipedEffector effectorType = spineEffector.effectorType

		                RootMotion.FinalIK.IKEffector effector = solver7.GetEffector(effectorType) //(FullBodyBipedEffector effector)
		                RootMotion.FinalIK.GrounderFBBIK/SpineEffector[] spine2 = this.spine
		                RootMotion.FinalIK.GrounderFBBIK/SpineEffector spineEffector2 = spine2[local60]
		                System.Single single4 = effector.positionOffset.z
		                magnitude = local69
		                local60 += 1
		                effector.positionOffset.z = single4
		                RootMotion.FinalIK.GrounderFBBIK/SpineEffector[] spine3 = this.spine
		            endwhile
                    
		            RootMotion.FinalIK.Grounder/GrounderDelegate onPostGrounder = this.OnPostGrounder

		            if (onPostGrounder == 0)
                        goto INSN_1839AF493
                    endif

		            onPostGrounder.Invoke()

		            INSN_1839AF493:
		        endif
                
		    endif
            
		    return
		    throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GrounderFBBIK
	System.Void SetLegIK(RootMotion.FinalIK.IKEffector effector, RootMotion.FinalIK.Grounding/Leg leg)
		UnityEngine.Transform bone = effector.bone

		UnityEngine.Vector3 position = this.position
		System.Single single = position.z
		effector.positionOffset.z = single
		UnityEngine.Transform bone2 = effector.bone

		UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Slerp()
		UnityEngine.Transform bone3 = effector.bone

		UnityEngine.Quaternion rotation = this.rotation

		UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.op_Multiply()

		bone2.set_rotation()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GrounderFBBIK
	System.Void OnDrawGizmosSelected()
		RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK = this.ik
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(fullBodyBipedIK, local3) //(Object x, Object y)

		if (boolean != False)

		    RootMotion.FinalIK.FullBodyBipedIK component = base.GetComponent<RootMotion.FinalIK.FullBodyBipedIK>()
		    this.ik = component
		endif
        
		RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK2 = this.ik
		ulong local8 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Equality(fullBodyBipedIK2, local8) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_1839AEF76
        endif

		RootMotion.FinalIK.FullBodyBipedIK componentInParent = base.GetComponentInParent<RootMotion.FinalIK.FullBodyBipedIK>()
		this.ik = componentInParent

		INSN_1839AEF76:
		RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK3 = this.ik
		ulong local13 = 0

		System.Boolean boolean3 = UnityEngine.Object.op_Equality(fullBodyBipedIK3, local13) //(Object x, Object y)

		if (boolean3 == False)
            goto INSN_1839AEFC8
        endif

		RootMotion.FinalIK.FullBodyBipedIK componentInChildren = base.GetComponentInChildren<RootMotion.FinalIK.FullBodyBipedIK>()
		this.ik = componentInChildren

		INSN_1839AEFC8:
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GrounderFBBIK
	System.Void OnDestroy()

		if ( != 0)
		    RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK = this.ik
		    ulong local3 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Inequality(fullBodyBipedIK, local3) //(Object x, Object y)

		    if (boolean != False)
		        RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK2 = this.ik
		        RootMotion.FinalIK.IKSolverFullBodyBiped solver = fullBodyBipedIK2.solver
		        RootMotion.FinalIK.IKSolver/UpdateDelegate onPreUpdate = solver.OnPreUpdate
		        RootMotion.FinalIK.IKSolver/UpdateDelegate updateDelegate = new RootMotion.FinalIK.IKSolver/UpdateDelegate()

		        updateDelegate..ctor(this, {'OnSolverUpdate' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		        System.Delegate delegate = System.Delegate.Remove(onPreUpdate, updateDelegate) //(Delegate source, Delegate value)
		        ulong local12 = 0

		        if (delegate != 0)

		            if (delegate == 0)
                        goto INSN_1839AEE6B
                    endif
		        endif
                
		        solver.OnPreUpdate = local12
		    endif
            
		endif
        
		return
		throw new System.NullReferenceException()

		INSN_1839AEE6B:



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GrounderFBBIK
	System.Void .ctor()
		this.spineBend = 2
		ulong local1 = 0
		this.spineSpeed = 3
		RootMotion.FinalIK.GrounderFBBIK/SpineEffector[] local2 = new RootMotion.FinalIK.GrounderFBBIK/SpineEffector[local1]
		this.spine = local2
		UnityEngine.Transform[] local3 = new UnityEngine.Transform[2]
		this.feet = local3

		base..ctor()
		return


