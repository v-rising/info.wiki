Type: InteractionSystem


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionSystem
	System.Void OpenUserManual()

		UnityEngine.Application.OpenURL("http://www.root-motion.com/finalikdox/html/page10.html") //(String url)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionSystem
	System.Void OpenScriptReference()

		UnityEngine.Application.OpenURL("http://www.root-motion.com/finalikdox/html/class_root_motion_1_1_final_i_k_1_1_interaction_system.html") //(String url)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionSystem
	System.Void OpenTutorial1()

		UnityEngine.Application.OpenURL("https://www.youtube.com/watch?v=r5jiZnsDH3M") //(String url)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionSystem
	System.Void OpenTutorial2()

		UnityEngine.Application.OpenURL("https://www.youtube.com/watch?v=eP9-zycoHLk") //(String url)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionSystem
	System.Void OpenTutorial3()

		UnityEngine.Application.OpenURL("https://www.youtube.com/watch?v=sQfB2RcT1T4&index=14&list=PLVxSIA1OaTOu8Nos3CalXbJ2DrKnntMv6") //(String url)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionSystem
	System.Void OpenTutorial4()

		UnityEngine.Application.OpenURL("https://www.youtube.com/watch?v=-TDZpNjt2mk&index=15&list=PLVxSIA1OaTOu8Nos3CalXbJ2DrKnntMv6") //(String url)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionSystem
	System.Void SupportGroup()

		UnityEngine.Application.OpenURL("https://groups.google.com/forum/#!forum/final-ik") //(String url)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionSystem
	System.Void ASThread()

		UnityEngine.Application.OpenURL("http://forum.unity3d.com/threads/final-ik-full-body-ik-aim-look-at-fabrik-ccd-ik-1-0-released.222685/") //(String url)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionSystem
	System.Boolean get_inInteraction()

		System.Boolean isValid = this.IsValid(True) //(Boolean log)

		if (isValid != False)
		    RootMotion.FinalIK.InteractionEffector[] interactionEffectors = this.interactionEffectors
		    ulong local4 = 0

		    if (local4 < interactionEffectors.Length)
		        RootMotion.FinalIK.InteractionEffector local5 = interactionEffectors[]
		        RootMotion.FinalIK.InteractionObject interactionObject = local5.<interactionObject>k__BackingField
		        ulong local8 = 0

		        System.Boolean boolean = UnityEngine.Object.op_Inequality(interactionObject, local8) //(Object x, Object y)

		        if (boolean != False)
		            RootMotion.FinalIK.InteractionEffector[] interactionEffectors2 = this.interactionEffectors
		            RootMotion.FinalIK.InteractionEffector local11 = interactionEffectors2[]

		            if (local11.<isPaused>k__BackingField == False)
                        goto INSN_18387484A
                    endif
		        endif
                
		        RootMotion.FinalIK.InteractionEffector[] interactionEffectors3 = this.interactionEffectors
		        local4 += 1
		    endwhile
            
		    goto INSN_18387484E
            
		else
		    ulong local13 = 0
		endif
        
		return local13
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionSystem
	System.Boolean IsInInteraction(RootMotion.FinalIK.FullBodyBipedEffector effectorType)
		System.Int32 local2 = effectorType.value__

		System.Boolean isValid = this.IsValid(True) //(Boolean log)

		if (isValid != False)
		    RootMotion.FinalIK.InteractionEffector[] interactionEffectors = this.interactionEffectors
		    ulong local6 = 0
		    System.Int32 length = interactionEffectors.Length

		    if (local6 < length)
		        RootMotion.FinalIK.InteractionEffector interactionEffector = interactionEffectors[local6]

		        if (interactionEffector.<effectorType>k__BackingField != local2)
		            local6 += 1
		        endwhile
                
		        goto INSN_183870A10
                

		        System.Boolean inInteraction = interactionEffector.inInteraction

		        if (inInteraction == False)
                    goto INSN_183870A10
                endif
		        RootMotion.FinalIK.InteractionEffector[] interactionEffectors2 = this.interactionEffectors
		        RootMotion.FinalIK.InteractionEffector interactionEffector2 = interactionEffectors2[local6]
		        System.Boolean local13 = interactionEffector2.<isPaused>k__BackingField == False
		    else
		        ulong local14 = 0
		    endif
            
		    return local14
		    throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionSystem
	System.Boolean IsPaused(RootMotion.FinalIK.FullBodyBipedEffector effectorType)
		System.Int32 local2 = effectorType.value__

		System.Boolean isValid = this.IsValid(True) //(Boolean log)

		if (isValid != False)
		    RootMotion.FinalIK.InteractionEffector[] interactionEffectors = this.interactionEffectors
		    ulong local6 = 0
		    System.Int32 length = interactionEffectors.Length

		    if (local6 < length)
		        RootMotion.FinalIK.InteractionEffector interactionEffector = interactionEffectors[local6]

		        if (interactionEffector.<effectorType>k__BackingField != local2)
		            local6 += 1
		        endwhile
                
		        goto INSN_183870D7D
                

		        System.Boolean inInteraction = interactionEffector.inInteraction

		        if (inInteraction == False)
                    goto INSN_183870D7D
                endif
		        RootMotion.FinalIK.InteractionEffector[] interactionEffectors2 = this.interactionEffectors
		        RootMotion.FinalIK.InteractionEffector interactionEffector2 = interactionEffectors2[local6]
		    else
		        ulong local14 = 0
		    endif
            
		    return local14
		    throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionSystem
	System.Boolean IsPaused()

		System.Boolean isValid = this.IsValid(True) //(Boolean log)

		if (isValid != False)
		    RootMotion.FinalIK.InteractionEffector[] interactionEffectors = this.interactionEffectors
		    ulong local4 = 0

		    if (local4 < interactionEffectors.Length)
		        RootMotion.FinalIK.InteractionEffector local5 = interactionEffectors[]
		        RootMotion.FinalIK.InteractionObject interactionObject = local5.<interactionObject>k__BackingField
		        ulong local8 = 0

		        System.Boolean boolean = UnityEngine.Object.op_Inequality(interactionObject, local8) //(Object x, Object y)

		        if (boolean != False)
		            RootMotion.FinalIK.InteractionEffector[] interactionEffectors2 = this.interactionEffectors
		            RootMotion.FinalIK.InteractionEffector local11 = interactionEffectors2[]

		            if (local11.<isPaused>k__BackingField != False)
                        goto INSN_183870C9A
                    endif
		        endif
                
		        RootMotion.FinalIK.InteractionEffector[] interactionEffectors3 = this.interactionEffectors
		        local4 += 1
		    endwhile
            
		    goto INSN_183870C9E
            
		else
		    ulong local13 = 0
		endif
        
		return local13
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionSystem
	System.Boolean IsInSync()

		System.Boolean isValid = this.IsValid(True) //(Boolean log)

		if (isValid != False)
		    RootMotion.FinalIK.InteractionEffector[] interactionEffectors = this.interactionEffectors
		    ulong local4 = 0
		    ulong local5 = 0

		    while (local5 < interactionEffectors.Length)
		        RootMotion.FinalIK.InteractionEffector interactionEffector = interactionEffectors[local4]

		        if (interactionEffector.<isPaused>k__BackingField != False)
		            ulong local7 = 0
		            RootMotion.FinalIK.InteractionEffector[] interactionEffectors2 = this.interactionEffectors
		            System.Int32 length = interactionEffectors2.Length

		            if (local7 < length)

		                if (local7 != local4)
		                    RootMotion.FinalIK.InteractionEffector interactionEffector2 = interactionEffectors2[local7]

		                    System.Boolean inInteraction = interactionEffector2.inInteraction

		                    if (inInteraction != False)
		                        RootMotion.FinalIK.InteractionEffector[] interactionEffectors3 = this.interactionEffectors
		                        RootMotion.FinalIK.InteractionEffector interactionEffector3 = interactionEffectors3[local7]

		                        if (interactionEffector3.<isPaused>k__BackingField == False)
                                    goto INSN_183870B52
                                endif
		                    endif
                            
		                    local7 += 1
		                endif
                        
		                local4 += 1
		                local5 = local4
		            endwhile
                    
		        else
		            ulong local15 = 0
		        endif
                
		        return local15
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionSystem
	System.Boolean StartInteraction(RootMotion.FinalIK.FullBodyBipedEffector effectorType, RootMotion.FinalIK.InteractionObject interactionObject, System.Boolean interrupt)
		System.Int32 local4 = effectorType.value__

		System.Boolean isValid = this.IsValid(True) //(Boolean log)

		if (isValid != False)
		    ulong local8 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Equality(interactionObject, local8) //(Object x, Object y)

		    if (boolean == False)
		        RootMotion.FinalIK.InteractionEffector[] interactionEffectors = this.interactionEffectors
		        ulong local11 = 0
		        ulong local12 = 0
		        System.Int32 length = interactionEffectors.Length

		        if (local12 < length)
		            local12 = local11
		            RootMotion.FinalIK.InteractionEffector interactionEffector = interactionEffectors[local11]

		            if (interactionEffector.<effectorType>k__BackingField != local4)
		                local11 += 1
		                local12 = local11
		            endwhile
                    
		            goto INSN_183872449
                    
		            System.Single fadeInTime = this.fadeInTime
		            System.String targetTag = this.targetTag

		            System.Boolean boolean2 = interactionEffector.Start(interactionObject, targetTag, fadeInTime, interrupt) //(InteractionObject interactionObject, String tag, Single fadeInTime, Boolean interrupt)
		        else
		            ulong local19 = 0
		        endif
                
		        return local19
		        throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionSystem
	System.Boolean PauseInteraction(RootMotion.FinalIK.FullBodyBipedEffector effectorType)
		System.Int32 local2 = effectorType.value__

		System.Boolean isValid = this.IsValid(True) //(Boolean log)

		if (isValid != False)
		    RootMotion.FinalIK.InteractionEffector[] interactionEffectors = this.interactionEffectors
		    ulong local6 = 0
		    System.Int32 length = interactionEffectors.Length

		    while (local6 < length)
		        RootMotion.FinalIK.InteractionEffector interactionEffector = interactionEffectors[local6]

		        if (interactionEffector.<effectorType>k__BackingField != local2)
		            local6 += 1
		        endwhile
                
		        goto INSN_183872092
                

		        System.Boolean boolean = interactionEffector.Pause()
		        return boolean
		    endif
            
		    ulong local11 = 0
		    return local11
		    throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionSystem
	System.Boolean ResumeInteraction(RootMotion.FinalIK.FullBodyBipedEffector effectorType)
		System.Int32 local2 = effectorType.value__

		System.Boolean isValid = this.IsValid(True) //(Boolean log)

		if (isValid != False)
		    RootMotion.FinalIK.InteractionEffector[] interactionEffectors = this.interactionEffectors
		    ulong local6 = 0
		    System.Int32 length = interactionEffectors.Length

		    while (local6 < length)
		        RootMotion.FinalIK.InteractionEffector interactionEffector = interactionEffectors[local6]

		        if (interactionEffector.<effectorType>k__BackingField != local2)
		            local6 += 1
		        endwhile
                
		        goto INSN_183872322
                

		        System.Boolean boolean = interactionEffector.Resume()
		        return boolean
		    endif
            
		    ulong local11 = 0
		    return local11
		    throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionSystem
	System.Boolean StopInteraction(RootMotion.FinalIK.FullBodyBipedEffector effectorType)
		System.Int32 local2 = effectorType.value__

		System.Boolean isValid = this.IsValid(True) //(Boolean log)

		if (isValid != False)
		    RootMotion.FinalIK.InteractionEffector[] interactionEffectors = this.interactionEffectors
		    ulong local6 = 0
		    System.Int32 length = interactionEffectors.Length

		    while (local6 < length)
		        RootMotion.FinalIK.InteractionEffector interactionEffector = interactionEffectors[local6]

		        if (interactionEffector.<effectorType>k__BackingField != local2)
		            local6 += 1
		        endwhile
                
		        goto INSN_183872BF2
                

		        System.Boolean boolean = interactionEffector.Stop()
		        return boolean
		    endif
            
		    ulong local11 = 0
		    return local11
		    throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionSystem
	System.Void PauseAll()

		System.Boolean isValid = this.IsValid(True) //(Boolean log)

		if (isValid != False)
		    RootMotion.FinalIK.InteractionEffector[] interactionEffectors = this.interactionEffectors
		    ulong local4 = 0

		    while (local4 < interactionEffectors.Length)
		        RootMotion.FinalIK.InteractionEffector interactionEffector = interactionEffectors[local4]

		        System.Boolean boolean = interactionEffector.Pause()
		        RootMotion.FinalIK.InteractionEffector[] interactionEffectors2 = this.interactionEffectors
		        local4 += 1
		    endwhile
            
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionSystem
	System.Void ResumeAll()

		System.Boolean isValid = this.IsValid(True) //(Boolean log)

		if (isValid != False)
		    RootMotion.FinalIK.InteractionEffector[] interactionEffectors = this.interactionEffectors
		    ulong local4 = 0

		    while (local4 < interactionEffectors.Length)
		        RootMotion.FinalIK.InteractionEffector interactionEffector = interactionEffectors[local4]

		        System.Boolean boolean = interactionEffector.Resume()
		        RootMotion.FinalIK.InteractionEffector[] interactionEffectors2 = this.interactionEffectors
		        local4 += 1
		    endwhile
            
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionSystem
	System.Void StopAll()
		RootMotion.FinalIK.InteractionEffector[] interactionEffectors = this.interactionEffectors
		ulong local2 = 0

		while (local2 < interactionEffectors.Length)
		    RootMotion.FinalIK.InteractionEffector interactionEffector = interactionEffectors[local2]

		    System.Boolean boolean = interactionEffector.Stop()
		    RootMotion.FinalIK.InteractionEffector[] interactionEffectors2 = this.interactionEffectors
		    local2 += 1
		endwhile
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionSystem
	RootMotion.FinalIK.InteractionObject GetInteractionObject(RootMotion.FinalIK.FullBodyBipedEffector effectorType)
		System.Int32 local2 = effectorType.value__

		System.Boolean isValid = this.IsValid(True) //(Boolean log)

		if (isValid != False)
		    RootMotion.FinalIK.InteractionEffector[] interactionEffectors = this.interactionEffectors
		    ulong local6 = 0
		    System.Int32 length = interactionEffectors.Length

		    while (local6 < length)
		        RootMotion.FinalIK.InteractionEffector interactionEffector = interactionEffectors[local6]

		        if (interactionEffector.<effectorType>k__BackingField != local2)
		            local6 += 1
		        endwhile
                
		        goto INSN_18387058E
                
		        RootMotion.FinalIK.InteractionObject interactionObject = interactionEffector.<interactionObject>k__BackingField
		        return interactionObject
		    endif
            
		    ulong local10 = 0
		    return local10
		    throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionSystem
	System.Single GetProgress(RootMotion.FinalIK.FullBodyBipedEffector effectorType)
		System.Int32 local2 = effectorType.value__

		System.Boolean isValid = this.IsValid(True) //(Boolean log)

		if (isValid != False)
		    RootMotion.FinalIK.InteractionEffector[] interactionEffectors = this.interactionEffectors
		    ulong local6 = 0
		    System.Int32 length = interactionEffectors.Length

		    while (local6 < length)
		        RootMotion.FinalIK.InteractionEffector interactionEffector = interactionEffectors[local6]

		        if (interactionEffector.<effectorType>k__BackingField != local2)
		            local6 += 1
		        endwhile
                
		        goto INSN_1838707B2
                

		        System.Single progress = interactionEffector.progress
		        return progress
		    endif
            
		    ulong local11 = 0
		    return local11
		    throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionSystem
	System.Single GetMinActiveProgress()

		System.Boolean isValid = this.IsValid(True) //(Boolean log)

		if (isValid != False)
		    RootMotion.FinalIK.InteractionEffector[] interactionEffectors = this.interactionEffectors
		    ulong local4 = 0
		    ulong local5 = 0

		    while (local4 < interactionEffectors.Length)
		        RootMotion.FinalIK.InteractionEffector interactionEffector = interactionEffectors[local4]
		        RootMotion.FinalIK.InteractionObject interactionObject = interactionEffector.<interactionObject>k__BackingField
		        ulong local9 = 0

		        System.Boolean boolean = UnityEngine.Object.op_Inequality(interactionObject, local9) //(Object x, Object y)

		        if (boolean != False)
		            RootMotion.FinalIK.InteractionEffector[] interactionEffectors2 = this.interactionEffectors
		            RootMotion.FinalIK.InteractionEffector interactionEffector2 = interactionEffectors2[local4]

		            System.Single progress = interactionEffector2.progress

		            if (progress > local5)
		            endif
                    
		            RootMotion.FinalIK.InteractionEffector[] interactionEffectors3 = this.interactionEffectors
		            local4 += 1
		        endwhile
                
		        return constant3
		    endif
            
		    ulong local16 = 0
		    return local16
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionSystem
	System.Boolean TriggerInteraction(System.Int32 index, System.Boolean interrupt)

		System.Boolean isValid = this.IsValid(True) //(Boolean log)

		if (isValid != False)

		    System.Boolean boolean = this.TriggerIndexIsValid(index) //(Int32 index)

		    if (boolean != False)
		        System.Collections.Generic.List`1<RootMotion.FinalIK.InteractionTrigger> triggersInRange = this.<triggersInRange>k__BackingField
		        ulong local8 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items = triggersInRange._items
		        T t = _items[index]
		        System.Collections.Generic.List`1<System.Int32> bestRangeIndexes = this.bestRangeIndexes
		          = .
		        ulong local12 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items2 = bestRangeIndexes._items
		        T t2 = _items2[index]
		        ulong local15 = 0
		          = .

		        if (local15 < _items2.Length)
		              = .
		            T t3 = _items2[local15]
		              = .
		              = local15.

		            if (local15 < index)
		                  = .

		                System.Boolean boolean2 = this.StartInteraction()
		                local15 += 1
		            endif
                    
		            local15 += 1
		        endwhile
                
		        goto INSN_18387394E
                
		        return True
		    endif
            
		    ulong local18 = 0
		    return local18
		    throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionSystem
	System.Boolean TriggerInteraction(System.Int32 index, System.Boolean interrupt, RootMotion.FinalIK.InteractionObject& interactionObject)

		System.Boolean isValid = this.IsValid(True) //(Boolean log)

		if (isValid != False)

		    System.Boolean boolean = this.TriggerIndexIsValid(index) //(Int32 index)

		    if (boolean != False)
		        System.Collections.Generic.List`1<RootMotion.FinalIK.InteractionTrigger> triggersInRange = this.<triggersInRange>k__BackingField
		        ulong local10 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items = triggersInRange._items
		        T t = _items[index]
		        System.Collections.Generic.List`1<System.Int32> bestRangeIndexes = this.bestRangeIndexes
		          = .
		        ulong local14 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items2 = bestRangeIndexes._items
		        T t2 = _items2[index]
		        ulong local17 = 0
		          = .

		        if (local17 < _items2.Length)
		              = .
		            T t3 = _items2[local17]
		              = .

		            if (local17 < )
		                  = .
		                interactionObject. = t3
		                  = .
		                T t4 = _items2[local17]
		                  = .
		                ulong local20 = 0

		                System.Boolean boolean2 = this.StartInteraction()
		                local17 += 1
		            endif
                    
		            local17 += 1
		        endwhile
                
		        goto INSN_1838733CF
                
		        return True
		    endif
            
		    ulong local23 = 0
		    return local23
		    throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionSystem
	System.Boolean TriggerInteraction(System.Int32 index, System.Boolean interrupt, RootMotion.FinalIK.InteractionTarget& interactionTarget)
		ulong local4 = 0
		interactionTarget. = local4

		System.Boolean isValid = this.IsValid(True) //(Boolean log)

		if (isValid != False)
		    ulong local8 = 0

		    System.Boolean boolean = this.TriggerIndexIsValid(index) //(Int32 index)

		    if (boolean != False)
		        ulong local10 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        ulong local12 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        System.IntPtr m_CachedPtr = interactionTarget.m_CachedPtr

		        if (local4 < )
		              = local4.
		              = index.

		            if (local4 < local8)
		                  = local4.

		                System.String tag = .tag

		                UnityEngine.Transform target = this.GetTarget()
		                ulong local19 = 0

		                System.Boolean boolean2 = UnityEngine.Object.op_Inequality(target, local19) //(Object x, Object y)

		                if (boolean2 != False)

		                    RootMotion.FinalIK.InteractionTarget component = target.GetComponent<RootMotion.FinalIK.InteractionTarget>()
		                endif
                        
		                  = boolean2.
		                ulong local22 = 0

		                System.Boolean boolean3 = .StartInteraction()
		                local4 += 1
		            endif
                    
		            local4 += 1
		        endwhile
                
		        goto INSN_18387373A
                
		        return True
		    endif
            
		    ulong local25 = 0
		    return local25
		    throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionSystem
	RootMotion.FinalIK.InteractionTrigger/Range GetClosestInteractionRange()

		System.Boolean isValid = this.IsValid(True) //(Boolean log)

		if (isValid != False)

		    System.Int32 closestTriggerIndex = this.GetClosestTriggerIndex()
		    System.Collections.Generic.List`1<RootMotion.FinalIK.InteractionTrigger> triggersInRange = this.<triggersInRange>k__BackingField
		    System.Int32 _size = triggersInRange._size

		    if (closestTriggerIndex < _size)
		        ulong local7 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items = triggersInRange._items
		        T t = _items[closestTriggerIndex]
		        System.Collections.Generic.List`1<System.Int32> bestRangeIndexes = this.bestRangeIndexes
		          = .
		        ulong local11 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items2 = bestRangeIndexes._items
		        T t2 = _items2[closestTriggerIndex]
		    else
		        ulong local14 = 0
		    endif
            
		    return local14
		    throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionSystem
	RootMotion.FinalIK.InteractionObject GetClosestInteractionObjectInRange()

		RootMotion.FinalIK.InteractionTrigger/Range closestInteractionRange = this.GetClosestInteractionRange()

		if (closestInteractionRange != 0)
		    RootMotion.FinalIK.InteractionTrigger/Range/Interaction[] interactions = closestInteractionRange.interactions
		    RootMotion.FinalIK.InteractionTrigger/Range/Interaction local4 = interactions[0]
		    RootMotion.FinalIK.InteractionObject interactionObject = local4.interactionObject
		    return interactionObject
		endif
        
		return closestInteractionRange
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionSystem
	RootMotion.FinalIK.InteractionTarget GetClosestInteractionTargetInRange()

		RootMotion.FinalIK.InteractionTrigger/Range closestInteractionRange = this.GetClosestInteractionRange()

		if (closestInteractionRange != 0)
		    RootMotion.FinalIK.InteractionTrigger/Range/Interaction[] interactions = closestInteractionRange.interactions
		    RootMotion.FinalIK.InteractionTrigger/Range/Interaction local4 = interactions[0]
		    RootMotion.FinalIK.InteractionObject interactionObject = local4.interactionObject
		    RootMotion.FinalIK.FullBodyBipedEffector[] effectors = local4.effectors
		    RootMotion.FinalIK.FullBodyBipedEffector local7 = effectors[0]

		    RootMotion.FinalIK.InteractionTarget target = interactionObject.GetTarget(local7, this) //(FullBodyBipedEffector effectorType, InteractionSystem interactionSystem)
		    return target
		endif
        
		return closestInteractionRange
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionSystem
	RootMotion.FinalIK.InteractionObject[] GetClosestInteractionObjectsInRange()

		RootMotion.FinalIK.InteractionTrigger/Range closestInteractionRange = this.GetClosestInteractionRange()

		if (closestInteractionRange != 0)
		    RootMotion.FinalIK.InteractionTrigger/Range/Interaction[] interactions = closestInteractionRange.interactions
		    System.Int32 length = interactions.Length
		    RootMotion.FinalIK.InteractionObject[] local5 = new RootMotion.FinalIK.InteractionObject[length]
		    ulong local6 = 0
		    RootMotion.FinalIK.InteractionTrigger/Range/Interaction[] interactions2 = closestInteractionRange.interactions
		    System.Int32 length2 = interactions2.Length

		    if (local6 < length2)
		        RootMotion.FinalIK.InteractionTrigger/Range/Interaction interaction = interactions2[local6]
		        RootMotion.FinalIK.InteractionObject interactionObject = interaction.interactionObject

		        if (interactionObject != 0)

		            if (length2 == 0)
                        goto INSN_18386FF71
                    endif
		        endif
                
		        local5[0] = interactionObject
		        local6 += 1
		    endif
            
		    return local5
		endif
        

		INSN_18386FF71:



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionSystem
	RootMotion.FinalIK.InteractionTarget[] GetClosestInteractionTargetsInRange()

		RootMotion.FinalIK.InteractionTrigger/Range closestInteractionRange = this.GetClosestInteractionRange()

		if (closestInteractionRange != 0)
		    System.Collections.Generic.List`1<RootMotion.FinalIK.InteractionTarget> list = new System.Collections.Generic.List`1<RootMotion.FinalIK.InteractionTarget>()

		    list..ctor()
		    RootMotion.FinalIK.InteractionTrigger/Range/Interaction[] interactions = closestInteractionRange.interactions
		    ulong local5 = 0
		    ulong local6 = 0
		    System.Int32 length = interactions.Length

		    if (local5 < length)
		        RootMotion.FinalIK.InteractionTrigger/Range/Interaction interaction = interactions[local6]
		        RootMotion.FinalIK.FullBodyBipedEffector[] effectors = interaction.effectors
		        ulong local10 = 0

		        if (local10 < effectors.Length)
		            RootMotion.FinalIK.InteractionObject interactionObject = interaction.interactionObject
		            RootMotion.FinalIK.FullBodyBipedEffector fullBodyBipedEffector = effectors[local10]

		            RootMotion.FinalIK.InteractionTarget target = interactionObject.GetTarget(fullBodyBipedEffector, this) //(FullBodyBipedEffector effectorType, InteractionSystem interactionSystem)

		            list.Add(target) //(T item)
		            local10 += 1
		        endwhile
                
		        goto INSN_1838702F6
                
		        local6 += 1
		    endif
            

		    RootMotion.FinalIK.InteractionTarget[] interactionTargetArray = list.ToArray()
		    return interactionTargetArray
		endif
        
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionSystem
	System.Boolean TriggerEffectorsReady(System.Int32 index)

		System.Boolean isValid = this.IsValid(True) //(Boolean log)

		if (isValid != False)
		    ulong local4 = 0

		    System.Boolean boolean = this.TriggerIndexIsValid(index) //(Int32 index)

		    if (boolean != False)
		        System.Collections.Generic.List`1<RootMotion.FinalIK.InteractionTrigger> triggersInRange = this.<triggersInRange>k__BackingField
		        ulong local7 = 0
		        ulong local8 = 0
		        ulong local9 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items = triggersInRange._items
		         local11 = _items[]
		          = .

		        if (local8 < local11.Length)
		            System.Collections.Generic.List`1<RootMotion.FinalIK.InteractionTrigger> triggersInRange2 = this.<triggersInRange>k__BackingField
		            ulong local13 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		            T[] _items2 = triggersInRange2._items
		             local15 = _items2[]
		              = .
		            ulong local16 = 0

		            if (local16 < local15.Length)
		                ulong local17 = 0
		                  = local4.
		                  = index.

		                if (local17 < local16)

		                    System.Boolean isInInteraction = this.IsInInteraction()

		                    if (isInInteraction != False)
                                goto INSN_183872F8A
                            endif
		                    local17 += 1
		                endif
                        
		                local16 += 1
		            endwhile
                    
		            goto INSN_183873023
                    
		            ulong local20 = 0

		            if (local20 < local15.Length)
		                ulong local21 = 0
		                  = local20.
		                  = index.

		                if (local21 < local4)

		                    System.Boolean isPaused = this.IsPaused()

		                    if (isPaused != False)
		                        ulong local24 = 0
		                          = index.
		                        System.String targetTag = this.targetTag

		                        if (local24 < targetTag)

		                            if (local24 != local21)

		                                System.Boolean isPaused2 = this.IsPaused()

		                                if (isPaused2 == False)
                                            goto INSN_183872F8A
                                        endif
		                            endif
                                    
		                            local24 += 1
		                        endif
                                
		                        local21 += 1
		                    endif
                            
		                    local20 += 1
		                endwhile
                        
		                goto INSN_183873023
                        
		                System.Collections.Generic.List`1<RootMotion.FinalIK.InteractionTrigger> triggersInRange3 = this.<triggersInRange>k__BackingField
		                local7 += 1
		            endwhile
                    
		            goto INSN_183873023
                    
		        else
		            ulong local29 = 0
		        endif
                
		        return local29
		        throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionSystem
	RootMotion.FinalIK.InteractionTrigger/Range GetTriggerRange(System.Int32 index)

		System.Boolean isValid = this.IsValid(True) //(Boolean log)

		if (isValid != False)
		    System.Collections.Generic.List`1<System.Int32> bestRangeIndexes = this.bestRangeIndexes

		    if (index < )
		        System.Collections.Generic.List`1<RootMotion.FinalIK.InteractionTrigger> triggersInRange = this.<triggersInRange>k__BackingField
		        ulong local6 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items = triggersInRange._items
		        T t = _items[index]
		        System.Collections.Generic.List`1<System.Int32> bestRangeIndexes2 = this.bestRangeIndexes
		          = .
		        ulong local10 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items2 = bestRangeIndexes2._items
		        T t2 = _items2[index]
		        return _items2
		    endif
            

		    UnityEngine.Transform transform = base.transform
		    ulong local16 = 0

		    RootMotion.Warning.Log("Index out of range.", transform, local16) //(String message, Transform context, Boolean logInEditMode)
		endif
        
		ulong local18 = 0
		return local18
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionSystem
	System.Int32 GetClosestTriggerIndex()

		System.Boolean isValid = this.IsValid(True) //(Boolean log)

		if (isValid != False)
		    System.Collections.Generic.List`1<RootMotion.FinalIK.InteractionTrigger> triggersInRange = this.<triggersInRange>k__BackingField
		    System.Int32 _size = triggersInRange._size

		    if (_size != 0)

		        if (_size != 1)
		            ulong local5 = 0

		            while (local5 < )

		                System.Boolean boolean = UnityEngine.Object.op_Inequality()

		                if (boolean != False)
		                    System.Collections.Generic.List`1<RootMotion.FinalIK.InteractionTrigger> triggersInRange2 = this.<triggersInRange>k__BackingField

		                    UnityEngine.Transform transform = boolean.transform

		                    UnityEngine.Vector3 position = .position
		                    System.Single single = position.z

		                    UnityEngine.Transform transform2 = base.transform

		                    UnityEngine.Vector3 position2 = .position
		                    System.Single single2 = position2.z
		                endif
                        
		                System.Collections.Generic.List`1<RootMotion.FinalIK.InteractionTrigger> triggersInRange3 = this.<triggersInRange>k__BackingField
		                local5 += 1
		            endwhile
                    
		        else
		        else
		        endif
                
		        return -1
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionSystem
	RootMotion.FinalIK.FullBodyBipedIK get_ik()
		RootMotion.FinalIK.FullBodyBipedIK fullBody = this.fullBody
		return fullBody



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionSystem
	System.Void set_ik(RootMotion.FinalIK.FullBodyBipedIK value)
		this.fullBody = value



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionSystem
	System.Collections.Generic.List`1<RootMotion.FinalIK.InteractionTrigger> get_triggersInRange()
		System.Collections.Generic.List`1<RootMotion.FinalIK.InteractionTrigger> triggersInRange = this.<triggersInRange>k__BackingField
		return triggersInRange



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionSystem
	System.Void set_triggersInRange(System.Collections.Generic.List`1<RootMotion.FinalIK.InteractionTrigger> value)
		this.<triggersInRange>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionSystem
	System.Void Start()

		System.Boolean boolean = UnityEngine.Object.op_Equality()

		if (boolean != False)

		    RootMotion.FinalIK.FullBodyBipedIK component = base.GetComponent<RootMotion.FinalIK.FullBodyBipedIK>()
		    this.fullBody = component
		endif
        

		System.Boolean boolean2 = UnityEngine.Object.op_Equality()

		if (boolean2 != False)
            goto INSN_183872A6D
        endif
		  = boolean2.
		RootMotion.FinalIK.IKSolver/UpdateDelegate updateDelegate = new RootMotion.FinalIK.IKSolver/UpdateDelegate()

		updateDelegate..ctor(this, {'OnPreFBBIK' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		System.Delegate delegate = System.Delegate.Combine(updateDelegate, updateDelegate) //(Delegate a, Delegate b)
		ulong local12 = 0

		if (delegate == 0)
            goto INSN_183872672
        endif

		if (delegate == 0)
            goto INSN_183872AEC
        endif

		INSN_183872672:
		System.IntPtr method_code = delegate.method_code
		  = method_code.
		RootMotion.FinalIK.IKSolver/UpdateDelegate updateDelegate2 = new RootMotion.FinalIK.IKSolver/UpdateDelegate()

		updateDelegate2..ctor(this, {'OnPostFBBIK' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		System.Delegate delegate2 = System.Delegate.Combine(updateDelegate2, updateDelegate2) //(Delegate a, Delegate b)

		if (delegate2 == 0)
            goto INSN_1838726EF
        endif

		if (delegate2 == 0)
            goto INSN_183872AE0
        endif

		INSN_1838726EF:
		System.IntPtr method_code2 = delegate2.method_code
		RootMotion.FinalIK.IKSolver/UpdateDelegate updateDelegate3 = new RootMotion.FinalIK.IKSolver/UpdateDelegate()

		updateDelegate3..ctor(this, {'OnFixTransforms' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		System.Delegate delegate3 = System.Delegate.Combine(updateDelegate3, updateDelegate3) //(Delegate a, Delegate b)

		if (delegate3 == 0)
            goto INSN_18387276E
        endif

		if (delegate3 == 0)
            goto INSN_183872AD4
        endif

		INSN_18387276E:
		RootMotion.FinalIK.InteractionSystem/InteractionDelegate onInteractionStart = this.OnInteractionStart
		RootMotion.FinalIK.InteractionSystem/InteractionDelegate interactionDelegate = new RootMotion.FinalIK.InteractionSystem/InteractionDelegate()

		interactionDelegate..ctor(this, {'LookAtInteraction' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		System.Delegate delegate4 = System.Delegate.Combine(onInteractionStart, interactionDelegate) //(Delegate a, Delegate b)

		if (delegate4 == 0)
            goto INSN_1838727CE
        endif

		if (delegate4 == 0)
            goto INSN_183872AC8
        endif

		INSN_1838727CE:
		this.OnInteractionStart = delegate4
		RootMotion.FinalIK.InteractionSystem/InteractionDelegate onInteractionPause = this.OnInteractionPause
		RootMotion.FinalIK.InteractionSystem/InteractionDelegate interactionDelegate2 = new RootMotion.FinalIK.InteractionSystem/InteractionDelegate()

		interactionDelegate2..ctor(this, {'InteractionPause' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		System.Delegate delegate5 = System.Delegate.Combine(onInteractionPause, interactionDelegate2) //(Delegate a, Delegate b)

		if (delegate5 == 0)
            goto INSN_183872830
        endif

		if (delegate5 == 0)
            goto INSN_183872ABC
        endif

		INSN_183872830:
		this.OnInteractionPause = delegate5
		RootMotion.FinalIK.InteractionSystem/InteractionDelegate onInteractionResume = this.OnInteractionResume
		RootMotion.FinalIK.InteractionSystem/InteractionDelegate interactionDelegate3 = new RootMotion.FinalIK.InteractionSystem/InteractionDelegate()

		interactionDelegate3..ctor(this, {'InteractionResume' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		System.Delegate delegate6 = System.Delegate.Combine(onInteractionResume, interactionDelegate3) //(Delegate a, Delegate b)

		if (delegate6 == 0)
            goto INSN_183872892
        endif

		if (delegate6 == 0)
            goto INSN_183872AB0
        endif

		INSN_183872892:
		this.OnInteractionResume = delegate6
		RootMotion.FinalIK.InteractionSystem/InteractionDelegate onInteractionStop = this.OnInteractionStop
		RootMotion.FinalIK.InteractionSystem/InteractionDelegate interactionDelegate4 = new RootMotion.FinalIK.InteractionSystem/InteractionDelegate()

		interactionDelegate4..ctor(this, {'InteractionStop' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		System.Delegate delegate7 = System.Delegate.Combine(onInteractionStop, interactionDelegate4) //(Delegate a, Delegate b)

		if (delegate7 == 0)
            goto INSN_1838728F7
        endif

		if (delegate7 == 0)
            goto INSN_183872AA4
        endif

		INSN_1838728F7:
		this.OnInteractionStop = delegate7
		RootMotion.FinalIK.InteractionEffector[] interactionEffectors = this.interactionEffectors
		System.Int32 length = interactionEffectors.Length

		if (local12 >= length)
            goto INSN_1838729F6
        endif
		RootMotion.FinalIK.InteractionEffector interactionEffector = interactionEffectors[local12]
		interactionEffector.interactionSystem = this

		if (interactionEffector.effector != 0)
            goto INSN_1838729E3
        endif
		  = local12.
		RootMotion.FinalIK.FullBodyBipedEffector effectorType = interactionEffector.<effectorType>k__BackingField

		RootMotion.FinalIK.IKEffector effector = .GetEffector(effectorType) //(FullBodyBipedEffector effector)
		interactionEffector.effector = effector
		RootMotion.FinalIK.IKEffector effector2 = interactionEffector.effector
		UnityEngine.Transform bone = effector2.bone

		RootMotion.FinalIK.Poser component2 = bone.GetComponent<RootMotion.FinalIK.Poser>()
		interactionEffector.poser = component2

		INSN_1838729E3:

		interactionEffector.StoreDefaults()
		local12 += 1

		INSN_1838729F6:
		System.Collections.Generic.List`1<RootMotion.FinalIK.InteractionTrigger> list = new System.Collections.Generic.List`1<RootMotion.FinalIK.InteractionTrigger>()

		list..ctor()
		this.<triggersInRange>k__BackingField = list

		UnityEngine.Collider component3 = base.GetComponent<UnityEngine.Collider>()
		this.c = component3

		this.UpdateTriggerEventBroadcasting()
		return

		INSN_183872A6D:

		UnityEngine.Transform transform = base.transform
		ulong local59 = 0

		RootMotion.Warning.Log("InteractionSystem can not find a FullBodyBipedIK component", transform, local59) //(String message, Transform context, Boolean logInEditMode)
		return
		throw new System.IndexOutOfRangeException()

		INSN_183872AD4:



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionSystem
	System.Void InteractionPause(RootMotion.FinalIK.FullBodyBipedEffector effector, RootMotion.FinalIK.InteractionObject interactionObject)
		RootMotion.FinalIK.InteractionLookAt lookAt = this.lookAt
		lookAt.isPaused = True
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionSystem
	System.Void InteractionResume(RootMotion.FinalIK.FullBodyBipedEffector effector, RootMotion.FinalIK.InteractionObject interactionObject)
		RootMotion.FinalIK.InteractionLookAt lookAt = this.lookAt
		lookAt.isPaused = False
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionSystem
	System.Void InteractionStop(RootMotion.FinalIK.FullBodyBipedEffector effector, RootMotion.FinalIK.InteractionObject interactionObject)
		RootMotion.FinalIK.InteractionLookAt lookAt = this.lookAt
		lookAt.isPaused = False
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionSystem
	System.Void LookAtInteraction(RootMotion.FinalIK.FullBodyBipedEffector effector, RootMotion.FinalIK.InteractionObject interactionObject)
		RootMotion.FinalIK.InteractionLookAt lookAt = this.lookAt
		UnityEngine.Transform otherLookAtTarget = interactionObject.otherLookAtTarget
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(otherLookAtTarget, local6) //(Object x, Object y)

		if (boolean == False)

		    UnityEngine.Transform transform = interactionObject.transform
		else
		    UnityEngine.Transform otherLookAtTarget2 = interactionObject.otherLookAtTarget
		endif
        
		ulong local11 = 0

		System.Single time = UnityEngine.Time.time
		System.Single length = interactionObject.<length>k__BackingField
		RootMotion.FinalIK.LookAtIK lookAtIK = lookAt.ik
		ulong local16 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Equality(lookAtIK, local16) //(Object x, Object y)

		if (boolean2 != False)
            goto INSN_1838710DB
        endif
		RootMotion.FinalIK.LookAtIK lookAtIK2 = lookAt.ik
		RootMotion.FinalIK.IKSolverLookAt solver = lookAtIK2.solver
		ulong local20 = 0
		UnityEngine.Transform root = solver.root

		UnityEngine.Vector3 position = .position
		System.Single single = position.z
		RootMotion.FinalIK.LookAtIK lookAtIK3 = lookAt.ik
		RootMotion.FinalIK.IKSolverLookAt solver2 = lookAtIK3.solver
		UnityEngine.Transform root2 = solver2.root

		UnityEngine.Vector3 forward = .forward
		System.Single single2 = forward.z
		solver.IKPosition.z = single2
		lookAt.lookAtTarget = otherLookAtTarget2
		System.Single local31 = length * 0.5
		lookAt.stopLookTime = local31

		INSN_1838710DB:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionSystem
	System.Void OnTriggerEnter(UnityEngine.Collider c)
		RootMotion.FinalIK.FullBodyBipedIK fullBody = this.fullBody
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(fullBody, local4) //(Object x, Object y)

		if (boolean == False)

		    RootMotion.FinalIK.InteractionTrigger component = c.GetComponent<RootMotion.FinalIK.InteractionTrigger>()
		    ulong local8 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(component, local8) //(Object x, Object y)

		    if (boolean2 == False)
		        System.Collections.Generic.List`1<RootMotion.FinalIK.InteractionTrigger> inContact = this.inContact

		        System.Boolean boolean3 = inContact.Contains(component) //(T item)

		        if (boolean3 == False)
		            System.Collections.Generic.List`1<RootMotion.FinalIK.InteractionTrigger> inContact2 = this.inContact

		            inContact2.Add(component) //(T item)
		        endif
                
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionSystem
	System.Void OnTriggerExit(UnityEngine.Collider c)
		RootMotion.FinalIK.FullBodyBipedIK fullBody = this.fullBody
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(fullBody, local4) //(Object x, Object y)

		if (boolean == False)

		    RootMotion.FinalIK.InteractionTrigger component = c.GetComponent<RootMotion.FinalIK.InteractionTrigger>()
		    ulong local8 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(component, local8) //(Object x, Object y)

		    if (boolean2 == False)
		        System.Collections.Generic.List`1<RootMotion.FinalIK.InteractionTrigger> inContact = this.inContact

		        System.Boolean boolean3 = inContact.Remove(component) //(T item)
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionSystem
	System.Boolean ContactIsInRange(System.Int32 index, System.Int32& bestRangeIndex)
		bestRangeIndex.m_value = 0xFFFFFFFF

		System.Boolean isValid = this.IsValid(True) //(Boolean log)

		if (isValid != False)
		    System.Collections.Generic.List`1<RootMotion.FinalIK.InteractionTrigger> inContact = this.inContact
		    System.Int32 _size = inContact._size

		    if (index < _size)
		        ulong local7 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items = inContact._items
		        T t = _items[index]

		        System.Boolean boolean = UnityEngine.Object.op_Equality()

		        if (boolean == False)
		            System.Collections.Generic.List`1<RootMotion.FinalIK.InteractionTrigger> inContact2 = this.inContact

		            UnityEngine.Transform transform = base.transform
		            UnityEngine.RaycastHit raycastHit = this.raycastHit
		            System.Int32 m_Collider = this.raycastHit.m_Collider
		            System.Single single = this.raycastHit.m_Normal.y
		            ulong local20 = 0

		            UnityEngine.Collider component = boolean.GetComponent<UnityEngine.Collider>()
		            ulong local23 = 0

		            System.Boolean boolean2 = UnityEngine.Object.op_Equality(component, local23) //(Object x, Object y)

		            if (boolean2 == False)
		                  = boolean.
		                ulong local25 = 0
		                ulong local26 = 0

		                while (local26 < )
		                    boolean2 = boolean

		                    UnityEngine.Transform transform2 = boolean2.transform

		                    System.Boolean isInRange = t.IsInRange()

		                    if (isInRange != False)
		                    endif
                            
		                      = boolean.
		                    local25 += 1
		                    local26 = local25
		                endwhile
                        
		                goto INSN_18386FD50
                        
		                isInRange = boolean

		                UnityEngine.Transform transform3 = isInRange.transform
		                ulong local35 = 0

		                RootMotion.Warning.Log("Using the InteractionTrigger requires a Collider component.", transform3, local35) //(String message, Transform context, Boolean logInEditMode)

		                INSN_18386FD50:
		                bestRangeIndex.m_value = 0xFFFFFFFF

		                if (0xFFFFFFFF == 0xFFFFFFFFFFFFFFFF)
                            goto INSN_18386FD8E
                        endif
		            else

		                UnityEngine.Transform transform4 = base.transform
		            else

		                UnityEngine.Transform transform5 = base.transform
		            endif
                    
		            ulong local41 = 0

		            RootMotion.Warning.Log("Index out of range.", transform5, local41) //(String message, Transform context, Boolean logInEditMode)
		        endif
                
		        ulong local42 = 0
		    endif
            
		    return local42
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionSystem
	System.Void OnDrawGizmosSelected()
		ulong local1 = 0

		System.Boolean isPlaying = UnityEngine.Application.isPlaying

		if (isPlaying == False)
		    RootMotion.FinalIK.FullBodyBipedIK fullBody = this.fullBody
		    ulong local5 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Equality(fullBody, local5) //(Object x, Object y)

		    if (boolean != False)

		        RootMotion.FinalIK.FullBodyBipedIK component = base.GetComponent<RootMotion.FinalIK.FullBodyBipedIK>()
		        this.fullBody = component
		    endif
            
		    UnityEngine.Collider characterCollider = this.characterCollider
		    ulong local10 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(characterCollider, local10) //(Object x, Object y)

		    if (boolean2 == False)
                goto INSN_183871678
            endif

		    UnityEngine.Collider component2 = base.GetComponent<UnityEngine.Collider>()
		    this.characterCollider = component2

		    INSN_183871678:
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionSystem
	System.Void Update()
		RootMotion.FinalIK.FullBodyBipedIK fullBody = this.fullBody
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(fullBody, local3) //(Object x, Object y)

		if (boolean == False)

		    this.UpdateTriggerEventBroadcasting()
		    UnityEngine.LayerMask camRaycastLayers = this.camRaycastLayers

		    System.Int32 int32 = UnityEngine.LayerMask.op_Implicit(camRaycastLayers) //(LayerMask mask)
		    ulong local9 = 0

		    if (int32 != -1)
		        UnityEngine.Transform fPSCamera = this.FPSCamera
		        ulong local12 = 0

		        System.Boolean boolean2 = UnityEngine.Object.op_Equality(fPSCamera, local12) //(Object x, Object y)

		        if (boolean2 == False)
		            UnityEngine.Transform fPSCamera2 = this.FPSCamera

		            UnityEngine.Vector3 position = .position
		            UnityEngine.Transform fPSCamera3 = this.FPSCamera
		            System.Single single = position.z

		            UnityEngine.Vector3 forward = .forward
		            UnityEngine.LayerMask camRaycastLayers2 = this.camRaycastLayers
		            System.Single single2 = forward.z

		            System.Int32 int322 = UnityEngine.LayerMask.op_Implicit(camRaycastLayers2) //(LayerMask mask)

		            System.Boolean boolean3 = UnityEngine.Physics.Raycast()
		        endif
                
		        System.Collections.Generic.List`1<RootMotion.FinalIK.InteractionTrigger> triggersInRange = this.<triggersInRange>k__BackingField

		        triggersInRange.Clear()
		        System.Collections.Generic.List`1<System.Int32> bestRangeIndexes = this.bestRangeIndexes

		        bestRangeIndexes.Clear()
		        System.Collections.Generic.List`1<RootMotion.FinalIK.InteractionTrigger> inContact = this.inContact
		        System.Int64 local30 = 32

		        while (local9 < )
		            ulong local32 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		            T[] _items = inContact._items
		             local34 = _items[local30]

		            System.Boolean boolean4 = UnityEngine.Object.op_Inequality()

		            if (boolean4 != False)
		                System.Collections.Generic.List`1<RootMotion.FinalIK.InteractionTrigger> inContact2 = this.inContact

		                UnityEngine.GameObject gameObject = boolean4.gameObject

		                System.Boolean activeInHierarchy = gameObject.activeInHierarchy

		                if (activeInHierarchy != False)
		                    System.Collections.Generic.List`1<RootMotion.FinalIK.InteractionTrigger> inContact3 = this.inContact

		                    System.Boolean enabled = activeInHierarchy.enabled

		                    if (enabled != False)

		                        System.Boolean boolean5 = this.ContactIsInRange()

		                        if (boolean5 != False)
		                            System.Collections.Generic.List`1<RootMotion.FinalIK.InteractionTrigger> inContact4 = this.inContact
		                            System.Collections.Generic.List`1<RootMotion.FinalIK.InteractionTrigger> triggersInRange2 = this.<triggersInRange>k__BackingField

		                            triggersInRange2.Add()
		                            System.Collections.Generic.List`1<System.Int32> bestRangeIndexes2 = this.bestRangeIndexes

		                            bestRangeIndexes2.Add(local31) //(T item)
		                        endif
                                
		                        System.Collections.Generic.List`1<RootMotion.FinalIK.InteractionTrigger> inContact5 = this.inContact
		                        local9 += 1
		                        local30 += 8
		                    endwhile
                            
		                    RootMotion.FinalIK.InteractionLookAt lookAt = this.lookAt

		                    lookAt.Update()
		                endif
                        
		                return
		                throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionSystem
	System.Void Raycasting()
		UnityEngine.LayerMask camRaycastLayers = this.camRaycastLayers

		System.Int32 int32 = UnityEngine.LayerMask.op_Implicit(camRaycastLayers) //(LayerMask mask)

		if (int32 != -1)
		    UnityEngine.Transform fPSCamera = this.FPSCamera
		    ulong local6 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Equality(fPSCamera, local6) //(Object x, Object y)

		    if (boolean == False)
		        UnityEngine.Transform fPSCamera2 = this.FPSCamera

		        UnityEngine.Vector3 position = .position
		        UnityEngine.Transform fPSCamera3 = this.FPSCamera
		        System.Single single = position.z

		        UnityEngine.Vector3 forward = .forward
		        UnityEngine.LayerMask camRaycastLayers2 = this.camRaycastLayers
		        System.Single single2 = forward.z

		        System.Int32 int322 = UnityEngine.LayerMask.op_Implicit(camRaycastLayers2) //(LayerMask mask)

		        System.Boolean boolean2 = UnityEngine.Physics.Raycast()
		    endif
            
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionSystem
	System.Void UpdateTriggerEventBroadcasting()
		UnityEngine.Collider characterCollider = this.characterCollider
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(characterCollider, local3) //(Object x, Object y)

		if (boolean != False)
		    UnityEngine.Collider collider = this.c
		    this.characterCollider = collider
		endif
        
		UnityEngine.Collider characterCollider2 = this.characterCollider
		ulong local8 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(characterCollider2, local8) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_183873DA1
        endif
		UnityEngine.Collider characterCollider3 = this.characterCollider
		UnityEngine.Collider collider2 = this.c

		System.Boolean boolean3 = UnityEngine.Object.op_Inequality(characterCollider3, collider2) //(Object x, Object y)

		if (boolean3 == False)
            goto INSN_183873DA1
        endif
		UnityEngine.Collider characterCollider4 = this.characterCollider

		RootMotion.TriggerEventBroadcaster component = characterCollider4.GetComponent<RootMotion.TriggerEventBroadcaster>()
		ulong local17 = 0

		System.Boolean boolean4 = UnityEngine.Object.op_Equality(component, local17) //(Object x, Object y)

		if (boolean4 == False)
            goto INSN_183873C74
        endif
		UnityEngine.Collider characterCollider5 = this.characterCollider

		UnityEngine.GameObject gameObject = characterCollider5.gameObject

		RootMotion.TriggerEventBroadcaster triggerEventBroadcaster = gameObject.AddComponent<RootMotion.TriggerEventBroadcaster>()

		UnityEngine.GameObject gameObject2 = base.gameObject
		triggerEventBroadcaster.target = gameObject2

		INSN_183873C74:
		UnityEngine.Collider lastCollider = this.lastCollider
		ulong local27 = 0

		System.Boolean boolean5 = UnityEngine.Object.op_Inequality(lastCollider, local27) //(Object x, Object y)

		if (boolean5 == False)
            goto INSN_183873DA1
        endif
		UnityEngine.Collider lastCollider2 = this.lastCollider
		UnityEngine.Collider collider3 = this.c

		System.Boolean boolean6 = UnityEngine.Object.op_Inequality(lastCollider2, collider3) //(Object x, Object y)

		if (boolean6 == False)
            goto INSN_183873DA1
        endif
		UnityEngine.Collider lastCollider3 = this.lastCollider
		UnityEngine.Collider characterCollider6 = this.characterCollider

		System.Boolean boolean7 = UnityEngine.Object.op_Inequality(lastCollider3, characterCollider6) //(Object x, Object y)

		if (boolean7 == False)
            goto INSN_183873DA1
        endif
		UnityEngine.Collider lastCollider4 = this.lastCollider

		RootMotion.TriggerEventBroadcaster component2 = lastCollider4.GetComponent<RootMotion.TriggerEventBroadcaster>()
		ulong local40 = 0

		System.Boolean boolean8 = UnityEngine.Object.op_Inequality(component2, local40) //(Object x, Object y)

		if (boolean8 == False)
            goto INSN_183873DA1
        endif

		UnityEngine.Object.Destroy(component2) //(Object obj)

		INSN_183873DA1:
		UnityEngine.Collider characterCollider7 = this.characterCollider
		this.lastCollider = characterCollider7
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionSystem
	System.Void UpdateEffectors()
		RootMotion.FinalIK.FullBodyBipedIK fullBody = this.fullBody
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(fullBody, local3) //(Object x, Object y)

		if (boolean == False)
		    RootMotion.FinalIK.InteractionEffector[] interactionEffectors = this.interactionEffectors
		    ulong local6 = 0

		    while (local6 < interactionEffectors.Length)
		        RootMotion.FinalIK.InteractionEffector interactionEffector = interactionEffectors[local6]

		        UnityEngine.Transform transform = base.transform
		        System.Single speed = this.speed

		        interactionEffector.Update(transform, speed) //(Transform root, Single speed)
		        RootMotion.FinalIK.InteractionEffector[] interactionEffectors2 = this.interactionEffectors
		        local6 += 1
		    endwhile
            

		    if (local6 < interactionEffectors2.Length)
		        RootMotion.FinalIK.InteractionEffector interactionEffector2 = interactionEffectors2[local6]
		        System.Single resetToDefaultsSpeed = this.resetToDefaultsSpeed
		        System.Single local16 = resetToDefaultsSpeed * this.speed

		        System.Boolean boolean2 = interactionEffector2.ResetToDefaults(local16) //(Single speed)
		        RootMotion.FinalIK.InteractionEffector[] interactionEffectors3 = this.interactionEffectors
		        local6 += 1

		        if (interactionEffectors3 == 0)
		        endwhile
                
		        goto INSN_183873A93
                
		    else
		    endif
            
		    return
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionSystem
	System.Void OnPreFBBIK()
		RootMotion.FinalIK.FullBodyBipedIK fullBody = this.fullBody
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(fullBody, local3) //(Object x, Object y)

		if (boolean == False)
		    RootMotion.FinalIK.InteractionLookAt lookAt = this.lookAt
		    RootMotion.FinalIK.LookAtIK lookAtIK = lookAt.ik
		    ulong local8 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(lookAtIK, local8) //(Object x, Object y)
		    ulong local10 = 0

		    if (boolean2 == False)

		        if (lookAt.firstFBBIKSolve != local10)
		            RootMotion.FinalIK.LookAtIK lookAtIK2 = lookAt.ik
		            RootMotion.FinalIK.IKSolverLookAt solver = lookAtIK2.solver
		            System.Single headWeight = solver.headWeight
		            System.Single eyesWeight = solver.eyesWeight
		            solver.headWeight = local10
		            RootMotion.FinalIK.LookAtIK lookAtIK3 = lookAt.ik
		            RootMotion.FinalIK.IKSolverLookAt solver2 = lookAtIK3.solver
		            solver2.eyesWeight = local10
		            RootMotion.FinalIK.LookAtIK lookAtIK4 = lookAt.ik
		            RootMotion.FinalIK.IKSolverLookAt solver3 = lookAtIK4.solver

		            solver3.Update()
		            RootMotion.FinalIK.LookAtIK lookAtIK5 = lookAt.ik
		            RootMotion.FinalIK.IKSolverLookAt solver4 = lookAtIK5.solver
		            solver4.headWeight = headWeight
		            RootMotion.FinalIK.LookAtIK lookAtIK6 = lookAt.ik
		            RootMotion.FinalIK.IKSolverLookAt solver5 = lookAtIK6.solver
		            solver5.eyesWeight = eyesWeight
		        endif
                
		        RootMotion.FinalIK.FullBodyBipedIK fullBody2 = this.fullBody
		        ulong local26 = 0

		        System.Boolean boolean3 = UnityEngine.Object.op_Equality(fullBody2, local26) //(Object x, Object y)

		        if (boolean3 != False)
                    goto INSN_183871BA7
                endif
		        RootMotion.FinalIK.InteractionEffector[] interactionEffectors = this.interactionEffectors

		        while (local10 < interactionEffectors.Length)
		            RootMotion.FinalIK.InteractionEffector interactionEffector = interactionEffectors[local10]

		            UnityEngine.Transform transform = base.transform
		            System.Single speed = this.speed

		            interactionEffector.Update(transform, speed) //(Transform root, Single speed)
		            RootMotion.FinalIK.InteractionEffector[] interactionEffectors2 = this.interactionEffectors
		            local10 += 1
		        endwhile
                

		        if (local10 < interactionEffectors2.Length)
		            RootMotion.FinalIK.InteractionEffector interactionEffector2 = interactionEffectors2[local10]
		            System.Single resetToDefaultsSpeed = this.resetToDefaultsSpeed
		            System.Single local38 = resetToDefaultsSpeed * this.speed

		            System.Boolean boolean4 = interactionEffector2.ResetToDefaults(local38) //(Single speed)
		            RootMotion.FinalIK.InteractionEffector[] interactionEffectors3 = this.interactionEffectors
		            local10 += 1

		            if (interactionEffectors3 == 0)
		            endwhile
                    
		            goto INSN_183871BA7
                    
		        else
		        endif
                
		        return
		    endif
            
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionSystem
	System.Void OnPostFBBIK()
		RootMotion.FinalIK.FullBodyBipedIK fullBody = this.fullBody
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(fullBody, local3) //(Object x, Object y)

		if (boolean == False)
		    RootMotion.FinalIK.InteractionEffector[] interactionEffectors = this.interactionEffectors
		    ulong local6 = 0
		    ulong local7 = 0

		    while (local7 < interactionEffectors.Length)
		        RootMotion.FinalIK.InteractionEffector interactionEffector = interactionEffectors[local6]

		        interactionEffector.OnPostFBBIK()
		        RootMotion.FinalIK.InteractionEffector[] interactionEffectors2 = this.interactionEffectors
		        local6 += 1
		        local7 = local6
		    endwhile
            
		    RootMotion.FinalIK.InteractionLookAt lookAt = this.lookAt
		    RootMotion.FinalIK.LookAtIK lookAtIK = lookAt.ik
		    ulong local14 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(lookAtIK, local14) //(Object x, Object y)

		    if (boolean2 != False)
                goto INSN_1838718C8
            endif

		    if (lookAt.firstFBBIKSolve == boolean2)
                goto INSN_1838718C8
            endif
		    RootMotion.FinalIK.LookAtIK lookAtIK2 = lookAt.ik
		    RootMotion.FinalIK.IKSolverLookAt solver = lookAtIK2.solver
		    System.Single bodyWeight = solver.bodyWeight
		    solver.bodyWeight = 0
		    RootMotion.FinalIK.LookAtIK lookAtIK3 = lookAt.ik
		    RootMotion.FinalIK.IKSolverLookAt solver2 = lookAtIK3.solver

		    solver2.Update()
		    RootMotion.FinalIK.LookAtIK lookAtIK4 = lookAt.ik
		    RootMotion.FinalIK.IKSolverLookAt solver3 = lookAtIK4.solver
		    solver3.bodyWeight = bodyWeight
		    lookAt.firstFBBIKSolve = False

		    INSN_1838718C8:
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionSystem
	System.Void OnFixTransforms()
		RootMotion.FinalIK.InteractionLookAt lookAt = this.lookAt
		RootMotion.FinalIK.LookAtIK lookAtIK = lookAt.ik
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(lookAtIK, local4) //(Object x, Object y)

		if (boolean == False)
		    RootMotion.FinalIK.LookAtIK lookAtIK2 = lookAt.ik

		    if ( != 0)
		        RootMotion.FinalIK.IKSolverLookAt solver = lookAtIK2.solver

		        System.Int32 version = solver.GetVersion()
		        return
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionSystem
	System.Void OnDestroy()
		RootMotion.FinalIK.FullBodyBipedIK fullBody = this.fullBody
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(fullBody, local3) //(Object x, Object y)

		if (boolean == False)
		    RootMotion.FinalIK.FullBodyBipedIK fullBody2 = this.fullBody
		    RootMotion.FinalIK.IKSolverFullBodyBiped solver = fullBody2.solver
		    RootMotion.FinalIK.IKSolver/UpdateDelegate onPreUpdate = solver.OnPreUpdate
		    RootMotion.FinalIK.IKSolver/UpdateDelegate updateDelegate = new RootMotion.FinalIK.IKSolver/UpdateDelegate()

		    updateDelegate..ctor(this, {'OnPreFBBIK' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    System.Delegate delegate = System.Delegate.Remove(onPreUpdate, updateDelegate) //(Delegate source, Delegate value)
		    ulong local12 = 0

		    if (delegate != 0)

		        if (delegate == 0)
                    goto INSN_183871556
                endif
		    endif
            
		    solver.OnPreUpdate = local12
		    RootMotion.FinalIK.FullBodyBipedIK fullBody3 = this.fullBody
		    RootMotion.FinalIK.IKSolverFullBodyBiped solver2 = fullBody3.solver
		    RootMotion.FinalIK.IKSolver/UpdateDelegate onPostUpdate = solver2.OnPostUpdate
		    RootMotion.FinalIK.IKSolver/UpdateDelegate updateDelegate2 = new RootMotion.FinalIK.IKSolver/UpdateDelegate()

		    updateDelegate2..ctor(this, {'OnPostFBBIK' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    System.Delegate delegate2 = System.Delegate.Remove(onPostUpdate, updateDelegate2) //(Delegate source, Delegate value)

		    if (delegate2 == 0)
                goto INSN_1838712D6
            endif

		    if (delegate2 == 0)
                goto INSN_18387154A
            endif

		    INSN_1838712D6:
		    solver2.OnPostUpdate = delegate2
		    RootMotion.FinalIK.FullBodyBipedIK fullBody4 = this.fullBody
		    RootMotion.FinalIK.IKSolverFullBodyBiped solver3 = fullBody4.solver
		    RootMotion.FinalIK.IKSolver/UpdateDelegate updateDelegate3 = new RootMotion.FinalIK.IKSolver/UpdateDelegate()

		    updateDelegate3..ctor(this, {'OnFixTransforms' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    System.Delegate delegate3 = System.Delegate.Remove(onPostUpdate, updateDelegate3) //(Delegate source, Delegate value)

		    if (delegate3 == 0)
                goto INSN_183871359
            endif

		    if (delegate3 == 0)
                goto INSN_18387153E
            endif

		    INSN_183871359:
		    solver3.OnFixTransforms = delegate3
		    RootMotion.FinalIK.InteractionSystem/InteractionDelegate onInteractionStart = this.OnInteractionStart
		    RootMotion.FinalIK.InteractionSystem/InteractionDelegate interactionDelegate = new RootMotion.FinalIK.InteractionSystem/InteractionDelegate()

		    interactionDelegate..ctor(this, {'LookAtInteraction' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    System.Delegate delegate4 = System.Delegate.Remove(onInteractionStart, interactionDelegate) //(Delegate source, Delegate value)

		    if (delegate4 == 0)
                goto INSN_1838713B9
            endif

		    if (delegate4 == 0)
                goto INSN_183871532
            endif

		    INSN_1838713B9:
		    this.OnInteractionStart = delegate4
		    RootMotion.FinalIK.InteractionSystem/InteractionDelegate onInteractionPause = this.OnInteractionPause
		    RootMotion.FinalIK.InteractionSystem/InteractionDelegate interactionDelegate2 = new RootMotion.FinalIK.InteractionSystem/InteractionDelegate()

		    interactionDelegate2..ctor(this, {'InteractionPause' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    System.Delegate delegate5 = System.Delegate.Remove(onInteractionPause, interactionDelegate2) //(Delegate source, Delegate value)

		    if (delegate5 == 0)
                goto INSN_18387141B
            endif

		    if (delegate5 == 0)
                goto INSN_183871526
            endif

		    INSN_18387141B:
		    this.OnInteractionPause = delegate5
		    RootMotion.FinalIK.InteractionSystem/InteractionDelegate onInteractionResume = this.OnInteractionResume
		    RootMotion.FinalIK.InteractionSystem/InteractionDelegate interactionDelegate3 = new RootMotion.FinalIK.InteractionSystem/InteractionDelegate()

		    interactionDelegate3..ctor(this, {'InteractionResume' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    System.Delegate delegate6 = System.Delegate.Remove(onInteractionResume, interactionDelegate3) //(Delegate source, Delegate value)

		    if (delegate6 == 0)
                goto INSN_18387147D
            endif

		    if (delegate6 == 0)
                goto INSN_18387151A
            endif

		    INSN_18387147D:
		    this.OnInteractionResume = delegate6
		    RootMotion.FinalIK.InteractionSystem/InteractionDelegate onInteractionStop = this.OnInteractionStop
		    RootMotion.FinalIK.InteractionSystem/InteractionDelegate interactionDelegate4 = new RootMotion.FinalIK.InteractionSystem/InteractionDelegate()

		    interactionDelegate4..ctor(this, {'InteractionStop' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    System.Delegate delegate7 = System.Delegate.Remove(onInteractionStop, interactionDelegate4) //(Delegate source, Delegate value)

		    if (delegate7 == 0)
                goto INSN_1838714DB
            endif

		    if (delegate7 == 0)
                goto INSN_183871511
            endif

		    INSN_1838714DB:
		    this.OnInteractionStop = delegate7
		endif
        
		return
		throw new System.NullReferenceException()

		INSN_18387153E:



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionSystem
	System.Boolean IsValid(System.Boolean log)
		RootMotion.FinalIK.FullBodyBipedIK fullBody = this.fullBody
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(fullBody, local4) //(Object x, Object y)

		if (boolean == False)

		    if (this.initiated != boolean)
		        return True
		    endif
            

		    if (log == False)
                goto INSN_183870EA5
            endif

		    UnityEngine.Transform transform = base.transform
		else

		    if (log != False)

		        UnityEngine.Transform transform2 = base.transform
		    endif
            
		    ulong local11 = 0

		    RootMotion.Warning.Log("FBBIK is null. Will not update the InteractionSystem", transform2, local11) //(String message, Transform context, Boolean logInEditMode)
		endif
        
		ulong local12 = 0
		return local12



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionSystem
	System.Boolean TriggerIndexIsValid(System.Int32 index)
		System.Collections.Generic.List`1<RootMotion.FinalIK.InteractionTrigger> triggersInRange = this.<triggersInRange>k__BackingField
		System.Int32 _size = triggersInRange._size

		if (index < _size)
		    ulong local4 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = triggersInRange._items
		    T t = _items[index]

		    System.Boolean boolean = UnityEngine.Object.op_Equality()

		    if (boolean == False)
		        return True
		    endif
            

		    UnityEngine.Transform transform = base.transform
		else

		    UnityEngine.Transform transform2 = base.transform
		endif
        
		ulong local15 = 0

		RootMotion.Warning.Log("Index out of range.", transform2, local15) //(String message, Transform context, Boolean logInEditMode)
		ulong local16 = 0
		return local16
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionSystem
	System.Void .ctor()
		this.targetTag = ""
		this.fadeInTime = 0.3
		this.speed = 1
		this.resetToDefaultsSpeed = 1
		this.camRaycastDistance = 1
		System.Collections.Generic.List`1<RootMotion.FinalIK.InteractionTrigger> list = new System.Collections.Generic.List`1<RootMotion.FinalIK.InteractionTrigger>()

		list..ctor()
		this.inContact = list
		System.Collections.Generic.List`1<System.Int32> list2 = new System.Collections.Generic.List`1<System.Int32>()

		list2..ctor()
		this.bestRangeIndexes = list2
		RootMotion.FinalIK.InteractionLookAt interactionLookAt = new RootMotion.FinalIK.InteractionLookAt()
		interactionLookAt.lerpSpeed = 5
		interactionLookAt.weightSpeed = 1

		interactionLookAt..ctor()
		this.lookAt = interactionLookAt
		RootMotion.FinalIK.InteractionEffector[] local5 = new RootMotion.FinalIK.InteractionEffector[9]
		RootMotion.FinalIK.InteractionEffector interactionEffector = new RootMotion.FinalIK.InteractionEffector()
		ulong local8 = 0

		interactionEffector..ctor(local8) //(FullBodyBipedEffector effectorType)

		if (interactionEffector != 0)

		    if (interactionEffector == 0)
                goto INSN_183874624
            endif
		endif
        
		local5[0] = interactionEffector
		RootMotion.FinalIK.InteractionEffector interactionEffector2 = new RootMotion.FinalIK.InteractionEffector()
		System.Int32 7 = 7

		interactionEffector2..ctor(7) //(FullBodyBipedEffector effectorType)

		if (interactionEffector2 == 0)
            goto INSN_18387438E
        endif

		if (interactionEffector2 == 0)
            goto INSN_183874644
        endif

		INSN_18387438E:
		local5[1] = interactionEffector2
		RootMotion.FinalIK.InteractionEffector interactionEffector3 = new RootMotion.FinalIK.InteractionEffector()
		System.Int32 5 = 5

		interactionEffector3..ctor(5) //(FullBodyBipedEffector effectorType)

		if (interactionEffector3 == 0)
            goto INSN_1838743E2
        endif

		if (interactionEffector3 == 0)
            goto INSN_183874664
        endif

		INSN_1838743E2:
		local5[2] = interactionEffector3
		RootMotion.FinalIK.InteractionEffector interactionEffector4 = new RootMotion.FinalIK.InteractionEffector()
		System.Int32 1 = 1

		interactionEffector4..ctor(1) //(FullBodyBipedEffector effectorType)

		if (interactionEffector4 == 0)
            goto INSN_183874436
        endif

		if (interactionEffector4 == 0)
            goto INSN_183874684
        endif

		INSN_183874436:
		local5[3] = interactionEffector4
		RootMotion.FinalIK.InteractionEffector interactionEffector5 = new RootMotion.FinalIK.InteractionEffector()
		System.Int32 3 = 3

		interactionEffector5..ctor(3) //(FullBodyBipedEffector effectorType)

		if (interactionEffector5 == 0)
            goto INSN_18387448A
        endif

		if (interactionEffector5 == 0)
            goto INSN_1838746A4
        endif

		INSN_18387448A:
		local5[4] = interactionEffector5
		RootMotion.FinalIK.InteractionEffector interactionEffector6 = new RootMotion.FinalIK.InteractionEffector()
		System.Int32 8 = 8

		interactionEffector6..ctor(8) //(FullBodyBipedEffector effectorType)

		if (interactionEffector6 == 0)
            goto INSN_1838744DE
        endif

		if (interactionEffector6 == 0)
            goto INSN_1838746C4
        endif

		INSN_1838744DE:
		local5[5] = interactionEffector6
		RootMotion.FinalIK.InteractionEffector interactionEffector7 = new RootMotion.FinalIK.InteractionEffector()
		System.Int32 6 = 6

		interactionEffector7..ctor(6) //(FullBodyBipedEffector effectorType)

		if (interactionEffector7 == 0)
            goto INSN_183874532
        endif

		if (interactionEffector7 == 0)
            goto INSN_1838746E4
        endif

		INSN_183874532:
		local5[6] = interactionEffector7
		RootMotion.FinalIK.InteractionEffector interactionEffector8 = new RootMotion.FinalIK.InteractionEffector()
		System.Int32 2 = 2

		interactionEffector8..ctor(2) //(FullBodyBipedEffector effectorType)

		if (interactionEffector8 == 0)
            goto INSN_183874586
        endif

		if (interactionEffector8 == 0)
            goto INSN_183874704
        endif

		INSN_183874586:
		local5[7] = interactionEffector8
		RootMotion.FinalIK.InteractionEffector interactionEffector9 = new RootMotion.FinalIK.InteractionEffector()
		System.Int32 4 = 4

		interactionEffector9..ctor(4) //(FullBodyBipedEffector effectorType)

		if (interactionEffector9 == 0)
            goto INSN_1838745DA
        endif

		if (interactionEffector9 == 0)
            goto INSN_183874724
        endif

		INSN_1838745DA:
		local5[8] = interactionEffector9
		this.interactionEffectors = local5

		base..ctor()
		return
		throw new System.NullReferenceException()

		INSN_183874624:

		INSN_183874644:

		INSN_183874664:

		INSN_183874684:

		INSN_1838746A4:

		INSN_1838746C4:

		INSN_1838746E4:

		INSN_183874704:

		INSN_183874724:


