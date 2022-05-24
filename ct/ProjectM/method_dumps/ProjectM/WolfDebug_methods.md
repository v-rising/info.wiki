Type: WolfDebug


	Generated Pseudocode:

	Declaring Type: ProjectM.WolfDebug
	System.Void Awake()

		UnityEngine.Animator component = base.GetComponent<UnityEngine.Animator>()
		this._Animator = component



	Generated Pseudocode:

	Declaring Type: ProjectM.WolfDebug
	System.Void Update()
		UnityEngine.Transform aimTarget = this.AimTarget
		ProjectM.QuadrupedSecondaryAnimationHandler sAHandler = this.SAHandler

		UnityEngine.Transform transform = aimTarget.transform

		UnityEngine.Vector3 position = .position
		System.Single single = position.z
		sAHandler._AimTargetWorldPos.z = single

		System.Boolean keyInt = UnityEngine.Input.GetKeyInt(273) //(KeyCode key)

		if (keyInt == False)

		    System.Boolean keyInt2 = UnityEngine.Input.GetKeyInt(274) //(KeyCode key)

		    if (keyInt2 == False)
                goto INSN_182728F8A
            endif
		    System.Single _Speed = this._Speed
		    ulong local14 = 0
		    this._Speed = _Speed

		    System.Single single2 = UnityEngine.Mathf.Max(local14, _Speed) //(Single a, Single b)
		    UnityEngine.Animator _Animator = this._Animator
		    this._Speed = single2

		    _Animator.SetFloat("float_velocity", single2) //(String name, Single value)
		    UnityEngine.Animator _Animator2 = this._Animator
		else
		    System.Single _Speed2 = this._Speed
		    UnityEngine.Animator _Animator3 = this._Animator
		    this._Speed = _Speed2

		    _Animator3.SetFloat("float_baseLayerAnimSpeed", _Speed2) //(String name, Single value)
		    UnityEngine.Animator _Animator4 = this._Animator
		endif
        
		System.Single _Speed3 = this._Speed

		_Animator4.SetFloat("float_velocity", _Speed3) //(String name, Single value)

		INSN_182728F8A:
		System.Int32 99 = 99

		System.Boolean keyDownInt = UnityEngine.Input.GetKeyDownInt(99) //(KeyCode key)

		if (keyDownInt == False)
            goto INSN_182728FCB
        endif
		UnityEngine.Animator _Animator5 = this._Animator

		System.Boolean bool = _Animator5.GetBool("bool_isInCombat") //(String name)
		System.Boolean local30 = bool == False

		_Animator5.SetBool("bool_isInCombat", local30) //(String name, Boolean value)

		INSN_182728FCB:
		System.Int32 108 = 108

		[instruction error - managed method being called is null]

		if (bool == False)
            goto INSN_182728FF6
        endif
		ProjectM.QuadrupedSecondaryAnimationHandler sAHandler2 = this.SAHandler

		if (this._FeetLocked == False)
            goto INSN_182729001
        endif
		ulong local35 = 0

		sAHandler2.UnlockFeet(local35) //(Boolean instant)
		this._FeetLocked = False

		INSN_182728FF6:
		return

		INSN_182729001:
		ulong local37 = 0

		sAHandler2.LockFeet(local37) //(Boolean instant)
		. = 1
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.WolfDebug
	System.Void .ctor()

		base..ctor()
		return


