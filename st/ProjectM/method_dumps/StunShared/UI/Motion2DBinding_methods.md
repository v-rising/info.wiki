Type: Motion2DBinding


	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DBinding
	System.Single get_EvaluateDuration()
		System.Single duration = this.Duration
		return duration



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DBinding
	System.Void set_EvaluateDuration(System.Single value)
		this.Duration = value
		return



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DBinding
	System.Single get_EnableTime()
		System.Single _EnableTime = this._EnableTime
		return _EnableTime



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DBinding
	System.Void OnEnable()

		if (this.PlayOnEnable != False)
		    ulong local1 = 0

		    System.Single unscaledTime = UnityEngine.Time.unscaledTime
		    ulong local3 = 0
		    this._EnableTime = unscaledTime

		    System.Single unscaledTime2 = UnityEngine.Time.unscaledTime

		    System.Type componentType = base.ComponentType
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DBinding
	System.Void Update()

		if (this.PlayOnEnable != False)
		    ulong local1 = 0

		    System.Single unscaledTime = UnityEngine.Time.unscaledTime

		    StunShared.UI.Evaluateable/State state = this.EvaluateTime(unscaledTime, True) //(Single elapsed, Boolean invokeEventCallbacks)

		    if (state == 2)

		        UnityEngine.GameObject gameObject = base.gameObject
		        ulong local7 = 0

		        StunShared.UI.UIHelper.SetActive(gameObject, local7) //(GameObject gameObject, Boolean isActive)
		        return
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DBinding
	StunShared.UI.Evaluateable/State EvaluateTime(System.Single elapsed, System.Boolean invokeEventCallbacks)

		if (this.PlaybackType == 1)

		    System.Single evaluateDuration = this.EvaluateDuration
		    elapsed = evaluateDuration
		    evaluateDuration = elapsed
		    elapsed = evaluateDuration
		endif
        

		System.Single evaluateDuration2 = this.EvaluateDuration
		ulong local5 = 0

		if (local5 > elapsed)
            goto INSN_184CEC367
        endif

		if (elapsed <= 1)
            goto INSN_184CEC371
        endif

		INSN_184CEC367:
		System.Single _PreviousT = this._PreviousT

		INSN_184CEC371:

		base.Evaluate(elapsed, invokeEventCallbacks) //(Single t, Boolean invokeEventCallbacks)
		this._PreviousT = elapsed

		System.Single evaluateDuration3 = this.EvaluateDuration
		ulong local9 = 0
		local9 += 1
		return local9



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DBinding
	System.Void .ctor()
		this.Duration = 1
		this._PreviousT = -3.4028235E+38

		base..ctor()
		return


