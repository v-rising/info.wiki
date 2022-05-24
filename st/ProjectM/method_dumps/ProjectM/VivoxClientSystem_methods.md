Type: VivoxClientSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxClientSystem
	static System.Uri get_APIEndpoint()
		System.Uri APIEndpoint = ProjectM.VivoxClientSystem.<APIEndpoint>k__BackingField
		return APIEndpoint



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxClientSystem
	static System.Void set_APIEndpoint(System.Uri value)
		 += 8
		ProjectM.VivoxClientSystem._Instance = value



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxClientSystem
	static System.Void add_LoggingIn(System.Action`1<VivoxUnity.ILoginSession> value)
		System.Action`1<VivoxUnity.ILoginSession> loggingIn = ProjectM.VivoxClientSystem.LoggingIn

		System.Delegate delegate = System.Delegate.Combine(loggingIn, value) //(Delegate a, Delegate b)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_184A66945
            endif
		endif
        
		 += 32

		if (delegate == loggingIn)
		    return

		    INSN_184A66945:



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxClientSystem
	static System.Void remove_LoggingIn(System.Action`1<VivoxUnity.ILoginSession> value)
		System.Action`1<VivoxUnity.ILoginSession> loggingIn = ProjectM.VivoxClientSystem.LoggingIn

		System.Delegate delegate = System.Delegate.Remove(loggingIn, value) //(Delegate source, Delegate value)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_184A66DA5
            endif
		endif
        
		 += 32

		if (delegate == loggingIn)
		    return

		    INSN_184A66DA5:



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxClientSystem
	static System.Void add_LoggedIn(System.Action`1<VivoxUnity.ILoginSession> value)
		System.Action`1<VivoxUnity.ILoginSession> loggedIn = ProjectM.VivoxClientSystem.LoggedIn

		System.Delegate delegate = System.Delegate.Combine(loggedIn, value) //(Delegate a, Delegate b)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_184A66745
            endif
		endif
        
		 += 40

		if (delegate == loggedIn)
		    return

		    INSN_184A66745:



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxClientSystem
	static System.Void remove_LoggedIn(System.Action`1<VivoxUnity.ILoginSession> value)
		System.Action`1<VivoxUnity.ILoginSession> loggedIn = ProjectM.VivoxClientSystem.LoggedIn

		System.Delegate delegate = System.Delegate.Remove(loggedIn, value) //(Delegate source, Delegate value)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_184A66BA5
            endif
		endif
        
		 += 40

		if (delegate == loggedIn)
		    return

		    INSN_184A66BA5:



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxClientSystem
	static System.Void add_LoggedOut(System.Action`1<VivoxUnity.ILoginSession> value)
		System.Action`1<VivoxUnity.ILoginSession> loggedOut = ProjectM.VivoxClientSystem.LoggedOut

		System.Delegate delegate = System.Delegate.Combine(loggedOut, value) //(Delegate a, Delegate b)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_184A66845
            endif
		endif
        
		 += 48

		if (delegate == loggedOut)
		    return

		    INSN_184A66845:



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxClientSystem
	static System.Void remove_LoggedOut(System.Action`1<VivoxUnity.ILoginSession> value)
		System.Action`1<VivoxUnity.ILoginSession> loggedOut = ProjectM.VivoxClientSystem.LoggedOut

		System.Delegate delegate = System.Delegate.Remove(loggedOut, value) //(Delegate source, Delegate value)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_184A66CA5
            endif
		endif
        
		 += 48

		if (delegate == loggedOut)
		    return

		    INSN_184A66CA5:



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxClientSystem
	static System.Void add_LoggingOut(System.Action`1<VivoxUnity.ILoginSession> value)
		System.Action`1<VivoxUnity.ILoginSession> loggingOut = ProjectM.VivoxClientSystem.LoggingOut

		System.Delegate delegate = System.Delegate.Combine(loggingOut, value) //(Delegate a, Delegate b)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_184A66A45
            endif
		endif
        
		 += 56

		if (delegate == loggingOut)
		    return

		    INSN_184A66A45:



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxClientSystem
	static System.Void remove_LoggingOut(System.Action`1<VivoxUnity.ILoginSession> value)
		System.Action`1<VivoxUnity.ILoginSession> loggingOut = ProjectM.VivoxClientSystem.LoggingOut

		System.Delegate delegate = System.Delegate.Remove(loggingOut, value) //(Delegate source, Delegate value)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_184A66EA5
            endif
		endif
        
		 += 56

		if (delegate == loggingOut)
		    return

		    INSN_184A66EA5:



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxClientSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		.Execute(this, <>OnUpdate_LambdaJob0_entityQuery) //(ComponentSystemBase componentSystem, EntityQuery query)
		System.Int64 local12 = 1
		ulong local13 = 0

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant22 == 0)

		    if (local12 != 0)
		        System.UInt32 local15 = local12 - 1
		    endif
            

		    Unity.Core.TimeData time = .Time
		    System.Single deltaTime = time.DeltaTime

		    if (deltaTime <= 3)
                goto INSN_184A6293B
            endif
		    . = 1
		    . = 1
		    System.Int64 local19 = 2
		    ProjectM.VivoxClientSystem.InternalState = local19

		    INSN_184A6293B:

		    Unity.Entities.EntityManager entityManager = .EntityManager

		    Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.VivoxClientEvent>(entityManager, local13) //(EntityManager entityManager, T eventData)
		    . = 1
		    . = 0

		    [instruction error - managed method being called is null]

		    .CompleteDependency()

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    .Execute()
		    local12 += 1
		    System.Int32 2 = 2

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (constant114 != 0)
                goto INSN_184A6396E
            endif

		    if (local12 == 0)
                goto INSN_184A62ADD
            endif
		    System.UInt32 local34 = local12 - 1

		    INSN_184A62ADD:

		    [instruction error - managed method being called is null]

		    .CompleteDependency()

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    .Execute()
		    local34 += 1
		    System.Int32 2 = 2

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (constant123 != 0)
                goto INSN_184A63979
            endif

		    if (local34 == 0)
                goto INSN_184A62BB3
            endif
		    System.UInt32 local45 = local34 - 1
		    local34 = local45
		    if ( == 793) local34 = local45

		    INSN_184A62BB3:

		    [instruction error - managed method being called is null]

		    .CompleteDependency()

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    .Execute()
		    ulong local54 = 0
		    System.Int32 2 = 2

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (constant132 != 0)
                goto INSN_184A63984
            endif

		    Unity.Entities.EntityManager entityManager2 = .EntityManager

		    Unity.Entities.Entity entity2 = NetworkEvents.SendEvent<ProjectM.Network.VivoxClientEvent>()
		    . = 3
		    . = 0

		    if (SendEvent == 0)
                goto INSN_184A62E48
            endif

		    if (ILoginSession == 0)
                goto INSN_184A62E48
            endif

		    if (local54 >= SendEvent)
                goto INSN_184A62E2B
            endif
		    local54 += local54

		    if (constant182 == ILoginSession)
                goto INSN_184A62EB6
            endif
		    local54 += 1

		    INSN_184A62E2B:
		    System.Int64 local62 = 7
		      = local54.

		    INSN_184A62E48:

		    if (local62 == 0)
                goto INSN_184A62ED0
            endif

		    if ("Tried to logout when not logged in" != 1)
                goto INSN_184A62ED0
            endif

		    INSN_184A62EB6:
		     += ILoginSession
		     += 424
		     += 

		    INSN_184A62ED0:

		    UnityEngine.Debug.Log("Tried to logout when not logged in") //(Object message)
		    . = 0

		    if (local62 == 0)
                goto INSN_184A63317
            endif

		    if (constant212 != 2)
                goto INSN_184A63317
            endif

		    Unity.Core.TimeData time2 = .Time
		    ulong local69 = 0

		    System.Boolean boolean = .HasSingleton<ProjectM.Network.LocalUser>()

		    if (boolean == False)
                goto INSN_184A634BE
            endif

		    Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		    Unity.Entities.EntityManager entityManager3 = .EntityManager

		    ProjectM.Controller componentData = .GetComponentData<ProjectM.Controller>()
		    System.Int32 version = componentData.PreviouslyControlled.Version

		    System.Boolean boolean2 = .TryGetSyncedEntity(local1) //(Entity& entity)

		    if (boolean2 == False)
                goto INSN_184A63317
            endif

		    Unity.Entities.EntityManager entityManager4 = .EntityManager

		    System.Boolean boolean3 = .Exists(local1) //(Entity entity)

		    if (boolean3 == False)
                goto INSN_184A63317
            endif

		    Unity.Entities.EntityManager entityManager5 = .EntityManager

		    System.Boolean boolean4 = .HasComponent<Unity.Transforms.Translation>(local1) //(Entity entity)

		    if (boolean4 == False)
                goto INSN_184A63313
            endif

		    Unity.Entities.EntityManager entityManager6 = .EntityManager

		    Unity.Transforms.Translation componentData2 = .GetComponentData<Unity.Transforms.Translation>()
		      = componentData2.

		    Unity.Entities.EntityManager entityManager7 = .EntityManager

		    UnityEngine.Camera camera = ProjectM.CameraUtilities.FindActiveCamera()
		    ulong local96 = 0

		    System.Boolean boolean5 = UnityEngine.Object.op_Inequality(camera, local96) //(Object x, Object y)

		    if (boolean5 == False)
                goto INSN_184A63313
            endif

		    [instruction error - managed method being called is null]
		      = boolean5.

		    [instruction error - managed method being called is null]
		      = boolean5.

		    UnityEngine.Transform transform = camera.transform

		    UnityEngine.Vector3 forward = .forward
		    System.Single single = forward.z

		    UnityEngine.Transform transform2 = camera.transform

		    UnityEngine.Vector3 up = .up
		    System.Single single2 = up.z

		    if (local54 >= GetComponentData)
                goto INSN_184A6329B
            endif
		    local54 += local54

		    if (constant263 == IChannelSession)
                goto INSN_184A634A3
            endif
		    local54 += 1

		    INSN_184A6329B:
		      = local54.

		    INSN_184A63313:

		    INSN_184A63317:

		    if (constant266 == 0)
                goto INSN_184A634D9
            endif

		    if (constant264 != 2)
                goto INSN_184A634D9
            endif

		    if (constant264 == 0)
                goto INSN_184A634D9
            endif

		    if (constant264 == 0)
                goto INSN_184A634D9
            endif

		    Unity.Entities.EntityManager entityManager8 = .EntityManager

		    Unity.Entities.Entity entity3 = NetworkEvents.SendEvent<ProjectM.Network.VivoxClientStateEvent>()

		    INSN_184A634A3:
		     += constant264
		    local54 += entity3

		    INSN_184A634BE:
		    ulong local127 = 0

		    [instruction error - managed method being called is null]
		    ulong local128 = 0

		    [instruction error - managed method being called is null]

		    INSN_184A634D9:
		    . = 0

		    if (local128 == 0)
                goto INSN_184A636EA
            endif

		    System.Boolean initialized = local128.Initialized

		    if (initialized == False)
                goto INSN_184A636EA
            endif

		    if (SendEvent == 0)
                goto INSN_184A636EA
            endif

		    if (initialized != True)
                goto INSN_184A636EA
            endif

		    if (initialized == False)
                goto INSN_184A636EA
            endif
		      = initialized.
		    System.AsyncCallback asyncCallback = new System.AsyncCallback()

		    asyncCallback..ctor(entityManager4, {'<OnUpdate>b__43_6' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		    System.IntPtr invoke_impl = asyncCallback.invoke_impl
		    System.AsyncCallback asyncCallback2 = new System.AsyncCallback()

		    asyncCallback2..ctor(entityManager4, {'<OnUpdate>b__43_7' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		    System.Object m_target = asyncCallback2.m_target
		    System.IntPtr extra_arg = asyncCallback2.extra_arg
		    ProjectM.VivoxClientSystem/<>c__DisplayClass70_0 enumeratorInstance = new ProjectM.VivoxClientSystem/<>c__DisplayClass70_0()

		    enumeratorInstance..ctor()
		    enumeratorInstance.devices = m_target
		    System.Single local143 = extra_arg * 30

		    System.Int32 int32 = UnityEngine.Mathf.FloorToInt(local143) //(Single f)
		    enumeratorInstance.vivoxValue = int32
		    VivoxUnity.IAudioDevices devices = enumeratorInstance.devices
		    System.AsyncCallback asyncCallback3 = new System.AsyncCallback()

		    asyncCallback3..ctor(enumeratorInstance, {'<AdjustVolume>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    INSN_184A636EA:

		    if ( != 0)
                goto INSN_184A6372E
            endif

		    if (asyncCallback3 != 0)
                goto INSN_184A63778
            endif

		    INSN_184A6372E:

		    if (asyncCallback3 != 0)
                goto INSN_184A63778
            endif

		    INSN_184A63778:
		    return

		    if (asyncCallback3 == 0)
                goto INSN_184A63778
            endif

		    [instruction error - managed method being called is null]

		    .CompleteDependency()

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    .Execute()
		    local34 += 1



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxClientSystem
	static System.Void TryLoginToVivox(Unity.Entities.EntityManager entityManager)
		ulong local1 = 0

		Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.VivoxClientEvent>(entityManager, local1) //(EntityManager entityManager, T eventData)
		. = 1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxClientSystem
	System.Void OnCreate()

		this.InitializeClient()
		ulong local2 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		this._InputSystem = inputSystem
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.CameraUser>()
		local4[0] = componentType

		[instruction error - managed method being called is null]
		this._CameraUserQuery = constant13
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxClientSystem
	System.Boolean TryGetLocalPlayer(Unity.Entities.Entity& localPlayer, Unity.Entities.Entity& localUser)
		ulong local3 = 0

		System.Boolean boolean = base.HasSingleton<ProjectM.Network.LocalUser>()

		if (boolean != False)

		    Unity.Entities.Entity singletonEntity = .GetSingletonEntity()
		    localUser.Index = singletonEntity

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    ProjectM.Controller componentData = .GetComponentData<ProjectM.Controller>()
		    System.Int32 version = componentData.PreviouslyControlled.Version

		    System.Boolean boolean2 = .TryGetSyncedEntity(localPlayer) //(Entity& entity)

		    if (boolean2 == False)
                goto INSN_184A6479B
            endif

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    System.Boolean boolean3 = .Exists()
		    return boolean3
		endif
        
		ulong local18 = 0

		[instruction error - managed method being called is null]
		ulong local19 = 0
		localUser.Index = boolean

		[instruction error - managed method being called is null]
		localPlayer.Index = boolean

		INSN_184A6479B:
		ulong local20 = 0
		return local20



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxClientSystem
	System.Int32 GetDevices(System.Collections.Generic.List`1<System.Tuple`2<System.String,System.String>> options, System.Boolean Input)
		. = 18446744073709551614
		ulong local3 = 0

		if (options == 0)
		    System.Collections.Generic.List`1<System.Tuple`2<System.String,System.String>> list = new System.Collections.Generic.List`1<System.Tuple`2<System.String,System.String>>()

		    list..ctor()
		else

		    options.Clear()
		endif
        
		VivoxUnity.Client client = this.Client

		if (client == 0)
            goto INSN_184A6023E
        endif

		if (Input == False)
            goto INSN_184A5FF33
        endif
		VivoxUnity.Private.AudioInputDevices _inputDevices = client._inputDevices

		if (client == 0)
            goto INSN_184A5FEB4
        endif
		System.Tuple`2<System.String,System.String> tuple = new System.Tuple`2<System.String,System.String>()

		tuple..ctor()

		options.Add(tuple) //(T item)
		T2 m_Item2 = tuple.m_Item2

		if (tuple == client)
		endwhile
        
		goto INSN_184A60271
        
		System.Int32 _size = options._size

		INSN_184A5FEB4:
		local3 += 1
		ulong local18 = 0

		if (client == 0)
            goto INSN_184A5FF10
        endif

		INSN_184A5FF10:

		if (local3 != 0)
            goto INSN_184A60277
        endif

		if (local3 == 0)
            goto INSN_184A5FF33
        endif
		System.Int32 -1 = 4294967295

		if ( == 249)
            goto INSN_184A6023E
        endif

		INSN_184A5FF33:

		if (-1 == 0)
            goto INSN_184A60205
        endif

		if (local18 < -1)
		    local18 += local18
		    local18 += 1
		endif
        
		ulong local24 = 0

		if (local18 >= local24)
            goto INSN_184A6004C
        endif
		local18 += local18
		local18 += 1

		INSN_184A6004C:
		ulong local25 = 0
		  = local18.

		if (local18 >= local25)
            goto INSN_184A600AB
        endif
		local18 += local18
		local18 += 1

		INSN_184A600AB:
		  = local18.
		System.Tuple`2<System.String,System.String> tuple2 = new System.Tuple`2<System.String,System.String>()

		tuple2..ctor(local18, local18) //(T1 item1, T2 item2)

		.Add(tuple2) //(T item)

		if (local18 >= local28)
            goto INSN_184A6016B
        endif
		local18 += local18
		local18 += 1

		INSN_184A6016B:
		  = local18.

		if (local18 == -1)
		endwhile
        
		goto INSN_184A602A2
        
		 += IAudioDevices
		local18 += 312
		local18 += constant82
		 += IAudioDevices
		local18 += 312
		local18 += constant82
		 += IAudioDevices
		local18 += 312
		local18 += constant82
		 += IAudioDevices
		local18 += 360
		local18 += constant82

		INSN_184A60205:

		if (local22 == 0)
            goto INSN_184A60239
        endif

		INSN_184A60239:

		if (local3 != 0)
            goto INSN_184A602A8
        endif

		INSN_184A6023E:
		return local18
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_184A60271:
		throw new System.NullReferenceException()

		INSN_184A60277:

		INSN_184A602A8:



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxClientSystem
	System.Void SetDevice(System.String devicekey, System.Boolean Input)
		. = 18446744073709551614
		ulong local3 = 0
		VivoxUnity.Client client = this.Client

		if (client != 0)

		    if (Input != False)
		        VivoxUnity.Private.AudioInputDevices _inputDevices = client._inputDevices

		        if (client == 0)
                    goto INSN_184A63F97
                endif

		        System.Boolean boolean = client.Equals(devicekey) //(String value)

		        if (boolean != False)
		        endwhile
                
		        goto INSN_184A64250
                
		        VivoxUnity.Client client2 = this.Client
		        VivoxUnity.Private.AudioInputDevices _inputDevices2 = client2._inputDevices
		        System.AsyncCallback asyncCallback = new System.AsyncCallback()

		        asyncCallback..ctor(this, {'<SetDevice>b__48_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		        INSN_184A63F97:
		        local3 += 1

		        if (client == 0)
                    goto INSN_184A63FE7
                endif

		        INSN_184A63FE7:

		        if (local3 != 0)
                    goto INSN_184A64256
                endif

		        if (local3 == 0)
                    goto INSN_184A6400A
                endif
		        System.Int32 -1 = 4294967295

		        if ( == 215)
                    goto INSN_184A64221
                endif
		    endif
            
		    VivoxUnity.Client client3 = this.Client
		    VivoxUnity.Private.AudioOutputDevices _outputDevices = client3._outputDevices

		    if (client3 == 0)
                goto INSN_184A641EA
            endif

		    if (local3 < local26)
		        local3 += local3

		        if (local3 == local26)
                    goto INSN_184A641B6
                endif
		        local3 += 1
		    endif
            
		      = client3.

		    if (local3 >= local28)
                goto INSN_184A6411C
            endif
		    local3 += local3

		    if (local3 == local28)
                goto INSN_184A641D0
            endif
		    local3 += 1

		    INSN_184A6411C:
		      = local3.

		    System.Boolean boolean2 = local3.Equals()

		    if (boolean2 != False)
		    endwhile
            
		    goto INSN_184A64281
            
		    VivoxUnity.Client client4 = this.Client
		    VivoxUnity.Private.AudioOutputDevices _outputDevices2 = client4._outputDevices
		    System.AsyncCallback asyncCallback2 = new System.AsyncCallback()

		    asyncCallback2..ctor(this, {'<SetDevice>b__48_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    INSN_184A641B6:
		     += IAudioDevices
		    asyncCallback2 += constant61

		    INSN_184A641D0:
		     += IAudioDevices
		    asyncCallback2 += constant61

		    INSN_184A641EA:

		    if (client3 == 0)
                goto INSN_184A6421C
            endif

		    INSN_184A6421C:

		    if (local3 != 0)
                goto INSN_184A64287
            endif
		endif
        
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_184A64250:
		throw new System.NullReferenceException()

		INSN_184A64256:

		INSN_184A64287:



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxClientSystem
	System.Void InitializeClient()

		if (this.IsClientInitialized == False)
		    VivoxUnity.Client client = this.Client

		    System.Boolean initialized = client.Initialized

		    if (initialized == False)
		        VivoxUnity.Client client2 = this.Client

		        client2.Uninitialize()
		        VivoxUnity.Client client3 = this.Client
		        ulong local8 = 0

		        client3.Initialize(local8) //(VivoxConfig config)
		        this.IsClientInitialized = True

		        this.SubscribeToVivoxEvents()
		        ulong local10 = 0
		        . = 0

		        ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		        this._ClientSettings = clientSettings
		        ProjectM.ClientSettings _ClientSettings = this._ClientSettings
		        ProjectM.SoundSettings sound = _ClientSettings.Sound
		        this._SoundSettings = sound
		        . = 0
		        . = 0
		        ProjectM.VivoxClientSystem._Instance = this
		        ProjectM.SoundSettings _SoundSettings = this._SoundSettings

		        if (_SoundSettings.VOIPAutojoin != False)
		            . = 1
		        endif
                

		        if (this.LoggingEnabled == False)
                    goto INSN_184A604FD
                endif

		        UnityEngine.Debug.Log("Vivox Client System Initialized") //(Object message)
		    endif
            
		    return
		endif
        

		if (this.LoggingEnabled == False)
            goto INSN_184A60502
        endif

		UnityEngine.Debug.Log("Vivox Client System already initialized") //(Object message)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxClientSystem
	System.Void SubscribeToVivoxEvents()
		System.Action`1<VivoxUnity.IChannelSession> action = new System.Action`1<VivoxUnity.IChannelSession>()

		action..ctor(this, ProjectM.VivoxClientSystem.OnVoiceConnected) //(Object object, IntPtr method)

		ProjectM.VoiceChannelHandler.add_VoiceChannelConnected(action) //(Action`1 value)
		System.Action`1<VivoxUnity.IChannelSession> action2 = new System.Action`1<VivoxUnity.IChannelSession>()

		action2..ctor(this, ProjectM.VivoxClientSystem.OnVoiceConnecting) //(Object object, IntPtr method)

		ProjectM.VoiceChannelHandler.add_VoiceChannelConnected(action2) //(Action`1 value)
		System.Action`1<VivoxUnity.IChannelSession> action3 = new System.Action`1<VivoxUnity.IChannelSession>()

		action3..ctor(this, ProjectM.VivoxClientSystem.OnVoiceDisconnected) //(Object object, IntPtr method)
		System.Action`1<VivoxUnity.IChannelSession> voiceChannelDisconnected = ProjectM.VoiceChannelHandler.VoiceChannelDisconnected

		System.Delegate delegate = System.Delegate.Combine(voiceChannelDisconnected, action3) //(Delegate a, Delegate b)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_184A645C9
            endif
		endif
        
		 += 24

		if (VoiceChannelHandler == voiceChannelDisconnected)
		    System.Action`1<VivoxUnity.IChannelSession> action4 = new System.Action`1<VivoxUnity.IChannelSession>()

		    action4..ctor(this, ProjectM.VivoxClientSystem.OnVoiceDisconnecting) //(Object object, IntPtr method)
		    System.Action`1<VivoxUnity.IChannelSession> voiceChannelDisconnecting = ProjectM.VoiceChannelHandler.VoiceChannelDisconnecting

		    System.Delegate delegate2 = System.Delegate.Combine(voiceChannelDisconnecting, action4) //(Delegate a, Delegate b)

		    if (delegate2 == 0)
                goto INSN_184A644BF
            endif

		    if (delegate2 == 0)
                goto INSN_184A645DB
            endif

		    INSN_184A644BF:
		     += 16

		    if (VoiceChannelHandler != voiceChannelDisconnecting)
                goto INSN_184A64490
            endif
		    System.Action`1<VivoxUnity.IChannelSession> action5 = new System.Action`1<VivoxUnity.IChannelSession>()

		    action5..ctor(this, ProjectM.VivoxClientSystem.OnChannelConnected) //(Object object, IntPtr method)

		    ProjectM.ChannelHandler.add_ChannelConnected(action5) //(Action`1 value)
		    System.Action`1<VivoxUnity.IChannelSession> action6 = new System.Action`1<VivoxUnity.IChannelSession>()

		    action6..ctor(this, ProjectM.VivoxClientSystem.OnChannelDisconnected) //(Object object, IntPtr method)

		    ProjectM.ChannelHandler.add_ChannelDisconnected(action6) //(Action`1 value)
		    System.Action`1<VivoxUnity.IChannelSession> action7 = new System.Action`1<VivoxUnity.IChannelSession>()

		    action7..ctor(this, ProjectM.VivoxClientSystem.OnChannelConnecting) //(Object object, IntPtr method)

		    ProjectM.ChannelHandler.add_ChannelConnecting(action7) //(Action`1 value)
		    System.Action`1<VivoxUnity.IChannelSession> action8 = new System.Action`1<VivoxUnity.IChannelSession>()

		    action8..ctor(this, ProjectM.VivoxClientSystem.OnChannelDisconnecting) //(Object object, IntPtr method)

		    ProjectM.ChannelHandler.add_ChannelDisconnecting(action8) //(Action`1 value)
		    return

		    INSN_184A645C9:

		    INSN_184A645DB:



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxClientSystem
	System.Void LoginToVivox(System.String userName, System.String token, System.String issuer, System.String domain, System.Boolean joinMuted)
		. = 18446744073709551614
		VivoxUnity.Client client = this.Client
		VivoxUnity.AccountId accountId = new VivoxUnity.AccountId()
		ulong local8 = 0

		accountId..ctor()

		VivoxUnity.ILoginSession loginSession = client.GetLoginSession(accountId) //(AccountId accountId)
		this.LoginSession = loginSession
		VivoxUnity.ILoginSession loginSession2 = this.LoginSession
		System.ComponentModel.PropertyChangedEventHandler propertyChangedEventHandler = new System.ComponentModel.PropertyChangedEventHandler()

		propertyChangedEventHandler..ctor(this, {'OnLoginPropertyChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		VivoxUnity.ILoginSession loginSession3 = this.LoginSession
		System.Uri APIEndpoint = ProjectM.VivoxClientSystem.<APIEndpoint>k__BackingField
		System.AsyncCallback asyncCallback = new System.AsyncCallback()

		asyncCallback..ctor(this, {'<LoginToVivox>b__51_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		if (local8 < local19)
		    local8 += local8
		    local8 += 1
		endif
        
		System.Int64 local20 = 4
		  = asyncCallback.
		APIEndpoint += APIEndpoint
		asyncCallback += constant37
		  = asyncCallback.

		UnityEngine.Debug.Log(asyncCallback) //(Object message)

		UnityEngine.Debug.Log()
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxClientSystem
	System.Void LogoutOfVivox()
		VivoxUnity.ILoginSession loginSession = this.LoginSession

		if (loginSession != 0)

		    if ("Tried to logout when not logged in" == 1)
		        VivoxUnity.ILoginSession loginSession2 = this.LoginSession
		    endif
            

		    UnityEngine.Debug.Log("Tried to logout when not logged in") //(Object message)
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxClientSystem
	System.Void JoinChannel(System.String token, System.String channelSIP, System.Boolean switchTransmissionToThisChannel, System.Boolean joinMuted)
		. = 18446744073709551614
		VivoxUnity.ILoginSession loginSession = this.LoginSession
		VivoxUnity.ChannelId channelId = new VivoxUnity.ChannelId()

		channelId..ctor(channelSIP) //(String uri)
		ulong local8 = 0

		if (local8 < local9)
		    local8 += local8
		    local8 += 1
		endif
        
		  = channelId.
		this.ChannelSession = channelId
		ProjectM.VoiceChannelHandler voiceChannelHandler = this.VoiceChannelHandler
		VivoxUnity.IChannelSession channelSession = this.ChannelSession

		voiceChannelHandler.Subscribe(channelSession) //(IChannelSession channelSession)
		ProjectM.ChannelHandler channelHandler = this.ChannelHandler
		VivoxUnity.IChannelSession channelSession2 = this.ChannelSession

		channelHandler.Subscribe(channelSession2) //(IChannelSession channelSession)
		VivoxUnity.IChannelSession channelSession3 = this.ChannelSession
		System.AsyncCallback asyncCallback = new System.AsyncCallback()

		asyncCallback..ctor(this, {'<JoinChannel>b__53_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		if (local8 >= local20)
            goto INSN_184A606F6
        endif
		local8 += local8
		local8 += 1

		INSN_184A606F6:
		  = local8.
		System.Int64 local25 = 1
		local25 += local25
		local8 += 408
		local8 += constant11
		channelSession3 += channelSession3
		local8 += 408
		local8 += constant20
		  = local8.
		ulong local26 = 0

		UnityEngine.Debug.Log(local8) //(Object message)

		local8.Unsubscribe(local26) //(IChannelSession channelSession)

		local8.Unsubscribe(local26) //(IChannelSession channelSession)
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxClientSystem
	System.Void LeaveChannel()
		VivoxUnity.IChannelSession channelSession = this.ChannelSession

		if (channelSession != 0)

		    if (ILoginSession != 0)
		        VivoxUnity.IChannelSession channelSession2 = this.ChannelSession
		        VivoxUnity.ILoginSession loginSession = this.LoginSession
		        ulong local6 = 0

		        if (local6 < local7)
		            local6 += local6
		            local6 += 1
		        endif
                
		    endif
            
		    return
		    il2cppMethodInfo += il2cppMethodInfo
		     += 424
		     += 
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxClientSystem
	System.Void Subscribe(VivoxUnity.ILoginSession loginSession)
		System.ComponentModel.PropertyChangedEventHandler propertyChangedEventHandler = new System.ComponentModel.PropertyChangedEventHandler()

		propertyChangedEventHandler..ctor(this, {'OnLoginPropertyChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxClientSystem
	System.Void Unsubscribe(VivoxUnity.ILoginSession loginSession)
		System.ComponentModel.PropertyChangedEventHandler propertyChangedEventHandler = new System.ComponentModel.PropertyChangedEventHandler()

		propertyChangedEventHandler..ctor(this, {'OnLoginPropertyChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxClientSystem
	System.Void OnLoggingIn(VivoxUnity.ILoginSession loginSession)

		if (loginSession != 0)

		    System.String string = System.String.Format("{0} Logging In", "{0} Logging In") //(String format, Object arg0)

		    UnityEngine.Debug.Log(string) //(Object message)
		    System.Action`1<VivoxUnity.ILoginSession> loggingIn = ProjectM.VivoxClientSystem.LoggingIn

		    if (loggingIn != 0)

		        loggingIn.Invoke(loginSession) //(T obj)
		        return
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxClientSystem
	System.Void OnLoggedIn(VivoxUnity.ILoginSession loginSession)

		if (loginSession != 0)
		    . = 2
		    this.ShouldSendChannelEvent = True

		    System.String string = System.String.Format()

		    UnityEngine.Debug.Log(string) //(Object message)
		    System.Action`1<VivoxUnity.ILoginSession> loggedIn = ProjectM.VivoxClientSystem.LoggedIn

		    if (loggedIn != 0)

		        loggedIn.Invoke(loginSession) //(T obj)
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxClientSystem
	System.Void OnLoggingOut(VivoxUnity.ILoginSession loginSession)

		if (loginSession != 0)

		    System.String string = System.String.Format("{0} Loggin Out", "{0} Loggin Out") //(String format, Object arg0)

		    UnityEngine.Debug.Log(string) //(Object message)
		    System.Action`1<VivoxUnity.ILoginSession> loggingOut = ProjectM.VivoxClientSystem.LoggingOut

		    if (loggingOut != 0)

		        loggingOut.Invoke(loginSession) //(T obj)
		        return
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxClientSystem
	System.Void OnLoggedOut(VivoxUnity.ILoginSession loginSession)

		if (loginSession != 0)
		    . = 0

		    System.String string = System.String.Format()

		    UnityEngine.Debug.Log(string) //(Object message)
		    System.Action`1<VivoxUnity.ILoginSession> loggedOut = ProjectM.VivoxClientSystem.LoggedOut

		    if (loggedOut != 0)

		        loggedOut.Invoke(loginSession) //(T obj)
		    endif
            

		    this.Unsubscribe(loginSession) //(ILoginSession loginSession)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxClientSystem
	System.Void OnVoiceConnecting(VivoxUnity.IChannelSession channelSession)

		System.String string = System.String.Concat()

		UnityEngine.Debug.Log(string) //(Object message)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxClientSystem
	System.Void OnVoiceConnected(VivoxUnity.IChannelSession channelSession)
		. = 4
		System.Boolean shouldDisconnect = ProjectM.VivoxClientSystem.ShouldDisconnect

		System.String string = System.String.Concat()

		UnityEngine.Debug.Log(string) //(Object message)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxClientSystem
	System.Void OnVoiceDisconnecting(VivoxUnity.IChannelSession channelSession)

		System.String string = System.String.Concat()

		UnityEngine.Debug.Log(string) //(Object message)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxClientSystem
	System.Void OnVoiceDisconnected(VivoxUnity.IChannelSession channelSession)

		System.String string = System.String.Concat()

		UnityEngine.Debug.Log(string) //(Object message)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxClientSystem
	System.Void OnChannelConnecting(VivoxUnity.IChannelSession channelSession)

		System.String string = System.String.Concat()

		UnityEngine.Debug.Log(string) //(Object message)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxClientSystem
	System.Void OnChannelConnected(VivoxUnity.IChannelSession channelSession)
		this.SinceLastPosUpdate = 0

		System.String string = System.String.Concat()

		UnityEngine.Debug.Log(string) //(Object message)
		  = string.

		System.String string2 = System.String.Format("Channel Type == {0}", string) //(String format, Object arg0)

		UnityEngine.Debug.Log(string2) //(Object message)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxClientSystem
	System.Void OnChannelDisconnecting(VivoxUnity.IChannelSession channelSession)

		System.String string = System.String.Concat()

		UnityEngine.Debug.Log(string) //(Object message)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxClientSystem
	System.Void OnChannelDisconnected(VivoxUnity.IChannelSession channelSession)

		System.String string = System.String.Concat()

		UnityEngine.Debug.Log(string) //(Object message)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxClientSystem
	System.Void OnLoginPropertyChanged(System.Object sender, System.ComponentModel.PropertyChangedEventArgs propArgs)

		if (sender == 0)
		else

		    if ("State" == 0)
                goto INSN_184A62488
            endif
		endif
        

		System.String propertyName = propArgs.PropertyName

		[instruction error - managed method being called is null]

		if (propertyName == 0)
            goto INSN_184A620B1
        endif

		if (propertyName == 0)
            goto INSN_184A6237C
        endif

		if (propertyName == 0)
            goto INSN_184A6228E
        endif

		if (propertyName == 0)
            goto INSN_184A621A1
        endif

		if (propertyName == 1)
            goto INSN_184A620CC
        endif

		UnityEngine.Debug.Log("Logging Callback Error - Logging In/Out failed") //(Object message)

		INSN_184A620B1:
		return

		INSN_184A620CC:

		System.String string = System.String.Format("{0} Loggin Out", "{0} Loggin Out") //(String format, Object arg0)

		UnityEngine.Debug.Log(string) //(Object message)
		System.Action`1<VivoxUnity.ILoginSession> loggingOut = ProjectM.VivoxClientSystem.LoggingOut

		INSN_184A621A1:

		System.String string2 = System.String.Format("{0} Logging In", "{0} Logging In") //(String format, Object arg0)

		UnityEngine.Debug.Log(string2) //(Object message)
		System.Action`1<VivoxUnity.ILoginSession> loggingIn = ProjectM.VivoxClientSystem.LoggingIn

		while (loggingIn != 0)

		    loggingIn.Invoke()

		    INSN_184A6228E:
		    . = 2

		    System.String string3 = System.String.Format()

		    UnityEngine.Debug.Log(string3) //(Object message)
		    System.Action`1<VivoxUnity.ILoginSession> loggedIn = ProjectM.VivoxClientSystem.LoggedIn
		endwhile
        
		goto INSN_184A620B1
        
		. = 0

		System.String string4 = System.String.Format()

		UnityEngine.Debug.Log(string4) //(Object message)
		System.Action`1<VivoxUnity.ILoginSession> loggedOut = ProjectM.VivoxClientSystem.LoggedOut

		if (loggedOut == 0)
            goto INSN_184A62475
        endif

		loggedOut.Invoke()

		INSN_184A62475:

		.Unsubscribe()

		INSN_184A62488:



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxClientSystem
	System.Void AdjustVolume(VivoxUnity.IAudioDevices devices, System.Single value)
		ProjectM.VivoxClientSystem/<>c__DisplayClass70_0 enumeratorInstance = new ProjectM.VivoxClientSystem/<>c__DisplayClass70_0()

		enumeratorInstance..ctor()
		enumeratorInstance.devices = devices
		System.Single local6 = value * 30

		System.Int32 int32 = UnityEngine.Mathf.FloorToInt(local6) //(Single f)
		VivoxUnity.IAudioDevices devices = enumeratorInstance.devices
		enumeratorInstance.vivoxValue = int32
		System.AsyncCallback asyncCallback = new System.AsyncCallback()

		asyncCallback..ctor(enumeratorInstance, {'<AdjustVolume>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		this.CurrentVolume = value
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxClientSystem
	System.Void GetConsumedInputs(ProjectM.ControllerType controllerType, ProjectM.InputFlag& keyFlags, ProjectM.AnalogInput& analogFlags)



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxClientSystem
	System.Void HandleInput(ProjectM.InputState inputState)

		System.Boolean isInputDown = inputState.IsInputDown(0x100000000) //(InputFlag flag)

		if (isInputDown == False)

		    System.Boolean isInputPressed = inputState.IsInputPressed(0x100000000) //(InputFlag flag)

		    if (isInputPressed == False)
		        this.TalkPressed = isInputPressed
		        return
		    endif
            
		    this.TalkPressed = True
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxClientSystem
	System.Void OnStartRunning()
		ProjectM.InputSystem _InputSystem = this._InputSystem

		Unity.Entities.World world = base.World

		_InputSystem.AddInputContext(this, world, 400) //(IInputContext inputContext, World contextOwner, Int32 order)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxClientSystem
	System.Void OnStopRunning()
		ProjectM.InputSystem _InputSystem = this._InputSystem

		_InputSystem.RemoveInputContext(this) //(IInputContext inputContext)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxClientSystem
	System.Void OnDestroy()
		VivoxUnity.Client client = this.Client

		client.Uninitialize()
		. = 0
		. = 0
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxClientSystem
	System.Void .ctor()
		VivoxUnity.Client client = new VivoxUnity.Client()
		ulong local3 = 0

		client..ctor(local3) //(Uri serverUri)
		this.Client = client
		ProjectM.VoiceChannelHandler voiceChannelHandler = new ProjectM.VoiceChannelHandler()

		voiceChannelHandler..ctor()
		this.VoiceChannelHandler = voiceChannelHandler
		ProjectM.ChannelHandler channelHandler = new ProjectM.ChannelHandler()

		channelHandler..ctor()
		this.ChannelHandler = channelHandler
		this.CurrentVolume = 0.66
		this.LoggingEnabled = True

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxClientSystem
	static System.Void .cctor()



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxClientSystem
	System.Void <OnUpdate>b__43_0(Unity.Entities.Entity entity, ProjectM.Network.VivoxServerRejectEvent& loginEvent)
		. = 1

		Unity.Entities.EntityManager entityManager = base.EntityManager
		ulong local6 = 0

		ProjectM.Shared.DestroyUtility.Destroy(entityManager, entity, local6) //(EntityManager entityManager, Entity entity, DestroyDebugReason debugReason)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxClientSystem
	System.Void <OnUpdate>b__43_1(Unity.Entities.Entity entity, ProjectM.Network.VivoxServerLoginEvent& loginEvent)

		Unity.Entities.EntityManager entityManager = base.EntityManager
		ulong local6 = 0

		ProjectM.Shared.DestroyUtility.Destroy(entityManager, entity, local6) //(EntityManager entityManager, Entity entity, DestroyDebugReason debugReason)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxClientSystem
	System.Void <OnUpdate>b__43_2(Unity.Entities.Entity entity, ProjectM.Network.VivoxServerChannelEvent& loginEvent)

		Unity.Entities.EntityManager entityManager = base.EntityManager
		ulong local6 = 0

		ProjectM.Shared.DestroyUtility.Destroy(entityManager, entity, local6) //(EntityManager entityManager, Entity entity, DestroyDebugReason debugReason)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxClientSystem
	System.Void <OnUpdate>b__43_3(Unity.Entities.Entity entity, ProjectM.Network.VivoxServerLoginEvent& loginEvent)
		Unity.Collections.FixedString128 issuer = loginEvent.Issuer
		  = loginEvent.
		System.Byte byte0014 = loginEvent.Issuer.bytes.offset0016.byte0014
		System.Byte byte00142 = loginEvent.Issuer.bytes.offset0032.byte0014
		System.Byte byte00143 = loginEvent.Issuer.bytes.offset0096.byte0014

		System.String string = .ToString()
		this.Issuer = string
		Unity.Collections.FixedString128 domain = loginEvent.Domain
		  = loginEvent.
		System.Byte byte00144 = loginEvent.Domain.bytes.offset0016.byte0014
		System.Byte byte00145 = loginEvent.Domain.bytes.offset0032.byte0014
		System.Byte byte00146 = loginEvent.Domain.bytes.offset0096.byte0014

		System.String string2 = .ToString()
		this.VivoxDomain = string2
		Unity.Collections.FixedString128 aPIEndpoint = loginEvent.APIEndpoint
		  = loginEvent.
		System.Byte byte00147 = loginEvent.APIEndpoint.bytes.offset0016.byte0014
		System.Byte byte00148 = loginEvent.APIEndpoint.bytes.offset0032.byte0014
		System.Byte byte00149 = loginEvent.APIEndpoint.bytes.offset0096.byte0014

		System.String string3 = .ToString()
		System.Uri uri = new System.Uri()

		uri..ctor(string3) //(String uriString)
		 += 8
		ProjectM.VivoxClientSystem._Instance = uri
		  = loginEvent.
		. = constant38
		  = loginEvent.
		. = byte00149
		  = loginEvent.
		. = constant38
		  = loginEvent.
		. = byte00149
		  = loginEvent.
		. = constant38
		  = loginEvent.
		. = byte00149
		  = loginEvent.
		. = constant38
		. = byte00149

		System.String string4 = .ToString()
		  = loginEvent.

		System.String string5 = .ToString()
		this.Username = string5
		System.String vivoxDomain = this.VivoxDomain
		ulong local45 = 0
		System.String issuer2 = this.Issuer
		System.String username = this.Username

		this.LoginToVivox(username, string4, issuer2, vivoxDomain, local45) //(String userName, String token, String issuer, String domain, Boolean joinMuted)
		this.TimeSinceRequest = local45

		Unity.Entities.EntityManager entityManager = base.EntityManager
		ulong local51 = 0

		ProjectM.Shared.DestroyUtility.Destroy(entityManager, entity, local51) //(EntityManager entityManager, Entity entity, DestroyDebugReason debugReason)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxClientSystem
	System.Void <OnUpdate>b__43_4(Unity.Entities.Entity entity, ProjectM.Network.VivoxServerChannelEvent& channelEvent)
		  = channelEvent.
		  = channelEvent.
		  = channelEvent.
		  = channelEvent.
		  = channelEvent.
		  = channelEvent.
		  = channelEvent.

		System.String string = .ToString()
		Unity.Collections.FixedString128 channel = channelEvent.Channel
		  = channelEvent.
		System.Byte byte0014 = channelEvent.Channel.bytes.offset0016.byte0014
		System.Byte byte00142 = channelEvent.Channel.bytes.offset0032.byte0014
		System.Byte byte00143 = channelEvent.Channel.bytes.offset0048.byte0014
		System.Byte byte00144 = channelEvent.Channel.bytes.offset0064.byte0014
		System.Byte byte00145 = channelEvent.Channel.bytes.offset0080.byte0014
		System.Byte byte00146 = channelEvent.Channel.bytes.offset0096.byte0014

		System.String string2 = .ToString()
		this.ServerChannel = string2
		System.String serverChannel = this.ServerChannel
		System.Int64 local19 = 1

		this.JoinChannel(string, serverChannel, local19, local21) //(String token, String channelSIP, Boolean switchTransmissionToThisChannel, Boolean joinMuted)

		Unity.Entities.EntityManager entityManager = base.EntityManager
		ulong local25 = 0

		ProjectM.Shared.DestroyUtility.Destroy(entityManager, entity, local25) //(EntityManager entityManager, Entity entity, DestroyDebugReason debugReason)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxClientSystem
	System.Void <OnUpdate>b__43_5(Unity.Entities.Entity entity, ProjectM.CharacterVoiceActivity& characterVoice)
		ulong local3 = 0

		if (constant22 != local3)
		    System.Int64 local4 = 6
		    System.String[] local5 = new System.String[6]

		    if ("sip:." != 0)

		        if ("sip:." == 0)
                    goto INSN_184A657FC
                endif
		    endif
            
		    local5[0] = "sip:."
		    System.String issuer = this.Issuer

		    if (issuer == 0)
                goto INSN_184A65490
            endif

		    if ("sip:." == 0)
                goto INSN_184A6581C
            endif

		    INSN_184A65490:
		    local5[1] = issuer

		    if ("." == 0)
                goto INSN_184A654D4
            endif

		    if ("." == 0)
                goto INSN_184A6583C
            endif

		    INSN_184A654D4:
		    local5[2] = "."

		    System.String string = .ToString()

		    if (string == 0)
                goto INSN_184A65520
            endif

		    if (string == 0)
                goto INSN_184A6585C
            endif

		    INSN_184A65520:
		    local5[3] = string

		    if (".@" == 0)
                goto INSN_184A65564
            endif

		    if (".@" == 0)
                goto INSN_184A6587C
            endif

		    INSN_184A65564:
		    local5[4] = ".@"
		    System.String vivoxDomain = this.VivoxDomain

		    if (vivoxDomain == 0)
                goto INSN_184A6559E
            endif

		    if (".@" == 0)
                goto INSN_184A6589C
            endif

		    INSN_184A6559E:
		    local5[5] = vivoxDomain

		    System.String string2 = System.String.Concat(local5) //(String[] values)
		    VivoxUnity.IChannelSession channelSession = this.ChannelSession

		    if (string2 == 0)
                goto INSN_184A657C4
            endif
		    VivoxUnity.IChannelSession channelSession2 = this.ChannelSession

		    if (string2 != 0)
                goto INSN_184A657C4
            endif
		    VivoxUnity.IChannelSession channelSession3 = this.ChannelSession
		    System.Boolean isMuted = characterVoice.IsMuted

		    if (string2 == isMuted)
                goto INSN_184A657C4
            endif

		    System.String string3 = System.String.Format("Vivox - Changed mute settings Muted:{0}", string2) //(String format, Object arg0)

		    UnityEngine.Debug.Log(string3) //(Object message)
		    VivoxUnity.IChannelSession channelSession4 = this.ChannelSession

		    if (local3 >= local32)
                goto INSN_184A657A6
            endif
		    local3 += local3
		    local3 += 1

		    INSN_184A657A6:
		      = local3.

		    INSN_184A657C4:
		endif
        
		return
		 += VivoxClientSystem
		 += 360
		 += 
		throw new System.NullReferenceException()

		INSN_184A657FC:

		INSN_184A6581C:

		INSN_184A6583C:

		INSN_184A6585C:

		INSN_184A6587C:

		INSN_184A6589C:



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxClientSystem
	System.Void <OnUpdate>b__43_6(System.IAsyncResult ar)
		VivoxUnity.Client client = this.Client
		VivoxUnity.Private.AudioOutputDevices _outputDevices = client._outputDevices
		  = client.

		UnityEngine.Debug.Log(client) //(Object message)
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxClientSystem
	System.Void <OnUpdate>b__43_7(System.IAsyncResult ar)
		VivoxUnity.Client client = this.Client
		VivoxUnity.Private.AudioInputDevices _inputDevices = client._inputDevices
		  = client.

		UnityEngine.Debug.Log(client) //(Object message)
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxClientSystem
	System.Void <SetDevice>b__48_0(System.IAsyncResult ar)
		VivoxUnity.Client client = this.Client
		VivoxUnity.Private.AudioInputDevices _inputDevices = client._inputDevices
		  = client.

		UnityEngine.Debug.Log(client) //(Object message)
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxClientSystem
	System.Void <SetDevice>b__48_1(System.IAsyncResult ar)
		VivoxUnity.Client client = this.Client
		VivoxUnity.Private.AudioOutputDevices _outputDevices = client._outputDevices
		  = client.

		UnityEngine.Debug.Log(client) //(Object message)
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxClientSystem
	System.Void <LoginToVivox>b__51_0(System.IAsyncResult ar)
		VivoxUnity.ILoginSession loginSession = this.LoginSession
		ulong local4 = 0

		UnityEngine.Debug.Log()

		.Unsubscribe(local4) //(ILoginSession loginSession)
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxClientSystem
	System.Void <JoinChannel>b__53_0(System.IAsyncResult ar)
		VivoxUnity.IChannelSession channelSession = this.ChannelSession
		VivoxUnity.IChannelSession channelSession2 = this.ChannelSession
		System.AsyncCallback asyncCallback = new System.AsyncCallback()

		asyncCallback..ctor(this, {'<JoinChannel>b__53_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.Unsubscribe()

		.Unsubscribe()
		  = asyncCallback.

		UnityEngine.Debug.Log(asyncCallback) //(Object message)
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxClientSystem
	System.Void <JoinChannel>b__53_1(System.IAsyncResult asyncres)
		VivoxUnity.IChannelSession channelSession = this.ChannelSession

		.Unsubscribe()

		.Unsubscribe()

		UnityEngine.Debug.Log()
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxClientSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.VivoxServerRejectEvent>()
		local5[0] = componentType
		entityQueryDesc.All = local5

		[instruction error - managed method being called is null]
		ulong local8 = 0
		ulong local9 = 0
		ulong local10 = 0
		System.Int32 constant39 = 1
		this.<>OnUpdate_LambdaJob0_entityQuery = constant38

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant39' (constant value of type System.UInt16)}, local8, local10) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		Unity.Entities.EntityQueryDesc[] local12 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local12[0] = entityQueryDesc2
		Unity.Entities.ComponentType[] local15 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.VivoxServerLoginEvent>()
		local15[0] = componentType2
		entityQueryDesc2.All = local15

		[instruction error - managed method being called is null]
		ulong local18 = 0
		ulong local19 = 0
		System.Int32 constant59 = 1
		this.<>OnUpdate_LambdaJob1_entityQuery = constant58

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob1", {'constant59' (constant value of type System.UInt16)}, local18, local19) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob1_profilerMarker = intPtr2
		Unity.Entities.EntityQueryDesc[] local21 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc3 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc3..ctor()
		local21[0] = entityQueryDesc3
		Unity.Entities.ComponentType[] local24 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.VivoxServerChannelEvent>()
		local24[0] = componentType3
		entityQueryDesc3.All = local24

		[instruction error - managed method being called is null]
		ulong local27 = 0
		ulong local28 = 0
		System.Int32 constant79 = 1
		this.<>OnUpdate_LambdaJob2_entityQuery = constant78

		System.IntPtr intPtr3 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob2", {'constant79' (constant value of type System.UInt16)}, local27, local28) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob2_profilerMarker = intPtr3
		Unity.Entities.EntityQueryDesc[] local30 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc4 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc4..ctor()
		local30[0] = entityQueryDesc4
		Unity.Entities.ComponentType[] local33 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.VivoxServerLoginEvent>()
		local33[0] = componentType4
		entityQueryDesc4.All = local33

		[instruction error - managed method being called is null]
		ulong local36 = 0
		ulong local37 = 0
		System.Int32 constant99 = 1
		this.<>OnUpdate_LambdaJob3_entityQuery = constant98

		System.IntPtr intPtr4 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob3", {'constant99' (constant value of type System.UInt16)}, local36, local37) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob3_profilerMarker = intPtr4
		Unity.Entities.EntityQueryDesc[] local39 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc5 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc5..ctor()
		local39[0] = entityQueryDesc5
		Unity.Entities.ComponentType[] local42 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.VivoxServerChannelEvent>()
		local42[0] = componentType5
		entityQueryDesc5.All = local42

		[instruction error - managed method being called is null]
		ulong local45 = 0
		ulong local46 = 0
		System.Int32 constant119 = 1
		this.<>OnUpdate_LambdaJob4_entityQuery = constant118

		System.IntPtr intPtr5 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob4", {'constant119' (constant value of type System.UInt16)}, local45, local46) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob4_profilerMarker = intPtr5
		Unity.Entities.EntityQueryDesc[] local48 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc6 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc6..ctor()
		local48[0] = entityQueryDesc6
		Unity.Entities.ComponentType[] local51 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.CharacterVoiceActivity>()
		local51[0] = componentType6
		entityQueryDesc6.All = local51

		[instruction error - managed method being called is null]
		ulong local54 = 0
		ulong local55 = 0
		System.Int32 constant139 = 1
		this.<>OnUpdate_LambdaJob5_entityQuery = constant138

		System.IntPtr intPtr6 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob5", {'constant139' (constant value of type System.UInt16)}, local54, local55) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob5_profilerMarker = intPtr6
		Unity.Entities.ComponentType[] local57 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalUser>()
		local57[0] = componentType7

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_LocalUser_35 = constant149
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxClientSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.VivoxServerRejectEvent>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxClientSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob1_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.VivoxServerLoginEvent>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxClientSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob2_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.VivoxServerChannelEvent>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxClientSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob3_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.VivoxServerLoginEvent>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxClientSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob4_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.VivoxServerChannelEvent>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxClientSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob5_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.CharacterVoiceActivity>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()


