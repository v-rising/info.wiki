Type: StoreDestroyedEntitiesSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.StoreDestroyedEntitiesSystem
	Unity.Entities.Entity CreateDestroyPrefab(ProjectM.Network.NetworkSnapshotType snapshotType)
		ulong local2 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[8]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Prefab' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local5[0] = componentType

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'NewDestroyedEntity' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)
		local5[1] = componentType2

		System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'DestroyedEntity' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle3) //(Type type)
		local5[2] = componentType3

		System.Type typeFromHandle4 = System.Type.GetTypeFromHandle({'NetworkedSettings' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle4) //(Type type)
		local5[3] = componentType4

		System.Type typeFromHandle5 = System.Type.GetTypeFromHandle({'FrameChanged' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle5) //(Type type)
		local5[4] = componentType5

		System.Type typeFromHandle6 = System.Type.GetTypeFromHandle({'NetworkSnapshot' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle6) //(Type type)
		local5[5] = componentType6

		System.Type typeFromHandle7 = System.Type.GetTypeFromHandle({'NetSnapshot' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle7) //(Type type)
		local5[6] = componentType7

		System.Type typeFromHandle8 = System.Type.GetTypeFromHandle({'SnapshotFrameChangedBuffer' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle8) //(Type type)
		local5[7] = componentType8

		Unity.Entities.Entity entity = .CreateEntity(local5) //(ComponentType[] types)

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		.SetComponentData<ProjectM.Network.NetworkSnapshot>()

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.Network.NetSnapshot> buffer = .GetBuffer<ProjectM.Network.NetSnapshot>()
		Unity.Entities.BufferHeader* local46 = buffer.m_Buffer

		.ResizeUninitialized()

		Unity.Collections.NativeArray`1<T> nativeArray = .AsNativeArray()

		SLSNativeArrayExtensions.Clear<ProjectM.Network.NetSnapshot>()

		.set_Item(snapshotType, entity) //(TKey key, TValue value)
		return entity
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.StoreDestroyedEntitiesSystem
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.NewDestroyedEntity>()
		local1[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.DestroyedEntity>()
		local1[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.NetworkSnapshot>()
		local1[2] = componentType3

		[instruction error - managed method being called is null]
		this._PrevNewDestroyedQuery = constant22
		Unity.Entities.ComponentType[] local6 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.User>()
		local6[0] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.ConnectedUser>()
		local6[1] = componentType5

		[instruction error - managed method being called is null]
		ulong local10 = 0
		this._UserQuery = constant32
		System.Int32 4 = 4

		..ctor(0x800, 4) //(Int32 capacity, Allocator allocator)
		this._DestroyedEntityPrefabs = local10

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._WorldFrame = constant37

		this.CreateDestroyPrefabs()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.StoreDestroyedEntitiesSystem
	System.Void CreateDestroyPrefabs()

		System.Char char = System.Convert.ToChar({'1' (constant value of type System.UInt16)}) //(UInt16 value)

		Unity.Entities.Entity entity = this.CreateDestroyPrefab<ProjectM.Network.Snapshot_acbbbkhfijc>()

		[instruction error - managed method being called is null]

		Unity.Entities.Entity entity2 = this.CreateDestroyPrefab<ProjectM.Network.Snapshot_acbbdiefgbd>()

		[instruction error - managed method being called is null]

		Unity.Entities.Entity entity3 = this.CreateDestroyPrefab<ProjectM.Network.Snapshot_acbbgiidegf>()

		[instruction error - managed method being called is null]

		Unity.Entities.Entity entity4 = this.CreateDestroyPrefab<ProjectM.Network.Snapshot_acbfcjichfb>()

		[instruction error - managed method being called is null]

		Unity.Entities.Entity entity5 = this.CreateDestroyPrefab<ProjectM.Network.Snapshot_acbgdcddbgg>()

		[instruction error - managed method being called is null]

		Unity.Entities.Entity entity6 = this.CreateDestroyPrefab<ProjectM.Network.Snapshot_acbicfeedbb>()

		[instruction error - managed method being called is null]

		Unity.Entities.Entity entity7 = this.CreateDestroyPrefab<ProjectM.Network.Snapshot_acbiddcjjid>()

		[instruction error - managed method being called is null]

		Unity.Entities.Entity entity8 = this.CreateDestroyPrefab<ProjectM.Network.Snapshot_accbhjcjfki>()

		[instruction error - managed method being called is null]

		Unity.Entities.Entity entity9 = this.CreateDestroyPrefab<ProjectM.Network.Snapshot_acchhgcjcbh>()

		[instruction error - managed method being called is null]

		Unity.Entities.Entity entity10 = this.CreateDestroyPrefab<ProjectM.Network.Snapshot_acchibekekj>()

		[instruction error - managed method being called is null]

		Unity.Entities.Entity entity11 = this.CreateDestroyPrefab<ProjectM.Network.Snapshot_acchjieeeic>()

		[instruction error - managed method being called is null]

		Unity.Entities.Entity entity12 = this.CreateDestroyPrefab<ProjectM.Network.Snapshot_accjchjdbjk>()

		[instruction error - managed method being called is null]

		Unity.Entities.Entity entity13 = this.CreateDestroyPrefab<ProjectM.Network.Snapshot_acdhdgfddec>()

		[instruction error - managed method being called is null]

		Unity.Entities.Entity entity14 = this.CreateDestroyPrefab<ProjectM.Network.Snapshot_acdibjhbgdc>()

		[instruction error - managed method being called is null]

		Unity.Entities.Entity entity15 = this.CreateDestroyPrefab<ProjectM.Network.Snapshot_acdjdjkckhd>()

		[instruction error - managed method being called is null]

		Unity.Entities.Entity entity16 = this.CreateDestroyPrefab<ProjectM.Network.Snapshot_acdjighgcci>()

		[instruction error - managed method being called is null]

		Unity.Entities.Entity entity17 = this.CreateDestroyPrefab<ProjectM.Network.Snapshot_acdkkhcbdcg>()

		[instruction error - managed method being called is null]

		Unity.Entities.Entity entity18 = this.CreateDestroyPrefab<ProjectM.Network.Snapshot_acecggedbff>()

		[instruction error - managed method being called is null]

		Unity.Entities.Entity entity19 = this.CreateDestroyPrefab<ProjectM.Network.Snapshot_aceehcgeedj>()

		[instruction error - managed method being called is null]

		Unity.Entities.Entity entity20 = this.CreateDestroyPrefab<ProjectM.Network.Snapshot_acegbdcgkdf>()

		[instruction error - managed method being called is null]

		Unity.Entities.Entity entity21 = this.CreateDestroyPrefab<ProjectM.Network.Snapshot_aceihfcgifd>()

		[instruction error - managed method being called is null]

		Unity.Entities.Entity entity22 = this.CreateDestroyPrefab<ProjectM.Network.Snapshot_acekdgegehc>()

		[instruction error - managed method being called is null]

		Unity.Entities.Entity entity23 = this.CreateDestroyPrefab<ProjectM.Network.Snapshot_acekjgheehk>()

		[instruction error - managed method being called is null]

		Unity.Entities.Entity entity24 = this.CreateDestroyPrefab<ProjectM.Network.Snapshot_acfdjbbjgcc>()

		[instruction error - managed method being called is null]

		Unity.Entities.Entity entity25 = this.CreateDestroyPrefab<ProjectM.Network.Snapshot_acffdcbcbhg>()

		[instruction error - managed method being called is null]

		Unity.Entities.Entity entity26 = this.CreateDestroyPrefab<ProjectM.Network.Snapshot_acffkjdigeg>()

		[instruction error - managed method being called is null]

		Unity.Entities.Entity entity27 = this.CreateDestroyPrefab<ProjectM.Network.Snapshot_acfhdekidie>()

		[instruction error - managed method being called is null]

		Unity.Entities.Entity entity28 = this.CreateDestroyPrefab<ProjectM.Network.Snapshot_acfifekkjc>()

		[instruction error - managed method being called is null]

		Unity.Entities.Entity entity29 = this.CreateDestroyPrefab<ProjectM.Network.Snapshot_acfikjcfik>()

		[instruction error - managed method being called is null]

		Unity.Entities.Entity entity30 = this.CreateDestroyPrefab<ProjectM.Network.Snapshot_acfkffibjcb>()

		[instruction error - managed method being called is null]

		Unity.Entities.Entity entity31 = this.CreateDestroyPrefab<ProjectM.Network.Snapshot_acfkidjgddc>()

		[instruction error - managed method being called is null]

		Unity.Entities.Entity entity32 = this.CreateDestroyPrefab<ProjectM.Network.Snapshot_acgbiiekebj>()

		[instruction error - managed method being called is null]

		Unity.Entities.Entity entity33 = this.CreateDestroyPrefab<ProjectM.Network.Snapshot_acgchdfhdbe>()

		[instruction error - managed method being called is null]

		Unity.Entities.Entity entity34 = this.CreateDestroyPrefab<ProjectM.Network.Snapshot_acgdheedfjf>()

		[instruction error - managed method being called is null]

		Unity.Entities.Entity entity35 = this.CreateDestroyPrefab<ProjectM.Network.Snapshot_acgfefhihji>()

		[instruction error - managed method being called is null]

		Unity.Entities.Entity entity36 = this.CreateDestroyPrefab<ProjectM.Network.Snapshot_acggfcbekbj>()

		[instruction error - managed method being called is null]

		Unity.Entities.Entity entity37 = this.CreateDestroyPrefab<ProjectM.Network.Snapshot_acggiegdeeh>()

		[instruction error - managed method being called is null]

		Unity.Entities.Entity entity38 = this.CreateDestroyPrefab<ProjectM.Network.Snapshot_acgiefhffcg>()

		[instruction error - managed method being called is null]

		Unity.Entities.Entity entity39 = this.CreateDestroyPrefab<ProjectM.Network.Snapshot_acgiifkebgg>()

		[instruction error - managed method being called is null]

		Unity.Entities.Entity entity40 = this.CreateDestroyPrefab<ProjectM.Network.Snapshot_achcbdhidik>()

		[instruction error - managed method being called is null]

		Unity.Entities.Entity entity41 = this.CreateDestroyPrefab<ProjectM.Network.Snapshot_achdjgjdgkk>()

		[instruction error - managed method being called is null]

		Unity.Entities.Entity entity42 = this.CreateDestroyPrefab<ProjectM.Network.Snapshot_achfcefeheb>()

		[instruction error - managed method being called is null]

		Unity.Entities.Entity entity43 = this.CreateDestroyPrefab<ProjectM.Network.Snapshot_achhgjihdbi>()

		[instruction error - managed method being called is null]

		Unity.Entities.Entity entity44 = this.CreateDestroyPrefab<ProjectM.Network.Snapshot_achiciebgd>()

		[instruction error - managed method being called is null]

		Unity.Entities.Entity entity45 = this.CreateDestroyPrefab<ProjectM.Network.Snapshot_achjkdcbged>()

		[instruction error - managed method being called is null]

		Unity.Entities.Entity entity46 = this.CreateDestroyPrefab<ProjectM.Network.Snapshot_achjkedegdi>()

		[instruction error - managed method being called is null]

		Unity.Entities.Entity entity47 = this.CreateDestroyPrefab<ProjectM.Network.Snapshot_acicgdceicd>()

		[instruction error - managed method being called is null]

		Unity.Entities.Entity entity48 = this.CreateDestroyPrefab<ProjectM.Network.Snapshot_acifkidfebh>()

		[instruction error - managed method being called is null]

		Unity.Entities.Entity entity49 = this.CreateDestroyPrefab<ProjectM.Network.Snapshot_acigkbdedfb>()

		[instruction error - managed method being called is null]

		Unity.Entities.Entity entity50 = this.CreateDestroyPrefab<ProjectM.Network.Snapshot_acihcehbbb>()

		[instruction error - managed method being called is null]



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.StoreDestroyedEntitiesSystem
	System.Void OnDestroy()
		ulong local1 = 0
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<TValue> valueArray = .GetValueArray()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		.DestroyEntity()
		throw new System.MissingMethodException()

		.Dispose()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.StoreDestroyedEntitiesSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		System.Int32 80 = 80

		ProjectM.WorldFrame singleton = .GetSingleton()
		System.Int32 local6 = singleton.Frame

		if (this._LastUpdateFrame != singleton)

		    System.Boolean isEmptyIgnoreFilter = .IsEmptyIgnoreFilter

		    if (isEmptyIgnoreFilter == False)

		        Unity.Entities.EntityManager entityManager = base.EntityManager
		        Unity.Entities.EntityQuery _PrevNewDestroyedQuery = this._PrevNewDestroyedQuery

		        .RemoveComponent<ProjectM.Network.NewDestroyedEntity>(_PrevNewDestroyedQuery) //(EntityQuery entityQuery)
		    endif
            
		    this._LastUpdateFrame = local6
		endif
        

		System.Boolean isEmptyIgnoreFilter2 = .IsEmptyIgnoreFilter

		if (isEmptyIgnoreFilter2 != False)
            goto INSN_18044437D
        endif
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()

		Unity.Collections.NativeArray`1<ProjectM.Network.ConnectedUser> nativeArray2 = .ToComponentDataArray<ProjectM.Network.ConnectedUser>()
		ulong local20 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator allocator)
		ulong local21 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator label)
		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkSnapshotType,Unity.Entities.Entity> _DestroyedEntityPrefabs = this._DestroyedEntityPrefabs

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>CreateDestroyedEntities_entityQuery = this.<>CreateDestroyedEntities_entityQuery
		ulong local31 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled == False)
            goto INSN_1804442AB
        endif
		 += 8

		INSN_1804442AB:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Network.StoreDestroyedEntitiesSystem/ProjectM.Network.<>c__DisplayClass_CreateDestroyedEntities.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>CreateDestroyedEntities_profilerMarker = this.<>CreateDestroyedEntities_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Network.StoreDestroyedEntitiesSystem/ProjectM.Network.<>c__DisplayClass_CreateDestroyedEntities>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant48 != 0)
            goto INSN_180444399
        endif

		.WriteToDisplayClass()
		throw new System.MissingMethodException()
		throw new System.MissingMethodException()

		.Dispose()

		Unity.Entities.EntityManager entityManager2 = .EntityManager

		[instruction error - managed method being called is null]

		.Dispose()

		INSN_18044437D:
		return

		INSN_180444399:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.StoreDestroyedEntitiesSystem
	System.Void .ctor()
		this._LastUpdateFrame = 4294967295

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.StoreDestroyedEntitiesSystem
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.Network.StoreDestroyedEntitiesSystem.<>GetEntityQuery_ForCreateDestroyedEntities_From()
		this.<>CreateDestroyedEntities_entityQuery = constant8
		this._DestroyQuery = constant9
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local6 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local6, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Network.StoreDestroyedEntitiesSystem/ProjectM.Network.<>c__DisplayClass_CreateDestroyedEntities.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Network.StoreDestroyedEntitiesSystem/ProjectM.Network.<>c__DisplayClass_CreateDestroyedEntities.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Network.StoreDestroyedEntitiesSystem/ProjectM.Network.<>c__DisplayClass_CreateDestroyedEntities.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local10 = 0
		ulong local11 = 0
		System.Int32 constant19 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("CreateDestroyedEntities", {'constant19' (constant value of type System.UInt16)}, local10, local11) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>CreateDestroyedEntities_profilerMarker = intPtr
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.StoreDestroyedEntitiesSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForCreateDestroyedEntities_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.DestroyTag>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.NetworkSnapshot>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.NetworkId>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.PrefabGUID>()
		local4[3] = componentType4
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant34
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.StoreDestroyedEntitiesSystem
	static System.Void Initialize$<>c__DisplayClass_CreateDestroyedEntities_RunWithoutJobSystem_000005C5$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


