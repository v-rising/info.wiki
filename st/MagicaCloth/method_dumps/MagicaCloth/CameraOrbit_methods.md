Type: CameraOrbit


	Generated Pseudocode:

	Declaring Type: MagicaCloth.CameraOrbit
	System.Void Start()
		UnityEngine.Transform cameraTransform = this.cameraTransform
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(cameraTransform, local3) //(Object x, Object y)

		if (boolean != False)

		    UnityEngine.Camera component = base.GetComponent<UnityEngine.Camera>()

		    System.Boolean boolean2 = UnityEngine.Object.op_Implicit(component) //(Object exists)

		    if (boolean2 != False)

		        UnityEngine.Transform transform = component.transform
		        this.cameraTransform = transform
		    endif
            
		    UnityEngine.Transform cameraTransform2 = this.cameraTransform
		    ulong local12 = 0

		    System.Boolean boolean3 = UnityEngine.Object.op_Equality(cameraTransform2, local12) //(Object x, Object y)

		    if (boolean3 == False)
                goto INSN_18209684E
            endif
		    ulong local15 = 0

		    base.enabled = local15

		    INSN_18209684E:
		    System.Single cameraDist = this.cameraDist
		    this.setCameraDist = cameraDist
		    System.Single cameraPitch = this.cameraPitch
		    this.setCameraPitch = cameraPitch
		    System.Single cameraYaw = this.cameraYaw
		    this.setCameraYaw = cameraYaw
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.CameraOrbit
	System.Void OnEnable()
		UnityEngine.Events.UnityAction`4<System.Int32,UnityEngine.Vector2,UnityEngine.Vector2,UnityEngine.Vector2> onTouchMove = MagicaCloth.SimpleInputManager.OnTouchMove
		UnityEngine.Events.UnityAction`4<System.Int32,UnityEngine.Vector2,UnityEngine.Vector2,UnityEngine.Vector2> unityAction = new UnityEngine.Events.UnityAction`4<System.Int32,UnityEngine.Vector2,UnityEngine.Vector2,UnityEngine.Vector2>()

		unityAction..ctor(this, {'OnTouchMove' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		System.Delegate delegate = System.Delegate.Combine(onTouchMove, unityAction) //(Delegate a, Delegate b)
		ulong local5 = 0

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_18209655B
            endif
		endif
        
		 += 8
		MagicaCloth.SimpleInputManager.OnTouchDown = local5
		UnityEngine.Events.UnityAction`4<System.Int32,UnityEngine.Vector2,UnityEngine.Vector2,UnityEngine.Vector2> onDoubleTouchMove = MagicaCloth.SimpleInputManager.OnDoubleTouchMove
		UnityEngine.Events.UnityAction`4<System.Int32,UnityEngine.Vector2,UnityEngine.Vector2,UnityEngine.Vector2> unityAction2 = new UnityEngine.Events.UnityAction`4<System.Int32,UnityEngine.Vector2,UnityEngine.Vector2,UnityEngine.Vector2>()

		unityAction2..ctor(this, {'OnDoubleTouchMove' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		System.Delegate delegate2 = System.Delegate.Combine(onDoubleTouchMove, unityAction2) //(Delegate a, Delegate b)

		if (delegate2 == 0)
            goto INSN_1820964B0
        endif

		if (delegate2 == 0)
            goto INSN_182096570
        endif

		INSN_1820964B0:
		 += 16
		MagicaCloth.SimpleInputManager.OnTouchDown = delegate2
		UnityEngine.Events.UnityAction`2<System.Single,System.Single> onTouchPinch = MagicaCloth.SimpleInputManager.OnTouchPinch
		UnityEngine.Events.UnityAction`2<System.Single,System.Single> unityAction3 = new UnityEngine.Events.UnityAction`2<System.Single,System.Single>()

		unityAction3..ctor(this, {'OnTouchPinch' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		System.Delegate delegate3 = System.Delegate.Combine(onTouchPinch, unityAction3) //(Delegate a, Delegate b)

		if (delegate3 == 0)
            goto INSN_18209652A
        endif

		if (delegate3 == 0)
            goto INSN_182096567
        endif

		INSN_18209652A:
		 += 56
		MagicaCloth.SimpleInputManager.OnTouchDown = delegate3

		INSN_18209655B:

		INSN_182096570:



	Generated Pseudocode:

	Declaring Type: MagicaCloth.CameraOrbit
	System.Void OnDisable()
		UnityEngine.Events.UnityAction`4<System.Int32,UnityEngine.Vector2,UnityEngine.Vector2,UnityEngine.Vector2> onTouchMove = MagicaCloth.SimpleInputManager.OnTouchMove
		UnityEngine.Events.UnityAction`4<System.Int32,UnityEngine.Vector2,UnityEngine.Vector2,UnityEngine.Vector2> unityAction = new UnityEngine.Events.UnityAction`4<System.Int32,UnityEngine.Vector2,UnityEngine.Vector2,UnityEngine.Vector2>()

		unityAction..ctor(this, {'OnTouchMove' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		System.Delegate delegate = System.Delegate.Remove(onTouchMove, unityAction) //(Delegate source, Delegate value)
		ulong local5 = 0

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_1820962AB
            endif
		endif
        
		 += 8
		MagicaCloth.SimpleInputManager.OnTouchDown = local5
		UnityEngine.Events.UnityAction`4<System.Int32,UnityEngine.Vector2,UnityEngine.Vector2,UnityEngine.Vector2> onDoubleTouchMove = MagicaCloth.SimpleInputManager.OnDoubleTouchMove
		UnityEngine.Events.UnityAction`4<System.Int32,UnityEngine.Vector2,UnityEngine.Vector2,UnityEngine.Vector2> unityAction2 = new UnityEngine.Events.UnityAction`4<System.Int32,UnityEngine.Vector2,UnityEngine.Vector2,UnityEngine.Vector2>()

		unityAction2..ctor(this, {'OnDoubleTouchMove' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		System.Delegate delegate2 = System.Delegate.Remove(onDoubleTouchMove, unityAction2) //(Delegate source, Delegate value)

		if (delegate2 == 0)
            goto INSN_182096200
        endif

		if (delegate2 == 0)
            goto INSN_1820962C0
        endif

		INSN_182096200:
		 += 16
		MagicaCloth.SimpleInputManager.OnTouchDown = delegate2
		UnityEngine.Events.UnityAction`2<System.Single,System.Single> onTouchPinch = MagicaCloth.SimpleInputManager.OnTouchPinch
		UnityEngine.Events.UnityAction`2<System.Single,System.Single> unityAction3 = new UnityEngine.Events.UnityAction`2<System.Single,System.Single>()

		unityAction3..ctor(this, {'OnTouchPinch' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		System.Delegate delegate3 = System.Delegate.Remove(onTouchPinch, unityAction3) //(Delegate source, Delegate value)

		if (delegate3 == 0)
            goto INSN_18209627A
        endif

		if (delegate3 == 0)
            goto INSN_1820962B7
        endif

		INSN_18209627A:
		 += 56
		MagicaCloth.SimpleInputManager.OnTouchDown = delegate3

		INSN_1820962AB:

		INSN_1820962C0:



	Generated Pseudocode:

	Declaring Type: MagicaCloth.CameraOrbit
	System.Void LateUpdate()

		this.updateCamera()
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.CameraOrbit
	System.Void updateCamera()
		UnityEngine.Transform cameraTransform = this.cameraTransform
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(cameraTransform, local3) //(Object x, Object y)

		if (boolean == False)
		    UnityEngine.Transform cameraTarget = this.cameraTarget

		    System.Boolean boolean2 = UnityEngine.Object.op_Implicit(cameraTarget) //(Object exists)

		    if (boolean2 != False)
		        UnityEngine.Transform cameraTarget2 = this.cameraTarget

		        UnityEngine.Vector3 position = cameraTarget.position
		        System.Single single = position.z
		        this.cameraTargetPos.z = single
		    endif
            
		    ulong local14 = 0

		    System.Single single2 = UnityEngine.Mathf.SmoothDamp()
		    this.cameraDist = single2

		    System.Single single3 = UnityEngine.Mathf.SmoothDampAngle()
		    this.cameraPitch = single3

		    System.Single single4 = UnityEngine.Mathf.SmoothDampAngle()
		    System.Single cameraPitch = this.cameraPitch
		    this.cameraYaw = single4

		    UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Euler(single4, cameraPitch, single4) //(Single x, Single y, Single z)

		    UnityEngine.Transform transform = base.transform

		    UnityEngine.Quaternion rotation = this.rotation

		    UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.op_Multiply()

		    UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		    UnityEngine.Transform cameraTransform2 = this.cameraTransform

		    cameraTransform2.set_localPosition()
		    UnityEngine.Transform cameraTransform3 = this.cameraTransform

		    UnityEngine.Vector3 position2 = cameraTransform2.position

		    UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.LookRotation()
		    UnityEngine.Transform cameraTransform4 = this.cameraTransform

		    cameraTransform4.set_rotation()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.CameraOrbit
	System.Void updatePitchYaw(UnityEngine.Vector2 speed)
		System.Single cameraPitchMax = this.cameraPitchMax
		System.Single cameraPitchMin = this.cameraPitchMin
		System.Single local5 = speed * this.cameraYawSpeed
		this.setCameraYaw = local5
		System.Single local6 =  * this.cameraPitchSpeed
		this.setCameraPitch = local6

		System.Single single = UnityEngine.Mathf.Clamp(local6, cameraPitchMin, cameraPitchMax) //(Single value, Single min, Single max)
		this.setCameraPitch = single
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.CameraOrbit
	System.Void updateOffset(UnityEngine.Vector2 speed)
		UnityEngine.Transform cameraTransform = this.cameraTransform
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(cameraTransform, local4) //(Object x, Object y)

		if (boolean == False)
		    MagicaCloth.CameraOrbit/MoveMode moveMode = this.moveMode

		    if (moveMode == 1)
                goto INSN_182096DFB
            endif

		    if (moveMode == 2)
		        UnityEngine.Transform cameraTransform2 = this.cameraTransform

		        UnityEngine.Vector3 up = .up
		        System.Single single = up.z
		        UnityEngine.Transform cameraTransform3 = this.cameraTransform

		        UnityEngine.Vector3 right = .right
		        System.Single single2 = right.z
		        System.Single single3 = this.cameraTargetOffset.z
		        this.cameraTargetOffset.z = single3
		    endif
            
		    return

		    INSN_182096DFB:
		    System.Single single4 = this.cameraTargetOffset.y
		    System.Single local20 =  * this.moveSpeed
		    this.cameraTargetOffset.y = single4
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.CameraOrbit
	System.Void updateZoom(System.Single speed)
		System.Single setCameraDist = this.setCameraDist
		System.Single cameraDistMin = this.cameraDistMin
		System.Single cameraDistMax = this.cameraDistMax

		System.Single single = UnityEngine.Mathf.InverseLerp(cameraDistMin, cameraDistMax, setCameraDist) //(Single a, Single b, Single value)

		System.Single single2 = UnityEngine.Mathf.Clamp(single, 0.10000000149011612, 1) //(Single value, Single min, Single max)
		System.Single cameraDistMax2 = this.cameraDistMax
		System.Single cameraDistMin2 = this.cameraDistMin
		System.Single setCameraDist2 = this.setCameraDist
		this.setCameraDist = setCameraDist2

		System.Single single3 = UnityEngine.Mathf.Clamp(setCameraDist2, cameraDistMin2, cameraDistMax2) //(Single value, Single min, Single max)
		this.setCameraDist = single3
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.CameraOrbit
	System.Void OnTouchMove(System.Int32 fid, UnityEngine.Vector2 screenPos, UnityEngine.Vector2 screenVelocity, UnityEngine.Vector2 cmVelocity)
		ulong local5 = 0

		System.Single deltaTime = UnityEngine.Time.deltaTime
		System.Single local7 = deltaTime * 60

		if (fid != 2)

		    if (fid == 0)
		        System.Single cameraMaxAngleSpeed = this.cameraMaxAngleSpeed

		        UnityEngine.Vector2 vector2 = UnityEngine.Vector2.ClampMagnitude(screenVelocity, cameraMaxAngleSpeed) //(Vector2 vector, Single maxLength)
		        System.Single cameraPitchMax = this.cameraPitchMax
		        System.Single cameraPitchMin = this.cameraPitchMin
		        System.Single local15 = vector2 * this.cameraYawSpeed
		        this.setCameraYaw = local15
		        System.Single local16 = local8 * this.cameraPitchSpeed
		        this.setCameraPitch = local16

		        System.Single single = UnityEngine.Mathf.Clamp(local16, cameraPitchMin, cameraPitchMax) //(Single value, Single min, Single max)
		        this.setCameraPitch = single
		        return
		    endif
            

		    this.updateOffset(screenVelocity) //(Vector2 speed)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.CameraOrbit
	System.Void OnDoubleTouchMove(System.Int32 fid, UnityEngine.Vector2 screenPos, UnityEngine.Vector2 screenVelocity, UnityEngine.Vector2 cmVelocity)

		MagicaCloth.SimpleInputManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.SimpleInputManager>.Instance
		ulong local6 = 0

		System.Int32 touchCount = instance.GetTouchCount()

		this.updateOffset(local6) //(Vector2 speed)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.CameraOrbit
	System.Void OnTouchPinch(System.Single speedscr, System.Single speedcm)

		MagicaCloth.SimpleInputManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.SimpleInputManager>.Instance

		System.Int32 touchCount = instance.GetTouchCount()

		if (touchCount < 3)
		    System.Single setCameraDist = this.setCameraDist
		    System.Single cameraDistMax = this.cameraDistMax
		    System.Single cameraDistMin = this.cameraDistMin

		    System.Single single = UnityEngine.Mathf.InverseLerp(cameraDistMin, cameraDistMax, setCameraDist) //(Single a, Single b, Single value)

		    System.Single single2 = UnityEngine.Mathf.Clamp(single, 0.10000000149011612, 1) //(Single value, Single min, Single max)
		    System.Single cameraDistMax2 = this.cameraDistMax
		    System.Single cameraDistMin2 = this.cameraDistMin
		    System.Single setCameraDist2 = this.setCameraDist
		    this.setCameraDist = setCameraDist2

		    System.Single single3 = UnityEngine.Mathf.Clamp(setCameraDist2, cameraDistMin2, cameraDistMax2) //(Single value, Single min, Single max)
		    this.setCameraDist = single3
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.CameraOrbit
	System.Void .ctor()
		this.cameraDist = 1.5
		this.cameraPitch = 21
		this.cameraYaw = 180
		this.cameraDistHokanTime = 0.1
		this.cameraAngleHokanTime = 0.1
		this.cameraDistSpeed = 0.02
		this.cameraDistMax = 8
		this.cameraDistMin = 0.1
		this.cameraYawSpeed = 0.3
		this.cameraPitchSpeed = 0.3
		this.cameraMaxAngleSpeed = 100
		this.cameraPitchMax = 89
		this.cameraPitchMin = -89
		this.moveMode = 2
		this.moveSpeed = 0.002

		base..ctor()
		return


