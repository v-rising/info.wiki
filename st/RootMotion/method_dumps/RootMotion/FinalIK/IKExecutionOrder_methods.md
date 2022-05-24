Type: IKExecutionOrder


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKExecutionOrder
	System.Boolean get_animatePhysics()

		if (constant1 == 0)
		endif
        
		UnityEngine.Animator animator = this.animator
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(animator, local3) //(Object x, Object y)

		if (boolean != False)
            goto INSN_1839BD34D
        endif
		UnityEngine.Animator animator2 = this.animator

		UnityEngine.AnimatorUpdateMode updateMode = animator2.updateMode
		System.Boolean local8 = updateMode == 1
		return local8

		INSN_1839BD34D:
		ulong local9 = 0
		return local9
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKExecutionOrder
	System.Void Start()
		RootMotion.FinalIK.IK[] iKComponents = this.IKComponents
		ulong local2 = 0

		while (local2 < iKComponents.Length)
		    RootMotion.FinalIK.IK iK = iKComponents[local2]
		    ulong local5 = 0

		    iK.enabled = local5
		    RootMotion.FinalIK.IK[] iKComponents2 = this.IKComponents
		    local2 += 1
		endwhile
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKExecutionOrder
	System.Void Update()

		System.Boolean animatePhysics = this.animatePhysics

		if (animatePhysics == False)

		    this.FixTransforms()
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKExecutionOrder
	System.Void FixedUpdate()
		this.fixedFrame = True

		System.Boolean animatePhysics = this.animatePhysics

		if (animatePhysics != False)

		    this.FixTransforms()
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKExecutionOrder
	System.Void LateUpdate()

		System.Boolean animatePhysics = this.animatePhysics

		if (animatePhysics != False)

		    if (this.fixedFrame != False)
		    endif
            
		    RootMotion.FinalIK.IK[] iKComponents = this.IKComponents
		    ulong local4 = 0

		    while (local4 < iKComponents.Length)
		        RootMotion.FinalIK.IK iK = iKComponents[local4]

		        RootMotion.FinalIK.IKSolver iKSolver = iK.GetIKSolver()
		        RootMotion.FinalIK.IKSolver/UpdateDelegate onPreUpdate = iKSolver.OnPreUpdate

		        if (onPreUpdate != 0)

		            onPreUpdate.Invoke()
		        endif
                

		        if (iKSolver.firstInitiation == False)
                    goto INSN_1839BD1A9
                endif
		        UnityEngine.Transform root = iKSolver.root

		        iKSolver.Initiate(root) //(Transform root)

		        INSN_1839BD1A9:

		        if (iKSolver.<initiated>k__BackingField == False)
                    goto INSN_1839BD1D2
                endif

		        iKSolver.OnUpdate()
		        RootMotion.FinalIK.IKSolver/UpdateDelegate onPostUpdate = iKSolver.OnPostUpdate

		        if (onPostUpdate == 0)
                    goto INSN_1839BD1D2
                endif

		        onPostUpdate.Invoke()

		        INSN_1839BD1D2:
		        RootMotion.FinalIK.IK[] iKComponents2 = this.IKComponents
		        local4 += 1
		    endwhile
            
		    this.fixedFrame = False
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKExecutionOrder
	System.Void FixTransforms()
		RootMotion.FinalIK.IK[] iKComponents = this.IKComponents
		ulong local2 = 0

		while (local2 < iKComponents.Length)
		    RootMotion.FinalIK.IK iK = iKComponents[local2]

		    if ( != 0)

		        RootMotion.FinalIK.IKSolver iKSolver = iK.GetIKSolver()

		        iKSolver.FixTransforms()
		    endif
            
		    local2 += 1
		endwhile
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKExecutionOrder
	System.Void .ctor()

		base..ctor()
		return


