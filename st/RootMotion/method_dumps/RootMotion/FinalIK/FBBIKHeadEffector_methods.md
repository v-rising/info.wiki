Type: FBBIKHeadEffector


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FBBIKHeadEffector
	System.Void Start()
		RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK = this.ik
		RootMotion.FinalIK.IKSolverFullBodyBiped solver = fullBodyBipedIK.solver
		RootMotion.FinalIK.IKSolver/UpdateDelegate updateDelegate = new RootMotion.FinalIK.IKSolver/UpdateDelegate()

		updateDelegate..ctor(this, {'OnPreRead' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		System.Delegate delegate = System.Delegate.Combine(updateDelegate, updateDelegate) //(Delegate a, Delegate b)
		ulong local7 = 0

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_183A502F8
            endif
		endif
        
		solver.OnPreRead = local7
		RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK2 = this.ik
		RootMotion.FinalIK.IKSolverFullBodyBiped solver2 = fullBodyBipedIK2.solver
		RootMotion.FinalIK.IKSolver/IterationDelegate iterationDelegate = new RootMotion.FinalIK.IKSolver/IterationDelegate()

		iterationDelegate..ctor(this, {'Iterate' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		System.Delegate delegate2 = System.Delegate.Combine(iterationDelegate, iterationDelegate) //(Delegate a, Delegate b)

		if (delegate2 == 0)
            goto INSN_183A50062
        endif

		if (delegate2 == 0)
            goto INSN_183A502EC
        endif

		INSN_183A50062:
		solver2.OnPreIteration = delegate2
		RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK3 = this.ik
		RootMotion.FinalIK.IKSolverFullBodyBiped solver3 = fullBodyBipedIK3.solver
		RootMotion.FinalIK.IKSolver/UpdateDelegate onPostUpdate = solver3.OnPostUpdate
		RootMotion.FinalIK.IKSolver/UpdateDelegate updateDelegate2 = new RootMotion.FinalIK.IKSolver/UpdateDelegate()

		updateDelegate2..ctor(this, {'OnPostUpdate' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		System.Delegate delegate3 = System.Delegate.Combine(onPostUpdate, updateDelegate2) //(Delegate a, Delegate b)

		if (delegate3 == 0)
            goto INSN_183A500E0
        endif

		if (delegate3 == 0)
            goto INSN_183A502E0
        endif

		INSN_183A500E0:
		solver3.OnPostUpdate = delegate3
		RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK4 = this.ik
		RootMotion.FinalIK.IKSolverFullBodyBiped solver4 = fullBodyBipedIK4.solver
		RootMotion.FinalIK.IKSolver/UpdateDelegate updateDelegate3 = new RootMotion.FinalIK.IKSolver/UpdateDelegate()

		updateDelegate3..ctor(this, {'OnStoreDefaultLocalState' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		System.Delegate delegate4 = System.Delegate.Combine(onPostUpdate, updateDelegate3) //(Delegate a, Delegate b)

		if (delegate4 == 0)
            goto INSN_183A50160
        endif

		if (delegate4 == 0)
            goto INSN_183A502D4
        endif

		INSN_183A50160:
		solver4.OnStoreDefaultLocalState = delegate4
		RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK5 = this.ik
		RootMotion.FinalIK.IKSolverFullBodyBiped solver5 = fullBodyBipedIK5.solver
		RootMotion.FinalIK.IKSolver/UpdateDelegate updateDelegate4 = new RootMotion.FinalIK.IKSolver/UpdateDelegate()

		updateDelegate4..ctor(this, {'OnFixTransforms' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		System.Delegate delegate5 = System.Delegate.Combine(onPostUpdate, updateDelegate4) //(Delegate a, Delegate b)

		if (delegate5 == 0)
            goto INSN_183A501DD
        endif

		if (delegate5 == 0)
            goto INSN_183A502CB
        endif

		INSN_183A501DD:
		solver5.OnFixTransforms = delegate5

		this.OnStoreDefaultLocalState()
		RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK6 = this.ik
		RootMotion.BipedReferences references = fullBodyBipedIK6.references
		UnityEngine.Transform root = references.root

		UnityEngine.Quaternion rotation = .rotation

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Inverse()
		RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK7 = this.ik
		RootMotion.BipedReferences references2 = fullBodyBipedIK7.references
		UnityEngine.Transform head = references2.head

		UnityEngine.Quaternion rotation2 = .rotation

		UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.op_Multiply()
		this.headRotationRelativeToRoot = constant74
		return
		throw new System.NullReferenceException()

		INSN_183A502F8:



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FBBIKHeadEffector
	System.Void OnStoreDefaultLocalState()
		RootMotion.FinalIK.FBBIKHeadEffector/BendBone[] bendBones = this.bendBones
		ulong local2 = 0
		System.Int32 length = bendBones.Length

		if (local2 < length)
		    RootMotion.FinalIK.FBBIKHeadEffector/BendBone bendBone = bendBones[local2]

		    if (bendBone != 0)

		        bendBone.StoreDefaultLocalState()
		    endif
            
		    local2 += 1
		endif
        
		UnityEngine.Transform[] cCDBones = this.CCDBones
		System.Int32 length2 = cCDBones.Length
		UnityEngine.Quaternion[] local8 = new UnityEngine.Quaternion[length2]
		this.ccdDefaultLocalRotations = local8
		UnityEngine.Transform[] cCDBones2 = this.CCDBones

		while (local2 < cCDBones2.Length)
		    UnityEngine.Transform transform = cCDBones2[local2]
		    ulong local12 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Inequality(transform, local12) //(Object x, Object y)

		    if (boolean != False)
		        UnityEngine.Transform[] cCDBones3 = this.CCDBones
		        UnityEngine.Quaternion[] ccdDefaultLocalRotations = this.ccdDefaultLocalRotations
		        UnityEngine.Transform transform2 = cCDBones3[local2]

		        UnityEngine.Quaternion localRotation = .localRotation
		        System.Int32 2 = 2
		         += 2
		        ccdDefaultLocalRotations.x = constant22
		    endif
            
		    UnityEngine.Transform[] cCDBones4 = this.CCDBones
		    local2 += 1
		endwhile
        
		RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK = this.ik
		RootMotion.BipedReferences references = fullBodyBipedIK.references
		UnityEngine.Transform head = references.head

		UnityEngine.Vector3 localPosition = .localPosition
		System.Single single = localPosition.z
		this.headLocalPosition.z = single
		RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK2 = this.ik
		RootMotion.BipedReferences references2 = fullBodyBipedIK2.references
		UnityEngine.Transform head2 = references2.head

		UnityEngine.Quaternion localRotation2 = .localRotation
		UnityEngine.Transform[] stretchBones = this.stretchBones
		this.headLocalRotation = constant33
		System.Int32 length3 = stretchBones.Length
		UnityEngine.Vector3[] local33 = new UnityEngine.Vector3[length3]
		this.stretchLocalPositions = local33
		UnityEngine.Transform[] stretchBones2 = this.stretchBones
		System.Int32 length4 = stretchBones2.Length
		UnityEngine.Quaternion[] local36 = new UnityEngine.Quaternion[length4]
		this.stretchLocalRotations = local36
		UnityEngine.Transform[] stretchBones3 = this.stretchBones

		while (local2 < stretchBones3.Length)
		    UnityEngine.Transform transform3 = stretchBones3[local2]
		    ulong local40 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(transform3, local40) //(Object x, Object y)

		    if (boolean2 != False)
		        UnityEngine.Transform[] stretchBones4 = this.stretchBones
		        UnityEngine.Vector3[] stretchLocalPositions = this.stretchLocalPositions
		        UnityEngine.Transform transform4 = stretchBones4[local2]

		        UnityEngine.Vector3 localPosition2 = .localPosition
		        System.Int32 0 = 0
		        System.Single single2 = localPosition2.z
		        stretchLocalPositions[1] = single2
		        UnityEngine.Transform[] stretchBones5 = this.stretchBones
		        UnityEngine.Quaternion[] stretchLocalRotations = this.stretchLocalRotations
		        UnityEngine.Transform transform5 = stretchBones5[local2]

		        UnityEngine.Quaternion localRotation3 = .localRotation
		        System.Int32 2 = 2
		         += 2
		        stretchLocalRotations.x = constant56
		    endif
            
		    UnityEngine.Transform[] stretchBones6 = this.stretchBones
		    local2 += 1

		    if (stretchBones6 == 0)
		    endwhile
            
		    goto INSN_183A4F295
            

		    INSN_183A4F295:
		    UnityEngine.Transform[] chestBones = this.chestBones
		    System.Int32 length5 = chestBones.Length
		    UnityEngine.Vector3[] local56 = new UnityEngine.Vector3[length5]
		    this.chestLocalPositions = local56
		    UnityEngine.Transform[] chestBones2 = this.chestBones
		    System.Int32 length6 = chestBones2.Length
		    UnityEngine.Quaternion[] local59 = new UnityEngine.Quaternion[length6]
		    this.chestLocalRotations = local59
		    UnityEngine.Transform[] chestBones3 = this.chestBones

		    while (local2 < chestBones3.Length)
		        UnityEngine.Transform transform6 = chestBones3[local2]
		        ulong local63 = 0

		        System.Boolean boolean3 = UnityEngine.Object.op_Inequality(transform6, local63) //(Object x, Object y)

		        if (boolean3 != False)
		            UnityEngine.Transform[] chestBones4 = this.chestBones
		            UnityEngine.Vector3[] chestLocalPositions = this.chestLocalPositions
		            UnityEngine.Transform transform7 = chestBones4[local2]

		            UnityEngine.Vector3 localPosition3 = .localPosition
		            System.Int32 0 = 0
		            System.Single single3 = localPosition3.z
		            chestLocalPositions[1] = single3
		            UnityEngine.Transform[] chestBones5 = this.chestBones
		            UnityEngine.Quaternion[] chestLocalRotations = this.chestLocalRotations
		            UnityEngine.Transform transform8 = chestBones5[local2]

		            UnityEngine.Quaternion localRotation4 = .localRotation
		            System.Int32 2 = 2
		             += 2
		            chestLocalRotations.x = constant82
		        endif
                
		        UnityEngine.Transform[] chestBones6 = this.chestBones
		        local2 += 1

		        if (chestBones6 == 0)
		        endwhile
                
		        goto INSN_183A4F440
                

		        INSN_183A4F440:
		        RootMotion.FinalIK.FBBIKHeadEffector/BendBone[] bendBones2 = this.bendBones
		        System.Int32 length7 = bendBones2.Length
		        this.bendBonesCount = length7
		        UnityEngine.Transform[] cCDBones5 = this.CCDBones
		        System.Int32 length8 = cCDBones5.Length
		        this.ccdBonesCount = length8
		        UnityEngine.Transform[] stretchBones7 = this.stretchBones
		        System.Int32 length9 = stretchBones7.Length
		        this.stretchBonesCount = length9
		        System.Int32 length10 = chestBones6.Length
		        this.chestBonesCount = length10
		        return
		        throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FBBIKHeadEffector
	System.Void OnFixTransforms()

		System.Boolean enabled = base.enabled

		if (enabled != False)
		    RootMotion.FinalIK.FBBIKHeadEffector/BendBone[] bendBones = this.bendBones
		    ulong local4 = 0
		    System.Int32 length = bendBones.Length

		    if (local4 < length)
		        RootMotion.FinalIK.FBBIKHeadEffector/BendBone bendBone = bendBones[local4]

		        if (bendBone != 0)

		            bendBone.FixTransforms()
		        endif
                
		        local4 += 1
		    endif
            
		    UnityEngine.Transform[] cCDBones = this.CCDBones

		    while (local4 < cCDBones.Length)
		        UnityEngine.Transform transform = cCDBones[local4]
		        ulong local11 = 0

		        System.Boolean boolean = UnityEngine.Object.op_Inequality(transform, local11) //(Object x, Object y)

		        if (boolean != False)
		            UnityEngine.Transform[] cCDBones2 = this.CCDBones
		            UnityEngine.Quaternion[] ccdDefaultLocalRotations = this.ccdDefaultLocalRotations
		            UnityEngine.Transform transform2 = cCDBones2[local4]
		            System.Int32 2 = 2
		             += 2

		            transform2.set_localRotation()
		        endif
                
		        UnityEngine.Transform[] cCDBones3 = this.CCDBones
		        local4 += 1
		    endwhile
            
		    RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK = this.ik
		    RootMotion.BipedReferences references = fullBodyBipedIK.references
		    UnityEngine.Transform head = references.head
		    System.Single single = this.headLocalPosition.z

		    head.set_localPosition()
		    RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK2 = this.ik
		    RootMotion.BipedReferences references2 = fullBodyBipedIK2.references
		    UnityEngine.Transform head2 = references2.head
		    UnityEngine.Quaternion headLocalRotation = this.headLocalRotation

		    head2.localRotation = headLocalRotation
		    UnityEngine.Transform[] stretchBones = this.stretchBones

		    while (local4 < stretchBones.Length)
		        UnityEngine.Transform transform3 = stretchBones[local4]
		        ulong local31 = 0

		        System.Boolean boolean2 = UnityEngine.Object.op_Inequality(transform3, local31) //(Object x, Object y)

		        if (boolean2 != False)
		            UnityEngine.Transform[] stretchBones2 = this.stretchBones
		            UnityEngine.Vector3[] stretchLocalPositions = this.stretchLocalPositions
		            UnityEngine.Transform transform4 = stretchBones2[local4]
		            System.Int32 0 = 0

		            transform4.set_localPosition()
		            UnityEngine.Transform[] stretchBones3 = this.stretchBones
		            UnityEngine.Quaternion[] stretchLocalRotations = this.stretchLocalRotations
		            System.Int32 2 = 2
		             += stretchLocalRotations
		            UnityEngine.Transform transform5 = stretchBones3[local4]

		            transform5.localRotation = headLocalRotation
		        endif
                
		        UnityEngine.Transform[] stretchBones4 = this.stretchBones
		        local4 += 1

		        if (stretchBones4 == 0)
		        endwhile
                
		        goto INSN_183A4E16E
                

		        INSN_183A4E16E:
		        UnityEngine.Transform[] chestBones = this.chestBones

		        while (local4 < chestBones.Length)
		            UnityEngine.Transform transform6 = chestBones[local4]
		            ulong local46 = 0

		            System.Boolean boolean3 = UnityEngine.Object.op_Inequality(transform6, local46) //(Object x, Object y)

		            if (boolean3 != False)
		                UnityEngine.Transform[] chestBones2 = this.chestBones
		                UnityEngine.Vector3[] chestLocalPositions = this.chestLocalPositions
		                UnityEngine.Transform transform7 = chestBones2[local4]
		                System.Int32 0 = 0

		                transform7.set_localPosition()
		                UnityEngine.Transform[] chestBones3 = this.chestBones
		                UnityEngine.Quaternion[] chestLocalRotations = this.chestLocalRotations
		                System.Int32 2 = 2
		                 += chestLocalRotations
		                UnityEngine.Transform transform8 = chestBones3[local4]

		                transform8.localRotation = headLocalRotation
		            endif
                    
		            UnityEngine.Transform[] chestBones4 = this.chestBones
		            local4 += 1

		            if (chestBones4 == 0)
		            endwhile
                    
		            goto INSN_183A4E2B0
                    

		            INSN_183A4E2B0:
		        endif
                
		        return
		        throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FBBIKHeadEffector
	System.Void OnPreRead()

		System.Boolean enabled = base.enabled

		if (enabled != False)

		    UnityEngine.GameObject gameObject = base.gameObject

		    System.Boolean activeInHierarchy = gameObject.activeInHierarchy

		    if (activeInHierarchy != False)
		        RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK = this.ik
		        RootMotion.FinalIK.IKSolverFullBodyBiped solver = fullBodyBipedIK.solver

		        if ( != 0)
		            System.Boolean handsPullBody = this.handsPullBody
		            solver.FABRIKPass = handsPullBody
		            RootMotion.FinalIK.FBBIKHeadEffector/BendBone[] bendBones = this.bendBones
		            System.Int32 length = bendBones.Length

		            if (this.bendBonesCount == length)
		                UnityEngine.Transform[] cCDBones = this.CCDBones
		                System.Int32 length2 = cCDBones.Length

		                if (this.ccdBonesCount == length2)
		                    UnityEngine.Transform[] stretchBones = this.stretchBones
		                    System.Int32 length3 = stretchBones.Length

		                    if (this.stretchBonesCount == length3)
		                        UnityEngine.Transform[] chestBones = this.chestBones
		                        System.Int32 length4 = chestBones.Length

		                        if (this.chestBonesCount == length4)
                                    goto INSN_183A4E6AB
                                endif
		                    endif
                            

		                    this.OnStoreDefaultLocalState()

		                    INSN_183A4E6AB:

		                    this.ChestDirection()

		                    this.SpineBend()

		                    this.CCDPass()

		                    UnityEngine.Transform transform = base.transform

		                    UnityEngine.Vector3 position = this.position
		                    RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK2 = this.ik
		                    RootMotion.BipedReferences references = fullBodyBipedIK2.references
		                    UnityEngine.Transform head = references.head

		                    UnityEngine.Vector3 position2 = this.position
		                    System.Single single = position2.z
		                    this.offset.z = single
		                    RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK3 = this.ik
		                    RootMotion.BipedReferences references2 = fullBodyBipedIK3.references
		                    UnityEngine.Transform leftUpperArm = references2.leftUpperArm

		                    UnityEngine.Vector3 position3 = this.position
		                    RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK4 = this.ik
		                    RootMotion.BipedReferences references3 = fullBodyBipedIK4.references
		                    UnityEngine.Transform rightUpperArm = references3.rightUpperArm

		                    UnityEngine.Vector3 position4 = this.position

		                    System.Single single2 = UnityEngine.Vector3.Distance()
		                    RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK5 = this.ik
		                    this.shoulderDist = single2
		                    RootMotion.BipedReferences references4 = fullBodyBipedIK5.references
		                    UnityEngine.Transform head2 = references4.head

		                    UnityEngine.Vector3 position5 = this.position
		                    RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK6 = this.ik
		                    RootMotion.BipedReferences references5 = fullBodyBipedIK6.references
		                    UnityEngine.Transform leftUpperArm2 = references5.leftUpperArm

		                    UnityEngine.Vector3 position6 = this.position

		                    System.Single single3 = UnityEngine.Vector3.Distance()
		                    RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK7 = this.ik
		                    this.leftShoulderDist = single3
		                    RootMotion.BipedReferences references6 = fullBodyBipedIK7.references
		                    UnityEngine.Transform head3 = references6.head

		                    UnityEngine.Vector3 position7 = this.position
		                    RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK8 = this.ik
		                    RootMotion.BipedReferences references7 = fullBodyBipedIK8.references
		                    UnityEngine.Transform rightUpperArm2 = references7.rightUpperArm

		                    UnityEngine.Vector3 position8 = this.position

		                    System.Single single4 = UnityEngine.Vector3.Distance()
		                    RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK9 = this.ik
		                    this.rightShoulderDist = single4
		                    RootMotion.FinalIK.IKSolverFullBodyBiped solver2 = fullBodyBipedIK9.solver
		                    UnityEngine.Transform rootNode = solver2.rootNode

		                    UnityEngine.Vector3 position9 = this.position
		                    RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK10 = this.ik
		                    RootMotion.BipedReferences references8 = fullBodyBipedIK10.references
		                    UnityEngine.Transform head4 = references8.head

		                    UnityEngine.Vector3 position10 = this.position
		                    System.Single single5 = position10.z
		                    this.headToBody.z = single5
		                    RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK11 = this.ik
		                    RootMotion.BipedReferences references9 = fullBodyBipedIK11.references
		                    UnityEngine.Transform leftThigh = references9.leftThigh

		                    UnityEngine.Vector3 position11 = this.position
		                    RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK12 = this.ik
		                    RootMotion.BipedReferences references10 = fullBodyBipedIK12.references
		                    UnityEngine.Transform head5 = references10.head

		                    UnityEngine.Vector3 position12 = this.position
		                    System.Single single6 = position12.z
		                    this.headToLeftThigh.z = single6
		                    RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK13 = this.ik
		                    RootMotion.BipedReferences references11 = fullBodyBipedIK13.references
		                    UnityEngine.Transform rightThigh = references11.rightThigh

		                    UnityEngine.Vector3 position13 = this.position
		                    RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK14 = this.ik
		                    RootMotion.BipedReferences references12 = fullBodyBipedIK14.references
		                    UnityEngine.Transform head6 = references12.head

		                    UnityEngine.Vector3 position14 = this.position
		                    System.Single single7 = position14.z
		                    this.headToRightThigh.z = single7
		                    RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK15 = this.ik
		                    RootMotion.BipedReferences references13 = fullBodyBipedIK15.references
		                    UnityEngine.Transform leftUpperArm3 = references13.leftUpperArm

		                    UnityEngine.Vector3 position15 = this.position
		                    System.Single single8 = this.offset.z
		                    System.Single single9 = position15.z
		                    this.leftShoulderPos.z = single9
		                    RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK16 = this.ik
		                    RootMotion.BipedReferences references14 = fullBodyBipedIK16.references
		                    UnityEngine.Transform rightUpperArm3 = references14.rightUpperArm

		                    UnityEngine.Vector3 position16 = single8.position
		                    System.Single single10 = this.offset.z
		                    System.Single single11 = position16.z
		                    this.rightShoulderPos.z = single11
		                    RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK17 = this.ik
		                    RootMotion.BipedReferences references15 = fullBodyBipedIK17.references
		                    UnityEngine.Transform head7 = references15.head

		                    UnityEngine.Vector3 position17 = single10.position
		                    RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK18 = this.ik
		                    RootMotion.BipedReferences references16 = fullBodyBipedIK18.references
		                    UnityEngine.Transform leftUpperArm4 = references16.leftUpperArm

		                    UnityEngine.Vector3 position18 = single10.position
		                    RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK19 = this.ik
		                    RootMotion.BipedReferences references17 = fullBodyBipedIK19.references
		                    UnityEngine.Transform rightUpperArm4 = references17.rightUpperArm

		                    UnityEngine.Vector3 position19 = single10.position
		                    RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK20 = this.ik
		                    RootMotion.BipedReferences references18 = fullBodyBipedIK20.references
		                    UnityEngine.Transform leftUpperArm5 = references18.leftUpperArm

		                    UnityEngine.Vector3 position20 = single10.position

		                    UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.LookRotation()
		                    RootMotion.FinalIK.IKSolver/UpdateDelegate onPostHeadEffectorFK = this.OnPostHeadEffectorFK
		                    this.chestRotation = constant71

		                    if (onPostHeadEffectorFK == 0)
                                goto INSN_183A4EEB4
                            endif

		                    onPostHeadEffectorFK.Invoke()
		                endif
                        
		            endif
                    
		            return
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FBBIKHeadEffector
	System.Void SpineBend()
		RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK = this.ik
		RootMotion.FinalIK.IKSolverFullBodyBiped solver = fullBodyBipedIK.solver
		System.Single iKPositionWeight = solver.IKPositionWeight
		ulong local4 = 0
		System.Single local5 = iKPositionWeight * this.bendWeight

		if (local4 < local5)
		    RootMotion.FinalIK.FBBIKHeadEffector/BendBone[] bendBones = this.bendBones

		    if (bendBones.Length != 0)

		        UnityEngine.Transform transform = base.transform

		        UnityEngine.Quaternion rotation = this.rotation
		        RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK2 = this.ik
		        RootMotion.BipedReferences references = fullBodyBipedIK2.references
		        UnityEngine.Transform root = references.root

		        UnityEngine.Quaternion rotation2 = this.rotation

		        UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.op_Multiply()

		        UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.Inverse()

		        UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.op_Multiply()
		        ulong local24 = 0
		        System.Int32 2 = 2

		        UnityEngine.Quaternion quaternion4 = RootMotion.QuaTools.ClampRotation()
		        RootMotion.FinalIK.FBBIKHeadEffector/BendBone[] bendBones2 = this.bendBones

		        while (local24 < bendBones2.Length)
		            RootMotion.FinalIK.FBBIKHeadEffector/BendBone bendBone = bendBones2[local24]
		            UnityEngine.Transform transform2 = bendBone.transform
		            ulong local30 = 0

		            System.Boolean boolean = UnityEngine.Object.op_Inequality(transform2, local30) //(Object x, Object y)

		            if (boolean != False)
		                RootMotion.FinalIK.FBBIKHeadEffector/BendBone[] bendBones3 = this.bendBones
		                RootMotion.FinalIK.FBBIKHeadEffector/BendBone bendBone2 = bendBones3[local24]
		                UnityEngine.Transform transform3 = bendBone2.transform

		                UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity
		                RootMotion.FinalIK.FBBIKHeadEffector/BendBone[] bendBones4 = this.bendBones
		                RootMotion.FinalIK.FBBIKHeadEffector/BendBone bendBone3 = bendBones4[local24]

		                UnityEngine.Quaternion quaternion5 = UnityEngine.Quaternion.Lerp()
		                RootMotion.FinalIK.FBBIKHeadEffector/BendBone[] bendBones5 = this.bendBones
		                RootMotion.FinalIK.FBBIKHeadEffector/BendBone bendBone4 = bendBones5[local24]
		                UnityEngine.Transform transform4 = bendBone4.transform

		                UnityEngine.Quaternion rotation3 = bendBone4.rotation

		                UnityEngine.Quaternion quaternion6 = UnityEngine.Quaternion.op_Multiply()

		                transform3.set_rotation()
		            endif
                    
		            RootMotion.FinalIK.FBBIKHeadEffector/BendBone[] bendBones6 = this.bendBones
		            local24 += 1
		        endwhile
                
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FBBIKHeadEffector
	System.Void CCDPass()
		RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK = this.ik
		RootMotion.FinalIK.IKSolverFullBodyBiped solver = fullBodyBipedIK.solver
		System.Single iKPositionWeight = solver.IKPositionWeight
		ulong local4 = 0
		System.Single local5 = iKPositionWeight * this.CCDWeight

		if (local4 < local5)
		    UnityEngine.Transform[] cCDBones = this.CCDBones
		    System.Int32 length = cCDBones.Length

		    if (length > -1)
		        ulong local8 = 0
		        RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK2 = this.ik
		        RootMotion.BipedReferences references = fullBodyBipedIK2.references
		        UnityEngine.Transform head = references.head

		        UnityEngine.Vector3 position = references.position
		        System.Single single = position.z
		        UnityEngine.Transform[] cCDBones2 = this.CCDBones
		        UnityEngine.Transform transform = cCDBones2[length]

		        UnityEngine.Vector3 position2 = references.position

		        UnityEngine.Transform transform2 = base.transform

		        UnityEngine.Vector3 position3 = this.position
		        System.Single single2 = position3.z
		        UnityEngine.Transform[] cCDBones3 = this.CCDBones
		        UnityEngine.Transform transform3 = cCDBones3[length]

		        UnityEngine.Vector3 position4 = this.position

		        UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.FromToRotation()
		        UnityEngine.Transform[] cCDBones4 = this.CCDBones
		        UnityEngine.Transform transform4 = cCDBones4[length]

		        UnityEngine.Quaternion rotation = this.rotation

		        UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.op_Multiply()
		        UnityEngine.Transform[] cCDBones5 = this.CCDBones
		        System.Int32 length2 = cCDBones5.Length
		        System.Single roll = this.roll
		        length2 -= length

		        System.Single single3 = UnityEngine.Mathf.Lerp()

		        UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity

		        [instruction error - managed method being called is null]

		        System.Boolean isEqualUsingDot = UnityEngine.Quaternion.IsEqualUsingDot(single3) //(Single dot)

		        if (isEqualUsingDot != False)
		        else
		            ulong local54 = 0

		            System.Single single4 = UnityEngine.Mathf.Min(local54, 1) //(Single a, Single b)
		        endif
                
		        roll = local57

		        System.Single single5 = UnityEngine.Mathf.Lerp(local4, single4, roll) //(Single a, Single b, Single t)
		        UnityEngine.Transform[] cCDBones6 = this.CCDBones
		        single3 = single5
		        UnityEngine.Transform transform5 = cCDBones6[length]

		        UnityEngine.Quaternion rotation2 = .rotation

		        UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.RotateTowards()

		        transform5.set_rotation()
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FBBIKHeadEffector
	System.Void Iterate(System.Int32 iteration)

		System.Boolean enabled = base.enabled

		if (enabled != False)

		    UnityEngine.GameObject gameObject = base.gameObject

		    System.Boolean activeInHierarchy = gameObject.activeInHierarchy

		    if (activeInHierarchy != False)
		        RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK = this.ik
		        RootMotion.FinalIK.IKSolverFullBodyBiped solver = fullBodyBipedIK.solver

		        if ( != 0)

		            UnityEngine.Transform transform = base.transform

		            UnityEngine.Vector3 position = this.position

		            UnityEngine.Transform transform2 = base.transform

		            UnityEngine.Vector3 position2 = this.position

		            UnityEngine.Vector3 normalized = this.normalized
		            System.Single single = normalized.z
		            this.leftShoulderPos.z = single

		            UnityEngine.Transform transform3 = base.transform

		            UnityEngine.Vector3 position3 = this.position

		            UnityEngine.Transform transform4 = base.transform

		            UnityEngine.Vector3 position4 = this.position

		            UnityEngine.Vector3 normalized2 = this.normalized
		            System.Single rightShoulderDist = this.rightShoulderDist
		            System.Single single2 = normalized2.z
		            local24 = rightShoulderDist
		              = rightShoulderDist * .
		            this.rightShoulderPos.z = single2
		            local24 = rightShoulderDist

		            System.Single magnitude = this.magnitude

		            if (transform4 != 0)

		                if (transform4 != 0)
		                    System.Single single3 = this.leftShoulderPos.z
		                    rightShoulderDist = local41
		                    this.leftShoulderPos.z = single3
		                    System.Single single4 = this.rightShoulderPos.z
		                    local24 = rightShoulderDist
		                    rightShoulderDist = local24
		                    this.rightShoulderPos.z = single4
		                endif
                        
		                RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK2 = this.ik
		                RootMotion.FinalIK.IKSolverFullBodyBiped solver2 = fullBodyBipedIK2.solver

		                RootMotion.FinalIK.IKEffector leftShoulderEffector = solver2.leftShoulderEffector
		                RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK3 = this.ik
		                RootMotion.FinalIK.IKSolverFullBodyBiped solver3 = fullBodyBipedIK3.solver

		                RootMotion.FinalIK.IKEffector leftShoulderEffector2 = solver3.leftShoulderEffector
		                System.Single single5 = leftShoulderEffector2.positionOffset.z
		                ulong local61 = 0
		                rightShoulderDist = local57

		                this.LerpSolverPosition()
		                RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK4 = this.ik
		                RootMotion.FinalIK.IKSolverFullBodyBiped solver4 = fullBodyBipedIK4.solver

		                RootMotion.FinalIK.IKEffector rightShoulderEffector = solver4.rightShoulderEffector
		                RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK5 = this.ik
		                RootMotion.FinalIK.IKSolverFullBodyBiped solver5 = fullBodyBipedIK5.solver

		                RootMotion.FinalIK.IKEffector rightShoulderEffector2 = solver5.rightShoulderEffector
		                System.Single single6 = rightShoulderEffector2.positionOffset.z
		                rightShoulderDist = local70

		                this.LerpSolverPosition()

		                UnityEngine.Transform transform5 = base.transform

		                UnityEngine.Vector3 position5 = this.position
		                System.Single single7 = this.leftShoulderPos.z
		                rightShoulderDist = magnitude
		                magnitude = rightShoulderDist
		                local79 = single7
		                rightShoulderDist = magnitude
		                local24 = magnitude
		                magnitude = rightShoulderDist

		                UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.LookRotation()

		                UnityEngine.Quaternion quaternion2 = RootMotion.QuaTools.FromToRotation()
		                System.Single single8 = this.headToBody.z

		                UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		                RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK6 = this.ik
		                RootMotion.FinalIK.IKSolverFullBodyBiped solver6 = fullBodyBipedIK6.solver

		                RootMotion.FinalIK.IKEffector bodyEffector = solver6.bodyEffector

		                UnityEngine.Transform transform6 = base.transform

		                UnityEngine.Vector3 position6 = this.position
		                RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK7 = this.ik
		                RootMotion.FinalIK.IKSolverFullBodyBiped solver7 = fullBodyBipedIK7.solver

		                RootMotion.FinalIK.IKEffector bodyEffector2 = solver7.bodyEffector
		                RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK8 = this.ik
		                RootMotion.FinalIK.IKSolverFullBodyBiped solver8 = fullBodyBipedIK8.solver
		                System.Single single9 = bodyEffector2.positionOffset.z

		                this.LerpSolverPosition()

		                UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity

		                UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.Lerp()
		                System.Single single10 = this.headToLeftThigh.z

		                UnityEngine.Vector3 vector32 = UnityEngine.Quaternion.op_Multiply()

		                UnityEngine.Vector3 vector33 = UnityEngine.Quaternion.op_Multiply()
		                RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK9 = this.ik
		                RootMotion.FinalIK.IKSolverFullBodyBiped solver9 = fullBodyBipedIK9.solver

		                RootMotion.FinalIK.IKEffector leftThighEffector = solver9.leftThighEffector

		                UnityEngine.Transform transform7 = base.transform

		                UnityEngine.Vector3 position7 = this.position
		                RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK10 = this.ik
		                RootMotion.FinalIK.IKSolverFullBodyBiped solver10 = fullBodyBipedIK10.solver

		                RootMotion.FinalIK.IKEffector bodyEffector3 = solver10.bodyEffector
		                RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK11 = this.ik
		                RootMotion.FinalIK.IKSolverFullBodyBiped solver11 = fullBodyBipedIK11.solver

		                RootMotion.FinalIK.IKEffector leftThighEffector2 = solver11.leftThighEffector
		                System.Single single11 = leftThighEffector2.positionOffset.z
		                local111 = local133

		                this.LerpSolverPosition()
		                RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK12 = this.ik
		                RootMotion.FinalIK.IKSolverFullBodyBiped solver12 = fullBodyBipedIK12.solver

		                RootMotion.FinalIK.IKEffector rightThighEffector = solver12.rightThighEffector

		                UnityEngine.Transform transform8 = base.transform

		                UnityEngine.Vector3 position8 = this.position
		                RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK13 = this.ik
		                RootMotion.FinalIK.IKSolverFullBodyBiped solver13 = fullBodyBipedIK13.solver

		                RootMotion.FinalIK.IKEffector bodyEffector4 = solver13.bodyEffector
		                RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK14 = this.ik
		                RootMotion.FinalIK.IKSolverFullBodyBiped solver14 = fullBodyBipedIK14.solver

		                RootMotion.FinalIK.IKEffector rightThighEffector2 = solver14.rightThighEffector
		                System.Single single12 = rightThighEffector2.positionOffset.z
		                local111 = local155

		                this.LerpSolverPosition()
		            endif
                    
		        endif
                
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FBBIKHeadEffector
	System.Void OnPostUpdate()

		System.Boolean enabled = base.enabled

		if (enabled != False)

		    UnityEngine.GameObject gameObject = base.gameObject

		    System.Boolean activeInHierarchy = gameObject.activeInHierarchy

		    if (activeInHierarchy != False)

		        this.PostStretching()
		        RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK = this.ik
		        RootMotion.BipedReferences references = fullBodyBipedIK.references
		        UnityEngine.Transform head = references.head

		        UnityEngine.Quaternion rotation = this.rotation

		        UnityEngine.Transform transform = base.transform

		        UnityEngine.Quaternion rotation2 = this.rotation

		        UnityEngine.Quaternion quaternion = RootMotion.QuaTools.FromToRotation()

		        UnityEngine.Quaternion quaternion2 = RootMotion.QuaTools.ClampRotation()
		        RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK2 = this.ik
		        RootMotion.BipedReferences references2 = fullBodyBipedIK2.references
		        UnityEngine.Transform head2 = references2.head

		        UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity
		        RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK3 = this.ik
		        RootMotion.FinalIK.IKSolverFullBodyBiped solver = fullBodyBipedIK3.solver
		        System.Single iKPositionWeight = solver.IKPositionWeight
		        System.Single local31 = iKPositionWeight * this.rotationWeight

		        UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.Lerp()
		        RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK4 = this.ik
		        RootMotion.BipedReferences references3 = fullBodyBipedIK4.references
		        UnityEngine.Transform head3 = references3.head

		        UnityEngine.Quaternion rotation3 = fullBodyBipedIK3.rotation

		        UnityEngine.Quaternion quaternion4 = UnityEngine.Quaternion.op_Multiply()

		        head2.set_rotation()
		    endif
            
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FBBIKHeadEffector
	System.Void ChestDirection()
		RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK = this.ik
		RootMotion.FinalIK.IKSolverFullBodyBiped solver = fullBodyBipedIK.solver
		System.Single iKPositionWeight = solver.IKPositionWeight
		ulong local4 = 0
		System.Single local5 = iKPositionWeight * this.chestDirectionWeight

		if (local4 < local5)
		    RootMotion.BipedReferences references = fullBodyBipedIK.references
		    UnityEngine.Transform root = references.root

		    UnityEngine.Vector3 forward = references.forward
		    ulong local11 = 0
		    System.Single single = forward.z

		    UnityEngine.Vector3 vector3 = RootMotion.V3Tools.ClampDirection()
		    System.Single single2 = vector3.z
		    this.chestDirection.z = single2

		    UnityEngine.Vector3 zero = UnityEngine.Vector3.zero

		    System.Boolean boolean = UnityEngine.Vector3.op_Equality()

		    if (boolean == False)
		        RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK2 = this.ik
		        RootMotion.BipedReferences references2 = fullBodyBipedIK2.references
		        UnityEngine.Transform root2 = references2.root

		        UnityEngine.Vector3 forward2 = references2.forward
		        System.Single single3 = this.chestDirection.z

		        UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.FromToRotation()

		        UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity
		        UnityEngine.Transform[] chestBones = this.chestBones

		        UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.Lerp()
		        UnityEngine.Transform[] chestBones2 = this.chestBones
		        System.Int32 length = chestBones2.Length

		        if (local11 < length)
		            UnityEngine.Transform transform = chestBones2[local11]

		            UnityEngine.Quaternion rotation = local11.rotation

		            UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.op_Multiply()

		            transform.set_rotation()
		            local11 += 1
		        endif
                
		        return
		        throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FBBIKHeadEffector
	System.Void PostStretching()
		RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK = this.ik
		RootMotion.FinalIK.IKSolverFullBodyBiped solver = fullBodyBipedIK.solver
		System.Single iKPositionWeight = solver.IKPositionWeight
		ulong local5 = 0
		System.Single local6 = iKPositionWeight * this.postStretchWeight

		if (local6 > local5)

		    UnityEngine.Transform transform = base.transform

		    UnityEngine.Vector3 position = this.position
		    RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK2 = this.ik
		    RootMotion.BipedReferences references = fullBodyBipedIK2.references
		    UnityEngine.Transform head = references.head

		    UnityEngine.Vector3 position2 = this.position

		    UnityEngine.Vector3 vector3 = UnityEngine.Vector3.ClampMagnitude()
		    System.Single stretchDamper = this.stretchDamper
		    ulong local24 = 0

		    System.Single single = UnityEngine.Mathf.Max(stretchDamper, local24) //(Single a, Single b)
		    this.stretchDamper = single

		    if (single > local5)

		        System.Single magnitude = this.magnitude
		        local18 = local6
		    endif
            
		    UnityEngine.Transform[] stretchBones = this.stretchBones
		    ulong local30 = 0

		    while (local30 < stretchBones.Length)
		        UnityEngine.Transform transform2 = stretchBones[local30]
		        ulong local33 = 0

		        System.Boolean boolean = UnityEngine.Object.op_Inequality(transform2, local33) //(Object x, Object y)

		        if (boolean != False)
		            UnityEngine.Transform[] stretchBones2 = this.stretchBones
		            UnityEngine.Transform transform3 = stretchBones2[local30]

		            UnityEngine.Vector3 position3 = transform2.position
		            UnityEngine.Transform[] stretchBones3 = this.stretchBones

		            transform3.set_position()
		        endif
                
		        UnityEngine.Transform[] stretchBones4 = this.stretchBones
		        local30 += 1
		    endwhile
            

		    if (this.fixHead == False)
                goto INSN_183A4F94E
            endif
		    RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK3 = this.ik
		    RootMotion.FinalIK.IKSolverFullBodyBiped solver2 = fullBodyBipedIK3.solver
		    System.Single iKPositionWeight2 = solver2.IKPositionWeight

		    if (iKPositionWeight2 <= local5)
                goto INSN_183A4F94E
            endif
		    RootMotion.BipedReferences references2 = fullBodyBipedIK3.references
		    UnityEngine.Transform head2 = references2.head

		    UnityEngine.Transform transform4 = base.transform

		    UnityEngine.Vector3 position4 = this.position
		    System.Single single2 = position4.z

		    head2.set_position()

		    INSN_183A4F94E:
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FBBIKHeadEffector
	System.Void LerpSolverPosition(RootMotion.FinalIK.IKEffector effector, UnityEngine.Vector3 position, System.Single weight, UnityEngine.Vector3 offset)
		RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK = this.ik
		RootMotion.FinalIK.IKSolverFullBodyBiped solver = fullBodyBipedIK.solver

		RootMotion.FinalIK.IKSolver/Node node = effector.GetNode(solver) //(IKSolverFullBody solver)
		RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK2 = this.ik
		RootMotion.FinalIK.IKSolverFullBodyBiped solver2 = fullBodyBipedIK2.solver

		RootMotion.FinalIK.IKSolver/Node node2 = effector.GetNode(solver2) //(IKSolverFullBody solver)
		System.Single single = position.z
		System.Single single2 = node2.solverPosition.z

		System.Single single3 = UnityEngine.Mathf.Clamp01(weight) //(Single value)
		weight = single3
		node.solverPosition.z = local13
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FBBIKHeadEffector
	System.Void Solve(UnityEngine.Vector3& pos1, UnityEngine.Vector3& pos2, System.Single nominalDistance)

		System.Single magnitude = this.magnitude
		System.Single single = pos1.z
		pos1.z = single
		System.Single single2 = pos2.z
		pos2.z = single2
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FBBIKHeadEffector
	System.Void OnDestroy()
		RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK = this.ik
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(fullBodyBipedIK, local3) //(Object x, Object y)

		if (boolean != False)
		    RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK2 = this.ik
		    RootMotion.FinalIK.IKSolverFullBodyBiped solver = fullBodyBipedIK2.solver
		    RootMotion.FinalIK.IKSolver/UpdateDelegate updateDelegate = new RootMotion.FinalIK.IKSolver/UpdateDelegate()

		    updateDelegate..ctor(this, {'OnPreRead' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    System.Delegate delegate = System.Delegate.Remove(updateDelegate, updateDelegate) //(Delegate source, Delegate value)
		    ulong local11 = 0

		    if (delegate != 0)

		        if (delegate == 0)
                    goto INSN_183A4DE20
                endif
		    endif
            
		    solver.OnPreRead = local11
		    RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK3 = this.ik
		    RootMotion.FinalIK.IKSolverFullBodyBiped solver2 = fullBodyBipedIK3.solver
		    RootMotion.FinalIK.IKSolver/IterationDelegate iterationDelegate = new RootMotion.FinalIK.IKSolver/IterationDelegate()

		    iterationDelegate..ctor(this, {'Iterate' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    System.Delegate delegate2 = System.Delegate.Remove(iterationDelegate, iterationDelegate) //(Delegate source, Delegate value)

		    if (delegate2 == 0)
                goto INSN_183A4DC49
            endif

		    if (delegate2 == 0)
                goto INSN_183A4DE14
            endif

		    INSN_183A4DC49:
		    solver2.OnPreIteration = delegate2
		    RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK4 = this.ik
		    RootMotion.FinalIK.IKSolverFullBodyBiped solver3 = fullBodyBipedIK4.solver
		    RootMotion.FinalIK.IKSolver/UpdateDelegate onPostUpdate = solver3.OnPostUpdate
		    RootMotion.FinalIK.IKSolver/UpdateDelegate updateDelegate2 = new RootMotion.FinalIK.IKSolver/UpdateDelegate()

		    updateDelegate2..ctor(this, {'OnPostUpdate' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    System.Delegate delegate3 = System.Delegate.Remove(onPostUpdate, updateDelegate2) //(Delegate source, Delegate value)

		    if (delegate3 == 0)
                goto INSN_183A4DCC7
            endif

		    if (delegate3 == 0)
                goto INSN_183A4DE08
            endif

		    INSN_183A4DCC7:
		    solver3.OnPostUpdate = delegate3
		    RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK5 = this.ik
		    RootMotion.FinalIK.IKSolverFullBodyBiped solver4 = fullBodyBipedIK5.solver
		    RootMotion.FinalIK.IKSolver/UpdateDelegate updateDelegate3 = new RootMotion.FinalIK.IKSolver/UpdateDelegate()

		    updateDelegate3..ctor(this, {'OnStoreDefaultLocalState' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    System.Delegate delegate4 = System.Delegate.Remove(onPostUpdate, updateDelegate3) //(Delegate source, Delegate value)

		    if (delegate4 == 0)
                goto INSN_183A4DD47
            endif

		    if (delegate4 == 0)
                goto INSN_183A4DDFC
            endif

		    INSN_183A4DD47:
		    solver4.OnStoreDefaultLocalState = delegate4
		    RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK6 = this.ik
		    RootMotion.FinalIK.IKSolverFullBodyBiped solver5 = fullBodyBipedIK6.solver
		    RootMotion.FinalIK.IKSolver/UpdateDelegate onFixTransforms = solver5.OnFixTransforms
		    RootMotion.FinalIK.IKSolver/UpdateDelegate updateDelegate4 = new RootMotion.FinalIK.IKSolver/UpdateDelegate()

		    updateDelegate4..ctor(this, {'OnFixTransforms' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    System.Delegate delegate5 = System.Delegate.Remove(onFixTransforms, updateDelegate4) //(Delegate source, Delegate value)

		    if (delegate5 == 0)
                goto INSN_183A4DDBD
            endif

		    if (delegate5 == 0)
                goto INSN_183A4DDF3
            endif

		    INSN_183A4DDBD:
		    solver5.OnFixTransforms = delegate5
		endif
        
		return
		throw new System.NullReferenceException()

		INSN_183A4DE20:



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FBBIKHeadEffector
	System.Void .ctor()
		this.positionWeight = 1
		ulong local1 = 0
		this.bodyWeight = 0.8
		this.thighWeight = 0.8
		this.handsPullBody = True
		this.bodyClampWeight = 0.5
		this.headClampWeight = 0.5
		this.bendWeight = 1
		RootMotion.FinalIK.FBBIKHeadEffector/BendBone[] local2 = new RootMotion.FinalIK.FBBIKHeadEffector/BendBone[local1]
		this.bendBones = local2
		this.CCDWeight = 1
		ulong local3 = 0
		this.damper = 500
		UnityEngine.Transform[] local4 = new UnityEngine.Transform[local3]
		this.CCDBones = local4
		this.postStretchWeight = 1
		ulong local5 = 0
		this.maxStretch = 0.1
		UnityEngine.Transform[] local6 = new UnityEngine.Transform[local5]
		this.stretchBones = local6

		UnityEngine.Vector3 forward = UnityEngine.Vector3.forward
		ulong local9 = 0
		System.Single single = forward.z
		this.chestDirection.z = single
		this.chestDirectionWeight = 1
		UnityEngine.Transform[] local11 = new UnityEngine.Transform[local9]
		this.chestBones = local11
		ulong local12 = 0
		UnityEngine.Quaternion[] local13 = new UnityEngine.Quaternion[local12]
		this.ccdDefaultLocalRotations = local13
		ulong local14 = 0
		UnityEngine.Vector3[] local15 = new UnityEngine.Vector3[local14]
		this.stretchLocalPositions = local15
		ulong local16 = 0
		UnityEngine.Quaternion[] local17 = new UnityEngine.Quaternion[local16]
		this.stretchLocalRotations = local17
		ulong local18 = 0
		UnityEngine.Vector3[] local19 = new UnityEngine.Vector3[local18]
		this.chestLocalPositions = local19
		ulong local20 = 0
		UnityEngine.Quaternion[] local21 = new UnityEngine.Quaternion[local20]
		this.chestLocalRotations = local21

		base..ctor()
		return


