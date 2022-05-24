Type: Motion2DNGUIBindingTween


	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DNGUIBindingTween
	System.Single get_CurrentTimeValue()
		System.Single _CurrentTimeValue = this._CurrentTimeValue
		return _CurrentTimeValue



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DNGUIBindingTween
	System.Boolean get_IsAtEnd()
		System.Single _CurrentTimeValue = this._CurrentTimeValue
		return 



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DNGUIBindingTween
	System.Boolean get_IsRunning()
		System.Boolean _IsRunning = this._IsRunning
		return _IsRunning



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DNGUIBindingTween
	System.Void Awake()
		ulong local1 = 0

		System.Boolean isBatchMode = UnityEngine.Application.isBatchMode

		if (isBatchMode == False)

		    if (this.PlayOnAwake != isBatchMode)
		        this._IsRunning = True
		        this._Direction = 0
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DNGUIBindingTween
	System.Void Play(System.Boolean forward)
		this._IsRunning = True
		this._Direction = forward
		return



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DNGUIBindingTween
	System.Void Update()
		ulong local1 = 0

		System.Boolean isBatchMode = UnityEngine.Application.isBatchMode

		if (isBatchMode == False)

		    if (this._IsRunning != isBatchMode)
		        ulong local3 = 0
		        StunShared.UI.TweenDirection _Direction = this._Direction
		        System.Single _CurrentTimeValue = this._CurrentTimeValue

		        System.Single unscaledDeltaTime = UnityEngine.Time.unscaledDeltaTime
		        System.Single duration = this.Duration

		        if (_Direction != 0)
		            duration = _CurrentTimeValue
		            this._CurrentTimeValue = _CurrentTimeValue

		            base.Evaluate(duration, True) //(Single t, Boolean invokeEventCallbacks)
		            ulong local9 = 0
		        else
		            duration = unscaledDeltaTime
		            this._CurrentTimeValue = unscaledDeltaTime

		            base.Evaluate(duration, True) //(Single t, Boolean invokeEventCallbacks)
		            System.Single _CurrentTimeValue2 = this._CurrentTimeValue
		        endif
                

		        this.ReachedLimit()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DNGUIBindingTween
	System.Void ReachedLimit()
		ulong local1 = 0
		StunShared.UI.TweenType tweenType = this.TweenType

		if (tweenType != 0)

		    if (tweenType != 0)

		        if (tweenType == 1)
		            System.Boolean local3 = this._Direction == local1
		            this._Direction = local3
		        else
		            System.Single _CurrentTimeValue = this._CurrentTimeValue

		            if (_CurrentTimeValue < 1)
		                this._CurrentTimeValue = 1
		            else
		                this._CurrentTimeValue = local1
		            endif
                    
		            System.Int32 loopTimes = this.LoopTimes

		            if (loopTimes == 0)
                        goto INSN_1835CD61F
                    endif
		            System.Int32 _LoopCount = this._LoopCount

		            if (_LoopCount >= loopTimes)
                        goto INSN_1835CD5F8
                    endif
		            System.Int32 local7 = _LoopCount + 1
		            this._LoopCount = local7
		            return
		        endif
                

		        if (this._IsRunning == local1)
                    goto INSN_1835CD618
                endif

		        if (this.ResetOnStop == local1)
                    goto INSN_1835CD618
                endif
		        this._CurrentTimeValue = local1
		        System.Int64 local9 = 1
		        ulong local10 = 0

		        base.Evaluate(local10, local9) //(Single t, Boolean invokeEventCallbacks)

		        INSN_1835CD618:
		        this._LoopCount = local1
		        this._IsRunning = local1

		        INSN_1835CD61F:
		        return



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DNGUIBindingTween
	System.Void Stop()

		if (this._IsRunning != False)

		    if (this.ResetOnStop != False)
		        this._CurrentTimeValue = 0
		        ulong local2 = 0

		        base.Evaluate(local2, True) //(Single t, Boolean invokeEventCallbacks)
		        this._IsRunning = False
		        this._LoopCount = 0
		        return
		    endif
            
		    this._LoopCount = 0
		    this._IsRunning = False
		    return



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DNGUIBindingTween
	System.Void Reset(System.Boolean start, System.Boolean evaluate)

		if (start == False)
		else
		    ulong local3 = 0
		endif
        
		this._CurrentTimeValue = local3

		if (evaluate == False)
            goto INSN_1835CD656
        endif

		base.Evaluate(local3, True) //(Single t, Boolean invokeEventCallbacks)
		return

		INSN_1835CD656:
		return



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DNGUIBindingTween
	System.Void SetObjectStartValues(UnityEngine.GameObject gameObject, StunShared.UI.Motion2DValues values)
		StunShared.UI.Motion2DBindingData data = this.Data
		ulong local4 = 0
		UnityEngine.GameObject[] gameObjects = data.GameObjects

		if (local4 < gameObjects.Length)
		    UnityEngine.GameObject[] gameObjects2 = data.GameObjects
		    UnityEngine.GameObject gameObject = gameObjects2[local4]

		    System.Boolean boolean = UnityEngine.Object.op_Equality(gameObject, gameObject) //(Object x, Object y)

		    if (boolean != False)
		        StunShared.UI.Motion2DBindingData data2 = this.Data
		        StunShared.UI.Motion2DTimelineBinding[] bindings = data2.Bindings
		        System.Single single = values.Color.g
		        System.Int64 local13 = local4 * 168
		        bindings += local13
		        System.Single single2 = values.Size.y
		        bindings[1] = constant16
		        UnityEngine.Vector2 scale = values.Scale
		        bindings[3] = single
		        bindings[5] = scale
		        bindings[7] = single2
		    endif
            
		    StunShared.UI.Motion2DBindingData data3 = this.Data
		    local4 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DNGUIBindingTween
	System.Void SetObjectEndValues(UnityEngine.GameObject gameObject, StunShared.UI.Motion2DValues values)
		StunShared.UI.Motion2DBindingData data = this.Data
		ulong local4 = 0
		UnityEngine.GameObject[] gameObjects = data.GameObjects

		if (local4 < gameObjects.Length)
		    UnityEngine.GameObject[] gameObjects2 = data.GameObjects
		    UnityEngine.GameObject gameObject = gameObjects2[local4]

		    System.Boolean boolean = UnityEngine.Object.op_Equality(gameObject, gameObject) //(Object x, Object y)

		    if (boolean != False)
		        StunShared.UI.Motion2DBindingData data2 = this.Data
		        StunShared.UI.Motion2DTimelineBinding[] bindings = data2.Bindings
		        System.Single single = values.Color.g
		        System.Int64 local13 = local4 * 168
		        bindings += local13
		        System.Single single2 = values.Size.y
		        bindings[7] = constant16
		        UnityEngine.Vector2 scale = values.Scale
		        bindings[9] = single
		        bindings[11] = scale
		        bindings[13] = single2
		    endif
            
		    StunShared.UI.Motion2DBindingData data3 = this.Data
		    local4 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DNGUIBindingTween
	System.Void SetObjectStartPosition(UnityEngine.GameObject gameObject, UnityEngine.Vector2 position)
		StunShared.UI.Motion2DBindingData data = this.Data
		ulong local4 = 0
		UnityEngine.GameObject[] gameObjects = data.GameObjects

		if (local4 < gameObjects.Length)
		    UnityEngine.GameObject[] gameObjects2 = data.GameObjects
		    UnityEngine.GameObject gameObject = gameObjects2[local4]

		    System.Boolean boolean = UnityEngine.Object.op_Equality(gameObject, gameObject) //(Object x, Object y)

		    if (boolean != False)
		        StunShared.UI.Motion2DBindingData data2 = this.Data
		        StunShared.UI.Motion2DTimelineBinding[] bindings = data2.Bindings
		        System.Int64 local12 = local4 * 168
		        local12. = position
		        local12. = 0
		    endif
            
		    StunShared.UI.Motion2DBindingData data3 = this.Data
		    local4 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DNGUIBindingTween
	UnityEngine.Vector2 GetObjectStartPosition(UnityEngine.GameObject gameObject)
		StunShared.UI.Motion2DBindingData data = this.Data
		ulong local3 = 0
		UnityEngine.GameObject[] gameObjects = data.GameObjects

		if (local3 < gameObjects.Length)
		    UnityEngine.GameObject[] gameObjects2 = data.GameObjects
		    UnityEngine.GameObject gameObject = gameObjects2[local3]

		    System.Boolean boolean = UnityEngine.Object.op_Equality(gameObject, gameObject) //(Object x, Object y)
		    StunShared.UI.Motion2DBindingData data2 = this.Data

		    if (boolean == False)
		        local3 += 1
		    endif
            
		    StunShared.UI.Motion2DTimelineBinding[] bindings = data2.Bindings
		    System.Int64 local11 = local3 * 168
		    StunShared.UI.Motion2DTimelineBinding local12 = bindings[local11]
		    StunShared.UI.Motion2DTimelineBinding local13 = bindings[local11]
		    return local11
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DNGUIBindingTween
	System.Void SetObjectEndPosition(UnityEngine.GameObject gameObject, UnityEngine.Vector2 position)
		StunShared.UI.Motion2DBindingData data = this.Data
		ulong local4 = 0
		UnityEngine.GameObject[] gameObjects = data.GameObjects

		if (local4 < gameObjects.Length)
		    UnityEngine.GameObject[] gameObjects2 = data.GameObjects
		    UnityEngine.GameObject gameObject = gameObjects2[local4]

		    System.Boolean boolean = UnityEngine.Object.op_Equality(gameObject, gameObject) //(Object x, Object y)

		    if (boolean != False)
		        StunShared.UI.Motion2DBindingData data2 = this.Data
		        StunShared.UI.Motion2DTimelineBinding[] bindings = data2.Bindings
		        System.Int64 local12 = local4 * 168
		        local12. = position
		        local12. = 0
		    endif
            
		    StunShared.UI.Motion2DBindingData data3 = this.Data
		    local4 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DNGUIBindingTween
	UnityEngine.Vector2 GetObjectEndPosition(UnityEngine.GameObject gameObject)
		StunShared.UI.Motion2DBindingData data = this.Data
		ulong local3 = 0
		UnityEngine.GameObject[] gameObjects = data.GameObjects

		if (local3 < gameObjects.Length)
		    UnityEngine.GameObject[] gameObjects2 = data.GameObjects
		    UnityEngine.GameObject gameObject = gameObjects2[local3]

		    System.Boolean boolean = UnityEngine.Object.op_Equality(gameObject, gameObject) //(Object x, Object y)
		    StunShared.UI.Motion2DBindingData data2 = this.Data

		    if (boolean == False)
		        local3 += 1
		    endif
            
		    StunShared.UI.Motion2DTimelineBinding[] bindings = data2.Bindings
		    System.Int64 local11 = local3 * 168
		    StunShared.UI.Motion2DTimelineBinding local12 = bindings[local11]
		    StunShared.UI.Motion2DTimelineBinding local13 = bindings[local11]
		    return local11
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DNGUIBindingTween
	System.Void SetStartPosition(UnityEngine.GameObject obj, System.Int32 bindingIndex, UnityEngine.Vector2 position)
		StunShared.UI.Motion2DBindingData data = this.Data
		ulong local5 = 0
		UnityEngine.GameObject[] gameObjects = data.GameObjects

		if (local5 < gameObjects.Length)
		    UnityEngine.GameObject[] gameObjects2 = data.GameObjects
		    UnityEngine.GameObject gameObject = gameObjects2[local5]

		    System.Boolean boolean = UnityEngine.Object.op_Equality(gameObject, obj) //(Object x, Object y)

		    if (boolean != False)

		        if (local5 != bindingIndex)
		            local5 += 1
		        endif
                
		        StunShared.UI.Motion2DBindingData data2 = this.Data
		        local5 += 1
		    endif
            
		    StunShared.UI.Motion2DBindingData data3 = this.Data
		    StunShared.UI.Motion2DTimelineBinding[] bindings = data3.Bindings
		    System.Int64 local14 = local5 * 168
		    local14. = position
		    local14. = 0
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DNGUIBindingTween
	System.Void SetEndPosition(UnityEngine.GameObject obj, System.Int32 bindingIndex, UnityEngine.Vector2 position)
		StunShared.UI.Motion2DBindingData data = this.Data
		ulong local5 = 0
		UnityEngine.GameObject[] gameObjects = data.GameObjects

		if (local5 < gameObjects.Length)
		    UnityEngine.GameObject[] gameObjects2 = data.GameObjects
		    UnityEngine.GameObject gameObject = gameObjects2[local5]

		    System.Boolean boolean = UnityEngine.Object.op_Equality(gameObject, obj) //(Object x, Object y)

		    if (boolean != False)

		        if (local5 != bindingIndex)
		            local5 += 1
		        endif
                
		        StunShared.UI.Motion2DBindingData data2 = this.Data
		        local5 += 1
		    endif
            
		    StunShared.UI.Motion2DBindingData data3 = this.Data
		    StunShared.UI.Motion2DTimelineBinding[] bindings = data3.Bindings
		    System.Int64 local14 = local5 * 168
		    local14. = position
		    local14. = 0
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DNGUIBindingTween
	System.Void SetStartColor(UnityEngine.GameObject obj, System.Int32 bindingIndex, UnityEngine.Color color)
		StunShared.UI.Motion2DBindingData data = this.Data
		ulong local5 = 0
		UnityEngine.GameObject[] gameObjects = data.GameObjects

		if (local5 < gameObjects.Length)
		    UnityEngine.GameObject[] gameObjects2 = data.GameObjects
		    UnityEngine.GameObject gameObject = gameObjects2[local5]

		    System.Boolean boolean = UnityEngine.Object.op_Equality(gameObject, obj) //(Object x, Object y)

		    if (boolean != False)

		        if (local5 != bindingIndex)
		            local5 += 1
		        endif
                
		        StunShared.UI.Motion2DBindingData data2 = this.Data
		        local5 += 1
		    endif
            
		    StunShared.UI.Motion2DBindingData data3 = this.Data
		    StunShared.UI.Motion2DTimelineBinding[] bindings = data3.Bindings
		    System.Int64 local14 = local5 * 168
		    local14. = constant17
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DNGUIBindingTween
	System.Void SetEndColor(UnityEngine.GameObject obj, System.Int32 bindingIndex, UnityEngine.Color color)
		StunShared.UI.Motion2DBindingData data = this.Data
		ulong local5 = 0
		UnityEngine.GameObject[] gameObjects = data.GameObjects

		if (local5 < gameObjects.Length)
		    UnityEngine.GameObject[] gameObjects2 = data.GameObjects
		    UnityEngine.GameObject gameObject = gameObjects2[local5]

		    System.Boolean boolean = UnityEngine.Object.op_Equality(gameObject, obj) //(Object x, Object y)

		    if (boolean != False)

		        if (local5 != bindingIndex)
		            local5 += 1
		        endif
                
		        StunShared.UI.Motion2DBindingData data2 = this.Data
		        local5 += 1
		    endif
            
		    StunShared.UI.Motion2DBindingData data3 = this.Data
		    StunShared.UI.Motion2DTimelineBinding[] bindings = data3.Bindings
		    System.Int64 local14 = local5 * 168
		    local14. = constant17
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DNGUIBindingTween
	System.Void .ctor()
		this.Duration = 1

		base..ctor()
		return


