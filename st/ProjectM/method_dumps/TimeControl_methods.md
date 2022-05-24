Type: TimeControl


	Generated Pseudocode:

	Declaring Type: TimeControl
	System.Void Update()



	Generated Pseudocode:

	Declaring Type: TimeControl
	static System.Void IncreaseSpeed()
		ulong local0 = 0

		System.Single timeScale = UnityEngine.Time.timeScale
		ulong local2 = 0

		System.Single timeScale2 = UnityEngine.Time.timeScale
		ulong local5 = 0

		System.Single timeScale3 = UnityEngine.Time.timeScale
		timeScale = timeScale3
		timeScale2 = timeScale3
		ulong local7 = 0

		System.Single timeScale4 = UnityEngine.Time.timeScale
		timeScale2 = timeScale4
		timeScale4 = timeScale2

		TimeControl.SetTimeScale(timeScale4) //(Single newTimeScale)
		return



	Generated Pseudocode:

	Declaring Type: TimeControl
	static System.Void DecreaseSpeed()
		ulong local0 = 0

		System.Single timeScale = UnityEngine.Time.timeScale
		ulong local2 = 0

		System.Single timeScale2 = UnityEngine.Time.timeScale
		ulong local4 = 0

		System.Single timeScale3 = UnityEngine.Time.timeScale
		ulong local7 = 0
		timeScale3 = timeScale2

		System.Single single = UnityEngine.Mathf.Max(timeScale3, local7) //(Single a, Single b)

		TimeControl.SetTimeScale(single) //(Single newTimeScale)
		return



	Generated Pseudocode:

	Declaring Type: TimeControl
	static System.Void SetTimeScale(System.Single newTimeScale)
		. = 18446744073709551614
		ulong local1 = 0
		ulong local3 = 0

		Unity.Entities.World world = ProjectM.WorldUtility.FindWorld("Client_0", True) //(String name, Boolean includeInactive)

		if (world != 0)

		    Unity.Entities.EntityManager entityManager = world.EntityManager

		    SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()

		    System.Boolean boolean = .HasSingleton()

		    if (boolean == False)

		        Unity.Entities.EntityManager entityManager2 = world.EntityManager

		        SingletonAccessor`1<T> singletonAccessor2 = SingletonAccessor`1.Create()

		        Unity.Entities.EntityManager entityManager3 = world.EntityManager

		        SingletonAccessor`1<T> singletonAccessor3 = SingletonAccessor`1.Create()
		        ulong local19 = 0

		        System.Boolean boolean2 = .HasSingleton()

		        if (boolean2 != False)

		            Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		            Unity.Entities.EntityManager entityManager4 = world.EntityManager

		            System.Boolean boolean3 = EntityManagerExtensions.TryGetComponentData<ProjectM.Network.User>()
		        endif
                

		        ProjectM.SyncedServerDebugSettings smart = ProjectM.SyncedServerDebugSettings.GetSmart()

		        if (smart != 0)
                    goto INSN_184BC911A
                endif

		        if (smart == 0)
                    goto INSN_184BC9107
                endif

		        if (local19 != 0)
                    goto INSN_184BC9107
                endif

		        INSN_184BC9107:

		        INSN_184BC911A:

		        .Dispose()

		        if (constant54 != 0)
                    goto INSN_184BC9340
                endif

		        if (local34 == 0)
                    goto INSN_184BC9182
                endif
		        System.UInt32 local35 = local34 - 1

		        if (local35 != 318)
                    goto INSN_184BC917B
                endif

		        INSN_184BC917B:

		        if (local35 == 186)
                    goto INSN_184BC9179
                endif

		        INSN_184BC9182:

		        .Dispose()

		        if (constant62 != 0)
                    goto INSN_184BC934B
                endif

		        if (local34 == 0)
                    goto INSN_184BC91E0
                endif
		        System.UInt32 local36 = local34 - 1
		        local35 = local36

		        if (constant64 != 318)
                    goto INSN_184BC91D3
                endif

		        INSN_184BC91D3:
		    endif
            

		    TimeControl.SetTimeScale(world, newTimeScale) //(World world, Single timeScale)
		    ulong local38 = 0

		    Unity.Entities.EntityManager entityManager5 = world.EntityManager

		    Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.SetTimeScaleDebugEvent>(entityManager5, local38) //(EntityManager entityManager, T eventData)
		    local3 += 1

		    .Dispose()

		    if (constant71 != 0)
                goto INSN_184BC9356
            endif

		    if (local3 == 0)
                goto INSN_184BC9269
            endif
		    System.Int32 -1 = 4294967295

		    if ( == 318)
                goto INSN_184BC9322
            endif
		endif
        

		System.String string = System.String.Format("TimeScale set to: {0}", world) //(String format, Object arg0)

		UnityEngine.Debug.Log(string) //(Object message)
		ulong local45 = 0

		System.Single timeScale = UnityEngine.Time.timeScale
		timeScale = newTimeScale

		UnityEngine.Time.timeScale = timeScale
		System.Single local48 = newTimeScale * 0.02
		ulong local49 = 0

		System.Single fixedDeltaTime = UnityEngine.Time.fixedDeltaTime
		fixedDeltaTime = local48

		UnityEngine.Time.fixedDeltaTime = fixedDeltaTime

		Unity.Entities.World world2 = ProjectM.WorldUtility.FindWorld("Server", True) //(String name, Boolean includeInactive)

		if (world2 == 0)
            goto INSN_184BC9322
        endif

		TimeControl.SetTimeScale(world2, newTimeScale) //(World world, Single timeScale)

		INSN_184BC9322:
		return

		INSN_184BC9340:

		INSN_184BC934B:

		INSN_184BC9356:



	Generated Pseudocode:

	Declaring Type: TimeControl
	static System.Void SetTimeScale(Unity.Entities.World world, System.Single timeScale)
		ulong local3 = 0
		ulong local4 = 0

		Unity.Entities.EntityManager entityManager = world.EntityManager
		System.Int32 1 = 1
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[0]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'TimeScale' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local7[0] = componentType

		Unity.Entities.EntityQuery entityQuery = .CreateEntityQuery()
		ulong local15 = 0

		System.Boolean isEmptyIgnoreFilter = .IsEmptyIgnoreFilter

		if (isEmptyIgnoreFilter == False)

		    .SetSingleton<ProjectM.TimeScale>(local15) //(T value)
		else
		    System.String Name = world.<Name>k__BackingField

		    System.String string = System.String.Concat("Couldn't find the TimeScale singleton on world: ", Name, "!") //(String str0, String str1, String str2)

		    UnityEngine.Debug.LogError(string) //(Object message)
		endif
        

		.Dispose()

		if (constant33 != 0)
            goto INSN_184BC8E2A
        endif
		return
		throw new System.IndexOutOfRangeException()

		INSN_184BC8E2A:



	Generated Pseudocode:

	Declaring Type: TimeControl
	System.Void .ctor()

		base..ctor()
		return


