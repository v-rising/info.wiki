Type: RagdollUtility


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RagdollUtility
	System.Void EnableRagdoll()
		RootMotion.FinalIK.RagdollUtility/Rigidbone[] rigidbones = this.rigidbones
		RootMotion.FinalIK.RagdollUtility/Rigidbone local2 = rigidbones[0]
		UnityEngine.Rigidbody rigidbody = local2.r

		System.Boolean isKinematic = rigidbody.isKinematic

		if (isKinematic == False)
		    UnityEngine.Animator animator = this.animator

		    System.Boolean enabled = animator.enabled

		    if (enabled == False)
                goto INSN_183879B67
            endif
		endif
        

		base.StopAllCoroutines()
		this.enableRagdollFlag = True

		INSN_183879B67:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RagdollUtility
	System.Void DisableRagdoll()
		RootMotion.FinalIK.RagdollUtility/Rigidbone[] rigidbones = this.rigidbones
		RootMotion.FinalIK.RagdollUtility/Rigidbone local2 = rigidbones[0]
		UnityEngine.Rigidbody rigidbody = local2.r

		System.Boolean isKinematic = rigidbody.isKinematic

		if (isKinematic == False)
		    UnityEngine.Animator animator = this.animator

		    System.Boolean enabled = animator.enabled

		    if (enabled == False)
		        RootMotion.FinalIK.RagdollUtility/Child[] children = this.children
		        ulong local10 = 0
		        System.Int32 length = children.Length

		        if (local10 < length)
		            RootMotion.FinalIK.RagdollUtility/Child child = children[local10]

		            child.StoreLocalState()
		            local10 += 1
		        endif
                

		        base.StopAllCoroutines()
		        RootMotion.FinalIK.RagdollUtility/<DisableRagdollSmooth>d__21 enumeratorInstance = new RootMotion.FinalIK.RagdollUtility/<DisableRagdollSmooth>d__21()
		        ulong local17 = 0

		        enumeratorInstance..ctor(local17) //(Int32 <>1__state)
		        enumeratorInstance.<>4__this = this

		        UnityEngine.Coroutine coroutine = base.StartCoroutine(enumeratorInstance) //(IEnumerator routine)
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RagdollUtility
	System.Void Start()

		UnityEngine.Animator component = base.GetComponent<UnityEngine.Animator>()
		this.animator = component

		RootMotion.FinalIK.IK[] componentsInChildren = base.GetComponentsInChildren<RootMotion.FinalIK.IK>()
		this.allIKComponents = componentsInChildren
		RootMotion.FinalIK.IK[] allIKComponents = this.allIKComponents
		System.Int32 length = allIKComponents.Length
		System.Boolean[] local5 = new System.Boolean[length]
		this.disabledIKComponents = local5
		RootMotion.FinalIK.IK[] allIKComponents2 = this.allIKComponents
		System.Int32 length2 = allIKComponents2.Length
		System.Boolean[] local8 = new System.Boolean[length2]
		this.fixTransforms = local8
		RootMotion.FinalIK.IK iK = this.ik
		ulong local11 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(iK, local11) //(Object x, Object y)
		ulong local13 = 0

		if (boolean != False)
		    RootMotion.FinalIK.IK iK2 = this.ik

		    RootMotion.FinalIK.IKSolver iKSolver = iK2.GetIKSolver()
		    RootMotion.FinalIK.IKSolver/UpdateDelegate updateDelegate = new RootMotion.FinalIK.IKSolver/UpdateDelegate()

		    updateDelegate..ctor(this, {'AfterLastIK' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    System.Delegate delegate = System.Delegate.Combine(updateDelegate, updateDelegate) //(Delegate a, Delegate b)

		    if (delegate != 0)

		        if (delegate == 0)
                    goto INSN_18387A81B
                endif
		    endif
            
		    iKSolver.OnPostUpdate = local13
		endif
        

		UnityEngine.Rigidbody[] componentsInChildren2 = base.GetComponentsInChildren<UnityEngine.Rigidbody>()
		UnityEngine.Rigidbody local21 = componentsInChildren2[0]

		UnityEngine.GameObject gameObject = local21.gameObject

		UnityEngine.GameObject gameObject2 = base.gameObject

		System.Boolean boolean2 = UnityEngine.Object.op_Equality(gameObject, gameObject2) //(Object x, Object y)
		System.Int32 length3 = componentsInChildren2.Length

		if (boolean2 == False)
            goto INSN_18387A626
        endif

		INSN_18387A626:
		RootMotion.FinalIK.RagdollUtility/Rigidbone[] local30 = new RootMotion.FinalIK.RagdollUtility/Rigidbone[length3]
		this.rigidbones = local30
		RootMotion.FinalIK.RagdollUtility/Rigidbone[] rigidbones = this.rigidbones

		while (local13 < rigidbones.Length)
		    System.Int32 0 = 0
		    UnityEngine.Rigidbody rigidbody = componentsInChildren2[]
		    RootMotion.FinalIK.RagdollUtility/Rigidbone rigidbone = new RootMotion.FinalIK.RagdollUtility/Rigidbone()

		    rigidbone..ctor(rigidbody) //(Rigidbody r)

		    if (rigidbone != 0)

		        if (rigidbone == 0)
                    goto INSN_18387A82D
                endif
		    endif
            
		    local13 += 4
		    rigidbone. = rigidbone
		    RootMotion.FinalIK.RagdollUtility/Rigidbone[] rigidbones2 = this.rigidbones
		    local13 += 1
		endwhile
        

		UnityEngine.Transform[] componentsInChildren3 = base.GetComponentsInChildren<UnityEngine.Transform>()
		System.Int32 length4 = componentsInChildren3.Length
		RootMotion.FinalIK.RagdollUtility/Child[] local38 = new RootMotion.FinalIK.RagdollUtility/Child[length4]
		this.children = local38
		RootMotion.FinalIK.RagdollUtility/Child[] children = this.children

		if (local13 < children.Length)
		    System.Int32 1 = 1
		    UnityEngine.Transform transform = componentsInChildren3[]
		    RootMotion.FinalIK.RagdollUtility/Child child = new RootMotion.FinalIK.RagdollUtility/Child()

		    child..ctor(transform) //(Transform transform)

		    if (child != 0)

		        if (child == 0)
                    goto INSN_18387A85D
                endif
		    endif
            
		    children[0] = child
		    RootMotion.FinalIK.RagdollUtility/Child[] children2 = this.children
		    local13 += 1

		    if (children2 == 0)
		    endwhile
            
		    goto INSN_18387A7E5
            
		else
		    return
		    throw new System.IndexOutOfRangeException()

		    INSN_18387A81B:

		    INSN_18387A82D:

		    INSN_18387A85D:



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RagdollUtility
	System.Collections.IEnumerator DisableRagdollSmooth()
		RootMotion.FinalIK.RagdollUtility/<DisableRagdollSmooth>d__21 enumeratorInstance = new RootMotion.FinalIK.RagdollUtility/<DisableRagdollSmooth>d__21()
		ulong local3 = 0

		enumeratorInstance..ctor(local3) //(Int32 <>1__state)
		enumeratorInstance.<>4__this = this
		return enumeratorInstance
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RagdollUtility
	System.Void Update()
		RootMotion.FinalIK.RagdollUtility/Rigidbone[] rigidbones = this.rigidbones
		RootMotion.FinalIK.RagdollUtility/Rigidbone local2 = rigidbones[0]
		UnityEngine.Rigidbody rigidbody = local2.r

		System.Boolean isKinematic = rigidbody.isKinematic

		if (isKinematic == False)
		    UnityEngine.Animator animator = this.animator

		    System.Boolean enabled = animator.enabled

		    if (enabled == False)
		        RootMotion.FinalIK.IK[] allIKComponents = this.allIKComponents
		        ulong local10 = 0

		        if (this.applyIkOnRagdoll != local10)

		            while (local10 < allIKComponents.Length)
		                System.Boolean[] disabledIKComponents = this.disabledIKComponents

		                if ( == local10)
		                    local10 += 1
		                endwhile
                        
		                goto INSN_18387ABBE
                        

		                while (local10 < allIKComponents.Length)
		                    System.Boolean[] disabledIKComponents2 = this.disabledIKComponents

		                    if ( != local10)
		                        RootMotion.FinalIK.IK iK = allIKComponents[local10]

		                        iK.enabled = True
		                    endif
                            
		                    local10 += 1

		                    if (allIKComponents == 0)
		                    endwhile
                            
		                    goto INSN_18387AA37
                            

		                    INSN_18387AA37:

		                    while (local10 < allIKComponents.Length)
		                        System.Boolean[] disabledIKComponents3 = this.disabledIKComponents
		                        local10 += 1
		                        local10. = 0
		                        RootMotion.FinalIK.IK[] allIKComponents2 = this.allIKComponents

		                        if (allIKComponents2 == 0)
		                        endwhile
                                
		                        goto INSN_18387ABBE
                                
		                    endif
                            

		                    while (local10 < allIKComponents.Length)
		                        RootMotion.FinalIK.IK iK2 = allIKComponents[local10]

		                        System.Boolean enabled2 = iK2.enabled

		                        if (enabled2 != False)
                                    goto INSN_18387AAE1
                                endif
		                        RootMotion.FinalIK.IK[] allIKComponents3 = this.allIKComponents
		                        local10 += 1

		                        if (allIKComponents3 == 0)
		                        endwhile
                                
		                        goto INSN_18387AB2F
                                

		                        INSN_18387AAE1:
		                        RootMotion.FinalIK.IK[] allIKComponents4 = this.allIKComponents

		                        while (local10 < allIKComponents4.Length)
		                            System.Boolean[] disabledIKComponents4 = this.disabledIKComponents
		                            local10 += 1
		                            local10. = local10
		                            RootMotion.FinalIK.IK[] allIKComponents5 = this.allIKComponents

		                            if (allIKComponents5 == 0)
		                            endwhile
                                    
		                            goto INSN_18387AB2F
                                    

		                            INSN_18387AB2F:

		                            while (local10 < allIKComponents5.Length)
		                                RootMotion.FinalIK.IK iK3 = allIKComponents5[local10]

		                                System.Boolean enabled3 = iK3.enabled

		                                if (enabled3 != False)
		                                    RootMotion.FinalIK.IK[] allIKComponents6 = this.allIKComponents
		                                    RootMotion.FinalIK.IK iK4 = allIKComponents6[local10]
		                                    ulong local31 = 0

		                                    iK4.enabled = local31
		                                    System.Boolean[] disabledIKComponents5 = this.disabledIKComponents
		                                    local10. = 1
		                                endif
                                        
		                                RootMotion.FinalIK.IK[] allIKComponents7 = this.allIKComponents
		                                local10 += 1

		                                if (allIKComponents7 == 0)
		                                endwhile
                                        
		                                goto INSN_18387ABBE
                                        
		                            endif
                                    
		                            return
		                            throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RagdollUtility
	System.Void FixedUpdate()
		RootMotion.FinalIK.RagdollUtility/Rigidbone[] rigidbones = this.rigidbones
		RootMotion.FinalIK.RagdollUtility/Rigidbone local2 = rigidbones[0]
		UnityEngine.Rigidbody rigidbody = local2.r

		System.Boolean isKinematic = rigidbody.isKinematic

		if (isKinematic == False)
		    UnityEngine.Animator animator = this.animator

		    System.Boolean enabled = animator.enabled

		    if (enabled == False)

		        if (this.applyIkOnRagdoll != enabled)

		            this.FixTransforms(1) //(Single weight)
		        endif
                
		        this.fixedFrame = True
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RagdollUtility
	System.Void LateUpdate()
		UnityEngine.Animator animator = this.animator

		UnityEngine.AnimatorUpdateMode updateMode = animator.updateMode

		if (updateMode == 1)
		    UnityEngine.Animator animator2 = this.animator

		    UnityEngine.AnimatorUpdateMode updateMode2 = animator2.updateMode

		    if (updateMode2 != 1)
                goto INSN_183879D75
            endif

		    if (this.fixedFrame == False)
                goto INSN_183879D75
            endif
		endif
        
		RootMotion.FinalIK.RagdollUtility/Rigidbone[] rigidbones = this.rigidbones
		RootMotion.FinalIK.RagdollUtility/Rigidbone local8 = rigidbones[0]
		UnityEngine.Rigidbody rigidbody = local8.r

		System.Boolean isKinematic = rigidbody.isKinematic

		if (isKinematic != False)
            goto INSN_183879D65
        endif
		UnityEngine.Animator animator3 = this.animator

		System.Boolean enabled = animator3.enabled

		if (enabled != False)
            goto INSN_183879D65
        endif
		RootMotion.FinalIK.RagdollUtility/Child[] children = this.children
		ulong local16 = 0
		System.Int32 length = children.Length

		if (local16 >= length)
            goto INSN_183879D75
        endif
		RootMotion.FinalIK.RagdollUtility/Child child = children[local16]

		child.StoreLocalState()
		local16 += 1

		INSN_183879D65:
		System.Single ragdollWeight = this.ragdollWeight

		this.FixTransforms(ragdollWeight) //(Single weight)

		INSN_183879D75:
		this.fixedFrame = False

		System.Boolean ikUsed = this.ikUsed

		if (ikUsed != False)
            goto INSN_183879D91
        endif

		this.OnFinalPose()

		INSN_183879D91:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RagdollUtility
	System.Void AfterLastIK()

		System.Boolean ikUsed = this.ikUsed

		if (ikUsed != False)

		    this.OnFinalPose()
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RagdollUtility
	System.Void AfterAnimation()
		RootMotion.FinalIK.RagdollUtility/Rigidbone[] rigidbones = this.rigidbones
		RootMotion.FinalIK.RagdollUtility/Rigidbone local2 = rigidbones[0]
		UnityEngine.Rigidbody rigidbody = local2.r

		System.Boolean isKinematic = rigidbody.isKinematic

		if (isKinematic == False)
		    UnityEngine.Animator animator = this.animator

		    System.Boolean enabled = animator.enabled

		    if (enabled == False)
		        RootMotion.FinalIK.RagdollUtility/Child[] children = this.children
		        ulong local10 = 0
		        System.Int32 length = children.Length

		        if (local10 >= length)
                    goto INSN_1838798E7
                endif
		        RootMotion.FinalIK.RagdollUtility/Child child = children[local10]

		        child.StoreLocalState()
		        local10 += 1
		    endif
            
		    System.Single ragdollWeight = this.ragdollWeight

		    this.FixTransforms(ragdollWeight) //(Single weight)

		    INSN_1838798E7:
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RagdollUtility
	System.Void OnFinalPose()
		RootMotion.FinalIK.RagdollUtility/Rigidbone[] rigidbones = this.rigidbones
		RootMotion.FinalIK.RagdollUtility/Rigidbone local2 = rigidbones[0]
		UnityEngine.Rigidbody rigidbody = local2.r

		System.Boolean isKinematic = rigidbody.isKinematic

		if (isKinematic == False)
		    UnityEngine.Animator animator = this.animator

		    System.Boolean enabled = animator.enabled

		    if (enabled == False)
                goto INSN_183879F8C
            endif
		endif
        
		RootMotion.FinalIK.RagdollUtility/Rigidbone[] rigidbones2 = this.rigidbones
		ulong local10 = 0
		System.Int32 length = rigidbones2.Length

		if (local10 >= length)
            goto INSN_183879F8C
        endif
		RootMotion.FinalIK.RagdollUtility/Rigidbone rigidbone = rigidbones2[local10]

		rigidbone.RecordVelocity()
		local10 += 1

		INSN_183879F8C:

		if (this.enableRagdollFlag == False)
            goto INSN_183879F9C
        endif

		this.RagdollEnabler()

		INSN_183879F9C:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RagdollUtility
	System.Void RagdollEnabler()
		RootMotion.FinalIK.RagdollUtility/Child[] children = this.children
		ulong local2 = 0
		ulong local3 = 0
		System.Int32 length = children.Length

		if (local2 < length)
		    RootMotion.FinalIK.RagdollUtility/Child child = children[local3]

		    child.StoreLocalState()
		    local3 += 1
		endif
        
		RootMotion.FinalIK.IK[] allIKComponents = this.allIKComponents
		ulong local8 = 0
		ulong local9 = 0

		while (local9 < allIKComponents.Length)
		    System.Boolean[] disabledIKComponents = this.disabledIKComponents
		    local8 += 1
		    local9 = local8
		    local8. = 0
		    RootMotion.FinalIK.IK[] allIKComponents2 = this.allIKComponents
		endwhile
        

		if (this.applyIkOnRagdoll != False)
            goto INSN_18387A139
        endif
		ulong local12 = 0
		ulong local13 = 0

		while (local13 < allIKComponents2.Length)
		    RootMotion.FinalIK.IK iK = allIKComponents2[local12]

		    System.Boolean enabled = iK.enabled

		    if (enabled != False)
		        RootMotion.FinalIK.IK[] allIKComponents3 = this.allIKComponents
		        RootMotion.FinalIK.IK iK2 = allIKComponents3[local12]
		        ulong local20 = 0

		        iK2.enabled = local20
		        System.Boolean[] disabledIKComponents2 = this.disabledIKComponents
		        local12. = 1
		    endif
            
		    RootMotion.FinalIK.IK[] allIKComponents4 = this.allIKComponents
		    local12 += 1
		    local13 = local12

		    if (allIKComponents4 == 0)
		    endwhile
            
		    goto INSN_18387A139
            

		    INSN_18387A139:
		    UnityEngine.Animator animator = this.animator

		    UnityEngine.AnimatorUpdateMode updateMode = animator.updateMode
		    UnityEngine.Animator animator2 = this.animator
		    this.animatorUpdateMode = updateMode
		    System.Int32 1 = 1

		    animator2.updateMode = 1
		    UnityEngine.Animator animator3 = this.animator
		    ulong local30 = 0

		    animator3.enabled = local30
		    RootMotion.FinalIK.RagdollUtility/Rigidbone[] rigidbones = this.rigidbones
		    ulong local32 = 0
		    ulong local33 = 0

		    while (local32 < rigidbones.Length)
		        RootMotion.FinalIK.RagdollUtility/Rigidbone rigidbone = rigidbones[local33]
		        System.Single applyAngularVelocity = this.applyAngularVelocity
		        System.Single applyVelocity = this.applyVelocity

		        rigidbone.WakeUp(applyVelocity, applyAngularVelocity) //(Single velocityWeight, Single angularVelocityWeight)
		        RootMotion.FinalIK.RagdollUtility/Rigidbone[] rigidbones2 = this.rigidbones
		        local33 += 1
		        local32 = local33

		        if (rigidbones2 == 0)
		        endwhile
                
		        goto INSN_18387A1E3
                

		        INSN_18387A1E3:
		        System.Boolean[] fixTransforms = this.fixTransforms
		        ulong local40 = 0
		        ulong local41 = 0

		        while (local41 < fixTransforms.Length)
		            RootMotion.FinalIK.IK[] allIKComponents5 = this.allIKComponents
		            local41 = local40
		            RootMotion.FinalIK.IK iK3 = allIKComponents5[local40]
		            System.Boolean fixTransforms2 = iK3.fixTransforms
		            local40. = fixTransforms2
		            RootMotion.FinalIK.IK[] allIKComponents6 = this.allIKComponents
		            RootMotion.FinalIK.IK iK4 = allIKComponents6[local40]
		            iK4.fixTransforms = False
		            local40 += 1
		            System.Boolean[] fixTransforms3 = this.fixTransforms
		            local41 = local40

		            if (fixTransforms3 == 0)
		            endwhile
                    
		            goto INSN_18387A26B
                    

		            INSN_18387A26B:
		            this.ragdollWeight = 1
		            this.enableRagdollFlag = False
		            return
		            throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RagdollUtility
	System.Boolean get_isRagdoll()
		RootMotion.FinalIK.RagdollUtility/Rigidbone[] rigidbones = this.rigidbones
		RootMotion.FinalIK.RagdollUtility/Rigidbone local2 = rigidbones[0]
		UnityEngine.Rigidbody rigidbody = local2.r

		System.Boolean isKinematic = rigidbody.isKinematic

		if (isKinematic != False)
		    ulong local6 = 0
		    return local6
		endif
        
		UnityEngine.Animator animator = this.animator

		System.Boolean enabled = animator.enabled
		System.Boolean local10 = enabled == False
		return local10
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RagdollUtility
	System.Void RecordVelocities()
		RootMotion.FinalIK.RagdollUtility/Rigidbone[] rigidbones = this.rigidbones
		ulong local2 = 0
		System.Int32 length = rigidbones.Length

		if (local2 < length)
		    RootMotion.FinalIK.RagdollUtility/Rigidbone rigidbone = rigidbones[local2]

		    rigidbone.RecordVelocity()
		    local2 += 1
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RagdollUtility
	System.Boolean get_ikUsed()
		RootMotion.FinalIK.IK iK = this.ik
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(iK, local3) //(Object x, Object y)

		if (boolean == False)
		    RootMotion.FinalIK.IK iK2 = this.ik

		    System.Boolean enabled = iK2.enabled
		    ulong local8 = 0

		    if (enabled != False)
		        RootMotion.FinalIK.IK iK3 = this.ik

		        RootMotion.FinalIK.IKSolver iKSolver = iK3.GetIKSolver()
		        System.Single iKPositionWeight = iKSolver.IKPositionWeight

		        if (iKPositionWeight > local8)
                    goto INSN_18387AE90
                endif
		    endif
            
		    RootMotion.FinalIK.IK[] allIKComponents = this.allIKComponents
		    ulong local13 = 0
		    System.Int32 length = allIKComponents.Length

		    if (local13 >= length)
                goto INSN_18387AE94
            endif
		    RootMotion.FinalIK.IK iK4 = allIKComponents[local13]

		    System.Boolean enabled2 = iK4.enabled

		    if (enabled2 == False)
                goto INSN_18387AE8A
            endif

		    RootMotion.FinalIK.IKSolver iKSolver2 = iK4.GetIKSolver()
		    System.Single iKPositionWeight2 = iKSolver2.IKPositionWeight

		    if (iKPositionWeight2 > local8)
                goto INSN_18387AE90
            endif

		    INSN_18387AE8A:
		    local13 += 1

		    INSN_18387AE90:
		else
		    ulong local20 = 0
		endif
        
		return local20
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RagdollUtility
	System.Void StoreLocalState()
		RootMotion.FinalIK.RagdollUtility/Child[] children = this.children
		ulong local2 = 0
		System.Int32 length = children.Length

		if (local2 < length)
		    RootMotion.FinalIK.RagdollUtility/Child child = children[local2]

		    child.StoreLocalState()
		    local2 += 1
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RagdollUtility
	System.Void FixTransforms(System.Single weight)
		RootMotion.FinalIK.RagdollUtility/Child[] children = this.children
		ulong local3 = 0
		System.Int32 length = children.Length

		if (local3 < length)
		    RootMotion.FinalIK.RagdollUtility/Child child = children[local3]

		    child.FixTransform(weight) //(Single weight)
		    local3 += 1
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RagdollUtility
	System.Void OnDestroy()
		RootMotion.FinalIK.IK iK = this.ik
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(iK, local3) //(Object x, Object y)

		if (boolean != False)
		    RootMotion.FinalIK.IK iK2 = this.ik

		    RootMotion.FinalIK.IKSolver iKSolver = iK2.GetIKSolver()
		    RootMotion.FinalIK.IKSolver/UpdateDelegate onPostUpdate = iKSolver.OnPostUpdate
		    RootMotion.FinalIK.IKSolver/UpdateDelegate updateDelegate = new RootMotion.FinalIK.IKSolver/UpdateDelegate()

		    updateDelegate..ctor(this, {'AfterLastIK' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    System.Delegate delegate = System.Delegate.Remove(onPostUpdate, updateDelegate) //(Delegate source, Delegate value)
		    ulong local12 = 0

		    if (delegate != 0)

		        if (delegate == 0)
                    goto INSN_183879EEE
                endif
		    endif
            
		    iKSolver.OnPostUpdate = local12
		endif
        
		return
		throw new System.NullReferenceException()

		INSN_183879EEE:



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RagdollUtility
	System.Void .ctor()
		this.ragdollToAnimationTime = 0.2
		ulong local1 = 0
		this.applyVelocity = 1
		this.applyAngularVelocity = 1
		RootMotion.FinalIK.RagdollUtility/Rigidbone[] local2 = new RootMotion.FinalIK.RagdollUtility/Rigidbone[local1]
		this.rigidbones = local2
		ulong local3 = 0
		RootMotion.FinalIK.RagdollUtility/Child[] local4 = new RootMotion.FinalIK.RagdollUtility/Child[local3]
		this.children = local4
		ulong local5 = 0
		RootMotion.FinalIK.IK[] local6 = new RootMotion.FinalIK.IK[local5]
		this.allIKComponents = local6
		ulong local7 = 0
		System.Boolean[] local8 = new System.Boolean[local7]
		this.fixTransforms = local8
		ulong local9 = 0
		System.Boolean[] local10 = new System.Boolean[local9]
		this.disabledIKComponents = local10

		base..ctor()
		return


