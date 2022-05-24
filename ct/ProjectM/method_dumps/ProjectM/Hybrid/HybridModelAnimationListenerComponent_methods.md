Type: HybridModelAnimationListenerComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelAnimationListenerComponent
	System.Void Start()

		if (constant1 == 0)
		endif
        
		UnityEngine.Animator animator = this.Animator
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(animator, local3) //(Object x, Object y)

		if (boolean == False)
            goto INSN_182956195
        endif

		UnityEngine.GameObject gameObject = base.gameObject

		System.String name = gameObject.name

		System.String string = System.String.Concat("Animator is null in HybridModelAnimationListenerComponent on ", name) //(String str0, String str1)

		UnityEngine.GameObject gameObject2 = base.gameObject

		UnityEngine.Debug.LogError(string, gameObject2) //(Object message, Object context)

		INSN_182956195:
		ProjectM.Hybrid.HybridModelAnimationRemappingAsset animationRemappingAsset = this.AnimationRemappingAsset
		ulong local16 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Equality(animationRemappingAsset, local16) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_18295622F
        endif

		UnityEngine.GameObject gameObject3 = base.gameObject

		System.String name2 = gameObject3.name

		System.String string2 = System.String.Concat("AnimationRemappingAsset is null in HybridModelAnimationListenerComponent on ", name2) //(String str0, String str1)

		UnityEngine.GameObject gameObject4 = base.gameObject

		UnityEngine.Debug.LogError(string2, gameObject4) //(Object message, Object context)

		INSN_18295622F:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelAnimationListenerComponent
	System.Void Play(System.String animationName, System.Int32 layer, System.Single blendTime, System.Single normalizedTime, System.Single speed)
		UnityEngine.Animator animator = this.Animator
		ulong local8 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(animator, local8) //(Object x, Object y)

		if (boolean == False)
		    ProjectM.Hybrid.HybridModelAnimationRemappingAsset animationRemappingAsset = this.AnimationRemappingAsset
		    ProjectM.Hybrid.HybridModelAnimationRemappingAsset/AnimationMappingArray animationMap = animationRemappingAsset.AnimationMap
		    ulong local12 = 0
		    ulong local13 = 0

		    System.Int32 length = animationMap.Length

		    if (local13 < length)

		        T item = .Item

		        [instruction error - managed method being called is null]

		        if (item == 0)
		            local12 += 1
		        endif
                

		        T item2 = .Item
		        UnityEngine.Animator animator2 = this.Animator
		        ulong local20 = 0

		        if (blendTime > local20)
                    goto INSN_182955F8B
                endif

		        animator2.Play()

		        INSN_182955F8B:

		        animator2.CrossFadeInFixedTime()

		        System.Boolean boolean2 = System.String.op_Inequality(animationName, "Null") //(String a, String b)

		        if (boolean2 == False)
                    goto INSN_182956013
                endif
		        UnityEngine.Animator animator3 = this.Animator

		        System.String string = System.String.Concat()

		        animator3.SetFloatString()
		    endif
            
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelAnimationListenerComponent
	System.Void Reset()

		UnityEngine.Animator componentInChildren = base.GetComponentInChildren<UnityEngine.Animator>()
		this.Animator = componentInChildren



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelAnimationListenerComponent
	System.Void .ctor()

		base..ctor()
		return


