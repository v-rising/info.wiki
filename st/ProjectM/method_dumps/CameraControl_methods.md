Type: CameraControl


	Generated Pseudocode:

	Declaring Type: CameraControl
	System.Void Start()

		UnityEngine.Transform transform = base.transform

		UnityEngine.Vector3 eulerAngles = .eulerAngles
		System.Single single = eulerAngles.z
		this.yaw = 

		UnityEngine.Transform transform2 = base.transform

		UnityEngine.Vector3 eulerAngles2 = .eulerAngles
		this.pitch = 
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: CameraControl
	System.Void Update()
		ulong local1 = 0

		System.Boolean enabled = base.enabled

		if (enabled != False)
		    ulong local4 = 0

		    System.Int32 touchCount = UnityEngine.Input.touchCount
		    System.Int32 1 = 1

		    System.Boolean mouseButton = UnityEngine.Input.GetMouseButton(1) //(Int32 button)

		    if (mouseButton != False)

		        System.Single axis = UnityEngine.Input.GetAxis("MouseX") //(String axisName)
		        System.Single lookSpeedV = this.lookSpeedV
		        System.Single pitch = this.pitch
		        this.yaw = axis

		        System.Single axis2 = UnityEngine.Input.GetAxis("MouseY") //(String axisName)
		        this.pitch = pitch

		        UnityEngine.Transform transform = base.transform
		        System.Single pitch2 = this.pitch
		        System.Single single = this.yaw

		        transform.set_eulerAngles()

		        UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		        ulong local24 = 0
		        System.Single single2 = zero.z

		        System.Single deltaTime = UnityEngine.Time.deltaTime
		        lookSpeedV = deltaTime
		        System.Single local28 = lookSpeedV * this.dragSpeed

		        System.Boolean keyInt = UnityEngine.Input.GetKeyInt(304) //(KeyCode key)

		        if (keyInt != False)
		            System.Single local30 = local28 * 5
		        endif
                
		        System.Int32 115 = 115

		        System.Boolean keyInt2 = UnityEngine.Input.GetKeyInt(115) //(KeyCode key)

		        if (keyInt2 == False)
                    goto INSN_1847C1175
                endif

		        INSN_1847C1175:
		        System.Int32 119 = 119

		        System.Boolean keyInt3 = UnityEngine.Input.GetKeyInt(119) //(KeyCode key)

		        if (keyInt3 == False)
                    goto INSN_1847C118D
                endif

		        INSN_1847C118D:
		        System.Int32 97 = 97

		        System.Boolean keyInt4 = UnityEngine.Input.GetKeyInt(97) //(KeyCode key)

		        if (keyInt4 == False)
                    goto INSN_1847C11AB
                endif

		        INSN_1847C11AB:
		        System.Int32 100 = 100

		        System.Boolean keyInt5 = UnityEngine.Input.GetKeyInt(100) //(KeyCode key)

		        if (keyInt5 == False)
                    goto INSN_1847C11C3
                endif

		        INSN_1847C11C3:
		        System.Int32 113 = 113

		        System.Boolean keyInt6 = UnityEngine.Input.GetKeyInt(113) //(KeyCode key)

		        if (keyInt6 == False)
                    goto INSN_1847C11E1
                endif

		        INSN_1847C11E1:
		        System.Int32 101 = 101

		        System.Boolean keyInt7 = UnityEngine.Input.GetKeyInt(101) //(KeyCode key)

		        if (keyInt7 == False)
                    goto INSN_1847C11F9
                endif

		        INSN_1847C11F9:

		        UnityEngine.Transform transform2 = base.transform
		        System.Int32 1 = 1

		        transform2.Translate()
		    endif
            
		    System.Int32 2 = 2

		    System.Boolean mouseButton2 = UnityEngine.Input.GetMouseButton(2) //(Int32 button)

		    if (mouseButton2 == False)
                goto INSN_1847C12D1
            endif

		    UnityEngine.Transform transform3 = base.transform

		    System.Single axisRaw = UnityEngine.Input.GetAxisRaw("MouseX") //(String axisName)
		    ulong local52 = 0

		    System.Single deltaTime2 = UnityEngine.Time.deltaTime

		    System.Single axisRaw2 = UnityEngine.Input.GetAxisRaw("MouseY") //(String axisName)
		    ulong local57 = 0

		    System.Single deltaTime3 = UnityEngine.Time.deltaTime
		    ulong local59 = 0
		    System.Single local61 = axisRaw2 * this.dragSpeed

		    transform3.Translate(axisRaw, local61, local59) //(Single x, Single y, Single z)

		    INSN_1847C12D1:

		    UnityEngine.Transform transform4 = base.transform

		    System.Single axis3 = UnityEngine.Input.GetAxis("MouseScroll") //(String axisName)
		    System.Single local66 = axis3 * this.zoomSpeed

		    transform4.Translate()
		endif
        
		return

		UnityEngine.Touch touch = UnityEngine.Input.GetTouch()
		System.Single single3 = touch.m_RawPosition.y
		System.Int32 m_TapCount = touch.m_TapCount
		System.Single m_maximumPossiblePressure = touch.m_maximumPossiblePressure

		UnityEngine.Vector2 deltaPosition = .deltaPosition
		  =  * .

		UnityEngine.Vector2 deltaPosition2 = .deltaPosition
		  =  * .

		UnityEngine.Transform transform5 = .transform

		transform5.set_eulerAngles()
		ulong local88 = 0

		System.Int32 touchCount2 = UnityEngine.Input.touchCount

		if (touchCount2 <= 1)
            goto INSN_1847C131C
        endif
		System.Int32 1 = 1

		UnityEngine.Touch touch2 = UnityEngine.Input.GetTouch(local88) //(Int32 index)
		System.Single m_maximumPossiblePressure2 = touch2.m_maximumPossiblePressure

		UnityEngine.Vector2 deltaPosition3 = local88.deltaPosition

		UnityEngine.Vector2 deltaPosition4 = local88.deltaPosition

		UnityEngine.Transform transform6 = .transform
		ulong local102 = 0

		System.Single deltaTime4 = UnityEngine.Time.deltaTime
		System.Int32 1 = 1

		transform6.Translate()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: CameraControl
	System.Void .ctor()
		this.lookSpeedH = 2
		this.lookSpeedV = 2
		this.zoomSpeed = 2
		this.dragSpeed = 5

		base..ctor()
		return


