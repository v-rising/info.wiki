Type: FBBIKArmBending


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FBBIKArmBending
	System.Void LateUpdate()
		RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK = this.ik
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(fullBodyBipedIK, local3) //(Object x, Object y)

		if (boolean == False)

		    if (this.initiated == boolean)
		        RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK2 = this.ik
		        RootMotion.FinalIK.IKSolverFullBodyBiped solver = fullBodyBipedIK2.solver
		        RootMotion.FinalIK.IKSolver/UpdateDelegate onPostUpdate = solver.OnPostUpdate
		        RootMotion.FinalIK.IKSolver/UpdateDelegate updateDelegate = new RootMotion.FinalIK.IKSolver/UpdateDelegate()

		        updateDelegate..ctor(this, {'OnPostFBBIK' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		        System.Delegate delegate = System.Delegate.Combine(onPostUpdate, updateDelegate) //(Delegate a, Delegate b)
		        ulong local12 = 0

		        if (delegate != 0)

		            if (delegate == 0)
                        goto INSN_183A4C135
                    endif
		        endif
                
		        solver.OnPostUpdate = local12
		        this.initiated = True
		    endif
            
		    RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK3 = this.ik
		    RootMotion.FinalIK.IKSolverFullBodyBiped solver2 = fullBodyBipedIK3.solver

		    RootMotion.FinalIK.IKEffector leftHandEffector = solver2.leftHandEffector
		    UnityEngine.Transform target = leftHandEffector.target
		    ulong local19 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(target, local19) //(Object x, Object y)

		    if (boolean2 == False)
                goto INSN_183A4BE76
            endif

		    UnityEngine.Vector3 left = UnityEngine.Vector3.left
		    RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK4 = this.ik
		    RootMotion.FinalIK.IKSolverFullBodyBiped solver3 = fullBodyBipedIK4.solver

		    RootMotion.FinalIK.FBIKChain leftArmChain = solver3.leftArmChain
		    RootMotion.FinalIK.IKConstraintBend bendConstraint = leftArmChain.bendConstraint
		    RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK5 = this.ik
		    RootMotion.FinalIK.IKSolverFullBodyBiped solver4 = fullBodyBipedIK5.solver

		    RootMotion.FinalIK.IKEffector leftHandEffector2 = solver4.leftHandEffector
		    UnityEngine.Transform target2 = leftHandEffector2.target

		    UnityEngine.Quaternion rotation = solver4.rotation

		    UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		    RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK6 = this.ik
		    RootMotion.FinalIK.IKSolverFullBodyBiped solver5 = fullBodyBipedIK6.solver

		    RootMotion.FinalIK.IKEffector leftHandEffector3 = solver5.leftHandEffector
		    UnityEngine.Transform target3 = leftHandEffector3.target

		    UnityEngine.Quaternion rotation2 = solver5.rotation
		    System.Single single = this.bendDirectionOffsetLeft.z

		    UnityEngine.Vector3 vector32 = UnityEngine.Quaternion.op_Multiply()
		    RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK7 = this.ik

		    UnityEngine.Transform transform = fullBodyBipedIK7.transform

		    UnityEngine.Quaternion rotation3 = fullBodyBipedIK7.rotation
		    System.Single single2 = this.characterSpaceBendOffsetLeft.z

		    UnityEngine.Vector3 vector33 = UnityEngine.Quaternion.op_Multiply()
		    System.Single single3 = vector33.z
		    bendConstraint.direction.z = single3
		    RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK8 = this.ik
		    RootMotion.FinalIK.IKSolverFullBodyBiped solver6 = fullBodyBipedIK8.solver

		    RootMotion.FinalIK.FBIKChain leftArmChain2 = solver6.leftArmChain
		    RootMotion.FinalIK.IKConstraintBend bendConstraint2 = leftArmChain2.bendConstraint
		    bendConstraint2.weight = 1

		    INSN_183A4BE76:
		    RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK9 = this.ik
		    RootMotion.FinalIK.IKSolverFullBodyBiped solver7 = fullBodyBipedIK9.solver

		    RootMotion.FinalIK.IKEffector rightHandEffector = solver7.rightHandEffector
		    UnityEngine.Transform target4 = rightHandEffector.target
		    ulong local70 = 0

		    System.Boolean boolean3 = UnityEngine.Object.op_Inequality(target4, local70) //(Object x, Object y)

		    if (boolean3 == False)
                goto INSN_183A4C0F7
            endif

		    UnityEngine.Vector3 right = UnityEngine.Vector3.right
		    RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK10 = this.ik
		    RootMotion.FinalIK.IKSolverFullBodyBiped solver8 = fullBodyBipedIK10.solver

		    RootMotion.FinalIK.FBIKChain rightArmChain = solver8.rightArmChain
		    RootMotion.FinalIK.IKConstraintBend bendConstraint3 = rightArmChain.bendConstraint
		    RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK11 = this.ik
		    RootMotion.FinalIK.IKSolverFullBodyBiped solver9 = fullBodyBipedIK11.solver

		    RootMotion.FinalIK.IKEffector rightHandEffector2 = solver9.rightHandEffector
		    UnityEngine.Transform target5 = rightHandEffector2.target

		    UnityEngine.Quaternion rotation4 = solver9.rotation

		    UnityEngine.Vector3 vector34 = UnityEngine.Quaternion.op_Multiply()
		    RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK12 = this.ik
		    RootMotion.FinalIK.IKSolverFullBodyBiped solver10 = fullBodyBipedIK12.solver

		    RootMotion.FinalIK.IKEffector rightHandEffector3 = solver10.rightHandEffector
		    UnityEngine.Transform target6 = rightHandEffector3.target

		    UnityEngine.Quaternion rotation5 = solver10.rotation
		    System.Single single4 = this.bendDirectionOffsetRight.z

		    UnityEngine.Vector3 vector35 = UnityEngine.Quaternion.op_Multiply()
		    RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK13 = this.ik

		    UnityEngine.Transform transform2 = fullBodyBipedIK13.transform

		    UnityEngine.Quaternion rotation6 = fullBodyBipedIK13.rotation
		    System.Single single5 = this.characterSpaceBendOffsetRight.z

		    UnityEngine.Vector3 vector36 = UnityEngine.Quaternion.op_Multiply()
		    System.Single single6 = vector36.z
		    bendConstraint3.direction.z = single6
		    RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK14 = this.ik
		    RootMotion.FinalIK.IKSolverFullBodyBiped solver11 = fullBodyBipedIK14.solver

		    RootMotion.FinalIK.FBIKChain rightArmChain2 = solver11.rightArmChain
		    RootMotion.FinalIK.IKConstraintBend bendConstraint4 = rightArmChain2.bendConstraint
		    bendConstraint4.weight = 1

		    INSN_183A4C0F7:
		endif
        
		return
		throw new System.NullReferenceException()

		INSN_183A4C135:



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FBBIKArmBending
	System.Void OnPostFBBIK()
		RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK = this.ik
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(fullBodyBipedIK, local3) //(Object x, Object y)

		if (boolean == False)
		    RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK2 = this.ik
		    RootMotion.FinalIK.IKSolverFullBodyBiped solver = fullBodyBipedIK2.solver

		    RootMotion.FinalIK.IKEffector leftHandEffector = solver.leftHandEffector
		    UnityEngine.Transform target = leftHandEffector.target
		    ulong local11 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(target, local11) //(Object x, Object y)

		    if (boolean2 != False)
		        RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK3 = this.ik
		        RootMotion.BipedReferences references = fullBodyBipedIK3.references
		        UnityEngine.Transform leftHand = references.leftHand
		        RootMotion.FinalIK.IKSolverFullBodyBiped solver2 = fullBodyBipedIK3.solver

		        RootMotion.FinalIK.IKEffector leftHandEffector2 = solver2.leftHandEffector
		        UnityEngine.Transform target2 = leftHandEffector2.target

		        UnityEngine.Quaternion rotation = .rotation

		        leftHand.set_rotation()
		    endif
            
		    RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK4 = this.ik
		    RootMotion.FinalIK.IKSolverFullBodyBiped solver3 = fullBodyBipedIK4.solver

		    RootMotion.FinalIK.IKEffector rightHandEffector = solver3.rightHandEffector
		    UnityEngine.Transform target3 = rightHandEffector.target
		    ulong local30 = 0

		    System.Boolean boolean3 = UnityEngine.Object.op_Inequality(target3, local30) //(Object x, Object y)

		    if (boolean3 == False)
                goto INSN_183A4C46C
            endif
		    RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK5 = this.ik
		    RootMotion.BipedReferences references2 = fullBodyBipedIK5.references
		    UnityEngine.Transform rightHand = references2.rightHand
		    RootMotion.FinalIK.IKSolverFullBodyBiped solver4 = fullBodyBipedIK5.solver

		    RootMotion.FinalIK.IKEffector rightHandEffector2 = solver4.rightHandEffector
		    UnityEngine.Transform target4 = rightHandEffector2.target

		    UnityEngine.Quaternion rotation2 = .rotation

		    rightHand.set_rotation()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FBBIKArmBending
	System.Void OnDestroy()
		RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK = this.ik
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(fullBodyBipedIK, local3) //(Object x, Object y)

		if (boolean != False)
		    RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK2 = this.ik
		    RootMotion.FinalIK.IKSolverFullBodyBiped solver = fullBodyBipedIK2.solver
		    RootMotion.FinalIK.IKSolver/UpdateDelegate onPostUpdate = solver.OnPostUpdate
		    RootMotion.FinalIK.IKSolver/UpdateDelegate updateDelegate = new RootMotion.FinalIK.IKSolver/UpdateDelegate()

		    updateDelegate..ctor(this, {'OnPostFBBIK' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    System.Delegate delegate = System.Delegate.Remove(onPostUpdate, updateDelegate) //(Delegate source, Delegate value)
		    ulong local12 = 0

		    if (delegate != 0)

		        if (delegate == 0)
                    goto INSN_183A4C260
                endif
		    endif
            
		    solver.OnPostUpdate = local12
		endif
        
		return
		throw new System.NullReferenceException()

		INSN_183A4C260:



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FBBIKArmBending
	System.Void .ctor()

		base..ctor()
		return


