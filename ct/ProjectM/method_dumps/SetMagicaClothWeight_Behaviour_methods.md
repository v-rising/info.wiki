Type: SetMagicaClothWeight_Behaviour


	Generated Pseudocode:

	Declaring Type: SetMagicaClothWeight_Behaviour
	System.Void OnStateEnter(UnityEngine.Animator animator, UnityEngine.AnimatorStateInfo stateInfo, System.Int32 layerIndex)
		MagicaCloth.BaseCloth _Cloth = this._Cloth
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(_Cloth, local6) //(Object x, Object y)

		if (boolean != False)

		    UnityEngine.Transform transform = animator.transform

		    UnityEngine.Transform parent = transform.parent

		    ProjectM.Hybrid.HybridModelAnimationComponent component = parent.GetComponent<ProjectM.Hybrid.HybridModelAnimationComponent>()
		    System.Collections.Generic.List`1<MagicaCloth.BaseCloth> toggleableCloths = component.ToggleableCloths
		    System.Int32 magicaClothIndex = this.MagicaClothIndex
		    ulong local15 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = toggleableCloths._items
		    T t = _items[magicaClothIndex]
		    this._Cloth = t
		endif
        
		MagicaCloth.BaseCloth _Cloth2 = this._Cloth
		ulong local20 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Equality(_Cloth2, local20) //(Object x, Object y)

		if (boolean2 != False)
            goto INSN_1821304E3
        endif
		MagicaCloth.BaseCloth _Cloth3 = this._Cloth

		System.Single blendWeight = _Cloth3.BlendWeight
		this._StartWeight = blendWeight

		INSN_1821304E3:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: SetMagicaClothWeight_Behaviour
	System.Void OnStateUpdate(UnityEngine.Animator animator, UnityEngine.AnimatorStateInfo stateInfo, System.Int32 layerIndex)
		ulong local4 = 0
		MagicaCloth.BaseCloth _Cloth = this._Cloth
		ulong local7 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(_Cloth, local7) //(Object x, Object y)

		if (boolean == False)
		    MagicaCloth.BaseCloth _Cloth2 = this._Cloth

		    System.Single blendWeight = _Cloth2.BlendWeight
		    System.Single targetWeight = this.TargetWeight

		    if (_Cloth2 != 0)

		        if (this.OverrideTransitionParameters == False)

		            System.Boolean isInTransition = animator.IsInTransition(layerIndex) //(Int32 layerIndex)
		            MagicaCloth.BaseCloth _Cloth3 = this._Cloth

		            if (isInTransition == False)
		                System.Single targetWeight2 = this.TargetWeight

		                _Cloth3.BlendWeight = targetWeight2
		            endif
                    
		        endif
                
		        return
		    endif
            
		    System.Single targetWeight3 = this.TargetWeight

		    UnityEngine.AnimatorTransitionInfo animatorTransitionInfo = .GetAnimatorTransitionInfo()
		    System.Single m_Duration = animatorTransitionInfo.m_Duration

		    [instruction error - managed method being called is null]
		    blendWeight = local18

		    System.Single single = UnityEngine.Mathf.Lerp(blendWeight, targetWeight3, blendWeight) //(Single a, Single b, Single t)
		    targetWeight3 = single
		endif
        
		MagicaCloth.BaseCloth _Cloth4 = this._Cloth
		System.Boolean fixedDuration = this.FixedDuration

		System.Single normalizedTime = stateInfo.normalizedTime

		if (fixedDuration == False)
            goto INSN_1821306B5
        endif

		System.Single length = stateInfo.length

		INSN_1821306B5:
		length = local31

		System.Single single2 = UnityEngine.Mathf.Lerp(length, targetWeight, normalizedTime) //(Single a, Single b, Single t)
		targetWeight = single2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: SetMagicaClothWeight_Behaviour
	System.Void OnStateExit(UnityEngine.Animator animator, UnityEngine.AnimatorStateInfo stateInfo, System.Int32 layerIndex)



	Generated Pseudocode:

	Declaring Type: SetMagicaClothWeight_Behaviour
	System.Void .ctor()

		base..ctor()
		return


