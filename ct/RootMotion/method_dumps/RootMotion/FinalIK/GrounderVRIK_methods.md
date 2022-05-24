Type: GrounderVRIK


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GrounderVRIK
	System.Void OpenTutorial()

		UnityEngine.Application.OpenURL("https://www.youtube.com/watch?v=9MiZiaJorws&index=6&list=PLVxSIA1OaTOu8Nos3CalXbJ2DrKnntMv6") //(String url)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GrounderVRIK
	System.Void OpenUserManual()

		UnityEngine.Application.OpenURL("http://www.root-motion.com/finalikdox/html/page9.html") //(String url)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GrounderVRIK
	System.Void OpenScriptReference()

		UnityEngine.Application.OpenURL("http://www.root-motion.com/finalikdox/html/class_root_motion_1_1_final_i_k_1_1_grounder_v_r_i_k.html") //(String url)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GrounderVRIK
	System.Void ResetPosition()
		RootMotion.FinalIK.Grounding solver = this.solver

		solver.Reset()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GrounderVRIK
	System.Boolean IsReadyToInitiate()
		RootMotion.FinalIK.VRIK vRIK = this.ik
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(vRIK, local3) //(Object x, Object y)

		if (boolean == False)
		    RootMotion.FinalIK.VRIK vRIK2 = this.ik
		    RootMotion.FinalIK.IKSolverVR solver = vRIK2.solver

		    if ( != 0)
		        return True
		    endif
            
		    ulong local7 = 0
		    return local7
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GrounderVRIK
	System.Void Update()
		System.Single weight = this.weight
		ulong local3 = 0
		ulong local4 = 0

		System.Single single = UnityEngine.Mathf.Clamp(weight, local3, 1) //(Single value, Single min, Single max)
		this.weight = single

		if (local4 < single)

		    if ( == 0)
		        RootMotion.FinalIK.VRIK vRIK = this.ik
		        ulong local8 = 0

		        System.Boolean boolean = UnityEngine.Object.op_Equality(vRIK, local8) //(Object x, Object y)

		        if (boolean == False)
		            RootMotion.FinalIK.VRIK vRIK2 = this.ik
		            RootMotion.FinalIK.IKSolverVR solver = vRIK2.solver

		            if ( != 0)

		                this.Initiate()
		                return
		            endif
                    
		            return
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GrounderVRIK
	System.Void Initiate()
		UnityEngine.Transform[] local1 = new UnityEngine.Transform[2]
		this.feet = local1
		RootMotion.FinalIK.VRIK vRIK = this.ik
		UnityEngine.Transform[] feet = this.feet
		RootMotion.FinalIK.VRIK/References references = vRIK.references
		UnityEngine.Transform leftFoot = references.leftFoot

		if (leftFoot != 0)

		    if (local1 == 0)
                goto INSN_1850D7C7D
            endif
		endif
        
		feet[0] = leftFoot
		RootMotion.FinalIK.VRIK vRIK2 = this.ik
		UnityEngine.Transform[] feet2 = this.feet
		RootMotion.FinalIK.VRIK/References references2 = vRIK2.references
		UnityEngine.Transform rightFoot = references2.rightFoot

		if (rightFoot == 0)
            goto INSN_1850D7B1A
        endif

		if (local1 == 0)
            goto INSN_1850D7C9D
        endif

		INSN_1850D7B1A:
		feet2[1] = rightFoot
		RootMotion.FinalIK.VRIK vRIK3 = this.ik
		RootMotion.FinalIK.IKSolverVR solver = vRIK3.solver
		RootMotion.FinalIK.IKSolver/UpdateDelegate onPreUpdate = solver.OnPreUpdate
		RootMotion.FinalIK.IKSolver/UpdateDelegate updateDelegate = new RootMotion.FinalIK.IKSolver/UpdateDelegate()

		updateDelegate..ctor(this, {'OnSolverUpdate' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		System.Delegate delegate = System.Delegate.Combine(onPreUpdate, updateDelegate) //(Delegate a, Delegate b)

		if (delegate == 0)
            goto INSN_1850D7BA7
        endif

		if (delegate == 0)
            goto INSN_1850D7CC6
        endif

		INSN_1850D7BA7:
		solver.OnPreUpdate = delegate
		RootMotion.FinalIK.VRIK vRIK4 = this.ik
		RootMotion.FinalIK.IKSolverVR solver2 = vRIK4.solver
		RootMotion.FinalIK.IKSolver/UpdateDelegate onPostUpdate = solver2.OnPostUpdate
		RootMotion.FinalIK.IKSolver/UpdateDelegate updateDelegate2 = new RootMotion.FinalIK.IKSolver/UpdateDelegate()

		updateDelegate2..ctor(this, {'OnPostSolverUpdate' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		System.Delegate delegate2 = System.Delegate.Combine(onPostUpdate, updateDelegate2) //(Delegate a, Delegate b)

		if (delegate2 == 0)
            goto INSN_1850D7C22
        endif

		if (delegate2 == 0)
            goto INSN_1850D7CBD
        endif

		INSN_1850D7C22:
		solver2.OnPostUpdate = delegate2
		RootMotion.FinalIK.VRIK vRIK5 = this.ik
		RootMotion.FinalIK.VRIK/References references3 = vRIK5.references
		RootMotion.FinalIK.Grounding solver3 = this.solver
		UnityEngine.Transform[] feet3 = this.feet
		UnityEngine.Transform root = references3.root

		solver3.Initiate(root, feet3) //(Transform root, Transform[] feet)
		return
		throw new System.NullReferenceException()

		INSN_1850D7C7D:

		INSN_1850D7C9D:

		INSN_1850D7CC6:



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GrounderVRIK
	System.Void OnSolverUpdate()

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
		        RootMotion.FinalIK.VRIK vRIK = this.ik
		        RootMotion.FinalIK.VRIK/References references = vRIK.references
		        UnityEngine.Transform pelvis = references.pelvis

		        UnityEngine.Vector3 position = solver.position
		        RootMotion.FinalIK.Grounding solver2 = this.solver
		        RootMotion.FinalIK.Grounding/Pelvis pelvis2 = solver2.<pelvis>k__BackingField

		        pelvis.set_position()
		        RootMotion.FinalIK.VRIK vRIK2 = this.ik
		        RootMotion.FinalIK.Grounding solver3 = this.solver
		        RootMotion.FinalIK.IKSolverVR solver4 = vRIK2.solver
		        RootMotion.FinalIK.Grounding/Leg[] legs = solver3.<legs>k__BackingField
		        RootMotion.FinalIK.Grounding/Leg local23 = legs[0]
		        RootMotion.FinalIK.VRIK/References references2 = vRIK2.references
		        UnityEngine.Transform leftFoot = references2.leftFoot
		        ulong local27 = 0

		        UnityEngine.Vector3 position2 = local23.position
		        System.Int32 5 = 5

		        solver4.AddPositionOffset(5, local27) //(PositionOffset positionOffset, Vector3 value)
		        RootMotion.FinalIK.VRIK vRIK3 = this.ik
		        RootMotion.FinalIK.Grounding solver5 = this.solver
		        RootMotion.FinalIK.IKSolverVR solver6 = vRIK3.solver
		        RootMotion.FinalIK.Grounding/Leg[] legs2 = solver5.<legs>k__BackingField
		        RootMotion.FinalIK.Grounding/Leg local36 = legs2[1]
		        RootMotion.FinalIK.VRIK/References references3 = vRIK3.references
		        UnityEngine.Transform rightFoot = references3.rightFoot
		        ulong local40 = 0

		        UnityEngine.Vector3 position3 = vRIK3.position
		        System.Int32 6 = 6

		        solver6.AddPositionOffset(6, local40) //(PositionOffset positionOffset, Vector3 value)
		        RootMotion.FinalIK.Grounder/GrounderDelegate onPostGrounder = this.OnPostGrounder

		        if (onPostGrounder == 0)
                    goto INSN_1850D863D
                endif

		        onPostGrounder.Invoke()

		        INSN_1850D863D:
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GrounderVRIK
	System.Void SetLegIK(RootMotion.FinalIK.IKSolverVR/PositionOffset positionOffset, UnityEngine.Transform bone, RootMotion.FinalIK.Grounding/Leg leg)
		RootMotion.FinalIK.VRIK vRIK = this.ik
		System.Int32 local5 = positionOffset.value__
		RootMotion.FinalIK.IKSolverVR solver = vRIK.solver
		System.Single single = leg.<IKPosition>k__BackingField.z

		UnityEngine.Vector3 position = .position
		System.Single single2 = position.z

		solver.AddPositionOffset()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GrounderVRIK
	System.Void OnPostSolverUpdate()
		RootMotion.FinalIK.VRIK vRIK = this.ik
		RootMotion.FinalIK.VRIK/References references = vRIK.references
		UnityEngine.Transform leftFoot = references.leftFoot

		UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity
		RootMotion.FinalIK.Grounding solver = this.solver
		RootMotion.FinalIK.Grounding/Leg[] legs = solver.<legs>k__BackingField
		RootMotion.FinalIK.Grounding/Leg local8 = legs[0]

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Slerp()
		RootMotion.FinalIK.VRIK vRIK2 = this.ik
		RootMotion.FinalIK.VRIK/References references2 = vRIK2.references
		UnityEngine.Transform leftFoot2 = references2.leftFoot

		UnityEngine.Quaternion rotation = legs.rotation

		UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.op_Multiply()

		leftFoot.set_rotation()
		RootMotion.FinalIK.VRIK vRIK3 = this.ik
		RootMotion.FinalIK.VRIK/References references3 = vRIK3.references
		UnityEngine.Transform rightFoot = references3.rightFoot

		UnityEngine.Quaternion identity2 = UnityEngine.Quaternion.identity
		RootMotion.FinalIK.Grounding solver2 = this.solver
		RootMotion.FinalIK.Grounding/Leg[] legs2 = solver2.<legs>k__BackingField
		RootMotion.FinalIK.Grounding/Leg local28 = legs2[1]

		UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.Slerp()
		RootMotion.FinalIK.VRIK vRIK4 = this.ik
		RootMotion.FinalIK.VRIK/References references4 = vRIK4.references
		UnityEngine.Transform rightFoot2 = references4.rightFoot

		UnityEngine.Quaternion rotation2 = legs2.rotation

		UnityEngine.Quaternion quaternion4 = UnityEngine.Quaternion.op_Multiply()

		rightFoot.set_rotation()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GrounderVRIK
	System.Void OnDrawGizmosSelected()
		RootMotion.FinalIK.VRIK vRIK = this.ik
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(vRIK, local3) //(Object x, Object y)

		if (boolean != False)

		    RootMotion.FinalIK.VRIK component = base.GetComponent<RootMotion.FinalIK.VRIK>()
		    this.ik = component
		endif
        
		RootMotion.FinalIK.VRIK vRIK2 = this.ik
		ulong local8 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Equality(vRIK2, local8) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_1850D8046
        endif

		RootMotion.FinalIK.VRIK componentInParent = base.GetComponentInParent<RootMotion.FinalIK.VRIK>()
		this.ik = componentInParent

		INSN_1850D8046:
		RootMotion.FinalIK.VRIK vRIK3 = this.ik
		ulong local13 = 0

		System.Boolean boolean3 = UnityEngine.Object.op_Equality(vRIK3, local13) //(Object x, Object y)

		if (boolean3 == False)
            goto INSN_1850D8098
        endif

		RootMotion.FinalIK.VRIK componentInChildren = base.GetComponentInChildren<RootMotion.FinalIK.VRIK>()
		this.ik = componentInChildren

		INSN_1850D8098:
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GrounderVRIK
	System.Void OnDestroy()

		if ( != 0)
		    RootMotion.FinalIK.VRIK vRIK = this.ik
		    ulong local3 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Inequality(vRIK, local3) //(Object x, Object y)

		    if (boolean != False)
		        RootMotion.FinalIK.VRIK vRIK2 = this.ik
		        RootMotion.FinalIK.IKSolverVR solver = vRIK2.solver
		        RootMotion.FinalIK.IKSolver/UpdateDelegate onPreUpdate = solver.OnPreUpdate
		        RootMotion.FinalIK.IKSolver/UpdateDelegate updateDelegate = new RootMotion.FinalIK.IKSolver/UpdateDelegate()

		        updateDelegate..ctor(this, {'OnSolverUpdate' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		        System.Delegate delegate = System.Delegate.Remove(onPreUpdate, updateDelegate) //(Delegate source, Delegate value)
		        ulong local12 = 0

		        if (delegate != 0)

		            if (delegate == 0)
                        goto INSN_1850D7F3A
                    endif
		        endif
                
		        solver.OnPreUpdate = local12
		        RootMotion.FinalIK.VRIK vRIK3 = this.ik
		        RootMotion.FinalIK.IKSolverVR solver2 = vRIK3.solver
		        RootMotion.FinalIK.IKSolver/UpdateDelegate onPostUpdate = solver2.OnPostUpdate
		        RootMotion.FinalIK.IKSolver/UpdateDelegate updateDelegate2 = new RootMotion.FinalIK.IKSolver/UpdateDelegate()

		        updateDelegate2..ctor(this, {'OnPostSolverUpdate' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		        System.Delegate delegate2 = System.Delegate.Remove(onPostUpdate, updateDelegate2) //(Delegate source, Delegate value)

		        if (delegate2 == 0)
                    goto INSN_1850D7F01
                endif

		        if (delegate2 == 0)
                    goto INSN_1850D7F31
                endif

		        INSN_1850D7F01:
		        solver2.OnPostUpdate = delegate2
		    endif
            
		endif
        
		return
		throw new System.NullReferenceException()

		INSN_1850D7F3A:



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GrounderVRIK
	System.Void .ctor()
		UnityEngine.Transform[] local1 = new UnityEngine.Transform[2]
		this.feet = local1

		base..ctor()
		return


