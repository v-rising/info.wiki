Type: VRIKRootController


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.VRIKRootController
	UnityEngine.Vector3 get_pelvisTargetRight()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.VRIKRootController
	System.Void set_pelvisTargetRight(UnityEngine.Vector3 value)
		System.Single single = value.z
		this.<pelvisTargetRight>k__BackingField.z = single
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.VRIKRootController
	System.Void Awake()

		RootMotion.FinalIK.VRIK component = base.GetComponent<RootMotion.FinalIK.VRIK>()
		this.ik = component
		RootMotion.FinalIK.VRIK vRIK = this.ik
		RootMotion.FinalIK.IKSolverVR solver = vRIK.solver
		RootMotion.FinalIK.IKSolver/UpdateDelegate onPreUpdate = solver.OnPreUpdate
		RootMotion.FinalIK.IKSolver/UpdateDelegate updateDelegate = new RootMotion.FinalIK.IKSolver/UpdateDelegate()
		updateDelegate.method_ptr = OnPreUpdate
		updateDelegate.method = OnPreUpdate
		updateDelegate.m_target = this

		System.Delegate delegate = System.Delegate.Combine(onPreUpdate, updateDelegate) //(Delegate a, Delegate b)
		ulong local8 = 0

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_185112503
            endif
		endif
        
		solver.OnPreUpdate = local8

		this.Calibrate()
		return
		throw new System.NullReferenceException()

		INSN_185112503:



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.VRIKRootController
	System.Void Calibrate()
		RootMotion.FinalIK.VRIK vRIK = this.ik
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(vRIK, local3) //(Object x, Object y)

		if (boolean == False)
		    RootMotion.FinalIK.VRIK vRIK2 = this.ik
		    RootMotion.FinalIK.IKSolverVR solver = vRIK2.solver
		    RootMotion.FinalIK.IKSolverVR/Spine spine = solver.spine
		    UnityEngine.Transform pelvisTarget = spine.pelvisTarget
		    this.pelvisTarget = pelvisTarget
		    RootMotion.FinalIK.VRIK vRIK3 = this.ik
		    RootMotion.FinalIK.IKSolverVR solver2 = vRIK3.solver
		    RootMotion.FinalIK.IKSolverVR/Leg leftLeg = solver2.leftLeg
		    UnityEngine.Transform target = leftLeg.target
		    this.leftFootTarget = target
		    RootMotion.FinalIK.VRIK vRIK4 = this.ik
		    RootMotion.FinalIK.IKSolverVR solver3 = vRIK4.solver
		    RootMotion.FinalIK.IKSolverVR/Leg rightLeg = solver3.rightLeg
		    UnityEngine.Transform target2 = rightLeg.target
		    this.rightFootTarget = target2
		    UnityEngine.Transform pelvisTarget2 = this.pelvisTarget
		    ulong local19 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(pelvisTarget2, local19) //(Object x, Object y)

		    if (boolean2 != False)
		        UnityEngine.Transform pelvisTarget3 = this.pelvisTarget

		        UnityEngine.Quaternion rotation = .rotation

		        UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Inverse()
		        RootMotion.FinalIK.VRIK vRIK5 = this.ik
		        RootMotion.FinalIK.VRIK/References references = vRIK5.references
		        UnityEngine.Transform root = references.root

		        UnityEngine.Vector3 right = .right
		        System.Single single = right.z

		        UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		        System.Single single2 = vector3.z
		        this.<pelvisTargetRight>k__BackingField.z = single2
		    endif
            
		    return
		endif
        

		UnityEngine.Transform transform = base.transform

		UnityEngine.Debug.LogError("No VRIK found on VRIKRootController's GameObject.", transform) //(Object message, Object context)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.VRIKRootController
	System.Void Calibrate(RootMotion.FinalIK.VRIKCalibrator/CalibrationData data)
		RootMotion.FinalIK.VRIK vRIK = this.ik
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(vRIK, local4) //(Object x, Object y)

		if (boolean == False)
		    RootMotion.FinalIK.VRIK vRIK2 = this.ik
		    RootMotion.FinalIK.IKSolverVR solver = vRIK2.solver
		    RootMotion.FinalIK.IKSolverVR/Spine spine = solver.spine
		    UnityEngine.Transform pelvisTarget = spine.pelvisTarget
		    this.pelvisTarget = pelvisTarget
		    RootMotion.FinalIK.VRIK vRIK3 = this.ik
		    RootMotion.FinalIK.IKSolverVR solver2 = vRIK3.solver
		    RootMotion.FinalIK.IKSolverVR/Leg leftLeg = solver2.leftLeg
		    UnityEngine.Transform target = leftLeg.target
		    this.leftFootTarget = target
		    RootMotion.FinalIK.VRIK vRIK4 = this.ik
		    RootMotion.FinalIK.IKSolverVR solver3 = vRIK4.solver
		    RootMotion.FinalIK.IKSolverVR/Leg rightLeg = solver3.rightLeg
		    UnityEngine.Transform target2 = rightLeg.target
		    this.rightFootTarget = target2
		    UnityEngine.Transform pelvisTarget2 = this.pelvisTarget
		    ulong local20 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(pelvisTarget2, local20) //(Object x, Object y)

		    if (boolean2 == False)
                goto INSN_1851126D4
            endif
		    System.Single single = data.pelvisTargetRight.z
		    this.<pelvisTargetRight>k__BackingField.z = single
		    return
		endif
        

		UnityEngine.Transform transform = base.transform

		UnityEngine.Debug.LogError("No VRIK found on VRIKRootController's GameObject.", transform) //(Object message, Object context)

		INSN_1851126D4:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.VRIKRootController
	System.Void OnPreUpdate()
		ulong local1 = 0

		System.Boolean enabled = base.enabled

		if (enabled != False)
		    UnityEngine.Transform pelvisTarget = this.pelvisTarget
		    ulong local5 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Inequality(pelvisTarget, local5) //(Object x, Object y)

		    if (boolean != False)
                goto INSN_185112C9E
            endif
		    UnityEngine.Transform leftFootTarget = this.leftFootTarget
		    ulong local9 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(leftFootTarget, local9) //(Object x, Object y)

		    if (boolean2 != False)
		        UnityEngine.Transform rightFootTarget = this.rightFootTarget
		        ulong local13 = 0

		        System.Boolean boolean3 = UnityEngine.Object.op_Inequality(rightFootTarget, local13) //(Object x, Object y)

		        if (boolean3 != False)
		            RootMotion.FinalIK.VRIK vRIK = this.ik
		            RootMotion.FinalIK.VRIK/References references = vRIK.references
		            UnityEngine.Transform leftFootTarget2 = this.leftFootTarget
		            UnityEngine.Transform root = references.root

		            UnityEngine.Vector3 position = references.position
		            UnityEngine.Transform rightFootTarget2 = this.rightFootTarget

		            UnityEngine.Vector3 position2 = references.position
		            ulong local25 = 0

		            System.Single single = UnityEngine.Mathf.Clamp01(0.5) //(Single value)

		            root.position = local25
		        endif
                
		    endif
            
		    return

		    INSN_185112C9E:
		      = enabled.
		    System.IntPtr m_CachedPtr = this.m_CachedPtr

		    UnityEngine.Vector3 position3 = this.position
		    System.Single single2 = position3.z
		      = single2.
		      = single2.

		    UnityEngine.Vector3 position4 = this.position

		    UnityEngine.Vector3 position5 = this.position

		    m_CachedPtr.position = local1

		    UnityEngine.Quaternion rotation = m_CachedPtr.rotation

		    UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		    System.Single single3 = vector3.z
		      = vector3.
		      = vector3.

		    UnityEngine.Vector3 up = m_CachedPtr.up

		    UnityEngine.Vector3 vector32 = UnityEngine.Vector3.Cross()
		    System.Single single4 = vector32.z
		      = single4.
		      = single4.

		    UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.LookRotation()

		    single3.rotation = local1
		      = single3.
		      = quaternion.

		    UnityEngine.Vector3 position6 = single3.position
		    ulong local58 = 0

		    UnityEngine.Vector3 position7 = single3.position
		      = single3.
		      = single3.
		    ulong local60 = 0
		    System.Single single5 = position7.z
		      = local58.

		    System.Single single6 = UnityEngine.Mathf.Clamp01()

		    single3.position = local60
		      = single3.
		      = single5.

		    UnityEngine.Quaternion rotation2 = single3.rotation

		    UnityEngine.Quaternion rotation3 = single3.rotation
		      = single3.
		      = single3.
		      = single3.

		    UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.Slerp()

		    single3.set_rotation()
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.VRIKRootController
	System.Void OnDestroy()
		RootMotion.FinalIK.VRIK vRIK = this.ik
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(vRIK, local3) //(Object x, Object y)

		if (boolean != False)
		    RootMotion.FinalIK.VRIK vRIK2 = this.ik
		    RootMotion.FinalIK.IKSolverVR solver = vRIK2.solver
		    RootMotion.FinalIK.IKSolver/UpdateDelegate onPreUpdate = solver.OnPreUpdate
		    RootMotion.FinalIK.IKSolver/UpdateDelegate updateDelegate = new RootMotion.FinalIK.IKSolver/UpdateDelegate()
		    updateDelegate.method_ptr = OnPreUpdate
		    updateDelegate.method = OnPreUpdate
		    updateDelegate.m_target = this

		    System.Delegate delegate = System.Delegate.Remove(onPreUpdate, updateDelegate) //(Delegate source, Delegate value)
		    ulong local11 = 0

		    if (delegate != 0)

		        if (delegate == 0)
                    goto INSN_185112A90
                endif
		    endif
            
		    solver.OnPreUpdate = local11
		endif
        
		return
		throw new System.NullReferenceException()

		INSN_185112A90:



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.VRIKRootController
	System.Void .ctor()

		base..ctor()
		return


