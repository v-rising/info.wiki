Type: LocomotionLayerBlending


	Generated Pseudocode:

	Declaring Type: ProjectM.LocomotionLayerBlending
	System.Void Awake()

		UnityEngine.Animator component = base.GetComponent<UnityEngine.Animator>()
		this._Animator = component
		UnityEngine.Animator _Animator = this._Animator
		this._ReadyBlend = 1
		this._StrafeBlend = 0
		System.Int32 2 = 2

		_Animator.SetLayerWeight(2, 1) //(Int32 layerIndex, Single weight)
		UnityEngine.Animator _Animator2 = this._Animator
		System.Single _StrafeBlend = this._StrafeBlend
		System.Int32 1 = 1

		_Animator2.SetLayerWeight(1, _StrafeBlend) //(Int32 layerIndex, Single weight)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.LocomotionLayerBlending
	System.Void OnEnable()
		this._EnabledThisFrame = True
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.LocomotionLayerBlending
	System.Void Update()
		UnityEngine.Animator _Animator = this._Animator
		System.Int32 float_baseLayerAnimSpeed = ProjectM.LocomotionLayerBlending/Hashes.float_baseLayerAnimSpeed

		System.Single float = _Animator.GetFloat(float_baseLayerAnimSpeed) //(Int32 id)
		UnityEngine.Animator _Animator2 = this._Animator
		System.Int32 bool_movementKeyPressed = ProjectM.LocomotionLayerBlending/Hashes.bool_movementKeyPressed

		System.Boolean bool = _Animator2.GetBool(bool_movementKeyPressed) //(Int32 id)
		ulong local9 = 0

		if (bool == False)
		endif
        

		if (this._EnabledThisFrame == False)
            goto INSN_182EF455C
        endif

		INSN_182EF455C:

		if (float <= local9)
            goto INSN_182EF45B1
        endif
		ulong local10 = 0

		System.Single deltaTime = UnityEngine.Time.deltaTime
		deltaTime = float

		if (this._EnabledThisFrame == False)
            goto INSN_182EF458D
        endif

		INSN_182EF458D:
		ulong local12 = 0

		System.Single deltaTime2 = UnityEngine.Time.deltaTime

		System.Single single = UnityEngine.Mathf.Clamp01(deltaTime2) //(Single value)
		this._ReadyBlend = single

		INSN_182EF45B1:
		UnityEngine.Animator _Animator3 = this._Animator
		System.Int32 float_instantInputX = ProjectM.LocomotionLayerBlending/Hashes.float_instantInputX

		System.Single float2 = _Animator3.GetFloat(float_instantInputX) //(Int32 id)
		float = float2
		UnityEngine.Animator _Animator4 = this._Animator
		System.Int32 float_instantInputY = ProjectM.LocomotionLayerBlending/Hashes.float_instantInputY

		System.Single float3 = _Animator4.GetFloat(float_instantInputY) //(Int32 id)

		if (float3 <= this.StrafeInputYLowThreshold)
            goto INSN_182EF4671
        endif
		System.Single strafeInputYHighThreshold = this.StrafeInputYHighThreshold

		if (strafeInputYHighThreshold <= float3)
            goto INSN_182EF4671
        endif
		System.Single strafeInputXLowThreshold = this.StrafeInputXLowThreshold

		if (strafeInputXLowThreshold > float)
            goto INSN_182EF4644
        endif

		if (float <= this.StrafeInputXHighThreshold)
            goto INSN_182EF4671
        endif

		INSN_182EF4644:

		if (this._EnabledThisFrame == False)
            goto INSN_182EF4656
        endif

		INSN_182EF4656:
		ulong local26 = 0

		System.Single deltaTime3 = UnityEngine.Time.deltaTime

		INSN_182EF4671:

		if (this._EnabledThisFrame == False)
            goto INSN_182EF4683
        endif

		INSN_182EF4683:

		if (float <= local9)
            goto INSN_182EF46AB
        endif
		ulong local28 = 0

		System.Single deltaTime4 = UnityEngine.Time.deltaTime
		deltaTime4 = float

		System.Single single2 = UnityEngine.Mathf.Clamp01(deltaTime4) //(Single value)
		this._StrafeBlend = single2

		INSN_182EF46AB:
		UnityEngine.Animator _Animator5 = this._Animator
		ulong local34 = 0

		_Animator5.SetLayerWeight(local34, 1) //(Int32 layerIndex, Single weight)
		UnityEngine.Animator _Animator6 = this._Animator
		  =  * .
		System.Int32 1 = 1

		_Animator6.SetLayerWeight(1, 1) //(Int32 layerIndex, Single weight)
		UnityEngine.Animator _Animator7 = this._Animator
		System.Int32 2 = 2

		_Animator7.SetLayerWeight(2, 1) //(Int32 layerIndex, Single weight)
		this._EnabledThisFrame = False
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.LocomotionLayerBlending
	System.Void .ctor()
		this.ReadyBlendDuration = 0.3
		this.StrafeBlendDuration = 0.3
		this.StrafeInputYLowThreshold = -0.35
		this.StrafeInputYHighThreshold = 0.35
		this.StrafeInputXLowThreshold = -0.8
		this.StrafeInputXHighThreshold = 0.8

		base..ctor()
		return


