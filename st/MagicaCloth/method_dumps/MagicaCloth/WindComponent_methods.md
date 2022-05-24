Type: WindComponent


	Generated Pseudocode:

	Declaring Type: MagicaCloth.WindComponent
	MagicaCloth.RuntimeStatus get_Status()
		MagicaCloth.RuntimeStatus status = this.status
		return status



	Generated Pseudocode:

	Declaring Type: MagicaCloth.WindComponent
	System.Void Start()

		this.Init()
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.WindComponent
	System.Void OnEnable()
		MagicaCloth.RuntimeStatus status = this.status

		System.Boolean boolean = status.SetEnable(True) //(Boolean sw)
		MagicaCloth.RuntimeStatus status2 = this.status

		System.Boolean boolean2 = status2.UpdateStatus()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.WindComponent
	System.Void OnDisable()
		MagicaCloth.RuntimeStatus status = this.status
		ulong local3 = 0

		System.Boolean boolean = status.SetEnable(local3) //(Boolean sw)
		MagicaCloth.RuntimeStatus status2 = this.status

		System.Boolean boolean2 = status2.UpdateStatus()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.WindComponent
	System.Void OnDestroy()

		this.OnDispose()
		MagicaCloth.RuntimeStatus status = this.status

		status.SetDispose()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.WindComponent
	System.Void Update()
		MagicaCloth.RuntimeStatus status = this.status

		System.Boolean isInitSuccess = status.IsInitSuccess

		if (isInitSuccess != False)

		    System.Boolean boolean = this.VerifyData()
		    MagicaCloth.RuntimeStatus status2 = this.status
		    System.Boolean local6 = boolean == False

		    System.Boolean boolean2 = status2.SetRuntimeError(local6) //(Boolean sw)
		    MagicaCloth.RuntimeStatus status3 = this.status

		    System.Boolean boolean3 = status3.UpdateStatus()
		    MagicaCloth.RuntimeStatus status4 = this.status

		    System.Boolean isActive = status4.IsActive

		    if (isActive != False)

		        this.CreateWind()
		        return
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.WindComponent
	System.Void Init()
		MagicaCloth.RuntimeStatus status = this.status
		System.Action action = new System.Action()

		action..ctor(this, {'OnUpdateStatus' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		status.UpdateStatusAction = action
		MagicaCloth.RuntimeStatus status2 = this.status
		System.Func`1<System.Object> func = new System.Func`1<System.Object>()

		func..ctor(this, {'<Init>b__9_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		status2.OwnerFunc = func
		MagicaCloth.RuntimeStatus status3 = this.status

		if (status3.init == False)

		    if (status3.initStart == False)

		        status3.SetInitStart()

		        System.Boolean boolean = this.VerifyData()

		        if (boolean == False)
                    goto INSN_18208D612
                endif

		        this.OnInit()
		        MagicaCloth.RuntimeStatus status4 = this.status

		        System.Boolean isInitError = status4.IsInitError

		        if (isInitError == False)
		            MagicaCloth.RuntimeStatus status5 = this.status

		            status5.SetInitComplete()
		            MagicaCloth.RuntimeStatus status6 = this.status

		            System.Boolean boolean2 = status6.UpdateStatus()
		        endif
                
		        return

		        INSN_18208D612:

		        status3.SetInitError()
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.WindComponent
	System.Void OnUpdateStatus()
		MagicaCloth.RuntimeStatus status = this.status

		System.Boolean isActive = status.IsActive

		if (isActive == False)

		    this.CreateWind()
		    return
		endif
        

		this.CreateWind()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.WindComponent
	System.Boolean VerifyData()
		return True



	Generated Pseudocode:

	Declaring Type: MagicaCloth.WindComponent
	System.Void OnInit()

		this.CreateWind()
		MagicaCloth.RuntimeStatus status = this.status

		System.Boolean isActive = status.IsActive

		if (isActive != False)

		    this.EnableWind()
		    return
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.WindComponent
	System.Void OnDispose()

		System.Boolean isInstance = MagicaCloth.CreateSingleton`1.IsInstance()

		if (isInstance != False)

		    System.Boolean isInstance2 = MagicaCloth.CreateSingleton`1.IsInstance()

		    if (isInstance2 != False)

		        MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		        MagicaCloth.PhysicsManagerWindData wind = instance.Wind
		        System.Int32 windId = this.windId

		        wind.RemoveWind(windId) //(Int32 windId)
		    endif
            
		    this.windId = 4294967295
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.WindComponent
	System.Void OnUpdate()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.WindComponent
	System.Void OnActive()

		this.EnableWind()
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.WindComponent
	System.Void OnInactive()

		System.Boolean isInstance = MagicaCloth.CreateSingleton`1.IsInstance()

		if (isInstance != False)

		    MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		    MagicaCloth.PhysicsManagerWindData wind = instance.Wind
		    System.Int32 windId = this.windId

		    UnityEngine.Transform transform = base.transform
		    ulong local9 = 0

		    wind.SetEnable(windId, local9, transform) //(Int32 windId, Boolean sw, Transform target)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.WindComponent
	System.Void EnableWind()

		MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		MagicaCloth.PhysicsManagerWindData wind = instance.Wind
		System.Int32 windId = this.windId

		UnityEngine.Transform transform = base.transform

		wind.SetEnable(windId, True, transform) //(Int32 windId, Boolean sw, Transform target)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.WindComponent
	System.Void DisableWind()

		System.Boolean isInstance = MagicaCloth.CreateSingleton`1.IsInstance()

		if (isInstance != False)

		    MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		    MagicaCloth.PhysicsManagerWindData wind = instance.Wind
		    System.Int32 windId = this.windId

		    UnityEngine.Transform transform = base.transform
		    ulong local9 = 0

		    wind.SetEnable(windId, local9, transform) //(Int32 windId, Boolean sw, Transform target)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.WindComponent
	System.Void RemoveWind()

		System.Boolean isInstance = MagicaCloth.CreateSingleton`1.IsInstance()

		if (isInstance != False)

		    MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		    MagicaCloth.PhysicsManagerWindData wind = instance.Wind
		    System.Int32 windId = this.windId

		    wind.RemoveWind(windId) //(Int32 windId)
		endif
        
		this.windId = 4294967295
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.WindComponent
	System.Void .ctor()
		this.windId = 4294967295
		MagicaCloth.RuntimeStatus runtimeStatus = new MagicaCloth.RuntimeStatus()

		runtimeStatus..ctor()
		this.status = runtimeStatus

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.WindComponent
	System.Object <Init>b__9_0()
		return this


