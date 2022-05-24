Type: InteractionLookAt


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionLookAt
	System.Void Look(UnityEngine.Transform target, System.Single time)
		RootMotion.FinalIK.LookAtIK lookAtIK = this.ik
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(lookAtIK, local5) //(Object x, Object y)

		if (boolean == False)
		    RootMotion.FinalIK.LookAtIK lookAtIK2 = this.ik
		    RootMotion.FinalIK.IKSolverLookAt solver = lookAtIK2.solver
		    ulong local9 = 0
		    UnityEngine.Transform root = solver.root

		    UnityEngine.Vector3 position = .position
		    System.Single single = position.z
		    RootMotion.FinalIK.LookAtIK lookAtIK3 = this.ik
		    RootMotion.FinalIK.IKSolverLookAt solver2 = lookAtIK3.solver
		    UnityEngine.Transform root2 = solver2.root

		    UnityEngine.Vector3 forward = .forward
		    System.Single single2 = forward.z
		    solver.IKPosition.z = single2
		    this.lookAtTarget = target
		    this.stopLookTime = time
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionLookAt
	System.Void OnFixTransforms()
		RootMotion.FinalIK.LookAtIK lookAtIK = this.ik
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(lookAtIK, local3) //(Object x, Object y)

		if (boolean == False)
		    RootMotion.FinalIK.LookAtIK lookAtIK2 = this.ik

		    if ( != 0)
		        RootMotion.FinalIK.IKSolverLookAt solver = lookAtIK2.solver

		        solver.FixTransforms()
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionLookAt
	System.Void Update()
		RootMotion.FinalIK.LookAtIK lookAtIK = this.ik
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(lookAtIK, local3) //(Object x, Object y)

		if (boolean == False)
		    RootMotion.FinalIK.LookAtIK lookAtIK2 = this.ik

		    System.Boolean enabled = lookAtIK2.enabled

		    if (enabled != False)
		        RootMotion.FinalIK.LookAtIK lookAtIK3 = this.ik
		        ulong local10 = 0

		        lookAtIK3.enabled = local10
		    endif
            
		    UnityEngine.Transform lookAtTarget = this.lookAtTarget
		    ulong local13 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(lookAtTarget, local13) //(Object x, Object y)

		    if (boolean2 != False)
                goto INSN_184FE4202
            endif

		    if (this.isPaused == boolean2)
                goto INSN_184FE409B
            endif
		    ulong local16 = 0

		    System.Single deltaTime = UnityEngine.Time.deltaTime
		    this.stopLookTime = deltaTime

		    INSN_184FE409B:
		    ulong local18 = 0

		    System.Single time = UnityEngine.Time.time
		    System.Single stopLookTime = this.stopLookTime
		    System.Single weightSpeed = this.weightSpeed

		    if (stopLookTime > time)
                goto INSN_184FE40B8
            endif

		    INSN_184FE40B8:
		    ulong local23 = 0

		    System.Single deltaTime2 = UnityEngine.Time.deltaTime
		    ulong local26 = 0
		    ulong local27 = 0

		    System.Single single = UnityEngine.Mathf.Clamp(deltaTime2, local26, 1) //(Single value, Single min, Single max)
		    RootMotion.FinalIK.LookAtIK lookAtIK4 = this.ik
		    this.weight = single
		    RootMotion.FinalIK.IKSolverLookAt solver = lookAtIK4.solver
		    System.Int32 2 = 2

		    System.Single single2 = RootMotion.Interp.Float(single, 2) //(Single t, InterpolationMode mode)
		    solver.IKPositionWeight = single2
		    RootMotion.FinalIK.LookAtIK lookAtIK5 = this.ik
		    RootMotion.FinalIK.IKSolverLookAt solver2 = lookAtIK5.solver
		    UnityEngine.Transform lookAtTarget2 = this.lookAtTarget
		    System.Single single3 = solver2.IKPosition.z

		    UnityEngine.Vector3 position = .position
		    ulong local40 = 0
		    System.Single single4 = position.z

		    System.Single deltaTime3 = UnityEngine.Time.deltaTime

		    System.Single single5 = UnityEngine.Mathf.Clamp01(deltaTime3) //(Single value)
		    solver2.IKPosition.z = single4
		    this.lookAtTarget = 0
		    this.firstFBBIKSolve = True

		    INSN_184FE4202:
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionLookAt
	System.Void SolveSpine()
		RootMotion.FinalIK.LookAtIK lookAtIK = this.ik
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(lookAtIK, local3) //(Object x, Object y)

		if (boolean == False)

		    if (this.firstFBBIKSolve != boolean)
		        RootMotion.FinalIK.LookAtIK lookAtIK2 = this.ik
		        RootMotion.FinalIK.IKSolverLookAt solver = lookAtIK2.solver
		        System.Single headWeight = solver.headWeight
		        System.Single eyesWeight = solver.eyesWeight
		        ulong local9 = 0
		        solver.headWeight = local9
		        RootMotion.FinalIK.LookAtIK lookAtIK3 = this.ik
		        RootMotion.FinalIK.IKSolverLookAt solver2 = lookAtIK3.solver
		        solver2.eyesWeight = local9
		        RootMotion.FinalIK.LookAtIK lookAtIK4 = this.ik
		        RootMotion.FinalIK.IKSolverLookAt solver3 = lookAtIK4.solver

		        solver3.Update()
		        RootMotion.FinalIK.LookAtIK lookAtIK5 = this.ik
		        RootMotion.FinalIK.IKSolverLookAt solver4 = lookAtIK5.solver
		        solver4.headWeight = headWeight
		        RootMotion.FinalIK.LookAtIK lookAtIK6 = this.ik
		        RootMotion.FinalIK.IKSolverLookAt solver5 = lookAtIK6.solver
		        solver5.eyesWeight = eyesWeight
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionLookAt
	System.Void SolveHead()
		RootMotion.FinalIK.LookAtIK lookAtIK = this.ik
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(lookAtIK, local3) //(Object x, Object y)

		if (boolean == False)

		    if (this.firstFBBIKSolve != boolean)
		        RootMotion.FinalIK.LookAtIK lookAtIK2 = this.ik
		        RootMotion.FinalIK.IKSolverLookAt solver = lookAtIK2.solver
		        System.Single bodyWeight = solver.bodyWeight
		        solver.bodyWeight = 0
		        RootMotion.FinalIK.LookAtIK lookAtIK3 = this.ik
		        RootMotion.FinalIK.IKSolverLookAt solver2 = lookAtIK3.solver

		        solver2.Update()
		        RootMotion.FinalIK.LookAtIK lookAtIK4 = this.ik
		        RootMotion.FinalIK.IKSolverLookAt solver3 = lookAtIK4.solver
		        solver3.bodyWeight = bodyWeight
		        this.firstFBBIKSolve = False
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionLookAt
	System.Void .ctor()
		this.lerpSpeed = 5
		this.weightSpeed = 1

		base..ctor()
		return


