Type: SimpleInputManager


	Generated Pseudocode:

	Declaring Type: MagicaCloth.SimpleInputManager
	static System.Void Init()

		MagicaCloth.CreateSingleton`1.InitMember()
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.SimpleInputManager
	System.Void InitSingleton()
		ulong local1 = 0

		System.Single dpi = UnityEngine.Screen.dpi
		this.screenDpi = dpi
		this.screenDpi = 96
		System.Single local4 =  / 2.54
		this.screenDpc = local4
		UnityEngine.Vector2[] local5 = new UnityEngine.Vector2[3]
		this.downPos = local5
		UnityEngine.Vector2[] local6 = new UnityEngine.Vector2[3]
		this.lastPos = local6
		UnityEngine.Vector2[] local7 = new UnityEngine.Vector2[3]
		this.flickDownPos = local7
		System.Single[] local8 = new System.Single[3]
		this.flickDownTime = local8
		System.Boolean[] local9 = new System.Boolean[3]
		this.mouseDown = local9
		UnityEngine.Vector2[] local10 = new UnityEngine.Vector2[3]
		this.mouseOldMovePos = local10
		ulong local11 = 0
		this.mainFingerId = 18446744073709551615
		System.Boolean[] mouseDown = this.mouseDown
		local11 += 1
		local11. = 0
		ulong local13 = 0

		System.Boolean isMobilePlatform = UnityEngine.Application.isMobilePlatform
		this.mobilePlatform = isMobilePlatform
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.SimpleInputManager
	System.Void Update()
		ulong local1 = 0

		if (this.mobilePlatform != local1)

		    this.UpdateMobile()
		    return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.SimpleInputManager
	static System.Single get_ScreenDpi()

		MagicaCloth.SimpleInputManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.SimpleInputManager>.Instance
		System.Single screenDpi = instance.screenDpi
		return screenDpi
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.SimpleInputManager
	static System.Single get_ScreenDpc()

		MagicaCloth.SimpleInputManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.SimpleInputManager>.Instance
		System.Single screenDpc = instance.screenDpc
		return screenDpc
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.SimpleInputManager
	System.Void CalcScreenDpi()
		ulong local1 = 0

		System.Single dpi = UnityEngine.Screen.dpi
		this.screenDpi = dpi
		this.screenDpi = 96
		System.Single local4 =  / 2.54
		this.screenDpc = local4
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.SimpleInputManager
	System.Void AllResetTouchInfo()
		this.mainFingerId = 18446744073709551615
		ulong local1 = 0
		System.Boolean[] mouseDown = this.mouseDown
		local1 += 1
		local1. = 0
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.SimpleInputManager
	System.Int32 GetTouchCount()
		ulong local1 = 0

		System.Int32 touchCount = UnityEngine.Input.touchCount
		return touchCount



	Generated Pseudocode:

	Declaring Type: MagicaCloth.SimpleInputManager
	System.Boolean IsUI()
		ulong local1 = 0

		if (this.mobilePlatform == local1)
		    ulong local2 = 0

		    UnityEngine.EventSystems.EventSystem current = UnityEngine.EventSystems.EventSystem.current

		    System.Boolean isPointerOverGameObject = current.IsPointerOverGameObject()
		    return isPointerOverGameObject
		endif
        
		ulong local6 = 0

		UnityEngine.EventSystems.EventSystem current2 = UnityEngine.EventSystems.EventSystem.current

		UnityEngine.Touch touch = UnityEngine.Input.GetTouch()
		System.Single single = touch.m_RawPosition.y
		System.Int32 m_TapCount = touch.m_TapCount
		System.Single m_maximumPossiblePressure = touch.m_maximumPossiblePressure
		System.Single m_AzimuthAngle = touch.m_AzimuthAngle

		[instruction error - managed method being called is null]

		System.Boolean isPointerOverGameObject2 = current2.IsPointerOverGameObject(m_AzimuthAngle) //(Int32 pointerId)
		return isPointerOverGameObject2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.SimpleInputManager
	System.Void UpdateMobile()
		ulong local1 = 0
		ulong local2 = 0

		System.Int32 touchCount = UnityEngine.Input.touchCount
		ulong local4 = 0

		if (touchCount != 0)

		    if (touchCount > 0)

		        UnityEngine.Touch touch = UnityEngine.Input.GetTouch(local2) //(Int32 index)
		        System.Single single = touch.m_RawPosition.y
		        System.Int32 m_TapCount = touch.m_TapCount
		        System.Single m_maximumPossiblePressure = touch.m_maximumPossiblePressure
		        System.Single m_AzimuthAngle = touch.m_AzimuthAngle

		        [instruction error - managed method being called is null]

		        if (m_AzimuthAngle < 2.802596928649634E-45)

		            UnityEngine.TouchPhase phase = .phase

		            if (phase != 0)

		                UnityEngine.TouchPhase phase2 = .phase

		                if (phase2 != 1)

		                    UnityEngine.TouchPhase phase3 = .phase

		                    if (phase3 != 3)

		                        UnityEngine.TouchPhase phase4 = .phase

		                        if (phase4 != 4)
                                    goto INSN_181A8A14C
                                endif

		                        if (m_AzimuthAngle == 0)
		                            this.mainFingerId = 4294967295
		                        endif
                                
		                        this.subFingerId = 4294967295

		                        if (m_AzimuthAngle != 0)
                                    goto INSN_181A8A14C
                                endif
		                        UnityEngine.Events.UnityAction`2<System.Int32,UnityEngine.Vector2> onTouchMoveCancel = MagicaCloth.SimpleInputManager.OnTouchMoveCancel
		                    else

		                        if (m_AzimuthAngle == 0)
		                            this.mainFingerId = 4294967295
		                        endif
                                
		                        this.subFingerId = 4294967295

		                        if (m_AzimuthAngle != 0)
                                    goto INSN_181A8A14C
                                endif
		                        UnityEngine.Vector2[] downPos = this.downPos
		                        UnityEngine.Vector2 local23 = downPos[0]
		                        UnityEngine.Vector2 local24 = downPos[0]

		                        UnityEngine.Vector2 position = .position

		                        System.Single single2 = UnityEngine.Vector2.Distance()
		                        System.Single tapRadiusCm = this.tapRadiusCm

		                        if (tapRadiusCm >= single2)
                                    goto INSN_181A89A62
                                endif
		                        UnityEngine.Vector2[] downPos2 = this.downPos
		                        UnityEngine.Vector2 local31 = downPos2[0]
		                        UnityEngine.Vector2 local32 = downPos2[0]

		                        UnityEngine.Vector2 position2 = .position
		                        UnityEngine.Vector2[] flickDownPos = this.flickDownPos
		                        UnityEngine.Vector2 local36 = flickDownPos[0]
		                        UnityEngine.Vector2 local37 = flickDownPos[0]
		                        System.Single[] flickDownTime = this.flickDownTime
		                        System.Single local39 = flickDownTime[0]

		                        System.Boolean boolean = this.CheckFlic()

		                        INSN_181A89A62:
		                        UnityEngine.Events.UnityAction`2<System.Int32,UnityEngine.Vector2> onTouchTap = MagicaCloth.SimpleInputManager.OnTouchTap

		                        if (onTouchTap == 0)
                                    goto INSN_181A89A99
                                endif

		                        UnityEngine.Vector2 position3 = .position
		                        ulong local45 = 0

		                        onTouchTap.Invoke(local45, position3) //(T0 arg0, T1 arg1)

		                        INSN_181A89A99:
		                        UnityEngine.Events.UnityAction`2<System.Int32,UnityEngine.Vector2> onTouchUp = MagicaCloth.SimpleInputManager.OnTouchUp
		                    else
		                        System.Int32 mainFingerId = this.mainFingerId
		                        ulong local48 = 0

		                        UnityEngine.Vector2 zero = UnityEngine.Vector2.zero
		                        ulong local50 = 0

		                        UnityEngine.Vector2 zero2 = UnityEngine.Vector2.zero
		                        ulong local52 = 0

		                        UnityEngine.Vector2 zero3 = UnityEngine.Vector2.zero
		                        ulong local54 = 0

		                        UnityEngine.Vector2 zero4 = UnityEngine.Vector2.zero

		                        UnityEngine.Touch touch2 = UnityEngine.Input.GetTouch(local54) //(Int32 index)
		                        System.Int32 mainFingerId2 = this.mainFingerId
		                        System.Single m_maximumPossiblePressure2 = touch2.m_maximumPossiblePressure
		                        System.Single m_AzimuthAngle2 = touch2.m_AzimuthAngle

		                        [instruction error - managed method being called is null]

		                        if (mainFingerId2 != m_AzimuthAngle2)
		                            System.Int32 subFingerId = this.subFingerId

		                            [instruction error - managed method being called is null]

		                            if (subFingerId != m_AzimuthAngle2)
                                        goto INSN_181A89BA4
                                    endif

		                            UnityEngine.Vector2 position4 = local54.position

		                            UnityEngine.Vector2 deltaPosition = local54.deltaPosition
		                        else

		                            UnityEngine.Vector2 position5 = local54.position
		                            ulong local71 = 0

		                            UnityEngine.Vector2 deltaPosition2 = local54.deltaPosition
		                        endif
                                
		                        local4 += 1

		                        INSN_181A89BA4:
		                        local4 += 1

		                        if (local4 != 2)
                                    goto INSN_181A89C9A
                                endif

		                        System.Single single3 = UnityEngine.Vector2.Distance(local54, local71) //(Vector2 a, Vector2 b)

		                        System.Single single4 = UnityEngine.Vector2.Distance(local54, local71) //(Vector2 a, Vector2 b)
		                        ulong local78 = 0

		                        System.Single deltaTime = UnityEngine.Time.deltaTime
		                        ulong local80 = 0

		                        System.Int32 width = UnityEngine.Screen.width
		                        ulong local82 = 0
		                        mainFingerId2 = width

		                        System.Int32 height = UnityEngine.Screen.height
		                        ulong local84 = 0

		                        System.Single deltaTime2 = UnityEngine.Time.deltaTime
		                        UnityEngine.Events.UnityAction`2<System.Single,System.Single> onTouchPinch = MagicaCloth.SimpleInputManager.OnTouchPinch

		                        if (onTouchPinch == 0)
                                    goto INSN_181A89C9A
                                endif
		                        m_maximumPossiblePressure2 = single3

		                        onTouchPinch.Invoke()

		                        INSN_181A89C9A:

		                        if (m_AzimuthAngle != 0)
                                    goto INSN_181A8A14C
                                endif
		                        ulong local87 = 0

		                        UnityEngine.Vector2 position6 = .position
		                        UnityEngine.Vector2[] lastPos = this.lastPos
		                        single3 = deltaTime
		                        ulong local90 = 0

		                        System.Single deltaTime3 = UnityEngine.Time.deltaTime

		                        UnityEngine.Vector2 vector2 = this.CalcScreenRatioVector(local87) //(Vector2 vec)
		                        ulong local94 = 0

		                        System.Single deltaTime4 = UnityEngine.Time.deltaTime
		                        UnityEngine.Events.UnityAction`4<System.Int32,UnityEngine.Vector2,UnityEngine.Vector2,UnityEngine.Vector2> onDoubleTouchMove = MagicaCloth.SimpleInputManager.OnDoubleTouchMove

		                        if (onDoubleTouchMove == 0)
                                    goto INSN_181A89DB0
                                endif

		                        UnityEngine.Vector2 position7 = .position

		                        onDoubleTouchMove.Invoke()

		                        INSN_181A89DB0:
		                        UnityEngine.Vector2[] lastPos2 = this.lastPos

		                        UnityEngine.Vector2 position8 = .position
		                        lastPos2[0] = deltaTime4
		                        lastPos2[0] = m_maximumPossiblePressure2

		                        if (m_AzimuthAngle != 0)
                                    goto INSN_181A89FAD
                                endif
		                        ulong local104 = 0

		                        UnityEngine.Vector2 position9 = .position
		                        UnityEngine.Vector2[] lastPos3 = this.lastPos
		                        single3 = deltaTime
		                        ulong local107 = 0

		                        System.Single deltaTime5 = UnityEngine.Time.deltaTime

		                        UnityEngine.Vector2 vector22 = this.CalcScreenRatioVector(local104) //(Vector2 vec)
		                        ulong local111 = 0

		                        System.Single deltaTime6 = UnityEngine.Time.deltaTime
		                        UnityEngine.Events.UnityAction`4<System.Int32,UnityEngine.Vector2,UnityEngine.Vector2,UnityEngine.Vector2> onTouchMove = MagicaCloth.SimpleInputManager.OnTouchMove

		                        if (onTouchMove == 0)
                                    goto INSN_181A89F17
                                endif

		                        UnityEngine.Vector2 position10 = .position

		                        onTouchMove.Invoke()

		                        INSN_181A89F17:
		                        UnityEngine.Vector2[] flickDownPos2 = this.flickDownPos
		                        UnityEngine.Vector2 local119 = flickDownPos2[0]
		                        UnityEngine.Vector2 local120 = flickDownPos2[0]

		                        UnityEngine.Vector2 position11 = .position
		                        flickDownPos2[0] = deltaTime6
		                        ulong local123 = 0
		                        flickDownPos2[0] = m_maximumPossiblePressure2
		                        System.Single[] flickDownTime2 = this.flickDownTime

		                        System.Single time = UnityEngine.Time.time
		                        flickDownTime2[0] = time

		                        INSN_181A89FAD:
		                        UnityEngine.Vector2[] lastPos4 = this.lastPos

		                        UnityEngine.Vector2 position12 = .position
		                        lastPos4[0] = time
		                        lastPos4[0] = m_maximumPossiblePressure2
		                    else

		                        System.Boolean isUI = this.IsUI()

		                        if (isUI == False)
		                            UnityEngine.Vector2[] downPos3 = this.downPos

		                            UnityEngine.Vector2 position13 = .position
		                            downPos3[0] = m_TapCount
		                            downPos3[0] = m_maximumPossiblePressure
		                            UnityEngine.Vector2[] lastPos5 = this.lastPos

		                            UnityEngine.Vector2 position14 = .position
		                            lastPos5[0] = m_TapCount
		                            lastPos5[0] = m_maximumPossiblePressure
		                            UnityEngine.Vector2[] flickDownPos3 = this.flickDownPos

		                            UnityEngine.Vector2 position15 = .position
		                            flickDownPos3[0] = m_TapCount
		                            flickDownPos3[0] = m_maximumPossiblePressure

		                            if (m_AzimuthAngle != 0)
		                                this.subFingerId = m_AzimuthAngle
		                            else
		                                System.Single[] flickDownTime3 = this.flickDownTime
		                                ulong local140 = 0
		                                this.mainFingerId = local4

		                                System.Single time2 = UnityEngine.Time.time
		                                flickDownTime3[0] = time2
		                                UnityEngine.Events.UnityAction`2<System.Int32,UnityEngine.Vector2> onTouchDown = MagicaCloth.SimpleInputManager.OnTouchDown
		                            endif
                                    

		                            if (onTouchDown != 0)

		                                UnityEngine.Vector2 position16 = .position
		                                ulong local145 = 0

		                                onTouchDown.Invoke(local145, position16) //(T0 arg0, T1 arg1)
		                            endif
                                    
		                            position16 += 1
		                        endif
                                
		                        return
		                    endif
                            
		                    this.mainFingerId = 18446744073709551615
		                    System.Boolean[] mouseDown = this.mouseDown
		                    local4 += 1
		                    local4. = 0
		                    ulong local147 = 0

		                    UnityEngine.RuntimePlatform platform = UnityEngine.Application.platform

		                    if (platform != 11)
                                goto INSN_181A8A163
                            endif

		                    System.Boolean keyInt = UnityEngine.Input.GetKeyInt(local147) //(KeyCode key)

		                    if (keyInt == False)
                                goto INSN_181A8A163
                            endif
		                    System.Single lastTime = this.lastTime
		                    ulong local152 = 0

		                    System.Single time3 = UnityEngine.Time.time

		                    if (time3 <= lastTime)
                                goto INSN_181A8A163
                            endif
		                    ulong local154 = 0

		                    System.Single time4 = UnityEngine.Time.time
		                    this.lastTime = time4
		                    UnityEngine.Events.UnityAction onBackButton = MagicaCloth.SimpleInputManager.OnBackButton

		                    if (onBackButton == 0)
                                goto INSN_181A8A163
                            endif

		                    onBackButton.Invoke()
		                    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.SimpleInputManager
	UnityEngine.Vector2 CalcScreenRatioVector(UnityEngine.Vector2 vec)
		ulong local2 = 0

		System.Int32 width = UnityEngine.Screen.width
		ulong local4 = 0

		System.Int32 height = UnityEngine.Screen.height
		return height



	Generated Pseudocode:

	Declaring Type: MagicaCloth.SimpleInputManager
	System.Boolean CheckFlic(System.Int32 fid, UnityEngine.Vector2 oldpos, UnityEngine.Vector2 nowpos, UnityEngine.Vector2 downpos, System.Single flicktime)

		System.Single single = UnityEngine.Vector2.Distance()
		System.Single screenDpc = this.screenDpc

		if (single > this.flickRangeCm)
		    ulong local9 = 0

		    System.Single time = UnityEngine.Time.time
		    System.Single flickCheckSpeed = this.flickCheckSpeed

		    if (screenDpc < flickCheckSpeed)
		    endif
            
		    UnityEngine.Events.UnityAction`4<System.Int32,UnityEngine.Vector2,UnityEngine.Vector2,UnityEngine.Vector2> onTouchFlick = MagicaCloth.SimpleInputManager.OnTouchFlick

		    if (onTouchFlick == 0)
                goto INSN_181A89403
            endif
		    ulong local13 = 0

		    System.Int32 width = UnityEngine.Screen.width
		    ulong local15 = 0

		    System.Int32 height = UnityEngine.Screen.height

		    onTouchFlick.Invoke()

		    INSN_181A89403:
		else
		    ulong local18 = 0
		endif
        
		return local18



	Generated Pseudocode:

	Declaring Type: MagicaCloth.SimpleInputManager
	System.Void UpdateMouse()
		System.Int32 8 = 8

		System.Boolean keyDownInt = UnityEngine.Input.GetKeyDownInt(8) //(KeyCode key)

		if (keyDownInt == False)
		    ulong local3 = 0

		    System.Boolean mouseButtonDown = UnityEngine.Input.GetMouseButtonDown(local3) //(Int32 button)

		    if (mouseButtonDown != False)

		        System.Boolean isUI = this.IsUI()

		        if (isUI != False)
                    goto INSN_181A8AA86
                endif
		        System.Boolean[] mouseDown = this.mouseDown

		        if ( == local3)

		            if (local3 == 0)
		                System.Single[] flickDownTime = this.flickDownTime
		                ulong local10 = 0

		                System.Single time = UnityEngine.Time.time
		                flickDownTime[0] = time
		            endif
                    
		            local3. = 1
		            UnityEngine.Vector2[] downPos = this.downPos

		            UnityEngine.Vector3 mousePosition = UnityEngine.Input.mousePosition
		            downPos[0] = constant20
		            downPos[0] = constant21
		            UnityEngine.Vector2[] mouseOldMovePos = this.mouseOldMovePos

		            UnityEngine.Vector3 mousePosition2 = UnityEngine.Input.mousePosition
		            mouseOldMovePos[0] = constant20
		            mouseOldMovePos[0] = constant21

		            if (local3 != 0)
                        goto INSN_181A8A5A7
                    endif
		            UnityEngine.Vector2[] flickDownPos = this.flickDownPos

		            UnityEngine.Vector3 mousePosition3 = UnityEngine.Input.mousePosition
		            flickDownPos[0] = constant20
		            flickDownPos[0] = constant21

		            INSN_181A8A5A7:
		            UnityEngine.Events.UnityAction`2<System.Int32,UnityEngine.Vector2> onTouchDown = MagicaCloth.SimpleInputManager.OnTouchDown

		            if (onTouchDown == 0)
                        goto INSN_181A8A5F2
                    endif

		            UnityEngine.Vector3 mousePosition4 = UnityEngine.Input.mousePosition

		            onTouchDown.Invoke(local3, null) //(T0 arg0, T1 arg1)
		        endif
                

		        System.Boolean mouseButtonUp = UnityEngine.Input.GetMouseButtonUp(local3) //(Int32 button)

		        if (mouseButtonUp == False)
                    goto INSN_181A8A853
                endif
		        System.Boolean[] mouseDown2 = this.mouseDown

		        if ( == local3)
                    goto INSN_181A8A853
                endif
		        local3. = local3

		        if (local3 != 0)
                    goto INSN_181A8A717
                endif
		        UnityEngine.Vector2[] mouseOldMovePos2 = this.mouseOldMovePos
		        UnityEngine.Vector2 vector2 = mouseOldMovePos2[local3]

		        UnityEngine.Vector3 mousePosition5 = UnityEngine.Input.mousePosition
		        UnityEngine.Vector2[] flickDownPos2 = this.flickDownPos
		        UnityEngine.Vector2 vector22 = flickDownPos2[local3]
		        System.Single[] flickDownTime2 = this.flickDownTime
		        System.Single single = flickDownTime2[local3]

		        System.Boolean boolean = this.CheckFlic()

		        INSN_181A8A717:
		        UnityEngine.Vector2[] mouseOldMovePos3 = this.mouseOldMovePos
		        ulong local39 = 0

		        UnityEngine.Vector2 zero = UnityEngine.Vector2.zero
		        mouseOldMovePos3[0] = zero
		        mouseOldMovePos3[0] = constant37
		        UnityEngine.Events.UnityAction`2<System.Int32,UnityEngine.Vector2> onTouchUp = MagicaCloth.SimpleInputManager.OnTouchUp

		        if (onTouchUp == 0)
                    goto INSN_181A8A7A0
                endif

		        UnityEngine.Vector3 mousePosition6 = UnityEngine.Input.mousePosition

		        onTouchUp.Invoke(local3, vector2) //(T0 arg0, T1 arg1)

		        INSN_181A8A7A0:
		        UnityEngine.Vector2[] downPos2 = this.downPos
		        UnityEngine.Vector2 local45 = downPos2[0]
		        UnityEngine.Vector2 local46 = downPos2[0]

		        UnityEngine.Vector3 mousePosition7 = UnityEngine.Input.mousePosition
		        ulong local49 = 0

		        System.Single single2 = UnityEngine.Vector2.Distance()
		        System.Single tapRadiusCm = this.tapRadiusCm
		        UnityEngine.Events.UnityAction`2<System.Int32,UnityEngine.Vector2> onTouchTap = MagicaCloth.SimpleInputManager.OnTouchTap

		        if (onTouchTap == 0)
                    goto INSN_181A8A853
                endif

		        UnityEngine.Vector3 mousePosition8 = UnityEngine.Input.mousePosition
		        tapRadiusCm = single2

		        onTouchTap.Invoke(local3, local49) //(T0 arg0, T1 arg1)

		        INSN_181A8A853:
		        System.Boolean[] mouseDown3 = this.mouseDown

		        if ( == local3)
                    goto INSN_181A8AA86
                endif

		        UnityEngine.Vector3 mousePosition9 = UnityEngine.Input.mousePosition

		        UnityEngine.Vector3 mousePosition10 = UnityEngine.Input.mousePosition
		        UnityEngine.Vector2[] mouseOldMovePos4 = this.mouseOldMovePos
		        UnityEngine.Vector2 vector23 = mouseOldMovePos4[local3]
		        ulong local62 = 0

		        System.Single deltaTime = UnityEngine.Time.deltaTime
		        UnityEngine.Events.UnityAction`4<System.Int32,UnityEngine.Vector2,UnityEngine.Vector2,UnityEngine.Vector2> onTouchMove = MagicaCloth.SimpleInputManager.OnTouchMove

		        if (onTouchMove == 0)
                    goto INSN_181A8A9D9
                endif

		        UnityEngine.Vector3 mousePosition11 = UnityEngine.Input.mousePosition

		        UnityEngine.Vector2 vector24 = this.CalcScreenRatioVector(local45) //(Vector2 vec)
		        ulong local69 = 0

		        System.Single deltaTime2 = UnityEngine.Time.deltaTime

		        onTouchMove.Invoke()

		        INSN_181A8A9D9:
		        UnityEngine.Vector2[] mouseOldMovePos5 = this.mouseOldMovePos

		        UnityEngine.Vector3 mousePosition12 = UnityEngine.Input.mousePosition
		        mouseOldMovePos5[0] = deltaTime2
		        mouseOldMovePos5[0] = vector24
		        UnityEngine.Vector2[] flickDownPos3 = this.flickDownPos
		        flickDownPos3[0] = 
		        ulong local76 = 0
		        flickDownPos3[0] = 
		        System.Single[] flickDownTime3 = this.flickDownTime

		        System.Single time2 = UnityEngine.Time.time
		        flickDownTime3[0] = time2

		        INSN_181A8AA86:
		        local3 += 1

		        System.Single axis = UnityEngine.Input.GetAxis("Mouse ScrollWheel") //(String axisName)
		        ulong local81 = 0
		        System.Single local82 = axis * this.mouseWheelSpeed
		        ulong local83 = 0

		        System.Single deltaTime3 = UnityEngine.Time.deltaTime
		        ulong local85 = 0

		        System.Int32 width = UnityEngine.Screen.width
		        ulong local87 = 0

		        System.Int32 height = UnityEngine.Screen.height
		        ulong local89 = 0

		        System.Single deltaTime4 = UnityEngine.Time.deltaTime
		        UnityEngine.Events.UnityAction`2<System.Single,System.Single> onTouchPinch = MagicaCloth.SimpleInputManager.OnTouchPinch

		        if (onTouchPinch == 0)
                    goto INSN_181A8AB29
                endif

		        onTouchPinch.Invoke()

		        INSN_181A8AB29:
		        return
		    endif
            
		    UnityEngine.Events.UnityAction onBackButton = MagicaCloth.SimpleInputManager.OnBackButton

		    if (onBackButton == 0)
                goto INSN_181A8AB7D
            endif

		    onBackButton.Invoke()
		    return
		    throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.SimpleInputManager
	System.Void .ctor()
		this.tapRadiusCm = 0.5
		this.flickRangeCm = 0.01
		this.flickCheckSpeed = 1
		this.mouseWheelSpeed = 5
		this.mainFingerId = 18446744073709551615

		base..ctor()
		return


