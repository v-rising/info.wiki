Type: InteractionEffector


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionEffector
	RootMotion.FinalIK.FullBodyBipedEffector get_effectorType()
		RootMotion.FinalIK.FullBodyBipedEffector effectorType = this.<effectorType>k__BackingField
		return effectorType



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionEffector
	System.Void set_effectorType(RootMotion.FinalIK.FullBodyBipedEffector value)
		this.<effectorType>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionEffector
	System.Boolean get_isPaused()
		System.Boolean isPaused = this.<isPaused>k__BackingField
		return isPaused



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionEffector
	System.Void set_isPaused(System.Boolean value)
		this.<isPaused>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionEffector
	RootMotion.FinalIK.InteractionObject get_interactionObject()
		RootMotion.FinalIK.InteractionObject interactionObject = this.<interactionObject>k__BackingField
		return interactionObject



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionEffector
	System.Void set_interactionObject(RootMotion.FinalIK.InteractionObject value)
		this.<interactionObject>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionEffector
	System.Boolean get_inInteraction()
		RootMotion.FinalIK.InteractionObject interactionObject = this.<interactionObject>k__BackingField
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(interactionObject, local3) //(Object x, Object y)
		return boolean



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionEffector
	System.Void .ctor(RootMotion.FinalIK.FullBodyBipedEffector effectorType)
		System.Int32 local2 = effectorType.value__
		System.Collections.Generic.List`1<System.Boolean> list = new System.Collections.Generic.List`1<System.Boolean>()

		list..ctor()
		this.triggered = list

		base..ctor()
		this.<effectorType>k__BackingField = local2
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionEffector
	System.Void Initiate(RootMotion.FinalIK.InteractionSystem interactionSystem)
		this.interactionSystem = interactionSystem

		if (this.effector == 0)
		    RootMotion.FinalIK.FullBodyBipedIK fullBody = interactionSystem.fullBody
		    RootMotion.FinalIK.IKSolverFullBodyBiped solver = fullBody.solver
		    RootMotion.FinalIK.FullBodyBipedEffector effectorType = this.<effectorType>k__BackingField

		    RootMotion.FinalIK.IKEffector effector = solver.GetEffector(effectorType) //(FullBodyBipedEffector effector)
		    this.effector = effector
		    RootMotion.FinalIK.IKEffector effector2 = this.effector
		    UnityEngine.Transform bone = effector2.bone

		    RootMotion.FinalIK.Poser component = bone.GetComponent<RootMotion.FinalIK.Poser>()
		    this.poser = component
		endif
        

		this.StoreDefaults()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionEffector
	System.Void StoreDefaults()
		RootMotion.FinalIK.InteractionSystem interactionSystem = this.interactionSystem
		RootMotion.FinalIK.FullBodyBipedIK fullBody = interactionSystem.fullBody
		RootMotion.FinalIK.IKSolverFullBodyBiped solver = fullBody.solver
		RootMotion.FinalIK.FullBodyBipedEffector effectorType = this.<effectorType>k__BackingField

		RootMotion.FinalIK.IKEffector effector = solver.GetEffector(effectorType) //(FullBodyBipedEffector effector)
		System.Single positionWeight = effector.positionWeight
		this.defaultPositionWeight = positionWeight
		RootMotion.FinalIK.InteractionSystem interactionSystem2 = this.interactionSystem
		RootMotion.FinalIK.FullBodyBipedIK fullBody2 = interactionSystem2.fullBody
		RootMotion.FinalIK.IKSolverFullBodyBiped solver2 = fullBody2.solver
		RootMotion.FinalIK.FullBodyBipedEffector effectorType2 = this.<effectorType>k__BackingField

		RootMotion.FinalIK.IKEffector effector2 = solver2.GetEffector(effectorType2) //(FullBodyBipedEffector effector)
		System.Single rotationWeight = effector2.rotationWeight
		this.defaultRotationWeight = rotationWeight
		RootMotion.FinalIK.InteractionSystem interactionSystem3 = this.interactionSystem
		RootMotion.FinalIK.FullBodyBipedIK fullBody3 = interactionSystem3.fullBody
		RootMotion.FinalIK.IKSolverFullBodyBiped solver3 = fullBody3.solver
		RootMotion.FinalIK.FullBodyBipedEffector effectorType3 = this.<effectorType>k__BackingField

		RootMotion.FinalIK.FBIKChain chain = solver3.GetChain(effectorType3) //(FullBodyBipedEffector effector)
		System.Single pull = chain.pull
		this.defaultPull = pull
		RootMotion.FinalIK.InteractionSystem interactionSystem4 = this.interactionSystem
		RootMotion.FinalIK.FullBodyBipedIK fullBody4 = interactionSystem4.fullBody
		RootMotion.FinalIK.IKSolverFullBodyBiped solver4 = fullBody4.solver
		RootMotion.FinalIK.FullBodyBipedEffector effectorType4 = this.<effectorType>k__BackingField

		RootMotion.FinalIK.FBIKChain chain2 = solver4.GetChain(effectorType4) //(FullBodyBipedEffector effector)
		System.Single reach = chain2.reach
		this.defaultReach = reach
		RootMotion.FinalIK.InteractionSystem interactionSystem5 = this.interactionSystem
		RootMotion.FinalIK.FullBodyBipedIK fullBody5 = interactionSystem5.fullBody
		RootMotion.FinalIK.IKSolverFullBodyBiped solver5 = fullBody5.solver
		RootMotion.FinalIK.FullBodyBipedEffector effectorType5 = this.<effectorType>k__BackingField

		RootMotion.FinalIK.FBIKChain chain3 = solver5.GetChain(effectorType5) //(FullBodyBipedEffector effector)
		System.Single push = chain3.push
		this.defaultPush = push
		RootMotion.FinalIK.InteractionSystem interactionSystem6 = this.interactionSystem
		RootMotion.FinalIK.FullBodyBipedIK fullBody6 = interactionSystem6.fullBody
		RootMotion.FinalIK.IKSolverFullBodyBiped solver6 = fullBody6.solver
		RootMotion.FinalIK.FullBodyBipedEffector effectorType6 = this.<effectorType>k__BackingField

		RootMotion.FinalIK.FBIKChain chain4 = solver6.GetChain(effectorType6) //(FullBodyBipedEffector effector)
		System.Single pushParent = chain4.pushParent
		this.defaultPushParent = pushParent
		RootMotion.FinalIK.InteractionSystem interactionSystem7 = this.interactionSystem
		RootMotion.FinalIK.FullBodyBipedIK fullBody7 = interactionSystem7.fullBody
		RootMotion.FinalIK.IKSolverFullBodyBiped solver7 = fullBody7.solver
		RootMotion.FinalIK.FullBodyBipedEffector effectorType7 = this.<effectorType>k__BackingField

		RootMotion.FinalIK.FBIKChain chain5 = solver7.GetChain(effectorType7) //(FullBodyBipedEffector effector)
		RootMotion.FinalIK.IKConstraintBend bendConstraint = chain5.bendConstraint
		System.Single weight = bendConstraint.weight
		this.defaultBendGoalWeight = weight
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionEffector
	System.Boolean ResetToDefaults(System.Single speed)
		RootMotion.FinalIK.InteractionObject interactionObject = this.<interactionObject>k__BackingField
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(interactionObject, local4) //(Object x, Object y)

		if (boolean == False)

		    if (this.<isPaused>k__BackingField == boolean)

		        if (this.defaults == boolean)
		            ulong local7 = 0

		            System.Single deltaTime = UnityEngine.Time.deltaTime
		            ulong local10 = 0
		            ulong local11 = 0
		            deltaTime = local6

		            System.Single single = UnityEngine.Mathf.MoveTowards(deltaTime, local10, deltaTime) //(Single current, Single target, Single maxDelta)
		            RootMotion.FinalIK.IKEffector effector = this.effector
		            this.resetTimer = single

		            if (effector.<isEndEffector>k__BackingField != False)

		                if (this.pullUsed != False)
		                    RootMotion.FinalIK.InteractionSystem interactionSystem = this.interactionSystem
		                    RootMotion.FinalIK.FullBodyBipedIK fullBody = interactionSystem.fullBody
		                    RootMotion.FinalIK.IKSolverFullBodyBiped solver = fullBody.solver
		                    RootMotion.FinalIK.FullBodyBipedEffector effectorType = this.<effectorType>k__BackingField

		                    RootMotion.FinalIK.FBIKChain chain = solver.GetChain(effectorType) //(FullBodyBipedEffector effector)
		                    RootMotion.FinalIK.InteractionSystem interactionSystem2 = this.interactionSystem
		                    RootMotion.FinalIK.FullBodyBipedIK fullBody2 = interactionSystem2.fullBody
		                    RootMotion.FinalIK.IKSolverFullBodyBiped solver2 = fullBody2.solver
		                    RootMotion.FinalIK.FullBodyBipedEffector effectorType2 = this.<effectorType>k__BackingField

		                    RootMotion.FinalIK.FBIKChain chain2 = solver2.GetChain(effectorType2) //(FullBodyBipedEffector effector)
		                    System.Single resetTimer = this.resetTimer
		                    System.Single pull = chain2.pull
		                    single = local21

		                    System.Single single2 = UnityEngine.Mathf.Lerp(single, pull, resetTimer) //(Single a, Single b, Single t)
		                    chain.pull = single2
		                endif
                        

		                if (this.reachUsed == False)
                            goto INSN_18386BE5B
                        endif
		                RootMotion.FinalIK.InteractionSystem interactionSystem3 = this.interactionSystem
		                RootMotion.FinalIK.FullBodyBipedIK fullBody3 = interactionSystem3.fullBody
		                RootMotion.FinalIK.IKSolverFullBodyBiped solver3 = fullBody3.solver
		                RootMotion.FinalIK.FullBodyBipedEffector effectorType3 = this.<effectorType>k__BackingField

		                RootMotion.FinalIK.FBIKChain chain3 = solver3.GetChain(effectorType3) //(FullBodyBipedEffector effector)
		                RootMotion.FinalIK.InteractionSystem interactionSystem4 = this.interactionSystem
		                RootMotion.FinalIK.FullBodyBipedIK fullBody4 = interactionSystem4.fullBody
		                RootMotion.FinalIK.IKSolverFullBodyBiped solver4 = fullBody4.solver
		                RootMotion.FinalIK.FullBodyBipedEffector effectorType4 = this.<effectorType>k__BackingField

		                RootMotion.FinalIK.FBIKChain chain4 = solver4.GetChain(effectorType4) //(FullBodyBipedEffector effector)
		                System.Single resetTimer2 = this.resetTimer
		                System.Single reach = chain4.reach
		                single = local38

		                System.Single single3 = UnityEngine.Mathf.Lerp(single, reach, resetTimer2) //(Single a, Single b, Single t)
		                chain3.reach = single3

		                INSN_18386BE5B:

		                if (this.pushUsed == False)
                            goto INSN_18386BF09
                        endif
		                RootMotion.FinalIK.InteractionSystem interactionSystem5 = this.interactionSystem
		                RootMotion.FinalIK.FullBodyBipedIK fullBody5 = interactionSystem5.fullBody
		                RootMotion.FinalIK.IKSolverFullBodyBiped solver5 = fullBody5.solver
		                RootMotion.FinalIK.FullBodyBipedEffector effectorType5 = this.<effectorType>k__BackingField

		                RootMotion.FinalIK.FBIKChain chain5 = solver5.GetChain(effectorType5) //(FullBodyBipedEffector effector)
		                RootMotion.FinalIK.InteractionSystem interactionSystem6 = this.interactionSystem
		                RootMotion.FinalIK.FullBodyBipedIK fullBody6 = interactionSystem6.fullBody
		                RootMotion.FinalIK.IKSolverFullBodyBiped solver6 = fullBody6.solver
		                RootMotion.FinalIK.FullBodyBipedEffector effectorType6 = this.<effectorType>k__BackingField

		                RootMotion.FinalIK.FBIKChain chain6 = solver6.GetChain(effectorType6) //(FullBodyBipedEffector effector)
		                System.Single resetTimer3 = this.resetTimer
		                System.Single push = chain6.push
		                single3 = local55

		                System.Single single4 = UnityEngine.Mathf.Lerp(single3, push, resetTimer3) //(Single a, Single b, Single t)
		                chain5.push = single4

		                INSN_18386BF09:

		                if (this.pushParentUsed == False)
                            goto INSN_18386BFB7
                        endif
		                RootMotion.FinalIK.InteractionSystem interactionSystem7 = this.interactionSystem
		                RootMotion.FinalIK.FullBodyBipedIK fullBody7 = interactionSystem7.fullBody
		                RootMotion.FinalIK.IKSolverFullBodyBiped solver7 = fullBody7.solver
		                RootMotion.FinalIK.FullBodyBipedEffector effectorType7 = this.<effectorType>k__BackingField

		                RootMotion.FinalIK.FBIKChain chain7 = solver7.GetChain(effectorType7) //(FullBodyBipedEffector effector)
		                RootMotion.FinalIK.InteractionSystem interactionSystem8 = this.interactionSystem
		                RootMotion.FinalIK.FullBodyBipedIK fullBody8 = interactionSystem8.fullBody
		                RootMotion.FinalIK.IKSolverFullBodyBiped solver8 = fullBody8.solver
		                RootMotion.FinalIK.FullBodyBipedEffector effectorType8 = this.<effectorType>k__BackingField

		                RootMotion.FinalIK.FBIKChain chain8 = solver8.GetChain(effectorType8) //(FullBodyBipedEffector effector)
		                System.Single resetTimer4 = this.resetTimer
		                System.Single pushParent = chain8.pushParent
		                single4 = local72

		                System.Single single5 = UnityEngine.Mathf.Lerp(single4, pushParent, resetTimer4) //(Single a, Single b, Single t)
		                chain7.pushParent = single5

		                INSN_18386BFB7:

		                if (this.bendGoalWeightUsed == False)
                            goto INSN_18386C07C
                        endif
		                RootMotion.FinalIK.InteractionSystem interactionSystem9 = this.interactionSystem
		                RootMotion.FinalIK.FullBodyBipedIK fullBody9 = interactionSystem9.fullBody
		                RootMotion.FinalIK.IKSolverFullBodyBiped solver9 = fullBody9.solver
		                RootMotion.FinalIK.FullBodyBipedEffector effectorType9 = this.<effectorType>k__BackingField

		                RootMotion.FinalIK.FBIKChain chain9 = solver9.GetChain(effectorType9) //(FullBodyBipedEffector effector)
		                RootMotion.FinalIK.IKConstraintBend bendConstraint = chain9.bendConstraint
		                RootMotion.FinalIK.InteractionSystem interactionSystem10 = this.interactionSystem
		                RootMotion.FinalIK.FullBodyBipedIK fullBody10 = interactionSystem10.fullBody
		                RootMotion.FinalIK.IKSolverFullBodyBiped solver10 = fullBody10.solver
		                RootMotion.FinalIK.FullBodyBipedEffector effectorType10 = this.<effectorType>k__BackingField

		                RootMotion.FinalIK.FBIKChain chain10 = solver10.GetChain(effectorType10) //(FullBodyBipedEffector effector)
		                RootMotion.FinalIK.IKConstraintBend bendConstraint2 = chain10.bendConstraint
		                System.Single resetTimer5 = this.resetTimer
		                System.Single weight = bendConstraint2.weight
		                single5 = local90

		                System.Single single6 = UnityEngine.Mathf.Lerp(single5, weight, resetTimer5) //(Single a, Single b, Single t)
		                bendConstraint.weight = single6
		            endif
                    

		            if (this.positionWeightUsed == False)
                        goto INSN_18386C0AB
                    endif
		            RootMotion.FinalIK.IKEffector effector2 = this.effector
		            System.Single resetTimer6 = this.resetTimer
		            System.Single positionWeight = effector2.positionWeight
		            System.Single defaultPositionWeight = this.defaultPositionWeight

		            System.Single single7 = UnityEngine.Mathf.Lerp(defaultPositionWeight, positionWeight, resetTimer6) //(Single a, Single b, Single t)
		            effector2.positionWeight = single7

		            INSN_18386C0AB:

		            if (this.rotationWeightUsed == False)
                        goto INSN_18386C0D6
                    endif
		            RootMotion.FinalIK.IKEffector effector3 = this.effector
		            System.Single resetTimer7 = this.resetTimer
		            System.Single rotationWeight = effector3.rotationWeight
		            System.Single defaultRotationWeight = this.defaultRotationWeight

		            System.Single single8 = UnityEngine.Mathf.Lerp(defaultRotationWeight, rotationWeight, resetTimer7) //(Single a, Single b, Single t)
		            effector3.rotationWeight = single8

		            INSN_18386C0D6:
		            this.pullUsed = False
		            this.positionWeightUsed = False
		            this.bendGoalWeightUsed = False
		            this.defaults = True
		            return True
		        endif
                
		        ulong local113 = 0
		        return local113
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionEffector
	System.Boolean Pause()
		RootMotion.FinalIK.InteractionObject interactionObject = this.<interactionObject>k__BackingField
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(interactionObject, local3) //(Object x, Object y)

		if (boolean != False)
		    RootMotion.FinalIK.IKEffector effector = this.effector
		    this.<isPaused>k__BackingField = True
		    UnityEngine.Transform target = this.target
		    System.Single single = effector.position.z

		    UnityEngine.Vector3 vector3 = .InverseTransformPoint()
		    UnityEngine.Transform target2 = this.target
		    System.Single single2 = vector3.z
		    this.pausePositionRelative.z = single2

		    UnityEngine.Quaternion rotation = .rotation

		    UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Inverse()
		    RootMotion.FinalIK.IKEffector effector2 = this.effector
		    UnityEngine.Quaternion rotation2 = effector2.rotation

		    UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.op_Multiply()
		    RootMotion.FinalIK.InteractionSystem interactionSystem = this.interactionSystem
		    this.pauseRotationRelative = constant24
		    RootMotion.FinalIK.InteractionSystem/InteractionDelegate onInteractionPause = interactionSystem.OnInteractionPause

		    if (onInteractionPause != 0)
		        RootMotion.FinalIK.InteractionObject interactionObject2 = this.<interactionObject>k__BackingField
		        RootMotion.FinalIK.FullBodyBipedEffector effectorType = this.<effectorType>k__BackingField

		        onInteractionPause.Invoke(effectorType, interactionObject2) //(FullBodyBipedEffector effectorType, InteractionObject interactionObject)
		    endif
            
		    return True
		endif
        
		ulong local27 = 0
		return local27
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionEffector
	System.Boolean Resume()
		RootMotion.FinalIK.InteractionObject interactionObject = this.<interactionObject>k__BackingField
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(interactionObject, local3) //(Object x, Object y)

		if (boolean != False)
		    RootMotion.FinalIK.InteractionSystem interactionSystem = this.interactionSystem
		    this.<isPaused>k__BackingField = False
		    RootMotion.FinalIK.InteractionSystem/InteractionDelegate onInteractionResume = interactionSystem.OnInteractionResume

		    if (onInteractionResume != 0)
		        RootMotion.FinalIK.InteractionObject interactionObject2 = this.<interactionObject>k__BackingField
		        RootMotion.FinalIK.FullBodyBipedEffector effectorType = this.<effectorType>k__BackingField

		        onInteractionResume.Invoke(effectorType, interactionObject2) //(FullBodyBipedEffector effectorType, InteractionObject interactionObject)
		    endif
            
		    return True
		endif
        
		ulong local10 = 0
		return local10
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionEffector
	System.Boolean Start(RootMotion.FinalIK.InteractionObject interactionObject, System.String tag, System.Single fadeInTime, System.Boolean interrupt)
		RootMotion.FinalIK.InteractionObject interactionObject = this.<interactionObject>k__BackingField
		ulong local7 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(interactionObject, local7) //(Object x, Object y)

		if (boolean != False)

		    if ( != 0)
		        this.defaults = False
		    else
		        RootMotion.FinalIK.IKEffector effector = this.effector
		        UnityEngine.Transform bone = effector.bone

		        UnityEngine.Vector3 position = .position
		        System.Single single = position.z
		        effector.position.z = single
		        RootMotion.FinalIK.IKEffector effector2 = this.effector
		        UnityEngine.Transform bone2 = effector2.bone

		        UnityEngine.Quaternion rotation = .rotation
		        effector2.rotation = constant25
		    endif
            
		    RootMotion.FinalIK.FullBodyBipedEffector effectorType = this.<effectorType>k__BackingField

		    UnityEngine.Transform target = interactionObject.GetTarget(effectorType, tag) //(FullBodyBipedEffector effectorType, String tag)
		    this.target = target
		    UnityEngine.Transform target2 = this.target
		    ulong local23 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(target2, local23) //(Object x, Object y)

		    if (boolean2 != False)
                goto INSN_18386C72C
            endif
		    UnityEngine.Transform target3 = this.target

		    RootMotion.FinalIK.InteractionTarget component = target3.GetComponent<RootMotion.FinalIK.InteractionTarget>()
		    this.interactionTarget = component
		    this.<interactionObject>k__BackingField = interactionObject
		    RootMotion.FinalIK.InteractionSystem interactionSystem = this.interactionSystem
		    RootMotion.FinalIK.InteractionSystem/InteractionDelegate onInteractionStart = interactionSystem.OnInteractionStart

		    if (onInteractionStart == 0)
                goto INSN_18386C3F4
            endif
		    RootMotion.FinalIK.FullBodyBipedEffector effectorType2 = this.<effectorType>k__BackingField

		    onInteractionStart.Invoke(effectorType2, interactionObject) //(FullBodyBipedEffector effectorType, InteractionObject interactionObject)
		    RootMotion.FinalIK.InteractionSystem interactionSystem2 = this.interactionSystem

		    INSN_18386C3F4:
		    interactionObject.<lastUsedInteractionSystem>k__BackingField = interactionSystem2
		    System.Collections.Generic.List`1<System.Boolean> triggered = this.triggered

		    triggered.Clear()
		    ulong local33 = 0
		    RootMotion.FinalIK.InteractionObject/InteractionEvent[] events = interactionObject.events

		    if (local33 >= events.Length)
                goto INSN_18386C466
            endif
		    System.Collections.Generic.List`1<System.Boolean> triggered2 = this.triggered
		    ulong local36 = 0

		    triggered2.Add(local36) //(T item)
		    local33 += 1

		    INSN_18386C466:
		    RootMotion.FinalIK.Poser poser = this.poser
		    ulong local39 = 0

		    System.Boolean boolean3 = UnityEngine.Object.op_Inequality(poser, local39) //(Object x, Object y)

		    if (boolean3 == False)
                goto INSN_18386C58B
            endif
		    RootMotion.FinalIK.Poser poser2 = this.poser
		    UnityEngine.Transform poseRoot = poser2.poseRoot
		    ulong local44 = 0

		    System.Boolean boolean4 = UnityEngine.Object.op_Equality(poseRoot, local44) //(Object x, Object y)

		    if (boolean4 == False)
                goto INSN_18386C4EE
            endif
		    RootMotion.FinalIK.Poser poser3 = this.poser
		    poser3.weight = local33

		    INSN_18386C4EE:
		    RootMotion.FinalIK.InteractionTarget interactionTarget = this.interactionTarget
		    ulong local49 = 0

		    System.Boolean boolean5 = UnityEngine.Object.op_Inequality(interactionTarget, local49) //(Object x, Object y)
		    RootMotion.FinalIK.Poser poser4 = this.poser

		    if (boolean5 != False)
                goto INSN_18386C539
            endif

		    INSN_18386C539:
		    UnityEngine.Transform target4 = this.target

		    UnityEngine.Transform transform = target4.transform
		    poser4.poseRoot = transform
		    RootMotion.FinalIK.Poser poser5 = this.poser

		    poser5.AutoMapping()

		    INSN_18386C58B:
		    ulong local57 = 0

		    System.Boolean boolean6 = interactionObject.CurveUsed(local57) //(Type type)
		    this.positionWeightUsed = boolean6
		    System.Int32 1 = 1

		    System.Boolean boolean7 = interactionObject.CurveUsed(1) //(Type type)
		    this.rotationWeightUsed = boolean7
		    System.Int32 5 = 5

		    System.Boolean boolean8 = interactionObject.CurveUsed(5) //(Type type)
		    this.pullUsed = boolean8
		    System.Int32 6 = 6

		    System.Boolean boolean9 = interactionObject.CurveUsed(6) //(Type type)
		    this.reachUsed = boolean9
		    System.Int32 8 = 8

		    System.Boolean boolean10 = interactionObject.CurveUsed(8) //(Type type)
		    this.pushUsed = boolean10
		    System.Int32 9 = 9

		    System.Boolean boolean11 = interactionObject.CurveUsed(9) //(Type type)
		    this.pushParentUsed = boolean11
		    System.Int32 11 = 11

		    System.Boolean boolean12 = interactionObject.CurveUsed(11) //(Type type)
		    this.bendGoalWeightUsed = boolean12

		    if (this.defaults == local33)
                goto INSN_18386C617
            endif

		    this.StoreDefaults()

		    INSN_18386C617:
		    ulong local72 = 0
		    this.timer = local33
		    this.weight = local33

		    if (fadeInTime <= local72)
                goto INSN_18386C635
            endif

		    INSN_18386C635:
		    this.fadeInSpeed = constant78
		    System.Single length = interactionObject.<length>k__BackingField
		    this.length = length
		    this.<isPaused>k__BackingField = local33
		    this.pickedUp = local33

		    UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		    System.Single single2 = zero.z
		    this.pickUpPosition.z = single2

		    UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity
		    RootMotion.FinalIK.InteractionTarget interactionTarget2 = this.interactionTarget
		    this.pickUpRotation = constant81
		    ulong local81 = 0

		    System.Boolean boolean13 = UnityEngine.Object.op_Inequality(interactionTarget2, local81) //(Object x, Object y)

		    if (boolean13 == False)
                goto INSN_18386C703
            endif
		    RootMotion.FinalIK.IKEffector effector3 = this.effector
		    RootMotion.FinalIK.InteractionTarget interactionTarget3 = this.interactionTarget
		    UnityEngine.Transform bone3 = effector3.bone

		    UnityEngine.Vector3 position2 = .position
		    System.Single single3 = position2.z

		    interactionTarget3.RotateTo()

		    INSN_18386C703:
		    this.started = True
		    return True
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionEffector
	System.Void Update(UnityEngine.Transform root, System.Single speed)
		ulong local3 = 0
		RootMotion.FinalIK.InteractionObject interactionObject = this.<interactionObject>k__BackingField
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(interactionObject, local6) //(Object x, Object y)

		if (boolean != False)
		    RootMotion.FinalIK.InteractionTarget interactionTarget = this.interactionTarget
		    ulong local10 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(interactionTarget, local10) //(Object x, Object y)

		    if (boolean2 != False)
		        RootMotion.FinalIK.InteractionTarget interactionTarget2 = this.interactionTarget

		        if (interactionTarget2.rotateOnce == local3)
		            RootMotion.FinalIK.IKEffector effector = this.effector
		            UnityEngine.Transform bone = effector.bone

		            UnityEngine.Vector3 position = interactionTarget.position

		            interactionTarget2.RotateTo()
		        endif
                

		        if (this.<isPaused>k__BackingField != local3)
                    goto INSN_18386D542
                endif
		        ulong local20 = 0

		        System.Single deltaTime = UnityEngine.Time.deltaTime
		        RootMotion.FinalIK.InteractionTarget interactionTarget3 = this.interactionTarget
		        ulong local23 = 0
		        ulong local24 = 0

		        System.Boolean boolean3 = UnityEngine.Object.op_Inequality(interactionTarget3, local24) //(Object x, Object y)

		        if (boolean3 == False)
                    goto INSN_18386D09C
                endif
		        RootMotion.FinalIK.InteractionTarget interactionTarget4 = this.interactionTarget

		        INSN_18386D09C:
		        ulong local28 = 0
		        this.timer = deltaTime
		        System.Single weight = this.weight

		        System.Single deltaTime2 = UnityEngine.Time.deltaTime
		        ulong local32 = 0
		        ulong local33 = 0
		        ulong local34 = 0
		        deltaTime2 = local31

		        System.Single single = UnityEngine.Mathf.Clamp(deltaTime2, local33, 1) //(Single value, Single min, Single max)
		        this.weight = single

		        this.TriggerUntriggeredEvents(True, local23, local32) //(Boolean checkTime, Boolean& pickUp, Boolean& pause)
		        System.Boolean pickedUp = this.pickedUp

		        if (pickedUp == False)
                    goto INSN_18386D11B
                endif

		        INSN_18386D11B:
		        UnityEngine.Transform target = this.target

		        UnityEngine.Vector3 position2 = pickedUp.position
		        System.Boolean pickedUp2 = this.pickedUp

		        if (pickedUp2 == False)
                    goto INSN_18386D157
                endif

		        INSN_18386D157:
		        UnityEngine.Transform target2 = this.target

		        UnityEngine.Quaternion rotation = pickedUp2.rotation
		        RootMotion.FinalIK.IKEffector effector2 = this.effector
		        UnityEngine.Transform bone2 = effector2.bone

		        UnityEngine.Vector3 position3 = pickedUp2.position
		        System.Single weight2 = this.weight
		        System.Single single2 = position3.z

		        System.Single single3 = UnityEngine.Mathf.Clamp01(weight2) //(Single value)
		        effector2.position.z = single2
		        RootMotion.FinalIK.IKEffector effector3 = this.effector
		        UnityEngine.Transform bone3 = effector3.bone

		        UnityEngine.Quaternion rotation2 = pickedUp2.rotation

		        UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Lerp()
		        effector3.rotation = constant45
		        RootMotion.FinalIK.InteractionSystem interactionSystem = this.interactionSystem
		        RootMotion.FinalIK.FullBodyBipedIK fullBody = interactionSystem.fullBody
		        RootMotion.FinalIK.InteractionObject interactionObject2 = this.<interactionObject>k__BackingField
		        System.Single weight3 = this.weight
		        System.Single timer = this.timer
		        RootMotion.FinalIK.InteractionTarget interactionTarget5 = this.interactionTarget
		        RootMotion.FinalIK.FullBodyBipedEffector effectorType = this.<effectorType>k__BackingField
		        RootMotion.FinalIK.IKSolverFullBodyBiped solver = fullBody.solver

		        interactionObject2.Apply(solver, effectorType, interactionTarget5, timer, weight3) //(IKSolverFullBodyBiped solver, FullBodyBipedEffector effector, InteractionTarget target, Single timer, Single weight)

		        if ( == local3)
                    goto INSN_18386D2E3
                endif

		        this.PickUp(root) //(Transform root)

		        INSN_18386D2E3:

		        if ( == local3)
                    goto INSN_18386D2F3
                endif

		        System.Boolean boolean4 = this.Pause()

		        INSN_18386D2F3:
		        RootMotion.FinalIK.InteractionObject interactionObject3 = this.<interactionObject>k__BackingField
		        System.Single timer2 = this.timer
		        RootMotion.FinalIK.InteractionTarget interactionTarget6 = this.interactionTarget

		        System.Single value = interactionObject3.GetValue(10, interactionTarget6, timer2) //(Type weightCurveType, InteractionTarget target, Single timer)
		        weight = value
		        RootMotion.FinalIK.Poser poser = this.poser
		        ulong local78 = 0

		        System.Boolean boolean5 = UnityEngine.Object.op_Inequality(poser, local78) //(Object x, Object y)

		        if (boolean5 != False)
                    goto INSN_18386D4D0
                endif

		        if (weight <= local34)
                    goto INSN_18386D4F7
                endif
		        System.String[] local80 = new System.String[5]
		        local80[0] = "InteractionObject "
		        RootMotion.FinalIK.InteractionObject interactionObject4 = this.<interactionObject>k__BackingField

		        System.String name = interactionObject4.name
		        local80[1] = name
		        local80[2] = " has a curve/multipler for Poser Weight, but the bone of effector "
		        RootMotion.FinalIK.FullBodyBipedEffector effectorType2 = this.<effectorType>k__BackingField

		        System.String string = effectorType2.ToString()
		        local86 = effectorType2
		        local80[3] = string
		        local80[4] = " has no HandPoser/GenericPoser attached."

		        System.String string2 = System.String.Concat(local80) //(String[] values)
		        RootMotion.FinalIK.IKEffector effector4 = this.effector
		        UnityEngine.Transform bone4 = effector4.bone
		        ulong local92 = 0

		        RootMotion.Warning.Log(string2, bone4, local92) //(String message, Transform context, Boolean logInEditMode)

		        INSN_18386D4D0:
		        RootMotion.FinalIK.Poser poser2 = this.poser
		        System.Single weight4 = this.weight
		        System.Single weight5 = poser2.weight
		        timer = weight

		        System.Single single4 = UnityEngine.Mathf.Lerp(weight5, timer, weight4) //(Single a, Single b, Single t)
		        poser2.weight = single4

		        INSN_18386D4F7:
		        System.Single timer3 = this.timer

		        System.Boolean boolean6 = this.Stop()
		        return

		        INSN_18386D542:
		        UnityEngine.Transform target3 = this.target
		        RootMotion.FinalIK.IKEffector effector5 = this.effector

		        UnityEngine.Vector3 vector3 = this.TransformPoint()
		        System.Single single5 = vector3.z
		        effector5.position.z = single5
		        UnityEngine.Transform target4 = this.target
		        RootMotion.FinalIK.IKEffector effector6 = this.effector

		        UnityEngine.Quaternion rotation3 = this.rotation

		        UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.op_Multiply()
		        effector6.rotation = constant91
		        RootMotion.FinalIK.InteractionSystem interactionSystem2 = this.interactionSystem
		        RootMotion.FinalIK.FullBodyBipedIK fullBody2 = interactionSystem2.fullBody
		        RootMotion.FinalIK.InteractionObject interactionObject5 = this.<interactionObject>k__BackingField
		        System.Single weight6 = this.weight
		        System.Single timer4 = this.timer
		        RootMotion.FinalIK.InteractionTarget interactionTarget7 = this.interactionTarget
		        RootMotion.FinalIK.FullBodyBipedEffector effectorType3 = this.<effectorType>k__BackingField
		        RootMotion.FinalIK.IKSolverFullBodyBiped solver2 = fullBody2.solver

		        interactionObject5.Apply(solver2, effectorType3, interactionTarget7, timer4, weight6) //(IKSolverFullBodyBiped solver, FullBodyBipedEffector effector, InteractionTarget target, Single timer, Single weight)
		    endif
            

		    if (this.started == local3)
                goto INSN_18386D525
            endif
		    this.<isPaused>k__BackingField = local3
		    this.pickedUp = local3
		    this.resetTimer = 1
		    this.started = local3
		    throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionEffector
	System.Single get_progress()
		RootMotion.FinalIK.InteractionObject interactionObject = this.<interactionObject>k__BackingField
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(interactionObject, local3) //(Object x, Object y)
		ulong local5 = 0

		if (boolean != False)

		    if (boolean != False)
		    endif
            
		    return local5



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionEffector
	System.Void TriggerUntriggeredEvents(System.Boolean checkTime, System.Boolean& pickUp, System.Boolean& pause)
		ulong local4 = 0
		System.Collections.Generic.List`1<System.Boolean> triggered = this.triggered

		while (local4 < )
		    ulong local6 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()

		    if ("{il2cpp array field local7->}" == local4)

		        if (checkTime != False)
		            RootMotion.FinalIK.InteractionObject interactionObject = this.<interactionObject>k__BackingField
		            RootMotion.FinalIK.InteractionObject/InteractionEvent[] events = interactionObject.events
		            RootMotion.FinalIK.InteractionObject/InteractionEvent interactionEvent = events[local4]
		            System.Single timer = this.timer

		            if (timer <= interactionEvent.time)
                        goto INSN_18386CE0B
                    endif
		        endif
                
		        RootMotion.FinalIK.InteractionObject interactionObject2 = this.<interactionObject>k__BackingField
		        RootMotion.FinalIK.InteractionObject/InteractionEvent[] events2 = interactionObject2.events
		        RootMotion.FinalIK.IKEffector effector = this.effector
		        RootMotion.FinalIK.InteractionObject/InteractionEvent interactionEvent2 = events2[local4]
		        UnityEngine.Transform bone = effector.bone

		        interactionEvent2.Activate(bone) //(Transform t)
		        RootMotion.FinalIK.InteractionObject interactionObject3 = this.<interactionObject>k__BackingField
		        RootMotion.FinalIK.InteractionObject/InteractionEvent[] events3 = interactionObject3.events
		        RootMotion.FinalIK.InteractionObject/InteractionEvent interactionEvent3 = events3[local4]

		        if (interactionEvent3.pickUp == local4)
                    goto INSN_18386CD3D
                endif
		        System.Single time = interactionEvent3.time
		        System.Single timer2 = this.timer
		        this.timer = time
		        RootMotion.FinalIK.InteractionObject interactionObject4 = this.<interactionObject>k__BackingField

		        INSN_18386CD3D:
		        RootMotion.FinalIK.InteractionObject/InteractionEvent[] events4 = interactionObject4.events
		        RootMotion.FinalIK.InteractionObject/InteractionEvent interactionEvent4 = events4[local4]

		        if (interactionEvent4.pause == local4)
                    goto INSN_18386CDA3
                endif
		        System.Single time2 = interactionEvent4.time
		        System.Single timer3 = this.timer
		        this.timer = time2

		        INSN_18386CDA3:
		        RootMotion.FinalIK.InteractionSystem interactionSystem = this.interactionSystem
		        RootMotion.FinalIK.InteractionSystem/InteractionEventDelegate onInteractionEvent = interactionSystem.OnInteractionEvent

		        if (onInteractionEvent == 0)
                    goto INSN_18386CDEE
                endif
		        RootMotion.FinalIK.InteractionObject interactionObject5 = this.<interactionObject>k__BackingField
		        RootMotion.FinalIK.InteractionObject/InteractionEvent[] events5 = interactionObject5.events
		        RootMotion.FinalIK.InteractionObject/InteractionEvent interactionEvent5 = events5[local4]
		        RootMotion.FinalIK.FullBodyBipedEffector effectorType = this.<effectorType>k__BackingField

		        onInteractionEvent.Invoke(effectorType, interactionObject5, interactionEvent5) //(FullBodyBipedEffector effectorType, InteractionObject interactionObject, InteractionEvent interactionEvent)

		        INSN_18386CDEE:
		        System.Collections.Generic.List`1<System.Boolean> triggered2 = this.triggered

		        triggered2.set_Item(local4, True) //(Int32 index, T value)
		    endif
            
		    System.Collections.Generic.List`1<System.Boolean> triggered3 = this.triggered
		    local4 += 1
		    local4 += 1
		endwhile
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionEffector
	System.Void PickUp(UnityEngine.Transform root)
		RootMotion.FinalIK.IKEffector effector = this.effector
		System.Single single = effector.position.z
		this.pickUpPosition.z = single
		UnityEngine.Quaternion rotation = effector.rotation
		RootMotion.FinalIK.InteractionObject interactionObject = this.<interactionObject>k__BackingField
		this.pickUpRotation = rotation

		UnityEngine.Transform targetsRoot = interactionObject.targetsRoot

		UnityEngine.Rigidbody component = targetsRoot.GetComponent<UnityEngine.Rigidbody>()
		ulong local10 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(component, local10) //(Object x, Object y)

		if (boolean != False)

		    System.Boolean isKinematic = component.isKinematic

		    if (isKinematic == False)

		        component.isKinematic = True
		    endif
            

		    UnityEngine.Collider component2 = root.GetComponent<UnityEngine.Collider>()
		    ulong local17 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(component2, local17) //(Object x, Object y)

		    if (boolean2 == False)
                goto INSN_18386BBDC
            endif
		    RootMotion.FinalIK.InteractionObject interactionObject2 = this.<interactionObject>k__BackingField

		    UnityEngine.Transform targetsRoot2 = interactionObject2.targetsRoot

		    UnityEngine.Collider[] componentsInChildren = targetsRoot2.GetComponentsInChildren<UnityEngine.Collider>()
		    ulong local23 = 0
		    System.Int32 length = componentsInChildren.Length

		    if (local23 >= length)
                goto INSN_18386BBDC
            endif
		    UnityEngine.Collider collider = componentsInChildren[local23]

		    System.Boolean isTrigger = collider.isTrigger

		    if (isTrigger != False)
                goto INSN_18386BBD6
            endif

		    System.Boolean enabled = collider.enabled

		    if (enabled == False)
                goto INSN_18386BBD6
            endif

		    UnityEngine.Physics.IgnoreCollision(component2, collider) //(Collider collider1, Collider collider2)

		    INSN_18386BBD6:
		    local23 += 1
		endif
        
		RootMotion.FinalIK.InteractionSystem interactionSystem = this.interactionSystem
		RootMotion.FinalIK.InteractionSystem/InteractionDelegate onInteractionPickUp = interactionSystem.OnInteractionPickUp

		if (onInteractionPickUp == 0)
            goto INSN_18386BC05
        endif
		RootMotion.FinalIK.InteractionObject interactionObject3 = this.<interactionObject>k__BackingField
		RootMotion.FinalIK.FullBodyBipedEffector effectorType = this.<effectorType>k__BackingField

		onInteractionPickUp.Invoke(effectorType, interactionObject3) //(FullBodyBipedEffector effectorType, InteractionObject interactionObject)

		INSN_18386BC05:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionEffector
	System.Boolean Stop()
		RootMotion.FinalIK.InteractionObject interactionObject = this.<interactionObject>k__BackingField
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(interactionObject, local3) //(Object x, Object y)

		if (boolean != False)
		    ulong local5 = 0

		    this.TriggerUntriggeredEvents()
		    RootMotion.FinalIK.InteractionSystem interactionSystem = this.interactionSystem
		    RootMotion.FinalIK.InteractionSystem/InteractionDelegate onInteractionStop = interactionSystem.OnInteractionStop

		    if (onInteractionStop != 0)
		        RootMotion.FinalIK.InteractionObject interactionObject2 = this.<interactionObject>k__BackingField
		        RootMotion.FinalIK.FullBodyBipedEffector effectorType = this.<effectorType>k__BackingField

		        onInteractionStop.Invoke(effectorType, interactionObject2) //(FullBodyBipedEffector effectorType, InteractionObject interactionObject)
		    endif
            
		    RootMotion.FinalIK.InteractionTarget interactionTarget = this.interactionTarget
		    ulong local16 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(interactionTarget, local16) //(Object x, Object y)

		    if (boolean2 == False)
                goto INSN_18386C8DF
            endif
		    RootMotion.FinalIK.InteractionTarget interactionTarget2 = this.interactionTarget
		    UnityEngine.Transform pivot = interactionTarget2.pivot
		    ulong local21 = 0

		    System.Boolean boolean3 = UnityEngine.Object.op_Inequality(pivot, local21) //(Object x, Object y)

		    if (boolean3 == False)
                goto INSN_18386C8DF
            endif
		    UnityEngine.Transform pivot2 = interactionTarget2.pivot
		    UnityEngine.Quaternion defaultLocalRotation = interactionTarget2.defaultLocalRotation

		    pivot2.localRotation = defaultLocalRotation

		    INSN_18386C8DF:
		    this.<interactionObject>k__BackingField = local5
		    this.weight = local5
		    this.target = local5
		    this.timer = local5
		    this.<isPaused>k__BackingField = local5
		    RootMotion.FinalIK.Poser poser = this.poser
		    this.defaults = local5
		    this.resetTimer = 1
		    ulong local30 = 0

		    System.Boolean boolean4 = UnityEngine.Object.op_Inequality(poser, local30) //(Object x, Object y)

		    if (boolean4 == False)
                goto INSN_18386C95C
            endif

		    if (this.pickedUp != local5)
                goto INSN_18386C95C
            endif
		    RootMotion.FinalIK.Poser poser2 = this.poser
		    poser2.weight = local5

		    INSN_18386C95C:
		    this.pickedUp = local5
		    this.started = local5
		    return True
		endif
        
		ulong local33 = 0
		return local33
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionEffector
	System.Void OnPostFBBIK()
		RootMotion.FinalIK.InteractionObject interactionObject = this.<interactionObject>k__BackingField
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(interactionObject, local3) //(Object x, Object y)

		if (boolean != False)
		    RootMotion.FinalIK.InteractionObject interactionObject2 = this.<interactionObject>k__BackingField
		    System.Single timer = this.timer
		    ulong local7 = 0
		    RootMotion.FinalIK.InteractionTarget interactionTarget = this.interactionTarget
		    System.Int32 7 = 7

		    System.Single value = interactionObject2.GetValue(7, interactionTarget, timer) //(Type weightCurveType, InteractionTarget target, Single timer)
		    ulong local10 = 0
		    System.Single local11 = value * this.weight

		    if (local11 > local10)
		        RootMotion.FinalIK.IKEffector effector = this.effector

		        if (this.pickedUp != local7)
		        else
		        endif
                
		        UnityEngine.Transform bone = effector.bone

		        UnityEngine.Quaternion rotation = interactionObject2.rotation
		        timer = local11

		        UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Slerp()
		        RootMotion.FinalIK.IKEffector effector2 = this.effector
		        UnityEngine.Transform bone2 = effector2.bone

		        UnityEngine.Transform parent = bone2.parent

		        UnityEngine.Quaternion rotation2 = bone2.rotation

		        UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.Inverse()

		        UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.op_Multiply()

		        bone2.set_localRotation()
		    endif
            

		    if (this.pickUpOnPostFBBIK == False)
                goto INSN_18386B845
            endif
		    RootMotion.FinalIK.IKEffector effector3 = this.effector
		    UnityEngine.Transform bone3 = effector3.bone

		    UnityEngine.Vector3 position = interactionObject2.position
		    RootMotion.FinalIK.IKEffector effector4 = this.effector
		    UnityEngine.Transform bone4 = effector4.bone

		    bone4.set_position()
		    RootMotion.FinalIK.InteractionObject interactionObject3 = this.<interactionObject>k__BackingField

		    UnityEngine.Transform targetsRoot = interactionObject3.targetsRoot
		    RootMotion.FinalIK.IKEffector effector5 = this.effector
		    UnityEngine.Transform bone5 = effector5.bone

		    targetsRoot.parent = bone5
		    RootMotion.FinalIK.IKEffector effector6 = this.effector
		    UnityEngine.Transform bone6 = effector6.bone

		    bone6.set_position()
		    this.pickUpOnPostFBBIK = False

		    INSN_18386B845:
		endif
        
		return
		throw new System.NullReferenceException()


