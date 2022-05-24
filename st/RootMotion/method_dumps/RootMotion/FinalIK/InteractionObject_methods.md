Type: InteractionObject


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionObject
	System.Void OpenUserManual()

		UnityEngine.Application.OpenURL("http://www.root-motion.com/finalikdox/html/page10.html") //(String url)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionObject
	System.Void OpenScriptReference()

		UnityEngine.Application.OpenURL("http://www.root-motion.com/finalikdox/html/class_root_motion_1_1_final_i_k_1_1_interaction_object.html") //(String url)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionObject
	System.Void OpenTutorial1()

		UnityEngine.Application.OpenURL("https://www.youtube.com/watch?v=r5jiZnsDH3M") //(String url)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionObject
	System.Void OpenTutorial2()

		UnityEngine.Application.OpenURL("https://www.youtube.com/watch?v=eP9-zycoHLk") //(String url)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionObject
	System.Void OpenTutorial3()

		UnityEngine.Application.OpenURL("https://www.youtube.com/watch?v=sQfB2RcT1T4&index=14&list=PLVxSIA1OaTOu8Nos3CalXbJ2DrKnntMv6") //(String url)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionObject
	System.Void OpenTutorial4()

		UnityEngine.Application.OpenURL("https://www.youtube.com/watch?v=-TDZpNjt2mk&index=15&list=PLVxSIA1OaTOu8Nos3CalXbJ2DrKnntMv6") //(String url)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionObject
	System.Void SupportGroup()

		UnityEngine.Application.OpenURL("https://groups.google.com/forum/#!forum/final-ik") //(String url)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionObject
	System.Void ASThread()

		if (constant1 == 0)
		endif
        

		UnityEngine.Application.OpenURL("http://forum.unity3d.com/threads/final-ik-full-body-ik-aim-look-at-fabrik-ccd-ik-1-0-released.222685/") //(String url)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionObject
	System.Single get_length()
		System.Single length = this.<length>k__BackingField
		return length



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionObject
	System.Void set_length(System.Single value)
		this.<length>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionObject
	RootMotion.FinalIK.InteractionSystem get_lastUsedInteractionSystem()
		RootMotion.FinalIK.InteractionSystem lastUsedInteractionSystem = this.<lastUsedInteractionSystem>k__BackingField
		return lastUsedInteractionSystem



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionObject
	System.Void set_lastUsedInteractionSystem(RootMotion.FinalIK.InteractionSystem value)
		this.<lastUsedInteractionSystem>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionObject
	System.Void Initiate()
		RootMotion.FinalIK.InteractionObject/WeightCurve[] weightCurves = this.weightCurves
		ulong local2 = 0

		while (local2 < weightCurves.Length)
		    RootMotion.FinalIK.InteractionObject/WeightCurve weightCurve = weightCurves[local2]
		    UnityEngine.AnimationCurve curve = weightCurve.curve

		    System.Int32 length = curve.length

		    if (length > 0)
		        RootMotion.FinalIK.InteractionObject/WeightCurve[] weightCurves2 = this.weightCurves
		        RootMotion.FinalIK.InteractionObject/WeightCurve weightCurve2 = weightCurves2[local2]
		        UnityEngine.AnimationCurve curve2 = weightCurve2.curve

		        UnityEngine.Keyframe[] keys = curve2.keys
		        RootMotion.FinalIK.InteractionObject/WeightCurve[] weightCurves3 = this.weightCurves
		        RootMotion.FinalIK.InteractionObject/WeightCurve weightCurve3 = weightCurves3[local2]
		        UnityEngine.AnimationCurve curve3 = weightCurve3.curve

		        System.Int32 length2 = curve3.length
		        ulong local17 = 0
		        System.Int64 local18 = length2 * 28
		        local18 += 32
		        local18 += keys

		        [instruction error - managed method being called is null]
		        System.Single length3 = this.<length>k__BackingField

		        System.Single single = UnityEngine.Mathf.Clamp(length3, local17, length3) //(Single value, Single min, Single max)
		        this.<length>k__BackingField = single
		    endif
            
		    RootMotion.FinalIK.InteractionObject/WeightCurve[] weightCurves4 = this.weightCurves
		    local2 += 1
		endwhile
        
		RootMotion.FinalIK.InteractionObject/InteractionEvent[] events = this.events

		if (local2 < events.Length)
		    System.Single length4 = this.<length>k__BackingField
		    RootMotion.FinalIK.InteractionObject/InteractionEvent interactionEvent = events[local2]
		    System.Single time = interactionEvent.time

		    System.Single single2 = UnityEngine.Mathf.Clamp(length4, time, length4) //(Single value, Single min, Single max)
		    local2 += 1
		    this.<length>k__BackingField = single2
		    RootMotion.FinalIK.InteractionObject/InteractionEvent[] events2 = this.events

		    if (events2 == 0)
		    endwhile
            
		    goto INSN_18386F5EE
            
		else
		    UnityEngine.Transform otherTargetsRoot = this.otherTargetsRoot
		    ulong local32 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Inequality(otherTargetsRoot, local32) //(Object x, Object y)

		    if (boolean == False)

		        UnityEngine.Transform transform = base.transform
		    else
		        UnityEngine.Transform otherTargetsRoot2 = this.otherTargetsRoot
		    endif
            

		    RootMotion.FinalIK.InteractionTarget[] componentsInChildren = otherTargetsRoot2.GetComponentsInChildren<RootMotion.FinalIK.InteractionTarget>()
		    this.targets = componentsInChildren
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionObject
	UnityEngine.Transform get_lookAtTarget()
		UnityEngine.Transform otherLookAtTarget = this.otherLookAtTarget
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(otherLookAtTarget, local3) //(Object x, Object y)

		if (boolean == False)

		    UnityEngine.Transform transform = base.transform
		    return transform
		endif
        
		UnityEngine.Transform otherLookAtTarget2 = this.otherLookAtTarget
		return otherLookAtTarget2



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionObject
	RootMotion.FinalIK.InteractionTarget GetTarget(RootMotion.FinalIK.FullBodyBipedEffector effectorType, RootMotion.FinalIK.InteractionSystem interactionSystem)
		System.Int32 local3 = effectorType.value__

		System.String tag = interactionSystem.tag
		System.String empty = System.String.Empty

		[instruction error - managed method being called is null]

		if (tag == 0)

		    System.String tag2 = interactionSystem.tag

		    [instruction error - managed method being called is null]

		    if (tag2 == 0)
		        RootMotion.FinalIK.InteractionTarget[] targets = this.targets
		        ulong local12 = 0
		        System.Int32 length = targets.Length

		        if (local12 >= length)
                    goto INSN_18386EE46
                endif
		        RootMotion.FinalIK.InteractionTarget interactionTarget = targets[local12]

		        if (interactionTarget.effectorType == local3)

		            System.String tag3 = interactionTarget.tag

		            System.String tag4 = interactionSystem.tag

		            [instruction error - managed method being called is null]

		            if (tag4 != 0)
                        goto INSN_18386EDF9
                    endif
		        endif
                
		        local12 += 1

		        INSN_18386EDF9:
		        return interactionTarget
		    endif
            
		    RootMotion.FinalIK.InteractionTarget[] targets2 = this.targets
		    ulong local21 = 0
		    System.Int32 length2 = targets2.Length

		    while (local21 < length2)
		        RootMotion.FinalIK.InteractionTarget interactionTarget2 = targets2[local21]

		        if (interactionTarget2.effectorType != local3)
		            local21 += 1
		        endwhile
                
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionObject
	System.Boolean CurveUsed(RootMotion.FinalIK.InteractionObject/WeightCurve/Type type)
		ulong local2 = 0
		System.Int32 local3 = type.value__
		RootMotion.FinalIK.InteractionObject/WeightCurve[] weightCurves = this.weightCurves
		System.Int32 length = weightCurves.Length

		while (local2 < length)
		    RootMotion.FinalIK.InteractionObject/WeightCurve weightCurve = weightCurves[local2]

		    if (weightCurve.type == local3)
                goto INSN_18386EC2B
            endif
		    local2 += 1
		endwhile
        
		RootMotion.FinalIK.InteractionObject/Multiplier[] multipliers = this.multipliers
		System.Int32 length2 = multipliers.Length

		while (local2 < length2)
		    RootMotion.FinalIK.InteractionObject/Multiplier multiplier = multipliers[local2]

		    if (multiplier.result != local3)
		        local2 += 1
		    endwhile
            
		    goto INSN_18386EC33
            
		    return True

		    INSN_18386EC33:
		    ulong local10 = 0
		    return local10
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionObject
	RootMotion.FinalIK.InteractionTarget[] GetTargets()
		RootMotion.FinalIK.InteractionTarget[] targets = this.targets
		return targets



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionObject
	UnityEngine.Transform GetTarget(RootMotion.FinalIK.FullBodyBipedEffector effectorType, System.String tag)
		System.Int32 local3 = effectorType.value__
		System.String empty = System.String.Empty

		[instruction error - managed method being called is null]

		if (String == 0)

		    [instruction error - managed method being called is null]

		    if (String == 0)
		        RootMotion.FinalIK.InteractionTarget[] targets = this.targets
		        ulong local8 = 0

		        while (local8 < targets.Length)
		            RootMotion.FinalIK.InteractionTarget interactionTarget = targets[local8]

		            if (interactionTarget.effectorType == local3)

		                System.String tag = interactionTarget.tag

		                [instruction error - managed method being called is null]

		                if (tag != 0)
                            goto INSN_18386F005
                        endif
		            endif
                    
		            RootMotion.FinalIK.InteractionTarget[] targets2 = this.targets
		            local8 += 1
		        endwhile
                
		        goto INSN_18386F079
                
		        RootMotion.FinalIK.InteractionTarget[] targets3 = this.targets
		        RootMotion.FinalIK.InteractionTarget interactionTarget2 = targets3[local8]

		        UnityEngine.Transform transform = interactionTarget2.transform
		        return transform
		    endif
            
		    RootMotion.FinalIK.InteractionTarget[] targets4 = this.targets
		    ulong local19 = 0
		    System.Int32 length = targets4.Length

		    while (local19 < length)
		        RootMotion.FinalIK.InteractionTarget interactionTarget3 = targets4[local19]

		        if (interactionTarget3.effectorType != local3)
		            local19 += 1
		        endwhile
                
		        goto INSN_18386F079
                
		    endwhile
            
		    goto INSN_18386F07E
            

		    INSN_18386F07E:
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionObject
	System.Void OnStartInteraction(RootMotion.FinalIK.InteractionSystem interactionSystem)
		this.<lastUsedInteractionSystem>k__BackingField = interactionSystem



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionObject
	System.Void Apply(RootMotion.FinalIK.IKSolverFullBodyBiped solver, RootMotion.FinalIK.FullBodyBipedEffector effector, RootMotion.FinalIK.InteractionTarget target, System.Single timer, System.Single weight)
		System.Int32 local6 = effector.value__
		RootMotion.FinalIK.InteractionObject/WeightCurve[] weightCurves = this.weightCurves
		ulong local8 = 0

		while (local8 < weightCurves.Length)
		    ulong local10 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Equality(target, local10) //(Object x, Object y)

		    if (boolean != False)
		    else
		        RootMotion.FinalIK.InteractionObject/WeightCurve[] weightCurves2 = this.weightCurves
		        RootMotion.FinalIK.InteractionObject/WeightCurve weightCurve = weightCurves2[local8]
		        RootMotion.FinalIK.InteractionObject/WeightCurve/Type type = weightCurve.type

		        System.Single value = target.GetValue(type) //(Type curveType)
		    endif
            
		    RootMotion.FinalIK.InteractionObject/WeightCurve[] weightCurves3 = this.weightCurves
		    RootMotion.FinalIK.InteractionObject/WeightCurve weightCurve2 = weightCurves3[local8]
		    RootMotion.FinalIK.InteractionObject/WeightCurve/Type type2 = weightCurve2.type

		    System.Single value2 = weightCurve2.GetValue()
		    System.Int32 local22 = type2.value__

		    this.Apply()
		    RootMotion.FinalIK.InteractionObject/WeightCurve[] weightCurves4 = this.weightCurves
		    local8 += 1
		endwhile
        
		RootMotion.FinalIK.InteractionObject/Multiplier[] multipliers = this.multipliers

		while (local8 < multipliers.Length)
		    RootMotion.FinalIK.InteractionObject/Multiplier multiplier = multipliers[local8]
		    RootMotion.FinalIK.InteractionObject/WeightCurve/Type result = multiplier.result

		    if (multiplier.curve == result)
		        local27 = curve

		        System.String string = local27.ToString()
		        local30 = local27
		        multiplier.curve = local30

		        System.String string2 = System.String.Concat("InteractionObject Multiplier 'Curve' ", string, "and 'Result' are the same.") //(String str0, String str1, String str2)

		        UnityEngine.Transform transform = base.transform
		        ulong local35 = 0

		        RootMotion.Warning.Log(string2, transform, local35) //(String message, Transform context, Boolean logInEditMode)
		    endif
            
		    RootMotion.FinalIK.InteractionObject/Multiplier multiplier2 = multipliers[local8]
		    RootMotion.FinalIK.InteractionObject/WeightCurve/Type curve = multiplier2.curve

		    System.Int32 weightCurveIndex = this.GetWeightCurveIndex(curve) //(Type weightCurveType)

		    if (weightCurveIndex != -1)
                goto INSN_18386E378
            endif
		    RootMotion.FinalIK.InteractionObject/Multiplier[] multipliers2 = this.multipliers
		    RootMotion.FinalIK.InteractionObject/Multiplier multiplier3 = multipliers2[local8]
		    local44 = curve

		    System.String string3 = local44.ToString()
		    local47 = local44
		    multiplier3.curve = local47

		    System.String string4 = System.String.Concat("InteractionObject Multiplier curve ", string3, "does not exist.") //(String str0, String str1, String str2)

		    UnityEngine.Transform transform2 = base.transform
		    ulong local52 = 0

		    RootMotion.Warning.Log(string4, transform2, local52) //(String message, Transform context, Boolean logInEditMode)

		    INSN_18386E378:
		    ulong local54 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(target, local54) //(Object x, Object y)

		    if (boolean2 == False)
                goto INSN_18386E3AC
            endif

		    INSN_18386E3AC:
		    RootMotion.FinalIK.InteractionObject/Multiplier[] multipliers3 = this.multipliers
		    RootMotion.FinalIK.InteractionObject/Multiplier multiplier4 = multipliers3[]
		    RootMotion.FinalIK.InteractionObject/WeightCurve/Type result2 = multiplier4.result

		    System.Single value3 = target.GetValue(result2) //(Type curveType)
		    RootMotion.FinalIK.InteractionObject/Multiplier[] multipliers4 = this.multipliers
		    RootMotion.FinalIK.InteractionObject/Multiplier multiplier5 = multipliers4[]
		    RootMotion.FinalIK.InteractionObject/WeightCurve/Type result3 = multiplier5.result
		    RootMotion.FinalIK.InteractionObject/WeightCurve[] weightCurves5 = this.weightCurves
		    RootMotion.FinalIK.InteractionObject/WeightCurve weightCurve3 = weightCurves5[string4]

		    System.Single value4 = multiplier5.GetValue()
		    System.Int32 local68 = result3.value__

		    this.Apply()
		    RootMotion.FinalIK.InteractionObject/Multiplier[] multipliers5 = this.multipliers
		    local8 += 1
		endwhile
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionObject
	System.Single GetValue(RootMotion.FinalIK.InteractionObject/WeightCurve/Type weightCurveType, RootMotion.FinalIK.InteractionTarget target, System.Single timer)
		System.Int32 local4 = weightCurveType.value__
		RootMotion.FinalIK.InteractionObject/WeightCurve[] weightCurves = this.weightCurves
		ulong local6 = 0
		System.Int32 length = weightCurves.Length

		while (local6 < length)
		    RootMotion.FinalIK.InteractionObject/WeightCurve weightCurve = weightCurves[local6]

		    if (weightCurve.type != local4)
		        local6 += 1
		    endwhile
            
		    goto INSN_18386F212
            

		    if (local6 == -1)
                goto INSN_18386F212
            endif
		    ulong local10 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Equality(target, local10) //(Object x, Object y)

		    if (boolean == False)
                goto INSN_18386F19F
            endif

		    INSN_18386F19F:

		    System.Single value = target.GetValue()
		    RootMotion.FinalIK.InteractionObject/WeightCurve[] weightCurves2 = this.weightCurves
		    RootMotion.FinalIK.InteractionObject/WeightCurve weightCurve2 = weightCurves2[local6]

		    System.Single value2 = weightCurve2.GetValue(timer) //(Single timer)
		    return value2

		    INSN_18386F212:

		    while (local6 < )

		        if ( == local4)
		              = local6.

		            System.Int32 weightCurveIndex = .GetWeightCurveIndex(local6) //(Type weightCurveType)

		            if (weightCurveIndex != -1)
                        goto INSN_18386F28B
                    endif
		        endif
                
		        local6 += 1
		    endwhile
            
		    goto INSN_18386F338
            
		    ulong local21 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(target, local21) //(Object x, Object y)

		    if (boolean2 == False)
                goto INSN_18386F2C4
            endif

		    INSN_18386F2C4:
		    ulong local24 = 0

		    System.Single value3 = target.GetValue()

		    System.Single value4 = local24.GetValue()

		    INSN_18386F338:
		    throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionObject
	UnityEngine.Transform get_targetsRoot()
		UnityEngine.Transform otherTargetsRoot = this.otherTargetsRoot
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(otherTargetsRoot, local3) //(Object x, Object y)

		if (boolean == False)

		    UnityEngine.Transform transform = base.transform
		    return transform
		endif
        
		UnityEngine.Transform otherTargetsRoot2 = this.otherTargetsRoot
		return otherTargetsRoot2



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionObject
	System.Void Start()

		this.Initiate()
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionObject
	System.Void Apply(RootMotion.FinalIK.IKSolverFullBodyBiped solver, RootMotion.FinalIK.FullBodyBipedEffector effector, RootMotion.FinalIK.InteractionObject/WeightCurve/Type type, System.Single value, System.Single weight)
		System.Int32 local6 = effector.value__
		System.Int32 local7 = type.value__

		if (local7 <= 11)
		     += constant5

		    RootMotion.FinalIK.IKEffector effector = solver.GetEffector()
		    ulong local10 = 0

		    RootMotion.FinalIK.IKEffector effector2 = solver.GetEffector()
		    System.Single positionWeight = effector2.positionWeight

		    System.Single single = UnityEngine.Mathf.Lerp(positionWeight, local6, local10) //(Single a, Single b, Single t)
		    effector.positionWeight = single
		endif
        
		return

		RootMotion.FinalIK.IKEffector effector3 = solver.GetEffector()

		RootMotion.FinalIK.IKEffector effector4 = solver.GetEffector()

		System.Single single2 = UnityEngine.Mathf.Lerp()
		effector3.rotationWeight = single2

		RootMotion.FinalIK.IKEffector effector5 = solver.GetEffector()
		UnityEngine.Vector3 position = effector3.position

		System.Boolean boolean = UnityEngine.Object.op_Inequality()

		if (boolean != False)
		else
		    UnityEngine.Transform root = solver.root
		endif
        

		UnityEngine.Quaternion rotation = position.rotation

		UnityEngine.Vector3 right = UnityEngine.Vector3.right

		UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		System.Single single3 = vector3.z
		effector5.position.z = single3

		RootMotion.FinalIK.IKEffector effector6 = solver.GetEffector()
		UnityEngine.Vector3 position2 = effector3.position

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality()

		if (boolean2 == False)
            goto INSN_18386E822
        endif

		INSN_18386E822:
		UnityEngine.Transform root2 = solver.root

		UnityEngine.Quaternion rotation2 = position2.rotation

		UnityEngine.Vector3 up = UnityEngine.Vector3.up

		UnityEngine.Vector3 vector32 = UnityEngine.Quaternion.op_Multiply()
		System.Single single4 = vector32.z
		effector6.position.z = single4

		RootMotion.FinalIK.IKEffector effector7 = solver.GetEffector()
		UnityEngine.Vector3 position3 = effector3.position

		System.Boolean boolean3 = UnityEngine.Object.op_Inequality()

		if (boolean3 == False)
            goto INSN_18386E93C
        endif

		INSN_18386E93C:
		UnityEngine.Transform root3 = solver.root

		UnityEngine.Quaternion rotation3 = position3.rotation

		UnityEngine.Vector3 forward = UnityEngine.Vector3.forward

		UnityEngine.Vector3 vector33 = UnityEngine.Quaternion.op_Multiply()
		System.Single single5 = vector33.z
		effector7.position.z = single5

		RootMotion.FinalIK.FBIKChain chain = solver.GetChain()

		RootMotion.FinalIK.FBIKChain chain2 = solver.GetChain()

		System.Single single6 = UnityEngine.Mathf.Lerp()
		chain.pull = single6

		RootMotion.FinalIK.FBIKChain chain3 = solver.GetChain()

		RootMotion.FinalIK.FBIKChain chain4 = solver.GetChain()
		endwhile
    
		goto INSN_18386EB6D
    

		RootMotion.FinalIK.FBIKChain chain5 = solver.GetChain()

		RootMotion.FinalIK.FBIKChain chain6 = solver.GetChain()

		System.Single single7 = UnityEngine.Mathf.Lerp()
		chain5.push = single7

		RootMotion.FinalIK.FBIKChain chain7 = solver.GetChain()

		RootMotion.FinalIK.FBIKChain chain8 = solver.GetChain()

		System.Single single8 = UnityEngine.Mathf.Lerp()
		chain7.pushParent = single8

		RootMotion.FinalIK.FBIKChain chain9 = solver.GetChain()
		RootMotion.FinalIK.IKConstraintBend bendConstraint = chain9.bendConstraint

		RootMotion.FinalIK.FBIKChain chain10 = solver.GetChain()
		RootMotion.FinalIK.IKConstraintBend bendConstraint2 = chain10.bendConstraint

		System.Single single9 = UnityEngine.Mathf.Lerp()
		bendConstraint.weight = single9

		INSN_18386EB6D:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionObject
	UnityEngine.Transform GetTarget(RootMotion.FinalIK.FullBodyBipedEffector effectorType)
		RootMotion.FinalIK.InteractionTarget[] targets = this.targets
		ulong local3 = 0
		System.Int32 length = targets.Length

		while (local3 < length)
		    RootMotion.FinalIK.InteractionTarget interactionTarget = targets[local3]

		    if (interactionTarget.effectorType != effectorType)
		        local3 += 1
		    endwhile
            
		    goto INSN_18386EECA
            

		    UnityEngine.Transform transform = interactionTarget.transform
		    return transform

		    INSN_18386EECA:

		    UnityEngine.Transform transform2 = base.transform
		    return transform2
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionObject
	System.Int32 GetWeightCurveIndex(RootMotion.FinalIK.InteractionObject/WeightCurve/Type weightCurveType)
		RootMotion.FinalIK.InteractionObject/WeightCurve[] weightCurves = this.weightCurves
		ulong local3 = 0
		System.Int32 local4 = weightCurveType.value__
		System.Int32 length = weightCurves.Length

		while (local3 < length)
		    RootMotion.FinalIK.InteractionObject/WeightCurve weightCurve = weightCurves[local3]

		    if (weightCurve.type == local4)
                goto INSN_18386F3F9
            endif
		    local3 += 1
		endwhile
        

		INSN_18386F3F9:
		return -1
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionObject
	System.Int32 GetMultiplierIndex(RootMotion.FinalIK.InteractionObject/WeightCurve/Type weightCurveType)
		RootMotion.FinalIK.InteractionObject/Multiplier[] multipliers = this.multipliers
		ulong local3 = 0
		System.Int32 local4 = weightCurveType.value__
		System.Int32 length = multipliers.Length

		while (local3 < length)
		    RootMotion.FinalIK.InteractionObject/Multiplier multiplier = multipliers[local3]

		    if (multiplier.result == local4)
                goto INSN_18386ECB9
            endif
		    local3 += 1
		endwhile
        

		INSN_18386ECB9:
		return -1
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionObject
	System.Void .ctor()
		ulong local1 = 0
		RootMotion.FinalIK.InteractionTarget[] local2 = new RootMotion.FinalIK.InteractionTarget[local1]
		this.targets = local2

		base..ctor()
		return


