Type: AnimatorEvent


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionObject/AnimatorEvent
	System.Void Activate(System.Boolean pickUp)
		UnityEngine.Animator animator = this.animator
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(animator, local4) //(Object x, Object y)
		ulong local6 = 0

		if (boolean != False)

		    if (pickUp != False)
		        UnityEngine.Animator animator2 = this.animator
		        ulong local9 = 0

		        animator2.applyRootMotion = local9
		    endif
            
		    UnityEngine.Animator animator3 = this.animator
		    System.String animationState = this.animationState

		    System.Boolean boolean2 = System.String.Equals(animationState, "") //(String a, String b)

		    if (boolean2 != False)
                goto INSN_185E58DD5
            endif
		    System.Int32 layer = this.layer
		    System.Single crossfadeTime = this.crossfadeTime
		    System.String animationState2 = this.animationState

		    if (this.resetNormalizedTime != boolean2)
                goto INSN_185E58DC1
            endif

		    animator3.CrossFade(animationState2, crossfadeTime, layer) //(String stateName, Single normalizedTransitionDuration, Int32 layer)

		    INSN_185E58DC1:

		    animator3.CrossFade(animationState2, crossfadeTime, layer, local6) //(String stateName, Single normalizedTransitionDuration, Int32 layer, Single normalizedTimeOffset)
		endif
        
		UnityEngine.Animation animation = this.animation
		ulong local21 = 0

		System.Boolean boolean3 = UnityEngine.Object.op_Inequality(animation, local21) //(Object x, Object y)

		if (boolean3 == False)
            goto INSN_185E58EAA
        endif
		UnityEngine.Animation animation2 = this.animation
		System.String animationState3 = this.animationState

		System.Boolean boolean4 = System.String.Equals(animationState3, "") //(String a, String b)

		if (boolean4 != False)
            goto INSN_185E58EAA
        endif

		if (this.resetNormalizedTime == boolean4)
            goto INSN_185E58E6F
        endif
		System.String animationState4 = this.animationState

		UnityEngine.AnimationState item = animation2.Item
		ulong local31 = 0

		item.normalizedTime = local31

		INSN_185E58E6F:
		System.String animationState5 = this.animationState

		UnityEngine.AnimationState item2 = animation2.Item
		System.Int32 layer2 = this.layer

		item2.layer = layer2
		System.Single crossfadeTime2 = this.crossfadeTime
		System.String animationState6 = this.animationState

		animation2.CrossFade(animationState6, crossfadeTime2) //(String animation, Single fadeLength)

		INSN_185E58EAA:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionObject/AnimatorEvent
	System.Void Activate(UnityEngine.Animator animator)
		System.String animationState = this.animationState

		System.Boolean boolean = System.String.Equals(animationState, "") //(String a, String b)

		if (boolean == False)
		    System.Int32 layer = this.layer
		    System.Single crossfadeTime = this.crossfadeTime
		    System.String animationState2 = this.animationState

		    if (this.resetNormalizedTime != boolean)
                goto INSN_185E58CA6
            endif

		    animator.CrossFade(animationState2, crossfadeTime, layer) //(String stateName, Single normalizedTransitionDuration, Int32 layer)
		endif
        
		return

		INSN_185E58CA6:
		ulong local9 = 0

		animationState.CrossFade()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionObject/AnimatorEvent
	System.Void Activate(UnityEngine.Animation animation)
		System.String animationState = this.animationState

		System.Boolean boolean = System.String.Equals(animationState, "") //(String a, String b)

		if (boolean == False)

		    if (this.resetNormalizedTime != boolean)
		        System.String animationState2 = this.animationState

		        UnityEngine.AnimationState item = animation.Item
		        ulong local9 = 0

		        item.normalizedTime = local9
		    endif
            
		    System.String animationState3 = this.animationState

		    UnityEngine.AnimationState item2 = animation.Item
		    System.Int32 layer = this.layer

		    item2.layer = layer
		    System.Single crossfadeTime = this.crossfadeTime
		    System.String animationState4 = this.animationState

		    animation.CrossFade(animationState4, crossfadeTime) //(String animation, Single fadeLength)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionObject/AnimatorEvent
	System.Void .ctor()
		this.crossfadeTime = 0.3

		base.Dispose()
		return


