Type: MoodSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.MoodSystem
	System.Void OnCreate()
		ProjectM.Presentation.BlendedMood blendedMood = new ProjectM.Presentation.BlendedMood()

		blendedMood..ctor()
		this._BlendedMoodCurrent = blendedMood
		ProjectM.Presentation.BlendedMood blendedMood2 = new ProjectM.Presentation.BlendedMood()

		blendedMood2..ctor()
		this._BlendedMoodTarget = blendedMood2

		Unity.Entities.World world = base.World

		ProjectM.Terrain.TerrainManager existingSystem = world.GetExistingSystem<ProjectM.Terrain.TerrainManager>()
		this._TerrainManager = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.Tiles.TileModelSpatialLookupMap existingSystem2 = world2.GetExistingSystem<ProjectM.Tiles.TileModelSpatialLookupMap>()
		this._TileModelSpatialLookupMap = existingSystem2

		Unity.Entities.World world3 = base.World

		ProjectM.PrefabCollectionSystem existingSystem3 = world3.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem3
		System.Int64 local14 = 2
		Unity.Entities.ComponentType[] local15 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Presentation.MoodAssetRef>()
		local15[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.Exclude<ProjectM.Presentation.MoodIndex>()
		local15[1] = componentType2

		[instruction error - managed method being called is null]
		this._NewMoodVolumesQuery = constant37
		System.Collections.Generic.List`1<ProjectM.MoodSetting> list = new System.Collections.Generic.List`1<ProjectM.MoodSetting>()
		System.Int64 local20 = 20

		list..ctor(local20) //(Int32 capacity)
		this._RegisteredMoods = list
		ulong local21 = 0
		System.Int32 4 = 4

		..ctor(4) //(Allocator allocator)
		this._MoodImportance = local21
		System.Action`1<UnityEngine.Rendering.VolumeStack> onBlendMoods = UnityEngine.Rendering.VolumeManager.OnBlendMoods
		System.Action`1<UnityEngine.Rendering.VolumeStack> action = new System.Action`1<UnityEngine.Rendering.VolumeStack>()

		action..ctor(this, {'OnBlendMoods' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		System.Delegate delegate = System.Delegate.Combine(onBlendMoods, action) //(Delegate a, Delegate b)
		ulong local26 = 0

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_182D5FB4A
            endif
		endif
        
		 += 16
		UnityEngine.Rendering.VolumeManager.s_Instance = local26
		return
		throw new System.NullReferenceException()

		INSN_182D5FB4A:



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.MoodSystem
	System.Void OnDestroy()
		System.Action`1<UnityEngine.Rendering.VolumeStack> onBlendMoods = UnityEngine.Rendering.VolumeManager.OnBlendMoods
		System.Action`1<UnityEngine.Rendering.VolumeStack> action = new System.Action`1<UnityEngine.Rendering.VolumeStack>()

		action..ctor(this, {'OnBlendMoods' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		System.Delegate delegate = System.Delegate.Remove(onBlendMoods, action) //(Delegate source, Delegate value)
		ulong local5 = 0

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_182D5FC7A
            endif
		endif
        
		 += 16
		UnityEngine.Rendering.VolumeManager.s_Instance = local5

		.Dispose()
		return

		INSN_182D5FC7A:



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.MoodSystem
	System.Void OnUpdate()
		ulong local1 = 0

		System.Boolean boolean = base.HasSingleton<ProjectM.DayNightCycle>()

		if (boolean != False)

		    System.Boolean boolean2 = base.HasSingleton<ProjectM.CameraTarget>()

		    if (boolean2 != False)
		        ProjectM.Presentation.MoodManagerComponent instance = ProjectM.Presentation.MoodManagerComponent.Instance
		        ulong local10 = 0

		        System.Boolean boolean3 = UnityEngine.Object.op_Equality(instance, local10) //(Object x, Object y)

		        if (boolean3 == False)

		            System.Boolean isEmptyIgnoreFilter = .IsEmptyIgnoreFilter

		            if (isEmptyIgnoreFilter == False)

		                Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()

		                ..ctor()
		                ulong local18 = 0

		                Unity.Entities.EntityManager entityManager = base.EntityManager

		                ProjectM.Presentation.MoodAssetRef componentData = Unity.Entities.EntityManagerManagedComponentExtensions.GetComponentData<ProjectM.Presentation.MoodAssetRef>(entityManager, local18) //(EntityManager manager, Entity entity)
		                System.Collections.Generic.List`1<ProjectM.MoodSetting> _RegisteredMoods = this._RegisteredMoods
		                ProjectM.MoodSetting mood = componentData.Mood

		                System.Int32 int32 = _RegisteredMoods.IndexOf(mood) //(T item)

		                if (int32 == -1)
		                    System.Collections.Generic.List`1<ProjectM.MoodSetting> _RegisteredMoods2 = this._RegisteredMoods

		                    _RegisteredMoods2.Add(mood) //(T item)

		                    .Add()
		                    System.Collections.Generic.List`1<ProjectM.MoodSetting> _RegisteredMoods3 = this._RegisteredMoods
		                endif
                        
		                local1 += 1
		                local1 += 8
		                int32.m_value = int32
		                local1 += 4

		                Unity.Entities.EntityManager entityManager2 = base.EntityManager

		                .AddComponentData<ProjectM.Presentation.MoodIndex>()
		                throw new System.MissingMethodException()
		                throw new System.MissingMethodException()
		            endif
                    

		            ProjectM.CameraTarget singleton = .GetSingleton<ProjectM.CameraTarget>()

		            System.Boolean boolean4 = base.HasComponent<Unity.Transforms.Translation>()

		            if (boolean4 == False)
                        goto INSN_182D608D1
                    endif

		            Unity.Transforms.Translation component = base.GetComponent<Unity.Transforms.Translation>()
		            ProjectM.Terrain.TerrainManager _TerrainManager = this._TerrainManager
		              = component.
		              = component.
		            ProjectM.Presentation.MoodManagerComponent instance2 = ProjectM.Presentation.MoodManagerComponent.Instance

		            ProjectM.Terrain.TerrainChunk terrainChunk = ProjectM.Terrain.TerrainChunk.FromPosition()
		            ulong local39 = 0

		            ProjectM.Terrain.TerrainChunkLookup chunksAndComplete = .GetChunksAndComplete()

		            System.Boolean boolean5 = .TryGetCoreChunk(terrainChunk, local39) //(TerrainChunk coordinate, Entity& terrainChunkEntity)

		            if (boolean5 == False)
                        goto INSN_182D60258
                    endif
		            ulong local43 = 0

		            Unity.Entities.EntityManager entityManager3 = _TerrainManager.EntityManager

		            System.Boolean boolean6 = _TerrainManager.HasComponent<ProjectM.ChunkMood>(local43) //(Entity entity)

		            if (boolean6 == False)
                        goto INSN_182D60258
                    endif
		            ulong local46 = 0

		            Unity.Entities.EntityManager entityManager4 = _TerrainManager.EntityManager

		            ProjectM.ChunkMood componentData2 = Unity.Entities.EntityManagerManagedComponentExtensions.GetComponentData<ProjectM.ChunkMood>(entityManager4, local46) //(EntityManager manager, Entity entity)
		            ProjectM.MoodSetting moodSetting = componentData2.MoodSetting
		            ulong local51 = 0

		            System.Boolean boolean7 = UnityEngine.Object.op_Inequality(moodSetting, local51) //(Object x, Object y)

		            if (boolean7 != False)
                        goto INSN_182D602CA
                    endif

		            INSN_182D60258:
		            ProjectM.MoodSetting default = instance2.Default

		            [instruction error - managed method being called is null]

		            if (default == 0)
                        goto INSN_182D60294
                    endif
		            this._Data.HasValue = local1

		            INSN_182D60294:
		            ProjectM.MoodSetting default2 = instance2.Default
		            ulong local58 = 0

		            System.Boolean boolean8 = UnityEngine.Object.op_Equality(default2, local58) //(Object x, Object y)

		            if (boolean8 != False)
                        goto INSN_182D60894
                    endif

		            INSN_182D602CA:

		            System.Boolean boolean9 = base.HasSingleton<ProjectM.Network.LocalControlled>()

		            if (boolean9 == False)
                        goto INSN_182D602F6
                    endif

		            Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		            INSN_182D602F6:

		            Unity.Entities.EntityManager entityManager5 = base.EntityManager

		            System.Boolean boolean10 = .HasComponent<ProjectM.CanFly>(local1) //(Entity entity)

		            if (boolean10 == False)
                        goto INSN_182D60370
                    endif

		            Unity.Entities.EntityManager entityManager6 = base.EntityManager

		            ProjectM.CanFly componentData3 = this.GetComponentData<ProjectM.CanFly>()

		            System.Boolean boolean11 = ProjectM.ModifiableBool.op_Implicit()
		            System.Int64 local73 = 1

		            INSN_182D60370:

		            Unity.Entities.EntityManager entityManager7 = base.EntityManager

		            System.Boolean boolean12 = .HasComponent<ProjectM.AttachedBuffer>(local1) //(Entity entity)

		            if (boolean12 == False)
                        goto INSN_182D6044E
                    endif

		            Unity.Entities.EntityManager entityManager8 = base.EntityManager

		            Unity.Entities.DynamicBuffer`1<ProjectM.AttachedBuffer> buffer = this.GetBuffer<ProjectM.AttachedBuffer>()

		            System.Int32 length = this.Length

		            if (length <= 0)
                        goto INSN_182D6044E
                    endif
		            ulong local81 = 0

		            Unity.Entities.EntityManager entityManager9 = base.EntityManager

		            T item = this.Item
		              = .

		            System.Boolean boolean13 = .HasComponent<ProjectM.FadeOutFlyMoodBuff>()

		            if (boolean13 != False)
                        goto INSN_182D6044B
                    endif
		            local1 += 1

		            System.Int32 length2 = .Length

		            INSN_182D6044B:
		            System.Int64 local86 = 1

		            INSN_182D6044E:

		            this.GetLocalVolumeMood()

		            this.PlayIndoorMusic()

		            if ( == local1)
                        goto INSN_182D6052A
                    endif
		            System.Single single = this._Data.LastPosition.z

		            INSN_182D6052A:

		            ProjectM.DayNightCycle singleton2 = this.GetSingleton<ProjectM.DayNightCycle>()

		            if (local73 != 0)
                        goto INSN_182D60623
                    endif

		            INSN_182D60623:

		            if (local86 != 0)
                        goto INSN_182D60648
                    endif
		            System.Single flyModeMaxWeight = instance2.FlyModeMaxWeight

		            INSN_182D60648:
		            System.Single flyModeMoodWeight = this._Data.FlyModeMoodWeight

		            Unity.Core.TimeData time = base.Time
		            System.Single deltaTime = time.DeltaTime

		            System.Single single2 = UnityEngine.Mathf.MoveTowards(flyModeMoodWeight, flyModeMaxWeight, deltaTime) //(Single current, Single target, Single maxDelta)
		            ProjectM.Presentation.MoodSystem/Data _Data = this._Data
		            this._Data.FlyModeMoodWeight = single2

		            System.Boolean boolean14 = UnityEngine.Object.op_Equality()
		            ProjectM.MoodSetting targetChunkMood = this._Data.TargetChunkMood
		            ulong local114 = 0

		            System.Boolean boolean15 = UnityEngine.Object.op_Inequality(targetChunkMood, local114) //(Object x, Object y)

		            if (boolean15 != False)
                        goto INSN_182D6073F
                    endif

		            System.Boolean boolean16 = UnityEngine.Object.op_Inequality()

		            if (boolean16 == False)
                        goto INSN_182D607A6
                    endif

		            INSN_182D6073F:

		            Unity.Core.TimeData time2 = base.Time
		            System.Single local122 = local121 / 3

		            if (local122 >= 1)
                        goto INSN_182D60799
                    endif

		            INSN_182D60799:

		            INSN_182D607A6:
		            ulong local125 = 0
		              = time2.
		            this._Data = constant153
		              = time2.
		            this._Data = flyModeMaxWeight
		              = time2.
		            this._Data = constant153
		              = time2.
		            this._Data = flyModeMaxWeight
		              = time2.
		            this._Data = constant153
		              = time2.
		            this._Data = flyModeMaxWeight
		            this._Data = constant153
		              = time2.
		            local125. = constant153
		              = time2.
		            local125.m_value = constant154
		              = time2.
		            local125. = constant153
		              = time2.
		            local125. = constant154
		              = time2.
		              = time2.
		            local125. = constant153
		            local125. = constant154
		            local125. = time2
		            return

		            INSN_182D60894:

		            System.String string = System.String.Format()

		            UnityEngine.Debug.Log(string) //(Object message)

		            INSN_182D608D1:
		        endif
                
		    endif
            
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.MoodSystem
	System.Void PlayIndoorMusic(Unity.Entities.Entity entity, System.Boolean isIndoor)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0

		if (isIndoor != False)
		    Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[1]

		    Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.IndoorMusic>()
		    local5[0] = componentType

		    [instruction error - managed method being called is null]

		    Unity.Collections.NativeArray`1<ProjectM.IndoorMusic> nativeArray = .ToComponentDataArray<ProjectM.IndoorMusic>()

		    if ( > 0)

		        Unity.Core.TimeData time = base.Time

		        System.Boolean isEmpty = .IsEmpty

		        if (isEmpty != False)
		            ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		            Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = _PrefabCollectionSystem._PrefabGuidToEntityMap

		            [instruction error - managed method being called is null]

		            System.Boolean boolean = .TryGetValue(_PrefabCollectionSystem, local4) //(TKey key, TValue& item)

		            if (boolean != False)

		                Unity.Entities.EntityManager entityManager = base.EntityManager

		                ProjectM.SequenceState sequenceState = ProjectM.SequenceUtility.PlaySequence(entityManager, entity, local4, local4) //(EntityManager entityManager, Entity targetEntity, Entity sequencePrefab, Entity secondaryTargetEntity)
		                this._IndoorMusicSequenceState = sequenceState
		            endif
                    
		            throw new System.MissingMethodException()

		            if (constant32 != 0)
                        goto INSN_182D60BD1
                    endif

		            if (local24 == 0)
                        goto INSN_182D60B57
                    endif
		            System.UInt32 local26 = local24 - 1

		            if ( == 245)
                        goto INSN_182D60BA2
                    endif
		        endif
                

		        Unity.Core.TimeData time2 = base.Time

		        if ( <= 245)
                    goto INSN_182D60BA2
                endif

		        System.Boolean isEmpty2 = .IsEmpty

		        if (isEmpty2 != False)
                    goto INSN_182D60BA2
                endif

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager

		        ProjectM.Shared.DestroyUtility.Destroy()
		        ulong local35 = 0

		        [instruction error - managed method being called is null]
		        this._IndoorMusicSequenceState = entityManager2

		        INSN_182D60BA2:
		        return
		        throw new System.NullReferenceException()

		        INSN_182D60BD1:
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.MoodSystem
	System.Void GetLocalVolumeMood(Unity.Mathematics.float3 lookAtPosition, ProjectM.Presentation.MoodManagerComponent moodManager, System.Boolean ignoreIndoor, System.Single& indoorWeight, ProjectM.MoodSetting& mood1, ProjectM.MoodSetting& mood2, System.Single& weight1, System.Single& weight2, System.Boolean& isIndoor)
		. = 18446744073709551614
		System.Int32 104 = 104
		System.Int32 104 = 104
		ulong local12 = 0
		System.Single single = lookAtPosition.z

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloor> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.CastleBuilding.CastleFloor>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TilePosition> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.TilePosition>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileData> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.TileData>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		ProjectM.Tiles.TileModelSpatialLookupMap _TileModelSpatialLookupMap = this._TileModelSpatialLookupMap

		ProjectM.Tiles.SpatialLookupParams lookupParamsAndComplete = .GetLookupParamsAndComplete(_TileModelSpatialLookupMap) //(ComponentSystemBase system)
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileBounds> boundsType = lookupParamsAndComplete.BoundsType
		Unity.Entities.LookupCache m_Cache4 = lookupParamsAndComplete.BoundsType.m_Cache
		Unity.Entities.ComponentDataFromEntity`1<Unity.Entities.DestroyTag> destroyType = lookupParamsAndComplete.DestroyType
		Unity.Entities.LookupCache m_Cache5 = lookupParamsAndComplete.DestroyType.m_Cache

		System.Boolean isIndoor = this.IsIndoor()

		Unity.Core.TimeData time = base.Time

		System.Single single2 = UnityEngine.Mathf.MoveTowards()
		ulong local43 = 0

		if (single2 > local43)

		    if (ignoreIndoor == False)
		        return
		    endif
            

		    Unity.Collections.NativeArray`1<T> nativeArray = .AsArray()
		    ulong local48 = 0
		    System.Int32 3 = 3

		    ..ctor(3) //(Allocator allocator)

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		    System.Int32 104 = 104

		    .ScheduleTimeInitialize()

		    base.CompleteDependency()
		    Unity.Entities.EntityQuery <>GetLocalVolumeMood_LambdaJob0_entityQuery = this.<>GetLocalVolumeMood_LambdaJob0_entityQuery
		    ulong local55 = 0

		    System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		    if (jobCompilerEnabled == False)
                goto INSN_182D5DB9E
            endif
		     += 8

		    INSN_182D5DB9E:
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Presentation.MoodSystem/ProjectM.Presentation.<>c__DisplayClass_GetLocalVolumeMood_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		    Unity.Profiling.ProfilerMarker <>GetLocalVolumeMood_LambdaJob0_profilerMarker = this.<>GetLocalVolumeMood_LambdaJob0_profilerMarker

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Presentation.MoodSystem/ProjectM.Presentation.<>c__DisplayClass_GetLocalVolumeMood_LambdaJob0>()
		    System.Int64 local61 = 1
		    System.Int32 1 = 1

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (constant66 != 0)
                goto INSN_182D5DF10
            endif

		    if (local61 == 0)
                goto INSN_182D5DC2E
            endif
		    System.UInt32 local64 = local61 - 1

		    INSN_182D5DC2E:

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]
		    System.Int32 104 = 104

		    .ScheduleTimeInitialize()

		    .CompleteDependency()
		    ulong local70 = 0

		    System.Boolean jobCompilerEnabled2 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		    if (jobCompilerEnabled2 == False)
                goto INSN_182D5DCAC
            endif
		     += 8

		    INSN_182D5DCAC:
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.Presentation.MoodSystem/ProjectM.Presentation.<>c__DisplayClass_GetLocalVolumeMood_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Presentation.MoodSystem/ProjectM.Presentation.<>c__DisplayClass_GetLocalVolumeMood_LambdaJob1>()
		    ulong local75 = 0
		    System.Int32 1 = 1

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (constant84 != 0)
                goto INSN_182D5DF1B
            endif

		    [instruction error - managed method being called is null]

		    Unity.Collections.NativeSortExtension.Sort<ProjectM.Presentation.MoodSystem/LocalMood>(local48) //(NativeList`1 list)

		    System.Int32 length = .Length

		    if (length <= 0)
                goto INSN_182D5DEA4
            endif

		    T item = .Item
		      = .
		    ulong local84 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		      = local75.

		    System.Int32 length2 = .Length

		    if (length2 <= 1)
                goto INSN_182D5DEA4
            endif

		    T item2 = .Item
		      = .

		    if (constant108 != local74)
                goto INSN_182D5DEBD
            endif
		     += 1

		    System.Int32 length3 = .Length

		    INSN_182D5DEA4:

		    .Dispose()

		    INSN_182D5DEBD:
		    throw new System.NullReferenceException()

		    INSN_182D5DF10:

		    INSN_182D5DF1B:



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.MoodSystem
	static System.Void BlendInternalMood(UnityEngine.Rendering.VolumeStack stack, ProjectM.Presentation.BlendedMood blendedMood, ProjectM.MoodSetting mood, ProjectM.DayNightCycle& dayNightCycle)

		ProjectM.Presentation.MoodSystem/MoodProfileState volumeProfilesAndWeightFromMoodAndTimeOfDay = ProjectM.Presentation.MoodSystem.GetVolumeProfilesAndWeightFromMoodAndTimeOfDay()
		UnityEngine.Rendering.VolumeProfile volumeProfile2 = volumeProfilesAndWeightFromMoodAndTimeOfDay.VolumeProfile2

		blendedMood.Reset()

		System.Boolean boolean = UnityEngine.Object.op_Equality()

		if (boolean == False)

		    blendedMood.SetDefaultProfile()
		    ulong local13 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality()
		    ulong local16 = 0

		    if (boolean2 != False)

		        blendedMood.BlendProfiles(stack, local13, 1) //(VolumeStack stack, List`1 components, Single interpFactor)
		    endif
            
		    ulong local18 = 0

		    System.Boolean boolean3 = UnityEngine.Object.op_Inequality(volumeProfile2, local18) //(Object x, Object y)

		    if (boolean3 == False)
                goto INSN_182D5D65D
            endif

		    blendedMood.BlendProfiles()

		    INSN_182D5D65D:

		    System.Boolean boolean4 = UnityEngine.Object.op_Inequality()

		    if (boolean4 == False)
                goto INSN_182D5D6AF
            endif

		    blendedMood.BlendProfiles()

		    INSN_182D5D6AF:
		    return
		endif
        

		System.String string = System.String.Format("Volume profile is null in mood: {0}", mood) //(String format, Object arg0)

		UnityEngine.Debug.LogError(string) //(Object message)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.MoodSystem
	System.Void OnBlendMoods(UnityEngine.Rendering.VolumeStack stack)
		. = 18446744073709551614
		ulong local2 = 0
		Unity.Profiling.ProfilerMarker _OnBlendMoodsProfilerMarker = ProjectM.Presentation.MoodSystem._OnBlendMoodsProfilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		if ( != 0)

		    ProjectM.Presentation.MoodSystem.BlendInternalMood()
		    ProjectM.MoodSetting targetChunkMood = this._Data.TargetChunkMood
		    ulong local9 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Inequality(targetChunkMood, local9) //(Object x, Object y)

		    if (boolean != False)

		        ProjectM.Presentation.MoodSystem.BlendInternalMood()
		        ProjectM.Presentation.BlendedMood _BlendedMoodCurrent = this._BlendedMoodCurrent
		        ProjectM.Presentation.BlendedMood _BlendedMoodTarget = this._BlendedMoodTarget
		        System.Single chunkBlendValue = this._Data.ChunkBlendValue
		        System.Collections.Generic.List`1<UnityEngine.Rendering.VolumeComponent> components = _BlendedMoodTarget.Components

		        _BlendedMoodCurrent.BlendProfiles(stack, components, chunkBlendValue) //(VolumeStack stack, List`1 components, Single interpFactor)
		    endif
            
		    ProjectM.MoodSetting localMood2 = this._Data.LocalMood2
		    ulong local19 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(localMood2, local19) //(Object x, Object y)

		    if (boolean2 == False)
                goto INSN_182D5EE26
            endif

		    ProjectM.Presentation.MoodSystem.BlendInternalMood()
		    ProjectM.Presentation.BlendedMood _BlendedMoodCurrent2 = this._BlendedMoodCurrent
		    ProjectM.Presentation.BlendedMood _BlendedMoodTarget2 = this._BlendedMoodTarget
		    System.Single localMoodWeight2 = this._Data.LocalMoodWeight2
		    System.Collections.Generic.List`1<UnityEngine.Rendering.VolumeComponent> components2 = _BlendedMoodTarget2.Components

		    _BlendedMoodCurrent2.BlendProfiles(stack, components2, localMoodWeight2) //(VolumeStack stack, List`1 components, Single interpFactor)

		    INSN_182D5EE26:
		    ProjectM.MoodSetting localMood1 = this._Data.LocalMood1
		    ulong local29 = 0

		    System.Boolean boolean3 = UnityEngine.Object.op_Inequality(localMood1, local29) //(Object x, Object y)

		    if (boolean3 == False)
                goto INSN_182D5EED2
            endif

		    ProjectM.Presentation.MoodSystem.BlendInternalMood()
		    ProjectM.Presentation.BlendedMood _BlendedMoodCurrent3 = this._BlendedMoodCurrent
		    ProjectM.Presentation.BlendedMood _BlendedMoodTarget3 = this._BlendedMoodTarget
		    System.Single localMoodWeight1 = this._Data.LocalMoodWeight1
		    System.Collections.Generic.List`1<UnityEngine.Rendering.VolumeComponent> components3 = _BlendedMoodTarget3.Components

		    _BlendedMoodCurrent3.BlendProfiles(stack, components3, localMoodWeight1) //(VolumeStack stack, List`1 components, Single interpFactor)

		    INSN_182D5EED2:
		    ProjectM.MoodSetting flyModeMood = this._Data.FlyModeMood
		    ulong local39 = 0

		    System.Boolean boolean4 = UnityEngine.Object.op_Inequality(flyModeMood, local39) //(Object x, Object y)

		    if (boolean4 == False)
                goto INSN_182D5EF7E
            endif

		    ProjectM.Presentation.MoodSystem.BlendInternalMood()
		    ProjectM.Presentation.BlendedMood _BlendedMoodCurrent4 = this._BlendedMoodCurrent
		    ProjectM.Presentation.BlendedMood _BlendedMoodTarget4 = this._BlendedMoodTarget
		    System.Single flyModeMoodWeight = this._Data.FlyModeMoodWeight
		    System.Collections.Generic.List`1<UnityEngine.Rendering.VolumeComponent> components4 = _BlendedMoodTarget4.Components

		    _BlendedMoodCurrent4.BlendProfiles(stack, components4, flyModeMoodWeight) //(VolumeStack stack, List`1 components, Single interpFactor)

		    INSN_182D5EF7E:
		    ProjectM.Presentation.BlendedMood _BlendedMoodCurrent5 = this._BlendedMoodCurrent
		    System.Collections.Generic.List`1<UnityEngine.Rendering.VolumeComponent> components5 = _BlendedMoodCurrent5.Components
		    System.Int32 _size = components5._size

		    if (local2 >= _size)
                goto INSN_182D5F02E
            endif
		    ulong local50 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = components5._items
		    T t = _items[local2]

		    if ( == 0)
                goto INSN_182D5F026
            endif

		    System.Type type = t.GetType()

		    UnityEngine.Rendering.VolumeComponent component = stack.GetComponent(type) //(Type type)

		    [instruction error - managed method being called is null]

		    INSN_182D5F026:
		    local2 += 1

		    INSN_182D5F02E:
		else
		endif
        

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant85 != 0)
            goto INSN_182D5F0C3
        endif
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_182D5F0C3:



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.MoodSystem
	static System.Single SqDistanceToOOBB(Unity.Mathematics.float3 p, Unity.Mathematics.float4x4& boxLocalToWorld, Unity.Mathematics.float3 boxSize)
		System.Single single = p.y
		System.Single single2 = p.z
		Unity.Mathematics.float4 float4 = boxLocalToWorld.c1
		Unity.Mathematics.float4 float42 = boxLocalToWorld.c3
		Unity.Mathematics.float4 float43 = boxLocalToWorld.c2

		Unity.Mathematics.float4 float44 = Unity.Mathematics.math.mul()
		System.Single single3 = boxSize.z

		if (constant11 > local13)
		endif
        

		if (local13 <= )
            goto INSN_182D60F25
        endif

		INSN_182D60F25:

		if (local13 <= constant27)
            goto INSN_182D60F48
        endif

		INSN_182D60F48:

		if (constant27 <= )
            goto INSN_182D60F5F
        endif

		INSN_182D60F5F:

		if (single3 <= constant28)
            goto INSN_182D60F83
        endif

		INSN_182D60F83:

		if (constant28 <= single3)
            goto INSN_182D60F98
        endif

		INSN_182D60F98:
		return single3



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.MoodSystem
	static System.Single SqDistPointAABB(Unity.Mathematics.float3 p, Unity.Mathematics.float3 boxSize)
		System.Single single = boxSize.z
		System.Single single2 = p.z

		if ( > constant11)
		endif
        

		if (constant11 <= )
            goto INSN_182D60CE5
        endif

		INSN_182D60CE5:
		System.Single single3 = p.z

		if ( <= constant11)
            goto INSN_182D60D11
        endif

		INSN_182D60D11:

		if (constant11 <= )
            goto INSN_182D60D28
        endif

		INSN_182D60D28:

		if (single <= single3)
            goto INSN_182D60D50
        endif

		INSN_182D60D50:

		if (single3 <= single)
            goto INSN_182D60D65
        endif

		INSN_182D60D65:
		single3 = single
		return single3



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.MoodSystem
	static System.Void DistanceToExtend(System.Single axisPoint, System.Single axisSize, System.Single& sqDist)

		if (axisSize > axisPoint)
		    sqDist.m_value = axisSize
		endif
        

		if (axisPoint <= axisSize)
            goto INSN_182D5D748
        endif
		sqDist.m_value = axisPoint

		INSN_182D5D748:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.MoodSystem
	System.Boolean IsIndoor(Unity.Mathematics.float3 playerPosition, ProjectM.Tiles.SpatialLookupParams spatialLookupParams, Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloor> getCastleFloor, Unity.Entities.ComponentDataFromEntity`1<ProjectM.TilePosition> getTilePosition, Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileData> getTileData)
		ulong local9 = 0
		ulong local10 = 0
		System.Single single = playerPosition.z
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileBounds> boundsType = spatialLookupParams.BoundsType
		Unity.Entities.LookupCache m_Cache = spatialLookupParams.BoundsType.m_Cache
		Unity.Entities.ComponentDataFromEntity`1<Unity.Entities.DestroyTag> destroyType = spatialLookupParams.DestroyType
		Unity.Entities.LookupCache m_Cache2 = spatialLookupParams.DestroyType.m_Cache
		Unity.Entities.LookupCache m_Cache3 = getCastleFloor.m_Cache

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		ulong local27 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Presentation.MoodSystem/ProjectM.Presentation.<>c__DisplayClass_IsIndoor_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>IsIndoor_LambdaJob0_profilerMarker = this.<>IsIndoor_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunIJob<ProjectM.Presentation.MoodSystem/ProjectM.Presentation.<>c__DisplayClass_IsIndoor_LambdaJob0>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant20 != 0)
            goto INSN_182D5EBB9
        endif

		.WriteToDisplayClass()
		return local9

		INSN_182D5EBB9:



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.MoodSystem
	static ProjectM.Presentation.MoodSystem/MoodProfileState GetVolumeProfilesAndWeightFromMoodAndTimeOfDay(ProjectM.MoodSetting activeMood, ProjectM.DayNightCycle& dayNightCycle)
		System.Single cloudiness = dayNightCycle.Cloudiness

		if (cloudiness == 1.401298464324817E-45)

		    System.Single timeSinceMidnight = .TimeSinceMidnight

		    System.Single morningMoodTransitionStart = .MorningMoodTransitionStart

		    System.Single morningMoodTransitionEnd = .MorningMoodTransitionEnd

		    if (morningMoodTransitionEnd > timeSinceMidnight)

		        System.Single morningMoodTransitionStart2 = .MorningMoodTransitionStart

		        [instruction error - managed method being called is null]
		        System.Boolean castlePvPEnabled = dayNightCycle.CastlePvPEnabled
		        ulong local25 = 0

		        if (local25 <= timeSinceMidnight)

		            if (castlePvPEnabled != False)
		            else
		            endif
                    

		            if (castlePvPEnabled == False)
                        goto INSN_182D5E844
                    endif
		        else

		            if (castlePvPEnabled != False)
		            else
		            endif
                    

		            if (castlePvPEnabled == False)
                        goto INSN_182D5E844
                    endif
		        else

		            System.Single eveningMoodTransitionStart = .EveningMoodTransitionStart

		            System.Single eveningMoodTransitionEnd = .EveningMoodTransitionEnd

		            if (eveningMoodTransitionEnd > timeSinceMidnight)

		                System.Single eveningMoodTransitionStart2 = .EveningMoodTransitionStart

		                System.Single eveningMoodTransitionDuration = .EveningMoodTransitionDuration
		                System.Boolean castlePvPEnabled2 = dayNightCycle.CastlePvPEnabled
		                ulong local53 = 0

		                if (local53 <= timeSinceMidnight)

		                    if (castlePvPEnabled2 != False)
		                    else
		                    endif
                            

		                    if (castlePvPEnabled2 == False)
                                goto INSN_182D5E844
                            endif
		                else

		                    if (castlePvPEnabled2 != False)
		                    else
		                    endif
                            

		                    if (castlePvPEnabled2 == False)
                                goto INSN_182D5E844
                            endif
		                else

		                    ProjectM.TimeOfDay timeOfDay = .TimeOfDay

		                    if (timeOfDay != 1)

		                        if (dayNightCycle.CastlePvPEnabled != False)
		                        else

		                            if (cloudiness == 2.802596928649634E-45)

		                                System.Single timeSinceMidnight2 = .TimeSinceMidnight

		                                System.Single morningMoodTransitionStart3 = .MorningMoodTransitionStart

		                                System.Single morningMoodTransitionEnd2 = .MorningMoodTransitionEnd

		                                if (morningMoodTransitionEnd2 > timeSinceMidnight2)

		                                    System.Single morningMoodTransitionStart4 = .MorningMoodTransitionStart

		                                    [instruction error - managed method being called is null]
		                                    System.Boolean castlePvPEnabled3 = dayNightCycle.CastlePvPEnabled

		                                    if (castlePvPEnabled3 != False)
		                                    endif
                                            

		                                    System.Single eveningMoodTransitionStart3 = .EveningMoodTransitionStart

		                                    System.Single eveningMoodTransitionEnd2 = .EveningMoodTransitionEnd

		                                    if (eveningMoodTransitionEnd2 > timeSinceMidnight2)

		                                        System.Single eveningMoodTransitionStart4 = .EveningMoodTransitionStart

		                                        System.Single eveningMoodTransitionDuration2 = .EveningMoodTransitionDuration
		                                        System.Boolean castlePvPEnabled4 = dayNightCycle.CastlePvPEnabled

		                                        if (castlePvPEnabled4 != False)
		                                        endif
                                                

		                                        if (dayNightCycle.CastlePvPEnabled == False)
                                                    goto INSN_182D5E83B
                                                endif
		                                    else
		                                    endif
                                            
		                                    ulong local115 = 0

		                                    INSN_182D5E844:
		                                    ulong local116 = 0
		                                endif
                                        

		                                ..ctor()
		                                activeMood. = constant34
		                                activeMood.m_CachedPtr = 
		                                return activeMood
		                                throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.MoodSystem
	static System.Boolean TryGetMoodInChunk(ProjectM.Terrain.TerrainManager terrainManager, Unity.Mathematics.float3 lookAtPosition, Unity.Entities.Entity& chunkEntity, ProjectM.MoodSetting& mood)
		ulong local5 = 0

		ProjectM.Terrain.TerrainChunk terrainChunk = ProjectM.Terrain.TerrainChunk.FromPosition()

		ProjectM.Terrain.TerrainChunkLookup chunksAndComplete = .GetChunksAndComplete()

		System.Boolean boolean = .TryGetCoreChunk(terrainChunk, chunkEntity) //(TerrainChunk coordinate, Entity& terrainChunkEntity)

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager = terrainManager.EntityManager

		    System.Boolean boolean2 = .HasComponent<ProjectM.ChunkMood>()

		    if (boolean2 != False)

		        Unity.Entities.EntityManager entityManager2 = terrainManager.EntityManager

		        ProjectM.ChunkMood componentData = Unity.Entities.EntityManagerManagedComponentExtensions.GetComponentData<ProjectM.ChunkMood>()
		        ProjectM.MoodSetting moodSetting = componentData.MoodSetting
		        mood. = moodSetting

		        System.Boolean boolean3 = UnityEngine.Object.op_Inequality()

		        if (boolean3 != False)
		            return True
		        endif
                
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.MoodSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.MoodSystem
	static System.Void .cctor()
		ulong local0 = 0
		ulong local1 = 0
		System.Int32 constant6 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("MoodSystem.OnBlendMoods", {'constant6' (constant value of type System.UInt16)}, local0, local1) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		ProjectM.Presentation.MoodSystem._OnBlendMoodsProfilerMarker = intPtr
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.MoodSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 3
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.LocalToWorld>()
		local7[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Presentation.MoodIndex>()
		local7[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Presentation.MoodColliderSphere>()
		local7[2] = componentType3
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>GetLocalVolumeMood_LambdaJob0_entityQuery = constant49
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local14 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local14, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Presentation.MoodSystem/ProjectM.Presentation.<>c__DisplayClass_GetLocalVolumeMood_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Presentation.MoodSystem/ProjectM.Presentation.<>c__DisplayClass_GetLocalVolumeMood_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Presentation.MoodSystem/ProjectM.Presentation.<>c__DisplayClass_GetLocalVolumeMood_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local18 = 0
		ulong local19 = 0
		System.Int32 constant59 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("GetLocalVolumeMood_LambdaJob0", {'constant59' (constant value of type System.UInt16)}, local18, local19) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>GetLocalVolumeMood_LambdaJob0_profilerMarker = intPtr
		System.Int64 local21 = 1
		Unity.Entities.EntityQueryDesc[] local22 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local22[0] = entityQueryDesc2
		System.Int64 local25 = 3
		Unity.Entities.ComponentType[] local26 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.LocalToWorld>()
		local26[0] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Presentation.MoodIndex>()
		local26[1] = componentType5

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Presentation.MoodColliderBox>()
		local26[2] = componentType6
		entityQueryDesc2.All = local26

		[instruction error - managed method being called is null]
		this.<>GetLocalVolumeMood_LambdaJob1_entityQuery = constant84
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local33 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local33, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Presentation.MoodSystem/ProjectM.Presentation.<>c__DisplayClass_GetLocalVolumeMood_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.Presentation.MoodSystem/ProjectM.Presentation.<>c__DisplayClass_GetLocalVolumeMood_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Presentation.MoodSystem/ProjectM.Presentation.<>c__DisplayClass_GetLocalVolumeMood_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		ulong local37 = 0
		ulong local38 = 0
		System.Int32 constant94 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("GetLocalVolumeMood_LambdaJob1", {'constant94' (constant value of type System.UInt16)}, local37, local38) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>GetLocalVolumeMood_LambdaJob1_profilerMarker = intPtr2
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate jobRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate()
		ulong local42 = 0

		jobRunWithoutJobSystemDelegate..ctor(local42, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Presentation.MoodSystem/ProjectM.Presentation.<>c__DisplayClass_IsIndoor_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst3 = ProjectM.Presentation.MoodSystem/ProjectM.Presentation.<>c__DisplayClass_IsIndoor_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate jobRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst3) //(JobRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Presentation.MoodSystem/ProjectM.Presentation.<>c__DisplayClass_IsIndoor_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobRunWithoutJobSystemDelegate2
		ulong local46 = 0
		ulong local47 = 0
		System.Int32 constant104 = 1

		System.IntPtr intPtr3 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("IsIndoor_LambdaJob0", {'constant104' (constant value of type System.UInt16)}, local46, local47) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>IsIndoor_LambdaJob0_profilerMarker = intPtr3
		System.Int64 local49 = 1
		Unity.Entities.ComponentType[] local50 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadOnly<ProjectM.CameraTarget>()
		local50[0] = componentType7

		[instruction error - managed method being called is null]
		System.Int64 local53 = 1
		this._SingletonEntityQuery_CameraTarget_10 = constant110
		Unity.Entities.ComponentType[] local54 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalControlled>()
		local54[0] = componentType8

		[instruction error - managed method being called is null]
		System.Int64 local57 = 1
		this._SingletonEntityQuery_LocalControlled_11 = constant116
		Unity.Entities.ComponentType[] local58 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType9 = Unity.Entities.ComponentType.ReadOnly<ProjectM.DayNightCycle>()
		local58[0] = componentType9

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_DayNightCycle_12 = constant125
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.MoodSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForGetLocalVolumeMood_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.LocalToWorld>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Presentation.MoodIndex>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Presentation.MoodColliderSphere>()
		local4[2] = componentType3
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant31
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.MoodSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForGetLocalVolumeMood_LambdaJob1_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.LocalToWorld>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Presentation.MoodIndex>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Presentation.MoodColliderBox>()
		local4[2] = componentType3
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant31
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.MoodSystem
	static System.Void Initialize$<>c__DisplayClass_GetLocalVolumeMood_LambdaJob0_RunWithoutJobSystem_000001D9$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.MoodSystem
	static System.Void Initialize$<>c__DisplayClass_GetLocalVolumeMood_LambdaJob1_RunWithoutJobSystem_000001E2$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.MoodSystem
	static System.Void Initialize$<>c__DisplayClass_IsIndoor_LambdaJob0_RunWithoutJobSystem_000001EA$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


