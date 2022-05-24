Type: SerializePersistenceSystemV2


	Generated Pseudocode:

	Declaring Type: ProjectM.SerializePersistenceSystemV2
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.ECBSyncPointManager existingSystem = world.GetExistingSystem<ProjectM.ECBSyncPointManager>()
		this._ECBSyncPointManager = existingSystem
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.NewPrefabsRegisteredEvent>()
		local4[0] = componentType

		[instruction error - managed method being called is null]
		this._NewPrefabsRegisteredQuery = constant17

		base.RequireSingletonForUpdate<ProjectM.GameDataInitializedSingleton>()

		base.RequireSingletonForUpdate<ProjectM.ServerRuntimeSettings>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SerializePersistenceSystemV2
	System.Void Initialize(ProjectM.ServerRuntimeSettings saveConfig)
		this._Initialized = True
		this._HeaderIsDirty = True

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._PersistenceDebuggingSingleton = constant24

		Unity.Entities.World world = base.World

		ProjectM.PrefabCollectionSystem existingSystem = world.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem
		System.Int32 4 = 4

		..ctor(4) //(Allocator allocator)
		this._ArchetypesWithChunkCount = constant24
		System.Int32 4 = 4

		..ctor(4) //(Allocator allocator)
		ulong local10 = 0
		this._ArchetypeChunks = constant24
		System.Int32 4 = 4
		System.Int32 1 = 1

		..ctor(4, 1) //(Allocator allocator, NativeArrayOptions options)
		ulong local11 = 0
		this._TotalChunksToSerialize = local10

		..ctor()
		ulong local14 = 0
		this._JobDatas = local11

		..ctor()
		System.Int64 local17 = 4
		this._SuccessfulWritersArray = local14
		Unity.Collections.NativeArray`1<System.Int64>[] local18 = new Unity.Collections.NativeArray`1<System.Int64>[4]
		this._DebugSerializedComponentSizes = local18
		System.Int64 local19 = 4
		Unity.Collections.NativeList`1<System.Int64>[] local20 = new Unity.Collections.NativeList`1<System.Int64>[4]
		this._DebugSerializedBitsPerArchetype = local20
		System.Int64 local21 = 4
		ProjectM.DynamicNetBufferData[] local22 = new ProjectM.DynamicNetBufferData[4]
		this._NetBuffers = local22
		System.Int64 local23 = 4
		Unity.Collections.NativeList`1<System.Int32>[] local24 = new Unity.Collections.NativeList`1<System.Int32>[4]
		this._TypesWithErrors = local24
		System.Int64 local25 = 4
		Unity.Collections.NativeQueue`1<ProjectM.SerializePersistenceSystemV2/SharedComponentToSerialize>[] local26 = new Unity.Collections.NativeQueue`1<ProjectM.SerializePersistenceSystemV2/SharedComponentToSerialize>[4]
		this._SharedComponentsToSerialize = local26
		ulong local27 = 0
		Unity.Collections.NativeArray`1<System.Int64>[] _DebugSerializedComponentSizes = this._DebugSerializedComponentSizes
		ulong local30 = 0

		..ctor()
		ulong local33 = 0
		System.Int32 2 = 2
		 += 2
		System.Int64 local34 = 0x800
		System.Int32 4 = 4
		_DebugSerializedComponentSizes.m_Buffer = local30
		Unity.Collections.NativeList`1<System.Int64>[] _DebugSerializedBitsPerArchetype = this._DebugSerializedBitsPerArchetype

		..ctor(local34, 4) //(Int32 initialCapacity, Allocator allocator)
		_DebugSerializedBitsPerArchetype.m_ListData = local33
		ProjectM.DynamicNetBufferData[] _NetBuffers = this._NetBuffers
		System.Int32 4 = 4

		ProjectM.DynamicNetBufferData dynamicNetBufferData = ProjectM.DynamicNetBufferData.Allocate()
		System.Int32 1 = 1
		ulong local41 = 0
		Unity.Collections.NativeList`1<System.Int32>[] _TypesWithErrors = this._TypesWithErrors
		System.Int32 10 = 10
		System.Int32 4 = 4

		..ctor(10, 4) //(Int32 initialCapacity, Allocator allocator)
		ulong local43 = 0
		_TypesWithErrors.m_ListData = local41
		Unity.Collections.NativeQueue`1<ProjectM.SerializePersistenceSystemV2/SharedComponentToSerialize>[] _SharedComponentsToSerialize = this._SharedComponentsToSerialize
		System.Int32 4 = 4

		..ctor(4) //(Allocator allocator)
		System.Int32 0 = 0
		local27 += 1
		_SharedComponentsToSerialize[0] = local43
		System.Int32 4 = 4

		ProjectM.DynamicNetBufferData dynamicNetBufferData2 = ProjectM.DynamicNetBufferData.Allocate()
		System.Int32 4 = 4
		this._WorldNetBuffer = constant81
		Unity.Collections.NativeReference`1<System.Int32> lengthBits = dynamicNetBufferData2.LengthBits
		this._WorldNetBuffer.LengthBits = lengthBits

		ProjectM.DynamicNetBufferData dynamicNetBufferData3 = ProjectM.DynamicNetBufferData.Allocate()
		this._SystemDataNetBuffer = constant83
		Unity.Collections.NativeReference`1<System.Int32> lengthBits2 = dynamicNetBufferData3.LengthBits
		this._SystemDataNetBuffer.LengthBits = lengthBits2
		System.Int32 4 = 4

		Unity.Collections.NativeBitArray typesToLogErrorFor = ProjectM.Shared.PersistenceV2Utility.GetTypesToLogErrorFor(local43) //(Allocator allocator)
		System.Int32 4 = 4
		this._TypesToLogErrorFor = constant92

		Unity.Collections.NativeBitArray componentsToRemoveFromArchetype = ProjectM.Shared.PersistenceV2Utility.GetComponentsToRemoveFromArchetype(local43) //(Allocator allocator)
		ulong local57 = 0
		this._RemoveFromArchetype = constant94

		this.SetupQueries()
		  = saveConfig.
		componentsToRemoveFromArchetype. = constant95
		componentsToRemoveFromArchetype. = lengthBits2
		componentsToRemoveFromArchetype. = constant95
		componentsToRemoveFromArchetype. = lengthBits2
		componentsToRemoveFromArchetype. = constant95
		componentsToRemoveFromArchetype. = lengthBits2
		componentsToRemoveFromArchetype. = constant95
		componentsToRemoveFromArchetype. = lengthBits2
		componentsToRemoveFromArchetype.m_BitArray = constant95
		componentsToRemoveFromArchetype. = lengthBits2

		this.SerializeHeader(local57) //(ServerRuntimeSettings saveConfig)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SerializePersistenceSystemV2
	System.Void SetupQueries()
		System.Int32 4 = 4

		Unity.Collections.NativeBitArray excludedComponentTypes = ProjectM.Shared.PersistenceV2Utility.GetExcludedComponentTypes()
		System.Int32 4 = 4
		this._ExcludeComponentTypes = constant29

		Unity.Collections.NativeBitArray componentTypesThatExcludeArchetypes = ProjectM.Shared.PersistenceV2Utility.GetComponentTypesThatExcludeArchetypes()
		this._ComponentsThatExcludeArchetypes = constant31
		System.Collections.Generic.List`1<Unity.Entities.ComponentType> list = new System.Collections.Generic.List`1<Unity.Entities.ComponentType>()

		list..ctor()
		ulong local7 = 0

		[instruction error - managed method being called is null]

		if (list > 0)

		    [instruction error - managed method being called is null]

		    if (list != 0)

		        Unity.Entities.TypeManager/TypeInfo typeInfo = Unity.Entities.TypeManager.GetTypeInfo(local7) //(Int32 typeIndex)

		        Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.FromTypeIndex()

		        list.Add(componentType) //(T item)
		    endif
            
		    local7 += 1

		    [instruction error - managed method being called is null]
		endif
        
		System.Int32 _size = list._size
		System.Func`2<Unity.Entities.ComponentType,System.String> <>9__32_0 = ProjectM.SerializePersistenceSystemV2/<>c.<>9__32_0

		if (<>9__32_0 != 0)
            goto INSN_181E53FC6
        endif
		ProjectM.SerializePersistenceSystemV2/<>c <>c = ProjectM.SerializePersistenceSystemV2/<>c.<>9
		System.Func`2<Unity.Entities.ComponentType,System.String> func = new System.Func`2<Unity.Entities.ComponentType,System.String>()

		func..ctor(<>c, {'<SetupQueries>b__32_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 8
		ProjectM.SerializePersistenceSystemV2/<>c.<>9 = func

		INSN_181E53FC6:

		System.Collections.Generic.IEnumerable`1<Unity.Entities.ComponentType> iEnumerable = System.Linq.Enumerable.Select<Unity.Entities.ComponentType, System.String>(list, func) //(IEnumerable`1 source, Func`2 selector)

		System.String string = System.String.Join("
        * ", iEnumerable) //(String separator, IEnumerable`1 values)

		System.String string2 = System.String.Format("Excluding all archetypes with {0} components from Persistence:
        {1}", _size, string) //(String format, Object arg0, Object arg1)

		UnityEngine.Debug.Log(string2) //(Object message)
		System.Int64 local24 = 1
		Unity.Entities.EntityQueryDesc[] local25 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()

		Unity.Entities.ComponentType[] componentTypeArray = list.ToArray()
		entityQueryDesc.None = componentTypeArray
		entityQueryDesc.Options = 26

		if (componentTypeArray == 0)
            goto INSN_181E54196
        endif
		local25[0] = entityQueryDesc

		[instruction error - managed method being called is null]
		System.Int64 local30 = 1
		this._PersistenceQuery = constant90
		Unity.Entities.EntityQueryDesc[] local31 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()

		Unity.Entities.ComponentType[] componentTypeArray2 = list.ToArray()
		entityQueryDesc2.Any = componentTypeArray2
		entityQueryDesc2.Options = 26

		if (componentTypeArray2 == 0)
            goto INSN_181E541B6
        endif
		local31[0] = entityQueryDesc2

		[instruction error - managed method being called is null]
		this._ExcludePersistenceQuery = constant102
		return
		throw new System.NullReferenceException()

		INSN_181E54196:

		INSN_181E541B6:



	Generated Pseudocode:

	Declaring Type: ProjectM.SerializePersistenceSystemV2
	System.Void OnDestroy()
		. = 18446744073709551614

		if (this._Initialized != False)

		    .Complete()
		    System.String _TempHeaderPath = this._TempHeaderPath

		    System.Boolean boolean = System.IO.File.Exists(_TempHeaderPath) //(String path)

		    if (boolean != False)
		        System.String _TempHeaderPath2 = this._TempHeaderPath

		        System.IO.File.Delete(_TempHeaderPath2) //(String path)

		        if (constant19 != 0)
		        else
		        endif
                

		        System.String string = System.String.Concat()

		        UnityEngine.Debug.LogError(string) //(Object message)
		    else
		        ulong local12 = 0
		    endif
            

		    .Dispose()
		    throw new System.MissingMethodException()
		    throw new System.MissingMethodException()

		    .Dispose()

		    .Dispose()

		    .Dispose()
		    Unity.Collections.NativeArray`1<System.Int64>[] _DebugSerializedComponentSizes = this._DebugSerializedComponentSizes
		    System.Int32 2 = 2
		     += 2
		    throw new System.MissingMethodException()
		    Unity.Collections.NativeList`1<System.Int64>[] _DebugSerializedBitsPerArchetype = this._DebugSerializedBitsPerArchetype

		    .Dispose()
		    ProjectM.DynamicNetBufferData[] _NetBuffers = this._NetBuffers
		    System.Int32 1 = 1
		     += _NetBuffers

		    .Dispose()
		    Unity.Collections.NativeList`1<System.Int32>[] _TypesWithErrors = this._TypesWithErrors

		    .Dispose()
		    Unity.Collections.NativeQueue`1<ProjectM.SerializePersistenceSystemV2/SharedComponentToSerialize>[] _SharedComponentsToSerialize = this._SharedComponentsToSerialize
		    System.Int32 0 = 0

		    _SharedComponentsToSerialize.Dispose()
		    local12 += 1

		    .Dispose()

		    .Dispose()

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SerializePersistenceSystemV2
	System.Void OnUpdate()

		System.Boolean isEmpty = .IsEmpty

		if (isEmpty == False)
		    this._HeaderIsDirty = True
		endif
        

		ProjectM.ServerRuntimeSettings singleton = .GetSingleton<ProjectM.ServerRuntimeSettings>()
		  = singleton.

		if (isEmpty != False)
            goto INSN_181E4D830
        endif
		ProjectM.ECBSyncPointManager _ECBSyncPointManager = this._ECBSyncPointManager

		_ECBSyncPointManager.TriggerHardSyncPoint(this) //(ComponentSystemBase cause)

		System.Boolean boolean = base.HasSingleton<ProjectM.SavePersistentDataEvent>()

		if (this._Initialized != False)
            goto INSN_181E4D94E
        endif

		if (this._Initialized != False)
            goto INSN_181E4D8E0
        endif

		this.Initialize()

		INSN_181E4D94E:

		if (boolean == False)
            goto INSN_181E4DBBF
        endif
		System.String _TempHeaderPath = this._TempHeaderPath

		System.Boolean boolean2 = System.IO.File.Exists(_TempHeaderPath) //(String path)

		if (boolean2 != False)
            goto INSN_181E4D97A
        endif
		this._HeaderIsDirty = True

		INSN_181E4D97A:

		if (this._HeaderIsDirty == False)
            goto INSN_181E4DA11
        endif

		if (this._HeaderIsDirty != False)
            goto INSN_181E4D9A0
        endif

		this.SerializeHeader()

		INSN_181E4DA11:

		ProjectM.SavePersistentDataEvent singleton2 = .GetSingleton<ProjectM.SavePersistentDataEvent>()
		  = singleton2.

		if (this._HeaderIsDirty != False)
            goto INSN_181E4DA40
        endif

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		.DestroyEntity(singletonEntity) //(Entity entity)

		if (this._HeaderIsDirty != False)
            goto INSN_181E4DAE2
        endif

		if (this._HeaderIsDirty != False)
            goto INSN_181E4DB50
        endif

		this.TriggerSave()

		INSN_181E4DBBF:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SerializePersistenceSystemV2
	System.Void TriggerSave(ProjectM.SavePersistentDataEvent saveEvent, ProjectM.ServerRuntimeSettings saveConfig)
		ulong local3 = 0

		System.Boolean boolean = saveConfig.ShouldSave()

		if (boolean == False)

		    UnityEngine.Debug.LogWarning("PersistenceV2 - Saving game even though the server startup didn't fully succeed!") //(Object message)
		endif
        

		if (this._HeaderSuccess == False)
            goto INSN_181E548D5
        endif
		ulong local8 = 0

		System.DateTime now = System.DateTime.Now

		System.String string = .ToString()

		System.Boolean boolean2 = System.IO.Directory.Exists(string) //(String path)

		if (boolean2 != False)
            goto INSN_181E5436A
        endif

		System.IO.DirectoryInfo directoryInfo = System.IO.Directory.CreateDirectory(string) //(String path)

		INSN_181E5436A:

		System.String string2 = .ToString()

		System.String combinedFullSavePath = ProjectM.ServerRuntimeSettings.GetCombinedFullSavePath(string, string2) //(String saveDirectoryPath, String saveName)

		.Complete()
		ulong local21 = 0
		this._WriteToDiskDependency = local21
		this._WriteToDiskDependency.version = local21

		Unity.Entities.EntityManager entityManager = base.EntityManager

		this.CompleteAllJobs()
		Unity.Entities.EntityQuery _PersistenceQuery = this._PersistenceQuery

		this.PrepareArchetypeJobData(_PersistenceQuery) //(EntityQuery query)

		this.SerializeSystemData()
		Unity.Collections.NativeBitArray _ExcludeComponentTypes = this._ExcludeComponentTypes

		this.ScheduleSerializationJobs(combinedFullSavePath, _ExcludeComponentTypes) //(String saveDirectoryPath, NativeBitArray excludeComponentTypes)

		System.Boolean boolean3 = .HasSingleton()

		if (boolean3 == False)
            goto INSN_181E548B0
        endif

		Unity.Jobs.JobHandle dependency = .Dependency

		.Complete()
		ulong local35 = 0

		System.DateTime now2 = System.DateTime.Now

		System.TimeSpan timeSpan = System.DateTime.op_Subtraction(now2, now) //(DateTime d1, DateTime d2)

		.Complete()
		ulong local40 = 0

		System.DateTime now3 = System.DateTime.Now

		System.TimeSpan timeSpan2 = System.DateTime.op_Subtraction(now3, now) //(DateTime d1, DateTime d2)
		System.Int64 local44 = 5
		System.String[] local45 = new System.String[5]

		if ("PersistenceV2 - Debugging Enabled! Saved game. Main thread blocking serialization took " == 0)
            goto INSN_181E544E8
        endif

		if ("PersistenceV2 - Debugging Enabled! Saved game. Main thread blocking serialization took " == 0)
            goto INSN_181E5490E
        endif

		INSN_181E544E8:
		local45[0] = "PersistenceV2 - Debugging Enabled! Saved game. Main thread blocking serialization took "

		System.Double totalMilliseconds = .TotalMilliseconds

		System.String string3 = .ToString("N2") //(String format)

		if (string3 == 0)
            goto INSN_181E54547
        endif

		if (string3 == 0)
            goto INSN_181E5492E
        endif

		INSN_181E54547:
		local45[1] = string3

		if (". Write To Disk took " == 0)
            goto INSN_181E5458B
        endif

		if (". Write To Disk took " == 0)
            goto INSN_181E5494E
        endif

		INSN_181E5458B:
		local45[2] = ". Write To Disk took "

		System.Double totalMilliseconds2 = .TotalMilliseconds

		System.String string4 = .ToString("N2") //(String format)

		if (string4 == 0)
            goto INSN_181E545EA
        endif

		if (string4 == 0)
            goto INSN_181E5496E
        endif

		INSN_181E545EA:
		local45[3] = string4

		if (". Running a Load test in a separate world on the saved file." == 0)
            goto INSN_181E5462E
        endif

		if (". Running a Load test in a separate world on the saved file." == 0)
            goto INSN_181E5498E
        endif

		INSN_181E5462E:
		local45[4] = ". Running a Load test in a separate world on the saved file."

		System.String string5 = System.String.Concat(local45) //(String[] values)

		UnityEngine.Debug.Log(string5) //(Object message)
		Unity.Collections.NativeBitArray _ExcludeComponentTypes2 = this._ExcludeComponentTypes

		this.PrintSerializationDebugData(combinedFullSavePath, _ExcludeComponentTypes2) //(String saveDirectoryPath, NativeBitArray excludeComponentTypes)

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		Unity.Entities.Entity entity = this.CreateEntity()

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		..ctor(string) //(String source)
		System.Int64 local68 = 4
		entityManager3. = _ExcludeComponentTypes2
		entityManager3. = 
		entityManager3. = _ExcludeComponentTypes2
		entityManager3. = 
		entityManager3. = _ExcludeComponentTypes2
		entityManager3. = 
		entityManager3. = _ExcludeComponentTypes2
		entityManager3. = 
		  = saveEvent.
		local68. = constant94
		local68. = 
		local68. = constant94
		local68. = 
		local68. = constant94
		local68. = 
		local68. = constant94
		local68. = 
		local68. = constant94
		local68. = 
		local68. = constant94
		local68. = 
		local68. = constant94
		local68. = 
		local68. = constant94
		local68. = 

		System.Boolean boolean4 = .AddComponentData<ProjectM.TestPersistenceV2Save>()

		INSN_181E548B0:
		return

		INSN_181E548D5:

		UnityEngine.Debug.LogError("Can't save due to us failing to setup header") //(Object message)
		return

		INSN_181E5490E:

		INSN_181E5492E:

		INSN_181E5494E:

		INSN_181E5496E:

		INSN_181E5498E:



	Generated Pseudocode:

	Declaring Type: ProjectM.SerializePersistenceSystemV2
	System.Void SerializeHeader(ProjectM.ServerRuntimeSettings saveConfig)
		ulong local3 = 0
		ulong local6 = 0
		ulong local7 = 0
		Unity.Collections.NativeBitArray _ExcludeComponentTypes = this._ExcludeComponentTypes
		Unity.Collections.NativeBitArray _RemoveFromArchetype = this._RemoveFromArchetype
		ProjectM.ApplicationType _ApplicationType = GameVersionUtils._ApplicationType
		ulong local11 = 0

		System.String tempFileName = System.IO.Path.GetTempFileName()
		this._TempHeaderPath = tempFileName
		System.Int32 3 = 3

		ProjectM.DynamicNetBufferData dynamicNetBufferData = ProjectM.DynamicNetBufferData.Allocate()
		Unity.Collections.NativeReference`1<System.Int32> lengthBits = dynamicNetBufferData.LengthBits
		  = saveConfig.
		System.Byte byte0010 = saveConfig.SaveDirectoryPath.bytes.offset0096.byte0010

		GameVersion gameVersion = GameVersionUtils.GetGameVersion()
		System.Int32 revision = gameVersion.Revision
		ulong local29 = 0

		ProjectM.PersistenceVersion orLoadPersistenceVersion = GameVersionUtils.GetOrLoadPersistenceVersion()
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = _PrefabCollectionSystem._PrefabGuidToEntityMap

		Unity.Entities.BufferFromEntity`1<Unity.Entities.LinkedEntityGroup> bufferFromEntity = .GetBufferFromEntity<Unity.Entities.LinkedEntityGroup>()
		  = bufferFromEntity.

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.SerializePersistenceSystemV2/ProjectM.<>c__DisplayClass_SerializeHeader.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>SerializeHeader_profilerMarker = this.<>SerializeHeader_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunIJob<ProjectM.SerializePersistenceSystemV2/ProjectM.<>c__DisplayClass_SerializeHeader>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant57 == 0)

		    .WriteToDisplayClass()

		    ..ctor()

		    Unity.Collections.FixedString512 fixedString512 = Unity.Collections.FixedString512.op_Implicit()
		      = fixedString512.

		    if (constant57 == 0)

		        if (constant57 != 0)
                    goto INSN_181E533A2
                endif

		        Unity.Jobs.IJobExtensions.Run<ProjectM.SerializePersistenceSystemV2/WriteToDiskJob>()

		        if (constant71 == 0)
                    goto INSN_181E53602
                endif
		        System.Int64 local60 = 5
		        System.String[] local61 = new System.String[5]

		        if ("PersistenceV2 - Successfully serialized Persistence Header at " == 0)
                    goto INSN_181E53484
                endif

		        if ("PersistenceV2 - Successfully serialized Persistence Header at " == 0)
                    goto INSN_181E53670
                endif

		        INSN_181E53484:
		        local61[0] = "PersistenceV2 - Successfully serialized Persistence Header at "

		        if (tempFileName == 0)
                    goto INSN_181E534BA
                endif

		        if ("PersistenceV2 - Successfully serialized Persistence Header at " == 0)
                    goto INSN_181E53690
                endif

		        INSN_181E534BA:
		        local61[1] = tempFileName

		        if (". Header was " == 0)
                    goto INSN_181E534FE
                endif

		        if (". Header was " == 0)
                    goto INSN_181E536B0
                endif

		        INSN_181E534FE:
		        local61[2] = ". Header was "

		        System.Int32 value = .Value

		        System.Int32 int32 = Stunlock.Network.NetUtility.BytesToHoldBits(value) //(Int32 numBits)

		        System.String string = .ToString()

		        if (string == 0)
                    goto INSN_181E53567
                endif

		        if (string == 0)
                    goto INSN_181E536D0
                endif

		        INSN_181E53567:
		        local61[3] = string

		        if (" bytes large." == 0)
                    goto INSN_181E535AB
                endif

		        if (" bytes large." == 0)
                    goto INSN_181E536F0
                endif

		        INSN_181E535AB:
		        local61[4] = " bytes large."

		        System.String string2 = System.String.Concat(local61) //(String[] values)

		        UnityEngine.Debug.Log(string2) //(Object message)
		        . = 0

		        INSN_181E53602:

		        UnityEngine.Debug.LogError("Failed to write PersistenceV2 header") //(Object message)
		        throw new System.MissingMethodException()

		        .Dispose()
		        return
		        throw new System.NullReferenceException()
		    endif
            

		    INSN_181E53670:

		    INSN_181E53690:

		    INSN_181E536B0:

		    INSN_181E536D0:

		    INSN_181E536F0:



	Generated Pseudocode:

	Declaring Type: ProjectM.SerializePersistenceSystemV2
	System.Void PrepareArchetypeJobData(Unity.Entities.EntityQuery query)
		System.Int32 88 = 88
		ulong local4 = 0
		System.Int32 88 = 88
		Unity.Collections.NativeArray`1<ProjectM.SerializePersistenceSystemV2/SerializeJobData> _JobDatas = this._JobDatas

		SLSNativeArrayExtensions.Clear<ProjectM.SerializePersistenceSystemV2/SerializeJobData>(_JobDatas) //(NativeArray`1 source)

		.Clear()

		.Clear()
		ulong local7 = 0

		.Value = local7
		Unity.Collections.NativeArray`1<ProjectM.SerializePersistenceSystemV2/SerializeJobData> _JobDatas2 = this._JobDatas
		Unity.Collections.NativeList`1<ProjectM.SerializePersistenceSystemV2/ArchetypeWithChunkCount> _ArchetypesWithChunkCount = this._ArchetypesWithChunkCount
		Unity.Collections.NativeList`1<Unity.Entities.ArchetypeChunk> _ArchetypeChunks = this._ArchetypeChunks

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Collections.NativeReference`1<System.Int32> _TotalChunksToSerialize = this._TotalChunksToSerialize

		Unity.Entities.EntityManager entityManager2 = base.EntityManager
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.EntityArchetype> nativeArray = UnsafeChunkUtility.CreateArchetypeArray()

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		System.Int32 88 = 88

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		ulong local24 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.SerializePersistenceSystemV2/ProjectM.<>c__DisplayClass_PrepareArchetypeJobData.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>PrepareArchetypeJobData_profilerMarker = this.<>PrepareArchetypeJobData_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunIJob<ProjectM.SerializePersistenceSystemV2/ProjectM.<>c__DisplayClass_PrepareArchetypeJobData>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant37 != 0)
            goto INSN_181E4DE5A
        endif

		.WriteToDisplayClass()
		throw new System.MissingMethodException()
		return

		INSN_181E4DE5A:



	Generated Pseudocode:

	Declaring Type: ProjectM.SerializePersistenceSystemV2
	System.Void SerializeSystemData()
		ulong local2 = 0
		ulong local3 = 0
		ulong local4 = 0

		.Value = local4
		ProjectM.DynamicNetBufferData _SystemDataNetBuffer = this._SystemDataNetBuffer

		System.Int32 value = .Value

		..ctor()
		System.Collections.Generic.List`1<ProjectM.IPersistentSystemSerializer> list = new System.Collections.Generic.List`1<ProjectM.IPersistentSystemSerializer>()

		list..ctor()

		Unity.Entities.World world = base.World
		Unity.Entities.World/NoAllocReadOnlyCollection`1<Unity.Entities.ComponentSystemBase> Systems = world.<Systems>k__BackingField

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    if (boolean != False)

		        list.Add()
		    endif
            
		    ulong local16 = 0

		    .Dispose()

		    if (constant36 != 0)
                goto INSN_181E53CC0
            endif

		    Unity.Entities.World world2 = .World
		    ulong local19 = 0

		    Unity.Core.TimeData time = world2.Time

		    .Write(local19) //(Double source)

		    [instruction error - managed method being called is null]

		    if (local16 >= )
                goto INSN_181E53C86
            endif
		    ulong local24 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = list._items
		    T t = _items[local16]
		    System.Int64 local28 = 1

		    .Write(local28) //(Boolean value)

		    Unity.Collections.FixedString128 fixedString128 = Unity.Collections.FixedString128.op_Implicit()
		      = fixedString128.
		    System.Byte byte0014 = fixedString128.bytes.offset0016.byte0014
		    System.Byte byte00142 = fixedString128.bytes.offset0032.byte0014
		    System.Byte byte00143 = fixedString128.bytes.offset0048.byte0014
		    System.Byte byte00144 = fixedString128.bytes.offset0064.byte0014
		    System.Byte byte00145 = fixedString128.bytes.offset0080.byte0014
		    System.Byte byte00146 = fixedString128.bytes.offset0096.byte0014

		    .WriteFixedString128()

		    .WritePadBits()

		    [instruction error - managed method being called is null]

		    .WritePadBits()
		    local2 -= local2

		    [instruction error - managed method being called is null]
		    ulong local47 = 0

		    .Write(local47) //(Boolean value)

		    System.Type type = t.GetType()

		    System.String fullName = type.FullName

		    System.String string = System.String.Format()

		    UnityEngine.Debug.LogError(string) //(Object message)
		    local16 += 1

		    INSN_181E53C86:

		    string.Value = local2
		    return
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_181E53CC0:
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SerializePersistenceSystemV2
	System.Void ScheduleSerializationJobs(System.String saveDirectoryPath, Unity.Collections.NativeBitArray excludeComponentTypes)

		..ctor()
		ulong local15 = 0
		ulong local16 = 0
		ulong local17 = 0
		Unity.Collections.NativeList`1<System.Int64>[] _DebugSerializedBitsPerArchetype = this._DebugSerializedBitsPerArchetype
		System.Int32 2 = 2
		 += 2
		Unity.Collections.NativeArray`1<System.Int64>[] _DebugSerializedComponentSizes = this._DebugSerializedComponentSizes
		ProjectM.DynamicNetBufferData[] _NetBuffers = this._NetBuffers
		System.Int32 1 = 1
		ProjectM.DynamicNetBufferData local22 = _NetBuffers[]
		ProjectM.DynamicNetBufferData local23 = _NetBuffers[]
		Unity.Collections.NativeList`1<System.Int32>[] _TypesWithErrors = this._TypesWithErrors
		Unity.Collections.NativeQueue`1<ProjectM.SerializePersistenceSystemV2/SharedComponentToSerialize>[] _SharedComponentsToSerialize = this._SharedComponentsToSerialize
		System.Int32 0 = 0
		Unity.Collections.NativeQueue`1<ProjectM.SerializePersistenceSystemV2/SharedComponentToSerialize> nativeQueue = _SharedComponentsToSerialize[]

		_SharedComponentsToSerialize.Clear()

		_SharedComponentsToSerialize.Clear()

		_SharedComponentsToSerialize.Clear()

		System.Int32 length = .Length

		.Resize()

		SLSNativeArrayExtensions.Clear<System.Int64>()
		ulong local29 = 0

		.Value = local29

		if (constant41 != 0)
		    Unity.Collections.NativeBitArray _TypesToLogErrorFor = this._TypesToLogErrorFor

		    Unity.Collections.NativeArray`1<T> nativeArray = Unity.Collections.NativeList`1.op_Implicit()

		    Unity.Entities.EntityTypeHandle entityTypeHandle = base.GetEntityTypeHandle()

		    Unity.Jobs.JobHandle dependency = base.Dependency
		      = dependency.
		      = dependency.
		    this. = constant48
		      = dependency.
		    this. = _TypesToLogErrorFor
		      = dependency.
		    this. = constant48
		      = dependency.
		    this. = _TypesToLogErrorFor
		      = dependency.
		    this. = constant48
		      = dependency.
		    this. = _TypesToLogErrorFor
		      = dependency.
		    this. = constant48
		    this. = _TypesToLogErrorFor
		      = dependency.
		    this. = constant49
		      = dependency.
		    this.m_StatePtr = _TypesToLogErrorFor
		      = dependency.
		    this._PersistenceDebuggingSingleton = constant49
		      = dependency.
		    this._ECBSyncPointManager = _TypesToLogErrorFor
		      = dependency.
		    this._NewPrefabsRegisteredQuery.__seqno = constant49
		      = dependency.
		    this._PersistenceQuery.__seqno = _TypesToLogErrorFor
		    this._ExcludePersistenceQuery.__seqno = constant49

		    Unity.Jobs.JobHandle jobHandle = Unity.Jobs.IJobExtensions.Schedule<ProjectM.SerializePersistenceSystemV2/SerializePersistentChunksJob>()
		    local16.m_value = constant52
		endif
        
		local15 += 1
		local17 += 12
		local16 += 16

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Jobs.JobHandle dependency2 = .Dependency

		Unity.Jobs.JobHandle jobHandle2 = Unity.Jobs.IJobExtensions.Schedule<ProjectM.SerializePersistenceSystemV2/SerializeWorldDataJob>()
		jobHandle2. = constant61

		Unity.Jobs.JobHandle jobHandle3 = Unity.Jobs.JobHandle.CombineDependencies()

		base.set_Dependency()
		throw new System.MissingMethodException()

		Unity.Entities.EntityManager entityManager2 = base.EntityManager
		Unity.Collections.NativeQueue`1<ProjectM.SerializePersistenceSystemV2/SharedComponentToSerialize>[] _SharedComponentsToSerialize2 = this._SharedComponentsToSerialize
		System.Int32 length2 = _SharedComponentsToSerialize2.Length
		Unity.Collections.NativeQueue`1<ProjectM.SerializePersistenceSystemV2/SharedComponentToSerialize> local62 = _SharedComponentsToSerialize2[0]
		Unity.Collections.NativeQueue`1<ProjectM.SerializePersistenceSystemV2/SharedComponentToSerialize> local63 = _SharedComponentsToSerialize2[3]
		Unity.Collections.NativeQueue`1<ProjectM.SerializePersistenceSystemV2/SharedComponentToSerialize> local64 = _SharedComponentsToSerialize2[6]
		Unity.Collections.NativeQueue`1<ProjectM.SerializePersistenceSystemV2/SharedComponentToSerialize> local65 = _SharedComponentsToSerialize2[9]

		Unity.Jobs.JobHandle dependency3 = .Dependency

		Unity.Jobs.JobHandle jobHandle4 = Unity.Jobs.IJobExtensions.Schedule<ProjectM.SerializePersistenceSystemV2/SerializeSharedComponentsJob>()

		base.set_Dependency()

		Unity.Jobs.JobHandle dependency4 = .Dependency

		.Complete()
		Unity.Jobs.JobHandle _WriteToDiskDependency = this._WriteToDiskDependency

		Unity.Jobs.JobHandle dependency5 = .Dependency

		[instruction error - managed method being called is null]
		ulong local80 = 0
		this._WriteToDiskDependency = constant87

		if ( <= local80)
            goto INSN_181E5265C
        endif
		System.Int32 1 = 1
		local80 += 1
		. = 0

		INSN_181E5265C:
		System.Int64 local83 = 4
		ulong local84 = 0

		System.String tempFileName = System.IO.Path.GetTempFileName()
		ulong local86 = 0

		System.String tempPath = System.IO.Path.GetTempPath()
		System.Int32 m_stringLength = tempFileName.m_stringLength
		m_stringLength += 18446744073709551612

		System.String string = tempFileName.Remove(m_stringLength, local83) //(Int32 startIndex, Int32 count)

		System.String string2 = System.IO.Path.Combine(tempPath, string) //(String path1, String path2)

		System.Boolean boolean = System.IO.Directory.Exists(string2) //(String path)

		if (boolean != False)
            goto INSN_181E52680
        endif

		System.IO.DirectoryInfo directoryInfo = System.IO.Directory.CreateDirectory(string2) //(String path)
		ulong local97 = 0
		ulong local98 = 0

		System.String string3 = System.String.Format("SerializationJob_{0}", local100) //(String format, Object arg0)
		ProjectM.DynamicNetBufferData[] _NetBuffers2 = this._NetBuffers
		Unity.Jobs.JobHandle _WriteToDiskDependency2 = this._WriteToDiskDependency
		System.Int32 1 = 1
		Unity.Collections.NativeArray`1<System.Boolean> _SuccessfulWritersArray = this._SuccessfulWritersArray
		ProjectM.DynamicNetBufferData local106 = _NetBuffers2[]
		ProjectM.DynamicNetBufferData local107 = _NetBuffers2[]
		System.Boolean local108 =  > 0
		ulong local109 = 0

		Unity.Jobs.JobHandle jobHandle5 = .ScheduleWriteToDiskJob()
		Unity.Collections.NativeList`1<System.Int32>[] _TypesWithErrors2 = this._TypesWithErrors
		this._WriteToDiskDependency = constant106
		System.Int32 2 = 2
		 += 2

		Unity.Jobs.JobHandle jobHandle6 = Unity.Jobs.IJobExtensions.Schedule<ProjectM.SerializePersistenceSystemV2/LogErrorsJob>()
		local97 += 1
		local98 += 12
		this._WriteToDiskDependency = constant113
		Unity.Collections.NativeArray`1<System.Boolean> _SuccessfulWritersArray2 = this._SuccessfulWritersArray

		Unity.Jobs.JobHandle jobHandle7 = .ScheduleWriteToDiskJob()
		this._WriteToDiskDependency = constant120
		Unity.Collections.NativeArray`1<System.Boolean> _SuccessfulWritersArray3 = this._SuccessfulWritersArray
		ProjectM.DynamicNetBufferData _SystemDataNetBuffer = this._SystemDataNetBuffer

		Unity.Jobs.JobHandle jobHandle8 = .ScheduleWriteToDiskJob()
		ulong local136 = 0
		this._WriteToDiskDependency = constant125

		..ctor(local136) //(String source)
		jobHandle8. = constant125
		jobHandle8. = _SystemDataNetBuffer
		jobHandle8. = constant125
		jobHandle8. = _SystemDataNetBuffer
		jobHandle8. = constant125
		jobHandle8. = _SystemDataNetBuffer
		jobHandle8. = constant125
		jobHandle8. = _SystemDataNetBuffer

		if (local97 != local83)
            goto INSN_181E52970
        endif

		..ctor(string2) //(String source)
		jobHandle8. = constant125
		jobHandle8. = _SystemDataNetBuffer
		jobHandle8. = constant125
		jobHandle8. = _SystemDataNetBuffer
		jobHandle8. = constant125
		jobHandle8. = _SystemDataNetBuffer
		jobHandle8. = constant125
		jobHandle8. = _SystemDataNetBuffer

		if (local97 != local83)
            goto INSN_181E52A00
        endif
		Unity.Collections.NativeArray`1<System.Boolean> _SuccessfulWritersArray4 = this._SuccessfulWritersArray
		System.String _TempHeaderPath = this._TempHeaderPath

		..ctor(_TempHeaderPath) //(String source)
		jobHandle8. = _SuccessfulWritersArray4
		jobHandle8. = _SystemDataNetBuffer
		jobHandle8. = _SuccessfulWritersArray4
		jobHandle8. = _SystemDataNetBuffer
		jobHandle8. = _SuccessfulWritersArray4
		jobHandle8. = _SystemDataNetBuffer
		jobHandle8. = _SuccessfulWritersArray4
		jobHandle8. = _SystemDataNetBuffer

		if (local97 != local83)
            goto INSN_181E52AA0
        endif
		Unity.Jobs.JobHandle _WriteToDiskDependency3 = this._WriteToDiskDependency

		Unity.Jobs.JobHandle jobHandle9 = Unity.Jobs.IJobExtensions.Schedule<ProjectM.SerializePersistenceSystemV2/FinalizeWritersJob>()
		this._WriteToDiskDependency = constant133
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SerializePersistenceSystemV2
	static System.String GetFreeTempDirectoryPath()
		ulong local0 = 0

		System.String tempFileName = System.IO.Path.GetTempFileName()
		ulong local2 = 0

		System.String tempPath = System.IO.Path.GetTempPath()
		System.Int32 m_stringLength = tempFileName.m_stringLength
		m_stringLength += 18446744073709551612
		System.Int32 4 = 4

		System.String string = tempFileName.Remove(m_stringLength, 4) //(Int32 startIndex, Int32 count)

		System.String string2 = System.IO.Path.Combine(tempPath, string) //(String path1, String path2)

		System.Boolean boolean = System.IO.Directory.Exists(string2) //(String path)

		if (boolean == False)
		    return string2
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SerializePersistenceSystemV2
	Unity.Jobs.JobHandle ScheduleWriteToDiskJob(System.String saveDirectoryPath, System.String name, ProjectM.DynamicNetBufferData netBufferData, System.Boolean expectMoreThanZeroBytes, Unity.Collections.NativeArray`1<System.Boolean> successfulWriterArray, System.Int32 writerJobIndex, Unity.Jobs.JobHandle dependency)
		ulong local8 = 0

		System.String string = System.String.Concat()

		System.String string2 = System.IO.Path.Combine(name, string) //(String path1, String path2)

		Unity.Collections.FixedString512 fixedString512 = Unity.Collections.FixedString512.op_Implicit()
		  = fixedString512.

		Unity.Jobs.JobHandle jobHandle = Unity.Jobs.IJobExtensions.Schedule<ProjectM.SerializePersistenceSystemV2/WriteToDiskJob>()
		this. = constant28
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.SerializePersistenceSystemV2
	System.Void ManualSave(System.Boolean synchronousSave)
		ulong local2 = 0

		this.Update()

		if (synchronousSave != False)

		    Unity.Jobs.JobHandle dependency = .Dependency

		    .Complete()

		    .Complete()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SerializePersistenceSystemV2
	static System.Void MoveDirectory(System.String sourcePath, System.String targetPath)

		System.Boolean boolean = System.IO.Directory.Exists(targetPath) //(String path)

		if (boolean == False)

		    System.IO.DirectoryInfo directoryInfo = System.IO.Directory.CreateDirectory(targetPath) //(String path)
		endif
        

		System.String[] files = System.IO.Directory.GetFiles(sourcePath) //(String path)
		ulong local8 = 0
		System.Int32 length = files.Length

		if (local8 >= length)
            goto INSN_181E4CFE7
        endif
		System.String string = files[local8]

		System.String string2 = string.Replace(sourcePath, targetPath) //(String oldValue, String newValue)

		System.IO.File.Copy(string, string2) //(String sourceFileName, String destFileName)

		System.IO.File.Delete(string) //(String path)
		local8 += 1

		INSN_181E4CFE7:
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SerializePersistenceSystemV2
	static System.Void DeleteDirectory(System.String path)

		System.String[] files = System.IO.Directory.GetFiles(path) //(String path)
		ulong local3 = 0
		System.Int32 length = files.Length

		if (local3 < length)
		    System.String string = files[local3]

		    System.IO.File.Delete(string) //(String path)
		    local3 += 1
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SerializePersistenceSystemV2
	System.Void PrintSerializationDebugData(System.String saveDirectoryPath, Unity.Collections.NativeBitArray excludeComponentTypes)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0
		ProjectM.SerializePersistenceSystemV2/<>c__DisplayClass57_0 local5 = new ProjectM.SerializePersistenceSystemV2/<>c__DisplayClass57_0()
		ulong local6 = 0

		local5..ctor()
		local5.excludeComponentTypes = constant140
		local5.<>4__this = this
		ulong local7 = 0

		System.Boolean local8 = System.IO.Directory.Exists(saveDirectoryPath) //(String path)

		if (local8 != False)
		    ulong local9 = 0

		    System.String local10 = System.IO.Path.Combine(saveDirectoryPath, "PersistenceDebugDump.txt") //(String path1, String path2)
		    System.Text.StringBuilder local11 = new System.Text.StringBuilder()
		    ulong local12 = 0

		    local11..ctor()
		endif
        
		ProjectM.DynamicNetBufferData[] local13 = this._NetBuffers
		System.Func`2<ProjectM.DynamicNetBufferData,System.Int64> local14 = ProjectM.SerializePersistenceSystemV2/<>c.<>9__57_1

		if (local14 != 0)
            goto INSN_181E4E77F
        endif
		ProjectM.SerializePersistenceSystemV2/<>c local15 = ProjectM.SerializePersistenceSystemV2/<>c.<>9
		System.Func`2<ProjectM.DynamicNetBufferData,System.Int64> local16 = new System.Func`2<ProjectM.DynamicNetBufferData,System.Int64>()

		local16..ctor(local15, {'<PrintSerializationDebugData>b__57_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 16
		ProjectM.SerializePersistenceSystemV2/<>c.<>9 = local16

		INSN_181E4E77F:

		System.Int64 local17 = System.Linq.Enumerable.Sum<ProjectM.DynamicNetBufferData>(local13, local16) //(IEnumerable`1 source, Func`2 selector)
		ulong local18 = 0

		System.Int64 local19 = Stunlock.Network.NetUtility.BytesToHoldBits(local17) //(Int64 numBits)
		System.Text.StringBuilder local20 = new System.Text.StringBuilder()
		ulong local21 = 0
		System.Int64 local22 = 0x2000

		local20..ctor(local22) //(Int32 capacity)
		ulong local23 = 0

		System.Globalization.CultureInfo local24 = System.Globalization.CultureInfo.InvariantCulture

		System.Globalization.NumberFormatInfo local25 = local24.NumberFormat
		ulong local26 = 0

		System.Object local27 = local25.Clone()

		if (local27 == 0)
            goto INSN_181E51E07
        endif
		ulong local28 = 0

		local27.NumberGroupSeparator = " "
		ulong local29 = 0

		System.String local30 = .ToString()

		System.Int32 local31 = .Length
		ulong local32 = 0

		System.String local33 = System.String.Format("Wrote Persistence, Size: {0} bytes, {1} archetypes", local30, local31) //(String format, Object arg0, Object arg1)
		ulong local34 = 0

		System.Text.StringBuilder local35 = local20.AppendLine(local33) //(String value)

		System.Int32 local36 = .Value
		ulong local37 = 0

		System.Int32 local38 = Stunlock.Network.NetUtility.BytesToHoldBits(local36) //(Int32 numBits)
		ulong local39 = 0

		System.String local40 = .ToString()
		ulong local41 = 0

		System.String local42 = System.String.Concat("WorldData Size: ", local40, " bytes") //(String str0, String str1, String str2)
		ulong local43 = 0

		System.Text.StringBuilder local44 = local20.AppendLine(local42) //(String value)
		ProjectM.DynamicNetBufferData[] local45 = this._NetBuffers



	Generated Pseudocode:

	Declaring Type: ProjectM.SerializePersistenceSystemV2
	System.Void .ctor()
		this._HeaderIsDirty = True

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SerializePersistenceSystemV2
	static System.Void <PrintSerializationDebugData>g__LogOrDump|57_0(System.Text.StringBuilder dumpFileBuilder, System.String logText)

		if (dumpFileBuilder == 0)

		    UnityEngine.Debug.Log(logText) //(Object message)
		    return
		endif
        

		System.String string = System.String.Concat(logText, "
        ") //(String str0, String str1)

		System.Text.StringBuilder stringBuilder = dumpFileBuilder.AppendLine(string) //(String value)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SerializePersistenceSystemV2
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate jobRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate()
		ulong local4 = 0

		jobRunWithoutJobSystemDelegate..ctor(local4, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.SerializePersistenceSystemV2/ProjectM.<>c__DisplayClass_SerializeHeader.s_RunWithoutJobSystemDelegateFieldNoBurst = jobRunWithoutJobSystemDelegate
		ulong local5 = 0
		ulong local6 = 0
		System.Int32 constant18 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("SerializeHeader", {'constant18' (constant value of type System.UInt16)}, local5, local6) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>SerializeHeader_profilerMarker = intPtr
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate jobRunWithoutJobSystemDelegate2 = new Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate()
		ulong local10 = 0

		jobRunWithoutJobSystemDelegate2..ctor(local10, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.SerializePersistenceSystemV2/ProjectM.<>c__DisplayClass_PrepareArchetypeJobData.s_RunWithoutJobSystemDelegateFieldNoBurst = jobRunWithoutJobSystemDelegate2
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.SerializePersistenceSystemV2/ProjectM.<>c__DisplayClass_PrepareArchetypeJobData.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate jobRunWithoutJobSystemDelegate3 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.SerializePersistenceSystemV2/ProjectM.<>c__DisplayClass_PrepareArchetypeJobData.s_RunWithoutJobSystemDelegateFieldNoBurst = jobRunWithoutJobSystemDelegate3
		ulong local14 = 0
		ulong local15 = 0
		System.Int32 constant28 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("PrepareArchetypeJobData", {'constant28' (constant value of type System.UInt16)}, local14, local15) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>PrepareArchetypeJobData_profilerMarker = intPtr2
		System.Int64 local17 = 1
		Unity.Entities.ComponentType[] local18 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.ServerRuntimeSettings>()
		local18[0] = componentType

		[instruction error - managed method being called is null]
		System.Int64 local21 = 1
		this._SingletonEntityQuery_ServerRuntimeSettings_28 = constant34
		Unity.Entities.ComponentType[] local22 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.SavePersistentDataEvent>()
		local22[0] = componentType2

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_SavePersistentDataEvent_29 = constant41
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SerializePersistenceSystemV2
	static System.Void Initialize$<>c__DisplayClass_PrepareArchetypeJobData_RunWithoutJobSystem_000015EE$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


