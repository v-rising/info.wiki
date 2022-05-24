Type: GrounderBipedIK


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GrounderBipedIK
	System.Void OpenUserManual()

		UnityEngine.Application.OpenURL("http://www.root-motion.com/finalikdox/html/page9.html") //(String url)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GrounderBipedIK
	System.Void OpenScriptReference()

		UnityEngine.Application.OpenURL("http://www.root-motion.com/finalikdox/html/class_root_motion_1_1_final_i_k_1_1_grounder_biped_i_k.html") //(String url)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GrounderBipedIK
	System.Void ResetPosition()
		RootMotion.FinalIK.Grounding solver = this.solver

		solver.Reset()

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		System.Single single = zero.z
		this.spineOffset.z = single
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GrounderBipedIK
	System.Boolean IsReadyToInitiate()
		RootMotion.FinalIK.BipedIK bipedIK = this.ik
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(bipedIK, local3) //(Object x, Object y)

		if (boolean == False)
		    RootMotion.FinalIK.BipedIK bipedIK2 = this.ik
		    RootMotion.FinalIK.BipedIKSolvers solvers = bipedIK2.solvers
		    RootMotion.FinalIK.IKSolverLimb leftFoot = solvers.leftFoot

		    if ( != 0)
		        RootMotion.FinalIK.IKSolverLimb rightFoot = solvers.rightFoot

		        if ( != 0)
		            return True
		        endif
                
		        ulong local9 = 0
		        return local9
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GrounderBipedIK
	System.Void Update()
		System.Single weight = this.weight
		ulong local3 = 0
		ulong local4 = 0

		System.Single single = UnityEngine.Mathf.Clamp(weight, local3, 1) //(Single value, Single min, Single max)
		this.weight = single

		if (local4 < single)

		    if ( == 0)
		        RootMotion.FinalIK.BipedIK bipedIK = this.ik
		        ulong local8 = 0

		        System.Boolean boolean = UnityEngine.Object.op_Equality(bipedIK, local8) //(Object x, Object y)

		        if (boolean == False)
		            RootMotion.FinalIK.BipedIK bipedIK2 = this.ik
		            RootMotion.FinalIK.BipedIKSolvers solvers = bipedIK2.solvers
		            RootMotion.FinalIK.IKSolverLimb leftFoot = solvers.leftFoot

		            if ( != 0)
		                RootMotion.FinalIK.IKSolverLimb rightFoot = solvers.rightFoot

		                if ( != 0)

		                    this.Initiate()
		                    return
		                endif
                        
		                return
		                throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GrounderBipedIK
	System.Void Initiate()
		UnityEngine.Transform[] local1 = new UnityEngine.Transform[2]
		this.feet = local1
		UnityEngine.Quaternion[] local2 = new UnityEngine.Quaternion[2]
		this.footRotations = local2
		RootMotion.FinalIK.BipedIK bipedIK = this.ik
		UnityEngine.Transform[] feet = this.feet
		RootMotion.BipedReferences references = bipedIK.references
		UnityEngine.Transform leftFoot = references.leftFoot

		if (leftFoot != 0)

		    if (local2 == 0)
                goto INSN_1850D1799
            endif
		endif
        
		feet[0] = leftFoot
		RootMotion.FinalIK.BipedIK bipedIK2 = this.ik
		UnityEngine.Transform[] feet2 = this.feet
		RootMotion.BipedReferences references2 = bipedIK2.references
		UnityEngine.Transform rightFoot = references2.rightFoot

		if (rightFoot == 0)
            goto INSN_1850D1591
        endif

		if (local2 == 0)
            goto INSN_1850D17B9
        endif

		INSN_1850D1591:
		feet2[1] = rightFoot
		UnityEngine.Quaternion[] footRotations = this.footRotations

		UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity
		footRotations[0] = constant33
		UnityEngine.Quaternion[] footRotations2 = this.footRotations

		UnityEngine.Quaternion identity2 = UnityEngine.Quaternion.identity
		footRotations2[2] = constant37
		RootMotion.FinalIK.BipedIK bipedIK3 = this.ik
		RootMotion.FinalIK.BipedIKSolvers solvers = bipedIK3.solvers
		RootMotion.FinalIK.IKSolverFABRIK spine = solvers.spine
		RootMotion.FinalIK.IKSolver/UpdateDelegate onPreUpdate = spine.OnPreUpdate
		RootMotion.FinalIK.IKSolver/UpdateDelegate updateDelegate = new RootMotion.FinalIK.IKSolver/UpdateDelegate()

		updateDelegate..ctor(this, {'OnSolverUpdate' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		System.Delegate delegate = System.Delegate.Combine(onPreUpdate, updateDelegate) //(Delegate a, Delegate b)

		if (delegate == 0)
            goto INSN_1850D167F
        endif

		if (delegate == 0)
            goto INSN_1850D1802
        endif

		INSN_1850D167F:
		spine.OnPreUpdate = delegate
		RootMotion.FinalIK.BipedIK bipedIK4 = this.ik
		RootMotion.FinalIK.BipedIKSolvers solvers2 = bipedIK4.solvers
		RootMotion.FinalIK.IKSolverLimb rightFoot2 = solvers2.rightFoot
		RootMotion.FinalIK.IKSolver/UpdateDelegate onPostUpdate = rightFoot2.OnPostUpdate
		RootMotion.FinalIK.IKSolver/UpdateDelegate updateDelegate2 = new RootMotion.FinalIK.IKSolver/UpdateDelegate()

		updateDelegate2..ctor(this, {'OnPostSolverUpdate' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		System.Delegate delegate2 = System.Delegate.Combine(onPostUpdate, updateDelegate2) //(Delegate a, Delegate b)

		if (delegate2 == 0)
            goto INSN_1850D1707
        endif

		if (delegate2 == 0)
            goto INSN_1850D17F9
        endif

		INSN_1850D1707:
		rightFoot2.OnPostUpdate = delegate2
		RootMotion.FinalIK.BipedIK bipedIK5 = this.ik
		RootMotion.BipedReferences references3 = bipedIK5.references
		UnityEngine.Transform pelvis = references3.pelvis

		UnityEngine.Vector3 localPosition = .localPosition
		RootMotion.FinalIK.BipedIK bipedIK6 = this.ik
		System.Single single = localPosition.z
		this.animatedPelvisLocalPosition.z = single
		RootMotion.BipedReferences references4 = bipedIK6.references
		RootMotion.FinalIK.Grounding solver = this.solver
		UnityEngine.Transform[] feet3 = this.feet
		UnityEngine.Transform root = references4.root

		solver.Initiate(root, feet3) //(Transform root, Transform[] feet)
		return
		throw new System.NullReferenceException()

		INSN_1850D1799:

		INSN_1850D17B9:

		INSN_1850D17F9:



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GrounderBipedIK
	System.Void OnDisable()

		if ( != 0)
		    RootMotion.FinalIK.BipedIK bipedIK = this.ik
		    RootMotion.FinalIK.BipedIKSolvers solvers = bipedIK.solvers
		    RootMotion.FinalIK.IKSolverLimb leftFoot = solvers.leftFoot
		    ulong local4 = 0
		    leftFoot.IKPositionWeight = local4
		    RootMotion.FinalIK.BipedIK bipedIK2 = this.ik
		    RootMotion.FinalIK.BipedIKSolvers solvers2 = bipedIK2.solvers
		    RootMotion.FinalIK.IKSolverLimb rightFoot = solvers2.rightFoot
		    rightFoot.IKPositionWeight = local4
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GrounderBipedIK
	System.Void OnSolverUpdate()

		System.Boolean enabled = base.enabled

		if (enabled != False)
		    System.Single weight = this.weight
		    ulong local4 = 0

		    if (local4 < this.lastWeight)

		        if ( != 0)
		            RootMotion.FinalIK.BipedIK bipedIK = this.ik
		            RootMotion.FinalIK.BipedIKSolvers solvers = bipedIK.solvers
		            RootMotion.FinalIK.IKSolverLimb leftFoot = solvers.leftFoot
		            ulong local8 = 0
		            leftFoot.IKPositionWeight = local8
		            RootMotion.FinalIK.BipedIK bipedIK2 = this.ik
		            RootMotion.FinalIK.BipedIKSolvers solvers2 = bipedIK2.solvers
		            RootMotion.FinalIK.IKSolverLimb rightFoot = solvers2.rightFoot
		            rightFoot.IKPositionWeight = local8
		        endif
                
		        RootMotion.FinalIK.Grounder/GrounderDelegate onPreGrounder = this.OnPreGrounder
		        this.lastWeight = weight

		        if (onPreGrounder == 0)
                    goto INSN_1850D1DF2
                endif

		        onPreGrounder.Invoke()

		        INSN_1850D1DF2:
		        RootMotion.FinalIK.BipedIK bipedIK3 = this.ik
		        RootMotion.BipedReferences references = bipedIK3.references
		        UnityEngine.Transform pelvis = references.pelvis

		        UnityEngine.Vector3 localPosition = references.localPosition
		        System.Single single = this.solvedPelvisLocalPosition.z

		        System.Boolean boolean = UnityEngine.Vector3.op_Inequality()
		        RootMotion.FinalIK.BipedIK bipedIK4 = this.ik

		        if (boolean != False)
                    goto INSN_1850D1E9D
                endif
		        RootMotion.BipedReferences references2 = bipedIK4.references
		        UnityEngine.Transform pelvis2 = references2.pelvis
		        System.Single single2 = this.animatedPelvisLocalPosition.z

		        pelvis2.set_localPosition()

		        INSN_1850D1E9D:
		          = pelvis2.
		          = single2.

		        UnityEngine.Vector3 localPosition2 = pelvis2.localPosition
		        System.Single single3 = localPosition2.z
		        this.animatedPelvisLocalPosition.z = single3
		        RootMotion.FinalIK.Grounding solver = this.solver

		        solver.Update()
		        RootMotion.FinalIK.BipedIK bipedIK5 = this.ik
		        RootMotion.BipedReferences references3 = bipedIK5.references
		        UnityEngine.Transform pelvis3 = references3.pelvis

		        UnityEngine.Vector3 position = solver.position
		        RootMotion.FinalIK.Grounding solver2 = this.solver
		        RootMotion.FinalIK.Grounding/Pelvis pelvis4 = solver2.<pelvis>k__BackingField

		        pelvis3.set_position()
		        RootMotion.FinalIK.BipedIK bipedIK6 = this.ik
		        RootMotion.FinalIK.BipedIKSolvers solvers3 = bipedIK6.solvers
		        RootMotion.FinalIK.IKSolverLimb leftFoot2 = solvers3.leftFoot
		        ulong local49 = 0

		        this.SetLegIK(leftFoot2, local49) //(IKSolverLimb limb, Int32 index)
		        RootMotion.FinalIK.BipedIK bipedIK7 = this.ik
		        RootMotion.FinalIK.BipedIKSolvers solvers4 = bipedIK7.solvers
		        RootMotion.FinalIK.IKSolverLimb rightFoot2 = solvers4.rightFoot
		        System.Int32 1 = 1

		        this.SetLegIK(rightFoot2, 1) //(IKSolverLimb limb, Int32 index)

		        if (solvers4 == 0)
                    goto INSN_1850D2368
                endif
		        RootMotion.FinalIK.BipedIK bipedIK8 = this.ik
		        RootMotion.BipedReferences references4 = bipedIK8.references
		        UnityEngine.Transform[] spine = references4.spine

		        if (spine.Length == 0)
                    goto INSN_1850D2368
                endif
		        System.Single spineSpeed = this.spineSpeed
		        weight = spineSpeed
		        ulong local60 = 0

		        System.Single single4 = UnityEngine.Mathf.Clamp(spineSpeed, local60, weight) //(Single value, Single min, Single max)
		        this.spineSpeed = single4

		        UnityEngine.Vector3 spineOffsetTarget = base.GetSpineOffsetTarget()
		        System.Single single5 = this.spineOffset.z
		        ulong local68 = 0

		        System.Single deltaTime = UnityEngine.Time.deltaTime
		        System.Single local70 = deltaTime * this.spineSpeed

		        System.Single single6 = UnityEngine.Mathf.Clamp01(local70) //(Single value)
		        this.spineOffset.z = single5
		        RootMotion.FinalIK.BipedIK bipedIK9 = this.ik
		        RootMotion.BipedReferences references5 = bipedIK9.references
		        UnityEngine.Transform leftUpperArm = references5.leftUpperArm

		        UnityEngine.Quaternion rotation = local68.rotation
		        RootMotion.FinalIK.BipedIK bipedIK10 = this.ik
		        RootMotion.BipedReferences references6 = bipedIK10.references
		        UnityEngine.Transform rightUpperArm = references6.rightUpperArm

		        UnityEngine.Quaternion rotation2 = local68.rotation
		        RootMotion.FinalIK.Grounding solver3 = this.solver

		        System.Boolean useRootRotation = solver3.useRootRotation

		        if (useRootRotation == False)
                    goto INSN_1850D21E1
                endif
		        UnityEngine.Transform root = solver3.<root>k__BackingField

		        UnityEngine.Vector3 up = solver3.up

		        INSN_1850D21E1:

		        UnityEngine.Vector3 up2 = UnityEngine.Vector3.up
		        System.Single single7 = up2.z

		        UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.FromToRotation()
		        RootMotion.FinalIK.BipedIK bipedIK11 = this.ik
		        RootMotion.BipedReferences references7 = bipedIK11.references
		        UnityEngine.Transform[] spine2 = references7.spine
		        UnityEngine.Transform local98 = spine2[0]

		        UnityEngine.Quaternion rotation3 = spine2.rotation

		        UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.op_Multiply()

		        local98.set_rotation()
		        RootMotion.FinalIK.BipedIK bipedIK12 = this.ik
		        RootMotion.BipedReferences references8 = bipedIK12.references
		        UnityEngine.Transform leftUpperArm2 = references8.leftUpperArm

		        leftUpperArm2.set_rotation()
		        RootMotion.FinalIK.BipedIK bipedIK13 = this.ik
		        RootMotion.BipedReferences references9 = bipedIK13.references
		        UnityEngine.Transform rightUpperArm2 = references9.rightUpperArm

		        rightUpperArm2.set_rotation()

		        INSN_1850D2368:
		        RootMotion.FinalIK.Grounder/GrounderDelegate onPostGrounder = this.OnPostGrounder

		        if (onPostGrounder == 0)
                    goto INSN_1850D2378
                endif

		        onPostGrounder.Invoke()
		    endif
            
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GrounderBipedIK
	System.Void SetLegIK(RootMotion.FinalIK.IKSolverLimb limb, System.Int32 index)
		UnityEngine.Transform[] feet = this.feet
		UnityEngine.Quaternion[] footRotations = this.footRotations
		UnityEngine.Transform transform = feet[index]

		UnityEngine.Quaternion rotation = .rotation
		rotation += rotation
		footRotations.x = constant5
		RootMotion.FinalIK.Grounding solver = this.solver
		RootMotion.FinalIK.Grounding/Leg[] legs = solver.<legs>k__BackingField
		RootMotion.FinalIK.Grounding/Leg leg = legs[index]
		System.Single single = leg.<IKPosition>k__BackingField.z
		limb.IKPosition.z = single
		System.Single weight = this.weight
		limb.IKPositionWeight = weight
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GrounderBipedIK
	System.Void OnPostSolverUpdate()
		ulong local1 = 0

		if (local1 < )

		    System.Boolean enabled = base.enabled

		    if (enabled != False)
		        UnityEngine.Transform[] feet = this.feet
		        ulong local5 = 0

		        while (local5 < feet.Length)
		            UnityEngine.Transform transform = feet[local5]

		            UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity
		            RootMotion.FinalIK.Grounding solver = this.solver
		            RootMotion.FinalIK.Grounding/Leg[] legs = solver.<legs>k__BackingField
		            RootMotion.FinalIK.Grounding/Leg leg = legs[local5]
		            UnityEngine.Quaternion rotationOffset = leg.rotationOffset

		            UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Slerp()
		            UnityEngine.Quaternion[] footRotations = this.footRotations
		            System.Int32 2 = 2
		             += 2

		            UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.op_Multiply()

		            transform.set_rotation()
		            UnityEngine.Transform[] feet2 = this.feet
		            local5 += 1
		        endwhile
                
		        RootMotion.FinalIK.BipedIK bipedIK = this.ik
		        RootMotion.BipedReferences references = bipedIK.references
		        UnityEngine.Transform pelvis = references.pelvis

		        UnityEngine.Vector3 localPosition = .localPosition
		        System.Single single = localPosition.z
		        this.solvedPelvisLocalPosition.z = single
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GrounderBipedIK
	System.Void OnDestroy()

		if ( != 0)
		    RootMotion.FinalIK.BipedIK bipedIK = this.ik
		    ulong local3 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Inequality(bipedIK, local3) //(Object x, Object y)

		    if (boolean != False)
		        RootMotion.FinalIK.BipedIK bipedIK2 = this.ik
		        RootMotion.FinalIK.BipedIKSolvers solvers = bipedIK2.solvers
		        RootMotion.FinalIK.IKSolverFABRIK spine = solvers.spine
		        RootMotion.FinalIK.IKSolver/UpdateDelegate updateDelegate = new RootMotion.FinalIK.IKSolver/UpdateDelegate()

		        updateDelegate..ctor(this, {'OnSolverUpdate' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		        System.Delegate delegate = System.Delegate.Remove(updateDelegate, updateDelegate) //(Delegate source, Delegate value)
		        ulong local12 = 0

		        if (delegate != 0)

		            if (delegate == 0)
                        goto INSN_1850D1AA3
                    endif
		        endif
                
		        spine.OnPreUpdate = local12
		        RootMotion.FinalIK.BipedIK bipedIK3 = this.ik
		        RootMotion.FinalIK.BipedIKSolvers solvers2 = bipedIK3.solvers
		        RootMotion.FinalIK.IKSolverLimb rightFoot = solvers2.rightFoot
		        RootMotion.FinalIK.IKSolver/UpdateDelegate onPostUpdate = rightFoot.OnPostUpdate
		        RootMotion.FinalIK.IKSolver/UpdateDelegate updateDelegate2 = new RootMotion.FinalIK.IKSolver/UpdateDelegate()

		        updateDelegate2..ctor(this, {'OnPostSolverUpdate' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		        System.Delegate delegate2 = System.Delegate.Remove(onPostUpdate, updateDelegate2) //(Delegate source, Delegate value)

		        if (delegate2 == 0)
                    goto INSN_1850D1A6A
                endif

		        if (delegate2 == 0)
                    goto INSN_1850D1A9A
                endif

		        INSN_1850D1A6A:
		        rightFoot.OnPostUpdate = delegate2
		    endif
            
		endif
        
		return
		throw new System.NullReferenceException()

		INSN_1850D1AA3:



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GrounderBipedIK
	System.Void .ctor()
		this.spineBend = 7
		this.spineSpeed = 3
		UnityEngine.Transform[] local1 = new UnityEngine.Transform[2]
		this.feet = local1
		UnityEngine.Quaternion[] local2 = new UnityEngine.Quaternion[2]
		this.footRotations = local2

		base..ctor()
		return


