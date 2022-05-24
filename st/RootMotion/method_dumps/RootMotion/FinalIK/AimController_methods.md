Type: AimController


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.AimController
	System.Void Start()
		RootMotion.FinalIK.AimIK aimIK = this.ik
		RootMotion.FinalIK.IKSolverAim solver = aimIK.solver
		System.Single single = solver.IKPosition.z
		this.lastPosition.z = single
		RootMotion.FinalIK.IKSolverAim solver2 = aimIK.solver
		System.Single single2 = solver2.IKPosition.z

		UnityEngine.Vector3 pivot = .pivot
		System.Single single3 = pivot.z
		RootMotion.FinalIK.AimIK aimIK2 = this.ik
		this.dir.z = single2
		RootMotion.FinalIK.IKSolverAim solver3 = aimIK2.solver
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.AimController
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
		            RootMotion.FinalIK.AimIK aimIK = this.ik
		            RootMotion.FinalIK.IKSolverAim solver = aimIK.solver
		            UnityEngine.Transform target3 = this.target

		            UnityEngine.Vector3 position = solver.position
		            UnityEngine.Transform target4 = this.target
		            System.Single single = position.z
		            this.lastPosition.z = single

		            UnityEngine.Vector3 position2 = solver.position

		            UnityEngine.Vector3 pivot = solver.pivot
		            System.Single single2 = pivot.z
		            RootMotion.FinalIK.AimIK aimIK2 = this.ik
		            this.dir.z = single2
		            UnityEngine.Transform target5 = this.target
		            RootMotion.FinalIK.IKSolverAim solver2 = aimIK2.solver

		            UnityEngine.Vector3 position3 = solver.position
		            System.Single single3 = position3.z
		            solver2.IKPosition.z = single3
		        else
		            RootMotion.FinalIK.AimIK aimIK3 = this.ik
		            RootMotion.FinalIK.IKSolverAim solver3 = aimIK3.solver
		            System.Single single4 = solver3.IKPosition.z
		            this.lastPosition.z = single4
		            RootMotion.FinalIK.IKSolverAim solver4 = aimIK3.solver

		            UnityEngine.Vector3 pivot2 = aimIK3.pivot
		            System.Single single5 = pivot2.z
		            this.dir.z = single5
		        endif
                
		        UnityEngine.Transform target6 = this.target
		        this.lastTarget = target6
		        this.switchWeight = local5
		    endif
            
		    RootMotion.FinalIK.AimIK aimIK4 = this.ik
		    RootMotion.FinalIK.IKSolverAim solver5 = aimIK4.solver
		    UnityEngine.Transform target7 = this.target
		    ulong local49 = 0

		    System.Boolean boolean4 = UnityEngine.Object.op_Inequality(target7, local49) //(Object x, Object y)

		    if (boolean4 == False)
                goto INSN_183A38A2A
            endif

		    INSN_183A38A2A:

		    System.Single single6 = UnityEngine.Mathf.SmoothDamp()
		    solver5.IKPositionWeight = single6
		    RootMotion.FinalIK.AimIK aimIK5 = this.ik
		    RootMotion.FinalIK.IKSolverAim solver6 = aimIK5.solver
		    System.Single iKPositionWeight = solver6.IKPositionWeight
		    solver6.IKPositionWeight = 1
		    RootMotion.FinalIK.AimIK aimIK6 = this.ik
		    RootMotion.FinalIK.IKSolverAim solver7 = aimIK6.solver
		    solver7.IKPositionWeight = local5
		    RootMotion.FinalIK.AimIK aimIK7 = this.ik
		    RootMotion.FinalIK.IKSolverAim solver8 = aimIK7.solver

		    if (local6 >= )
                goto INSN_183A390DA
            endif

		    System.Single single7 = UnityEngine.Mathf.SmoothDamp()
		    this.switchWeight = single7
		    this.switchWeight = 1
		    UnityEngine.Transform target8 = this.target
		    ulong local67 = 0

		    System.Boolean boolean5 = UnityEngine.Object.op_Inequality(target8, local67) //(Object x, Object y)

		    if (boolean5 == False)
                goto INSN_183A38C4C
            endif
		    RootMotion.FinalIK.AimIK aimIK8 = this.ik
		    UnityEngine.Transform target9 = this.target
		    RootMotion.FinalIK.IKSolverAim solver9 = aimIK8.solver

		    UnityEngine.Vector3 position4 = target8.position
		    System.Single single8 = this.offset.z
		    System.Single single9 = position4.z
		    System.Single switchWeight = this.switchWeight

		    System.Single single10 = UnityEngine.Mathf.Clamp01(switchWeight) //(Single value)
		    solver9.IKPosition.z = single9

		    INSN_183A38C4C:
		    System.Boolean smoothTurnTowardsTarget = this.smoothTurnTowardsTarget

		    if (smoothTurnTowardsTarget == this.lastSmoothTowardsTarget)
                goto INSN_183A38CED
            endif
		    RootMotion.FinalIK.AimIK aimIK9 = this.ik
		    RootMotion.FinalIK.IKSolverAim solver10 = aimIK9.solver

		    UnityEngine.Vector3 pivot3 = single8.pivot
		    System.Single single11 = pivot3.z
		    this.dir.z = single11
		    System.Boolean smoothTurnTowardsTarget2 = this.smoothTurnTowardsTarget
		    this.lastSmoothTowardsTarget = smoothTurnTowardsTarget2

		    INSN_183A38CED:

		    if (smoothTurnTowardsTarget2 == False)
                goto INSN_183A38EC6
            endif
		    RootMotion.FinalIK.AimIK aimIK10 = this.ik
		    RootMotion.FinalIK.IKSolverAim solver11 = aimIK10.solver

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
		    RootMotion.FinalIK.AimIK aimIK11 = this.ik
		    System.Single single13 = vector32.z
		    this.dir.z = single13
		    RootMotion.FinalIK.IKSolverAim solver12 = aimIK11.solver

		    UnityEngine.Vector3 pivot5 = local100.pivot
		    System.Single single14 = this.dir.z
		    System.Single single15 = pivot5.z
		    solver12.IKPosition.z = single15

		    INSN_183A38EC6:

		    UnityEngine.Vector3 pivot6 = single14.pivot
		    RootMotion.FinalIK.AimIK aimIK12 = this.ik
		    RootMotion.FinalIK.IKSolverAim solver13 = aimIK12.solver

		    UnityEngine.Vector3 normalized = aimIK12.normalized
		    System.Single single16 = normalized.z

		    System.Single magnitude = aimIK12.magnitude
		    System.Single minDistance = this.minDistance

		    System.Single single17 = UnityEngine.Mathf.Max(magnitude, minDistance) //(Single a, Single b)
		    RootMotion.FinalIK.AimIK aimIK13 = this.ik
		    RootMotion.FinalIK.IKSolverAim solver14 = aimIK13.solver
		    solver14.IKPosition.z = single16

		    this.RootRotation()

		    if (this.useAnimatedAimDirection == local5)
                goto INSN_183A390DA
            endif
		    RootMotion.FinalIK.AimIK aimIK14 = this.ik
		    RootMotion.FinalIK.IKSolverAim solver15 = aimIK14.solver
		    UnityEngine.Transform transform = solver15.transform

		    UnityEngine.Transform transform2 = aimIK14.transform

		    UnityEngine.Quaternion rotation = aimIK14.rotation
		    System.Single single18 = this.animatedAimDirection.z

		    UnityEngine.Vector3 vector33 = UnityEngine.Quaternion.op_Multiply()

		    UnityEngine.Vector3 vector34 = single18.InverseTransformVector()
		    System.Single single19 = vector34.z
		    solver15.axis.z = single19

		    INSN_183A390DA:
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.AimController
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

	Declaring Type: RootMotion.FinalIK.AimController
	System.Void ApplyMinDistance()

		UnityEngine.Vector3 pivot = this.pivot
		RootMotion.FinalIK.AimIK aimIK = this.ik
		RootMotion.FinalIK.IKSolverAim solver = aimIK.solver

		UnityEngine.Vector3 normalized = aimIK.normalized
		System.Single single = normalized.z

		System.Single magnitude = aimIK.magnitude
		System.Single minDistance = this.minDistance

		System.Single single2 = UnityEngine.Mathf.Max(magnitude, minDistance) //(Single a, Single b)
		RootMotion.FinalIK.AimIK aimIK2 = this.ik
		RootMotion.FinalIK.IKSolverAim solver2 = aimIK2.solver
		solver2.IKPosition.z = single
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.AimController
	System.Void RootRotation()
		RootMotion.FinalIK.AimIK aimIK = this.ik
		RootMotion.FinalIK.IKSolverAim solver = aimIK.solver
		System.Single turnToTargetMlp = this.turnToTargetMlp
		System.Single local5 = turnToTargetMlp * this.maxRootAngle
		System.Single iKPositionWeight = solver.IKPositionWeight

		System.Single single = UnityEngine.Mathf.Lerp(180, local5, iKPositionWeight) //(Single a, Single b, Single t)

		if (180 > single)
		    RootMotion.FinalIK.AimIK aimIK2 = this.ik

		    UnityEngine.Transform transform = aimIK2.transform

		    UnityEngine.Quaternion rotation = aimIK2.rotation

		    UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Inverse()
		    RootMotion.FinalIK.AimIK aimIK3 = this.ik
		    RootMotion.FinalIK.IKSolverAim solver2 = aimIK3.solver

		    UnityEngine.Vector3 pivot = solver2.pivot

		    UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		    System.Single local25 =  * 57.29578

		    if (local25 > single)

		        if (this.turningToTarget == False)

		            if (this.turnToTarget != False)

		                System.Collections.IEnumerator iEnumerator = this.TurnToTarget()

		                UnityEngine.Coroutine coroutine = base.StartCoroutine(iEnumerator) //(IEnumerator routine)
		            endif
                    

		            if (single <= local25)
                        goto INSN_183A39305
                    endif

		            if (this.turningToTarget != False)
                        goto INSN_183A39305
                    endif

		            if (this.turnToTarget == False)
                        goto INSN_183A39305
                    endif

		            System.Collections.IEnumerator iEnumerator2 = this.TurnToTarget()

		            UnityEngine.Coroutine coroutine2 = base.StartCoroutine(iEnumerator2) //(IEnumerator routine)

		            INSN_183A39305:
		            RootMotion.FinalIK.AimIK aimIK4 = this.ik

		            UnityEngine.Transform transform2 = aimIK4.transform
		            RootMotion.FinalIK.AimIK aimIK5 = this.ik

		            UnityEngine.Transform transform3 = aimIK5.transform

		            UnityEngine.Vector3 up = aimIK5.up

		            UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.AngleAxis()
		            RootMotion.FinalIK.AimIK aimIK6 = this.ik

		            UnityEngine.Transform transform4 = aimIK6.transform

		            UnityEngine.Quaternion rotation2 = aimIK6.rotation

		            UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.op_Multiply()

		            transform2.set_rotation()
		        endif
                
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.AimController
	System.Collections.IEnumerator TurnToTarget()
		RootMotion.FinalIK.AimController/<TurnToTarget>d__33 enumeratorInstance = new RootMotion.FinalIK.AimController/<TurnToTarget>d__33()
		ulong local3 = 0

		enumeratorInstance..ctor(local3) //(Int32 <>1__state)
		enumeratorInstance.<>4__this = this
		return enumeratorInstance
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.AimController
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
		this.turnToTargetTime = 0.2

		UnityEngine.Vector3 forward = UnityEngine.Vector3.forward
		System.Single single2 = forward.z
		this.animatedAimDirection.z = single2
		this.turnToTargetMlp = 1

		base..ctor()
		return


