Type: LookAtController


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.LookAtController
	System.Void Start()
		RootMotion.FinalIK.LookAtIK lookAtIK = this.ik
		RootMotion.FinalIK.IKSolverLookAt solver = lookAtIK.solver
		System.Single single = solver.IKPosition.z
		this.lastPosition.z = single
		RootMotion.FinalIK.IKSolverLookAt solver2 = lookAtIK.solver
		System.Single single2 = solver2.IKPosition.z

		UnityEngine.Vector3 pivot = .pivot
		System.Single single3 = pivot.z
		this.dir.z = single2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.LookAtController
	System.Void LateUpdate()
		UnityEngine.Transform target = this.target
		UnityEngine.Transform lastTarget = this.lastTarget

		System.Boolean boolean = UnityEngine.Object.op_Inequality(target, lastTarget) //(Object x, Object y)
		ulong local5 = 0
		ulong local6 = 0

		if (boolean != False)
		    UnityEngine.Transform lastTarget2 = this.lastTarget
		    ulong local9 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(lastTarget2, local9) //(Object x, Object y)

		    if (boolean2 != False)
		        UnityEngine.Transform target2 = this.target
		        ulong local13 = 0

		        System.Boolean boolean3 = UnityEngine.Object.op_Inequality(target2, local13) //(Object x, Object y)

		        if (boolean3 != False)
		            RootMotion.FinalIK.LookAtIK lookAtIK = this.ik
		            RootMotion.FinalIK.IKSolverLookAt solver = lookAtIK.solver
		            UnityEngine.Transform target3 = this.target

		            UnityEngine.Vector3 position = solver.position
		            UnityEngine.Transform target4 = this.target
		            System.Single single = position.z
		            this.lastPosition.z = single

		            UnityEngine.Vector3 position2 = solver.position

		            UnityEngine.Vector3 pivot = solver.pivot
		            System.Single single2 = pivot.z
		            RootMotion.FinalIK.LookAtIK lookAtIK2 = this.ik
		            this.dir.z = single2
		            UnityEngine.Transform target5 = this.target
		            RootMotion.FinalIK.IKSolverLookAt solver2 = lookAtIK2.solver

		            UnityEngine.Vector3 position3 = solver.position
		            System.Single single3 = position3.z
		            solver2.IKPosition.z = single3
		        else
		            RootMotion.FinalIK.LookAtIK lookAtIK3 = this.ik
		            RootMotion.FinalIK.IKSolverLookAt solver3 = lookAtIK3.solver
		            System.Single single4 = solver3.IKPosition.z
		            this.lastPosition.z = single4
		            RootMotion.FinalIK.IKSolverLookAt solver4 = lookAtIK3.solver

		            UnityEngine.Vector3 pivot2 = lookAtIK3.pivot
		            System.Single single5 = pivot2.z
		            this.dir.z = single5
		        endif
                
		        UnityEngine.Transform target6 = this.target
		        this.lastTarget = target6
		        this.switchWeight = local5
		    endif
            
		    RootMotion.FinalIK.LookAtIK lookAtIK4 = this.ik
		    RootMotion.FinalIK.IKSolverLookAt solver5 = lookAtIK4.solver
		    UnityEngine.Transform target7 = this.target
		    ulong local49 = 0

		    System.Boolean boolean4 = UnityEngine.Object.op_Inequality(target7, local49) //(Object x, Object y)

		    if (boolean4 == False)
                goto INSN_1838774F5
            endif

		    INSN_1838774F5:

		    System.Single single6 = UnityEngine.Mathf.SmoothDamp()
		    solver5.IKPositionWeight = single6
		    RootMotion.FinalIK.LookAtIK lookAtIK5 = this.ik
		    RootMotion.FinalIK.IKSolverLookAt solver6 = lookAtIK5.solver
		    System.Single iKPositionWeight = solver6.IKPositionWeight
		    solver6.IKPositionWeight = 1
		    RootMotion.FinalIK.LookAtIK lookAtIK6 = this.ik
		    RootMotion.FinalIK.IKSolverLookAt solver7 = lookAtIK6.solver
		    solver7.IKPositionWeight = local5
		    RootMotion.FinalIK.LookAtIK lookAtIK7 = this.ik
		    RootMotion.FinalIK.IKSolverLookAt solver8 = lookAtIK7.solver

		    if (local6 >= )
                goto INSN_183877ACD
            endif

		    System.Single single7 = UnityEngine.Mathf.SmoothDamp()
		    this.switchWeight = single7
		    this.switchWeight = 1
		    UnityEngine.Transform target8 = this.target
		    ulong local67 = 0

		    System.Boolean boolean5 = UnityEngine.Object.op_Inequality(target8, local67) //(Object x, Object y)

		    if (boolean5 == False)
                goto INSN_183877702
            endif
		    RootMotion.FinalIK.LookAtIK lookAtIK8 = this.ik
		    UnityEngine.Transform target9 = this.target
		    RootMotion.FinalIK.IKSolverLookAt solver9 = lookAtIK8.solver

		    UnityEngine.Vector3 position4 = target8.position
		    System.Single single8 = this.offset.z
		    System.Single single9 = position4.z
		    System.Single switchWeight = this.switchWeight

		    System.Single single10 = UnityEngine.Mathf.Clamp01(switchWeight) //(Single value)
		    solver9.IKPosition.z = single9

		    INSN_183877702:
		    System.Boolean smoothTurnTowardsTarget = this.smoothTurnTowardsTarget

		    if (smoothTurnTowardsTarget == this.lastSmoothTowardsTarget)
                goto INSN_1838777A3
            endif
		    RootMotion.FinalIK.LookAtIK lookAtIK9 = this.ik
		    RootMotion.FinalIK.IKSolverLookAt solver10 = lookAtIK9.solver

		    UnityEngine.Vector3 pivot3 = single8.pivot
		    System.Single single11 = pivot3.z
		    this.dir.z = single11
		    System.Boolean smoothTurnTowardsTarget2 = this.smoothTurnTowardsTarget
		    this.lastSmoothTowardsTarget = smoothTurnTowardsTarget2

		    INSN_1838777A3:

		    if (smoothTurnTowardsTarget2 == False)
                goto INSN_18387797C
            endif
		    RootMotion.FinalIK.LookAtIK lookAtIK10 = this.ik
		    RootMotion.FinalIK.IKSolverLookAt solver11 = lookAtIK10.solver

		    UnityEngine.Vector3 pivot4 = solver11.pivot
		    ulong local94 = 0

		    System.Single deltaTime = UnityEngine.Time.deltaTime

		    UnityEngine.Vector3 vector3 = UnityEngine.Vector3.Slerp()
		    System.Single single12 = vector3.z
		    this.dir.z = single12
		    ulong local100 = 0

		    System.Single deltaTime2 = UnityEngine.Time.deltaTime
		    System.Single maxMagnitudeDelta = this.maxMagnitudeDelta

		    UnityEngine.Vector3 vector32 = UnityEngine.Vector3.RotateTowards()
		    RootMotion.FinalIK.LookAtIK lookAtIK11 = this.ik
		    System.Single single13 = vector32.z
		    this.dir.z = single13
		    RootMotion.FinalIK.IKSolverLookAt solver12 = lookAtIK11.solver

		    UnityEngine.Vector3 pivot5 = local100.pivot
		    System.Single single14 = this.dir.z
		    System.Single single15 = pivot5.z
		    solver12.IKPosition.z = single15

		    INSN_18387797C:

		    UnityEngine.Vector3 pivot6 = single14.pivot
		    RootMotion.FinalIK.LookAtIK lookAtIK12 = this.ik
		    RootMotion.FinalIK.IKSolverLookAt solver13 = lookAtIK12.solver

		    UnityEngine.Vector3 normalized = lookAtIK12.normalized
		    System.Single single16 = normalized.z

		    System.Single magnitude = lookAtIK12.magnitude
		    System.Single minDistance = this.minDistance

		    System.Single single17 = UnityEngine.Mathf.Max(magnitude, minDistance) //(Single a, Single b)
		    RootMotion.FinalIK.LookAtIK lookAtIK13 = this.ik
		    RootMotion.FinalIK.IKSolverLookAt solver14 = lookAtIK13.solver
		    solver14.IKPosition.z = single16

		    this.RootRotation()

		    INSN_183877ACD:
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.LookAtController
	UnityEngine.Vector3 get_pivot()

		UnityEngine.Transform transform = .transform

		UnityEngine.Vector3 position = .position
		System.Single single = position.z

		UnityEngine.Transform transform2 = .transform

		UnityEngine.Quaternion rotation = .rotation

		UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		System.Single single2 = vector3.z
		this. = single
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.LookAtController
	System.Void ApplyMinDistance()

		UnityEngine.Vector3 pivot = this.pivot
		RootMotion.FinalIK.LookAtIK lookAtIK = this.ik
		RootMotion.FinalIK.IKSolverLookAt solver = lookAtIK.solver

		UnityEngine.Vector3 normalized = lookAtIK.normalized
		System.Single single = normalized.z

		System.Single magnitude = lookAtIK.magnitude
		System.Single minDistance = this.minDistance

		System.Single single2 = UnityEngine.Mathf.Max(magnitude, minDistance) //(Single a, Single b)
		RootMotion.FinalIK.LookAtIK lookAtIK2 = this.ik
		RootMotion.FinalIK.IKSolverLookAt solver2 = lookAtIK2.solver
		solver2.IKPosition.z = single
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.LookAtController
	System.Void RootRotation()
		RootMotion.FinalIK.LookAtIK lookAtIK = this.ik
		RootMotion.FinalIK.IKSolverLookAt solver = lookAtIK.solver
		System.Single iKPositionWeight = solver.IKPositionWeight
		System.Single maxRootAngle = this.maxRootAngle

		System.Single single = UnityEngine.Mathf.Lerp(180, maxRootAngle, iKPositionWeight) //(Single a, Single b, Single t)

		if (180 > single)
		    RootMotion.FinalIK.LookAtIK lookAtIK2 = this.ik

		    UnityEngine.Transform transform = lookAtIK2.transform

		    UnityEngine.Quaternion rotation = lookAtIK2.rotation

		    UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Inverse()
		    RootMotion.FinalIK.LookAtIK lookAtIK3 = this.ik
		    RootMotion.FinalIK.IKSolverLookAt solver2 = lookAtIK3.solver

		    UnityEngine.Vector3 pivot = solver2.pivot

		    UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		    System.Single local23 =  * 57.29578

		    if (local23 > single)
		    endif
            

		    if (single <= local23)
                goto INSN_183877CA6
            endif

		    INSN_183877CA6:
		    RootMotion.FinalIK.LookAtIK lookAtIK4 = this.ik

		    UnityEngine.Transform transform2 = lookAtIK4.transform
		    RootMotion.FinalIK.LookAtIK lookAtIK5 = this.ik

		    UnityEngine.Transform transform3 = lookAtIK5.transform

		    UnityEngine.Vector3 up = lookAtIK5.up
		    single = local23

		    UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.AngleAxis()
		    RootMotion.FinalIK.LookAtIK lookAtIK6 = this.ik

		    UnityEngine.Transform transform4 = lookAtIK6.transform

		    UnityEngine.Quaternion rotation2 = lookAtIK6.rotation

		    UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.op_Multiply()

		    transform2.set_rotation()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.LookAtController
	System.Void .ctor()
		this.weight = 1
		this.targetSwitchSmoothTime = 0.3
		this.weightSmoothTime = 0.3
		this.smoothTurnTowardsTarget = True
		this.maxRadiansDelta = 3
		this.maxMagnitudeDelta = 3
		this.slerpSpeed = 3

		UnityEngine.Vector3 up = UnityEngine.Vector3.up
		System.Single single = up.z
		this.pivotOffsetFromRoot.z = single
		this.minDistance = 1
		this.maxRootAngle = 45

		base..ctor()
		return


