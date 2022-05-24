Type: StatChangeSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.StatChangeSystem
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.StatChangeEvent>()
		local1[0] = componentType

		[instruction error - managed method being called is null]
		this._Query = constant17
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.DamageTakenEvent>()
		local4[0] = componentType2

		[instruction error - managed method being called is null]
		this._DamageTakenEventQuery = constant23

		Unity.Entities.World world = base.World

		ProjectM.Scripting.ServerScriptMapper existingSystem = world.GetExistingSystem<ProjectM.Scripting.ServerScriptMapper>()
		this._ScriptMapper = existingSystem
		ulong local10 = 0
		System.Int32 64 = 64
		System.Int32 4 = 4

		..ctor(64, 4) //(Int32 initialCapacity, Allocator allocator)
		ulong local11 = 0
		this._MergedChanges = local10
		System.Int32 64 = 64
		System.Int32 4 = 4

		..ctor(64, 4) //(Int32 initialCapacity, Allocator allocator)
		ulong local12 = 0
		this._MergedChangeEntities = local11
		System.Int32 8 = 8
		System.Int32 4 = 4

		..ctor(8, 4) //(Int32 initialCapacity, Allocator allocator)
		this._ListenersToCall = local12
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StatChangeSystem
	System.Void OnDestroy()

		.Dispose()

		.Dispose()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.StatChangeSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0

		System.Boolean isEmptyIgnoreFilter = .IsEmptyIgnoreFilter

		if (isEmptyIgnoreFilter == False)

		    Unity.Entities.EntityManager entityManager = base.EntityManager
		    Unity.Entities.EntityQuery _DamageTakenEventQuery = this._DamageTakenEventQuery

		    .DestroyEntity(_DamageTakenEventQuery) //(EntityQuery entityQuery)
		endif
        
		System.Int32 3 = 3

		..ctor(3) //(Allocator label)

		System.Boolean boolean = base.HasSingleton<ProjectM.ServerTime>()

		if (boolean == False)
            goto INSN_181E3A024
        endif

		ProjectM.ServerTime singleton = .GetSingleton<ProjectM.ServerTime>()

		INSN_181E3A024:
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()

		Unity.Collections.NativeArray`1<ProjectM.StatChangeEvent> nativeArray2 = .ToComponentDataArray<ProjectM.StatChangeEvent>()

		this.ApplyStatChanges()

		while (local2 < )
		    System.Int32 0 = 0
		    System.Object[] local18 = new System.Object[7]

		    if (constant47 != 0)

		        if (constant47 == 0)
                    goto INSN_181E3A517
                endif
		    endif
            
		    local18[0] = constant47

		    if (constant47 == 0)
                goto INSN_181E3A1D2
            endif

		    if (constant47 == 0)
                goto INSN_181E3A536
            endif

		    INSN_181E3A1D2:
		    local18[1] = constant47

		    if (constant47 == 0)
                goto INSN_181E3A231
            endif

		    if (constant47 == 0)
                goto INSN_181E3A554
            endif

		    INSN_181E3A231:
		    local18[2] = constant47

		    if (local15 == 0)
                goto INSN_181E3A28E
            endif

		    if (local15 == 0)
                goto INSN_181E3A572
            endif

		    INSN_181E3A28E:
		    local18[3] = local15

		    if (constant79 == 0)
                goto INSN_181E3A2EB
            endif

		    if (constant79 == 0)
                goto INSN_181E3A590
            endif

		    INSN_181E3A2EB:
		    local18[4] = constant79

		    if (local17 == 0)
                goto INSN_181E3A342
            endif

		    if (local17 == 0)
                goto INSN_181E3A5AE
            endif

		    INSN_181E3A342:
		    local18[5] = local17

		    if (constant94 == 0)
                goto INSN_181E3A397
            endif

		    if (constant94 == 0)
                goto INSN_181E3A5CC
            endif

		    INSN_181E3A397:
		    local18[6] = constant94

		    System.String string = System.String.Format("StatChange - Type: {0} Change: {1} OriginalChange: {2} StatChangeEntity: {3} Entity: {4} Source: {5} Flags: {6}", local18) //(String format, Object[] args)

		    UnityEngine.Debug.Log(string) //(Object message)
		    local2 += 1
		endwhile
        

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		[instruction error - managed method being called is null]

		if ( <= 0)
            goto INSN_181E3A44A
        endif

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		.DestroyEntity()

		INSN_181E3A44A:
		local2 += 1
		throw new System.MissingMethodException()

		if (local19 != 0)
            goto INSN_181E3A5F0
        endif

		if (local2 == 0)
            goto INSN_181E3A49D
        endif
		System.Int32 -1 = 4294967295

		if ( != 546)
            goto INSN_181E3A49D
        endif

		INSN_181E3A49D:
		throw new System.MissingMethodException()

		if (local19 != 0)
            goto INSN_181E3A5FB
        endif

		if (local2 == 0)
            goto INSN_181E3A4DE
        endif
		System.Int32 -1 = 4294967295

		if ( != 546)
            goto INSN_181E3A4DE
        endif

		INSN_181E3A4DE:

		.Dispose()

		if (local19 != 0)
            goto INSN_181E3A606
        endif
		return

		INSN_181E3A517:
		throw new System.IndexOutOfRangeException()

		INSN_181E3A536:
		throw new System.IndexOutOfRangeException()

		INSN_181E3A554:
		throw new System.IndexOutOfRangeException()

		INSN_181E3A572:
		throw new System.IndexOutOfRangeException()

		INSN_181E3A590:
		throw new System.IndexOutOfRangeException()

		INSN_181E3A5AE:
		throw new System.IndexOutOfRangeException()

		INSN_181E3A5CC:
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()

		INSN_181E3A5F0:

		INSN_181E3A5FB:

		INSN_181E3A606:



	Generated Pseudocode:

	Declaring Type: ProjectM.StatChangeSystem
	System.Void ApplyStatChanges(Unity.Collections.NativeArray`1<Unity.Entities.Entity> statChangeEntities, Unity.Collections.NativeArray`1<ProjectM.StatChangeEvent> statChanges, EntityCommandBufferSafe commandBuffer, System.Double currentTime)
		. = 18446744073709551614
		ulong local5 = 0
		ulong local6 = 0
		System.Int32 88 = 88
		ulong local8 = 0

		.Clear()
		Unity.Collections.NativeList`1<ProjectM.StatChangeEvent> _MergedChanges = this._MergedChanges

		.Clear()
		Unity.Collections.NativeList`1<Unity.Entities.Entity> _MergedChangeEntities = this._MergedChangeEntities

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local15 = 0

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		ulong local18 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.StatChangeSystem/ProjectM.<>c__DisplayClass_MergeStatChanges.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>MergeStatChanges_profilerMarker = this.<>MergeStatChanges_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunIJob<ProjectM.StatChangeSystem/ProjectM.<>c__DisplayClass_MergeStatChanges>(local15, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, JobRunWithoutJobSystemDelegate functionPointer)
		System.Int64 local24 = 1
		ulong local25 = 0

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local15) //(IntPtr markerPtr)

		if (constant39 != 0)
            goto INSN_181E38871
        endif

		if (local24 == 0)
            goto INSN_181E382C9
        endif
		System.UInt32 local27 = local24 - 1

		INSN_181E382C9:

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		if (length <= 0)
            goto INSN_181E3847C
        endif

		T item = .Item
		  = .

		Unity.Entities.Entity item2 = .Item

		if (local25 == 0)
            goto INSN_181E38418
        endif

		if (local25 == 0)
            goto INSN_181E383D7
        endif

		if (local25 == 1)
            goto INSN_181E383A2
        endif

		UnityEngine.Debug.LogError("Undefined StatChange Type in StatChangeSystem!") //(Object message)

		INSN_181E383A2:

		.ApplyEnergyChangeToEntity()

		INSN_181E383D7:

		.ApplyBloodChangeToEntity()

		INSN_181E38418:

		.ApplyHealthChangeToEntity()
		local25 += 1

		System.Int32 length2 = .Length

		INSN_181E3847C:

		.Clear()

		[instruction error - managed method being called is null]
		System.Int32 88 = 88

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local42 = 0

		System.Boolean jobCompilerEnabled2 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled2 == False)
            goto INSN_181E384FC
        endif
		 += 8

		INSN_181E384FC:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.StatChangeSystem/ProjectM.<>c__DisplayClass_ApplyStatChanges_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.StatChangeSystem/ProjectM.<>c__DisplayClass_ApplyStatChanges_LambdaJob1>()
		ulong local47 = 0

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant83 != 0)
            goto INSN_181E3887C
        endif

		.WriteToDisplayClass()

		.PrepareDependencies()

		System.Int32 length3 = .Length

		if (length3 <= 0)
            goto INSN_181E38695
        endif

		T item3 = .Item

		T item4 = .Item
		  = .

		.CallStatChangeCallbackFunction()
		local47 += 1

		System.Int32 length4 = .Length

		INSN_181E38695:

		if ( <= 0)
            goto INSN_181E38830
        endif

		Unity.Entities.EntityManager entityManager = .EntityManager

		System.Boolean boolean = .HasComponent<ProjectM.StatChangeEventCallback>()

		if (boolean == False)
            goto INSN_181E3881A
        endif

		Unity.Entities.EntityManager entityManager2 = .EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.StatChangeEventCallback> buffer = .GetBuffer<ProjectM.StatChangeEventCallback>()

		System.Int32 length5 = .Length

		if (length5 <= 0)
            goto INSN_181E3881A
        endif

		T item5 = .Item

		.CallStatChangeCallbackFunction()

		Unity.Entities.EntityManager entityManager3 = .EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.StatChangeEventCallback> buffer2 = .GetBuffer<ProjectM.StatChangeEventCallback>()
		local47 += 1

		System.Int32 length6 = .Length

		INSN_181E3881A:
		local47 += 1
		local47 += 40
		local47 += 8

		INSN_181E38830:

		.FinalizeDependencies()
		return
		throw new System.NullReferenceException()

		INSN_181E38871:

		INSN_181E3887C:



	Generated Pseudocode:

	Declaring Type: ProjectM.StatChangeSystem
	static System.Void MergeStatChanges(Unity.Collections.NativeArray`1<Unity.Entities.Entity> statChangeEntities, Unity.Collections.NativeArray`1<ProjectM.StatChangeEvent> statChanges, Unity.Collections.NativeList`1<Unity.Entities.Entity> mergedChangeEntities, Unity.Collections.NativeList`1<ProjectM.StatChangeEvent> mergedChanges)
		System.Int32 m_Length = statChanges.m_Length
		ulong local5 = 0

		if (m_Length > 0)
		    ulong local6 = 0
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local7 = 0
		    //UNKNOWN CLASS OFFSET READ HERE

		    System.Int32 length = mergedChanges.Length

		    if (length > 0)

		        ProjectM.StatChangeEvent item = mergedChanges.Item
		        Unity.Entities.Entity source = item.Source

		        [instruction error - managed method being called is null]

		        if (item != 0)

		            [instruction error - managed method being called is null]

		            if (item != 0)

		                if ( == local5)

		                    if ( == constant18)
                                goto INSN_181E39842
                            endif
		                endif
                        
		                local7 += 1

		                System.Int32 length2 = mergedChanges.Length
		            endif
                    

		            mergedChanges.Add(local5) //(T& value)
		            //UNKNOWN CLASS OFFSET READ HERE

		            mergedChangeEntities.Add(local5) //(T& value)
		            local6 += 1
		             += 40
		        endif
                
		        return

		        INSN_181E39842:

		        mergedChanges.set_Item()



	Generated Pseudocode:

	Declaring Type: ProjectM.StatChangeSystem
	System.Void ApplyBloodChangeToEntity(Unity.Entities.Entity statChangeEntity, ProjectM.StatChangeEvent statChange, EntityCommandBufferSafe commandBuffer)
		. = 18446744073709551614
		ulong local4 = 0
		ulong local5 = 0
		ulong local6 = 0
		System.Int64 local7 = 376
		ulong local8 = 0
		ulong local9 = 0

		Unity.Entities.EntityManager local10 = base.EntityManager
		ulong local11 = 0

		System.Boolean local12 = .Exists(statChangeEntity) //(Entity entity)

		if (local12 != False)
		    ulong local13 = 0

		    Unity.Entities.EntityManager local14 = base.EntityManager
		    Unity.Entities.Entity local16 = statChange.Source
		    ulong local17 = 0

		    System.Boolean local18 = .Exists()

		    if (local18 != False)
		        ulong local19 = 0

		        Unity.Entities.EntityManager local20 = base.EntityManager
		        Unity.Entities.Entity local22 = statChange.Source

		        System.Boolean local23 = .HasComponent<ProjectM.Blood>()

		        if (local23 != False)
		            ulong local24 = 0

		            Unity.Entities.World local25 = base.World

		            ProjectM.PrefabCollectionSystem local26 = local25.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		            ulong local27 = 0

		            Unity.Entities.EntityManager local28 = base.EntityManager
		            Unity.Entities.Entity local30 = statChange.Source

		            ProjectM.Blood local31 = .GetComponentData<ProjectM.Blood>()
		            System.Single local33 = local31.Quality
		            System.Single local34 = local31.LossPerSecond._Value
		            Unity.Entities.Entity local35 = local31.DebuffEntity
		            ProjectM.SequenceGUID local36 = local31.LowBloodSequenceGuid
		            System.Single local38 = local31.Quality
		            System.Single local40 = local31.Quality
		            ulong local41 = 0
		            System.Single local42 = statChange.Change

		            System.Single local43 = Unity.Mathematics.math.min()
		            ulong local44 = 0

		            if (local25 != 0)
		            endif
                    
		            ulong local45 = 0

		            Unity.Entities.EntityManager local46 = base.EntityManager

		            System.Boolean local47 = .HasComponent<ProjectM.BloodQualityChange>(statChangeEntity) //(Entity entity)

		            if (local47 == False)
                        goto INSN_181E35B83
                    endif
		            ulong local48 = 0

		            Unity.Entities.EntityManager local49 = base.EntityManager

		            ProjectM.BloodQualityChange local50 = .GetComponentData<ProjectM.BloodQualityChange>()
		            System.Single local53 = statChange.Change

		            if (local53 > local44)
                        goto INSN_181E35340
                    endif

		            if (local50 == 0)
                        goto INSN_181E35B83
                    endif

		            INSN_181E35340:
		            ulong local55 = 0

		            Unity.Entities.EntityManager local56 = base.EntityManager
		            Unity.Entities.Entity local58 = statChange.Source

		            System.Boolean local59 = .HasComponent<ProjectM.BloodQualityBuff>()

		            if (local59 == False)
                        goto INSN_181E35B83
                    endif
		            Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> local60 = local26._PrefabGuidToEntityMap

		            System.Boolean local61 = .TryGetValue()

		            if (local61 == False)
                        goto INSN_181E35B83
                    endif
		            ulong local62 = 0

		            Unity.Entities.EntityManager local63 = base.EntityManager
		            Unity.Entities.Entity local65 = statChange.Source

		            Unity.Entities.DynamicBuffer`1<ProjectM.BloodQualityBuff> local66 = .GetBuffer<ProjectM.BloodQualityBuff>()

		            Unity.Collections.NativeArray`1/Enumerator<T> local68 = .GetEnumerator()

		            System.Boolean local70 = .MoveNext()

		            if (local70 == False)
                        goto INSN_181E35542
                    endif

		            T local71 = .Current
		              = .
		            ulong local72 = 0

		            Unity.Entities.EntityManager local73 = base.EntityManager
		            ulong local74 = 0

		            System.Boolean local75 = .Exists()

		            if (local75 == False)
                        goto INSN_181E354A0
                    endif
		            ulong local77 = 0
		            ulong local78 = 0

		            ProjectM.Shared.DestroyUtility.Destroy()

		            INSN_181E35542:
		            ulong local80 = 0
		            ulong local81 = 0

		            .Dispose()

		            if (local79 != 0)
                        goto INSN_181E35CB0
                    endif

		            .Clear()
		            ulong local82 = 0

		            Unity.Entities.EntityManager local83 = .EntityManager

		            Unity.Entities.DynamicBuffer`1<ProjectM.UI.UnitBloodTypeBuffs> local84 = .GetBuffer<ProjectM.UI.UnitBloodTypeBuffs>()

		            System.Int32 local86 = .Length

		            if (local86 <= 0)
                        goto INSN_181E358D1
                    endif

		            ProjectM.UI.UnitBloodTypeBuffs local87 = .Item
		            Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> local88 = local26._PrefabGuidToEntityMap

		            System.Boolean local89 = .TryGetValue(local87, local4) //(TKey key, TValue& item)

		            if (local89 == False)
                        goto INSN_181E358B1
                    endif
		            ulong local92 = 0
		            ulong local93 = 0

		            ProjectM.BuffUtility/GetBuffComponentsFuncs local94 = ProjectM.BuffUtility/GetBuffComponentsFuncs.Create()
		            System.Int64 local95 = 2
		            System.Int32 local96 = local94.Buff.m_TypeIndex



	Generated Pseudocode:

	Declaring Type: ProjectM.StatChangeSystem
	System.Void ApplyEnergyChangeToEntity(Unity.Entities.Entity statChangeEntity, ProjectM.StatChangeEvent statChange)

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean = this.Exists(statChangeEntity) //(Entity entity)

		if (boolean != False)
		    ulong local7 = 0

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    System.Boolean boolean2 = this.Exists(local7) //(Entity entity)

		    if (boolean2 != False)
		        ulong local12 = 0

		        Unity.Entities.EntityManager entityManager3 = base.EntityManager

		        System.Boolean boolean3 = this.HasComponent<ProjectM.Energy>(local12) //(Entity entity)

		        if (boolean3 != False)
		            ulong local16 = 0

		            Unity.Entities.EntityManager entityManager4 = base.EntityManager

		            ProjectM.Energy componentData = this.GetComponentData<ProjectM.Energy>(local16) //(Entity entity)
		            ulong local20 = 0

		            System.Single single = Unity.Mathematics.math.min()
		            ulong local24 = 0

		            Unity.Entities.EntityManager entityManager5 = base.EntityManager

		            this.SetComponentData<ProjectM.Energy>(local24, local20) //(Entity entity, T componentData)
		        else
		        else
		        else
		        endif
                

		        UnityEngine.Debug.LogError("ApplyEnergyChangeToEntity - statChangeEntity does not exists!") //(Object message)
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.StatChangeSystem
	System.Void ApplyHealthChangeToEntity(Unity.Entities.Entity statChangeEntity, ProjectM.StatChangeEvent statChange, EntityCommandBufferSafe commandBuffer, System.Double currentTime)
		ulong local6 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean = .Exists(statChangeEntity) //(Entity entity)

		if (boolean != False)
		    ulong local14 = 0

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    System.Boolean boolean2 = .Exists(local14) //(Entity entity)

		    if (boolean2 != False)
		        ulong local19 = 0

		        Unity.Entities.EntityManager entityManager3 = base.EntityManager

		        System.Boolean boolean3 = .HasComponent<ProjectM.Health>(local19) //(Entity entity)

		        if (boolean3 != False)

		            Unity.Entities.EntityManager entityManager4 = base.EntityManager

		            ProjectM.Health componentData = this.GetComponentData<ProjectM.Health>()

		            Unity.Entities.EntityManager entityManager5 = base.EntityManager

		            ProjectM.Health componentData2 = this.GetComponentData<ProjectM.HealthConstants>()
		            ulong local32 = 0

		            Unity.Entities.EntityManager entityManager6 = base.EntityManager

		            System.Boolean boolean4 = .HasComponent<ProjectM.UnitStats>(local32) //(Entity entity)

		            if (boolean4 != False)

		                Unity.Entities.EntityManager entityManager7 = base.EntityManager

		                ProjectM.UnitStats componentData3 = this.GetComponentData<ProjectM.UnitStats>()
		                System.Int32 3 = 3
		                System.Single _Value = componentData3.PhysicalCriticalStrikeDamage._Value
		                this.<>ApplyStatChanges_LambdaJob1_entityQuery.__seqno = constant81
		                this.<>ApplyStatChanges_LambdaJob1_entityQuery.__seqno = _Value
		                this.<>ApplyStatChanges_LambdaJob1_entityQuery.__seqno = constant81
		                this.<>ApplyStatChanges_LambdaJob1_entityQuery.__seqno = _Value
		                this.<>ApplyStatChanges_LambdaJob1_entityQuery.__seqno = constant81
		                this.<>ApplyStatChanges_LambdaJob1_entityQuery.__seqno = _Value
		                this.<>ApplyStatChanges_LambdaJob1_entityQuery.__seqno = constant81
		                this.<>ApplyStatChanges_LambdaJob1_entityQuery.__seqno = _Value

		                if (boolean4 == False)
		                    this.<>ApplyStatChanges_LambdaJob1_entityQuery.__seqno = constant81
		                    this.<>ApplyStatChanges_LambdaJob1_entityQuery.__seqno = _Value
		                    this.<>ApplyStatChanges_LambdaJob1_entityQuery.__seqno = constant81
		                    this.<>ApplyStatChanges_LambdaJob1_entityQuery.__seqno = _Value
		                    this.<>ApplyStatChanges_LambdaJob1_entityQuery.__seqno = constant81
		                    this.<>ApplyStatChanges_LambdaJob1_entityQuery.__seqno = _Value
		                    this.<>ApplyStatChanges_LambdaJob1_entityQuery.__seqno = constant82

		                    [instruction error - managed method being called is null]
		                endif
                        

		                System.Single single = Unity.Mathematics.math.min()

		                Unity.Entities.World world = base.World

		                ProjectM.PrefabCollectionSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.PrefabCollectionSystem>()

		                Unity.Entities.EntityManager entityManager8 = base.EntityManager

		                Unity.Entities.Entity sCTCollection = orCreateSystem.SCTCollection

		                ProjectM.SCTTypeCollection componentData4 = orCreateSystem.GetComponentData<ProjectM.SCTTypeCollection>()

		                ProjectM.SyncedServerDebugSettings syncedServerDebugSettings = ProjectM.SyncedServerDebugSettings.Get(orCreateSystem) //(ComponentSystemBase systemBase)
		                ulong local58 = 0

		                if (orCreateSystem != 0)
                            goto INSN_181E36D33
                        endif
		                ulong local63 = 0

		                Unity.Entities.EntityManager entityManager9 = base.EntityManager

		                System.Boolean boolean5 = .HasComponent<ProjectM.YieldResourcesOnDamageTaken>(local63) //(Entity entity)

		                Unity.Entities.EntityManager entityManager10 = base.EntityManager

		                System.Boolean boolean6 = EntityManagerExtensions.TryGetComponentData<ProjectM.EntityCategory>()

		                if (boolean6 == False)
                            goto INSN_181E3685C
                        endif
		                System.Boolean local71 = boolean6 == True

		                INSN_181E3685C:

		                Unity.Entities.EntityManager entityManager11 = base.EntityManager

		                System.Boolean boolean7 = EntityManagerExtensions.TryGetComponentData<ProjectM.EntityCategory>()

		                if (boolean7 != False)
                            goto INSN_181E3689D
                        endif

		                INSN_181E3689D:
		                System.Boolean local76 = boolean7 == True

		                Unity.Entities.EntityManager entityManager12 = base.EntityManager

		                System.Boolean boolean8 = EntityManagerExtensions.TryGetComponentData<ProjectM.EntityCategory>()

		                if (boolean8 == False)
                            goto INSN_181E36902
                        endif
		                System.Boolean local81 = boolean8 == True

		                INSN_181E36902:

		                if (boolean8 != True)
                            goto INSN_181E36B43
                        endif
		                System.Single change = statChange.Change

		                if (change <= local58)
                            goto INSN_181E36AC9
                        endif
		                System.Int32 2 = 2

		                System.Boolean boolean9 = statChange.HasFlag(2) //(StatChangeFlag flag)

		                if (boolean9 == False)
                            goto INSN_181E36AC9
                        endif

		                if (boolean9 != False)
                            goto INSN_181E36AC9
                        endif
		                ulong local85 = 0

		                System.Boolean boolean10 = statChange.HasFlag()

		                if (boolean10 != False)
                            goto INSN_181E36AC9
                        endif
		                ulong local88 = 0

		                Unity.Entities.EntityManager entityManager13 = base.EntityManager

		                System.Boolean boolean11 = EntityManagerExtensions.TryGetComponentData<ProjectM.EntityOwner>(entityManager13, local88, local85) //(EntityManager entityManager, Entity entity, T& component)

		                if (boolean11 != False)
                            goto INSN_181E369C1
                        endif

		                INSN_181E369C1:

		                Unity.Entities.EntityManager entityManager14 = base.EntityManager

		                System.Boolean boolean12 = EntityManagerExtensions.TryGetComponentData<Unity.Transforms.Translation>(entityManager14, statChangeEntity, local85) //(EntityManager entityManager, Entity entity, T& component)

		                if (boolean12 != False)
                            goto INSN_181E36A2E
                        endif

		                Unity.Entities.EntityManager entityManager15 = base.EntityManager

		                Unity.Transforms.Translation componentData5 = this.GetComponentData<Unity.Transforms.Translation>()
		                  = componentData5.

		                INSN_181E36A2E:

		                Unity.Entities.EntityManager entityManager16 = base.EntityManager

		                Unity.Entities.Entity scrollingCombatTextEventPrefab = this.ScrollingCombatTextEventPrefab

		                Unity.Entities.Entity entity = ProjectM.ScrollingCombatTextMessage.Create()

		                INSN_181E36AC9:
		                return

		                INSN_181E36B43:

		                Unity.Entities.EntityManager entityManager17 = base.EntityManager

		                System.Boolean boolean13 = EntityManagerExtensions.TryGetComponentData<Unity.Transforms.Translation>()

		                if (boolean13 != False)
                            goto INSN_181E36BB1
                        endif

		                Unity.Entities.EntityManager entityManager18 = base.EntityManager

		                Unity.Transforms.Translation componentData6 = this.GetComponentData<Unity.Transforms.Translation>()
		                  = componentData6.

		                INSN_181E36BB1:

		                Unity.Entities.EntityManager entityManager19 = base.EntityManager

		                System.Boolean boolean14 = EntityManagerExtensions.TryGetComponentData<ProjectM.EntityOwner>()

		                if (boolean14 != False)
                            goto INSN_181E36C04
                        endif

		                INSN_181E36C04:

		                Unity.Entities.EntityManager entityManager20 = base.EntityManager

		                if (constant127 != 0)
                            goto INSN_181E36CC3
                        endif
		                ulong local120 = 0

		                Unity.Entities.Entity scrollingCombatTextEventPrefab2 = this.ScrollingCombatTextEventPrefab

		                if ( != local6)
                            goto INSN_181E36CB4
                        endif

		                if (constant122 != 0)
                            goto INSN_181E36CA5
                        endif

		                INSN_181E36CA5:

		                INSN_181E36CB4:

		                INSN_181E36CC3:

		                Unity.Entities.Entity scrollingCombatTextEventPrefab3 = this.ScrollingCombatTextEventPrefab

		                INSN_181E36D33:

		                System.Single single2 = Unity.Mathematics.math.min()

		                System.Boolean boolean15 = statChange.HasFlag()

		                if (boolean15 == False)
                            goto INSN_181E36D83
                        endif

		                INSN_181E36D83:

		                if (constant132 >= constant123)
                            goto INSN_181E36DFC
                        endif

		                if (local6 == 0)
                            goto INSN_181E36DFC
                        endif
		                ulong local132 = 0

		                Unity.Entities.EntityManager entityManager21 = base.EntityManager

		                System.Boolean boolean16 = .HasComponent<ProjectM.PlayerCharacter>(local132) //(Entity entity)

		                if (boolean16 != False)
                            goto INSN_181E36E0D
                        endif

		                INSN_181E36DFC:

		                INSN_181E36E0D:

		                System.Boolean boolean17 = statChange.HasFlag()

		                if (boolean17 == False)
                            goto INSN_181E36E2E
                        endif

		                INSN_181E36E2E:

		                System.Boolean boolean18 = statChange.HasFlag()

		                if (boolean18 != False)
                            goto INSN_181E36E5E
                        endif

		                INSN_181E36E5E:

		                [instruction error - managed method being called is null]

		                if (boolean18 != False)
                            goto INSN_181E36E73
                        endif

		                if (constant132 <= constant144)
                            goto INSN_181E36E77
                        endif

		                INSN_181E36E73:

		                INSN_181E36E77:

		                [instruction error - managed method being called is null]

		                if (boolean18 != False)
                            goto INSN_181E36E8C
                        endif

		                if (constant123 <= constant144)
                            goto INSN_181E36E90
                        endif

		                INSN_181E36E8C:
		                ulong local144 = 0

		                INSN_181E36E90:

		                if (constant123 <= constant132)
                            goto INSN_181E36EC6
                        endif

		                if (constant123 == constant132)
                            goto INSN_181E36EC6
                        endif

		                System.Single single3 = Unity.Mathematics.math.min()

		                INSN_181E36EC6:

		                if (constant132 <= constant123)
                            goto INSN_181E36F06
                        endif

		                if (constant132 == constant123)
                            goto INSN_181E36F06
                        endif

		                System.Boolean boolean19 = statChange.HasFlag()

		                if (boolean19 == False)
                            goto INSN_181E36F06
                        endif
		                ulong local150 = 0

		                System.Single single4 = Unity.Mathematics.math.min()

		                INSN_181E36F06:
		                ulong local152 = 0

		                Unity.Entities.EntityManager entityManager22 = base.EntityManager

		                System.Boolean boolean20 = EntityManagerExtensions.TryGetComponentData<ProjectM.EntityOwner>(entityManager22, local152, local150) //(EntityManager entityManager, Entity entity, T& component)

		                if (boolean20 != False)
                            goto INSN_181E36F71
                        endif

		                INSN_181E36F71:
		                ulong local157 = 0

		                Unity.Entities.EntityManager entityManager23 = base.EntityManager

		                System.Boolean boolean21 = EntityManagerExtensions.TryGetComponentData<ProjectM.EntityCreator>(entityManager23, local157, local150) //(EntityManager entityManager, Entity entity, T& component)

		                if (boolean21 != False)
                            goto INSN_181E37019
                        endif
		                ulong local162 = 0

		                [instruction error - managed method being called is null]
		                  = boolean21.

		                INSN_181E37019:
		                ulong local163 = 0

		                Unity.Entities.EntityManager entityManager24 = base.EntityManager

		                System.Boolean boolean22 = EntityManagerExtensions.TryGetComponentData<ProjectM.UnitStats>(entityManager24, local163, local162) //(EntityManager entityManager, Entity entity, T& component)
		                ulong local166 = 0
		                ulong local167 = 0

		                Unity.Entities.EntityManager entityManager25 = base.EntityManager

		                System.Boolean boolean23 = EntityManagerExtensions.TryGetComponentData<ProjectM.RagdollForceSource>(entityManager25, local166, local162) //(EntityManager entityManager, Entity entity, T& component)

		                if (boolean23 == False)
                            goto INSN_181E370E8
                        endif

		                System.Boolean boolean24 = entityManager25.TryGetValue(boolean23, local162) //(TKey key, TValue& item)

		                if (boolean24 == False)
                            goto INSN_181E370E8
                        endif
		                ulong local172 = 0

		                Unity.Entities.EntityManager entityManager26 = base.EntityManager

		                System.Boolean boolean25 = EntityManagerExtensions.TryGetComponentData<ProjectM.RagdollSourceSetting>(entityManager26, local172, local162) //(EntityManager entityManager, Entity entity, T& component)

		                INSN_181E370E8:

		                System.Boolean boolean26 = base.HasComponent<ProjectM.CastleBuilding.CastleHeart>(local172) //(Entity entity)

		                if (boolean26 != False)
                            goto INSN_181E37202
                        endif

		                Unity.Entities.EntityManager entityManager27 = base.EntityManager

		                ProjectM.StatChangeSystem.KillEntity()

		                INSN_181E37202:

		                if (constant123 <= constant132)
                            goto INSN_181E3738A
                        endif

		                Unity.Entities.EntityManager entityManager28 = base.EntityManager
		                System.Int64 local183 = 2
		                Unity.Entities.ComponentType[] local184 = new Unity.Entities.ComponentType[2]

		                Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.DamageTakenEvent>()
		                local184[0] = componentType

		                Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityOwner>()
		                local184[1] = componentType2

		                Unity.Entities.Entity entity2 = .CreateEntity(local184) //(ComponentType[] types)

		                Unity.Entities.EntityManager entityManager29 = base.EntityManager
		                System.Int32 16 = 16

		                System.Boolean boolean27 = statChange.HasFlag(16) //(StatChangeFlag flag)
		                ulong local194 = 0
		                System.Int32 32 = 32

		                System.Boolean boolean28 = statChange.HasFlag(32) //(StatChangeFlag flag)

		                .SetComponentData<ProjectM.DamageTakenEvent>(entity2, local194) //(Entity entity, T componentData)



	Generated Pseudocode:

	Declaring Type: ProjectM.StatChangeSystem
	System.Void FetchResourceYieldFactor(ProjectM.StatChangeEvent statChange, ProjectM.UnitStats& unitStats, System.Single& resourceFactorMaterial)



	Generated Pseudocode:

	Declaring Type: ProjectM.StatChangeSystem
	static System.Void KillEntity(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity, Unity.Entities.Entity killer, System.Double currentTime, System.Boolean killImmortals)

		ProjectM.Health componentData = .GetComponentData<ProjectM.Health>(entity) //(Entity entity)
		ProjectM.ModifiableFloat maxHealth = componentData.MaxHealth

		ProjectM.HealthConstants componentData2 = .GetComponentData<ProjectM.HealthConstants>(entity) //(Entity entity)
		ulong local8 = 0
		ulong local9 = 0
		ulong local11 = 0

		ProjectM.StatChangeSystem.KillEntity()

		local8.SetComponentData<ProjectM.Health>(entity, local11) //(Entity entity, T componentData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.StatChangeSystem
	static System.Void KillOrDestroyEntity(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity, Unity.Entities.Entity killer, Unity.Entities.Entity killerSource, System.Double currentTime, System.Boolean killImmortals)

		System.Boolean boolean = .HasComponent<ProjectM.Health>(entity) //(Entity entity)

		if (boolean == False)

		    System.Boolean boolean2 = .HasComponent<ProjectM.Dead>(entity) //(Entity entity)

		    if (boolean2 != False)
                goto INSN_181E39624
            endif
		    ulong local8 = 0
		    ulong local9 = 0

		    [instruction error - managed method being called is null]
		    ulong local10 = 0

		    ProjectM.DeathUtilities.Kill()
		else

		    ProjectM.Health componentData = .GetComponentData<ProjectM.Health>(entity) //(Entity entity)

		    ProjectM.HealthConstants componentData2 = .GetComponentData<ProjectM.HealthConstants>(entity) //(Entity entity)
		    ulong local14 = 0
		    ulong local15 = 0
		    ulong local16 = 0

		    ProjectM.StatChangeSystem.KillEntity()

		    local14.SetComponentData<ProjectM.Health>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.StatChangeSystem
	static System.Void KillEntity(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity, Unity.Entities.Entity killer, ProjectM.Health& health, ProjectM.HealthConstants& healthConstants, System.Double currentTime, Unity.Entities.Entity spellSource, ProjectM.RagdollSourceSetting ragdollSettings, System.Single forceModifier, System.Boolean killImmortals)
		ulong local11 = 0

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.Immortal>()

		if (boolean != False)
		endif
        
		ulong local13 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (boolean == False)
            goto INSN_181E390D4
        endif

		System.Boolean boolean2 = local13.HasComponent<ProjectM.Hybrid.DeathRagdollForce>(entity) //(Entity entity)

		if (boolean2 == False)
            goto INSN_181E390D4
        endif
		ulong local17 = 0

		if (boolean2 == False)
            goto INSN_181E38C43
        endif

		System.Boolean boolean3 = EntityManagerExtensions.TryGetComponentData<Unity.Transforms.Translation>()

		if (boolean3 == False)
            goto INSN_181E38C43
        endif

		System.Boolean boolean4 = EntityManagerExtensions.TryGetComponentData<Unity.Transforms.Translation>()

		if (boolean4 == False)
            goto INSN_181E38C43
        endif
		ulong local20 = 0

		Unity.Mathematics.float3 float3 = Unity.Mathematics.math.normalizesafe()
		System.Single single = float3.z

		INSN_181E38C43:

		if (single == 0)
            goto INSN_181E38D7E
        endif

		System.Boolean boolean5 = EntityManagerExtensions.TryGetComponentData<Unity.Transforms.Rotation>()

		if (boolean5 == False)
            goto INSN_181E38D7E
        endif

		[instruction error - managed method being called is null]
		ulong local28 = 0
		  = boolean5.

		Unity.Mathematics.float3 float32 = Unity.Mathematics.math.normalizesafe()
		System.Single single2 = float32.z

		INSN_181E38D7E:

		if (single2 == 0)
            goto INSN_181E38EC4
        endif

		System.Boolean boolean6 = EntityManagerExtensions.TryGetComponentData<Unity.Transforms.Rotation>()

		if (boolean6 == False)
            goto INSN_181E38EC4
        endif

		[instruction error - managed method being called is null]
		ulong local35 = 0
		  = boolean6.

		Unity.Mathematics.float3 float33 = Unity.Mathematics.math.normalizesafe()
		System.Single single3 = float33.z

		INSN_181E38EC4:

		if (single3 == 0)
            goto INSN_181E38FED
        endif

		System.Boolean boolean7 = EntityManagerExtensions.TryGetComponentData<Unity.Transforms.Translation>()

		if (boolean7 == False)
            goto INSN_181E38FED
        endif

		System.Boolean boolean8 = EntityManagerExtensions.TryGetComponentData<Unity.Transforms.Translation>()

		if (boolean8 == False)
            goto INSN_181E38FED
        endif
		ulong local41 = 0

		Unity.Mathematics.float3 float34 = Unity.Mathematics.math.normalizesafe()
		System.Single single4 = float34.z

		INSN_181E38FED:

		ProjectM.Hybrid.DeathRagdollForce componentData = local35.GetComponentData<ProjectM.Hybrid.DeathRagdollForce>()
		ulong local46 = 0

		Unity.Mathematics.float3 float35 = Unity.Mathematics.math.normalizesafe()
		System.Single single5 = float35.z
		single5 = single4

		local35.SetComponentData<ProjectM.Hybrid.DeathRagdollForce>()

		INSN_181E390D4:
		health.IsDead = True

		System.Boolean boolean9 = local35.HasComponent<ProjectM.Dead>(entity) //(Entity entity)

		if (boolean9 != False)
            goto INSN_181E3923C
        endif

		System.Boolean boolean10 = local35.HasComponent<ProjectM.RespawnCharacter>(entity) //(Entity entity)

		if (boolean10 == False)
            goto INSN_181E391B0
        endif

		ProjectM.RespawnCharacter componentData2 = local35.GetComponentData<ProjectM.RespawnCharacter>(entity) //(Entity entity)
		ulong local55 = 0

		System.DateTime utcNow = System.DateTime.UtcNow

		System.Int64 int64 = local55.ToBinary()

		local55.SetComponentData<ProjectM.RespawnCharacter>()

		INSN_181E391B0:
		  = int64.
		System.Boolean local60 =  == local11

		ProjectM.DeathUtilities.Kill()

		INSN_181E3923C:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.StatChangeSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.StatChangeSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate jobRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate()
		ulong local4 = 0

		jobRunWithoutJobSystemDelegate..ctor(local4, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.StatChangeSystem/ProjectM.<>c__DisplayClass_MergeStatChanges.s_RunWithoutJobSystemDelegateFieldNoBurst = jobRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.StatChangeSystem/ProjectM.<>c__DisplayClass_MergeStatChanges.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate jobRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.StatChangeSystem/ProjectM.<>c__DisplayClass_MergeStatChanges.s_RunWithoutJobSystemDelegateFieldNoBurst = jobRunWithoutJobSystemDelegate2
		ulong local8 = 0
		ulong local9 = 0
		System.Int32 constant22 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("MergeStatChanges", {'constant22' (constant value of type System.UInt16)}, local8, local9) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>MergeStatChanges_profilerMarker = intPtr
		System.Int64 local11 = 1
		Unity.Entities.EntityQueryDesc[] local12 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local12[0] = entityQueryDesc
		System.Int64 local15 = 1
		Unity.Entities.ComponentType[] local16 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.StatChangeListener>()
		local16[0] = componentType
		entityQueryDesc.All = local16

		[instruction error - managed method being called is null]
		this.<>ApplyStatChanges_LambdaJob1_entityQuery = constant41
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local21 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local21, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.StatChangeSystem/ProjectM.<>c__DisplayClass_ApplyStatChanges_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.StatChangeSystem/ProjectM.<>c__DisplayClass_ApplyStatChanges_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.StatChangeSystem/ProjectM.<>c__DisplayClass_ApplyStatChanges_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local25 = 0
		ulong local26 = 0
		System.Int32 constant51 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("ApplyStatChanges_LambdaJob1", {'constant51' (constant value of type System.UInt16)}, local25, local26) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>ApplyStatChanges_LambdaJob1_profilerMarker = intPtr2
		System.Int64 local28 = 1
		Unity.Entities.ComponentType[] local29 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ServerTime>()
		local29[0] = componentType2

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_ServerTime_23 = constant60
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StatChangeSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForApplyStatChanges_LambdaJob1_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.StatChangeListener>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StatChangeSystem
	static System.Void Initialize$<>c__DisplayClass_MergeStatChanges_RunWithoutJobSystem_000010FA$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.StatChangeSystem
	static System.Void Initialize$<>c__DisplayClass_ApplyStatChanges_LambdaJob1_RunWithoutJobSystem_00001101$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


