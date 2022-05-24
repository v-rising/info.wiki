Type: TwistRelaxer


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.TwistRelaxer
	System.Void Relax()
		ulong local1 = 0

		if (local1 < this.weight)

		    UnityEngine.Transform transform = base.transform

		    UnityEngine.Quaternion rotation = this.rotation
		    System.Single single = this.twistAxis.z

		    UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()

		    UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.AngleAxis()

		    UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.op_Multiply()
		    UnityEngine.Transform parent = this.parent

		    UnityEngine.Quaternion rotation2 = single.rotation

		    UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.op_Multiply()
		    System.Single single2 = this.axisRelativeToParentDefault.z

		    UnityEngine.Vector3 vector32 = UnityEngine.Quaternion.op_Multiply()
		    UnityEngine.Transform child = this.child

		    UnityEngine.Quaternion rotation3 = single2.rotation

		    UnityEngine.Quaternion quaternion4 = UnityEngine.Quaternion.op_Multiply()
		    System.Single single3 = this.axisRelativeToChildDefault.z

		    UnityEngine.Vector3 vector33 = UnityEngine.Quaternion.op_Multiply()

		    UnityEngine.Vector3 vector34 = UnityEngine.Vector3.Slerp()

		    UnityEngine.Vector3 vector35 = UnityEngine.Quaternion.op_Multiply()

		    UnityEngine.Vector3 vector36 = UnityEngine.Quaternion.op_Multiply()

		    UnityEngine.Quaternion quaternion5 = UnityEngine.Quaternion.LookRotation()

		    UnityEngine.Quaternion quaternion6 = UnityEngine.Quaternion.Inverse()

		    UnityEngine.Vector3 vector37 = UnityEngine.Quaternion.op_Multiply()
		    UnityEngine.Transform child2 = this.child

		    UnityEngine.Quaternion rotation4 = single3.rotation
		    ulong local55 = 0

		    UnityEngine.Transform transform2 = base.transform
		    System.Single single4 = this.twistAxis.z

		    UnityEngine.Vector3 vector38 = UnityEngine.Quaternion.op_Multiply()
		    System.Single local62 =  * 57.29578
		    local7 = local62

		    UnityEngine.Quaternion quaternion7 = UnityEngine.Quaternion.AngleAxis(local62, local55) //(Single angle, Vector3 axis)

		    UnityEngine.Quaternion quaternion8 = UnityEngine.Quaternion.op_Multiply()

		    transform2.rotation = local55
		    UnityEngine.Transform child3 = this.child

		    child3.rotation = local55
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.TwistRelaxer
	System.Void Start()

		System.Boolean boolean = UnityEngine.Object.op_Equality()

		if (boolean != False)

		    UnityEngine.Transform transform = base.transform

		    UnityEngine.Transform parent = transform.parent
		    this.parent = parent
		endif
        
		UnityEngine.Transform child = this.child
		ulong local10 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Equality(child, local10) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_184FF7DD9
        endif

		UnityEngine.Transform transform2 = base.transform

		System.Int32 childCount = transform2.childCount

		if (childCount == 0)
            goto INSN_184FF7D2F
        endif

		UnityEngine.Transform transform3 = base.transform
		ulong local19 = 0

		UnityEngine.Transform child2 = transform3.GetChild(local19) //(Int32 index)
		this.child = child2

		INSN_184FF7D2F:

		UnityEngine.Transform[] componentsInChildren = .GetComponentsInChildren<UnityEngine.Transform>()
		System.Int32 length = componentsInChildren.Length

		if (1 >= length)
            goto INSN_184FF7DD5
        endif
		UnityEngine.Transform transform4 = componentsInChildren[]

		UnityEngine.Transform transform5 = base.transform

		System.Boolean boolean3 = UnityEngine.Object.op_Inequality(transform4, transform5) //(Object x, Object y)

		if (boolean3 != False)
            goto INSN_184FF7DBA
        endif
		 += 1

		INSN_184FF7DBA:
		UnityEngine.Transform transform6 = componentsInChildren[]
		this.child = transform6

		INSN_184FF7DD5:

		INSN_184FF7DD9:

		UnityEngine.Transform transform7 = base.transform
		UnityEngine.Transform child3 = this.child

		UnityEngine.Vector3 position = this.position

		UnityEngine.Transform transform8 = base.transform

		UnityEngine.Vector3 position2 = this.position

		UnityEngine.Vector3 vector3 = this.InverseTransformDirection()
		System.Single single = vector3.z
		this.twistAxis.z = single
		this.axis.z = single

		UnityEngine.Transform transform9 = base.transform

		UnityEngine.Quaternion rotation = this.rotation
		System.Single single2 = this.axis.z

		UnityEngine.Vector3 vector32 = UnityEngine.Quaternion.op_Multiply()
		System.Single single3 = vector32.z

		UnityEngine.Quaternion rotation2 = single2.rotation

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Inverse()

		UnityEngine.Vector3 vector33 = UnityEngine.Quaternion.op_Multiply()
		UnityEngine.Transform child4 = this.child
		System.Single single4 = vector33.z
		this.axisRelativeToParentDefault.z = single4

		UnityEngine.Quaternion rotation3 = single2.rotation

		UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.Inverse()

		UnityEngine.Vector3 vector34 = UnityEngine.Quaternion.op_Multiply()
		RootMotion.FinalIK.IK iK = this.ik
		System.Single single5 = vector34.z
		this.axisRelativeToChildDefault.z = single5
		ulong local71 = 0

		System.Boolean boolean4 = UnityEngine.Object.op_Inequality(iK, local71) //(Object x, Object y)

		if (boolean4 == False)
            goto INSN_184FF80A0
        endif
		RootMotion.FinalIK.IK iK2 = this.ik

		RootMotion.FinalIK.IKSolver iKSolver = iK2.GetIKSolver()
		RootMotion.FinalIK.IKSolver/UpdateDelegate updateDelegate = new RootMotion.FinalIK.IKSolver/UpdateDelegate()

		updateDelegate..ctor(this, {'OnPostUpdate' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		System.Delegate delegate = System.Delegate.Combine()

		if (delegate == 0)
            goto INSN_184FF8095
        endif

		if (delegate == 0)
            goto INSN_184FF80F1
        endif

		INSN_184FF8095:
		iKSolver.OnPostUpdate = delegate

		INSN_184FF80A0:
		return
		throw new System.NullReferenceException()

		INSN_184FF80F1:



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.TwistRelaxer
	System.Void OnPostUpdate()
		RootMotion.FinalIK.IK iK = this.ik
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(iK, local3) //(Object x, Object y)

		if (boolean != False)

		    this.Relax()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.TwistRelaxer
	System.Void LateUpdate()
		RootMotion.FinalIK.IK iK = this.ik
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(iK, local3) //(Object x, Object y)

		if (boolean != False)

		    this.Relax()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.TwistRelaxer
	System.Void OnDestroy()
		RootMotion.FinalIK.IK iK = this.ik
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(iK, local3) //(Object x, Object y)

		if (boolean != False)
		    RootMotion.FinalIK.IK iK2 = this.ik

		    RootMotion.FinalIK.IKSolver iKSolver = iK2.GetIKSolver()
		    RootMotion.FinalIK.IKSolver/UpdateDelegate onPostUpdate = iKSolver.OnPostUpdate
		    RootMotion.FinalIK.IKSolver/UpdateDelegate updateDelegate = new RootMotion.FinalIK.IKSolver/UpdateDelegate()

		    updateDelegate..ctor(this, {'OnPostUpdate' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    System.Delegate delegate = System.Delegate.Remove(onPostUpdate, updateDelegate) //(Delegate source, Delegate value)
		    ulong local12 = 0

		    if (delegate != 0)

		        if (delegate == 0)
                    goto INSN_184FF775E
                endif
		    endif
            
		    iKSolver.OnPostUpdate = local12
		endif
        
		return
		throw new System.NullReferenceException()

		INSN_184FF775E:



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.TwistRelaxer
	System.Void .ctor()
		this.weight = 1
		this.parentChildCrossfade = 0.5

		UnityEngine.Vector3 right = UnityEngine.Vector3.right
		System.Single single = right.z
		this.twistAxis.z = single

		UnityEngine.Vector3 forward = UnityEngine.Vector3.forward
		System.Single single2 = forward.z
		this.axis.z = single2

		base..ctor()
		return


