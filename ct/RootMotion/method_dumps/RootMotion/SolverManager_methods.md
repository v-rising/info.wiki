Type: SolverManager


	Generated Pseudocode:

	Declaring Type: RootMotion.SolverManager
	System.Void Disable()

		UnityEngine.Transform transform = base.transform

		UnityEngine.Debug.Log("IK.Disable() is deprecated. Use enabled = false instead", transform) //(Object message, Object context)
		ulong local5 = 0

		base.enabled = local5
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.SolverManager
	System.Void InitiateSolver()



	Generated Pseudocode:

	Declaring Type: RootMotion.SolverManager
	System.Void UpdateSolver()



	Generated Pseudocode:

	Declaring Type: RootMotion.SolverManager
	System.Void FixTransforms()



	Generated Pseudocode:

	Declaring Type: RootMotion.SolverManager
	System.Void OnDisable()
		ulong local1 = 0

		System.Boolean isPlaying = UnityEngine.Application.isPlaying

		if (isPlaying != False)

		    if (this.componentInitiated == False)

		        UnityEngine.Transform transform = base.transform

		        this.FindAnimatorRecursive(transform, True) //(Transform t, Boolean findInChildren)

		        this.InitiateSolver()
		        this.componentInitiated = True
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: RootMotion.SolverManager
	System.Void Start()

		if (this.componentInitiated == False)

		    UnityEngine.Transform transform = base.transform

		    this.FindAnimatorRecursive(transform, True) //(Transform t, Boolean findInChildren)

		    this.InitiateSolver()
		    this.componentInitiated = True
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.SolverManager
	System.Boolean get_animatePhysics()
		UnityEngine.Animator animator = this.animator
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(animator, local3) //(Object x, Object y)

		if (boolean == False)
		    UnityEngine.Animation legacy = this.legacy
		    ulong local7 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(legacy, local7) //(Object x, Object y)

		    if (boolean2 == False)
		        return boolean2
		    endif
            
		    UnityEngine.Animation legacy2 = this.legacy

		    System.Boolean animatePhysics = legacy2.animatePhysics
		    return animatePhysics
		endif
        
		UnityEngine.Animator animator2 = this.animator

		UnityEngine.AnimatorUpdateMode updateMode = animator2.updateMode
		System.Boolean local15 = updateMode == 1
		return local15
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.SolverManager
	System.Void Initiate()

		if (this.componentInitiated == False)

		    UnityEngine.Transform transform = base.transform

		    this.FindAnimatorRecursive(transform, True) //(Transform t, Boolean findInChildren)

		    this.InitiateSolver()
		    this.componentInitiated = True
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.SolverManager
	System.Void Update()

		if (this.skipSolverUpdate == False)

		    System.Boolean animatePhysics = this.animatePhysics

		    if (animatePhysics == False)

		        if (this.fixTransforms != animatePhysics)

		            System.Threading.Tasks.Task`1<Unity.Services.Analytics.Internal.GeoIPResponse> task = base.MakeRequest()
		            return
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: RootMotion.SolverManager
	System.Void FindAnimatorRecursive(UnityEngine.Transform t, System.Boolean findInChildren)

		System.Boolean isAnimated = this.isAnimated

		if (isAnimated == False)

		    UnityEngine.Animator component = t.GetComponent<UnityEngine.Animator>()
		    this.animator = component

		    UnityEngine.Animation component2 = t.GetComponent<UnityEngine.Animation>()
		    this.legacy = component2

		    System.Boolean isAnimated2 = this.isAnimated

		    if (isAnimated2 == False)
		        UnityEngine.Animator animator = this.animator
		        ulong local11 = 0

		        System.Boolean boolean = UnityEngine.Object.op_Equality(animator, local11) //(Object x, Object y)

		        if (findInChildren != boolean)

		            UnityEngine.Animator componentInChildren = t.GetComponentInChildren<UnityEngine.Animator>()
		            this.animator = componentInChildren
		        endif
                
		        UnityEngine.Animation legacy = this.legacy
		        ulong local16 = 0

		        System.Boolean boolean2 = UnityEngine.Object.op_Equality(legacy, local16) //(Object x, Object y)

		        if (findInChildren == boolean2)
                    goto INSN_184FF6E0F
                endif

		        UnityEngine.Animation componentInChildren2 = t.GetComponentInChildren<UnityEngine.Animation>()
		        this.legacy = componentInChildren2

		        INSN_184FF6E0F:

		        System.Boolean isAnimated3 = this.isAnimated

		        if (isAnimated3 != False)
                    goto INSN_184FF6E6E
                endif

		        UnityEngine.Transform parent = t.parent
		        ulong local24 = 0

		        System.Boolean boolean3 = UnityEngine.Object.op_Inequality(parent, local24) //(Object x, Object y)

		        if (boolean3 == False)
                    goto INSN_184FF6E6E
                endif

		        UnityEngine.Transform parent2 = t.parent
		    endwhile
            
		    goto INSN_184FF6CFE
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.SolverManager
	System.Boolean get_isAnimated()
		UnityEngine.Animator animator = this.animator
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(animator, local3) //(Object x, Object y)

		if (boolean != False)
		    return True
		endif
        
		UnityEngine.Animation legacy = this.legacy
		ulong local7 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(legacy, local7) //(Object x, Object y)
		return boolean2



	Generated Pseudocode:

	Declaring Type: RootMotion.SolverManager
	System.Void FixedUpdate()

		if (this.skipSolverUpdate != False)
		    this.skipSolverUpdate = False
		endif
        
		this.updateFrame = True

		System.Boolean animatePhysics = this.animatePhysics

		if (animatePhysics == False)
            goto INSN_184FF6ED1
        endif

		if (this.fixTransforms == False)
            goto INSN_184FF6ED1
        endif

		System.Threading.Tasks.Task`1<Unity.Services.Analytics.Internal.GeoIPResponse> task = base.MakeRequest()
		return

		INSN_184FF6ED1:
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.SolverManager
	System.Void LateUpdate()

		if (this.skipSolverUpdate == False)

		    System.Boolean animatePhysics = this.animatePhysics

		    if (animatePhysics != False)

		        if (this.updateFrame != False)
		        endif
                
		        this.updateFrame = False

		        System.Threading.Tasks.Task`1<Unity.Services.Analytics.Internal.GeoIPResponse> task = base.MakeRequest()
		        return
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: RootMotion.SolverManager
	System.Void UpdateSolverExternal()

		System.Boolean enabled = base.enabled

		if (enabled != False)
		    this.skipSolverUpdate = True

		    System.Threading.Tasks.Task`1<Unity.Services.Analytics.Internal.GeoIPResponse> task = base.MakeRequest()
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.SolverManager
	System.Void .ctor()
		this.fixTransforms = True

		base..ctor()
		return


